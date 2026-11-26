---
tags: [airflow, airflow3, repaso, kubernetesexecutor, dag-processor, metadata-db]
created: 2026-11-26
---

# Airflow 3 - Repaso de lo entendido

Mi resumen de cómo funcionan los DAGs en Airflow 3, y lo que estaba bien y mal. El detalle completo está en [[Airflow 3 - DAGs, parseo y base de datos]].

## Lo que entendí

> En Airflow 3 tienes una base de datos que básicamente sirve como fuente de la verdad para lo que se ve en la UI, y para poco más. La verdad ahora es el DAG processor y cada worker independiente, cada Kubernetes Pod Operator. El processor lee los DAGs, los parsea y guarda en la base de datos lo que se quiera, que suele ser más metadata del DAG que el DAG en sí. Después es el pod el que va directamente a descargarse `/dags`, que es donde está toda la información del DAG. El `/config` no es algo propio de Airflow sino de Mango: ahí se guarda un JSON con cierta información sobre el DAG, al que accede el DAG en runtime.

## Correcciones

### 1. La base de datos no es solo para la UI

❌ "Sirve para lo que se ve en la UI y poco más."

✅ Es la **fuente de verdad del estado de todo**:

- El **scheduler** planifica solo con lo que hay en ella: DAGs serializados, ejecuciones (DagRuns), estado de cada tarea, triggers de las tareas diferidas.
- Guarda también los **XCom**, las **connections**, las **variables** y los **heartbeats** de los componentes.
- Si se cae la base de datos se para todo Airflow, no solo la UI.

Lo que **no** tiene es el código ejecutable. La verdad del código es **S3 (`dags/`)**: el dag-processor y los pods no son la verdad, son quienes lo consumen.

### 2. El dag-processor: bien

✅ Lee `dags/`, parsea y guarda en la base de datos.

Matiz: lo que guarda es **la estructura del DAG** (tareas, dependencias, argumentos, schedule) más el texto del `.py`. Es más que metadata: es el DAG entero **menos el código Python que hay que ejecutar** (las funciones de las tareas, los helpers, los `.sql`).

### 3. Los pods: bien, pero no son KubernetesPodOperator

❌ "Cada Kubernetes Pod Operator."

✅ Son pods del **KubernetesExecutor**: cada tarea corre en su propio pod.

| | KubernetesExecutor | KubernetesPodOperator |
| --- | --- | --- |
| Qué es | La forma en que Airflow ejecuta **todas** las tareas | Un operator concreto que usas en un DAG |
| Qué hace | Crea un pod por tarea, con la imagen de Airflow, que ejecuta esa tarea | Desde dentro de una tarea, lanza un pod con la imagen que tú le digas |
| Dónde se configura | `executor` en los values | En el código del DAG |

El pod de tarea:

- Se baja **todo** `dags/`, con `utils/` y los `.sql`, e importa solo el `.py` de su DAG.
- Lo demás no lo saca de la base de datos: connections, variables y XCom se los pide al **api-server**, y le reporta su estado. En Airflow 3 los pods no se conectan a la base de datos.

### 4. `config/`: bien que es de Mango, con dos matices

✅ No es de Airflow: Airflow no sabe que existe. Lo lee **vuestro código** directamente de S3 con la connection `mng_jenkins`; nadie lo sincroniza al disco.

Matices:

- Es **YAML**, no JSON. El código lo convierte en un diccionario de Python.
- No se lee solo en runtime. Hay **dos momentos**:

| Momento | Para qué | Ejemplo |
| --- | --- | --- |
| Al **parsear** (dag-processor y cada pod al importar el DAG) | Decidir qué DAGs y qué tareas existen | `config/dag_dbt_availability_ingest.yaml`, o `agotados/config/agotados.yaml` en el bucket del proyecto |
| Al **ejecutar** la tarea (dentro del `execute` del operator) | Decidir cómo se lanza el job | `config/dag_agotados.yaml`: cluster y wheel de Databricks |

Consecuencia: un cambio en un YAML de ejecución se aplica en la siguiente ejecución; uno que cambia la estructura espera al parseo.

## Qué es serializar un DAG

**Serializar** = convertir algo que vive en la memoria de un programa en texto o bytes, para poder guardarlo o mandarlo a otro sitio. **Deserializar** = leer ese texto y reconstruir el objeto.

Cuando el dag-processor importa el `.py`, Python ejecuta el código y crea en memoria un objeto `DAG` con sus operators:

```python
dag = DAG("dag_ejemplo", schedule="0 6 * * *")
extract = DatabricksSqlOperator(task_id="extract", sql="SELECT ...")
load = PythonOperator(task_id="load", python_callable=cargar_datos)
extract >> load
```

1. Ese objeto solo existe dentro del proceso del dag-processor. El scheduler está en otro pod y no puede verlo.
2. El dag-processor lo **serializa**: recorre el objeto y apunta en JSON todo lo que se puede apuntar (id, schedule, cada tarea con su tipo y sus argumentos, que `extract` va antes que `load`).
3. Ese JSON se guarda en la base de datos, en `serialized_dag`.
4. El scheduler y el api-server lo **deserializan**: reconstruyen una versión ligera del DAG que sabe qué tareas hay y cómo se conectan, sin haber ejecutado el `.py`.

Lo que **no** se puede serializar es el código: `cargar_datos` es una función de Python y en JSON no se puede guardar una función ejecutable. La tarea `load` aparece en el JSON, pero sin su función. Para ejecutarla, el pod vuelve a importar el `.py`.

> [!tip] La analogía
> El `.py` es la **receta**, el DAG en memoria es el **plato hecho** y el DAG serializado es el **papel donde se apunta qué platos hay y en qué orden salen**. Con el papel el scheduler organiza el servicio, pero para cocinar hace falta la receta.

## Qué se guarda en la base de datos sobre un DAG

✅ Sí: en la base de datos se guarda **el DAG serializado** (`serialized_dag.data`, o `data_compressed` si es grande). Y alrededor de él, más cosas.

Lo que escribe el **dag-processor** al parsear:

| Tabla | Qué guarda del DAG |
| --- | --- |
| `serialized_dag` | El JSON del DAG serializado y un hash para saber si ha cambiado |
| `dag_code` | El texto completo del `.py` donde se define, para la pestaña Code. Solo ese fichero: ni `utils/`, ni `.sql`, ni `config/` |
| `dag_version` | El número de versión y de qué bundle salió. Una versión nueva cada vez que cambia y la anterior ya tenía ejecuciones |
| `dag` | Una fila con lo que se consulta a menudo: si está pausado, si su fichero ya no existe, schedule, próxima ejecución, `max_active_runs`, owners, cuándo se parseó y si tiene errores |
| `dag_tag`, `dag_owner_attributes` | Tags y owners, para los filtros de la UI |
| `import_error` | Si el fichero falla al importarse, la traza del error |

Lo que se escribe **cuando el DAG se ejecuta** (scheduler y api-server en nombre de los pods):

| Tabla | Qué guarda |
| --- | --- |
| `dag_run` | Cada ejecución del DAG: cuándo, de qué periodo, en qué estado |
| `task_instance` | Cada tarea de cada ejecución: estado, intentos, en qué pod corrió |
| `task_instance_history` | Los intentos anteriores de cada tarea |
| `xcom` | Los datos que se pasan las tareas entre ellas |
| `trigger` | Las esperas de las tareas diferidas |
| `log` | Auditoría: quién pausó, lanzó o borró el DAG. Los logs de las tareas van a S3 |

Lo que **no** está: el código ejecutable (funciones, helpers, `.sql`) ni los YAML de `config/`. Eso sigue en S3. Detalle completo en [[Airflow 3 - DAGs, parseo y base de datos#Qué guarda exactamente la base de datos]].

## Versión corregida en una frase

La base de datos guarda **el estado de todo** y la estructura de los DAGs; S3 (`dags/`) guarda **el código**; el dag-processor convierte el código en estructura; cada pod del KubernetesExecutor se baja el código para ejecutar su tarea y habla con el api-server; y `config/` son YAML de Mango que vuestro código lee de S3 al parsear o al ejecutar.
