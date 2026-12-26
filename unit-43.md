---
kind: unit

title: "🌐 Semana 03 • Lab 3: Descubrimiento DNS con CoreDNS (FQDNs)"

name: modulo-03-lab-03-coredns

createdAt: 2026-11-17
updatedAt: 2026-12-25
challenges:
  linux-resolve-hostnames-with-hosts-file-and-dns: {}
---

# 📡 Laboratorio 3: Descubrimiento DNS con `CoreDNS` (Cross-Namespace)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.linux-resolve-hostnames-with-hosts-file-and-dns
---
::

---

### 🗺️ Diagrama Visual

![🌐 Semana 03 • Lab 3: Descubrimiento DNS con CoreDNS (FQDNs)](__static__/unit-43-diagrama.svg)


## 📦 Paso 0: Asegúrate de estar en la raíz del repositorio
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

## 🚀 Paso 1: Despliega el Pod cliente en otro Namespace (`kubecafe-salon`)
```bash
kubectl apply -f semana-03-services-gateway/1.ejemplos/03-dns-interno-coredns.yaml
kubectl wait --for=condition=Ready pod/mesero-tester -n kubecafe-salon --timeout=60s
```

## 🔍 Paso 2: Prueba la resolución DNS y los FQDNs
```bash
# 0. Inspecciona la configuración DNS inyectada por CoreDNS:
kubectl exec -n kubecafe-salon mesero-tester -- cat /etc/resolv.conf

# 1. Nombre corto falla porque está en otro namespace:
kubectl exec -n kubecafe-salon mesero-tester -- nslookup cocina-svc || echo "Falla sin namespace"

# 2. Con <service>.<namespace>:
kubectl exec -n kubecafe-salon mesero-tester -- curl -i http://cocina-svc.default

# 3. Con <service>.<namespace>.svc:
kubectl exec -n kubecafe-salon mesero-tester -- curl -i http://cocina-svc.default.svc

# 4. Con el FQDN completo:
kubectl exec -n kubecafe-salon mesero-tester -- curl -i http://cocina-svc.default.svc.cluster.local
```
