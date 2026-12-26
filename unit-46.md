---
kind: unit

title: "🌐 Semana 03 • Lab 6: Canary Deployment con solo Service (75% / 25%)"

name: modulo-03-lab-06-canary-service

createdAt: 2026-11-17
updatedAt: 2026-12-25
playgrounds:
  k3s: {}
---

# 🐤 Laboratorio 6: Canary Deployment con solo `Service` (`75% v1` / `25% v2`)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.docker-networking-isolate-preview-deployments
---
::

---

### 🗺️ Diagrama Visual

![🌐 Semana 03 • Lab 6: Canary Deployment con solo Service (75% / 25%)](__static__/unit-46-diagrama.svg)


## 📦 Paso 0: Asegúrate de estar en la raíz del repositorio
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

## 🚀 Paso 1: Aplica ambos Deployments y el Service compartido
```bash
kubectl apply -f semana-03-services-gateway/1.ejemplos/06-canary-solo-service.yaml
kubectl get pods -l app=barista --show-labels
kubectl get endpointslices -l kubernetes.io/service-name=barista-canary-svc
```

## 🔍 Paso 2: Prueba el reparto de tráfico
```bash
kubectl run canary-tester --image=curlimages/curl:8.10.1 --rm -it --restart=Never -- \
  sh -c 'for i in $(seq 1 12); do curl -s http://barista-canary-svc; done'
```
