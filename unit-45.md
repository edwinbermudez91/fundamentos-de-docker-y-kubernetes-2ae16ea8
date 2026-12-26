---
kind: unit

title: "🌐 Semana 03 • Lab 5: Integrador Frontend (NodePort) ➔ Backend (ClusterIP)"

name: modulo-03-lab-05-frontend-backend

createdAt: 2026-11-17
updatedAt: 2026-12-25
playgrounds:
  k3s: {}
---

# 🔗 Laboratorio 5 (Integrador): Frontend (`NodePort`) ➔ Backend (`ClusterIP` + FQDN)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.docker-networking-connect-container-to-two-networks
---
::

---

### 🗺️ Diagrama Visual

![🌐 Semana 03 • Lab 5: Integrador Frontend (NodePort) ➔ Backend (ClusterIP)](__static__/unit-45-diagrama.svg)


## 📦 Paso 0: Asegúrate de estar en la raíz del repositorio
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

## 🚀 Paso 1: Aplica el manifiesto integrador
```bash
kubectl apply -f semana-03-services-gateway/1.ejemplos/05-frontend-nodeport-backend-clusterip.yaml
kubectl get svc api-backend-svc web-frontend-svc
kubectl get endpointslices -l 'kubernetes.io/service-name in (api-backend-svc, web-frontend-svc)'
```

## 🔍 Paso 2: Prueba el balanceo entre las 3 réplicas del Backend
```bash
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
for i in {1..6}; do
  curl -s http://$NODE_IP:30090/api
done
```
