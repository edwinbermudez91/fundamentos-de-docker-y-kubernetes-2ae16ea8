---
kind: unit

title: "🛡️ Semana 05 • Labs 5 y 6: RBAC y NetworkPolicy"

name: modulo-05-lab-05-06-rbac-networkpolicy

createdAt: 2026-11-25
updatedAt: 2026-11-25
playgrounds:
  k3s: {}
challenges:
  kubecafe-s05-rbac-seguridad-e7a98d18: {}
---

# 🪪 Labs 5 y 6: `RBAC` y Aislamiento de Red (`NetworkPolicy`)

### 🎯 Reto Interactivo con Validación Automática en iximiuz Labs
::card
---
:challenge: challenges.kubecafe-s05-rbac-seguridad-e7a98d18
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

![🛡️ Semana 05 • Labs 5 y 6: RBAC y NetworkPolicy](__static__/unit-63-diagrama.svg)


## 🪪 Lab 5: Control de Acceso `RBAC` (`ServiceAccount` + `Role` + `RoleBinding`)
```bash
cd Fundamentos-Kubernetes
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/05-rbac-serviceaccount-role.yaml

kubectl auth can-i get pods --as=system:serviceaccount:default:barista-readonly
kubectl auth can-i delete pods --as=system:serviceaccount:default:barista-readonly
kubectl auth can-i get secrets --as=system:serviceaccount:default:barista-readonly
```
> 💡 **Respuesta esperada:** `get pods` responde **`yes`**; `delete pods` y `get secrets` responden **`no`**.

---

## 🧱 Lab 6: Aislamiento de Red con `NetworkPolicy`
```bash
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/06-networkpolicy-aislamiento.yaml
kubectl wait --for=condition=ready pod/bd-secreta pod/app-autorizada pod/app-intrusa --timeout=60s

# 1. Desde app-autorizada (rol=backend) -> CONECTA:
kubectl exec app-autorizada -- wget -qO- --timeout=2 http://bd-secreta-svc

# 2. Desde app-intrusa (rol=externo) -> BLOQUEADA:
kubectl exec app-intrusa -- wget -qO- --timeout=2 http://bd-secreta-svc || echo "Bloqueada por NetworkPolicy"
```
> 💡 **Respuesta esperada:** `app-autorizada` recibe respuesta HTTP `200`, mientras `app-intrusa` expira por timeout al estar bloqueada por la `NetworkPolicy`.

---

### 🧹 Limpieza de los Ejemplos
```bash
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/06-networkpolicy-aislamiento.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/05-rbac-serviceaccount-role.yaml --ignore-not-found
```
