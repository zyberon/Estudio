---
tags: [argocd, gitops, kubernetes]
created: 2026-11-26
---

# Argo CD - Sync, self-heal y prune

Cuándo sincroniza Argo CD, qué pasa con los cambios hechos a mano en el cluster y qué borra prune.

Relacionado: [[Argo CD - Flujo de desarrollo con Helm]] (cómo iterar sobre un chart sin PR por cada cambio).

## 1. Refresh vs sync

- **Refresh / reconciliación** (`timeout.reconciliation`, por defecto ~3 min, o al instante con webhook de Git): Argo **solo compara** el desired state con el cluster. Nunca aplica nada por sí mismo.
- **Sync**: Argo **aplica** los manifiestos al cluster.

> Bajar el intervalo de reconciliación a 30 s no hace que Argo sincronice más; solo detecta antes.

## 2. Qué dispara un sync

| Configuración | Sincroniza cuando... |
|---|---|
| Sin `automated` | Nunca solo. Marca `OutOfSync` y espera un Sync manual. |
| `automated` + `selfHeal: false` | Cambia Git (commit, revisión, parámetros). **Una vez por revisión.** Ignora el drift del cluster. |
| `automated` + `selfHeal: true` | Cambia Git **o** hay drift en el cluster (te revierte cambios manuales en segundos). |

- `selfHeal` solo tiene efecto dentro de `automated`.
- `selfHeal` decide **cuándo** se sincroniza, no **qué** se aplica.

## 3. Qué pasa con los cambios manuales al sincronizar

Cualquier sync (manual o automático por commit nuevo) reaplica **el manifiesto entero** de cada recurso, no solo lo que cambia en el commit.

- **Campo definido en el manifiesto** → vuelve al valor de Git, aunque el commit no tocara ese campo.
  - Ej.: cambias a mano la imagen o los `resources`; llega un commit que solo toca otra cosa → la imagen/`resources` vuelven a lo de Git.
  - Si el commit sí cambia ese campo → entra el valor del commit.
- **Campo que no está en el manifiesto** → se mantiene.
  - Ej.: el manifiesto define `limits.cpu` y tú añades `requests.memory` a mano → `requests.memory` sobrevive, `limits.cpu` vuelve a Git.
- **Campo que estaba en el manifiesto y el commit lo quita** → se borra del recurso vivo.

Mecánica: por defecto `kubectl apply` con merge a tres bandas (Git actual / cluster vivo / `last-applied-configuration`). Con `ServerSideApply=true` el resultado es parecido, usando field managers. Con `Replace=true` se sustituye el recurso entero y se pierde todo lo manual.

### Casos en los que lo manual sobrevive a un sync

1. El campo no está en el manifiesto.
2. El campo está en `ignoreDifferences` **y** la app tiene `RespectIgnoreDifferences=true` en `syncOptions` (sin esto, `ignoreDifferences` solo oculta el diff en la UI, pero el sync lo pisa). Típico para `replicas` con HPA.
3. El recurso no lleva etiqueta/anotación de tracking de Argo (Argo no lo ve).
4. Sync selectivo: en un Sync manual solo se tocan los recursos marcados.

## 4. Prune

- Borra **recursos enteros** que pertenecen a la app (llevan su tracking) y ya **no están en Git**.
- Compara lo vivo con tracking de la app contra lo que hay ahora en Git. Como el tracking solo lo tienen los recursos que creó Argo, en la práctica: "estaba en Git, ya no está → se borra".
- `automated.prune: false` (por defecto): no borra; la app queda `OutOfSync` con el recurso pendiente de prune hasta un Sync manual con prune.
- Independiente de self-heal: self-heal = cuándo hay sync; prune = si en ese sync se borra lo que sobra.
- Proteger un recurso: anotación `argocd.argoproj.io/sync-options: Prune=false`.

### Recursos creados a mano

- Sin tracking → Argo los ignora, aunque `selfHeal` y `prune` estén a `true`. El tracking es por recurso, no por namespace.
- Pegas:
  - El tracking por defecto es la etiqueta `app.kubernetes.io/instance`, que muchos charts de Helm ya traen. Si tu objeto la lleva con el nombre de una app, Argo lo considera suyo y prune lo borra. (Tracking por anotación evita esto.)
  - Si el **namespace** lo gestiona Argo y se quita de Git con prune → se borra el namespace con todo dentro.
  - `orphanedResources` en el AppProject solo avisa de huérfanos, no borra.

## 5. "Se cae algo" con self-heal a false

- **Se caen los pods** (crash, OOM, nodo muerto): lo arregla Kubernetes (ReplicaSet). Argo muestra `Degraded`/`Progressing` pero sigue `Synced`.
- **Desaparece o se modifica el objeto** (alguien borra el Deployment): Argo lo marca `Missing`/`OutOfSync` y no lo recrea hasta el próximo commit o Sync manual. Justo el caso de self-heal.
- **Lo que está en Git está roto**: sincronizar no arregla nada.

## 6. Casos de uso

Salvo que se diga otra cosa: app con `automated` activado, recursos definidos en el chart/manifiesto de Git.

### 6.1 Cambio la imagen a mano, `selfHeal: false` y no entra ningún commit
**Se queda.** En cada refresh Argo ve el drift y marca `OutOfSync`, pero no sincroniza: el auto-sync solo actúa cuando cambia Git, y una sola vez por revisión.

### 6.2 Lo mismo, pero bajo la reconciliación a 30 s
**Nada cambia.** El refresh solo compara; bajarlo hace que Argo detecte antes, no que sincronice más. Lo que hace que se revierta el drift es `selfHeal: true`, no el intervalo.

### 6.3 Cambio `resources` a mano y llega un commit que toca otra cosa del Deployment
**Se pierde mi cambio.** El commit dispara el sync y el sync reaplica el manifiesto entero del recurso, no solo lo que cambió en el commit. Como `resources` está definido en Git, vuelve al valor de Git. El commit es solo el disparador; da igual qué toque.

### 6.4 Cambio la imagen a mano y el commit trae una imagen nueva
**Gana la del commit.** Mismo motivo: en el sync manda Git.

### 6.5 Añado a mano un campo que no está en el manifiesto
**Sobrevive a cualquier sync.** El apply solo pisa los campos que declara y solo borra los que él puso antes. Ej.: Git define `limits.cpu`; yo añado `requests.memory` → `requests.memory` se queda, `limits.cpu` vuelve a Git. Lo mismo con `replicas` si el manifiesto no lo define, o una anotación propia.

### 6.6 Un commit quita del manifiesto un campo que antes estaba
**Se borra del recurso vivo**, aunque yo lo hubiera modificado a mano: estaba en el último apply de Argo y ya no está en Git.

### 6.7 Quiero que Argo no pise un campo concreto (p. ej. `replicas` con HPA)
`ignoreDifferences` sobre ese campo **y** `RespectIgnoreDifferences=true`. Sin la segunda, solo se oculta el diff en la UI y el sync lo pisa igual.

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas
  syncPolicy:
    syncOptions:
      - RespectIgnoreDifferences=true
```

### 6.8 Alguien le da a Sync a mano (con `selfHeal: false`)
**Igual que un commit:** se reaplica todo y se pierden los cambios manuales en campos de Git. Excepción: sync selectivo (`argocd app sync mi-app --resource apps:Deployment:mi-deploy` o marcando recursos en la UI), que solo toca los recursos elegidos.

### 6.9 Creo objetos a mano en un namespace cualquiera (`selfHeal` y `prune` a `true`)
**No los toca.** Sin etiqueta/anotación de tracking no pertenecen a ninguna app; el tracking es por recurso, no por namespace. Riesgo: si el objeto lleva `app.kubernetes.io/instance: <nombre-de-una-app>` (típico al copiar manifiestos de un chart), Argo lo cree suyo y prune lo borra.

### 6.10 Quito un componente del chart
- `prune: true` → se borra en el siguiente sync.
- `prune: false` → se queda vivo; la app queda `OutOfSync` con el recurso pendiente de prune hasta un Sync manual con prune.
- Para que nunca se borre: anotación `argocd.argoproj.io/sync-options: Prune=false`.

### 6.11 Se quita de Git el namespace que gestiona Argo
Con prune, **se borra el namespace con todo lo de dentro**, incluido lo creado a mano.

### 6.12 Hago `helm template` + `kubectl apply` de un objeto que gestiona Argo
El apply le **quita el tracking** (estaba en el último apply de Argo y no en mi manifiesto) y el objeto queda fuera de la app. En el siguiente sync Argo lo reaplica, le devuelve la etiqueta y lo re-adopta. Pero los objetos **nuevos** que cree así no llevan tracking → prune no los borra → **restos**.

### 6.13 La app apunta a una rama y la rama se borra
Argo no puede generar los manifiestos: app en `Unknown` con `ComparisonError`. **No sincroniza ni hace prune: no se borra nada**, pero la app queda bloqueada hasta volver a apuntar a una revisión que exista. Orden correcto: mergear → `targetRevision: main` → sync → borrar rama.

### 6.14 Borro una app en cascada y tenía un StatefulSet
Se borra todo lo que creó Argo, **pero no los PVC** de `volumeClaimTemplates`: los crea el controlador de Kubernetes, no Argo. Limpiarlos a mano o borrar el namespace si es de pruebas.

## 7. Desarrollo

Las opciones para iterar (rama, overrides con `argocd app set`, `sync --local`, entornos efímeros) y el flujo recomendado para despliegues nuevos y existentes están en [[Argo CD - Flujo de desarrollo con Helm]].
