---
kind: unit

title: "🐳 Semana 00 • Conceptos: Fundamentos de Docker (De Código a Contenedor)"

name: modulo-00-fundamentos-docker

createdAt: 2026-10-23
updatedAt: 2026-12-25
tutorials:
  docker-container-management-commands: {}
---

# 🐳 Módulo 00: Fundamentos de Docker — De Código a Contenedor

### 📖 Lectura / Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Revisa este tutorial oficial en iximiuz Labs para marcar esta sección en verde:

::card
---
:content: tutorials.docker-container-management-commands
---
::

---
### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Módulo:** [Fundamentos-Kubernetes / semana-00-fundamentos-docker](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker)
* **Diapositivas (PDF):** [0.Fundamentos-Docker.pdf](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/diapositivas/0.Fundamentos-Docker.pdf)
* **Comunidad Oficial CNCF:** [Cloud Native Medellín en CNCF Community Groups](https://ocgroups.dev/cncf/group/2majk4r)
* **Documentación Oficial:** [Docker Docs](https://docs.docker.com/) • [Referencia de Dockerfile](https://docs.docker.com/reference/dockerfile/) • [Referencia de CLI](https://docs.docker.com/reference/cli/docker/)

### 🗺️ Diagrama de Flujo: De Código a Contenedor

![🐳 Semana 00 • Fundamentos de Docker](__static__/unit-10-diagrama.svg)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

## 🎯 ¿Qué vas a dominar en esta unidad?

1. Qué es realmente un contenedor y en qué se diferencia de una Máquina Virtual pesada.
2. Cómo el Kernel de Linux aísla procesos usando **Namespaces** y limita recursos con **Cgroups**.
3. Cómo escribir un `Dockerfile` desde cero con buenas prácticas (Alpine, usuario no-root, `.dockerignore`, `exec form`).
4. Construir redes bridge personalizadas y entender la resolución DNS interna por nombre entre contenedores.
5. Almacenamiento efímero vs. **Named Volumes** (`docker volume`) vs. **Bind Mounts** (`-v`).
6. Auditoría y escaneo de vulnerabilidades con **Trivy** (`HIGH`, `CRITICAL`).
7. Ciclo de distribución OCI con **Harbor**: autenticación (`docker login`), etiquetado (`docker tag`), publicación (`docker push`) y descarga (`docker pull`).
8. Inferencia de modelos de IA locales en CPU con **Ollama**, límites de recursos y consumo vía API REST.
9. El truco fundamental para cargar imágenes locales en clústeres de **Kind** con `kind load docker-image`.

---

## ☕ La Analogía del Tinto Colombiano

Para no enredarnos con términos extraños, piensa en cómo funciona un buen tinto en Medellín:

```
[ Granos de Café ] ➔ [ Receta: Dockerfile ] ➔ [ Bolsa Sellada: Imagen ] ➔ [ Greca Encendida: Contenedor ]
   (Tu Código)          (Instrucciones)         (Plantilla Inmutable)         (Proceso en Ejecución)
```

* **Los Granos de café:** Es tu código fuente (`app.py`, `index.html`, etc.). La materia prima sin procesar.
* **El `Dockerfile` (La Receta):** Indica cómo tostar, moler y preparar el café paso a paso.
* **La Imagen de Docker (La Bolsa de café sellada):** La bolsa de café molido sellada al vacío que compras en la tienda. Es **inmutable**: la construyes una vez y la puedes llevar a Medellín, Bogotá o Tokio; sabe exactamente igual en todas partes.
* **El Contenedor (La Greca preparando el tinto):** La greca encendida pasando agua caliente por el café molido. La aplicación viva y corriendo, lista para servir peticiones.

---

## 🧠 Máquinas Virtuales vs. Contenedores

* **Máquina Virtual (VM):** Incluye un sistema operativo completo (Guest OS) con su propio kernel encima de un hipervisor (VirtualBox, VMware). Pesa gigabytes y tarda minutos en arrancar.
* **Contenedor:** No duplica el sistema operativo. Comparte el **Kernel de Linux** del anfitrión y aísla los procesos con:
  * **Namespaces:** Dan la ilusión de tener red propia, tabla de procesos propia (PID 1) y sistema de archivos propio.
  * **Cgroups (Control Groups):** Establecen techos de consumo de CPU y memoria RAM para proteger al host.

---

## 🛠️ Comandos Esenciales de Docker

| Acción | Comando | ¿Qué hace? |
| :--- | :--- | :--- |
| **Construir imagen** | `docker build -t mi-app:v1.0 .` | Lee el `Dockerfile` en el directorio actual y crea la imagen con etiqueta `mi-app:v1.0`. |
| **Listar imágenes** | `docker images` | Muestra las imágenes almacenadas localmente. |
| **Correr contenedor** | `docker run -d -p 8080:80 --name mi-servidor mi-app:v1.0` | `-d`: segundo plano, `-p`: mapeo de puerto (host:contenedor), `--name`: nombre amigable. |
| **Ver contenedores activos** | `docker ps` | Muestra qué contenedores están corriendo actualmente. |
| **Ver todos (incluidos caídos)** | `docker ps -a` | Permite revisar contenedores detenidos o con error. |
| **Ver logs en vivo** | `docker logs -f mi-servidor` | Sigue en tiempo real la salida estándar y errores de la aplicación. |
| **Entrar a la terminal** | `docker exec -it mi-servidor sh` | Abre una sesión interactiva dentro del contenedor. |
| **Detener contenedor** | `docker stop mi-servidor` | Envía una señal limpia `SIGTERM` para apagarlo. |
| **Eliminar contenedor** | `docker rm mi-servidor` | Borra el contenedor detenido del disco. |
| **Crear red bridge** | `docker network create mi-red` | Crea una red privada con resolución DNS automática por nombre. |
| **Crear volumen** | `docker volume create mi-volumen` | Crea un volumen administrado que persiste datos fuera del ciclo de vida del contenedor. |
| **Etiquetar imagen** | `docker tag mi-app:v1.0 mi-registro.io/equipo/mi-app:v1.0` | Asigna un nuevo tag con la URL del registro de destino. |
| **Iniciar sesión en registro** | `docker login mi-registro.io` | Autentica contra un registro OCI como Harbor o Docker Hub. |
| **Publicar imagen** | `docker push mi-registro.io/equipo/mi-app:v1.0` | Sube la imagen empaquetada al registro remoto. |
| **Descargar imagen** | `docker pull mi-registro.io/equipo/mi-app:v1.0` | Descarga la imagen remota a tu máquina o nodo. |
| **Escanear seguridad** | `trivy image --severity HIGH,CRITICAL mi-app:v1.0` | Analiza vulnerabilidades conocidas (CVEs) en la imagen. |

---

## 🚀 Preparación del Entorno: Clonar el Repositorio

Para ejecutar las prácticas de este módulo con total seguridad, evitar errores de contexto (*context not found*) o rutas relativas incorrectas, **clona el repositorio oficial** en tu terminal y sitúate en la raíz del proyecto:

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

> [!IMPORTANT]
> 📁 **Regla de Oro: Rutas Absolutas con `$PWD`:**  
> A lo largo de toda esta unidad, **todos los comandos utilizan la variable de entorno `$PWD`** (ej. `$PWD/semana-00-fundamentos-docker/...`) para construir la **ruta absoluta** exacta en tu sistema o en la terminal web de Labs.iximiuz.  
> Esto garantiza que **puedes ejecutar cualquier comando desde la raíz del repositorio sin necesidad de cambiar de carpeta (`cd`) entre laboratorios**, eliminando por completo los errores de archivos no encontrados.

---

---

## 🧭 Laboratorios Prácticos de este Módulo

Completa los laboratorios prácticos en las siguientes unidades del curso:

| Unidad | Laboratorio | Descripción |
| :--- | :--- | :--- |
| **Lab 01** | **Servidor Web Estático con Nginx** | Nginx Alpine (~25 MB), proceso en primer plano y HTML. |
| **Lab 02** | **API en Python con Variables de Entorno** | Usuario no-root (`appuser`), `ENV`, `.dockerignore` y UI interactiva. |
| **Lab 03** | **Redes en Docker y Microservicios** | Red bridge custom (`red-cafetera`), DNS interno y comunicación Backend-Frontend. |
| **Lab 04** | **Almacenamiento y Volúmenes** | Datos efímeros vs Named Volumes y Bind Mounts con persistencia real. |
| **Lab 05** | **Registro y Publicación con Harbor** | Autenticación con Cuentas Robot, `docker tag`, `push` y auditoría Trivy. |
| **Lab 06** | **IA Local en Docker con Ollama** | Inferencia de LLM (Qwen2.5) en CPU con límites cgroups y Modelfile DevOps. |
| **Retos Rotos** | **Los 5 Retos Rotos de la Semana 00** | Depuración de fallos reales típicos de contenedores y puente a Kind. |

---

