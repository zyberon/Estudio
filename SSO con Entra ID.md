---
tags: [sso, entra-id, identidad, oidc, saml, scope, claims, jwt]
created: 2026-11-04
fuente: https://claude.ai/code/artifact/d95cbb38-85de-476d-ab5b-46f555bfb587
---

# SSO con Entra ID

Single Sign-On: inicias sesión una vez en un sitio central y entras en varias aplicaciones sin volver a escribir la contraseña. Cómo funciona, qué hace cada pieza y cómo se aplica en Databricks y AWS.

- Autenticación = quién eres
- Autorización = qué puedes hacer
- IdP = Entra ID

Relacionado: [[SSO - Repaso de lo entendido]] (lo que entendía del SSO y las correcciones).

## Qué es SSO

SSO no es un estándar. Es el concepto de centralizar el acceso: un único proveedor de identidad comprueba quién eres y las aplicaciones confían en él. Lo implementan estándares concretos, sobre todo OpenID Connect (OIDC), OAuth 2.0 y SAML.

Lo que se gana: una sola contraseña y un solo MFA, las altas y bajas en un único sitio, y aplicaciones que no guardan contraseñas. Si alguien se va de la empresa, se desactiva en Entra ID y deja de poder iniciar sesión en todas las aplicaciones conectadas (salvo las vías alternativas que se explican [[#Quién decide qué|más abajo]]).

## Sin IdP

Sin IdP, cada aplicación se encarga de todo: guarda sus usuarios y contraseñas, tiene su propia pantalla de login, su MFA si lo tiene y sus propios grupos. Es lo que pasa con el usuario `admin/admin` que crea por defecto el chart de Airflow, o con los usuarios IAM de AWS: viven en la aplicación y Entra ID no sabe que existen.

|                         | Sin IdP                                                                  | Con IdP                                                  |
|-------------------------|--------------------------------------------------------------------------|----------------------------------------------------------|
| Usuarios y contraseñas  | En cada aplicación                                                       | En Entra ID                                              |
| Contraseñas por persona | Una por aplicación                                                       | Una                                                      |
| Quién ve tu contraseña  | Cada aplicación                                                          | Solo Entra ID                                            |
| MFA                     | El de cada aplicación, si tiene                                          | Uno, en Entra ID, con acceso condicional                 |
| Grupos                  | Se crean en cada aplicación                                              | Se crean una vez en Entra ID y llegan a cada aplicación  |
| Cuando alguien se va    | Baja en cada aplicación; la que se olvide se queda con la cuenta activa  | Se desactiva en Entra ID y deja de entrar en todas       |

**Misma contraseña no es SSO.** Un paso intermedio muy común es que todas las aplicaciones validen usuario y contraseña contra el mismo directorio, normalmente Active Directory por LDAP. Tienes una sola contraseña, pero la escribes en cada aplicación y cada una la ve pasar. SSO es que solo la vea el IdP y que no tengas que volver a escribirla.

**Kerberos sí es SSO**, aunque no sea web. En una red Windows haces login en el PC y el controlador de dominio te da tickets para entrar en los demás servicios internos sin volver a escribir la contraseña. Ahí el controlador de dominio hace de IdP.

## Autenticación y autorización

Siempre va primero la autenticación: no se pueden decidir permisos sin saber quién eres.

### Autenticación (AuthN)

- **Pregunta:** ¿Quién eres?
- **Ejemplo:** Contraseña y MFA en Entra ID.
- **Protocolos:** OIDC, SAML.
- **Resultado:** Un ID token (OIDC) o una aserción SAML que dicen quién eres.

### Autorización (AuthZ)

- **Pregunta:** ¿Qué puedes hacer?
- **Ejemplo:** El grupo dbx-finanzas puede leer el esquema ventas.finanzas.
- **Protocolos:** OAuth 2.0 para el acceso delegado a APIs. Dentro de cada aplicación suele ser lógica propia, no un protocolo.
- **Resultado:** Un access token para llamar a APIs, o un sí o un no dentro de la aplicación.

## Las piezas

Usuario

### Tú y tu navegador

Tu navegador hace las redirecciones de un sitio a otro y guarda las cookies de cada uno.

IdP · proveedor de identidad

### Entra ID

Guarda los usuarios y los grupos, pide la contraseña y el MFA y emite los tokens. Okta o Google harían el mismo papel.

Aplicación

### Databricks, AWS, una app vuestra

Confía en el IdP, valida sus tokens, crea su propia sesión y decide los permisos finos.

En la jerga: Service Provider en SAML, Relying Party en OIDC.

## Protocolos

En la práctica casi todo es OIDC con OAuth 2.0, o SAML. SAML puede hacer las dos cosas: además de decir quién eres, lleva atributos como grupos o roles que la aplicación usa para darte permisos.

### Autenticación

- **OpenID Connect (OIDC):** El estándar moderno para SSO web y móvil. Va montado encima de OAuth 2.0 y añade el ID token.
- **SAML 2.0:** Más antiguo, basado en XML. Muy usado en SSO empresarial: AWS IAM Identity Center, Salesforce, SAP.
- **Kerberos:** El de las redes internas Windows con Active Directory. Usa tickets en vez de tokens.
- **LDAP:** Sirve para consultar directorios de usuarios, pero se usa mucho para validar usuario y contraseña.
- **RADIUS:** Para acceso a red: VPN o Wi-Fi corporativa.
- **FIDO2 / WebAuthn:** Login sin contraseña con llaves físicas, huella o passkeys.

### Autorización

- **OAuth 2.0:** El estándar para dar acceso delegado mediante tokens. Es el que más vas a ver.
- **UMA:** Extensión de OAuth para que el usuario controle quién accede a sus recursos.
- **XACML:** Lenguaje para definir reglas de permisos muy detalladas. Típico de entornos corporativos grandes.

### Cuáles importan en la práctica

Para el login en aplicaciones web, solo OIDC y SAML: cada aplicación se configura en Entra ID con uno de los dos. OAuth 2.0 va debajo de OIDC y entra en juego cuando la app necesita llamar a APIs.

Al lado suele estar **SCIM**, que no es de login: copia usuarios y grupos del IdP a la aplicación y los quita cuando dejan de estar. Es lo que usan Databricks y AWS.

El resto de la lista son casos concretos: Kerberos y LDAP en redes Windows, y RADIUS en VPN y wifi. FIDO2 es una forma de demostrar quién eres ante el IdP sin contraseña, no un protocolo entre el IdP y la aplicación.

## El flujo paso a paso

Con OIDC, que es lo más común hoy. Es el llamado flujo con código de autorización.

```mermaid
sequenceDiagram
    actor U as Tú (navegador)
    participant A as Aplicación
    participant E as Entra ID (IdP)
    U->>A: 1. Entras en la app
    A-->>U: 2. Te redirige a Entra ID
    U->>E: 3. Login: contraseña y MFA
    E-->>U: 4. Te devuelve a la app con un código de un solo uso
    U->>A: 5. Entregas el código
    A->>E: 6. Cambia el código por tokens
    E->>A: 7. ID token y access token
    Note over A: 8. Valida el token y mira tus grupos
    A-->>U: 9. Cookie de sesión de la app
```

Líneas continuas: el paso pasa por tu navegador. Líneas discontinuas con flecha hacia la izquierda: respuestas. Los pasos 6 y 7 son la app hablando directamente con Entra ID, sin pasar por el navegador.


- **1–2:** Empiezas en la aplicación, no en el IdP. La app ve que no tienes sesión y redirige tu navegador a Entra ID. También se puede empezar desde el portal de Microsoft (myapps.microsoft.com), pero es lo menos habitual.
- **3:** Haces login en Entra ID. Solo Entra ID ve tu contraseña; la aplicación nunca.
- **4–5:** Entra ID devuelve tu navegador a la app con un código de un solo uso. El código por sí solo no sirve para entrar.
- **6–7:** La app, por detrás y sin pasar por tu navegador, llama a Entra ID y cambia ese código por los tokens: un ID token, que dice quién eres y puede incluir tus grupos o roles, y, si hace falta, un access token.
- **8:** La app comprueba que el ID token lo firmó Entra ID, que es para ella y que no ha caducado. Luego mira quién eres y qué grupos tienes.
- **9:** La app crea su propia cookie de sesión. A partir de aquí tu navegador la envía en cada petición y no hace falta volver a Entra ID hasta que caduque.

### Por qué la segunda aplicación no te pide contraseña

Entra ID también guarda su propia sesión, en una cookie suya. Cuando vas a otra aplicación, te redirige igual a Entra ID, pero como ya tienes sesión allí, te devuelve enseguida con un código nuevo sin pedirte nada. Ese es el «único inicio de sesión».

App B → Entra ID: ya tienes sesión → App B con código → Cookie de App B

## Tokens y cookie

Son tres cosas distintas. El ID token sirve para entrar, el access token para llamar a APIs y la cookie para que la app te recuerde.

OIDC

### ID token

- **Lo crea:** El IdP (Entra ID).
- **Sirve para:** Decir quién eres. Puede llevar tus grupos o roles.
- **Lo usa:** La aplicación, que lo valida para iniciar tu sesión.
- **Dura:** Poco. Solo se usa en el momento del login.

OAuth 2.0

### Access token

- **Lo crea:** El IdP, que aquí hace de servidor de autorización.
- **Sirve para:** Llamar a una API en tu nombre con ciertos permisos, por ejemplo leer tu correo en Microsoft Graph.
- **Lo usa:** La aplicación, que lo envía a la API en la cabecera `Authorization: Bearer`.
- **Dura:** En Entra ID, entre 60 y 90 minutos por defecto.

De la app

### Cookie de sesión

- **La crea:** La propia aplicación, después de validar el ID token.
- **Sirve para:** Que la app recuerde que ya iniciaste sesión.
- **La usa:** Tu navegador, que la envía en cada petición a esa app.
- **Dura:** Lo que decida la aplicación.

### ¿La cookie de sesión lleva dentro el access token?

Depende de cómo esté programada la app. Lo más habitual y recomendable es que la cookie solo lleve un identificador aleatorio de sesión y que la app guarde los tokens en su servidor, asociados a ese identificador. Algunos frameworks también permiten meter los tokens cifrados dentro de la cookie.

Lo que se evita es dejar el access token al alcance del navegador, porque quien lo robe puede usarlo hasta que caduque.

## Scopes y claims

Son las dos palabras que salen al configurar el SSO de cualquier aplicación. El scope es lo que la aplicación pide a Entra ID. Los claims son lo que Entra ID le contesta, escrito dentro del token.

- Scope = lo que pide la app. Va en la petición, en el paso 2 del flujo.
- Claim = cada dato que va dentro del token. Llega en el paso 7 y la app lo lee en el paso 8.

App → Entra ID: «quiero `openid email profile`» → App recibe un ID token con `email`, `name`, `oid`, `groups`…

### Scope

Cuando la app te redirige a Entra ID en el paso 2, añade a la URL la lista de lo que quiere, separada por espacios. Es lo que hace Airflow:

```
https://login.microsoftonline.com/<tenant id>/oauth2/v2.0/authorize
  ?client_id=<client id del App Registration>
  &response_type=code
  &redirect_uri=https://airflow-test.eks-data-dev.sys.mango/auth/oauth-authorized/azure
  &scope=openid email profile
```

Los scopes de OIDC piden datos sobre ti:

| Scope            | Para qué                                                                                                  | Claims que añade en Entra ID                                     |
|------------------|-----------------------------------------------------------------------------------------------------------|------------------------------------------------------------------|
| `openid`         | Obligatorio. Convierte la petición en OIDC: sin él es OAuth 2.0 a secas y no hay ID token.                | `sub` y los fijos de cualquier ID token: `iss`, `aud`, `exp`, `tid`… |
| `profile`        | Datos básicos del usuario.                                                                                | `name`, `preferred_username`, `oid`                              |
| `email`          | El correo.                                                                                                | `email`                                                          |
| `offline_access` | Un refresh token, para renovar el access token sin volver a pedir login. Airflow no lo pide.              | —                                                                |

Los demás scopes son de APIs: piden permiso para llamar a una API en tu nombre y acaban en el access token, no en el ID token. Por ejemplo `User.Read` o `Mail.Read` de Microsoft Graph, o `api://<app>/<permiso>` si es una API vuestra que publica sus propios scopes.

En Entra ID los scopes son permisos delegados: alguien tiene que consentirlos, el usuario o un administrador para todo el tenant (en una empresa lo normal es lo segundo). Se ven en el App Registration, en API permissions.

**El scope no da permisos dentro de la aplicación.** `email` no deja leer tu correo: solo hace que el token traiga tu dirección. Lo que puedes hacer dentro de la app sale de los claims.

### Claim

Los tokens de Entra ID son JWT: tres trozos en base64 separados por puntos, `cabecera.contenido.firma`. El contenido es un JSON y cada pareja clave-valor de ese JSON es un claim. La firma demuestra que lo escribió Entra ID y que nadie lo ha cambiado, así que la app se puede fiar de lo que dicen los claims.

Un ID token del login de Airflow, decodificado (valores inventados salvo el grupo):

```json
{
  "iss": "https://login.microsoftonline.com/<tenant id>/v2.0",
  "aud": "<client id del App Registration de Airflow>",
  "exp": 1765290000,
  "tid": "<tenant id>",
  "sub": "AAAAAAAAAAAAAAAAAAAAAIkzqFVrSaSaFHy782bbtaQ",
  "oid": "0b5d7c1e-8f2a-4c3d-9e6f-1a2b3c4d5e6f",
  "name": "Ana García",
  "preferred_username": "ana.garcia@empresa.com",
  "email": "ana.garcia@empresa.com",
  "groups": ["4773035d-ac1e-4f3b-a1f4-dc6a5190234b"]
}
```

| Claim                                 | Qué dice                                                           | Para qué sirve                                                        |
|---------------------------------------|--------------------------------------------------------------------|-----------------------------------------------------------------------|
| `iss`                                 | Quién lo emitió: el Entra ID de vuestro tenant.                    | La app comprueba que viene de Entra ID.                               |
| `aud`                                 | Para quién es: el client id de la app.                             | La app rechaza tokens hechos para otra app.                           |
| `exp`                                 | Cuándo caduca.                                                     | La app rechaza tokens caducados.                                      |
| `tid`                                 | El tenant.                                                         | Saber de qué organización eres.                                       |
| `sub`                                 | Tu identificador, distinto en cada app.                            | Identificarte sin que dos apps puedan cruzar sus datos.               |
| `oid`                                 | Tu object id en Entra ID, el mismo en todas las apps del tenant.   | Identificarte de forma estable.                                       |
| `name`, `preferred_username`, `email` | Nombre, usuario y correo.                                          | Mostrarlos. Pueden cambiar, así que no sirven para dar permisos.      |
| `groups`                              | Los object ids de tus grupos.                                      | Dar permisos por grupo.                                               |
| `roles`                               | Los app roles que tienes en esa app.                               | Dar permisos por rol.                                                 |
| `scp`                                 | Los scopes concedidos. Solo va en access tokens.                   | La API comprueba que la app puede hacer lo que le pide.               |

El paso 8 del flujo es justo esto: comprobar la firma y los claims `iss`, `aud` y `exp`.

### No todos los claims dependen del scope

- **Llegan por el scope:** `email`, `name`, `preferred_username`, `oid`.
- **Llegan por la configuración de la app en Entra ID:**
  - `groups` hay que activarlo en el App Registration, en Token configuration → Add groups claim. Ahí se elige qué grupos van (de seguridad, todos o solo los asignados a la aplicación) y en qué tokens.
  - `roles` sale de los app roles. Se definen en el App Registration, en App roles (por ejemplo `Admin` y `Viewer`), y se asignan a usuarios o grupos en la Enterprise application, en Users and groups.
  - Los claims opcionales se añaden en Token configuration → Add optional claim. Por ejemplo `given_name` y `family_name`, que en los tokens v2.0 no vienen si no se piden.

### Grupos o app roles

Son las dos formas de que la app sepa qué permisos darte.

|                 | Claim `groups`                                  | Claim `roles`                                                          |
|-----------------|-------------------------------------------------|------------------------------------------------------------------------|
| Qué lleva       | Los object ids (GUID) de tus grupos             | Los valores que definas, como `Admin` o `Viewer`                       |
| Se configura en | Token configuration del App Registration        | App roles del App Registration y su asignación en la Enterprise application |
| En la app       | Hay que traducir cada GUID a un permiso         | Llegan con un nombre legible                                           |
| Límite          | Con más de 200 grupos no viene                  | Solo trae los roles de esa app                                         |

**El límite de 200 grupos.** Si alguien está en más de 200 grupos, Entra ID no mete el claim `groups` en el JWT. En su lugar pone una referencia para que la app consulte los grupos aparte, en Microsoft Graph. Si la app no la sigue, para ella esa persona no tiene grupos. Se evita eligiendo «Groups assigned to the application» al configurar el claim: así solo vienen los grupos asignados a la app. Con app roles no pasa.

### Ejemplo: Airflow

El login de la UI de Airflow lo hace FAB (Flask AppBuilder), configurado en el `webserver_config.py` que va en los values del chart:

```python
"client_kwargs": {"scope": "openid email profile"},
...
AUTH_OAUTH_ROLE_KEYS = {"azure": "groups"}
AUTH_ROLES_MAPPING = {
    "4773035d-ac1e-4f3b-a1f4-dc6a5190234b": ["Admin"],   # MNG - Airfow - Administración
    "68885db3-9a97-43ad-8bc3-1ea05c906253": ["Viewer"],  # MNG - Airfow - Espectador
}
AUTH_USER_REGISTRATION_ROLE = "Public"
```

1. **Scope.** Pide `openid email profile`, así que el ID token trae `email`, `name` y `oid`.
2. **Quién eres.** FAB valida el ID token y crea tu usuario con sus claims: `oid` como nombre de usuario (por eso en Airflow los usuarios salen como GUIDs), `email` como correo (o `upn` si no hay `email`), y `given_name` y `family_name` como nombre y apellidos. Estos dos son claims opcionales: si no se añaden en Token configuration, el usuario se crea sin nombre.
3. **Qué puedes hacer.** Por defecto FAB mira el claim `roles`. `AUTH_OAUTH_ROLE_KEYS` le dice que mire `groups`, y `AUTH_ROLES_MAPPING` traduce cada GUID a un rol de Airflow. Si no estás en ninguno de los dos grupos, te quedas con `Public`, que no tiene permisos.

Si alguien entra como `Public` sin esperarlo, el log de `MangoSecurityManager` en el api-server saca los claims de cada login: ahí se ve si le llegó `groups` o si se pasó del límite de 200. Cómo encaja en el resto de la POC: [[Airflow - Cómo está montada la POC#Entrar en la UI]].

### En SAML

No hay scopes. Los claims se llaman atributos y van dentro de la aserción SAML. Cuáles van se configura en la Enterprise application, en Single sign-on → Attributes & Claims. Es el caso de [[#AWS]].

## Quién decide qué

El IdP hace la autenticación entera, pero en la autorización solo pone una parte. Los permisos finos los decide siempre la aplicación.

### Lo decide Entra ID

- Quién eres: contraseña, MFA y acceso condicional.
- Quién está en cada grupo.
- Si puedes entrar en una aplicación, asignándola solo a ciertos usuarios o grupos.
- Qué datos van dentro del token, como grupos o roles.

### Lo decide la aplicación

- Validar el token y crear la sesión.
- Qué puede hacer cada grupo dentro: qué tabla, qué cuenta, qué botón.
- Cuánto dura su sesión.
- Si ofrece vías de acceso propias, como tokens personales.

**Los grupos no son de una aplicación.** Un grupo de Entra ID es un grupo normal que asignas o sincronizas donde quieras, y el mismo grupo puede usarse en varias aplicaciones. Crear grupos por aplicación (dbx-finanzas, aws-data-dev) es una convención para tenerlo ordenado, no una obligación.

**Los grupos llegan de dos formas.** Algunas aplicaciones los sincronizan por SCIM, como Databricks y AWS. Otras los leen directamente del token en cada login, porque Entra ID puede meter grupos o roles dentro del ID token. Airflow es de las segundas: lee el claim `groups` (ver [[#Scopes y claims]]).

**Ojo con las vías alternativas.** La autenticación es entera de Entra ID mientras el acceso pase por el SSO. En Databricks, por ejemplo, los tokens personales (PAT) permiten conectarse sin pasar por Entra ID una vez creados.

## Ejemplos: Databricks y AWS

El mismo patrón en las dos. Entra ID gestiona quién está en cada grupo y la plataforma guarda la relación entre grupo y permisos.

### Databricks

1.  Entra ID

    Creáis el grupo dbx-finanzas y metéis a Ana y a Pedro.

2.  Sincronización

    El grupo y sus miembros llegan a Databricks por SCIM o con la sincronización automática de identidades de Azure Databricks.

3.  Unity Catalog

    Dais permisos al grupo, por ejemplo leer un esquema. En vuestro caso, desde Terraform. Clusters, notebooks y jobs van con los permisos del workspace.

4.  Login

    Entra ID te autentica por OIDC (el `oidcBrowserLogin` de la auditoría) y Databricks aplica los permisos de tus grupos.

Ejemplo en Terraform · nombres inventados

``` hcl
resource "databricks_grants" "finanzas" {
  schema = "ventas.finanzas"
  grant {
    principal  = "dbx-finanzas"
    privileges = ["USE_SCHEMA", "SELECT"]
  }
}
# además hace falta USE_CATALOG sobre el catálogo ventas
```

Si metes a alguien en dbx-finanzas en Entra ID, recibe esos permisos en Databricks sin tocar nada allí.

### AWS

1.  Entra ID

    Creáis el grupo aws-data-dev con sus miembros.

2.  SCIM

    El grupo y sus miembros se copian a IAM Identity Center, el nombre actual de AWS SSO.

3.  IAM Identity Center

    Asignáis grupo + permission set + cuenta. El permission set lleva las políticas IAM que definen qué puedes hacer. Estas asignaciones también se pueden llevar en Terraform.

4.  Cuenta AWS

    Cada permission set crea un rol IAM en cada cuenta donde lo asignas, con nombre tipo `AWSReservedSSO_<permission set>_<id>`.

5.  Login

    Entra ID te autentica por SAML y entras en la cuenta asumiendo ese rol.

|                        | Databricks                                              | AWS                                       |
|------------------------|---------------------------------------------------------|-------------------------------------------|
| Quién está en el grupo | Entra ID                                                | Entra ID                                  |
| Cómo llega el grupo    | SCIM o sincronización automática                        | SCIM a IAM Identity Center                |
| Dónde se dan permisos  | Unity Catalog y permisos del workspace                  | Permission sets asignados a cuentas       |
| Protocolo de login     | OIDC                                                    | SAML                                      |
| Qué obtienes al entrar | Una sesión en Databricks con los permisos de tus grupos | Un rol IAM AWSReservedSSO\_… en la cuenta |

## Ideas que se suelen confundir

| Idea                                                 | Cómo es                                                                                                                            |
|------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------|
| SSO es un estándar.                                  | Es el concepto. Lo implementan estándares como OIDC, OAuth 2.0 y SAML.                                                             |
| OAuth 2.0 es de autenticación.                       | Es de autorización. La autenticación la añade OIDC, que va montado encima.                                                         |
| Entra ID es un mecanismo de autorización.            | Es un proveedor de identidad (IdP) que habla esos protocolos.                                                                      |
| Entra ID usa SAML u OIDC por dentro.                 | Son el idioma entre la aplicación y Entra ID. Cada aplicación se configura con uno.                                                |
| Primero voy al IdP y luego a la aplicación.          | Normalmente vas a la aplicación y ella te redirige a Entra ID.                                                                     |
| Con el access token entro en la aplicación.          | Para entrar se usa el ID token. El access token es para llamar a APIs.                                                             |
| Entra ID me da la cookie de sesión por OAuth.        | La cookie la crea la aplicación después de validar el ID token.                                                                    |
| La cookie de sesión lleva dentro el access token.    | Depende de la aplicación. Lo recomendable es que lleve solo un identificador y que los tokens se queden en el servidor.            |
| La autorización se puede delegar entera en Entra ID. | Entra ID gestiona quién está en cada grupo. Qué puede hacer cada grupo se define en la aplicación: Unity Catalog, permission sets… |
| El scope `email` da acceso a mi correo.              | Solo hace que el token traiga tu dirección. Leer el correo sería otro scope, `Mail.Read` de Microsoft Graph.                       |
| Los scopes deciden qué puedo hacer dentro de la app. | Deciden qué datos o qué APIs consigue la app. Lo que puedes hacer dentro lo decide la app con claims como `groups` o `roles`.      |
| El claim `groups` trae el nombre de los grupos.      | Trae el object id (GUID) de cada grupo. Por eso el mapeo de Airflow usa GUIDs.                                                     |

En resumen

El IdP responde a quién eres y a qué grupos perteneces. La aplicación responde a qué puedes hacer dentro. OIDC, OAuth 2.0 y SAML son el idioma en el que hablan los dos. Los scopes son lo que la app pregunta y los claims, lo que el IdP contesta.
