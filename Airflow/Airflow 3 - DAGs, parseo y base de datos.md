---
tags: [airflow, airflow3, kubernetes, kubernetesexecutor, dag-processor, s3, metadata-db, dag-bundles]
created: 2026-11-26
---

# Airflow 3 - DAGs, parseo y base de datos

Cómo se mueven los DAGs en Airflow 3.2.2 desplegado en EKS con el chart oficial 1.22.0 y KubernetesExecutor: qué se descarga de S3, qué se guarda en la base de datos, quién hace cada cosa y cuánto tarda un cambio en verse.

- Ficheros `.py` = la receta: código Python que hay que ejecutar
- DAG serializado = la descripción: qué tareas hay y cómo se conectan
- dag-processor = el que convierte lo primero en lo segundo
- Pod de tarea = el único, además del dag-processor, que necesita los ficheros

Relacionado: [[Airflow - Componentes y modo diferido]] (los componentes en 2.11 con Celery), [[IRSA y Pod Identity]] (cómo leen S3 los pods) y [[Airflow 3 - Repaso de lo entendido]] (resumen para repasar, con las correcciones).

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
- Es el texto de la última vez que el DAG se escribió en la base de datos, así que puede ir por detrás de S3 (ver [[#Los tiempos]]).

## Qué guarda exactamente la base de datos

Por cada DAG, lo escribe el dag-processor (columnas sacadas de los modelos de Airflow 3.2.2):

| Tabla | Qué guarda |
| --- | --- |
| `dag_code` | `source_code`: el texto completo del `.py` donde se define el DAG, con su ruta (`fileloc`) y un hash. Solo ese fichero: ni `utils/`, ni los `.sql`, ni los YAML de `config/` |
| `serialized_dag` | `data`: el JSON con la estructura (en `data_compressed` si es grande) y `dag_hash` para saber si ha cambiado |
| `dag_version` | Número de versión, bundle del que salió (`dags-folder`), `bundle_version` (vacío: la carpeta local no tiene versiones) y fechas |
| `dag` | Una fila por DAG con lo que usan el scheduler y la UI sin abrir el JSON: `is_paused`, `is_stale`, el schedule y su descripción, `next_dagrun`, `max_active_runs`, `max_active_tasks`, owners, `last_parsed_time`, `last_parse_duration`, `has_import_errors` |
| `dag_tag`, `dag_owner_attributes` | Tags y owners, para los filtros de la UI |
| `import_error` | La traza de los ficheros que fallan al importarse: lo que sale en rojo arriba en la UI |
| `dag_bundle` | Una fila por bundle: nombre, si está activo y cuándo se refrescó |

Y además todo el estado:

- **Ejecuciones:** `dag_run`, `task_instance` (estado de cada tarea), `task_instance_history` (intentos anteriores), `task_reschedule` y `trigger` (tareas diferidas).
- **Datos entre tareas:** `xcom`.
- **Configuración de uso:** `connection`, `variable` y `slot_pool`. Las connections que llegan como variables de entorno `AIRFLOW_CONN_*` (ExternalSecret) no están aquí: viven en el pod.
- **Assets:** las tablas `asset_*`, si se usa scheduling por assets.
- **Auditoría:** `log`, quién pausó, lanzó o borró qué. No son los logs de las tareas, que van a S3.
- **Componentes vivos:** `job`, con los heartbeats del scheduler, el triggerer y el dag-processor.

## Por qué el pod de tarea necesita los ficheros

Para ejecutar una tarea, el pod tiene que importar el `.py` real con Python. Ese fichero importa `dag_utils`, `utils` y lee los `.sql`, y nada de eso está en la base de datos. Las funciones de las tareas solo existen en el código.

### De dónde sale cada import

El pod no se baja solo el `.py`: se baja la carpeta `dags/` entera, y `utils/`, `dag_utils/` y `sql/` están dentro. "Solo importa el `.py` de su DAG" quiere decir que Python arranca por ese fichero y va cargando lo que pide; los demás DAGs están en el disco pero no se ejecutan. Con `dag_alfred_hist.py` de ejemplo:

| Import | De dónde sale |
| --- | --- |
| `datetime`, `functools`, `typing` | Librería estándar del Python de la imagen |
| `from airflow import DAG`, `airflow.models`, providers, `mng_logger` | Paquetes instalados con pip en la imagen (`requirements.txt` de mng-docker-images) |
| `from utils.airflow_utils.operators.databricks import ...` | `/opt/airflow/dags/utils/airflow_utils/operators/databricks.py`, bajado de `s3://mng-datahub-dev-airflow/dags/utils/` con todo lo demás |

Airflow añade `/opt/airflow/dags` al `sys.path` de Python, y por eso `utils` se encuentra como si fuera un paquete instalado. Lo que es Airflow y sus librerías viene en la imagen; lo vuestro (DAGs, helpers, `.sql`) viene de S3.

### Por qué no lo leen de la base de datos

En teoría Airflow podría ejecutar el `source_code` de `dag_code`, pero no lo hace:

1. **Está incompleto.** Solo guarda el fichero que define el DAG. Un DAG es un programa Python con imports (`utils/`), ficheros que lee (`.sql`, YAML) y paquetes. Para ejecutar desde la base de datos tendría que guardar la carpeta entera en cada versión y hacer que Python importe desde ahí, cuando Python importa del disco.
2. **No es para eso.** `dag_code` nació en Airflow 1.10, junto a la serialización de DAGs, para que el webserver pudiera enseñar el código sin tener los ficheros. Es una copia para leer.
3. **Seguridad y aislamiento.** Airflow 3 va en la dirección contraria: los pods de tarea ya no se conectan a la base de datos, solo hablan con el api-server por la Execution API, que les da connections, variables y XCom, pero no código. Si el código saliera de la base de datos, quien pudiera escribir en ella podría ejecutar lo que quisiera en todos los pods. El código se reparte desde fuentes con control de cambios: Git, S3 o la imagen.
4. **Carga.** La base de datos es lo que más sufre cuando Airflow crece. Servir la carpeta de código en cada arranque de pod la cargaría todavía más; S3 o Git escalan mejor.

La respuesta de Airflow 3 al problema de fondo (que el pod ejecute el mismo código que se parseó) es guardar en la base de datos solo la referencia: con `GitDagBundle`, `dag_version.bundle_version` guarda el commit y el pod se baja ese commit concreto. La base de datos guarda el puntero, no el código.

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
- Otra opción es `S3DagBundle`: probado y descartado, ver [[#Por qué no usamos S3DagBundle]].

## Qué hay en el bucket

`s3://mng-datahub-dev-airflow/` en dev:

| Ruta | Qué es | Quién lo usa |
| --- | --- | --- |
| `dags/` | Los DAGs y lo que importan: `utils/` (59 ficheros: operators y helpers), `dag_utils/`, `sql/`, `kubernetes/` | El sync, que lo copia al dag-processor y a cada pod |
| `config/` | YAML de parámetros de los DAGs, como `api_ftp_ingest_parameters_availability.yaml` o `dag_dbt_*.yaml` | Los propios DAGs, que los leen de S3 al importarse |
| `config/cicd/` | `*_files.yaml` con la lista de DAGs y YAMLs de cada repo | Parece el pipeline de despliegue; Airflow no los lee |
| `plugins.zip` (417 MB), `requirements-airflow.txt` | Lo de MWAA | Nadie en EKS: va en la imagen |

`config/` no se sincroniza. Un DAG como `dag_api_ftp_ingest_availability.py` hace en el código de nivel superior `load_s3_airflow_params("mng_jenkins", "mng-datahub-dev-airflow", "config/api_ftp_ingest_parameters_availability.yaml")`: cada vez que el dag-processor lo parsea, y cada vez que un pod lo importa, se baja el YAML de S3 con la connection `mng_jenkins`.

> [!important] Connections que tienen que existir en EKS
> Si `mng_jenkins` no existe, esos DAGs fallan al importarse y salen como import error. El mismo DAG crea además un cliente de boto3 con usuario y contraseña sacados de otra connection (líneas 50-57), que también tiene que existir.

## Por qué no usamos S3DagBundle

`S3DagBundle` (provider de Amazon) hace que Airflow se baje los DAGs él solo, sin contenedores de aws-cli. Se configuraría así:

```yaml
dagProcessor:
  dagBundleConfigList:
    - name: s3-dags
      classpath: "airflow.providers.amazon.aws.bundles.s3.S3DagBundle"
      kwargs:
        bucket_name: mng-datahub-dev-airflow
        prefix: dags
        aws_conn_id: null        # credenciales de boto3, es decir, Pod Identity
        refresh_interval: 30     # sin él toma [dag_processor] refresh_interval (900)
```

Probado el 26/11/2026 contra el bucket de dev desde la imagen `3.2.2-91ecc62`:

- Descarga los ficheros **de uno en uno**, con dos peticiones por fichero. Los 420 ficheros tardaron 76 s desde el Mac, frente a 4 s con `aws s3 sync`, que va en paralelo. En EKS la latencia es menor: estimado 10-20 s por pod frente a 1-2 s, sin medir.
- Un refresco sin cambios tarda 0,3 s, porque solo baja lo que cambió. Por eso va bien en procesos que viven mucho (dag-processor, workers de Celery) y mal con KubernetesExecutor, donde cada pod empieza de cero.
- **No soporta versionado** (`supports_versioning = False`): los pods seguirían ejecutando lo último que haya en S3.
- Pod Identity no inyecta la región: hace falta `AWS_DEFAULT_REGION=eu-west-1` para que boto3 use el endpoint Gateway de la VPC. Se ha dejado igualmente en el `env` común de los values, por el remote logging a S3.

Decisión: seguimos con el init `s3-dags-init` en los pods y con init + sidecar `s3-dags-sync` en el dag-processor. Si algún día interesa, una alternativa intermedia es el bundle en el dag-processor y, en los pods, el init de aws-cli escribiendo en la carpeta del bundle (`/tmp/airflow/dag_bundles/s3-dags`): como `aws s3 sync` conserva tamaño y fecha, el bundle solo tendría que listar.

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
- Tablas y columnas de la base de datos: modelos de Airflow 3.2.2 en la misma imagen. Contenido del bucket y prueba de `S3DagBundle`: 26/11/2026, con el perfil `data-dev`.
