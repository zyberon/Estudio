---
tags: [airflow, kubernetes, celery, keda, deferrable, triggerer]
created: 2026-11-25
---

# Airflow - Componentes y modo diferido

Qué hace cada pieza de Airflow 2.11 desplegado en EKS con el chart oficial de Helm (CeleryExecutor con KEDA), cómo viaja una tarea entre ellas y qué es el modo diferido con el triggerer.

- Scheduler = decide qué se ejecuta y cuándo
- Worker = ejecuta el código de las tareas
- Triggerer = vigila las esperas de las tareas diferidas
- Base de datos = el estado de todo

Relacionado: [[IRSA y Pod Identity]] (cómo obtienen credenciales de AWS los pods de Airflow).

## Mapa

```mermaid
flowchart LR
  S3[(S3<br>dags/)] -- sync --> SCH[Scheduler]
  S3 -- sync --> WK[Workers]
  SCH -- encola tareas --> R[(Redis<br>broker)]
  R -- recogen tareas --> WK
  SCH <--> DB[(Postgres<br>metadatos)]
  WK <--> DB
  TR[Triggerer] <--> DB
  WEB[Webserver / UI] <--> DB
```

## Los componentes

### Base de datos de metadatos (Postgres en RDS)

El centro de todo. Guarda los DAGs serializados, los DAG runs, el estado de cada tarea, las variables, las connections, los usuarios y los triggers de las tareas diferidas. Todos los componentes leen y escriben en ella; ninguno habla directamente con otro salvo a través de la base de datos o de Redis.

En nuestro caso es la RDS `aws-mng-rds-airflow-euw1-dev` (Postgres 16, porque Airflow 2.11 está probado con PostgreSQL 12 a 16).

### Scheduler

- **Parsea los ficheros de DAG** y guarda la versión serializada en la base de datos. En 2.11 lo hace dentro del propio scheduler (el *DAG processor*); en Airflow 3 pasa a ser un componente aparte.
- **Crea los DAG runs** según el schedule de cada DAG.
- **Decide qué tareas están listas**: dependencias cumplidas, huecos en los pools, límites de concurrencia.
- **Las encola** a través del executor para que las recoja un worker.
- **Gestiona los cambios de estado**: reintentos, timeouts, tareas que se quedan colgadas en `queued` (`task_queued_timeout`).
- Nunca ejecuta el código de las tareas.
- Se pueden tener varios a la vez (tenemos 2). Se reparten el trabajo con bloqueos de filas en Postgres, así que si uno cae el otro sigue.

Necesita los ficheros de DAG, porque es quien los parsea.

### Executor (CeleryExecutor)

No es un pod: es una pieza de código que vive dentro del scheduler y decide cómo se mandan las tareas a ejecutar. Con CeleryExecutor las mete en una cola de Celery (Redis) de la que tiran los workers. Otros executors, como KubernetesExecutor, lanzan un pod por tarea en vez de usar workers fijos.

### Broker (Redis)

La cola de mensajes de Celery: las tareas que el scheduler ha encolado y que todavía no ha recogido ningún worker. El resultado de cada tarea no se guarda aquí, se guarda en la base de datos.

Si Redis se reinicia sin persistencia se pierden los mensajes pendientes, pero Airflow lo recupera: las tareas que pasan más de `task_queued_timeout` (600 s por defecto) en `queued` se reintentan.

### Workers (Celery)

- **Ejecutan las tareas**: recogen una de Redis, cargan el fichero de su DAG y corren el código del operador. En un KubernetesPodOperator es el worker el que crea el pod.
- Cada worker tiene `worker_concurrency` slots (7 en nuestro caso): como mucho 7 tareas a la vez.
- **KEDA** los escala de 1 a 7 con una consulta a la base de datos: tareas en `running` + `queued` dividido entre `worker_concurrency`, redondeando hacia arriba.
- Al parar, Celery espera a que terminen las tareas en curso (hasta `terminationGracePeriodSeconds`, 600 s) y mientras tanto no coge tareas nuevas.

Necesitan los ficheros de DAG: el DAG serializado de la base de datos no incluye el código Python de las tareas.

### Triggerer

Solo trabaja con tareas en **modo diferido** (ver más abajo). Vigila en un único bucle asíncrono todas las esperas de las tareas diferidas y avisa cuando se cumplen. No parsea DAGs, no programa nada y no lanza tareas. Cada triggerer aguanta por defecto hasta 1000 triggers (`triggerer.default_capacity`); tenemos 2 que se los reparten.

Solo necesitaría los ficheros de DAG si algún trigger propio viviera en la carpeta de DAGs. Los de los providers (Kubernetes, Databricks, AWS…) vienen en la imagen.

### Webserver

La UI y la API REST. Lee todo de la base de datos: los DAGs serializados, su código, los estados. No necesita los ficheros de DAG. En Airflow 3 se llama *api-server*.

### Otras piezas del chart

- **statsd-exporter**: recoge las métricas de Airflow y las expone para Prometheus/Dynatrace.
- **Job `migrate-database`**: ejecuta `airflow db migrate` en cada upgrade para crear o actualizar las tablas.
- **Job `create-user`**: crea el usuario admin inicial de la UI.
- **Sidecars**: `s3-dags-sync` (copia los DAGs de S3 cada 30 s) y `*-log-groomer` (borra logs locales viejos).

### Quién necesita los ficheros de DAG

| Componente | ¿Necesita los ficheros? | Por qué |
| --- | --- | --- |
| Scheduler | Sí | Los parsea para crear la versión serializada |
| Workers | Sí | Ejecutan el código de las tareas |
| Triggerer | Solo con triggers propios en la carpeta de DAGs | Los triggers de los providers vienen en la imagen |
| Webserver | No | Lee los DAGs serializados de la base de datos |

## El viaje de una tarea

1. El **scheduler** ve que la tarea tiene sus dependencias cumplidas → estado `scheduled`.
2. El scheduler la manda a Redis a través del executor → `queued`.
3. Un **worker** con un slot libre la recoge y ejecuta el código del operador → `running`.
4. Termina → `success` o `failed`. Si falla y le quedan reintentos → `up_for_retry`, y el scheduler la vuelve a programar.

Con modo diferido aparece un estado más, `deferred`, entre el 3 y el 4.

## Modo diferido y triggerer

### El problema

Muchas tareas pasan casi todo su tiempo esperando: un job de Databricks que tarda una hora, un pod de Kubernetes, un sensor que espera a que aparezca un fichero. De esa hora, el trabajo real de Airflow son unos segundos: lanzar el job al principio y comprobar el resultado al final.

### Sin modo diferido

La tarea ocupa uno de los slots del worker durante toda la hora. El worker pregunta cada pocos segundos "¿ha terminado?" y no hace nada más. Si se lanzan 20 jobs así a la vez, hacen falta 20 slots: 3 workers levantados por KEDA, pasando una hora esperando.

### Con modo diferido

La tarea lanza el job y le dice a Airflow "despiértame cuando este job termine", y deja el slot libre.

- Esa condición de "despiértame cuando…" es el **trigger**: un trozo de código pequeño que solo sabe comprobar una cosa, por ejemplo si el job 1234 de Databricks ha terminado. Se guarda en la base de datos y la tarea queda en estado `deferred` ("dormida").
- El **triggerer** es el proceso que vigila a la vez todos esos triggers dormidos. Es como un conserje con una lista de 20 jobs que va preguntando por todos sin quedarse bloqueado en ninguno. Cada comprobación es una llamada rápida a una API, así que un solo proceso puede vigilar cientos sin esfuerzo.
- Cuando un trigger se cumple, el triggerer despierta a esa tarea: el scheduler la vuelve a encolar y un worker la termina en unos segundos (lee el resultado y la marca como correcta o fallida).

### Comparación con 20 jobs de una hora

| | Sin diferido | Con diferido |
| --- | --- | --- |
| Slots de worker ocupados | 20 durante 1 hora | 20 durante unos segundos al empezar y otros pocos al acabar |
| Quién espera | Los workers | El triggerer, con muy pocos recursos |
| Workers que levanta KEDA | 3 | 1 |

### Ejemplo: `LauncherK8SOperator` en modo diferido

1. El **scheduler** ve que la tarea está lista y la encola.
2. Un **worker** la recoge, crea el pod y, en vez de quedarse esperando, la difiere y libera el slot.
3. El **triggerer** vigila el pod hasta que termina.
4. El **scheduler** vuelve a encolar la tarea.
5. Un **worker** la retoma: recoge los logs del pod, lo borra y marca la tarea como correcta o fallida.

Sin modo diferido, el paso 3 lo hace el propio worker consultando el pod cada pocos segundos, con un slot ocupado todo ese tiempo.

### Cosas a tener claras

- El triggerer **no lanza tareas**. Quien decide es el scheduler y quien ejecuta es el worker; el triggerer solo espera.
- El modo diferido solo existe si el operador lo soporta y se activa, normalmente con `deferrable=True`. Los operadores de Databricks y nuestro `LauncherK8SOperator` lo soportan. Un `PythonOperator` normal no, porque su trabajo es ejecutar código, no esperar.
- Sin triggerer, las tareas diferidas se quedarían en `deferred` para siempre.
