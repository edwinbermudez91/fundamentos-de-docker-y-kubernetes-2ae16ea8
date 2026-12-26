---
kind: unit

title: "🌐 Semana 03 • Lab 1: Service ClusterIP Interno y EndpointSlices"

name: modulo-03-lab-01-service-clusterip

createdAt: 2026-11-17
updatedAt: 2026-12-25
playgrounds:
  k3s: {}
---

# 🤵 Laboratorio 1: Service `ClusterIP` Interno y `EndpointSlices`

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.docker-101-container-find-ip-address
---
::

---

### 🗺️ Diagrama Visual

![🌐 Semana 03 • Lab 1: Service ClusterIP Interno y EndpointSlices](__static__/unit-41-diagrama.svg)


## 📦 Paso 0: Prepara el repositorio
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

## 🚀 Paso 1: Despliega la cocina y su Service interno
```bash
kubectl apply -f semana-03-services-gateway/1.ejemplos/01-service-clusterip-interno.yaml
```

## 🔍 Paso 2: Verifica el Service, sus `Endpoints` y `EndpointSlices`
```bash
kubectl get svc cocina-svc
kubectl get endpoints cocina-svc
kubectl get endpointslices -l kubernetes.io/service-name=cocina-svc
kubectl get pods -l app=kubecafe-cocina -o wide
```
> 💡 Las IPs en `Endpoints` y `EndpointSlices` coinciden con las de los 2 Pods. Si borras un Pod, Kubernetes actualiza la lista automáticamente sin cambiar la IP de `cocina-svc`.
