---
tags: [airflow, airflow3, kubernetes, kubernetesexecutor, dag-processor, s3]
created: 2026-11-26
---

# Airflow 3 - DAGs, parseo y base de datos

Cómo se mueven los DAGs en Airflow 3.2.2 desplegado en EKS con el chart oficial 1.22.0 y KubernetesExecutor: qué se descarga de S3, qué se guarda en la base de datos, quién hace cada cosa y cuánto tarda un cambio en verse.

- Ficheros `.py` = la receta: código Python que hay que ejecutar
- DAG serializado = la descripción: qué tareas hay y cómo se conectan
- dag-processor = el que convierte lo primero en lo segundo
- Pod de tarea = el único, además del dag-processor, que necesita los ficheros

Relacionado: [[Airflow - Componentes y modo diferido]] (los componentes en 2.11 con Celery) y [[IRSA y Pod Identity]] (cómo leen S3 los pods).

## Mapa

```mermaid
flowchart LR
  S3[(S3<br>dags/)] -- sidecar cada 30 s --> DP[dag-processor]
  S3 -- init al arrancar --> POD[Pod de tarea]
  DP -- DAG serializado + código --> DB[(Postgres<br>metadatos)]
  SCH[Scheduler] <--> DB
  SCH -- KubernetesExecutor crea el pod --> POD
  POD -- Execution API --> API[api-server / UI]
  API <--> DB
  TR[Triggerer] <--> DB
  POD -- log al acabar --> LOGS[(S3<br>logs/)]
  API -- lee logs --> LOGS
```

Con Airflow 3 un DAG existe en dos sitios. Los ficheros `.py` viven en S3 y se copian al disco local de quien necesita ejecutar ese Python: el dag-processor y cada pod de tarea. Lo que sale de parsearlos, el DAG serializado y una copia del código como texto, vive en la base de datos, y el resto de componentes solo lee de ahí.

## Qué es un DAG serializado

Es la descripción de un DAG en JSON. Sale de importar el `.py` y convertir en datos el objeto DAG que construye: id, schedule, tareas, tipo de operator de cada una, argumentos, reintentos y dependencias. Simplificado sería algo así:

```json
{
  "dag_id": "dag_ejemplo",
  "schedule": "0 6 * * *",
  "tasks": [
    {"task_id": "extract", "task_type": "DatabricksSqlOperator",
     "sql": "SELECT ... WHERE fecha = '{{ ds }}'", "retries": 2,
     "downstream_task_ids": ["load"]},
    {"task_id": "load", "task_type": "PythonOperator"}
  ]
}
```

No guarda código ejecutable: la función de un `PythonOperator` o de un `@task` no está, y las plantillas como `{{ ds }}` se guardan sin resolver. Por eso al scheduler y a la UI les basta con el serializado, y el pod de tarea necesita el `.py`.

### Lo que se descarga frente a lo que se guarda

| | Ficheros de `dags/` | DAG serializado |
| --- | --- | --- |
| Qué es | Código Python: el `.py`, los helpers de `dag_utils/` y `utils/`, los `.sql` | JSON con la estructura del DAG |
| Dónde vive | S3, copiado al disco del dag-processor y de cada pod | Base de datos, tabla `serialized_dag` |
| Quién lo usa | dag-processor (para parsear) y pod de tarea (para ejecutar) | Scheduler (para planificar) y api-server (para la UI) |
| Incluye las funciones de las tareas | Sí | No |

### Quién lo guarda

El **dag-processor**. Importa cada fichero en un subproceso, sin ejecutar ninguna tarea, y serializa los DAGs que encuentra. Después los escribe en tres tablas:

- `serialized_dag`: el JSON.
- `dag_code`: el texto del `.py`, para la pestaña Code de la UI.
- `dag_version`: una versión nueva cuando el DAG cambia y ya tenía ejecuciones.

Lo leen el scheduler, para planificar, y el api-server, para pintar la UI. Ninguno ejecuta tu código.

### El código que se ve en la UI

La pestaña Code enseña el contenido completo del `.py` donde está definido el DAG, tal como lo leyó el dag-processor. Es una copia en texto solo para leer: Airflow no la usa para ejecutar nada.

- No se ven los módulos que importa (`dag_utils/`, `utils/`) ni los `.sql`.
- Si un mismo `.py` genera varios DAGs, en todos aparece ese fichero entero.

## Por qué el pod de tarea necesita los ficheros

Para ejecutar una tarea, el pod tiene que importar el `.py` real con Python. Ese fichero importa `dag_utils`, `utils` y lee los `.sql`, y nada de eso está en la base de datos. Las funciones de las tareas solo existen en el código.

- Cada pod se baja **todo** `dags/` al arrancar, pero solo importa el `.py` de su DAG.
- Airflow y los providers no se descargan: van en la imagen (`mng-airflow-k8s:3.2.2-91ecc62`), que cada nodo descarga una vez y guarda en caché (`pullPolicy: IfNotPresent`).
- El pod de tarea solo lleva el init container `s3-dags-init`, sin el sidecar `s3-dags-sync`: con su bucle infinito el pod no terminaría nunca y la tarea se quedaría en `running`.

### Cuánto cuesta

`dags/` en dev son 422 ficheros y 2,2 MB (412 `.py`, 7 `.sql`). Para verlo:

```bash
aws s3 ls s3://mng-datahub-dev-airflow/dags/ --recursive --human-readable --summarize --profile data-dev
```

- La VPC del EKS tiene un endpoint de S3 de tipo Gateway en las route tables privadas (`dev/data_platform/global/vpc/endpoints_eks.tf` en mng-terraform). El tráfico a S3 no pasa por el NAT Gateway (unos 0,05 $/GB) y la transferencia de S3 a EC2 en la misma región es gratis desde cualquier AZ.
- Solo se pagan las peticiones: unas 422 GET y una LIST por pod, unos 0,0002 $. Con 10.000 ejecuciones de tarea al mes, unos 2 $.
- La alternativa sin descarga por pod sería un volumen EFS `ReadWriteMany` compartido, pero cuesta almacenamiento, lecturas y transferencia entre AZ. Con 2 MB no compensa.
- Otra opción es `S3DagBundle` (provider de Amazon): el dag-processor y cada pod se bajan los DAGs ellos mismos con boto, sin init ni sidecar. También descarga el prefijo entero y no soporta versionado.

## Quién lee qué

| Componente | De dónde saca los DAGs | Ficheros en disco | Base de datos |
| --- | --- | --- | --- |
| dag-processor | De su disco: `/opt/airflow/dags`, un `emptyDir` que llena el init al arrancar y el sidecar cada 30 s | Sí, todo `dags/` | Escribe el DAG serializado, el código y la versión de cada DAG |
| Scheduler | De la base de datos | No | Lee los DAGs serializados y escribe las ejecuciones (DagRuns) y las instancias de tarea |
| api-server | De la base de datos; la pestaña Code sale de `dag_code` | No | Lee para la UI. Además atiende la Execution API y escribe por las tareas su estado, sus XCom y sus heartbeats. Los logs los lee de S3 |
| Triggerer | No los necesita: una tarea diferida deja en la base de datos la clase del trigger y sus argumentos | No | Lee los triggers pendientes y, cuando llega el evento, devuelve la tarea al scheduler, que lanza otro pod para continuarla |
| Pod de tarea | De su disco: un `emptyDir` que llena el init al arrancar; no se actualiza mientras corre | Sí, todo `dags/`, aunque solo importa el `.py` de su DAG | Ninguna conexión directa: todo pasa por el api-server |

La clase de un trigger tiene que estar en la imagen. Uno propio dentro de `dags/` el triggerer no lo encontraría.

## El viaje de un cambio, de S3 a la UI

1. Subes o cambias un fichero en `s3://mng-datahub-dev-airflow/dags`.
2. El sidecar **`s3-dags-sync`** lo copia al disco del dag-processor (cada 30 s). Solo copia, no parsea.
3. El **dag-processor** importa el `.py` en un proceso aparte y saca el DAG. Un fichero cambiado entra en la siguiente tanda; uno sin cambios, cada 5 min.
4. La **base de datos** guarda el DAG serializado, el texto del `.py` y su versión, como mucho 1 escritura cada 10 min por DAG.
5. El **scheduler** planifica y el **api-server** pinta la UI, los dos leyendo solo de la base de datos.

## El viaje de una ejecución

1. El **scheduler** ve en la base de datos que toca una tarea, la encola y el KubernetesExecutor crea su pod.
2. El init **`s3-dags-init`** descarga todo `dags/` al `emptyDir` del pod (un par de segundos).
3. El **pod** importa solo el `.py` de su DAG, con sus helpers, y ejecuta la tarea. Usa lo que había en S3 al arrancar.
4. El **api-server** le da al pod connections, variables y XCom, y recibe su estado. Es él quien escribe en la base de datos.
5. Al acabar, el log se sube a `s3://mng-datahub-dev-airflow/logs` y el pod se borra.

## Los tiempos

Son el bucle del sidecar y cuatro ajustes del dag-processor. Ninguno afecta a los pods de tarea, que siempre se bajan lo que hay en S3 al arrancar.

| Ajuste | Valor | Qué controla |
| --- | --- | --- |
| sleep del sidecar `s3-dags-sync` | 30 s | Cada cuánto se copia S3 al disco del dag-processor. Es solo la copia: un fichero copiado todavía no está parseado |
| `dag_processor.min_file_process_interval` | 300 s · 5 min | Cada cuánto se vuelve a parsear un fichero **que no ha cambiado**, para recoger cambios en los helpers que importa. Un fichero cambiado no espera: con `file_parsing_sort_mode = modified_time`, el valor por defecto, entra en la siguiente tanda y va el primero |
| `dag_processor.refresh_interval` | 900 s · 15 min | Cada cuánto vuelve a listar la carpeta. Solo así ve ficheros nuevos o borrados. Por defecto son 300 |
| `core.min_serialized_dag_update_interval` | 600 s · 10 min | Tiempo mínimo entre dos escrituras del mismo DAG en la base de datos. Si el DAG no ha cambiado no escribe nada. Por defecto son 30 |
| `dag_processor.parsing_processes` | 1 | Ficheros que parsea a la vez. Con unos 400 ficheros y un proceso, una tanda completa puede durar minutos, y un cambio que llega en mitad espera a que acabe. La duración real la da la métrica `dag_processing.total_parse_time` |

## Qué pasa cuando…

| Cambio | Disco del dag-processor | Base de datos y UI | Pods de tarea |
| --- | --- | --- | --- |
| Cambias un DAG que llevaba más de 10 min sin cambios | ≤ 30 s | En la siguiente tanda de parseo tras la copia: segundos, o lo que tarde en acabar la tanda en marcha | El siguiente pod ya usa el código nuevo |
| Lo vuelves a cambiar antes de 10 min | ≤ 30 s | El parseo ve el cambio pero no lo escribe. Entra en el primer re-parseo pasados 10 min desde la escritura anterior: hasta unos 15 min | El siguiente pod ya usa el código nuevo, aunque la UI enseñe todavía el anterior |
| Cambias un helper de `dag_utils/`, `utils/` o un `.sql` | ≤ 30 s | El `.py` del DAG no ha cambiado, así que espera a su re-parseo normal: hasta 5 min, más los 10 min si el DAG se escribió hace poco. Solo se escribe si el helper cambia la estructura del DAG | El siguiente pod ya lo usa |
| Subes un DAG nuevo | ≤ 30 s | Hasta 15 min, hasta que el dag-processor vuelve a listar la carpeta. Entonces lo parsea el primero y aparece | No se lanza ninguno hasta que esté en la base de datos |
| Borras un DAG | ≤ 30 s, el sync usa `--delete` | Hasta 15 min, hasta que vuelve a listar la carpeta y lo marca como inactivo | Si se lanza una tarea suya en ese rato, falla porque el fichero ya no está |

Un caso raro: `aws s3 sync` pone a cada fichero copiado la fecha en que se subió a S3. Si el dag-processor parsea ese fichero en los segundos entre la subida y la copia, el fichero nuevo parece más antiguo que el último parseo y el cambio espera al re-parseo normal de 5 min.

> [!warning] Los pods no esperan a la base de datos
> La carpeta de DAGs no tiene versiones (`LocalDagBundle`), así que un pod ejecuta lo que haya en S3 cuando arranca, aunque la base de datos tenga todavía la versión anterior. Si renombras o quitas una tarea, una instancia que el scheduler encoló con la estructura vieja falla porque su pod no la encuentra en el código nuevo. Para cambios así, pausa el DAG mientras subes.

## Si quieres que los cambios se vean antes

El mayor retraso viene de `min_serialized_dag_update_interval`: con el valor por defecto, los cambios seguidos llegan a la base de datos casi siempre en segundos, no en hasta 15 min. Lo demás acorta la espera de los DAGs nuevos y de las tandas de parseo. No está aplicado en los values.

```yaml
config:
  core:
    min_serialized_dag_update_interval: 30   # por defecto; ahora 600
  dag_processor:
    refresh_interval: 300                    # por defecto; ahora 900
    parsing_processes: 2                     # el dag-processor tiene 2 CPU
```

## Fuentes

- Values: `~/mango/poc/values.yaml` y la página [Values del Airflow POC](https://claude.ai/artifact/W3e17G4NsTLh3SmnmDrVLD).
- Los tiempos salen del código de Airflow 3.2.2 en la imagen `3.2.2-91ecc62` (cola de parseo en `airflow/dag_processing/manager.py` y escritura en `airflow/models/serialized_dag.py`), sin medirlos en un despliegue.
