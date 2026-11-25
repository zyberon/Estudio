---
tags: [aws, eks, iam, kubernetes, irsa, pod-identity]
created: 2026-11-25
fuente: https://claude.ai/artifact/FBNYvhFrsemDZkAY8Swyer
---

# IRSA y Pod Identity

Dos formas de que un pod de EKS obtenga credenciales temporales de un rol de IAM. Las dos se basan en el service account del pod. Cambian dónde se declara el vínculo con el rol y quién lo comprueba.

- IRSA = IAM Roles for Service Accounts
- Pod Identity = EKS Pod Identity
- IRSA usa OIDC, el mismo estándar de [[SSO con Entra ID]], pero aquí el emisor de tokens es el propio cluster

## Qué pasa si no hay ninguna

El SDK o el CLI de AWS buscan credenciales en un orden fijo. Primero miran las variables de entorno que dejan IRSA o Pod Identity. Si no encuentran ninguna, acaban preguntando a los metadatos de la instancia EC2 y usan el rol del nodo, que no tiene los permisos de tu aplicación.

Es lo que pasaba con el init container `s3-dags-init` de Airflow antes de crear las asociaciones (`kubectl logs -n airflow airflow-worker-0 -c s3-dags-init`):

```
An error occurred (AccessDenied) when calling the ListObjectsV2 operation:
User: arn:aws:sts::191550362645:assumed-role/dev-global-karpenter-node/i-0c8813ff8f84ce53d
is not authorized to perform: s3:ListBucket on resource: "arn:aws:s3:::mng-datahub-dev-airflow"
```

## Lo que comparten

- La identidad es el **service account** (namespace y nombre), nunca un pod concreto. Cualquier pod que use ese service account recibe el rol.
- Un webhook de admisión del control plane de EKS (`pod-identity-webhook`) modifica el pod **al crearse**: le inyecta variables de entorno y le monta un token del service account. Un pod que ya existía no cambia, hay que recrearlo.
- El SDK cambia ese token por credenciales temporales del rol y las renueva solo. El código de la aplicación no sabe cuál de las dos se está usando.

## Cómo consigue el pod las credenciales

### IRSA: el pod habla con STS

1. **Kubernetes:** anotas el service account con `eks.amazonaws.com/role-arn`.
2. **Webhook:** al crear el pod inyecta `AWS_ROLE_ARN` y `AWS_WEB_IDENTITY_TOKEN_FILE`, y monta un token con audiencia `sts.amazonaws.com`.
3. **SDK:** llama directamente a STS, `AssumeRoleWithWebIdentity`, con el token.
4. **STS:** valida la firma del token con el proveedor OIDC del cluster y evalúa la trust policy del rol: proveedor, `aud` y `sub`.
5. **STS:** si la trust policy lo permite, devuelve credenciales temporales del rol.

### Pod Identity: el pod habla con el agente del nodo

1. **EKS API:** creas una asociación: cluster, namespace y service account apuntando a un rol.
2. **Webhook:** al crear el pod inyecta `AWS_CONTAINER_CREDENTIALS_FULL_URI` y `AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE`, y monta un token con audiencia `pods.eks.amazonaws.com`.
3. **SDK:** pide credenciales al agente del nodo en `169.254.170.23` y le envía el token.
4. **Agente:** el DaemonSet `eks-pod-identity-agent` llama a la API de EKS Auth, `AssumeRoleForPodIdentity`.
5. **EKS Auth:** valida el token, busca la asociación de ese service account y asume el rol con session tags del cluster, el namespace, el service account y el pod.
6. **Agente:** devuelve las credenciales al SDK y las guarda en caché hasta que caducan.

## Qué aparece dentro del pod

IRSA:

```bash
AWS_ROLE_ARN=arn:aws:iam::191550362645:role/…
AWS_WEB_IDENTITY_TOKEN_FILE=/var/run/secrets/eks.amazonaws.com/serviceaccount/token
AWS_STS_REGIONAL_ENDPOINTS=regional
```

Pod Identity:

```bash
AWS_CONTAINER_CREDENTIALS_FULL_URI=http://169.254.170.23/v1/credentials
AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE=/var/run/secrets/pods.eks.amazonaws.com/serviceaccount/eks-pod-identity-token
```

Con IRSA el rol viaja dentro del pod, en `AWS_ROLE_ARN`. Con Pod Identity el pod no sabe qué rol va a recibir: lo decide EKS al mirar la asociación. Las variables llegan a todos los contenedores del pod, también a los init containers y a los sidecars como `s3-dags-sync`.

## La trust policy del rol

IRSA confía en el OIDC del cluster, con condiciones por service account:

```json
{
  "Effect": "Allow",
  "Principal": {
    "Federated": "arn:aws:iam::191550362645:oidc-provider/oidc.eks.eu-west-1.amazonaws.com/id/CBED49FE…"
  },
  "Action": "sts:AssumeRoleWithWebIdentity",
  "Condition": {
    "StringEquals": {
      "oidc.eks.eu-west-1.amazonaws.com/id/CBED49FE…:aud": "sts.amazonaws.com",
      "oidc.eks.eu-west-1.amazonaws.com/id/CBED49FE…:sub": [
        "system:serviceaccount:airflow:airflow-scheduler",
        "system:serviceaccount:airflow:airflow-worker",
        "system:serviceaccount:airflow:airflow-triggerer"
      ]
    }
  }
}
```

Pod Identity confía en el servicio, igual en todos los roles:

```json
{
  "Effect": "Allow",
  "Principal": {
    "Service": "pods.eks.amazonaws.com"
  },
  "Action": [
    "sts:AssumeRole",
    "sts:TagSession"
  ]
}
```

En IRSA la autorización vive en IAM: cada rol enumera qué clusters y qué service accounts pueden usarlo, y la lista crece con cada uno. En Pod Identity la trust policy no menciona ni clusters ni service accounts, porque quien decide es la asociación. `sts:TagSession` hace falta porque EKS añade session tags al asumir el rol.

## Dónde se declara el vínculo

IRSA: en el service account (values del chart de Airflow), uno por componente:

```yaml
scheduler:
  serviceAccount:
    annotations:
      eks.amazonaws.com/role-arn: arn:aws:iam::191550362645:role/service-role/aws-mng-role-airflow-dev
workers:
  serviceAccount:
    annotations:
      eks.amazonaws.com/role-arn: arn:aws:iam::191550362645:role/service-role/aws-mng-role-airflow-dev
triggerer:
  serviceAccount:
    annotations:
      eks.amazonaws.com/role-arn: arn:aws:iam::191550362645:role/service-role/aws-mng-role-airflow-dev
```

Pod Identity: en la API de EKS (terraform, PR #1287 de mng-terraform):

```hcl
resource "aws_eks_pod_identity_association" "airflow_eks" {
  for_each = toset([
    "airflow-scheduler",
    "airflow-worker",
    "airflow-triggerer",
  ])

  cluster_name    = "eks-data-${var.env}"
  namespace       = "airflow"
  service_account = each.value
  role_arn        = aws_iam_role.airflow_role.arn
}
```

En los dos casos la parte de AWS va en terraform. Con IRSA el YAML solo dice qué rol quiere el service account; si la trust policy no lo permite, STS lo rechaza igual.

## Diferencias

| Aspecto | IRSA | Pod Identity |
| --- | --- | --- |
| Vínculo service account → rol | Anotación en el service account y trust policy del rol | Asociación en la API de EKS |
| Quién autoriza | STS, con la trust policy | EKS Auth, con la asociación |
| Trust policy | Proveedor OIDC del cluster y condiciones `sub` por service account | Genérica: `pods.eks.amazonaws.com` |
| Usar el rol en otro cluster | Añadir a la trust su proveedor OIDC y sus service accounts | Crear otra asociación; la trust no cambia |
| Piezas en el cluster | Webhook y proveedor OIDC registrado en IAM | Webhook y agente en cada nodo (DaemonSet) |
| Session tags | No | Sí: cluster, namespace, service account, nombre y UID del pod. Sirven para condiciones ABAC en las policies |
| Verlo con kubectl | Sí, en la anotación del service account | No, hay que preguntar a EKS (`aws eks list-pod-identity-associations`) |
| Dónde funciona | EKS y otros clusters con OIDC público y el webhook | Solo EKS |

## En eks-data-dev

- El cluster usa Pod Identity: el agente `eks-pod-identity-agent` corre en los 9 nodos, y External Secrets, `s3_copy_service` o `textile_genesis` ya tienen sus asociaciones.
- El proveedor OIDC del cluster también está registrado en IAM, así que IRSA funcionaría, pero no es el patrón del repo.
- Airflow en EKS usa tres asociaciones (`airflow-scheduler`, `airflow-worker` y `airflow-triggerer`) contra el rol de MWAA, `aws-mng-role-airflow-dev`, cuya trust policy admite además `pods.eks.amazonaws.com`. Está en la [PR #1287](https://github.com/bt-advanced-analytics/mng-terraform/pull/1287).
- Los pods que lanza el KubernetesPodOperator usan sus propios service accounts (`launcher-airflow-eks`, `databricks-missing-traces`…) con sus propias asociaciones. No heredan el rol del worker.

## Comprobar qué rol tiene un pod

Qué asociaciones hay en el namespace:

```bash
aws eks list-pod-identity-associations --cluster-name eks-data-dev --namespace airflow
```

Si el webhook ha inyectado las variables. Si no sale nada, el pod se creó sin asociación o antes de que existiera:

```bash
kubectl get pod airflow-worker-0 -n airflow -o yaml | grep -E 'AWS_(CONTAINER|ROLE|WEB)'
```

Con qué identidad llama a AWS. Debe salir `assumed-role/aws-mng-role-airflow-dev/…`. Si sale `dev-global-karpenter-node`, está usando el rol del nodo:

```bash
kubectl exec -n airflow airflow-worker-0 -c s3-dags-sync -- aws sts get-caller-identity
```

Después de crear o cambiar una asociación, recrea los pods para que el webhook la aplique:

```bash
kubectl delete pod -n airflow airflow-worker-0 airflow-triggerer-1
```

## Fuentes

- [EKS Pod Identity](https://docs.aws.amazon.com/eks/latest/userguide/pod-identities.html)
- [IAM roles for service accounts](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)
- Datos del cluster consultados en eks-data-dev el 25/11/2026.
