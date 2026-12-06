# ☁️ INSTALACIÓN Y DESPLIEGUE DE NEXTCLOUD

> ✅ **Estado: instalación completada.**
> Nextcloud ya está instalado y en funcionamiento en la **VM-01 (Ubuntu Server)** del laboratorio. Este documento **no repite el proceso de instalación**: resume cómo está desplegado el servicio y remite al repositorio donde está documentado paso a paso.

---

## 📑 Índice

- [¿Por qué no se detalla aquí la instalación?](#-por-qué-no-se-detalla-aquí-la-instalación)
- [Repositorio de referencia](#-repositorio-de-referencia)
- [Resumen del despliegue](#-resumen-del-despliegue)
- [Papel de Nextcloud en el homelab](#-papel-de-nextcloud-en-el-homelab)
- [Comprobación rápida del servicio](#-comprobación-rápida-del-servicio)
- [Siguiente paso](#-siguiente-paso)

---

## ❓ ¿Por qué no se detalla aquí la instalación?

La instalación y el despliegue de Nextcloud ya se realizaron y se documentaron en detalle en un **proyecto independiente**. Para no duplicar contenido ni mantener dos guías distintas del mismo proceso, este repositorio se centra en lo que es propio del homelab:

- 🔒 El **hardening** del servicio.
- 🛡️ Su **monitorización** con Wazuh.
- ⚔️ Las **pruebas de ataque** contra él y el análisis de las evidencias que dejan.

---

## 🔗 Repositorio de referencia

| | |
|---|---|
| **Proyecto** | ☁️ **Nextcloud Deployment** |
| **Enlace** | https://github.com/Nyxazzz/nextcloud-deployment |
| **Contenido** | Despliegue completo de Nextcloud con Docker Compose y MariaDB sobre Ubuntu Server |

Documentos de ese repositorio más útiles para este laboratorio:

| Documento | Qué encontrarás |
|---|---|
| 🛠️ [Instalación](https://github.com/Nyxazzz/nextcloud-deployment/blob/main/docs/instalacion.md) | Preparación del servidor, instalación de Docker y despliegue paso a paso |
| 🐳 [docker-compose.yml](https://github.com/Nyxazzz/nextcloud-deployment/blob/main/docs/docker-compose.yml) | Definición de los contenedores `nextcloud` y `nextcloud-db` |
| ⚙️ [Configuración básica](https://github.com/Nyxazzz/nextcloud-deployment/blob/main/docs/configuracion.md) | Asistente inicial, dominios de confianza, cron y apps |
| 🔧 [Mantenimiento](https://github.com/Nyxazzz/nextcloud-deployment/blob/main/docs/mantenimiento.md) | Actualizaciones, logs y comandos `occ` |
| 🩺 [Solución de problemas](https://github.com/Nyxazzz/nextcloud-deployment/blob/main/docs/solucion-problemas.md) | Errores habituales y cómo resolverlos |

---

## 🏗️ Resumen del despliegue

Lo que hay en marcha actualmente en la VM-01:

| Componente | Contenedor | Puerto | Persistencia |
|---|---|---|---|
| Nextcloud (Apache + PHP) | `nextcloud` | `8080 → 80` | `/srv/nextcloud/data` |
| MariaDB 10.5 | `nextcloud-db` | interno (3306) | `/srv/nextcloud/db` |

Puntos clave del despliegue:

- 🐳 **Docker Compose** orquesta los dos contenedores; el servicio se levanta con un único `docker compose up -d`.
- 🗄️ **MariaDB** actúa como base de datos de Nextcloud y solo es accesible desde la red interna de Docker.
- 💾 **Volúmenes persistentes** en `/srv/nextcloud/`, de modo que los datos sobreviven a reinicios y recreaciones de los contenedores.
- 🌐 Nextcloud queda accesible en **`http://IP-SERVIDOR:8080`**.

> ℹ️ Las cabeceras HTTP de Nextcloud las sirve el **Apache que incluye la imagen oficial** dentro del contenedor. Esto es importante para entender los cambios de [configuracion.md](configuracion.md).

---

## 🎯 Papel de Nextcloud en el homelab

```mermaid
flowchart LR
    A["⚔️ Nodo atacante<br/>(Neko Void OS)"] -->|"Pruebas de ataque"| N
    subgraph VM1["🖥️ VM-01 · Ubuntu Server"]
        N["☁️ Nextcloud :8080<br/>(Docker)"]
    end
    N -->|"Logs / eventos"| W["🛡️ VM-02 · Wazuh"]
```

Nextcloud es el **servicio objetivo** del laboratorio: una aplicación web real, con autenticación, gestión de archivos y usuarios, sobre la que se aplicará hardening, se lanzarán ataques controlados y cuya actividad se monitorizará con Wazuh.

---

## ✅ Comprobación rápida del servicio

Como la instalación ya está hecha, basta con verificar que todo sigue funcionando:

```bash
# Ver el estado de los contenedores
sudo docker ps --filter "name=nextcloud"
```

```bash
# Comprobar que Nextcloud responde (debe devolver una redirección 302 hacia /login)
curl -I http://IP-SERVIDOR:8080
```

Si algún contenedor no está levantado, consulta la guía de [solución de problemas](https://github.com/Nyxazzz/nextcloud-deployment/blob/main/docs/solucion-problemas.md) del repositorio de referencia.

---

## ➡️ Siguiente paso

Con Nextcloud desplegado, el siguiente paso es aplicar el **hardening** del servicio:

### 👉 [configuracion.md](configuracion.md)
