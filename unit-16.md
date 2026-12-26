---
kind: unit

title: "🐳 Semana 00 • Lab 6: IA Local en Docker con Ollama (Asistente DevOps)"

name: modulo-00-lab-06-ollama-ia

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  docker-101-container-run-env-vars: {}
---

# 🧪 Laboratorio 6: IA Local en Docker con Ollama (Asistente DevOps)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.docker-101-container-run-env-vars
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

Aprende a ejecutar un **Modelo de Lenguaje (LLM)** dentro de un contenedor Docker en modo exclusivamente CPU, sin requerir GPUs ni controladores CUDA. Crearemos un asistente especializado llamado **`devops-mini`** y lo consultaremos por terminal y mediante su **API REST**.

> 📖 **Guía Teórica de Referencia:**  
> Para comprender la arquitectura de Ollama, aceleración por hardware, comparativas y dimensionamiento de modelos (1.5B, 3B, 7B), consulta la [**Guía de IA Local con Ollama**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/guia-ollama-ia-local.md).

![Arquitectura de IA Local con Ollama](__static__/lab06-arquitectura-ollama.svg)

### 1. Crear el Volumen y Levantar Ollama con Límites de Recursos
**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
# 1. Crear volumen para persistir los modelos descargados
docker volume create ollama

# 2. Ejecutar Ollama con techo de memoria y núcleos de CPU
docker run -d \
  --name ollama \
  --restart unless-stopped \
  --memory=1400m \
  --cpus=3 \
  -p 127.0.0.1:11434:11434 \
  -v ollama:/root/.ollama \
  ollama/ollama
```

| Parámetro | Propósito Técnico |
| :--- | :--- |
| `--memory=1400m` | Límite estricto de memoria RAM vía `cgroups` para evitar congelar el host. |
| `--cpus=3` | Techo de núcleos de CPU asignados para inferencia. |
| `-p 127.0.0.1:11434:11434` | Publica la API **únicamente en loopback local** por seguridad. |
| `-v ollama:/root/.ollama` | Persistencia de modelos ante eliminación del contenedor. |

### 2. Descargar y Probar el Modelo Base (`qwen2.5:0.5b`)
```bash
# Descargar el modelo ligero (~400 MB)
docker exec -it ollama ollama pull qwen2.5:0.5b

# Probar conversación interactiva en terminal (escribe /bye para salir)
docker exec -it ollama ollama run qwen2.5:0.5b
```

### 3. Crear el Asistente DevOps con un `Modelfile`
Un `Modelfile` permite personalizar el comportamiento del modelo igual que un `Dockerfile` personaliza una imagen:

```dockerfile
FROM qwen2.5:0.5b

PARAMETER num_ctx 1024
PARAMETER num_predict 256
PARAMETER temperature 0.2

SYSTEM """
Eres un asistente DevOps conciso y experto en Linux, Docker y Kubernetes.
Respondes en español con comandos precisos y explicaciones breves sin rodeos.
"""
```

Crea el modelo personalizado utilizando el `Modelfile` del repositorio con ruta absoluta (o enviándolo por entrada estándar):
```bash
# Opción 1: Directamente desde el archivo del repositorio con ruta absoluta
docker exec -i ollama ollama create devops-mini -f /dev/stdin < $PWD/semana-00-fundamentos-docker/1.ejemplos/06-ia-local-ollama/Modelfile

# Opción 2: O crearlo inline en la terminal mediante heredoc
docker exec -i ollama ollama create devops-mini -f /dev/stdin << 'EOF'
FROM qwen2.5:0.5b
PARAMETER num_ctx 1024
PARAMETER num_predict 256
PARAMETER temperature 0.2
SYSTEM """
Eres un asistente DevOps conciso y experto en Linux, Docker y Kubernetes.
Respondes en español con comandos precisos y explicaciones breves.
"""
EOF
```

Verifica la lista de modelos:
```bash
docker exec -it ollama ollama list
```

### 4. Probar el Asistente `devops-mini` en la Terminal
```bash
docker exec -it ollama ollama run devops-mini "Dame los comandos para ver los logs de un contenedor caído en Docker."
```

### 5. Consumir la API REST de Ollama
En otra terminal o script de automatización, envía una consulta en formato JSON:

```bash
curl http://127.0.0.1:11434/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "model": "devops-mini",
    "messages": [
      { "role": "user", "content": "¿Qué diferencia hay entre CMD y ENTRYPOINT?" }
    ],
    "stream": false
  }'
```

### 6. Persistencia Real y Monitoreo de Recursos
```bash
# 1. Eliminar el contenedor
docker rm -f ollama

# 2. Recrearlo usando el mismo volumen 'ollama'
docker run -d --name ollama --restart unless-stopped \
  --memory=1400m --cpus=3 \
  -p 127.0.0.1:11434:11434 \
  -v ollama:/root/.ollama \
  ollama/ollama

# 3. Comprobar que los modelos no se perdieron
docker exec -it ollama ollama list

# 4. Monitorear consumo de RAM/CPU en tiempo real
docker stats ollama

# 5. Auditar si fue terminado por memoria (OOMKilled)
docker inspect ollama --format '{{.State.OOMKilled}}'
```

### 7. Auditoría de Seguridad con Trivy
```bash
trivy image --severity HIGH,CRITICAL ollama/ollama
```

### 8. Limpieza del Laboratorio
```bash
docker rm -f ollama
# (Opcional) Liberar espacio del volumen de modelos:
docker volume rm ollama
```

---
