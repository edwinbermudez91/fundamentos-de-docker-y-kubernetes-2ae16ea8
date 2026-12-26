---
kind: unit

title: "🐳 Semana 00 • Lab 2: API REST en Python y Variables de Entorno"

name: modulo-00-lab-02-python-api

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  docker-write-first-dockerfile: {}
---

# 🧪 Laboratorio 2: API en Python con Variables de Entorno

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.docker-write-first-dockerfile
---
::

---

### 🗺️ Diagrama Visual

![🐳 Semana 00 • Lab 2: API REST en Python y Variables de Entorno](__static__/unit-12-diagrama.svg)


* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-00-fundamentos-docker](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

Aprende a crear y empaquetar un microservicio en Python parametrizado mediante variables de entorno que ofrece una **experiencia interactiva dual**:
* 🌐 **En el Navegador:** Interfaz web visual y animada con la taza de tinto paisa humeante, sonido con Web Audio API, simulador de variables de entorno y telemetría de Kubernetes.
* 📡 **En Terminal o Kubernetes:** Respuesta limpia en JSON para `curl`, scripts y probes de salud (`/health`).

Los archivos de este laboratorio se encuentran en:  
📂 `$PWD/semana-00-fundamentos-docker/1.ejemplos/02-app-python-api/`

### 1. Prepara la terminal

Los archivos ya están en el repositorio. Puedes consultar [app.py](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-00-fundamentos-docker/1.ejemplos/02-app-python-api/app.py) mientras haces la práctica.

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
# 1. Usamos una imagen base oficial con versión fijada (pinned tag) sobre Alpine Linux (~50MB)
FROM python:3.12-alpine@sha256:3ed2b2d6f92e4b4fce1ae0ea0e6759f05799626387ec288962e947565ab7d3dc

# 2. 🛡️ Buenas Prácticas de Seguridad: Crear usuario y grupo sin privilegios (Least Privilege)
# En Docker y Kubernetes, correr como 'root' (UID 0) es una mala práctica.
# Creamos el grupo y usuario 'appuser' con UID y GID 10001:
RUN addgroup -g 10001 -S appgroup && \
    adduser -u 10001 -S appuser -G appgroup

# 3. Definimos la carpeta de trabajo dentro del contenedor
WORKDIR /app

# 4. Copiamos el código asignando la propiedad directamente al usuario no-root (--chown)
COPY --chown=appuser:appgroup app.py .

# 5. Definimos variables de entorno por defecto (pueden ser sobrescritas al correr)
ENV PORT=8080
ENV MENSAJE="¡Hola desde mi contenedor en Cloud Native Medellín! 🏔️☕"

# 6. 🔒 Cambiamos al usuario sin privilegios antes del comando de inicio
# A partir de esta línea, la aplicación NO corre como root
USER appuser

# 7. Documentamos el puerto que escucha la aplicación
EXPOSE 8080

# 8. 🩺 Comprobación de salud (Health Check) para monitorear el estado del contenedor
# Mitiga la desconfiguración de seguridad/calidad al permitir que Docker detecte si la app responde
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q -O /dev/null http://localhost:8080/health || exit 1

# 9. Ejecutamos la aplicación en primer plano (PID 1) usando la forma exec (corchetes)
# Esto asegura que reciba señales del sistema operativo (SIGTERM) para apagado limpio
CMD ["python", "app.py"]
```

### 3. Construye y prueba la API

Ejecuta un paso a la vez. En `/health` busca `"status": "ok"`. La segunda instancia debe mostrar el mensaje personalizado en el puerto 8081.

```bash
# 1. Construir la imagen referenciando la ruta absoluta del microservicio
docker build -t mi-api-cnm:v1.0 $PWD/semana-00-fundamentos-docker/1.ejemplos/02-app-python-api

# 2. Correr el contenedor en puerto 8080
docker run -d -p 8080:8080 --name test-docker mi-api-cnm:v1.0

# 3. Probar en terminal (Respuesta JSON) o abrir http://localhost:8080 en el navegador
curl --retry 5 --retry-connrefused http://localhost:8080

# 4. Probar probe de salud de Kubernetes
curl --retry 5 --retry-connrefused http://localhost:8080/health

# 5. Comprobar que corre como usuario no-root (Seguridad)
docker exec test-docker whoami
# Salida: appuser (UID: 10001)

# 6. Sobrescribir variable de entorno en tiempo de ejecución con -e
docker run -d -p 8081:8080 -e MENSAJE="¡Saludos desde el Poblado en Medellín! ☕" --name test-docker-env mi-api-cnm:v1.0
curl --retry 5 --retry-connrefused http://localhost:8081

```

**Opcional** · Si tienes Trivy instalado, revisa la imagen y su configuración.

```bash
trivy image --severity HIGH,CRITICAL mi-api-cnm:v1.0
trivy config $PWD/semana-00-fundamentos-docker/1.ejemplos/02-app-python-api

```

**Limpieza** · Al terminar, libera los puertos para la siguiente práctica.

```bash
docker rm -f test-docker test-docker-env
```

---
