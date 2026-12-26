---
kind: unit

title: "🌐 Semana 03 • Lab 10: AI Gateway Multi-Modelo con Ollama"

name: modulo-03-lab-10-ai-gateway-ollama

createdAt: 2026-11-19
updatedAt: 2026-12-25

challenges:
  linux-call-http-api-with-curl-create-update-delete: {}
---

# 🤖 Laboratorio 10: AI Gateway con Ollama (`/ia/rapido`, `/ia/avanzado`, `/ia/auto`)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.linux-call-http-api-with-curl-create-update-delete
---
::

---

En este laboratorio montas un **AI Gateway** en Kubernetes: un único punto de entrada (`Gateway` + `HTTPRoute`) donde un mismo **Frontend web** (`ia-frontend-svc`) consume **dos backends de IA distintos** en el puerto estándar de Ollama (`:11434`).

### 🗺️ Diagrama de Componentes

![🌐 Semana 03 • Lab 10: AI Gateway Multi-Modelo con Ollama](__static__/unit-48b-diagrama.svg)

> 💡 **¿Por qué usar un AI Gateway?** Te permite cambiar de modelo, hacer A/B testing con `weight`, o enrutar por header sin modificar el código del Frontend.

### Paso 1: Aplica el Frontend, los 2 Modelos y el `HTTPRoute`
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
kubectl apply -f semana-03-services-gateway/1.ejemplos/08-gateway-ia-ollama-modelos.yaml
kubectl get svc ia-frontend-svc ollama-llama-svc ollama-gemma-svc
kubectl get httproute kubecafe-ia-route
```

### Paso 2: Prueba ambos modelos desde terminal
```bash
GW_IP=$(kubectl get gateway kubecafe-gateway -o jsonpath='{.status.addresses[0].value}')
echo "Gateway IP: $GW_IP"

curl -s http://$GW_IP/ia/rapido
curl -s http://$GW_IP/ia/avanzado
curl -s http://$GW_IP/ia/auto
```

### Paso 3: Visualizar en navegador externo (Contenedor Firefox `:3000`)
Si aún no tienes corriendo el contenedor Firefox en `dev-machine`:
```bash
docker run -d --name firefox -p 3000:3000 --shm-size="1gb" lscr.io/linuxserver/firefox:latest
```
Abre **Expose HTTP(S) Ports** en iximiuz (`dev-machine`, puerto **`3000`**), haz clic en **EXPOSE** y entra a:
```text
http://<GW_IP>/
```
*(Verás los botones del selector de modelos para probar `/ia/rapido`, `/ia/avanzado` y `/ia/auto` directamente desde la web).*
