---
kind: unit

title: "🐳 Semana 00 • Lab 5: Registro Harbor, Cuentas Robot y Políticas"

name: modulo-00-lab-05-harbor

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  docker-tag-and-push-container-images: {}
---

# 🧪 Laboratorio 5: Registro y Publicación de Imágenes con Harbor

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.docker-tag-and-push-container-images
---
::

---

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-00-fundamentos-docker](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

Una vez construidas tus imágenes locales, necesitas distribuirlas a servidores de prueba, producción o a los nodos de tu clúster. Para ello usamos **Harbor**, el registro OCI empresarial de código abierto graduado de la CNCF.

> 📖 **Guía Teórica y Despliegue Local:**  
> Los manifiestos de este laboratorio se encuentran en `📂 $PWD/semana-00-fundamentos-docker/1.ejemplos/05-registro-imagenes-harbor/`.  
> Para detalles arquitectónicos de Harbor empresarial y Helm, consulta la [**Guía Empresarial de Harbor**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/guia-harbor-registry.md).

![Ciclo de Distribución OCI con Registro Local](__static__/lab05-flujo-harbor.svg)

### 📦 Manifiesto de Despliegue Local (`docker-compose.yml`)

Este laboratorio utiliza un registro OCI local compatible v2 y una interfaz web para explorar los repositorios:

```yaml
services:
  # 📦 Registro OCI Local (Compatible con Docker Distribution Registry v2)
  registry:
    image: registry:2
    container_name: registro-local
    restart: unless-stopped
    ports:
      - "5001:5000"
    environment:
      REGISTRY_STORAGE_DELETE_ENABLED: "true"
      REGISTRY_HTTP_SECRET: "secreto-registro-local-cnm"
      REGISTRY_HTTP_HEADERS_Access-Control-Allow-Origin: "['*']"
      REGISTRY_HTTP_HEADERS_Access-Control-Allow-Methods: "['HEAD', 'GET', 'OPTIONS', 'DELETE']"
      REGISTRY_HTTP_HEADERS_Access-Control-Allow-Headers: "['Authorization', 'Accept', 'Cache-Control']"
      REGISTRY_HTTP_HEADERS_Access-Control-Expose-Headers: "['Docker-Content-Digest']"
    volumes:
      - datos-registro:/var/lib/registry
    networks:
      - red-registro

  # 🌐 Interfaz Gráfica Web para explorar repositorios y tags
  registry-ui:
    image: joxit/docker-registry-ui:2
    container_name: registro-ui
    restart: unless-stopped
    ports:
      - "8082:80"
    environment:
      - SINGLE_REGISTRY=true
      - REGISTRY_TITLE=Registro Local Cloud Native Medellín
      - DELETE_IMAGES=true
      - SHOW_CONTENT_DIGEST=true
      - NGINX_PROXY_PASS_URL=http://registry:5000
    depends_on:
      - registry
    networks:
      - red-registro

volumes:
  datos-registro:
    name: datos-registro-local

networks:
  red-registro:
    name: red-registro-local
```

Para levantar el entorno:
**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
docker compose -f $PWD/semana-00-fundamentos-docker/1.ejemplos/05-registro-imagenes-harbor/docker-compose.yml up -d
```
Esto iniciará el registro OCI local en el puerto `5001` y la interfaz gráfica web en **[http://localhost:8082](http://localhost:8082)**.

---

### 1. Iniciar Sesión en el Registro (`docker login`)

> 💡 **Nota para la Opción B (Registro Local con Compose):** Si estás usando el registro local (`localhost:5001`), no necesitas autenticarte (no requiere contraseña). Puedes pasar directamente al **Paso 2**.

```bash
# Autenticación con credenciales o token de Cuenta Robot en Harbor (Opción A):
docker login harbor.cloudnative.local:8080 -u "robot$ci-deployer" -p "tu-token-secreto"
```

### 2. Etiquetar las Imágenes con Nomenclatura OCI (`docker tag`)

Docker necesita conocer el registro de destino mediante el prefijo del tag:

> 🏷️ **Nomenclatura Obligatoria:** `<host-registro>/<proyecto>/<nombre-imagen>:<tag>`

```bash
# Si estás usando el registro local con Docker Compose (Opción B):
REGISTRO="localhost:5001"
PROYECTO="cafeteria"

# Si estás usando un servidor Harbor empresarial / remoto (Opción A):
# REGISTRO="harbor.cloudnative.local:8080"
# PROYECTO="cafeteria"

# Etiquetamos las imágenes construidas en los laboratorios anteriores:
docker tag mi-web-estatica:v1.0 ${REGISTRO}/${PROYECTO}/mi-web-estatica:v1.0
docker tag mi-api-cnm:v1.0      ${REGISTRO}/${PROYECTO}/mi-api-cnm:v1.0
docker tag greca-backend:v1.0    ${REGISTRO}/${PROYECTO}/greca-backend:v1.0
docker tag app-ventas:v1.0       ${REGISTRO}/${PROYECTO}/app-ventas:v1.0

# Verificar los alias creados (no duplican espacio en disco)
docker images | grep ${PROYECTO}
```

### 3. Publicar las Imágenes (`docker push`)
```bash
docker push ${REGISTRO}/${PROYECTO}/mi-api-cnm:v1.0
```

> ⚡ **Reutilización de Capas:** Si luego publicas `greca-backend:v1.0` (que también está basada en `python:3.12-alpine`), verás que Docker indica `Layer already exists`, ahorrando ancho de banda y tiempo.

### 4. Inspección de Artefactos y Escaneo de Seguridad

Dependiendo del entorno que estés utilizando:

* **En la UI del Registro Local (Opción B - [http://localhost:8082](http://localhost:8082)):**  
  Verás el namespace `cafeteria/`, tags, digest SHA-256 inmutable (`sha256:b9b4ef6d...`), tamaño y capas. Al ser un visor ultraligero de desarrollo, no incluye escáner integrado.
* **Escaneo de Vulnerabilidades con Trivy (CLI Local):**  
  Para auditar la imagen directamente en tu máquina:
  ```bash
  docker run --rm -v /var/run/docker.sock:/var/run/docker.sock aquasec/trivy:latest image mi-api-cnm:v1.0
  ```
  *(O con `docker scout cves mi-api-cnm:v1.0`)*. Gracias a `python:3.12-alpine`, obtendrás **0 vulnerabilidades de severidad alta o crítica**.
* **En el Portal Web de Harbor (Opción A):**  
  Verás el badge interactivo con el reporte de Trivy generado automáticamente al hacer push y podrás configurar la política *"Prevent vulnerable images from running"* para bloquear imágenes con fallos críticos.

### 5. Descargar y Ejecutar en Entorno Limpio (`docker pull`)
```bash
# 1. Eliminar la copia local para forzar la descarga de red
docker rmi ${REGISTRO}/${PROYECTO}/mi-api-cnm:v1.0

# 2. Descargar imagen fresca desde Harbor
docker pull ${REGISTRO}/${PROYECTO}/mi-api-cnm:v1.0

# 3. Correr el contenedor desde la imagen del registro
docker run -d -p 8080:8080 --name test-harbor ${REGISTRO}/${PROYECTO}/mi-api-cnm:v1.0

# 4. Probar respuesta y limpiar
curl http://localhost:8080
docker rm -f test-harbor
```

---
