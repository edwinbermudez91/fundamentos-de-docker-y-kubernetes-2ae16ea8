---
kind: unit

title: "🌱 Semana 01 • Lab 5: Pod de Inferencia de IA Local con Ollama"

name: modulo-01-lab-05-ia-ollama

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  make-kubernetes-pod-outlive-oom-event: {}
---

# 🤖 Laboratorio 5: Pod de Inferencia de IA Local en Kubernetes con Ollama

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.make-kubernetes-pod-outlive-oom-event
---
::

---

### 🗺️ Diagrama Visual

![🌱 Semana 01 • Lab 5: Pod de Inferencia de IA Local con Ollama](__static__/unit-26-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-01-arquitectura/1.ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura/1.ejemplos)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

En la **Semana 00** ejecutamos un modelo de Inteligencia Artificial local con Docker. Ahora en la **Semana 01**, llevamos ese motor de inferencia directamente a **Kubernetes** dentro de un Pod.

Aprenderás a desplegar un **LLM (Modelo de Lenguaje)** ejecutándose en **modo CPU** dentro de tu clúster de Kind, con almacenamiento temporal para modelos (`emptyDir`), límites estrictos de recursos y sondas de salud.

El archivo de este laboratorio se encuentra en:  
📂 `semana-01-arquitectura/1.ejemplos/06-pod-inferencia-ia-ollama.yaml`

---

## ☕ En KubeCafé: El Barista Sommelier con IA

Es nuestro **asistente inteligente** dentro de la cafetería: responde preguntas sobre recetas y dudas de Kubernetes en tiempo real, **100% privado**, **sin costo por token** y corriendo localmente en CPU.

```
       👨‍💻 Tú (Terminal / curl)
             │
             ▼ kubectl port-forward :11434
    🍽️🤖 Pod: pod-inferencia-ia
       ├── ⚙️ Contenedor: motor-ollama (API REST :11434)
       │     ├── ⚖️ Limits: 2Gi RAM / 2000m CPU
       │     └── 🌡️ Probes: GET / :11434
       └── 💾 Volumen emptyDir: /root/.ollama (Pesos GGUF)
```

---

## 📄 1. Manifiesto YAML (`06-pod-inferencia-ia-ollama.yaml`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-inferencia-ia
  labels:
    app: kubecafe-ia
    componente: inferencia-llm
    comunidad: cloud-native-medellin
    semana: "1"
spec:
  containers:
    - name: motor-ollama
      image: ollama/ollama:latest
      ports:
        - name: http-llm
          containerPort: 11434
      env:
        - name: OLLAMA_HOST
          value: "0.0.0.0:11434"
        - name: OLLAMA_KEEP_ALIVE
          value: "5m"
        - name: OLLAMA_NUM_PARALLEL
          value: "1"
      resources:
        requests:
          memory: "512Mi"
          cpu: "500m"
        limits:
          memory: "2Gi"
          cpu: "2000m"
      readinessProbe:
        httpGet:
          path: /
          port: 11434
        initialDelaySeconds: 5
        periodSeconds: 10
      livenessProbe:
        httpGet:
          path: /
          port: 11434
        initialDelaySeconds: 15
        periodSeconds: 20
      volumeMounts:
        - name: cache-modelos-ia
          mountPath: /root/.ollama
  volumes:
    - name: cache-modelos-ia
      emptyDir: {}
```

---

## 🚀 2. Despliegue y Pruebas de Inferencia

### A. Desplegar el Pod de IA en el clúster:
**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
kubectl apply -f $PWD/semana-01-arquitectura/1.ejemplos/06-pod-inferencia-ia-ollama.yaml

# Esperar a que esté en Running y 1/1 Ready:
kubectl get pod pod-inferencia-ia -w
```

### B. Descargar un micro-modelo ultra ligero (~90 MB):
Descargaremos **`smollm2:135m`** (solo ~90 MB), ideal para correr rápido en CPU:
```bash
kubectl exec -it pod-inferencia-ia -- ollama pull smollm2:135m
```

### C. Opción 1: Chatear de forma interactiva en la terminal (`exec`):
```bash
kubectl exec -it pod-inferencia-ia -- ollama run smollm2:135m "Explain what a Kubernetes Pod is in two short sentences"
```

### D. Opción 2: Consumir la API REST de Inferencia con `curl`:
Abre el túnel en una terminal:
```bash
kubectl port-forward pod/pod-inferencia-ia 11434:11434
```
Y en otra pestaña de tu terminal envíale un prompt JSON:
```bash
curl http://localhost:11434/api/generate -d '{
  "model": "smollm2:135m",
  "prompt": "Why do we use containers and Kubernetes?",
  "stream": false
}'
```

### E. Limpieza:
```bash
kubectl delete -f $PWD/semana-01-arquitectura/1.ejemplos/06-pod-inferencia-ia-ollama.yaml
```

