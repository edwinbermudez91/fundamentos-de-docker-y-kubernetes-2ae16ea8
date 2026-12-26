---
kind: unit

title: "🐳 Semana 00 • Retos: El Puente a Kind y los 5 Retos Rotos de Docker"

name: modulo-00-retos-rotos

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  fix-go-container-image-broken-by-recent-change: {}
---

# 🌉 El Puente a Kubernetes: Cargar Imágenes Locales en Kind

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.fix-go-container-image-broken-by-recent-change
---
::

---

### 🗺️ Diagrama Visual

![🐳 Semana 00 • Retos: El Puente a Kind y los 5 Retos Rotos de Docker](__static__/unit-17-diagrama.svg)


* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-00-fundamentos-docker](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

Cuando uses un clúster local con **Kind**, Kubernetes por defecto intentará buscar las imágenes en Docker Hub o en registros remotos. Para usar imágenes construidas en tu computador sin publicarlas en internet:

**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
# Carga la imagen local directamente dentro de los nodos del clúster Kind
kind load docker-image mi-api-cnm:v1.0 --name cnm-lab
```

¡Y en tus manifiestos de Kubernetes solo debes configurar `imagePullPolicy: IfNotPresent`!

---

## 🛠️ Guías y Recursos de Referencia (GitHub)

Para profundizar en los aspectos teóricos y buenas prácticas de producción, consulta las guías oficiales en el repositorio:

* 🛡️ [**Guía de Seguridad y Escaneo de Vulnerabilidades con Trivy**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/guia-trivy-seguridad.md): Auditoría de CVEs, mejores prácticas de Dockerfiles y comparación de distribuciones base.
* ⚓ [**Guía Empresarial de Harbor Registry**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/guia-harbor-registry.md): Arquitectura de microservicios, Cuentas Robot, políticas de retención y despliegue con Helm.
* 🤖 [**Guía de IA Local con Ollama**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/guia-ollama-ia-local.md): Aceleración por hardware, matriz de memoria de modelos LLM y directivas de seguridad corporativa.
* ☕ [**De un Tinto Colombiano a Kubernetes**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/de-un-tinto-a-kubernetes.md): La historia completa que conecta la venta de tinto en el Metro de Medellín con el Control Plane, Pods, Deployments y Services.

---

## 💥 Los 5 Retos Rotos de la Semana 00

En el repositorio oficial:  
🔗 [**semana-00-fundamentos-docker/2.reto-roto/**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker/2.reto-roto)

Te enfrentarás a los 5 errores reales más frecuentes en contenedores. Cada reto incluye código que falla a propósito para que entrenes tus habilidades de diagnóstico:

| Reto | Tipo de Falla / Tema | Diagnóstico Clave | Enlace al Reto en GitHub |
| :---: | :--- | :--- | :--- |
| **01** | Proceso en segundo plano apaga el contenedor (PID 1) | `docker ps -a` muestra terminación inmediata. Nginx no corre con `daemon off;`. | 🔗 [Ver Reto 01: Dockerfile Roto](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker/2.reto-roto/01-dockerfile-roto) |
| **02** | Contenedor crashea por falta de variable de entorno (`ENV`) | `docker logs` revela excepción en Python por variable `APP_SECRET_TOKEN` ausente. | 🔗 [Ver Reto 02: Variable Faltante](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker/2.reto-roto/02-variable-entorno-faltante) |
| **03** | Contenedor vulnerable ejecutándose como `root` (Seguridad) | `docker run whoami` responde `root` (UID 0), violando las directivas de seguridad. | 🔗 [Ver Reto 03: Contenedor Root](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker/2.reto-roto/03-contenedor-como-root) |
| **04** | Fuga de contraseñas y secretos por falta de `.dockerignore` | `COPY . .` empaqueta archivos `.env` privados dentro de las capas de la imagen. | 🔗 [Ver Reto 04: Archivos Secretos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker/2.reto-roto/04-dockerignore-y-archivos-secretos) |
| **05** | Conexión rechazada por enlace a `127.0.0.1` y puerto desalineado | La app enlaza a localhost interno y rechaza conexiones externas del host. | 🔗 [Ver Reto 05: Host Desalineado](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker/2.reto-roto/05-puerto-y-host-desalineado) |

### 🧪 Comandos para probar los 5 Retos Rotos con Rutas Absolutas:

```bash
# Reto 01: Dockerfile Roto (Proceso en segundo plano apaga el contenedor)
docker build -t reto-docker-01 $PWD/semana-00-fundamentos-docker/2.reto-roto/01-dockerfile-roto
docker run -d --name test-reto-01 -p 8080:80 reto-docker-01
docker ps -a # Observa que se apaga inmediatamente (Exited 0)
docker rm -f test-reto-01

# Reto 02: Variable de Entorno Faltante
docker build -t reto-docker-02 $PWD/semana-00-fundamentos-docker/2.reto-roto/02-variable-entorno-faltante
docker run -d --name test-reto-02 reto-docker-02
docker logs test-reto-02 # Observa KeyError: 'APP_SECRET_TOKEN'
docker rm -f test-reto-02

# Reto 03: Contenedor Ejecutándose como Root
docker build -t reto-docker-03 $PWD/semana-00-fundamentos-docker/2.reto-roto/03-contenedor-como-root
docker run --rm reto-docker-03 whoami # Responde root en lugar de appuser
trivy image --severity HIGH,CRITICAL reto-docker-03

# Reto 04: Dockerignore Ausente y Fuga de Secretos
docker build -t reto-docker-04 $PWD/semana-00-fundamentos-docker/2.reto-roto/04-dockerignore-y-archivos-secretos
docker run --rm reto-docker-04 ls -la /app # Revela el archivo .env privado empaquetado

# Reto 05: Puerto y Host Desalineados
docker build -t reto-docker-05 $PWD/semana-00-fundamentos-docker/2.reto-roto/05-puerto-y-host-desalineado
docker run -d --name test-reto-05 -p 8080:8080 reto-docker-05
curl http://localhost:8080 # Fallo de conexión por enlazar a 127.0.0.1 y puerto 3000
docker rm -f test-reto-05
```

### Entrega en GitHub (+50 XP)

**1. Prepara tu rama.** Crea un [fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/fork) si aún no lo tienes. En una terminal con Git, sustituye `TU-USUARIO` por tu nombre de GitHub. Usa una carpeta distinta de la copia de práctica.

```bash
usuario=TU-USUARIO
if [ ! -d "$HOME/kubecafe-entregas/.git" ]; then
  git clone "https://github.com/$usuario/Fundamentos-Kubernetes.git" "$HOME/kubecafe-entregas"
fi
cd "$HOME/kubecafe-entregas" && git remote -v
```

Comprueba que `origin` apunta a tu cuenta. Si ya tienes una entrega en curso, vuelve a su rama con `git switch "$usuario/semana-00"` y pasa al paso 3. Para empezar una nueva, [sincroniza tu fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/como-sincronizar-tu-fork.md) y ejecuta lo siguiente con el árbol de trabajo limpio.

```bash
git switch main && git pull --ff-only origin main && git switch -c "$usuario/semana-00"
```

**2. Copia los retos.** Conserva los nombres originales y edita solo las copias de tu carpeta personal.

```bash
destino="aportes-comunidad/soluciones-retos/$usuario/semana-00"
mkdir -p "$destino"
cp -Rn semana-00-fundamentos-docker/2.reto-roto/0* "$destino/"
ls "$destino"
```

**3. Corrige y valida.** Debes tener **5 carpetas**. Reproduce el fallo, corrige la copia y comprueba el resultado. Repite la validación después de cada cambio.

```bash
./scripts/verificar-reto.sh "$usuario" semana-00
git status --short
```

**4. Envía la solución.** Cuando pase la validación, revisa que solo incluyas tus soluciones. Sigue la [guía de entrega](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/CONTRIBUTING.md) para hacer el commit, subir la rama y abrir el Pull Request hacia `main` del repositorio original. Comprueba en GitHub que las validaciones estén en verde.
