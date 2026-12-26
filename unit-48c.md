---
kind: unit

title: "🌐 Semana 03 • Bonus: Gateway API Inference Extension (CPU) + Chat Web"

name: modulo-03-bonus-inference-extension

createdAt: 2026-11-19
updatedAt: 2026-12-25

challenges:
  linux-find-port-used-by-service: {}
---

# 🌟 Bonus Lab: Gateway API Inference Extension (CPU) + Chat Web (`/chat`)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.linux-find-port-used-by-service
---
::

---

**Gateway API Inference Extension** (`InferencePool` + `InferenceModel`) es la extensión oficial de Kubernetes para servir LLMs. Todo este laboratorio corre **100% en CPU** con el modelo ligero `qwen2.5:0.5b` (~390 MB) y expone el endpoint OpenAI-compatible (`/v1/chat/completions`) más una interfaz web de chat (`/chat`).

> 📚 **Referencias Oficiales:**
> - 🌐 [Sitio Oficial: Gateway API Inference Extension](https://gateway-api-inference-extension.sigs.k8s.io/)
> - 📰 [Blog de Kubernetes: Introducing Gateway API Inference Extension](https://kubernetes.io/blog/2025/06/05/introducing-gateway-api-inference-extension/)

### 🗺️ Diagrama de Componentes

![🌐 Semana 03 • Bonus: Gateway API Inference Extension (CPU) + Chat Web](__static__/unit-48c-diagrama.svg)

- **Sin errores de CORS:** Tanto `/chat` como `/v1/chat/completions` entran por el mismo `kubecafe-gateway`.
- **CRDs (`09a`) + `Service` (`09`):** Los CRDs declaran el `InferencePool` y `InferenceModel`, mientras el `Service` `kubecafe-llm-pool` conecta la red de Cilium hacia los Pods de Ollama.

### Paso 1: Instala los CRDs locales y despliega Ollama + `InferencePool` + `HTTPRoute`
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*

# 1. Instalar los CRDs locales (100% offline, sin errores 404):
kubectl apply -f semana-03-services-gateway/1.ejemplos/09a-crds-inference-extension.yaml
kubectl get crd | grep inference

# 2. Desplegar Ollama CPU Pool, InferencePool, InferenceModel, Service y HTTPRoute:
kubectl apply -f semana-03-services-gateway/1.ejemplos/09-bonus-gateway-inference-extension.yaml
kubectl get inferencepool,inferencemodel,httproute
kubectl get svc kubecafe-llm-pool
```

### Paso 2: Descarga `qwen2.5:0.5b` en los Pods y prueba `/v1/chat/completions`
```bash
# 1. Esperar a que los Pods estén Ready:
kubectl wait --for=condition=ready pod -l app=ollama-cpu --timeout=90s

# 2. Descargar el modelo en ambos Pods:
PODS=$(kubectl get pods -l app=ollama-cpu -o jsonpath='{.items[*].metadata.name}')
for pod in $PODS; do
  echo "Descargando modelo qwen2.5:0.5b en $pod..."
  kubectl exec $pod -- ollama pull qwen2.5:0.5b
done

# 3. Enviar petición OpenAI-compatible (usa -s cuando uses | jq):
GW_IP=$(kubectl get gateway kubecafe-gateway -o jsonpath='{.status.addresses[0].value}')
curl -s http://$GW_IP/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen2.5:0.5b","messages":[{"role":"user","content":"Explica Kubernetes en 1 frase"}]}' | jq
```

### Paso 3: Despliega el Frontend Web (`/chat`) conectado al Gateway
```bash
kubectl apply -f semana-03-services-gateway/1.ejemplos/09b-frontend-inference-chat.yaml
kubectl get httproute kubecafe-chat-ui-route
echo "Gateway IP: $GW_IP"
```

### Paso 4: Visualizar en navegador externo (Contenedor Firefox `:3000`)
Si aún no tienes corriendo el contenedor Firefox en `dev-machine`:
```bash
docker run -d --name firefox -p 3000:3000 --shm-size="1gb" lscr.io/linuxserver/firefox:latest
```
Abre **Expose HTTP(S) Ports** en iximiuz (`dev-machine`, puerto **`3000`**), haz clic en **EXPOSE** y entra a:
```text
http://<GW_IP>/chat
```
*(Chatea en vivo con `qwen2.5:0.5b` corriendo en CPU a través de Cilium Gateway API).*
