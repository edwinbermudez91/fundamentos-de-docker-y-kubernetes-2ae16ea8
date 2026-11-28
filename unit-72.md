---
kind: unit

title: "⚓ Semana 06 • Labs 3, 4 y 5: Lint, Dev/Prod, Upgrade/Rollback y Test"

name: modulo-06-lab-03-04-05-ciclo-helm

createdAt: 2026-11-25
updatedAt: 2026-11-25
playgrounds:
  k3s: {}
challenges:
  kubecafe-s06-helm-rollback-f8d3bd86: {}
---

# 🔄 Labs 3, 4 y 5: Ciclo de Vida Completo con Helm

### 🎯 Reto Interactivo con Validación Automática en iximiuz Labs
::card
---
:challenge: challenges.kubecafe-s06-helm-rollback-f8d3bd86
---
::

### 💡 Consola Libre en iximiuz Labs
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama Visual

![⚓ Semana 06 • Labs 3, 4 y 5: Lint, Dev/Prod, Upgrade/Rollback y Test](__static__/unit-72-diagrama.svg)


## 🔍 Lab 3: `helm lint`, `helm template` y Despliegue por Entornos (`dev` vs `prod`)
```bash
cd Fundamentos-Kubernetes

# 1. Validar sintaxis del Chart antes de instalar
helm lint semana-06-helm/1.ejemplos/kubecafe-chart

# 2. Renderizar los manifiestos sin aplicarlos al clúster
helm template kubecafe-dev semana-06-helm/1.ejemplos/kubecafe-chart

# 3. Instalar DEV (values.yaml) y PROD (-f values-prod.yaml con NodePort 30086)
helm install kubecafe-dev semana-06-helm/1.ejemplos/kubecafe-chart
helm install kubecafe-prod semana-06-helm/1.ejemplos/kubecafe-chart \
  -f semana-06-helm/1.ejemplos/kubecafe-chart/values-prod.yaml

helm list
kubectl get deployments,svc
```
> 💡 **Respuesta esperada:** `helm lint` reporta `0 chart(s) failed` y `helm list` muestra `kubecafe-dev` y `kubecafe-prod` en estado `deployed`.

---

## 🔄 Lab 4: Ciclo de Vida (`helm upgrade`, `helm history` y `helm rollback`)
```bash
# 1. Escalar a 3 réplicas con --set y revisar historial
helm upgrade kubecafe-dev semana-06-helm/1.ejemplos/kubecafe-chart --set replicaCount=3
helm history kubecafe-dev
helm get values kubecafe-dev

# 2. Simular un despliegue roto y revertir en segundos a revisión 1:
helm upgrade kubecafe-dev semana-06-helm/1.ejemplos/kubecafe-chart --set image.tag=no-existe-999
kubectl get pods -l app.kubernetes.io/instance=kubecafe-dev
helm rollback kubecafe-dev 1
helm history kubecafe-dev
```
> 💡 **Respuesta esperada:** tras `helm rollback kubecafe-dev 1`, los Pods vuelven a `Running` con la imagen sana y `helm history` registra la nueva revisión.

---

## 🧪 Lab 5: Pruebas Automatizadas con `helm test`
```bash
helm test kubecafe-dev --logs
```
> 💡 **Respuesta esperada:** `Phase: Succeeded` junto al HTML de respuesta de Nginx.

---

### 🧹 Limpieza de los Ejemplos
```bash
helm uninstall kubecafe-dev kubecafe-prod || true
```
