---
tags: [cba, backstage, summary]
---

# Certified Backstage Associate (CBA)

Resumen del curso de preparación de KodeKloud, ordenado por los dominios del examen.

1. Qué es el CBA|Formato del examen|Dominios y pesos|Development Workflow|Infrastructure|Catalog|Customizing|Software Templates|TechDocs y Search|Estructura del curso|Plan de estudio

Notas propias basadas en las notas públicas de las lecciones del curso (notes.kodekloud.com). Diagramas hechos para este resumen.

# 1. Qué es el CBA

El CBA (Certified Backstage Associate) es el examen que certifica que sabes montar, configurar y personalizar Backstage, el framework para portales internos de desarrollo. Este resumen sigue el [curso Certified Backstage Associate (CBA) de KodeKloud](https://learn.kodekloud.com/courses/certified-backstage-associate-cba), impartido por Sanjeev Thiyagarajan: 44 lecciones en 7 secciones.

Según la [introducción del curso](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Introduction/Course-Introduction/page.md), está pensado para quien quiere mejorar la experiencia de desarrollo en su organización, aprobar el CBA y pasar de principiante a usuario solvente de Backstage. No pide requisitos previos formales: el primer paso es copiar unos ficheros de ejemplo a tu directorio de trabajo.

El enfoque es práctico: cada módulo trae labs para experimentar y equivocarse, y el bloque final de preparación incluye ejercicios, preguntas tipo examen y un checklist de preparación.

# 2. Formato del examen

Es un examen teórico de 90 minutos, tipo test con una sola respuesta correcta y sin labs ni terminal, según la lección [Exam Overview](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Introduction/Exam-Overview/page.md) del curso.

| Dato | Valor |
| --- | --- |
| Duración | 90 minutos |
| Modalidad | Online, supervisado (proctored) |
| Tipo de pregunta | Test, una única respuesta correcta |
| Parte práctica | Ninguna: sin labs ni tareas en terminal |
| Validez | 2 años |

El curso no indica precio, número de preguntas ni nota de corte; consúltalos en la [ficha oficial de la Linux Foundation](https://training.linuxfoundation.org/certification/certified-backstage-associate-cba/) antes de reservar.

# 3. Dominios y pesos

Customizing Backstage es el dominio que más pesa (32%), seguido de Development Workflow (24%). Pesos y competencias salen de la lección Exam Overview; la última columna indica qué secciones del curso los trabajan.

| Dominio | Peso | Competencias según el curso | Secciones del curso |
| --- | --- | --- | --- |
| Customizing Backstage | 32% | Plugins frontend vs backend; crear y personalizar plugins; modificar código React; componentes Material UI; temas | Customization & Plugins |
| Backstage Development Workflow | 24% | `create-app` y dev servers locales; compilar con TypeScript; dependencias con npm y Yarn; contenerizar con Docker | Backstage Basics; Production Backstage (Docker) |
| Backstage Infrastructure | 22% | Componentes del framework y `app-config.yaml` por entornos; despliegue en producción (orquestación, reverse proxy, estáticos); arquitectura cliente-servidor | Backstage Basics; Production Backstage |
| Backstage Catalog | 22% | Propósito del catálogo; poblarlo con descriptores YAML; anotaciones y locations manuales o automáticas; troubleshooting e ingesta automática | Catalog; Templates; TechDocs & Search |

El curso recomienda repartir el estudio según estos pesos, con más tiempo para Customizing y Development Workflow.

# 4. Dominio 1 · Backstage Development Workflow (24%)

Lo que se evalúa es si sabes crear una app con `create-app`, arrancarla en local, compilarla con TypeScript, gestionar dependencias con Yarn y empaquetarla en Docker. Basado en las lecciones [Creating Backstage Instance](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Backstage-Basics/Creating-Backstage-Instance/page.md) y [Docker Deployment](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Production-Backstage/Docker-Deployment/page.md).

## Requisitos y creación de la app

- Node.js 18.12 o superior (KodeKloud trabaja con 18 y 20, gestionados con `nvm`). Con una versión menor el scaffolding falla.
- Yarn como gestor de dependencias. Con `nvm`, los paquetes globales van por versión de Node: si cambias de versión, reinstala Yarn.
- `npx` (viene con npm) lanza el scaffolder.

```bash
npx @backstage/create-app@latest   # crea el proyecto
cd backstage
yarn dev                           # arranca frontend y backend a la vez
```

- Frontend (webpack dev server) en el puerto 3000; backend en el 7007.
- El dev server escucha en `localhost`. Para acceder desde fuera: bind a `0.0.0.0`, túnel SSH o reverse proxy, y actualizar `baseUrl`.

## Estructura del monorepo

Una app de Backstage es un monorepo de Yarn workspaces (`packages/*` y `plugins/*`).

| Ruta | Qué contiene |
| --- | --- |
| `app-config.yaml`, `app-config.local.yaml` | Configuración base y overrides locales |
| `packages/app` | Frontend React; punto de entrada `src/index.tsx`, monta en el `div#root` de `public/index.html` |
| `packages/backend` | Backend Node, su `Dockerfile` y dependencias como `pg` |
| `plugins/*` | Cada plugin propio, como paquete independiente |

Scripts clave del `package.json` raíz: `dev`, `start` (solo app), `start-backend`, `build:backend`, `tsc`, `clean` y `test` (estos dos con `backstage-cli`).

## TypeScript y dependencias

- `yarn tsc` comprueba tipos y genera las declaraciones; hay que pasarlo antes de construir el backend.
- Las dependencias se añaden al workspace concreto, no a la raíz, p. ej. `yarn --cwd packages/app add <paquete>` o `yarn --cwd packages/backend add <paquete>`.
- En CI se usa `yarn install --immutable` para no tocar el `yarn.lock`.

## Imagen Docker del backend

El `Dockerfile` generado en `packages/backend` no compila: empaqueta artefactos construidos antes en el host o en CI.

```bash
yarn install --immutable
yarn tsc
yarn build:backend   # genera dist/bundle.tar.gz y dist/skeleton.tar.gz
DOCKER_BUILDKIT=1 docker build -f packages/backend/Dockerfile -t backstage:latest .
```

- Imagen base `node:20-bookworm-slim`, se ejecuta como usuario no root `node`.
- Requiere BuildKit (usa `--mount=type=cache`). En CI vale kaniko o buildah.
- Primero copia `skeleton.tar.gz` y ejecuta `yarn workspaces focus --all --production` para cachear la capa de dependencias; después copia `bundle.tar.gz` y los `app-config*.yaml`.
- Arranca con `node packages/backend --config app-config.yaml --config app-config.production.yaml`.
- Variables: `NODE_ENV=production` y `NODE_OPTIONS="--no-node-snapshot"` (necesaria en Node 20 para el Scaffolder).
- El build se lanza desde la raíz del repo para que `packages/backend/dist` entre en el contexto.

# 5. Dominio 2 · Backstage Infrastructure (22%)

Aquí entran la arquitectura cliente-servidor, la configuración por capas y lo necesario para producción: PostgreSQL, autenticación real y despliegue en contenedor. Basado en las lecciones [Backstage Architecture](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Backstage-Basics/Backstage-Architecture/page.md), [Backstage Configuration](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Backstage-Basics/Backstage-Configuration/page.md), [Postgres Database](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Production-Backstage/Postgres-Database/page.md) y [Authentication](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Production-Backstage/Demo-Authentication/page.md).

## Arquitectura

![[cba-diagram-01.svg]]

*El frontend de un plugin llama a su parte backend por HTTP; el backend guarda los secretos y habla con la base de datos y las APIs externas.*

- Frontend (`packages/app`): app React en el navegador que une las UIs de todos los plugins; usa Material UI.
- Backend (`packages/backend`): servidor Node que agrega los endpoints de todos los plugins backend.
- Plugins: la unidad de funcionalidad. Cada uno tiene parte frontend, backend opcional o ambas, y su propia ruta (`/catalog` para el catálogo, `/lighthouse` para auditorías Lighthouse).
- Hace falta plugin backend para lógica de servidor, secretos, acceso a BD o llamadas seguras a terceros. Ejemplo: el frontend de GitLab llama a su backend, que llama a la API de GitLab y devuelve datos ya procesados.

## Configuración por capas

| Fichero | Uso | ¿Se commitea? |
| --- | --- | --- |
| `app-config.yaml` | Base común a todos los entornos | Sí |
| `app-config.local.yaml` | Overrides de desarrollo local | No si lleva secretos |
| `app-config.production.yaml` | Overrides de producción, con secretos por variables de entorno | Sí, sin secretos |

- Se carga primero la base y los overrides se fusionan encima: sustituyen solo las claves que repiten, el resto se hereda.
- En producción los ficheros se pasan explícitamente con `--config` (ver la imagen Docker).
- Sustitución de variables: `baseUrl: "https://${HOST}"` se resuelve en tiempo de ejecución.
- La configuración se lee al arrancar: tras cambiarla hay que reiniciar.
- Secciones típicas: `app` (title, baseUrl), `organization`, `backend` (baseUrl, listen.port, cors, csp, database), `integrations`, `proxy`, `auth`, `catalog`, `techdocs`.

```yaml
backend:
  baseUrl: http://localhost:7007
  listen:
    port: 7007
  cors:
    origin: http://localhost:3000
    methods: [GET, HEAD, PATCH, POST, PUT, DELETE]
    credentials: true
```

## Base de datos

Por defecto Backstage usa SQLite en memoria y todo se pierde al reiniciar. En producción se usa PostgreSQL (cliente `pg`, puerto 5432 por defecto):

```yaml
backend:
  database:
    client: pg
    connection:
      host: ${POSTGRES_HOST}
      port: ${POSTGRES_PORT}
      user: ${POSTGRES_USER}
      password: ${POSTGRES_PASSWORD}
```

También vale una cadena de conexión (`connection: ${DATABASE_URL}`). Credenciales siempre en variables o gestor de secretos, TLS en conexiones remotas y backups probados.

## Autenticación

Una app nueva trae el proveedor `guest`, que deja entrar a cualquiera; en producción hay que sustituirlo (GitHub, Google, Auth0, OneLogin, OIDC/SAML...). Pasos con GitHub:

1. Instalar el módulo: `yarn --cwd packages/backend add @backstage/plugin-auth-backend-module-github-provider`.
2. Registrarlo en `packages/backend/src/index.ts` con `backend.add(...)` junto a `@backstage/plugin-auth-backend`.
3. Configurar `auth.providers.github.<entorno>` con `clientId`, `clientSecret` y un `signIn.resolver`.
4. Añadir el proveedor al `SignInPage` del frontend con `githubAuthApiRef`.

```yaml
auth:
  environment: development
  providers:
    github:
      development:
        clientId: ${AUTH_GITHUB_CLIENT_ID}
        clientSecret: ${AUTH_GITHUB_CLIENT_SECRET}
        signIn:
          resolvers:
            - resolver: usernameMatchingUserEntityName
```

> [!important] Punto de examen
> Autenticar no basta. El resolver tiene que encontrar una entidad `User` en el catálogo; si no existe, falla con "unable to resolve user identity". Se soluciona creando el `User` o importando usuarios y grupos con un proveedor de org (`githubOrg`, LDAP, Active Directory, SCIM...).

## Producción

- No expongas los dev servers: sirve el build detrás de un reverse proxy con TLS.
- Despliegue típico: imagen Docker en un registry y Kubernetes, ECS o similar.
- Las migraciones de BD se ejecutan antes de arrancar y forman parte del pipeline.

# 6. Dominio 3 · Backstage Catalog (22%)

El Software Catalog es el registro central de todo lo que tiene una organización (servicios, APIs, recursos, equipos), descrito en YAML junto al código. Hay que saber escribir entidades, relacionarlas, registrarlas a mano o con ingesta automática y arreglar fallos de ingesta. Basado en la sección Catalog del curso: [What is an Entity](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Catalog/What-is-an-Entity/page.md), [Demo Working with Users, Groups, Domains, Systems](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Catalog/Demo-Working-with-UsersGroupsDomainsSystems/page.md), [Relationships](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Catalog/Relationships/page.md), [Demo Registering a Component](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Catalog/Demo-Registering-a-Component/page.md), [Demo API Entity](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Catalog/Demo-API-Entity/page.md), [Demo Integrations Entity Provider](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Catalog/Demo-Integrations-Entity-Provider/page.md) y [Demo Integrations Org Data](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Catalog/Demo-Integrations-Org-Data/page.md).

## Estructura de una entidad

Toda entidad tiene cuatro campos: `apiVersion` (`backstage.io/v1alpha1`), `kind`, `metadata` (name, description, labels, annotations, tags, links) y `spec` (depende del kind). Lo recomendado es guardar `catalog-info.yaml` en la raíz del repo que describe.

```yaml
apiVersion: backstage.io/v1alpha1
kind: Component
metadata:
  name: auth-service
  description: Servicio de autenticación
  annotations:
    github.com/project-slug: mi-org/auth-service
    backstage.io/techdocs-ref: dir:.
  tags: [javascript]
spec:
  type: service
  lifecycle: production
  owner: group:auth-team
  system: user-management
  providesApis: [auth-api]
```

- `spec.type` es texto libre (`service`, `website`, `library`, `package`...): conviene que el equipo acuerde una taxonomía.
- `lifecycle` indica la fase (el curso usa `production`).
- `owner` debe apuntar a un `Group` o `User` existente; si no, la página muestra un aviso de relación rota. Por defecto se interpreta como grupo; para una persona, prefijo `user:`.
- `metadata.name` es el identificador único que usan las referencias entre entidades.
- Annotations = metadatos que leen los plugins (`github.com/project-slug`, `backstage.io/techdocs-ref`); labels = pares clave-valor; tags = palabras sueltas.

## Kinds del catálogo

| Kind | Qué representa |
| --- | --- |
| `Component` | Software: servicio, web, librería, paquete |
| `API` | Contrato que expone un componente (en el curso, tipo `openapi`) |
| `Resource` | Infraestructura que un componente necesita: BD, bucket, cluster |
| `System` | Agrupación de componentes, APIs y recursos que forman un producto |
| `Domain` | Agrupación de sistemas por área de negocio |
| `Group` | Equipo o unidad organizativa |
| `User` | Persona |
| `Location` | Puntero a otros ficheros de entidades |
| `Template` | Plantilla del Scaffolder (Software Templates) |

Ejemplo del curso con Domain, System y Resource encadenados:

```yaml
apiVersion: backstage.io/v1alpha1
kind: Domain
metadata:
  name: user-management
spec:
  type: product-area
  owner: guests
  subdomainOf: ecommerce
---
apiVersion: backstage.io/v1alpha1
kind: System
metadata:
  name: authentication-authorization
spec:
  owner: guests
  domain: user-management
---
apiVersion: backstage.io/v1alpha1
kind: Resource
metadata:
  name: auth-db
spec:
  type: database
  owner: guests
  system: authentication-authorization
```

![[cba-diagram-02.svg]]

*Cada flecha sale de la entidad que declara el campo y apunta a la entidad referenciada.*

## Relaciones

Se declaran en un lado y Backstage muestra la relación inversa en el otro.

| Campo en `spec`        | Dónde                    | Relación que genera                                              |
| ---------------------- | ------------------------ | ---------------------------------------------------------------- |
| `owner`                | Casi todos los kinds     | `ownedBy` / `ownerOf` (grupo por defecto; `user:` para personas) |
| `system`               | Component, API, Resource | `partOf` / `hasPart`                                             |
| `domain`               | System                   | `partOf` / `hasPart`                                             |
| `subdomainOf`          | Domain                   | Dominio dentro de otro                                           |
| `providesApis`         | Component                | `providesApi` / `apiProvidedBy`                                  |
| `consumesApis`         | Component                | `consumesApi`                                                    |
| `dependsOn`            | Component, Resource      | `dependsOn` (p. ej. `resource:auth-db`)                          |
| `memberOf` / `members` | User / Group             | `memberOf` / `hasMember`                                         |
| `parent` / `children`  | Group                    | `childOf` / `parentOf`                                           |
|                        |                          |                                                                  |
![[Pasted image 20261203010631.png]]
Una API puede llevar su definición inline (`definition: |`) o apuntar a un fichero con `$text: <url>`. Para leer URLs externas el host debe estar en `backend.reading.allow`; si no, salta `NotAllowedError`.

## Registro de entidades

| Método | Cómo | Cuándo |
| --- | --- | --- |
| Location `file` | `catalog.locations` con `type: file` (ruta relativa a `packages/backend`) | Demos y ejemplos locales |
| Location `url` | `catalog.locations` con `type: url` a un `catalog-info.yaml` remoto | Repos de producción |
| UI | Create → Register Existing Component, pegando la URL | Altas puntuales sin tocar config |
| Software Templates | El Scaffolder genera y registra el `catalog-info.yaml` | Proyectos nuevos |
| Entity providers | Escanean GitHub, GitLab, S3, LDAP... con un `schedule` | Ingesta masiva automática |

```yaml
catalog:
  rules:
    - allow: [Component, System, API, Resource, Location]
  locations:
    - type: url
      target: https://github.com/mi-org/auth-service/blob/main/catalog-info.yaml
    - type: file
      target: ../../examples/template/template.yaml
      rules:
        - allow: [Template]
  providers:
    github:
      miOrg:
        organization: 'mi-org'
        catalogPath: '/catalog-info.yaml'
        filters:
          branch: 'main'
          repository: '.*'
        schedule:
          frequency: { minutes: 20 }
          timeout: { minutes: 2 }
```

- `rules` global define qué kinds se aceptan; un `rules` dentro de una location lo sobrescribe para esa location.
- El provider de GitHub requiere `yarn --cwd packages/backend add @backstage/plugin-catalog-backend-module-github`, registrarlo con `backend.add(import(...))` y un token en `integrations.github`.
- Usuarios y grupos se importan con proveedores de org (`githubOrg`, LDAP, SSO o un sistema de RRHH) en vez de crearlos a mano.

Para importar usuarios y grupos de una organización de GitHub, el curso instala `@backstage/plugin-catalog-backend-module-github-org`, lo registra con `backend.add(import(...))` y configura:

```yaml
catalog:
  providers:
    githubOrg:
      - id: production
        githubUrl: https://github.com
        orgs: ['shopping-hub']
        schedule:
          initialDelay: { seconds: 30 }
          frequency: { hours: 1 }
          timeout: { minutes: 50 }
```

El token de `integrations.github` necesita el scope `read:org` (sin él no se importa nada) y opcionalmente `read:user`. Los miembros salen como `User`, los teams como `Group` y los teams anidados como grupos hijos.

## Troubleshooting de ingesta

- La entidad no aparece: ¿se reinició el backend? ¿la ruta `file` es correcta desde `packages/backend`?
- Kind rechazado: no está en el `allow` de `rules`.
- Aviso de relación rota: el `owner` u otra entidad referenciada no existe en el catálogo.
- Cambios que no se ven: el catálogo refresca por intervalo; usa "Refresh" en la entidad o espera.
- El provider no importa nada: revisa los logs del backend, los permisos del token, el `catalogPath` y la rama.
- "Unregister entity" elimina la location que se usó para importarla.

# 7. Dominio 4 · Customizing Backstage (32%)

Es el dominio con más peso: plugins frontend y backend, instalar plugins de la comunidad, crear uno propio y cambiar la UI (temas, sidebar) tocando el código React con Material UI. Basado en la sección Customization & Plugins del curso: [Plugins](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Customization-Plugins/Plugins/page.md), [Demo Community Plugins](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Customization-Plugins/Demo-Community-Plugins/page.md), [Creating Your Own Plugin](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Customization-Plugins/Creating-Your-Own-Plugin/page.md), [Demo Customizing UI Theme](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Customization-Plugins/Demo-Customizing-UI-Theme/page.md) y [Demo Customizing UI Part 2](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Customization-Plugins/Demo-Customizing-UI-Part-2/page.md).

## Qué es un plugin

Un plugin es un paquete aislado que añade o modifica funcionalidad o integra un sistema externo. Hasta lo básico (Catalog, Software Templates, TechDocs, Search) son plugins: el servidor es una capa fina sobre los plugins backend y la app, una capa fina sobre los frontend. Al estar aislados, si uno falla no tumba toda la instancia. Antes de crear uno, busca en el [directorio de plugins](https://backstage.io/plugins).

| Tipo de plugin | Cuándo | Rasgo clave |
| --- | --- | --- |
| Standalone | UI estática o lógica solo en navegador | No llama al backend |
| Service-backed | Controlas el backend o necesitas APIs internas | El frontend llama a un plugin backend que accede a BD o servicios |
| Third-party-backed (proxy) | APIs externas que no controlas | El frontend llama al proxy del backend, que llama a la API externa |

El patrón proxy evita problemas de CORS, mantiene las credenciales fuera del navegador y permite autorización, caché y rate limiting en servidor. Nunca pongas credenciales de larga duración en el frontend.

```yaml
proxy:
  endpoints:
    '/dynatrace':
      target: 'https://example.dynatrace.com/api/v2'
      headers:
        Authorization: 'Api-Token ${DYNATRACE_ACCESS_TOKEN}'
```

Formas de presentarse en el frontend: página completa con ruta propia (`/catalog`), card dentro de la página de una entidad (About, Links) o pestaña en la entidad (CI/CD, Metrics, Logs).

## Instalar un plugin de la comunidad (GitHub Actions)

```bash
yarn --cwd packages/app add @backstage-community/plugin-github-actions
yarn --cwd packages/backend add @backstage/plugin-auth-backend-module-github-provider
```

1. Frontend: en `packages/app/src/components/catalog/EntityPage.tsx` se añade una pestaña con `EntityLayout.Route` (`path="/github-actions"`, `if={isGithubActionsAvailable}`) que renderiza `EntityGithubActionsContent`.
2. Con `EntitySwitch` / `EntitySwitch.Case` se muestra el contenido solo si la entidad cumple la condición, y un `EmptyState` si no.
3. Backend: `backend.add(import('@backstage/plugin-auth-backend-module-github-provider'))` en `packages/backend/src/index.ts` y reiniciar.
4. Config: proveedor `auth.providers.github` y OAuth App de GitHub con callback `http://localhost:7007/api/auth/github/handler/frame`.
5. Entidad: la anotación `github.com/project-slug: 'owner/repo'` en el `catalog-info.yaml` activa el plugin para ese componente.

## Crear un plugin propio

```bash
yarn new                 # elegir "plugin - A new frontend plugin", ID: advice
cd plugins/advice
yarn start               # ejecutar el plugin aislado
```

Se genera en `plugins/advice/src` con `routes.ts`, `plugin.ts`, `components/ExampleComponent.tsx` e `index.ts`, más tests y Storybook.

```ts
// routes.ts
export const rootRouteRef = createRouteRef({ id: 'advice' });

// plugin.ts
export const advicePlugin = createPlugin({
  id: 'advice',
  routes: { root: rootRouteRef },
});

export const AdvicePage = advicePlugin.provide(
  createRoutableExtension({
    name: 'AdvicePage',
    component: () =>
      import('./components/ExampleComponent').then(m => m.ExampleComponent),
    mountPoint: rootRouteRef,
  }),
);
```

El generador lo conecta en `packages/app/src/App.tsx` con `<Route path="/advice" element={<AdvicePage />} />`. El paquete se llama `@internal/backstage-plugin-advice`.

## Temas (theming)

Los temas se definen con `@backstage/theme` en `packages/app/src/theme/myTheme.ts` y se registran en el array `themes` de `createApp` en `App.tsx`.

```ts
export const funTheme = createUnifiedTheme({
  ...createBaseThemeOptions({
    palette: {
      ...palettes.light,
      primary: { main: '#e03077' },
      secondary: { main: '#f50057' },
      navigation: { background: '#f4f4f4', indicator: '#9d599f' },
    },
  }),
  fontFamily: 'Inter, Arial, sans-serif',
  defaultPageTheme: 'home',
});
```

```tsx
const app = createApp({
  themes: [{
    id: 'fun-theme',
    title: 'Fun Theme',
    variant: 'light',
    icon: <LightModeIcon />,
    Provider: ({ children }) => (
      <UnifiedThemeProvider theme={funTheme}>{children}</UnifiedThemeProvider>
    ),
  }],
  // apis, bindRoutes...
});
```

- `id` identifica el tema, `title` sale en el selector, `variant` es `light` o `dark` e `icon` es el icono.
- `UnifiedThemeProvider` expone el tema por React context; los componentes que leen `theme.palette.primary.main` lo heredan solos.
- Backstage se construye sobre Material UI, así que puedes usar sus componentes directamente.

## Sidebar

Se edita `packages/app/src/components/Root/Root.tsx` añadiendo un `SidebarItem` dentro de un `SidebarGroup`:

```tsx
<SidebarItem icon={<AssignmentReturnedIcon />} to="/catalog-import" text="Register" />
```

- Props: `icon`, `to` (ruta) y `text` (etiqueta). `SidebarGroup` y `SidebarDivider` agrupan y separan.
- El enlace no da permisos: la ruta `/catalog-import` de `App.tsx` está protegida con `RequirePermission` y `catalogEntityCreatePermission`.
- El logo sale de `LogoFull` y `LogoIcon`, importados en `Root.tsx`.

# 8. Software Templates (Scaffolder)

Un template es una entidad más del catálogo (`kind: Template`) que ofrece a los equipos un formulario self-service para crear proyectos estándar. En el examen entra dentro de Catalog (registro de entidades) y Customizing. Basado en [Template Basics](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Templates/Template-Basics/page.md) del curso.

```yaml
apiVersion: scaffolder.backstage.io/v1beta3
kind: Template
metadata:
  name: python-template
  title: python template
spec:
  owner: user:guest
  type: service
  parameters: []   # formulario de entrada
  steps: []        # acciones que se ejecutan
  output: {}       # enlaces y valores al terminar
```

- `parameters`: cada entrada es una página del formulario con `properties` (title, type, description, `ui:` hints). Los pickers `EntityPicker`, `OwnerPicker` y `RepoUrlPicker` evitan errores de texto libre; `dependencies` muestra campos condicionales.
- `steps`: cada paso tiene `id`, `name`, `action` e `input`.
- `output`: enlaces que se muestran al acabar, p. ej. al repo y a la entidad en el catálogo.

| Acción | Qué hace |
| --- | --- |
| `fetch:template` | Copia un skeleton y renderiza sus ficheros con los `values` |
| `publish:github` | Publica el resultado en un repo de GitHub |
| `catalog:register` | Registra el nuevo componente en el catálogo |

```yaml
steps:
  - id: fetch-base
    action: fetch:template
    input:
      url: ./content
      values:
        projectName: ${{ parameters.name }}
  - id: publish
    action: publish:github
    input:
      repoUrl: ${{ parameters.repoUrl }}
  - id: register
    action: catalog:register
    input:
      repoContentsUrl: ${{ steps['publish'].output.repoContentsUrl }}
      catalogInfoPath: '/catalog-info.yaml'
```

> [!tip] Dos sintaxis que no hay que confundir
> En el template se usa `${{ parameters.name }}` o `${{ steps['publish'].output.remoteUrl }}`; dentro de los ficheros del skeleton, estilo Mustache con `{{ values.projectName }}`.

Los templates se registran como cualquier entidad: en `catalog.locations` (con `rules: allow: [Template]`) o descubiertos por un entity provider.

# 9. TechDocs y Search

TechDocs es el sistema de documentación docs-like-code: Markdown junto al código, convertido a HTML con MkDocs y mostrado en la pestaña Docs del componente. Search indexa catálogo y TechDocs. Basado en [TechDocs Basics](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/TechDocs-Search/TechDocs-Basics/page.md) y [Search Basics](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/TechDocs-Search/Search-Basics/page.md).

## TechDocs

Tres fases: prepare (traer el código), generate (Markdown → HTML) y publish (guardar el HTML para que Backstage lo sirva). En el repo hacen falta:

- `mkdocs.yml` en la raíz con `plugins: [techdocs-core]`.
- Carpeta `docs/` con `index.md` y subpáginas.
- Anotación `backstage.io/techdocs-ref: 'dir:.'` en el `catalog-info.yaml` (ruta relativa a ese fichero).

| Builder | Quién genera | Config | Para qué |
| --- | --- | --- | --- |
| Local | El servidor de Backstage | `techdocs.builder: 'local'` | Equipos pequeños, setups simples |
| External | Pipeline de CI/CD | `techdocs.builder: 'external'` | Builds reproducibles, descargar al servidor |

```yaml
techdocs:
  builder: 'local'
  generator:
    runIn: 'docker'        # o 'local'
  publisher:
    type: 'local'          # también awsS3 o Google Cloud Storage
```

Con builder externo, el pipeline usa `techdocs-cli generate --no-docker` y `techdocs-cli publish --publisher-type awsS3 --storage-name <bucket> --entity <namespace>/<kind>/<name>`, con el paquete Python `mkdocs-techdocs-core` instalado.

## Search

| Motor | Uso | Notas |
| --- | --- | --- |
| Lunr | Por defecto; instalaciones pequeñas y medianas | Índice en memoria |
| Postgres | Escala media, si ya usas Postgres | Persiste el índice en la BD |
| Elasticsearch / OpenSearch | Gran escala, indexación distribuida | `provider: elasticsearch` u `opensearch` |

- Un collator descubre contenido en una fuente y lo convierte en documentos para el indexador. Vienen de serie los de catálogo y TechDocs; Confluence o Stack Exchange necesitan su propio collator.
- Cada collator tiene su intervalo (ejemplos del curso: catálogo 30 min, TechDocs 1 h).
- Para Elasticsearch/OpenSearch: `yarn --cwd packages/backend add @backstage/plugin-search-backend-module-elasticsearch`, `backend.add(...)`, configurar `search.elasticsearch` y reiniciar.

# 10. Estructura del curso de KodeKloud

El curso tiene 44 lecciones en 7 secciones, con labs prácticos en cada módulo ([índice de notas](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification.md)). Este resumen ordena su contenido por dominios del examen; la tabla dice dónde está cada cosa en el curso.

| Sección del curso | Lecciones | Qué cubre | Dominio del examen |
| --- | --- | --- | --- |
| 1. Introduction | 2 | Presentación y Exam Overview | — |
| 2. Backstage Basics | 8 | Por qué Backstage, features, arquitectura, crear la instancia, configuración, nota sobre la BD | Development Workflow, Infrastructure |
| 3. Catalog | 11 | Entidades, registro de componentes, users/groups/domains/systems, relaciones, API, integraciones, repos privados, entity providers, org data | Catalog |
| 4. Templates | 6 | Por qué templates, sintaxis, crear un template, importarlos con entity providers, templates con infraestructura | Catalog, Customizing |
| 5. TechDocs & Search | 5 | TechDocs (MkDocs, builders, publishers) y Search (motores, collators) | Catalog, Infrastructure |
| 6. Customization & Plugins | 7 | Temas, sidebar, plugins de la comunidad, crear un plugin propio | Customizing |
| 7. Production Backstage | 5 | PostgreSQL, autenticación con GitHub, despliegue con Docker | Infrastructure, Development Workflow |

La introducción del curso menciona además un bloque final de preparación con ejercicios, preguntas tipo examen y checklist.

# 11. Plan de estudio

El curso recomienda estudiar según el peso de cada dominio y practicar el flujo local completo: crear la app, arrancar el dev server, añadir un plugin frontend y uno backend sencillos y construir la imagen Docker. Aunque el examen es tipo test, las preguntas salen de este trabajo práctico.

Checklist de práctica con los labs del curso:

- [ ] Crear una app con `npx @backstage/create-app@latest` y arrancarla con `yarn dev`
- [ ] Cambiar `app-config.local.yaml` (baseUrl, cors) y reiniciar
- [ ] Registrar un componente por location `url`, por `file` y desde la UI
- [ ] Crear User, Group, Domain, System, Resource y API con sus relaciones
- [ ] Configurar los providers `github` y `githubOrg` con un token
- [ ] Crear un template con `fetch:template`, `publish:github` y `catalog:register`
- [ ] Añadir TechDocs a un componente (`mkdocs.yml`, `docs/` y anotación)
- [ ] Crear un tema propio y añadir un ítem al sidebar
- [ ] Instalar el plugin de GitHub Actions y crear un plugin con `yarn new`
- [ ] Configurar PostgreSQL y el login con GitHub
- [ ] Construir la imagen Docker del backend

Para el día del examen, el curso solo recuerda el formato: 90 minutos, una respuesta correcta por pregunta y nada práctico.

# Recursos

Del curso de KodeKloud:

- [Curso Certified Backstage Associate (CBA)](https://learn.kodekloud.com/courses/certified-backstage-associate-cba)
- [Índice de notas del curso](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification.md)
- [Exam Overview](https://notes.kodekloud.com/docs/Prep-Course-Certified-Backstage-Associate-CBA-Certification/Introduction/Exam-Overview/page.md)

Referencias que recomienda el propio curso:

- [Documentación de Backstage](https://backstage.io/docs/)
- [Repositorio de Backstage en GitHub](https://github.com/backstage/backstage)
- [Guía del Software Catalog](https://backstage.io/docs/features/software-catalog)
- [Directorio de plugins](https://backstage.io/plugins)

Para reservar el examen: [ficha de la Linux Foundation](https://training.linuxfoundation.org/certification/certified-backstage-associate-cba/).
