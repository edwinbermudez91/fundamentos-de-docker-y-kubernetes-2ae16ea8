---
kind: unit

title: "🌐 Semana 03 • Lab 8: Cilium Gateway API (Gateway y HTTPRoute)"

name: modulo-03-lab-08-gateway-api

createdAt: 2026-11-17
updatedAt: 2026-12-25

challenges:
  linux-call-http-api-with-curl-process-json-with-jq: {}
---

# 🏛️ Laboratorio 8: Enrutamiento HTTP Moderno con Gateway API (Cilium)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.linux-call-http-api-with-curl-process-json-with-jq
---
::

---

Este laboratorio utiliza **Cilium** (el CNI del clúster) como controlador nativo de **Kubernetes Gateway API** (`gatewayClassName: cilium`), separando la puerta de entrada (`Gateway`) de las reglas de enrutamiento (`HTTPRoute`).

### 🗺️ Diagrama Simplificado de Componentes

![🌐 Semana 03 • Lab 8: Cilium Gateway API (Gateway y HTTPRoute)](__static__/unit-48-diagrama.svg)

---

## 📦 Paso 0: Asegúrate de estar en la raíz del repositorio
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

---

## 🛠️ Paso 1: Instalar CRDs de Gateway API (v1.6.3) y habilitar Cilium Gateway API

1. Instala los **7 CRDs requeridos** de Kubernetes Gateway API v1.6.3 (`--server-side`) y los 3 opcionales:
```bash
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_gatewayclasses.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_gateways.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_httproutes.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_referencegrants.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_grpcroutes.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_backendtlspolicies.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_tlsroutes.yaml

# CRDs opcionales (ListenerSet, TCPRoute y UDPRoute):
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_listenersets.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_tcproutes.yaml
kubectl apply --server-side -f https://raw.githubusercontent.com/kubernetes-sigs/gateway-api/v1.6.3/config/crd/standard/gateway.networking.k8s.io_udproutes.yaml
```

2. Habilita `kubeProxyReplacement=true` y `gatewayAPI.enabled=true` en Cilium y verifica que todo quede `OK`:
```bash
helm repo add cilium https://helm.cilium.io/
helm repo update
helm upgrade cilium cilium/cilium \
  --namespace kube-system \
  --reuse-values \
  --set kubeProxyReplacement=true \
  --set gatewayAPI.enabled=true

kubectl -n kube-system rollout restart deployment/cilium-operator
kubectl -n kube-system rollout restart ds/cilium

cilium status --wait
kubectl get gatewayclass cilium
```
> 💡 **Resultado esperado:** `cilium` debe aparecer con **`ACCEPTED: True`**.

---

## 🚀 Paso 2: Asegura los Services base (Lab 1 y Lab 2) y aplica el Gateway + `HTTPRoute`
```bash
kubectl apply -f semana-03-services-gateway/1.ejemplos/01-service-clusterip-interno.yaml
kubectl apply -f semana-03-services-gateway/1.ejemplos/02-service-nodeport-externo.yaml
kubectl apply -f semana-03-services-gateway/1.ejemplos/04-gateway-api-httproute.yaml
kubectl get deploy,svc,gateway,httproute
```

---

## 🔍 Paso 3: Probar las rutas `/cocina` y `/menu`
```bash
GW_IP=$(kubectl get gateway kubecafe-gateway -o jsonpath='{.status.addresses[0].value}')
echo "Gateway IP: $GW_IP"

curl -I http://$GW_IP/cocina
curl -I http://$GW_IP/menu
```
> 💡 **Respuesta esperada:** Ambos devuelven **`HTTP/1.1 200 OK`**.

### 🖥️ Visualizar en navegador externo (Contenedor Firefox `:3000`)
Si aún no tienes corriendo el contenedor Firefox en `dev-machine`:
```bash
docker run -d --name firefox -p 3000:3000 --shm-size="1gb" lscr.io/linuxserver/firefox:latest
```
Abre **Expose HTTP(S) Ports** en iximiuz (`dev-machine`, puerto **`3000`**), haz clic en **EXPOSE** y entra a:
- `http://<GW_IP>/cocina`
- `http://<GW_IP>/menu`

---

## 🧭 Paso 4: Más ejemplos de `HTTPRoute` (Hostnames, Headers y Canary por Peso)

1. **Enrutamiento por dominio (`hostnames`)**:
```bash
kubectl apply -f semana-03-services-gateway/1.ejemplos/04b-httproute-por-dominio.yaml
curl -s -H "Host: cocina.kubecafe.local" http://$GW_IP/ | grep -o "Cocina KubeCafé\|kubecafe-cocina-[a-z0-9-]*"
```
> 💡 **Respuesta esperada:** Verás **`Cocina KubeCafé`** y el Pod `kubecafe-cocina-...`.

2. **Enrutamiento por `headers` (`X-Env: beta`)**:
```bash
kubectl apply -f semana-03-services-gateway/1.ejemplos/04c-httproute-por-header.yaml
curl -s http://$GW_IP/beta | grep -o "Cocina KubeCafé\|Menú KubeCafé"
curl -s -H "X-Env: beta" http://$GW_IP/beta | grep -o "Cocina KubeCafé\|Menú KubeCafé"
```
> 💡 **Respuesta esperada:** Sin header devuelve **`Cocina KubeCafé`**; con `-H "X-Env: beta"` devuelve **`Menú KubeCafé`**.
