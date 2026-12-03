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

### 🧩 ¿Qué es cada ítem en `05-rbac-serviceaccount-role.yaml`?
- **`ServiceAccount: barista-readonly`:** identidad dentro de `default` para autenticar Pods o procesos ante el API Server.
- **`Role: lector-pods-role`:** define permisos de solo lectura (`verbs: ["get", "list", "watch"]`) únicamente sobre `resources: ["pods"]` (`apiGroups: [""]`).
- **`RoleBinding: asignar-lector-pods`:** conecta al sujeto (`ServiceAccount: barista-readonly`) con `Role: lector-pods-role`.

```bash
cd Fundamentos-Kubernetes

# Paso 1: Crea el ServiceAccount (identidad sin permisos aún -> responde "no")
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/05a-serviceaccount.yaml
kubectl get serviceaccount barista-readonly
kubectl auth can-i get pods --as=system:serviceaccount:default:barista-readonly

# Paso 2: Crea el Role (define get/list/watch sobre pods; sigue en "no" sin RoleBinding)
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/05b-role.yaml
kubectl describe role lector-pods-role
kubectl auth can-i get pods --as=system:serviceaccount:default:barista-readonly

# Paso 3: Crea el RoleBinding para conectar ServiceAccount + Role
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/05c-rolebinding.yaml
kubectl describe rolebinding asignar-lector-pods

# Paso 4: Valida permisos positivos y negativos con kubectl auth can-i
kubectl auth can-i get pods --as=system:serviceaccount:default:barista-readonly
kubectl auth can-i list pods --as=system:serviceaccount:default:barista-readonly
kubectl auth can-i delete pods --as=system:serviceaccount:default:barista-readonly
kubectl auth can-i get secrets --as=system:serviceaccount:default:barista-readonly
kubectl auth can-i get pods -n kube-system --as=system:serviceaccount:default:barista-readonly
kubectl auth can-i --list --as=system:serviceaccount:default:barista-readonly
```
> 💡 **Respuesta esperada:** en los Pasos 1 y 2 `can-i get pods` responde **`no`**; tras aplicar el `RoleBinding` (Paso 3), `get pods` y `list pods` en `default` responden **`yes`**, mientras `delete pods`, `get secrets` y `get pods -n kube-system` responden **`no`**.

---

## 🧱 Lab 6: Aislamiento de Red con `NetworkPolicy`

### 🧩 ¿Qué es cada ítem en `06-networkpolicy-aislamiento.yaml`?
- **`Pod: bd-secreta` (`app=bd-secreta`) + `Service: bd-secreta-svc`:** servicio interno en puerto `80`.
- **`NetworkPolicy: solo-backend-a-bd`:** firewall L3/L4 que protege solo a `app=bd-secreta` (`policyTypes: ["Ingress"]`) y permite tráfico únicamente desde Pods con `rol=backend` al puerto TCP `80`.
- **`Pod: app-autorizada` (`rol=backend`) vs `Pod: app-intrusa` (`rol=externo`):** cliente autorizado vs. cliente bloqueado.

```bash
# Paso 1: Despliega los Pods, el Service y la NetworkPolicy
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/06-networkpolicy-aislamiento.yaml
kubectl wait --for=condition=ready pod/bd-secreta pod/app-autorizada pod/app-intrusa --timeout=60s
kubectl get networkpolicy solo-backend-a-bd

# Paso 2: Prueba tráfico permitido vs. bloqueado
kubectl exec app-autorizada -- wget -qO- --timeout=2 http://bd-secreta-svc
kubectl exec app-intrusa -- wget -qO- --timeout=2 http://bd-secreta-svc || echo "Bloqueada por NetworkPolicy"
```
> 💡 **Respuesta esperada:** `app-autorizada` recibe respuesta HTTP `200`, mientras `app-intrusa` expira por timeout al estar bloqueada por la `NetworkPolicy`.

---

### 🧹 Limpieza de los Ejemplos
```bash
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/06-networkpolicy-aislamiento.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/05-rbac-serviceaccount-role.yaml --ignore-not-found
```
