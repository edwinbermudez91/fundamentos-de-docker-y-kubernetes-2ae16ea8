---
kind: unit

title: "🛡️ Semana 05 • Labs 3 y 4: ResourceQuota, LimitRange y SecurityContext"

name: modulo-05-lab-03-04-quotas-securitycontext

createdAt: 2026-11-25
updatedAt: 2026-12-25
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

### 🧩 ¿Qué es cada ítem en `03-namespace-resourcequota-limitrange.yaml`?
- **`Namespace: kubecafe-sucursal`:** frontera lógica para aislar recursos por equipo o sucursal.
- **`ResourceQuota: cuota-sucursal`:** presupuesto máximo del Namespace (`pods: "4"`, `requests.cpu: "500m"`, `requests.memory: "256Mi"`, `limits.cpu: "1"`, `limits.memory: "512Mi"`).
- **`LimitRange: limites-defecto-sucursal`:** inyecta automáticamente **`defaultRequest`** (`50m` CPU / `64Mi` RAM) y **`default`** (`150m` CPU / `128Mi` RAM) en todo contenedor que no declare `resources`.
- **`Pod: barista-con-limites`:** Pod creado sin `resources` para comprobar la inyección automática del `LimitRange`.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*

# Paso 1: Crea el Namespace vacío
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/03a-namespace.yaml
kubectl get namespace kubecafe-sucursal

# Paso 2: Aplica el ResourceQuota y verifica que inicia en Used = 0
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/03b-resourcequota.yaml
kubectl describe resourcequota cuota-sucursal -n kubecafe-sucursal

# Paso 3: Aplica el LimitRange y revisa los valores por defecto (Default Request / Default Limit)
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/03c-limitrange.yaml
kubectl describe limitrange limites-defecto-sucursal -n kubecafe-sucursal

# Paso 4: Despliega el Pod sin resources y valida que se inyectaron y sumaron a la cuota
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/03d-pod-sin-limites.yaml
kubectl wait --for=condition=ready pod/barista-con-limites -n kubecafe-sucursal --timeout=60s
kubectl describe pod barista-con-limites -n kubecafe-sucursal | grep -A 6 "Limits"
kubectl describe resourcequota cuota-sucursal -n kubecafe-sucursal
```
> 💡 **Respuesta esperada:** en el Paso 2 ves `Used: 0`; en el Paso 3 ves los valores por defecto del `LimitRange`; y en el Paso 4 compruebas que `barista-con-limites` recibió `Limits: cpu 150m, memory 128Mi` y `Requests: cpu 50m, memory 64Mi` automáticamente, subiendo la cuota a `pods: 1 / 4`.

---

## 🛡️ Lab 4: Endurecimiento de Contenedor (`SecurityContext`)

### 🧩 ¿Qué es cada ítem en `04-security-context-nonroot.yaml`?
- **`runAsNonRoot: true` + `runAsUser: 10001` + `runAsGroup: 10001`:** impide que el contenedor corra como `root` (`UID 0`).
- **`seccompProfile.type: RuntimeDefault`:** activa el filtro estándar de *syscalls* del runtime.
- **`allowPrivilegeEscalation: false`:** bloquea que un proceso escale privilegios (ej. binarios `setuid`).
- **`readOnlyRootFilesystem: true`:** monta `/`, `/etc`, `/usr` en **solo lectura** para impedir alteraciones en disco.
- **`capabilities.drop: ["ALL"]`:** elimina todas las *Linux Capabilities* extra del contenedor.
- **`volumeMounts: /tmp` (`emptyDir: {}`):** carpeta temporal escribible únicamente en `/tmp`.

### Paso 1: Despliega y comprueba usuario No-Root (`runAsNonRoot: true`, `runAsUser: 10001`, `runAsGroup: 10001`)
```bash
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/04-security-context-nonroot.yaml
kubectl wait --for=condition=ready pod/pod-endurecido --timeout=60s
kubectl exec pod-endurecido -- id
kubectl exec pod-endurecido -- adduser prueba 2>&1 || echo "Bloqueado: sin privilegios de root"
```
> 💡 **Respuesta esperada:** `uid=10001 gid=10001 groups=10001` y `adduser: permission denied` (nunca `root`).

### Paso 2: Prueba `readOnlyRootFilesystem: true` vs `/tmp` escribible (`emptyDir`)
```bash
kubectl exec pod-endurecido -- mount | grep -E " on / | on /tmp "
kubectl exec pod-endurecido -- touch /etc/prueba.txt || echo "Bloqueado por readOnlyRootFilesystem"
kubectl exec pod-endurecido -- sh -c 'echo hack > /bin/malicioso' 2>&1 || echo "Sistema de archivos protegido"
kubectl exec pod-endurecido -- sh -c 'echo "dato temporal" > /tmp/ok.txt && cat /tmp/ok.txt && ls -l /tmp/ok.txt'
```
> 💡 **Respuesta esperada:** `/` aparece montado como `ro` y `/tmp` como `rw`; `/etc/prueba.txt` y `/bin/malicioso` fallan con `Read-only file system`, mientras `/tmp/ok.txt` se crea con dueño `10001 10001`.

### Paso 3: Comprueba `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]` y `seccompProfile`
```bash
kubectl exec pod-endurecido -- grep -E "NoNewPrivs|CapInh|CapPrm|CapEff|Seccomp" /proc/self/status
kubectl exec pod-endurecido -- ping -c 1 127.0.0.1 2>&1 || echo "Bloqueado por capabilities.drop: ALL"
```
> 💡 **Respuesta esperada:**
> - `CapInh`, `CapPrm`, `CapEff: 0000000000000000` + `ping: permission denied` ➔ **`capabilities.drop: ["ALL"]`** (0 bits de capacidades heredables/permitidas/efectivas en el kernel; sin `CAP_NET_RAW`).
> - `NoNewPrivs: 1` ➔ **`allowPrivilegeEscalation: false`** (ni el proceso ni sus hijos pueden ganar privilegios vía `setuid`).
> - `Seccomp: 2` y `Seccomp_filters: 1` ➔ **`seccompProfile.type: RuntimeDefault`** (`2` = modo filtro activo con 1 perfil de *syscalls* del runtime).

### Paso 4: Prueba negativa — Kubernetes bloquea `runAsNonRoot: true` si intenta correr como `UID 0`
```bash
kubectl run prueba-root-bloqueado --image=busybox:1.36 --restart=Never \
  --overrides='{"spec":{"securityContext":{"runAsNonRoot":true,"runAsUser":0}}}' -- sleep 5 2>&1 || true
kubectl delete pod prueba-root-bloqueado --ignore-not-found
```
> 💡 **Respuesta esperada:** Kubernetes rechaza arrancar el Pod con `runAsNonRoot: true` y `runAsUser: 0`.

---

### 🧹 Limpieza de los Ejemplos
```bash
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/04-security-context-nonroot.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/03-namespace-resourcequota-limitrange.yaml --ignore-not-found
```
