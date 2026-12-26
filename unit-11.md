---
kind: unit

title: "🐳 Semana 00 • Lab 1: Servidor Web Nginx en Alpine"

name: modulo-00-lab-01-nginx

createdAt: 2026-10-23
updatedAt: 2026-12-25

challenges:
  docker-101-container-run: {}
---

# 🧪 Laboratorio 1: Servidor Web Estático con Nginx

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial de iximiuz Labs para validar tus conocimientos prácticos y marcar este módulo en verde:

::card
---
:challenge: challenges.docker-101-container-run
---
::

---

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-00-fundamentos-docker](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

### 🗺️ Diagrama: Contenedor Nginx y Port Mapping

![🐳 Semana 00 • Lab 1: Nginx en Alpine](__static__/unit-11-diagrama.svg)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

Aprende a empaquetar una página web estática dentro de un contenedor Nginx ultra ligero. Los archivos de este laboratorio se encuentran en:  
📂 `semana-00-fundamentos-docker/1.ejemplos/01-servidor-web-html/`

### 1. Prepara la terminal

Los archivos ya están en el repositorio. Puedes consultar [index.html](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-00-fundamentos-docker/1.ejemplos/01-servidor-web-html/index.html) mientras haces la práctica.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

### 2. Revisa el Dockerfile

La parte `@sha256:…` identifica la versión exacta de la imagen base. Docker usará este archivo al construir la imagen.

```dockerfile
# 1. Imagen base oficial y ligera basada en Alpine Linux
FROM nginx:alpine@sha256:25a0ee122bb000ec1286aa01f6dd34c8e01fb1a2c730e723398c513093cdc2c8

# 2. Copiamos nuestro archivo index.html dentro de la ruta pública de Nginx
COPY index.html /usr/share/nginx/html/index.html

# 3. Documentamos que el contenedor escucha peticiones en el puerto 80
EXPOSE 80

# 4. Comando que se ejecuta al encender el contenedor (en primer plano para que no se apague)
CMD ["nginx", "-g", "daemon off;"]
```

### 3. Construye y corre el contenedor con ruta absoluta:
```bash
# 1. Construir la imagen referenciando la ruta absoluta del laboratorio
docker build -t mi-web-estatica:v1.0 $PWD/semana-00-fundamentos-docker/1.ejemplos/01-servidor-web-html

# 2. Correr el contenedor en segundo plano mapeando el puerto 8080:80
docker run -d -p 8080:80 --name mi-servidor-web mi-web-estatica:v1.0

# 3. Probar en terminal o abrir http://localhost:8080
curl --retry 5 --retry-connrefused -I http://localhost:8080

# Espera HTTP/1.1 200 OK antes de continuar.

# 4. Ver las últimas solicitudes
docker logs --tail 10 mi-servidor-web

# 5. Comprobar el archivo dentro del contenedor
docker exec mi-servidor-web ls /usr/share/nginx/html/index.html

```

**Opcional** · Si tienes Trivy instalado, revisa la imagen y su configuración.

```bash
trivy image --severity HIGH,CRITICAL mi-web-estatica:v1.0
trivy config $PWD/semana-00-fundamentos-docker/1.ejemplos/01-servidor-web-html

```

**Limpieza** · Al terminar, libera los puertos para la siguiente práctica.

```bash
docker rm -f mi-servidor-web
```

> [!TIP]
> 🛡️ **Instalación de Trivy:**
> Para instalar la herramienta Trivy en tu máquina (Homebrew en macOS, Linux, WSL) o correrla directamente sin instalar nada utilizando el contenedor efímero oficial (`docker run aquasec/trivy`), consulta la [**Guía Completa de Seguridad y Escaneo de Contenedores con Trivy**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/guia-trivy-seguridad.md).


---
