# 🔒 CONFIGURACIÓN / HARDENING DE NEXTCLOUD

Este documento recoge los cambios, modificaciones, eliminaciones y añadidos que le haremos a la versión por defecto que nos entrega Nextcloud.

> 📌 **Importante:** este documento debe consultarse **después** de haber revisado el documento **[instalación.md](instalación.md)**.

---

## 📑 Índice

1. [Cabeceras de seguridad](#1--cabeceras-de-seguridad)
2. [Permisos y protección de archivos](#2--permisos-y-protección-de-archivos)
3. [Configuración de PHP](#3--configuración-de-php)
4. [Aplicaciones de Nextcloud](#4--aplicaciones-de-nextcloud)
5. [Política de contraseñas](#5--política-de-contraseñas)
6. [Protección contra fuerza bruta](#6--protección-contra-fuerza-bruta)
7. [Autenticación de dos factores (2FA)](#7--autenticación-de-dos-factores-2fa)
8. [Sesiones y cookies](#8--sesiones-y-cookies)
9. [Configuración de archivos compartidos](#9--configuración-de-archivos-compartidos)
10. [Control de subidas y descargas](#10--control-de-subidas-y-descargas)
11. [Protección de archivos temporales y versiones](#11--protección-de-archivos-temporales-y-versiones)
12. [Actualizaciones y mantenimiento](#12--actualizaciones-y-mantenimiento)
13. [Logs y auditoría](#13--logs-y-auditoría)
14. [Conclusión final](#-conclusión-final)

---

## 1. 🧾 Cabeceras de seguridad

Hay que tener en cuenta una cosa: si se han seguido los pasos de la instalación, sabremos que Nextcloud se inicia en el puerto **8080** del servidor en el que está alojado.

Esto significa que las cabeceras HTTP las está sirviendo **Apache**, no directamente Nextcloud.

Nextcloud tiene algunas configuraciones de seguridad propias que afectan a las respuestas HTTP, y que genera mediante su configuración.

Para comprobarlas, haremos un `curl` a la dirección de Nextcloud y veremos las cabeceras que tiene:

```bash
curl -I http://192.168.1.10:8080

HTTP/1.1 302 Found
Date: Tue, 18 Aug 2026 19:57:29 GMT
Server: Apache/2.4.68 (Debian)
X-Content-Type-Options: nosniff
X-Frame-Options: SAMEORIGIN
X-Permitted-Cross-Domain-Policies: none
X-Robots-Tag: noindex, nofollow
Referrer-Policy: no-referrer
X-Powered-By: PHP/8.5.9
Set-Cookie: ocqhz3t1fqaz=f8242f6db422fdb6aa8a7657976dfdfb; path=/; HttpOnly; SameSite=Lax
Set-Cookie: oc_sessionPassphrase=fgy3QeWIu9TmjPeDPBOrp0OBJ%2BlgFHgSZHGFXq6VLDZ%2FQE43lRmtcCBLYPlqoam%2BSsNaMmTbjwa1l0VBK1wuXM6nfnelL8qhei4dG1X8%2BsHVxyl3eBvl8cTdvsJsj5LI; path=/; HttpOnly; SameSite=Lax
Set-Cookie: ocqhz3t1fqaz=f8242f6db422fdb6aa8a7657976dfdfb; path=/; HttpOnly; SameSite=Lax
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-E5eCB2AYZxdD+R8Ni7xnx5AVSBb5wQwjCkoySu0gSlg='; style-src 'self' 'unsafe-inline'; frame-src *; img-src * data: blob:; font-src 'self' data:; media-src *; connect-src *; object-src 'none'; base-uri 'self';
Set-Cookie: nc_sameSiteCookielax=true; path=/; httponly;expires=Fri, 31-Dec-2100 23:59:59 GMT; SameSite=lax
Set-Cookie: nc_sameSiteCookiestrict=true; path=/; httponly;expires=Fri, 31-Dec-2100 23:59:59 GMT; SameSite=strict
Set-Cookie: ocqhz3t1fqaz=f8242f6db422fdb6aa8a7657976dfdfb; path=/; HttpOnly; SameSite=Lax
Location: http://192.168.1.10:8080/login
Content-Type: text/html; charset=UTF-8
```

Posteriormente, después de los cambios, veremos las modificaciones que han ocurrido en estas cabeceras.

---

## 2. 📁 Permisos y protección de archivos

En este apartado queremos evitar que los archivos internos de Nextcloud puedan ser modificados o expuestos de forma indebida.

Como no queremos cambiar el propietario y los permisos de Nextcloud a ciegas, vamos a proteger las carpetas:

```text
config/ (IMPORTANTE)
custom-apps/
data/
```

Los objetivos que buscamos con la protección de estos archivos son:

- ✅ Que el contenedor pueda **leer/escribir** lo que Nextcloud necesita.
- ✅ Que los usuarios no puedan acceder directamente mediante HTTP.
- ✅ Que **config.php** no sea descargable desde el navegador.

Para hacer una prueba, haremos un `curl` a los directorios, que realmente no deberían ser accesibles gracias a la seguridad del servicio:

```bash
curl -i 192.168.1.10:8080/config/config.php
HTTP/1.1 404 Not Found
Date: Wed, 19 Aug 2026 21:30:14 GMT

curl -i 192.168.1.10:8080/data
HTTP/1.1 404 Not Found
Date: Wed, 19 Aug 2026 21:29:16 GMT
```

Viendo estos resultados, comprobamos que el propio Nextcloud filtra estas páginas, haciendo que no se expongan. Esto hace que nos ahorremos una parte de la configuración en el archivo **config.php**.

---

## 3. 🐘 Configuración de PHP

Toda la configuración relacionada con el propio **Nextcloud** depende de PHP, así que vamos a revisar las configuraciones que afecten a la seguridad o a la disponibilidad.

Lo que principalmente vamos a configurar es:

```text
memory_limit
upload_max_filesize
post_max_size
max_execution_time

Junto a algunas funciones de PHP
```

Lo que buscamos con cada uno de esos parámetros es:

| Parámetro | Objetivo |
|---|---|
| `memory_limit` | Suficiente para Nextcloud, sin que sea excesiva. |
| `upload_max_filesize` | Límite razonable para la subida de archivos. |
| `post_max_size` | Debe ser aproximadamente igual a `upload_max_filesize`. |
| `max_execution_time` | Evitar procesos PHP innecesarios. |

Para conocer los valores actuales de los parámetros mencionados, usaremos el siguiente comando:

```bash
docker exec nextcloud php -i | grep -E "memory_limit|upload_max_filesize|post_max_size|max_execution_time"

max_execution_time => 0 => 0
memory_limit => 512M => 512M
post_max_size => 512M => 512M
upload_max_filesize => 512M => 512M
```

> ℹ️ Al ser una máquina pequeña, y teniendo en cuenta los recursos virtuales de los que disponemos, estos valores por defecto son adecuados y, de momento, no hace falta cambiarlos.

---

## 4. 🧩 Aplicaciones de Nextcloud

Al instalar Nextcloud, por defecto vienen instaladas aplicaciones de las que, en muchos casos, podemos prescindir al no ser necesarias.

En este caso, las aplicaciones que se instalaron por defecto son:

```text
Activity
AppAPI
Auditing / Logging
Brute-force settings
Collaborative tags
Comments
Contacts Interaction
Dashboard
Default Encryption Module
Deleted files
External storage support
Federation
File reminders
File sharing
Files download limit
First run wizard
LDAP user and group backend
Log Reader
Monitoring
Nextcloud Webhook Support
Nextcloud announcements
Notifications
Office
PDF viewer
Password policy
Photos
Privacy
Recommendations
Share by mail
Support
Suspicious Login
Teams
Temporary files lock
Text
Two-Factor Authentication via Nextcloud notification
Two-Factor TOTP Provider
Update notification
Usage survey
User status
Versions
Weather status
```

Las aplicaciones de las que vamos a prescindir y que vamos a desinstalar son:

| Aplicación | Motivo |
|---|---|
| **AppAPI** | Añade infraestructura para aplicaciones externas. No es necesaria para un Nextcloud básico. |
| **Contacts Interaction** | Funcionalidad adicional que no se necesita para almacenamiento. |
| **Federation** | Permite conectar Nextcloud con otros servidores. No es necesaria en este caso. |
| **LDAP user and group backend** | Solo es necesaria si se va a utilizar LDAP/AD. |
| **Nextcloud Webhook Support** | No es necesaria para el laboratorio inicial. |
| **Office** | Solo si no se va a utilizar la edición de documentos online. |
| **Recommendations** | Funcionalidad adicional. |
| **Share by mail** | Si no se van a compartir archivos mediante correo. |
| **Teams** | No es necesaria para almacenamiento básico. |
| **Weather status** | Completamente prescindible. |
| **Usage survey** | Telemetría/estadísticas que no necesitas. |
| **Sources** | Si no se utilizan las funcionalidades que dependen de ella. |

---

## 5. 🔑 Política de contraseñas

Hemos visto que una de las aplicaciones que tenemos instaladas es **Password Policy**, así que vamos a aprovecharla.

Con ella vamos a ajustar ciertas características que deben cumplir las contraseñas de los usuarios para garantizar su seguridad. Así conseguiremos **evitar contraseñas débiles**.

Vamos a configurar, como mínimo:

- 🔢 Longitud mínima: **12 caracteres**.
- 🔠 Exigir **mayúsculas**.
- 🔡 Exigir **minúsculas**.
- 🔢 Exigir **números**.
- 🔣 Exigir **caracteres especiales**.
- 🚫 Impedir contraseñas **demasiado comunes**.

Para hacer estos ajustes, iremos en Nextcloud a:

> **Configuración de administración** → **Seguridad** → **Política de contraseñas**

y ahí asignaremos los ajustes mencionados.

### ➕ Extra

Una de las opciones que también podemos implementar es la **Comprobación de contraseñas filtradas en haveibeenpwned.com**.

Esto funciona comprobando el hash de los primeros 5 caracteres de la contraseña y comprobando ese mismo hash en la base de datos de haveibeenpwned.

---

## 6. 🛡️ Protección contra fuerza bruta

En este apartado usaremos la aplicación **Brute-force settings**.

Nextcloud detecta múltiples intentos de autenticación fallidos y aplica una limitación para dificultar los ataques de fuerza bruta contra las cuentas.

La idea de la configuración de esta aplicación es:

```text
Intentos de login
       ↓
Muchos fallos
       ↓
Nextcloud detecta
       ↓
Limitación temporal
       ↓
Ataque ralentizado
```

Entraremos en:

> **Configuración de administración** → **Seguridad** → **Listas de permitidos de la fuerza bruta**

y habilitaremos la opción.

En la sección inferior tenemos la opción de habilitar una *whitelist* de IPs con comentarios para identificarlas, algo que de momento no será necesario.

### ➕ Extra

Esta última opción que hemos habilitado nos será muy útil para poder identificar ataques de fuerza bruta en nuestro **Wazuh** cuando esté configurado, siguiendo una ruta parecida a:

```text
Múltiples intentos de login
 ↓
Nextcloud
 ↓
Brute-force protection
 ↓
Logs
 ↓
Wazuh
 ↓
Alerta
```

Así, además de tener la protección activada, dispondremos de evidencias de lo que Wazuh puede detectar.

---

## 7. 📱 Autenticación de dos factores (2FA)

Con este apartado, los usuarios tendrán que introducir un código temporal cuando quieran iniciar sesión.

Al tener dos aplicaciones que hacen esto (**Two-Factor Authentication via Nextcloud notification** y **Two-Factor TOTP Provider**), en este caso usaremos **TOTP**, que son códigos temporales generados por una aplicación de autenticación.

Para habilitar esta opción, tendremos que ir al mismo apartado que en las secciones anteriores y habilitar **Autenticación de dos factores**.

Una vez activa, podremos especificar en qué grupos de usuarios está activada esta opción.

Otra protección que también podemos añadir a la cuenta de administrador es un código OTP mediante una aplicación de autenticación, escaneando un código QR. Para habilitarlo, iremos a:

> **Configuración de administración** → **Personal** → **Seguridad** → **TOTP (Authenticator app)**

y crearemos los códigos de respaldo.

---

## 8. 🍪 Sesiones y cookies

Queremos que las cookies de sesión de Nextcloud tengan restricciones para dificultar que puedan ser utilizadas en contextos no deseados.

De todas las opciones, las de vital importancia son:

| Opción | Función |
|---|---|
| `secure` | La cookie solo se envía mediante HTTPS. |
| `httponly` | JavaScript no puede acceder a la cookie. |
| `samesite` | Limita el envío de cookies en peticiones **cross-site**. |

> ⚠️ **Importante:** al no disponer de un certificado SSL para poder servir Nextcloud por HTTPS, debemos dejar esa configuración de lado.

Para hacer las otras dos, tendremos que ir al archivo **config.php** y añadir los parámetros **`session_lifetime`** y **`session_keepalive`**, asignando los siguientes valores:

```php
'session_lifetime' => 86400,
'session_keepalive' => false,
```

Esto hace que la duración de las sesiones se limite a **24 horas** y evita mantener activa una sesión de manera indefinida simplemente porque el usuario sigue interactuando.

Hecho eso, solo tendremos que reiniciar el contenedor de Docker:

```bash
sudo docker restart nextcloud
```

---

## 9. 🔗 Configuración de archivos compartidos

En este apartado tenemos que reducir el riesgo de que un usuario pueda compartir archivos de manera demasiado abierta. En este caso, haremos que la compartición sea **por enlace**.

Tendremos que ir a:

> **Administración** → **Compartición**

y buscar las opciones relacionadas con los enlaces públicos, haciendo que no permitan el acceso sin contraseña, activando las casillas:

```text
Pedir siempre la contraseña
Forzar la protección por contraseña
Establecer fecha de caducidad predeterminada para recursos compartidos por enlace o por correo electrónico
```

---

## 10. 📤 Control de subidas y descargas

Como no queremos que nuestro almacenamiento se descontrole de un momento a otro, podemos añadir configuraciones para evitar el uso abusivo del almacenamiento o la subida de grandes cantidades de información sin control.

### Limitar las descargas de enlaces públicos

Para ello, podemos aprovechar uno de los plugins que tenemos instalados, llamado **Files download limit**, el cual nos permite establecer un límite de descargas para un archivo compartido públicamente.

Al pulsar el botón **Compartir**, tendremos que pulsar en **Crear un enlace público**. Esta opción permite compartir un archivo con personas externas sin necesidad de crearles una cuenta ni darles acceso al servidor.

---

## 11. 🗂️ Protección de archivos temporales y versiones

El objetivo de este apartado es evitar que los archivos temporales y las versiones antiguas permanezcan almacenados indefinidamente. Si los mantenemos, el consumo de almacenamiento irá aumentando con el tiempo, además de seguir conservando información que ya no es relevante ni necesaria.

Esta configuración se realiza en el archivo de configuración del servidor (**config.php**). Tendremos que añadir las siguientes líneas al final de dicho archivo:

```php
'versions_retention_obligation' => '30,30',
'trashbin_retention_obligation' => '30,30',
```

Estas dos configuraciones establecen un tiempo de conservación de **30 días**, tanto para las versiones antiguas como para los archivos eliminados.

> ⚠️ **Importante:** los archivos no se eliminan inmediatamente. El servicio los limpia mediante tareas de mantenimiento.

---

## 12. 🔄 Actualizaciones y mantenimiento

Una forma de aumentar considerablemente la estabilidad de nuestro servicio y reducir su exposición a vulnerabilidades es mantener Nextcloud actualizado. Así evitaremos vulnerabilidades conocidas y reduciremos los riesgos derivados de versiones obsoletas.

Esta configuración se hará mediante la línea de comandos con el siguiente comando:

```bash
docker exec -u www-data nextcloud php occ config:system:set upgrade.disable-web --type=boolean --value=true
```

Desglose del comando:

| Fragmento | Qué hace |
|---|---|
| `docker exec -u www-data nextcloud` | Ejecuta un comando en el contenedor indicado con el usuario del servidor web. |
| `php occ config:system:set upgrade.disable-web` | Ejecuta la herramienta de administración por consola del servicio y modifica el parámetro que controla el actualizador web. |
| `--type=boolean --value=true` | Indica que el valor será booleano y desactiva el actualizador web. |

Al utilizar **Docker**, queremos que las actualizaciones se gestionen desde el servidor, llevando un control de las versiones, los cambios y las posibles incompatibilidades.

Así evitamos actualizar el servicio desde la propia interfaz y perder el control sobre el entorno que hemos desplegado.

---

## 13. 📜 Logs y auditoría

En lo que más nos vamos a centrar en este laboratorio es en los **logs**.

En este apartado nos encargaremos de registrar y supervisar la actividad del servicio para poder identificar accesos no deseados, errores y posibles incidentes de seguridad. También prepararemos el entorno para la futura integración con **Wazuh**.

### Activar el registro de la actividad

Entraremos en nuestro archivo de configuración y añadiremos/modificaremos las siguientes líneas:

```php
'log_type' => 'file', // Guarda los registros en un archivo
'loglevel' => 2, // Establece el nivel de registro. 2 corresponde a advertencias
'logfile' => '/var/www/html/data/nextcloud.log', // Define dónde se guarda el archivo de logs
'log_rotate_size' => 104857600, // Establece un máximo de 100 MB antes de rotar el registro
```

Elegimos el nivel **2** para registrar advertencias y errores relevantes sin acumular tantos registros informativos.

---

# ✅ Conclusión final

Si se han realizado correctamente todos los apartados anteriores, se habrá completado oficialmente el proceso de securización de Nextcloud mediante la aplicación de diferentes medidas de hardening orientadas a reforzar la protección de la información, controlar los accesos y reducir la superficie de ataque.

Entre las medidas implementadas destacan:

- 🔑 Políticas de contraseñas.
- 📱 Autenticación multifactor.
- 🛡️ Protección contra ataques de fuerza bruta.
- 🍪 Control de sesiones.
- 🔗 Restricciones en la compartición de archivos.
- 📜 Gestión de registros de actividad.

También se han establecido medidas de mantenimiento y control de actualizaciones, así como ajustes en los límites de subida y en la conservación de archivos.

Con estas actuaciones, Nextcloud dispone de una configuración de seguridad reforzada y preparada para integrarse con **Wazuh**, permitiendo centralizar y analizar sus eventos de seguridad.

> **Estado:** ✅ Proceso de hardening completado.
