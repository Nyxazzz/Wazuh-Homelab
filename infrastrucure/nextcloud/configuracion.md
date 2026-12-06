# CONFIGURACIÓN/HARDENING DE NEXTCLOUD
Este documento consisitirá en los cambios, modificaciones, eliminaciones y añadidos que le haremos frente a la versión por defecto que nos entrega Nextcloud.

Esto documento es importante que se mire después de haber mirado el documento **instalación.md**

## Cabeceras de seguridad

Hay que tener en cuenta una cosa, si se han seguido los pasos de la instalacion, sabremos que Nextcloud se inicia en el puerto 8080 del servidor en el que esta alojado.

Esto significa que las cabeceras HTTP las esta sirviendo Apache, no directamente Nextcloud.

Nextcloud tiene algunas configuraciones de seguridad propias que afectan a las respuestas HTTP, que las genera mediante su configuración.

Para comprobarlas, haremos un curl a la direccion de nextcloud y veremos las cabeceras que tiene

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
Posteriormente, despues de los cambios, veremos las modificaciones que han ocurrido en estas cabeceras.

## Permisos y protección de archivos.
En este apartado queremos evitar que los archivos internos de Nextcloud puedan ser modificados o expuestos de forma indebida.

Como no queremos cambiar el propietario y permisos de Nextlcoud a ciegas, vamos a proteger las carpetas:
```bash
config/ (IMPORTANTE)
custom-apps/
data/
```
Los objetivos que queremos con la protección de estos archivos es:

- El contenedor pueda **leer/escribir** lo que Nextcloud necesita
- Los usuario no puedan acceder directamente mediante HTTP
- **Config.php** no sea descargable desde el navegador

Para hacer una prueba, haremos un curl a los directorios, que realmente no debería de detectarse por la seguridad del servicio.

```bash
curl -i 192.168.1.10:8080/config/config.php
HTTP/1.1 404 Not Found
Date: Wed, 19 Aug 2026 21:30:14 GMT

 curl -i 192.168.1.10:8080/data
HTTP/1.1 404 Not Found
Date: Wed, 19 Aug 2026 21:29:16 GMT
```
Ya viendo estos resultados, vemos que el propio Nextcloud filtra estas páginas haciendo que no se expongan. Esto hace que nos ahorremos una parte de configuración en el archivo **config.php**

## Configuración de PHP.
Toda la configuración relacionada con el propio **Nextcloud** depende PHP, entonces vamos a revisar configuraciones que afecten a la seguridad o disponibidad.

Lo que principalmente vamos a configurar es:

```bash
memory_limit
upload_max_filesize
post_max_size
max_execution_time

Junto a algunas funciones de PHP
```
Lo que buscamos con cada configuración de esos parámetros es:

**memory_limit**: Suficiente para Nextloud, sin que sea excesiva.
**upload_max_filesize**: Limita razonable para la subida de archivos.
**post_max_size**: Debe ser +-= upload_max_size
**max_execution_time**: Evitar procesos PHP innecesarios.

Para saber los parámetos actuales de las configuraciones mencionadas, usaremos el siguiente comando:

```bash
docker exec nextcloud php -i | grep -E "memory_limit|upload_max_filesize|post_max_size|max_execution_time"

max_execution_time => 0 => 0
memory_limit => 512M => 512M
post_max_size => 512M => 512M
upload_max_filesize => 512M => 512M
```
Al ser una máquina pequeña y teniendo en cuenta los componentes virtuales que tenemos, esos datos por defecto estan bien y de momento no hace falta cambiarlos.

## Aplicaciones de Nextcloud
Al insalar Nextcloud, por defecto viene con aplicaciones instaladas que muchas de ellas podemos prescindir al no ser necesarias.

En este caso, las aplicaciones por defecto que se nos instalaron son:

```bash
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
De las que vamos a prescindir y a desinstalar son:

- **AppAPI**: Añade infraestructura para aplicaciones externas. No es necesario para un Nextcloud básico.
- **Contacts Interaction**: Funcionalidad adicional que no se necesita para almacenamiento.
- **Federation**: Permite conectar Nextcloud con otros servidores. No es necesario en este caso
- **LDAP user and group backend**: Solo necesario si se va a utilizar LDAP/AD.
- **Nextcloud Webhook Support**: No necesario para el laboratorio inicial.
- **Office**: Solo si no se va a utilizar edición de documentos online.
- **Recommendations**: Funcionalidad adicional.
- **Share by mail**: Si no se va a compartir archivos mediante correo.
- **Teams**: No necesario para almacenamiento básico.
- **Weather status**:Completamente prescindible.
- **Usage survey**: Telemetría/estadísticas que no necesitas.
- **Sources**: Si no se utiliza las funcionalidades que dependen de ella.

## Política de contraseñas.
Hemos visto que una de las aplicaciones que tenemos instaladas es **Password Policy**, asi que vamos a aprovecharla.

Lo que vamos a hacer con esto es ajustar ciertas características que debe de tener la contraseña de los usuarios para asegurar la seguridad de los mismo.
Con esto vamos a conseguir **evitar contraseñas débiles**.

Vamos a configurar como mínimo:

- Longitud mínima: **12 caracteres**.
- Exigir **mayúsculas.**
- Exigir **minúsculas.**
- Exigir **números.**
- Exigir **caracteres especiales**.
- Impedir contraseñas **demasiado comunes**.

Para hacer estos ajustes tendremos que ir a Nextcloud e ir a **Configuración de Administración** - **Seguridad** - **Política de contraseñas** y ahi asignaremos los ajustes mencionados.

### EXTRA
Una de las opciones que tambien podemos implementar es la **Comprobación de contraseñas filtradas en haveibeenpwned.com.**
Esto funciona comprobando el hash de los primero 5 caracteres de la contraseña y comprobando ese mismo hash en la base de datos de haveibeenpwned.


## Protección contra fuerza bruta.
En este apartado usaremos la aplicación **Brute-Force Settings**.
Nextcloud detecta mútlples intentos de autenticación fallidos y aplica una limitación para dificultar ataques de fuerza bruta  contra las cuentas

La idea de la configuración de esta aplicación es:
```bash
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
Entraremos en **Configuración de Administración** - **Seguridad** - **Listas de permitidos de la Fuerza Bruta** y habilitaremos la opción.
La sección de abajo de esta, tenemos la opcion de habilitar una whitelist de IPs con comentarios para identificarlas, cosa que de momento no será necesaria.

### EXTRA
Esta ultima opcion que hemos habilitado, nos será muy útil para poder identificar ataques de fuerza bruta en nuestro Wazuh cuando esté configurado, teniendo una ruta parecida a:

```bash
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

Asi a parte de la protección estar activada, podremos ver que tendremos evidencias de lo que wazuh puede detectar.

## Autenticación de dos factores (2FA)
Este apartado habla de que los usuarios tendrán que hacer uso de un codigo temporal cuando quieran iniciar sesión.

Al tener 2 aplicaciones que hagan esto (**Two-Factor Authentication via Nextcloud notification** y **Two-Factor TOTP Provide**), en estecaso usaremos TOTP, que son códigos temporales generados por una aplicación de autenticación

Para habilitar esta opción, tendremos que irnos al mismo apartado en los ultimos apartados anteriores y habilitar **Autenticación de dos factores**.

Una vez activo, podremos especificar en que grupos de usuarios esta activado esta opción

Una cosa que también podremos añadir como protección de la cuenta de administrador es ponerle codigo OTP mediante una aplicacion es de autenticación escaneando un QR.
Para habilitarlo, iremos a **Configuraciones de administración** - **Personal** - **Seguridad** - **TOTP (Authenticator app)** y crear codigos de respaldo.

## Sesiones y cookies.
Queremos que las cookies de sesión de Nextcloud tengan restricciones para dificultar que puedan ser utilizados en contextos no deseados.

De todas las opciones, las de vital importancia son:

**secure**: la coolie solo envia mediante HTTPS.
**httponly**: JavaScript no puede acceder a la cookie.
**samesite**: Limita el envío de cookies en peticiones **cross-site**

### IMPORTANTE.
AL nosotros no tener un certificado SSL para poder obetener HTTPS en Nextcloud, debemos de dejar esa configuración de lado.

Para hacer las otras dos, tendremos que ir al archivo **config.php** y añadiremos los apartados **"sessiion_lifetime** y **session_keepalive**, asignando los siguientes valores:

```bash
'session_lifetime' => 86400,
'session_keepalive' => false,
```

Esto hace que la duracion de las sessiones se limiten a 24 horas y evita manener activa una sesión simplemente porque el usuario sigue interactuando de manera indefinida.

Hecho eso, ya solamente tendremos que reiniciar el servicio de docker.
```bash
sudo docker restart nextcloud
```

## Configuración de archivos compartidos.
En este apartado tendremos que reducir el riego de que un usuario pueda compartir archivos de manera muy abierta.
En este caso, haremos que la compartición sea **por enlace**.

Tendremos ir a **Administración** - **Compartición** y buscaremos las opciones relacionadas con los enlaces públicos, haciendo que no permitan acceso sin contraseña, activando las casillas:

```bash
Pedir siempre la contraseña
Forzar la protección por contraseña
Establecer fecha de caducidad predeterminada para recurtsos compartidos por enlace o por correo electronico.
```


## Control de Subidads y Descargas en Nextcloud
Como no queremos que nuestro almacenamiento se descontrole de un momento a otro, poemos añadir configuraciones para evitar el uso abusivo del almcanemiento o de subir cantidades de informacion sin control.

### Limitar las descargas de enlaces públicos
Para hacer esto, podremos aprovechar uno de los plugins que teneos instalado, llamado **Files Download Limit**, el cual nos permite establaecer un limite de descargas de un archivo compartido publicamente.

Al darle al boton **compartir**, tendremos que darle al boton de **Crear un enlace público**. Esta opcion permite compart un archvo con personas externas sin necesidad de crearles una cuenta ni dar acceso al servidor.

## Protección de archivos temporales y versiones.
El objetivo de este apartado es evtar que los archivos temporales y versiones antiguas del servicio permanezcan almacenados indefinidamente. Si mantenemos esto, habra un consumo de almacenamiento que subira proporcionalmente con el tiempo, además que seguiremos conservando información que ya no es relevante ni necesaria.

Esta configuración será en el archivo de configuración del servidor (**config.php**). Tendremos que añadir las siguientes lineas al final de dicho archivo.

```bash
`versions_retention_obligation` => '30,30',
`trashbin_retention_obligation` => '30,30',
```
Estas dos configuraciones establecen un tiempo de conservación tanto de las versiones antiguas como los archivos temporales eliminados de 30 dias.

#### IMPORTANTE
No elimina inmediatamente los archivos. Este servicio los limpia mediante tareas de mantenimiento.

## Actualizaciones y mantenimiento.
Una forma para aumentar considerablemente la estabilidad y la vulneración de nuestro servicio es mantener Nextcloud actualizado. Asi evitaremos vulnerabilidades conocidas y reduciremos riesgos derivados de versiones obsoletas.

Esta configuración se hará mediante la línea de comandos con el siguiente:
```bash
docker exec -u www-data nextcloud php occ config:system:set upgrade.disable-web --type=boolean --value=true
```

Este comando lo que hace ese ejecutar un comando docker con el usuario del servidor web al contenedor indicado.
**(docker exec -u www-data nextcloud)**

Ejecuta la herramienta de administracion por consola de este servicio y modifica un parámetro de configuracion, que en este caso es el que controla el actualizador web.
**(php occ config:system:set upgrade.disable-web)**

Indica que el valor sera booleano y que desactiva el actualizador web.
**(--type=boolean --value=true)**

Al utilizar **Docker**, queremos que las actualizaciones se gestionen desde el servidor, haciendo un control de versiones, los cambios y las posibles incompatibilidades.

Asi evitamos actulizar el servicio desde la propia interfaz y perder el control sobre el entorno que hemos desplegado.

## Logs y auditoria.

En lo que más nos vamos a centrar en este laboratorio es en los **Logs**.
En este apartado tendremos en cuenta registrar y supervisar la actividad del servicio para poder identificar accesos no deseados, errores y posibles incidentes de seguridad.
También prepararemos el entorno para la futura integración con **Wazuh**.

### Activar el registro de la actividad

Entraremos en nuestro archivo de configuración y añadimos/modificaremos las sigueintes líneas:
```bash
'log_type' => 'file', // Guarda los registros en un archivo
'loglevel' => 2, //Establece el nivel de registro. 2 corresponde a advertencias
'logfile' => '/var/www/html/data/nextcloud.log', // Define dónde se guarda el archivo de logs
'log_rotate_size' => 104857600, // Establece un máximo de 100MB antes de rotar el registro
```
Elegimos el nivel **2** para registrar advertencias y errores relevantes sin acumular tantos registros informativos.

# Conclusión Final.

Si se ha realizado todo bien en todos los apartados anteriores, oficialmente se ha completado el proceso de securización de Nextcloud mediante la aplicación de diferentes medidas de hardening orientadas a reforzar la protección de la información, controlar los accesos y reducir la superficie de ataque.

Entre las medidas implementadas destacan la configuración de políticas de contraseñas, autenticación multifactor, protección contra ataques de fuerza bruta, control de sesiones, restricciones en la compartición de archivos y gestión de registros de actividad.

También se han establecido medidas de mantenimiento y control de actualizaciones, así como ajustes en los límites de subida y conservación de archivos.

Con estas actuaciones, Nextcloud dispone de una configuración de seguridad reforzada y preparada para integrarse con Wazuh, permitiendo centralizar y analizar sus eventos de seguridad.

**Estado:** Proceso de hardening completado.



