# 1. Preparar Google Cloud Console
## 1.1. Requisitos previos

* Cuenta de Google (Gmail) con acceso a Google Cloud Console.

* Proyecto en Google Cloud (puedes crear uno nuevo dentro del flujo).

* Decide si la app será Internal (solo usuarios G Suite en tu organización) o External (cualquiera). Para desarrollo suele bastar con External → Testing (no necesitas verificación si solo añades usuarios de prueba).

## 1.2. Abrir Google Cloud Console

1. Entra en: https://console.cloud.google.com

2. Selecciona (o crea) el Project donde vas a registrar las credenciales (arriba a la izquierda).

## 1.3. Configurar la pantalla de consentimiento (OAuth Consent Screen)

`Obligatorio antes de crear credenciales OAuth.`

1. En el menú lateral ve a APIs & Services → OAuth consent screen.

2. Elige User Type:

    * Internal si solo tu organización (G Suite).

    * External para usuarios generales (elige Testing para dev).

3. Rellena los campos básicos:

    * App name (ej. Gespadel Identity)

    * User support email (tu email)

    * Developer contact email (tu email)

4. En Scopes puedes dejar por defecto (añadiremos openid, email, profile desde Spring).

5. En Test users (si elegiste External/Testing) añade los emails de cuentas Google que usarás para probar (sin esto, los usuarios no podrán iniciar).

6. Guarda y continúa.

`Nota: Si vas a publicar en producción y pides scopes sensibles, Google puede requerir verificación de la app (proceso externo).`

## 1.4. Crear Credentials → OAuth 2.0 Client ID

1. Ve a APIs & Services → Credentials.

2. Click Create Credentials → OAuth client ID.

3. Tipo de aplicación: selecciona Web application.

4. Ponle un nombre.

Authorized redirect URIs — añadir exactamente la URL donde Spring recibirá el callback. Para desarrollo local añade:

`http://localhost:8080/login/oauth2/code/google`


(Si tu frontend usa otro host/puerto o estás detrás de un proxy, añade su redirect correspondiente. La coincidencia debe ser exacta.)

Opcionalmente, si el cliente va a hacer llamadas desde el navegador (PKCE/SPA), añade en Authorized JavaScript origins:

`http://localhost:3000`

(o el dominio de tu frontend)

5. Click Create.
6. Guardarse el Client ID y el secret (puedes descargar el JSON con las credenciales).

