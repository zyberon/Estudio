---
tags: [airflow, airflow3, poc, helm, argocd, eks, karpenter]
created: 2026-12-09
fuente: https://claude.ai/artifact/SKArDtACG1WMDA22rQQQVh
---

# Airflow - Cómo está montada la POC

Cómo funciona la POC de Airflow 3 en EKS (BD-5993), leída a partir de lo que hay en `data-platform-gitops`: el `values.yaml` del chart oficial y los dos manifiestos que lo acompañan en `dev/airflow-eks`. La idea es tener un Airflow propio en `eks-data-dev` como alternativa a MWAA, aprovechando lo que MWAA ya usa: el bucket de DAGs, el rol de IAM y su configuración.

- Dónde = cluster `eks-data-dev`, namespace `airflow`
- Qué = Airflow 3.2.2 con el chart oficial `apache-airflow/airflow` 1.22.0 y KubernetesExecutor
- Cómo llega = ArgoCD, desde la rama `feature/airflow-eks-argocd`
- URL = `https://airflow-test.eks-data-dev.sys.mango`

Relacionado: [[Airflow - Componentes y modo diferido]] y [[Airflow 3 - DAGs, parseo y base de datos]] (qué hace cada componente), [[Argo CD - Flujo de desarrollo con Helm]], [[IRSA y Pod Identity]], [[SSO con Entra ID]].

## La foto

```mermaid
flowchart LR
  subgraph EKS["eks-data-dev · namespace airflow"]
    API[api-server ×2]
    SCH[scheduler ×2]
    DAGP[dag-processor<br>+ sync de S3]
    TRIG[triggerer ×2]
    TASK[pods de tarea<br>uno por tarea]
  end
  U((Usuario)) -- "HTTPS: NLB + Traefik" --> API
  API -- "login OIDC" --> ENTRA[Entra ID]
  S3[(S3 mng-datahub-dev-airflow<br>dags/ y logs/)] -- "dags/ cada 30 s" --> DAGP
  S3 -- "dags/ al arrancar" --> TASK
  DAGP -- "DAGs serializados" --> RDS[(RDS Postgres<br>metadata)]
  SCH <--> RDS
  API <--> RDS
  TRIG <--> RDS
  SCH -- "crea" --> TASK
  TASK -- "execution API" --> API
  TASK -- "logs/" --> S3
```

Todo Airflow corre dentro del cluster menos los datos: la base de datos es un RDS, y los DAGs y los logs están en S3. No hay webserver, ni workers fijos, ni Celery, ni Redis. Con KubernetesExecutor (`executor` en los values) cada tarea es un pod que se crea al lanzarla y se borra al acabar.

## Cómo llega al cluster

La app de ArgoCD `eks-data-dev-airflow-eks` sale del ApplicationSet `poc-airflow-data-eks` del repo `argocd` y junta dos fuentes:

1. **La carpeta `dev/airflow-eks` de `data-platform-gitops`.** ArgoCD aplica todos sus manifiestos menos el `values.yaml`: los ExternalSecrets y el generador de claves (`externalsecret-metadata.yaml`) y el Middleware de Traefik (`middleware-https.yaml`).
2. **El chart oficial 1.22.0** de `airflow.apache.org`, renderizado con ese `values.yaml`. El release se llama `airflow`, y por eso todo se llama `airflow-*` (`airflow-scheduler`, `airflow-worker`…). De esos nombres dependen las asociaciones de Pod Identity y las anotaciones de Reloader.

ArgoCD no hace `helm install`: renderiza el chart y aplica lo que sale. Por eso los values tienen tres ajustes que con Helm directamente no harían falta:

- **Las migraciones de la base de datos se lanzan en cada sync** (`migrateDatabaseJob` como hook de Sync de ArgoCD). Con el hook de Helm que trae el chart, ArgoCD esperaría a que todo estuviera Healthy para migrar, y los pods esperarían a la migración para arrancar: el sync no acabaría nunca.
- **Las claves internas de Airflow no las genera el chart** (`fernetKeySecretName`, `apiSecretKeySecretName`, `jwtSecretName`). Si las generara él, cambiarían en cada render de ArgoCD. Ver [[#Los secretos]].
- **No hay usuario `admin/admin`** (`createUserJob.enabled: false`). Los usuarios se crean solos al entrar con Entra ID.

El sync es automático con `prune` pero sin `selfHeal`: un cambio hecho a mano en el cluster no se deshace hasta el siguiente sync.

**El namespace es compartido.** En `airflow` ya estaba la app `eks-data-dev-airflow` (carpeta `dev/airflow` del mismo repo), con los secretos y service accounts de los pods que lanza MWAA. Son dos apps distintas en el mismo namespace y sus recursos tienen nombres distintos.

## Qué corre y dónde

| Componente | Réplicas | CPU / memoria | Qué hace en la POC |
|---|---|---|---|
| api-server | 2 | 1 / 2Gi | La UI, la API REST y la execution API con la que hablan las tareas. Es el único con las credenciales de Entra ID. |
| scheduler | 2 | 1 / 2Gi | Decide qué toca ejecutar y crea los pods de tarea. No lee los DAGs del disco: trabaja con lo que hay en la base de datos. |
| dag-processor | 1 | 2 / 4Gi | Lee los DAGs que copia de S3, los parsea y los guarda en la base de datos. |
| triggerer | 2 | 0,5 / 1Gi | Vigila las esperas de las tareas diferidas. |
| statsd | 1 | Lo del chart | Recoge las métricas de los componentes. |
| pod de tarea | Uno por tarea | 0,5 / 1Gi | Ejecuta una tarea y desaparece. |

- **Dos NodePools de Karpenter.** Los componentes fijos van a `default` (`nodeSelector` de la raíz de los values), donde Karpenter consolida: mueve pods para juntar nodos y apagar los que sobran. Los pods de tarea van a `ephemeral` (`nodeSelector` y `tolerations` en `workers.kubernetes`), donde solo retira nodos vacíos, así que nunca mata una tarea a medias para ahorrar. `ephemeral` tiene un taint y solo entra quien lo tolera.
- **Repartidos por zonas.** Las dos réplicas de scheduler, api-server y triggerer prefieren ir a zonas de disponibilidad distintas (`affinity` por `topology.kubernetes.io/zone`), para aguantar la caída de una zona entera. El chart por defecto solo las separa por nodo.
- **Dos api-servers.** En Airflow 3 las tareas no van a la base de datos, hablan con el api-server. Si no hay ninguno disponible, no pueden informar de su estado ni pedir connections y variables.
- **Recursos.** En todo `requests` = `limits`: lo que se reserva es lo que se usa, y Karpenter dimensiona los nodos con eso. Son orientativos. El dag-processor se lleva lo que tenía el scheduler de MWAA (mw1.medium), porque en Airflow 3 parsear es cosa suya.

## El viaje de un DAG

1. **Subes el `.py` a `s3://mng-datahub-dev-airflow/dags/`**, el mismo sitio que lee MWAA. La POC y MWAA ven los mismos DAGs.
2. **El dag-processor lo copia.** Su sidecar `s3-dags-sync` ejecuta `aws s3 sync` cada 30 segundos hacia una carpeta del pod, `/opt/airflow/dags` (`dagProcessor.extraContainers`).
3. **El dag-processor lo parsea.** Mira si hay ficheros nuevos cada 15 minutos (`refresh_interval: 900`) y vuelve a parsear cada fichero cada 5 (`min_file_process_interval: 300`). Guarda el DAG serializado en el RDS. Si el fichero falla al importarse, se guarda el error y sale en la UI.
4. **Aparece pausado.** Airflow crea los DAGs nuevos en pausa, salvo los que digan otra cosa con `is_paused_upon_creation`. Como el bucket es el de MWAA, eso evita que un DAG se ejecute a la vez en los dos sitios.
5. **El scheduler decide que toca** con lo que hay en el RDS y crea un pod para la tarea en el NodePool `ephemeral`.
6. **El pod se prepara.** Su init container `s3-dags-init` copia todos los DAGs de S3, la foto de ese momento. Luego el contenedor `base` importa el `.py` y ejecuta la tarea. No lleva sidecar de sync: con un bucle infinito el pod no acabaría nunca.
7. **Durante la tarea** el pod habla con el api-server por la execution API, con un token firmado por el scheduler. Las connections las saca de las variables `AIRFLOW_CONN_*` que lleva el pod (secret `airflow-connections`, por `extraEnvFrom`) y lo demás se lo pide al api-server. Las credenciales de AWS se las da Pod Identity con el rol de MWAA.
8. **Al acabar** sube el log a `s3://mng-datahub-dev-airflow/logs` (`config.logging`), informa al api-server y el pod se borra. La UI enseña el log leyéndolo de S3.

## Entrar en la UI

1. **DNS.** `airflow-test.eks-data-dev.sys.mango` lo crea external-dns a partir del host del Ingress (`ingress.apiServer.hosts`).
2. **Red.** Entras por el ingress privado `traefik-private`: un NLB que termina el TLS con el certificado de ACM y pasa HTTP a Traefik. El Middleware `airflow-https`, enganchado al Ingress con una anotación, añade `X-Forwarded-Proto: https` para que Airflow sepa que entraste por HTTPS. Sin él, Airflow mandaría a Entra ID una redirect URI `http://` y Entra ID la rechazaría.
3. **Login.** El api-server te manda a Entra ID con el App Registration de Airflow, cuyo client id, secret y tenant le llegan del secret `airflow-entra-id`. Pide los scopes `openid email profile`, y Entra ID te devuelve a `https://airflow-test.eks-data-dev.sys.mango/auth/oauth-authorized/azure`.
4. **Rol.** Con el ID token, FAB crea tu usuario si es la primera vez y te da el rol según el claim `groups`: Admin si estás en «MNG - Airfow - Administración», Viewer si estás en «MNG - Airfow - Espectador» y, si no, solo `Public`, que no ve nada. El rol se recalcula en cada login. Todo esto está en `apiServer.apiServerConfig`.
5. **Sesión.** A partir de ahí Airflow te reconoce con su propia cookie y sus propios JWT, firmados con las claves de `airflow-api-keys`. Entra ID no vuelve a intervenir hasta que caducan.

Qué son el scope y el claim `groups`, en [[SSO con Entra ID#Scopes y claims]].

## Los secretos

Ningún secreto está en git. Los values solo dicen cómo se llaman los Secrets de Kubernetes, y los crea External Secrets con los manifiestos de `externalsecret-metadata.yaml`.

```mermaid
flowchart LR
  SM[(Secrets Manager)] -- "RDS, connections, Entra ID" --> ESO[External Secrets]
  GEN[Generador Password] -- "api-secret-key, jwt-secret" --> ESO
  ESO -- "crea y actualiza" --> KS[(Secrets airflow-*)]
  KS -- "variables de entorno al arrancar" --> AF[api-server, scheduler,<br>dag-processor, triggerer]
  REL[Reloader] -. "vigila" .-> KS
  REL -- "rollout si cambian" --> AF
```

| Secret                 | Para qué                                                                                          | De dónde sale                                                                                   | Cuándo cambia                                      |
| ---------------------- | ------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | -------------------------------------------------- |
| `airflow-metadata-rds` | Conectarse al RDS                                                                                 | Usuario y contraseña de Secrets Manager, con los que el ExternalSecret monta la URL de conexión | Si cambia la contraseña del RDS                    |
| `airflow-connections`  | Las connections, como variables `AIRFLOW_CONN_*` en todos los contenedores, también en las tareas | Secrets Manager, cifrado con sops en mng-terraform                                              | Cuando se añade o cambia una connection en sops    |
| `airflow-entra-id`     | El login con Entra ID                                                                             | Secrets Manager: el App Registration                                                            | Cuando caduca el client secret                     |
| `airflow-api-keys`     | Firmar la cookie de la UI y los JWT de Airflow                                                    | Generado dentro del cluster por External Secrets; no está en AWS                                | Solo, cada unos 6 meses (`refreshInterval: 4380h`) |
| `airflow-fernet-key`   | Cifrar connections y variables en la base de datos                                                | Un `helm install` de antes de pasar a ArgoCD; no está ni en git ni en AWS                       | Nunca                                              |

- **Por qué rotan distinto.** La fernet key no puede rotar sola: si cambia, lo ya cifrado en la base de datos no se puede leer. Las claves de `airflow-api-keys` sí: si cambian, como mucho hay que volver a hacer login y alguna tarea en curso reintenta.
- **Reloader.** Los Secrets llegan como variables de entorno, y un pod no ve el cambio hasta que se reinicia. Reloader, ya instalado en el cluster desde el repo `argocd`, vigila los Secrets que lista la anotación de cada componente (`<componente>.annotations`) y los reinicia cuando cambian. Así todos pasan a la clave nueva en cuanto cambia, en vez de cuando cada pod se reinicie por su cuenta. Durante ese rollout puede fallar alguna tarea y reintentar. Los pods de tarea no lo necesitan: cada uno arranca con el valor de ese momento.

## Lo que se ha traído de MWAA

| De MWAA | En la POC |
|---|---|
| Los DAGs en `s3://mng-datahub-dev-airflow/dags` | El mismo bucket y prefijo. |
| El rol de ejecución de MWAA | El mismo rol, que Pod Identity da al dag-processor y a los pods de tarea. Los DAGs tienen los mismos permisos de AWS. |
| 2 schedulers, cada uno con su triggerer | 2 schedulers y 2 triggerers. |
| El scheduler mw1.medium, que también parseaba | Ese tamaño pasa al dag-processor, que es quien parsea en Airflow 3. |
| Workers de Celery (7 × 7 tareas) | Un pod por tarea, con un máximo de 25 tareas a la vez por scheduler (50 en total, `core.parallelism`). |
| Las `AirflowConfigurationOptions` | La sección `config` de los values: timeouts de importación y parseo, intervalos y reintentos. |
| La custom option `var.environment` | `AIRFLOW__VAR__ENVIRONMENT=dev` en `env`. Ojo: es una opción de configuración, no una Variable (ver abajo). |

## Qué falta

Según la revisión del 9 de diciembre de 2026 (está en la fuente):

- **Los DAGs no cargan.** Solo carga `test_k8s_executor`, que está pausado. El resto falla al importarse por dos motivos: imports de Airflow 2 que no existen en Airflow 3 (`airflow.datasets`, `airflow.operators.dummy`, `airflow.hooks.base_hook`, `airflow.operators.dagrun_operator`, `airflow.contrib`) y Variables que no existen (`environment`, `DB_ACL_*`, `AWS_ACCOUNT`). Lista completa: `kubectl -n airflow exec deploy/airflow-scheduler -c scheduler -- airflow dags list-import-errors`.
- **`AIRFLOW__VAR__ENVIRONMENT` no es una Variable.** Con dos guiones bajos es la opción `[var] environment` del `airflow.cfg`, que es como MWAA pasaba sus custom options. Los DAGs que hacen `Variable.get("environment")` fallan: haría falta `AIRFLOW_VAR_ENVIRONMENT`, con un guion bajo, o crear la Variable.
- **Pod Identity incompleto.** Solo tienen credenciales el dag-processor y los pods de tarea. Faltan el api-server, que lee los logs de S3, y el triggerer, que los escribe. Además, la política del rol de MWAA solo deja escribir en `dags/kubernetes/*` y `config/monitoring/*` del bucket: hay que comprobar que las tareas pueden escribir en `logs/`.
- **La fernet key no está respaldada.** Si se borra el Secret, las connections y variables cifradas en el RDS se pierden. Hay que guardarla en Secrets Manager y crearla con un ExternalSecret sin rotación.
- **Restos de la instalación con Celery.** Quedan los PVC `logs-airflow-worker-0` y `redis-db-airflow-redis-0`, que ya no usa nadie.
- **Antes de llevarla a otros entornos:** que el ApplicationSet apunte a la rama principal y no a la de la POC, decidir si se activa `selfHeal`, ajustar los recursos con el consumo real y quitar el log de claims de `MangoSecurityManager`. Y tener en cuenta que `/auth/token` sigue aceptando usuarios con contraseña de la base de datos.
