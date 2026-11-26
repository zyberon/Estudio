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

## 6. Desarrollo

Las opciones para iterar (rama, overrides con `argocd app set`, `sync --local`, entornos efímeros) y el flujo recomendado para despliegues nuevos y existentes están en [[Argo CD - Flujo de desarrollo con Helm]].
