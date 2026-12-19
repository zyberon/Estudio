---
tags: [kubernetes, linux, cpu, memoria, rendimiento]
created: 2026-12-19
---

# CPU, RAM y disco en un pod

Qué es cada recurso, cómo se relacionan y qué le pasa a cada uno cuando sube el tráfico.

- La **CPU** es tiempo de procesador: se reparte por turnos
- La **RAM** es espacio: guarda el estado de la aplicación mientras corre
- El **disco** guarda ficheros. El del pod se pierde con él, salvo que montes un volumen persistente

[[#La analogía del restaurante|Restaurante]] · [[#Los tres recursos|Recursos]] · [[#De qué se compone la memoria|Memoria]] · [[#Qué pasa cuando sube el tráfico|Tráfico]] · [[#Qué significa el % de CPU|% de CPU]] · [[#RAM y caché|Caché]] · [[#Qué poner en el pod|Configuración]]

## La analogía del restaurante

| Restaurante | Pod |
| --- | --- |
| Clientes que entran | Peticiones por segundo |
| Cocineros | CPU |
| Mesas ocupadas | RAM de las peticiones en curso (in-flight) |
| El local: cocina, muebles, carta | Memoria fija: programa, librerías, configuración |
| Lo que tarda un cliente en comer e irse | Latencia |
| Despensa | Disco |

Las mesas ocupadas no dependen de los clientes de todo el día. Dependen de cuántos entran y de cuánto se queda cada uno. Cuando un cliente se va, su mesa queda libre: cuando una petición responde, libera su memoria.

- **Más clientes y cocineros de sobra:** nadie espera más, pero hay más mesas ocupadas.
- **La cocina no da abasto:** los clientes se quedan más rato y siguen entrando otros. Se llenan todas las mesas, aunque entre la misma gente por minuto.

> [!important] Más CPU = más cosas en paralelo
> Tener más CPU disponible permite atender más peticiones a la vez sin que se retrasen. No hace que cada una termine antes, salvo que estuviera esperando CPU o que reparta su trabajo en varios hilos.

## Los tres recursos

| | CPU | RAM | Disco del pod |
| --- | --- | --- | --- |
| Qué es | Tiempo de procesador | Espacio de trabajo | Ficheros en el disco del nodo |
| En k8s | `cpu` | `memory` | `ephemeral-storage` |
| Unidad | `1` = un núcleo, `500m` = medio | `256Mi`, `1Gi` | `1Gi` |
| Al pasar el límite | Va más lento (throttling) | Muere (`OOMKilled`) | Se expulsa el pod (`Evicted`) |
| Sin declarar nada | Sin límite | Sin límite | Sin límite |

La CPU se puede quitar a un proceso y devolvérsela después. La memoria ocupada no se le puede quitar sin romperlo, por eso uno se frena y el otro muere.

> [!warning] `memory` no es el disco del pod
> `memory` es solo RAM. Un fichero escrito en `/tmp` va al disco del nodo y se pierde con el contenedor. Para conservar datos hace falta un volumen persistente (`PersistentVolumeClaim`, en EKS un EBS o un EFS), que no cuenta ni para `memory` ni para `ephemeral-storage`.

## De qué se compone la memoria

**memoria = fija + in-flight + acumulada**

| Parte | Qué incluye | De qué depende | En la gráfica |
| --- | --- | --- | --- |
| Fija | Programa, librerías, configuración | De nada, está siempre | Línea plana |
| In-flight | Lo que ocupa cada petición mientras se atiende | De las peticiones **simultáneas** | Sube y baja con el tráfico |
| Acumulada | Cachés internas, sesiones en RAM, memory leaks | De todo lo que ha pasado | Sube poco a poco |

Una caché con tamaño máximo acaba estabilizándose. Un leak sigue subiendo hasta el `OOMKilled`.

En Java o Python la memoria puede no bajar del todo tras un pico, porque el proceso se la queda reservada para reutilizarla.

## Qué pasa cuando sube el tráfico

**simultáneas = peticiones por segundo × segundos que tarda cada una**

Ejemplo con 200 MB de memoria fija y 1 MB por petición:

| Situación | Cálculo | In-flight | Total |
| --- | --- | --- | --- |
| Normal | 100/s × 0,1 s = 10 a la vez | 10 MB | 210 MB |
| Doble de tráfico, CPU de sobra | 200/s × 0,1 s = 20 a la vez | 20 MB | 220 MB |
| Mismo tráfico, pero más lento | 100/s × 2 s = 200 a la vez | 200 MB | 400 MB |

Con el doble de tráfico, la CPU sube más o menos al doble y la memoria total solo un 5 %. Se duplica la parte in-flight, pero es pequeña al lado de la fija, y por eso la gráfica se ve casi plana.

### Cuando la CPU llega al tope

Si llegan 100 peticiones por segundo y solo se pueden terminar 80, cada segundo se quedan 20 esperando. En un minuto son 1.200 acumuladas, unos 1,2 GB. No avanzan, pero siguen ocupando su sitio en RAM.

CPU al límite → cada petición tarda más → se acumulan → sube la memoria → `OOMKilled`

El pod muere por memoria, pero el origen era la CPU. Se evita:

- Limitando las peticiones que acepta a la vez cada pod
- Poniendo timeouts
- Escalando antes de llegar al tope

El autoescalado (HPA) suele ir por CPU porque sigue bien al tráfico, al subir y al bajar. La memoria no siempre baja al añadir pods.

## Qué significa el % de CPU

Un pod al 60 % ha usado el 60 % del tiempo de CPU que tenía y el resto ha estado parado. Es la media de un rato: en cada instante, un núcleo está ejecutando algo o no. Es un cocinero que ha cocinado 36 minutos de la última hora.

Siempre hay que preguntar **60 % de qué**. Para un pod que gasta 300m:

| Respecto a | Ejemplo | Para qué sirve |
| --- | --- | --- |
| Request | `250m` → 120 % | Es lo que usa el HPA. Puede pasar de 100 |
| Límite | `500m` → 60 % | Dice si estás cerca del throttling. El tope es 100 |
| Nodo | 4 núcleos → 7,5 % | Lo que gasta de la máquina entera |

### Por qué se tarda más si el trabajo es el mismo

**lo que tarda una petición = trabajo + espera**

El trabajo de CPU de cada petición no cambia. Lo que crece es la espera, porque la CPU está ocupada con otras. Además, la CPU las suele ir alternando, así que muchas están empezadas y en pausa, con sus datos ya cargados en RAM.

### Espaciadas o de golpe

60 peticiones de 10 ms en un segundo, con un núcleo. Son 600 ms de trabajo, así que la CPU marca 60 % en los dos casos:

| | Espaciadas (una cada 16 ms) | De golpe (todas en el ms 0) |
| --- | --- | --- |
| Espera | Ninguna | Cada una espera a las de delante |
| Tarda la primera | 10 ms | 10 ms |
| Tarda la última | 10 ms | 600 ms |
| A la vez, como mucho | 1 | 60 |
| Pico in-flight (1 MB cada una) | 1 MB | 60 MB |
| CPU | 60 % | 60 % |

Es la cola del súper: 60 personas repartidas durante la hora pasan sin esperar. Si llegan juntas, la última espera a las 59 de delante, y la cajera ha trabajado lo mismo.

> [!tip] Limitar la concurrencia protege la memoria
> Si la app atiende 10 a la vez y deja las otras 50 en cola sin empezar, gasta unos 10 MB en vez de 60. Es tener a la gente esperando en la puerta en vez de ocupando mesa. Si el cuello de botella es la CPU, no se pierde velocidad.

### Menos del 100 % no significa a tiempo

Por debajo del 100 % del límite, el pod normalmente ha podido **con todo**, pero no necesariamente **a tiempo**. La media engaña cuando:

- El tráfico llega a golpes, como en la tabla de arriba
- La app usa un solo hilo: con 2 núcleos se queda en el 50 % aunque esté saturada
- La espera no es de CPU: con una base de datos lenta, las peticiones se acumulan con la CPU al 10 %

Para saber si responde a tiempo se mira la latencia (p95 o p99, no la media) y el throttling (`container_cpu_cfs_throttled_periods_total`).

### A qué % tenerlo en producción

Puntos de partida. Lo que manda es la latencia en una prueba de carga.

| Recurso | Objetivo |
| --- | --- |
| CPU, app web normal | 60-70 % del request |
| CPU, tráfico a golpes o arranque lento (Java) | 50-60 % del request |
| CPU, tráfico estable y arranque rápido | 70-80 % del request |
| CPU, procesos batch | Cerca del 100 % |
| Memoria | Menos del 80 % del límite, mirando el **pico** de varios días |

- Cuenta con perder réplicas: con 3 pods al 70 %, si cae uno, los otros dos pasan al 105 % del request.
- Un pod siempre al 10 % reserva CPU que nadie más puede pedir. Toca bajar el request.
- Un golpe de medio segundo puede causar un `OOMKilled` sin verse en la gráfica, porque las métricas se suelen recoger cada 15-60 s.

## RAM y caché

Para saber si un dato en RAM es caché: **si lo borro, ¿lo puedo recuperar de otro sitio?**

- **Sí:** es una caché. Solo se pierde velocidad. Es el caso de la page cache, donde Linux guarda lo que se lee del disco y lo que está pendiente de escribir en él (esto último hay que volcarlo al disco antes de liberarlo).
- **No:** es el original. Variables, conexiones abiertas o la petición en curso solo existen en RAM.

El kernel puede liberar la page cache cuando falta memoria. La de los procesos no (sin swap), y por eso existe el `OOMKilled`.

De más rápido y pequeño a más lento y grande: caché de la CPU (L1, L2, L3) → RAM → disco. La CPU nunca trabaja directamente sobre el disco, todo pasa antes por la RAM.

### Stateless

Un pod es stateless si al borrarlo no se pierde nada que importe. No basta con que no tenga EBS: una app que guarda las sesiones en su RAM es stateful. Se arregla sacando ese estado fuera, por ejemplo a Redis o a una base de datos.

## Qué poner en el pod

```yaml
resources:
  requests:
    cpu: 250m        # garantizado; el scheduler lo usa para elegir nodo
    memory: 256Mi
  limits:
    memory: 512Mi    # fija + in-flight en el peor pico + cachés + margen
```

Los valores son de ejemplo. Es habitual no poner límite de CPU, para que el pod aproveche la que sobre en el nodo.

```bash
kubectl top pod mi-pod --containers     # CPU y RAM que usa ahora (necesita metrics-server)
kubectl describe pod mi-pod             # requests, límites y si murió por OOMKilled
kubectl exec mi-pod -- df -h            # discos que ve el contenedor
```

## Resumen

- CPU es tiempo, RAM es espacio
- Más CPU permite más peticiones en paralelo, no que cada una acabe antes
- En memoria cuentan las peticiones simultáneas, no las totales
- Con más tráfico y CPU de sobra solo sube la parte in-flight
- Si la CPU se satura, las peticiones se acumulan y la memoria se dispara
- Lo que tarda una petición es trabajo + espera. El trabajo no cambia, la espera sí
- Con la misma CPU media, un golpe de tráfico gasta mucha más memoria que el mismo tráfico repartido
- La CPU dice cuánto margen queda. Si responde a tiempo lo dice la latencia

Relacionado: [[LFCS - Cheatsheet#2. Diagnóstico rápido|comandos de diagnóstico en Linux]]
