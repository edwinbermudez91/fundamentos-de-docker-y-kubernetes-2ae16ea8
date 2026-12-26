---
kind: unit

title: "🌐 Semana 03 • Lab 2: Service NodePort Externo (:30080)"

name: modulo-03-lab-02-service-nodeport

createdAt: 2026-11-17
updatedAt: 2026-12-25
playgrounds:
  k3s: {}
---

# 🔌 Laboratorio 2: Service `NodePort` Externo (`:30080`)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.docker-101-container-publish-port
---
::

---

### 🗺️ Diagrama Visual

![🌐 Semana 03 • Lab 2: Service NodePort Externo (:30080)](__static__/unit-42-diagrama.svg)


## 📦 Paso 0: Asegúrate de estar en la raíz del repositorio
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

## 🚀 Paso 1: Despliega el menú web y el Service `NodePort`
```bash
kubectl apply -f semana-03-services-gateway/1.ejemplos/02-service-nodeport-externo.yaml
kubectl get svc menu-nodeport-svc
```

## 🔍 Paso 2: Prueba desde cada Nodo con `curl`
```bash
# 1. Ver las IPs internas de todos los nodos (control-plane y workers)
kubectl get nodes -o wide

# 2. Probar todos los nodos automáticamente en el puerto 30080:
for ip in $(kubectl get nodes -o jsonpath='{.items[*].status.addresses[?(@.type=="InternalIP")].address}'); do
  echo "Probando nodo $ip:30080..."
  curl -s -o /dev/null -w "HTTP %{http_code}\n" http://$ip:30080
done
```
*(En Kind/Docker Desktop en macOS/Windows: `kubectl port-forward svc/menu-nodeport-svc 8081:80` y abre `http://localhost:8081`).*
