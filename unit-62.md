---
kind: unit

title: "🛡️ Semana 05 • Labs 3 y 4: ResourceQuota, LimitRange y SecurityContext"

name: modulo-05-lab-03-04-quotas-securitycontext

createdAt: 2026-11-25
updatedAt: 2026-11-25
playgrounds:
  k3s: {}
---

# 🏢 Labs 3 y 4: Cuotas por Namespace y Endurecimiento (`SecurityContext`)

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes)
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama Visual

![🛡️ Semana 05 • Labs 3 y 4: ResourceQuota, LimitRange y SecurityContext](__static__/unit-62-diagrama.svg)


## 🏢 Lab 3: `Namespace`, `ResourceQuota` y `LimitRange`
```bash
cd Fundamentos-Kubernetes
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/03-namespace-resourcequota-limitrange.yaml
kubectl get quota,limitrange -n kubecafe-sucursal
kubectl describe resourcequota cuota-sucursal -n kubecafe-sucursal
kubectl describe pod barista-con-limites -n kubecafe-sucursal | grep -A 6 "Limits"
```
> 💡 **Respuesta esperada:** el `LimitRange` inyecta `requests`/`limits` por defecto automáticamente y el `ResourceQuota` contabiliza el consumo del namespace.

---

## 🛡️ Lab 4: Endurecimiento de Contenedor (`SecurityContext`)
```bash
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/04-security-context-nonroot.yaml
kubectl wait --for=condition=ready pod/pod-endurecido --timeout=60s
kubectl exec pod-endurecido -- id
kubectl exec pod-endurecido -- touch /etc/prueba.txt || echo "Bloqueado por readOnlyRootFilesystem"
```
> 💡 **Respuesta esperada:** `id` muestra `uid=10001 gid=10001` (nunca `root`) y `touch /etc/prueba.txt` falla con `Read-only file system`.

---

### 🧹 Limpieza de los Ejemplos
```bash
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/04-security-context-nonroot.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/03-namespace-resourcequota-limitrange.yaml --ignore-not-found
```
