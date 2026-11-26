---
kind: unit

title: "🌐 Semana 03 • Lab 4: Modo Imperativo Paso a Paso"

name: modulo-03-lab-04-imperativo

createdAt: 2026-11-17
updatedAt: 2026-11-19
challenges:
  linux-call-http-api-with-curl: {}
---

# ⚡ Laboratorio 4: Modo Imperativo Paso a Paso (Sin escribir YAML)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.linux-call-http-api-with-curl
---
::

---

### 🗺️ Diagrama Visual

![🌐 Semana 03 • Lab 4: Modo Imperativo Paso a Paso](__static__/unit-44-diagrama.svg)


Practica crear Services y probar FQDNs usando solo comandos imperativos:

```bash
# 1. Crear Deployment
kubectl create deployment cocina-imp --image=nginx:alpine --replicas=2 --port=80

# 2. Exponer como ClusterIP y NodePort
kubectl expose deployment cocina-imp --name=cocina-imp-svc --port=80 --target-port=80 --type=ClusterIP
kubectl expose deployment cocina-imp --name=cocina-imp-nodeport --port=80 --target-port=80 --type=NodePort
kubectl get svc cocina-imp-svc cocina-imp-nodeport

# 3. Probar FQDN desde otro Namespace con un Pod temporal
kubectl create namespace salon-imp
kubectl run tester-imp -n salon-imp --image=curlimages/curl:8.10.1 --rm -it --restart=Never -- \
  sh -c "curl -s -o /dev/null -w '%{http_code}\n' http://cocina-imp-svc.default.svc.cluster.local"

# 4. Limpiar
kubectl delete svc cocina-imp-svc cocina-imp-nodeport --ignore-not-found
kubectl delete deployment cocina-imp --ignore-not-found
kubectl delete namespace salon-imp --ignore-not-found
```
