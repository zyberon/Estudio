---
tags: [argocd, gitops, kubernetes, helm]
created: 2026-11-26
---

# Argo CD - Flujo de desarrollo con Helm

Cómo probar cambios de values de un chart grande (muchas iteraciones) sin una PR por cada prueba y sin dejar restos en el cluster. Hay dos casos: un despliegue nuevo y una app que ya está corriendo.

Relacionado: [[Argo CD - Sync, self-heal y prune]] (cómo funcionan sync, self-heal y prune por debajo).

## Idea principal

Hay que separar dos bucles:

- **Bucle interno** (iterar rápido): sin PR, sin Git, con feedback en segundos. Aquí se prueba.
- **Bucle externo** (GitOps): PR → main → Argo. Aquí solo llega lo que ya funciona.

La regla para no dejar restos es que **todo lo que se cree en el cluster lo cree Argo** (para que lleve tracking y prune lo limpie) **o se cree en algo desechable** (un namespace o un cluster que se borra entero).

```mermaid
flowchart TD
  A[Cambio de values] --> B[Validar en local<br>helm lint / template / diff]
  B --> C{Despliegue nuevo<br>o existente?}
  C -- Nuevo --> D[kind/k3d local<br>o app de pruebas<br>en namespace propio]
  C -- Existente --> E[argocd app diff --local]
  E --> F[Override en la Application<br>argocd app set --values-literal-file]
  D --> G[PR con los values buenos]
  F --> G
  G --> H[Merge a main]
  H --> I[Limpiar: borrar app de pruebas<br>o argocd app unset]
```

## Paso 0 (siempre): validar antes de tocar el cluster

```bash
helm lint ./mi-chart -f values.yaml -f mis-values-dev.yaml
helm template mi-app ./mi-chart -f values.yaml -f mis-values-dev.yaml > render.yaml
```

Para una app que ya existe, ver qué cambiaría respecto a lo que hay vivo, sin aplicar nada:

```bash
argocd app diff mi-app --local ./mi-chart
```

Muchos errores (templates rotos, values mal indentados, nombres de campos) salen aquí sin esperar a un sync.

## Caso A: despliegue nuevo

### A1. Si no depende de AWS: cluster local efímero

`kind` o `k3d` + `helm upgrade --install` a mano, todas las veces que haga falta. Aquí los restos dan igual: al acabar `kind delete cluster` y no queda nada. Es lo más rápido para iterar sobre la estructura del chart.

Limitación: si el chart necesita cosas de EKS (IRSA/Pod Identity, EBS/EFS, ALB, secretos de AWS), el cluster local no sirve para la parte final.

### A2. En el cluster de dev compartido: Application de pruebas en su propio namespace

1. Crear una Application aparte (`mi-app-pruebas`) que apunte al chart en main, con `destination.namespace: mi-app-pruebas` y `CreateNamespace=true`.
2. Iterar sobre los values sin Git:

```bash
argocd app set mi-app-pruebas --values-literal-file mis-values-dev.yaml
argocd app sync mi-app-pruebas
```

   O, si estás cambiando también templates del chart, sincronizar desde disco (requiere auto-sync desactivado y permiso de override):

```bash
argocd app sync mi-app-pruebas --local ./mi-chart
```

3. Cuando funcione: PR con los values definitivos para la Application real.
4. Limpiar: borrar `mi-app-pruebas` en cascada (se lleva todo lo que creó) y el namespace.

Como todo lo crea Argo, no quedan restos.

### A3. Si va a ser habitual en el equipo: entornos por PR (ApplicationSet + Pull Request generator)

Un ApplicationSet con el generador de Pull Requests crea una Application por cada PR abierta (en su propio namespace, por ejemplo `preview-<n>`) y la borra cuando se cierra o se mergea la PR. Cada push a la rama de la PR actualiza su entorno; no hace falta mergear nada para probar.

Pegas:
- Por defecto el generador consulta las PRs cada 30 min (`requeueAfterSeconds: 1800`). Conviene un webhook o bajar el intervalo.
- Hace falta un token del proveedor de Git.
- Los recursos de ámbito cluster (CRDs, ClusterRoles, webhooks) chocan entre copias. El chart tiene que poder desplegarse varias veces en paralelo.

## Caso B: app que ya está corriendo

No cambiar la `targetRevision` ni tocar recursos con `kubectl`. La app sigue apuntando a main todo el rato y los cambios van como override en la propia Application.

1. Ver el impacto antes: `argocd app diff mi-app --local ./mi-chart` (o `helm template` con tus values y comparar).
2. Aplicar los values de prueba como override:

```bash
argocd app set mi-app --values-literal-file mis-values-dev.yaml
argocd app sync mi-app --preview-changes   # enseña el diff y pide confirmación
```

3. Iterar: editar `mis-values-dev.yaml` y repetir.
4. Llevar a Git los values buenos con una PR y mergear.
5. Quitar el override y comprobar que no hay diferencias:

```bash
argocd app unset mi-app --values-literal
argocd app sync mi-app
argocd app diff mi-app   # debería salir vacío
```

Mientras el override está puesto, los commits que entren en main se siguen desplegando con tus values por encima.

### Riesgos en el caso B

- **App-of-apps con self-heal**: si la Application está declarada en Git y la gestiona una app padre con self-heal, el padre verá el override como drift y lo revertirá. Desactivar self-heal en el padre mientras se prueba.
- **Otros dependen de la app**: si romperla molesta a alguien, mejor una copia en otro namespace (A2), siempre que el chart lo permita (ver lo de recursos de ámbito cluster).
- **Los overrides no dejan rastro en Git**: no hay PR ni historial. No olvidar el `unset` al acabar. La UI de Argo marca la app como que tiene parámetros sobrescritos.

### Si aun así se usa una rama

Orden correcto: mergear → poner `targetRevision: main` → sync → borrar la rama. Si se borra la rama antes, Argo no puede generar los manifiestos, la app queda en `Unknown` con `ComparisonError` y **no sincroniza ni hace prune**: no se borra nada, pero la app queda bloqueada hasta que se vuelva a apuntar a main.

## Resumen

| Situación | Cómo iterar | Cómo se limpia |
|---|---|---|
| Nuevo, sin dependencias de AWS | kind/k3d + `helm upgrade --install` | `kind delete cluster` |
| Nuevo, en cluster de dev | Application de pruebas en namespace propio + `app set` / `sync --local` | Borrar la app en cascada + namespace |
| Nuevo, de forma habitual en el equipo | ApplicationSet con Pull Request generator | Automático al cerrar la PR |
| Existente | `app diff --local` + `app set --values-literal-file` sobre la app real | PR con los values + `app unset` |

## Qué evitar

- `kubectl edit` / `kubectl apply` sobre recursos que gestiona Argo: el apply les quita el tracking y lo que crees nuevo no lo limpia prune.
- `helm install` a mano en el cluster compartido: lo que quede no lo ve nadie.
- Cambiar la `targetRevision` de una app existente para probar.

## Fuentes

- [Argo CD - Application sources (subir manifiestos locales)](https://argo-cd.readthedocs.io/en/stable/user-guide/application_sources/)
- [argocd app sync (flags `--local`, `--preview-changes`)](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd_app_sync/)
- [Pull Request generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Pull-Request/)
- [Octopus - Preview environments con Argo CD y Pull Request generator](https://octopus.com/blog/creating-temporary-preview-environments-based-pull-requests-argo-cd)
- [OneUptime - Parameter overrides en Argo CD](https://oneuptime.com/blog/post/2026-02-26-argocd-override-application-parameters/view)
