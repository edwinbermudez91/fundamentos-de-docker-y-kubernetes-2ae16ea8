---
kind: unit

title: "🛡️ Semana 05 • Labs 5 y 6: RBAC y NetworkPolicy"

name: modulo-05-lab-05-06-rbac-networkpolicy

createdAt: 2026-11-25
updatedAt: 2026-12-25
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

### 🧩 ¿Qué es cada recurso en el Lab 5 (`05a`–`05c`)?
- **`ServiceAccount: barista-readonly`:** identidad dentro de `default` para autenticar Pods o procesos ante el API Server.
- **`Role: lector-pods-role`:** define permisos de solo lectura (`verbs: ["get", "list", "watch"]`) únicamente sobre `resources: ["pods"]` (`apiGroups: [""]`).
- **`RoleBinding: asignar-lector-pods`:** conecta al sujeto (`ServiceAccount: barista-readonly`) con `Role: lector-pods-role`.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*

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

## 🧱 Lab 6: Aislamiento de Red con `NetworkPolicy` (3 Ejercicios)

### 🧩 ¿Qué es cada recurso?
- **`06a-pods-y-servicio.yaml`:** `bd-secreta` (`app=bd-secreta`), `bd-secreta-svc`, `app-autorizada` (`rol=backend`) y `app-intrusa` (`rol=externo`) sin políticas aún.
- **`06b-netpol-solo-backend.yaml`:** permite `Ingress` al puerto `80` solo desde Pods con `rol=backend` en `default`.
- **`06c-netpol-default-deny.yaml`:** política *Zero Trust* (`podSelector: {}`) que bloquea todo `Ingress` hasta que otra política lo habilite.
- **`06d-ns-externo-y-politica.yaml`:** `Namespace: kubecafe-externo` + `cliente-externo` (`rol=backend`) + `permitir-ns-autorizado` (`namespaceSelector: acceso=autorizado` + `podSelector: rol=backend`).

```bash
# Ejercicio 1 (Paso 1): Sin NetworkPolicy ambos clientes conectan (red plana)
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/06a-pods-y-servicio.yaml
kubectl wait --for=condition=ready pod/bd-secreta pod/app-autorizada pod/app-intrusa --timeout=60s
kubectl exec app-autorizada -- wget -qO- --timeout=2 http://bd-secreta-svc | grep title
kubectl exec app-intrusa -- wget -qO- --timeout=2 http://bd-secreta-svc | grep title

# Ejercicio 1 (Paso 2): Aplica solo-backend-a-bd -> app-autorizada conecta, app-intrusa expira
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/06b-netpol-solo-backend.yaml
kubectl describe networkpolicy solo-backend-a-bd
kubectl exec app-autorizada -- wget -qO- --timeout=2 http://bd-secreta-svc | grep title
kubectl exec app-intrusa -- wget -qO- --timeout=2 http://bd-secreta-svc || echo "Bloqueada por NetworkPolicy"

# Ejercicio 2: Zero Trust (default-deny) + políticas aditivas
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/06c-netpol-default-deny.yaml
kubectl delete networkpolicy solo-backend-a-bd
kubectl exec app-autorizada -- wget -qO- --timeout=2 http://bd-secreta-svc || echo "Todo bloqueado"
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/06b-netpol-solo-backend.yaml
kubectl exec app-autorizada -- wget -qO- --timeout=2 http://bd-secreta-svc | grep title

# Ejercicio 3: Aislamiento entre Namespaces (namespaceSelector)
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/06d-ns-externo-y-politica.yaml
kubectl wait --for=condition=ready pod/cliente-externo -n kubecafe-externo --timeout=60s
kubectl exec -n kubecafe-externo cliente-externo -- wget -qO- --timeout=2 http://bd-secreta-svc.default.svc.cluster.local || echo "Namespace no autorizado"
kubectl label namespace kubecafe-externo acceso=autorizado
kubectl exec -n kubecafe-externo cliente-externo -- wget -qO- --timeout=2 http://bd-secreta-svc.default.svc.cluster.local | grep title
```
> 💡 **Respuesta esperada:** en Ejercicio 1 sin política ambos ven `Welcome to nginx!`; con `solo-backend-a-bd`, solo `app-autorizada` conecta. En Ejercicio 2 `default-deny` bloquea todo hasta sumar `solo-backend-a-bd`. En Ejercicio 3 `cliente-externo` queda bloqueado hasta etiquetar `kubecafe-externo` con `acceso=autorizado`.

---

### 🧹 Limpieza de los Ejemplos
```bash
kubectl delete ns kubecafe-externo --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/06d-ns-externo-y-politica.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/06c-netpol-default-deny.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/06b-netpol-solo-backend.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/06a-pods-y-servicio.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/05c-rolebinding.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/05b-role.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/05a-serviceaccount.yaml --ignore-not-found
```
