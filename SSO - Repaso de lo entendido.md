---
tags: [sso, entra-id, identidad, repaso]
created: 2026-12-09
---

# SSO - Repaso de lo entendido

Mi resumen de qué es el SSO, y lo que estaba bien y mal. El detalle completo está en [[SSO con Entra ID]].

## Lo que entendí

> El SSO es un estándar para acceder a aplicaciones que tiene normalmente tres componentes: la autenticación, la autorización y un IdP. El IdP es el encargado de gestionar la identidad, y en su parte va a estar la autenticación y parte de la autorización. La autorización son los accesos con los que puedes acceder: con el IdP puedes crear grupos que después se mapearán a la aplicación, y por eso la aplicación tiene que dar permisos a esos grupos. Y la autenticación es en sí la identidad de los usuarios, de la que normalmente se encarga el IdP.
>
> Lo que no sé muy bien es qué protocolos se usan y cómo sería sin IdP.

## Correcciones

### 1. SSO no es un estándar

❌ "El SSO es un estándar para acceder a aplicaciones."

✅ Es un **concepto**: haces login una vez en un sitio central y entras en varias aplicaciones sin volver a escribir la contraseña. Lo implementan estándares concretos, sobre todo **OIDC** y **SAML**.

### 2. Autenticación y autorización no son componentes

❌ "Tiene tres componentes: la autenticación, la autorización y un IdP."

✅ Sí hay tres piezas, pero son otras:

| Pieza | Qué hace |
| --- | --- |
| **Tú y tu navegador** | Vas de un sitio a otro con las redirecciones y guardas las cookies de cada uno. |
| **El IdP** (Entra ID) | Guarda usuarios y grupos, te pide la contraseña y el MFA y emite los tokens. |
| **La aplicación** (Databricks, AWS, Airflow) | Confía en el IdP, valida sus tokens y decide qué puedes hacer dentro. |

La autenticación y la autorización no son piezas, sino las **dos preguntas** que se responden entre el IdP y la aplicación: quién eres y qué puedes hacer.

### 3. El IdP: bien

✅ Gestiona la identidad, hace **toda** la autenticación y **una parte** de la autorización.

Matiz: esa parte es decidir quién está en cada grupo, a qué aplicaciones puedes entrar y qué datos van en el token. Qué puede hacer cada grupo dentro de una aplicación lo decide siempre la aplicación.

### 4. Los grupos y sus permisos: bien

✅ Los grupos se crean en Entra ID y la aplicación da permisos a esos grupos.

Matices:

- **Los grupos no son de una aplicación.** El mismo grupo se puede usar en varias.
- **Llegan de dos formas.** Por **SCIM**, que los copia a la aplicación antes de que nadie entre (Databricks, AWS), o **dentro del token** en cada login (Airflow, con el claim `groups`).
- **No son la única vía.** También están los **app roles**: roles definidos para una aplicación concreta, que llegan en el claim `roles`. Ver [[SSO con Entra ID#Grupos o app roles]].

### 5. La autenticación no es la identidad

❌ "La autenticación es en sí la identidad de los usuarios."

✅ Son dos cosas distintas:

- **La identidad** es la cuenta: tu usuario en Entra ID, con su correo, sus atributos y sus grupos.
- **La autenticación** es demostrar que esa cuenta es tuya: contraseña, MFA o passkey.

El IdP hace las dos: guarda las identidades y comprueba que eres quien dices ser.

❌ "De eso normalmente se encarga el IdP."

✅ Con SSO se encarga **siempre** el IdP: la aplicación nunca ve tu contraseña. La excepción son las vías que no pasan por el SSO, como los tokens personales (PAT) de Databricks.

## Qué protocolos se usan

Para el login en aplicaciones web, **dos**: OIDC y SAML. Cada aplicación se configura en Entra ID con uno de los dos.

- **OIDC** va montado encima de **OAuth 2.0**. OIDC da el ID token, que dice quién eres; OAuth 2.0 da el access token, para llamar a APIs.
- **SAML** es más antiguo y va con XML. Para el login hace lo mismo que OIDC.
- **SCIM** no es de login: copia usuarios y grupos del IdP a la aplicación y los quita cuando dejan de estar.

| Aplicación | Login | Cómo le llegan los grupos |
| --- | --- | --- |
| Databricks | OIDC | SCIM o sincronización automática |
| AWS | SAML | SCIM a IAM Identity Center |
| Airflow | OIDC | En el ID token, claim `groups` |

Los demás de la lista (Kerberos, LDAP, RADIUS, FIDO2…) son para otros casos. Detalle en [[SSO con Entra ID#Cuáles importan en la práctica]].

## Cómo sería sin IdP

Cada aplicación lo haría todo sola: sus usuarios y contraseñas, su pantalla de login, su MFA si lo tiene y sus grupos. Es lo que pasa con el usuario `admin/admin` que crea por defecto el chart de Airflow: vive en la base de datos de Airflow y Entra ID no sabe que existe.

Consecuencias: una contraseña por aplicación, cada aplicación ve tu contraseña, y cuando alguien se va hay que darle de baja en todas; la que se olvide se queda con su cuenta activa.

Tampoco es SSO que todas las aplicaciones validen contra el mismo directorio (Active Directory por LDAP): tienes una sola contraseña, pero la escribes en cada aplicación y todas la ven. Comparación completa en [[SSO con Entra ID#Sin IdP]].

## Versión corregida en una frase

SSO es el **concepto** de autenticarte una vez en un IdP y entrar en varias aplicaciones, y se implementa con **OIDC o SAML**. Las piezas son **tú, el IdP y la aplicación**. El IdP guarda tu identidad, te autentica y gestiona los grupos; la aplicación recibe los grupos (por SCIM o en el token) y decide qué puede hacer cada uno.
