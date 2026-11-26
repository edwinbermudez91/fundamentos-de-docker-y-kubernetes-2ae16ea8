---
kind: unit

title: "💾 Semana 04 • Lab 4: Volúmenes Efímeros (emptyDir) vs Nodo (hostPath)"

name: modulo-04-lab-04-emptydir-hostpath

createdAt: 2026-11-20
updatedAt: 2026-11-25

playgrounds:
  k3s: {}
---

# ⏳ Lab 4: `emptyDir` (Efímero) vs `hostPath` (Nodo)

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes `k3s`)
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama de Componentes

![💾 Semana 04 • Lab 4: Volúmenes Efímeros (emptyDir) vs Nodo (hostPath)](__static__/unit-53-diagrama.svg)

### 💡 Explicación sencilla
- **`emptyDir`:** Carpeta temporal del Pod; **se borra** en cuanto eliminas el Pod.
- **`hostPath`:** Carpeta física dentro del **nodo** (`/tmp/kubecafe-nodo-estante`); **persiste** si el Pod se recrea en el **mismo nodo** (si cae en otro nodo, verá otra carpeta).

### Paso a paso y Respuesta Esperada
```bash
cd Fundamentos-Kubernetes
kubectl apply -f semana-04-configuracion-almacenamiento/1.ejemplos/04-volumen-emptydir-vs-hostpath.yaml
kubectl wait --for=condition=ready pod/pod-almacenamiento-local --timeout=60s

# 1. Ver en qué nodo quedó y revisar Volumes/Mounts con describe
kubectl get pod pod-almacenamiento-local -o wide
kubectl describe pod pod-almacenamiento-local

# 2. Validar carpetas y archivos iniciales con exec (1 línea en cada archivo)
kubectl exec pod-almacenamiento-local -- ls -la /tmp-bandeja /nodo-estante
kubectl exec pod-almacenamiento-local -- sh -c "cat /tmp-bandeja/pedidos.log && echo '---' && cat /nodo-estante/historial.log"

# 3. Borra el Pod, recréalo y compara
kubectl delete pod pod-almacenamiento-local
kubectl apply -f semana-04-configuracion-almacenamiento/1.ejemplos/04-volumen-emptydir-vs-hostpath.yaml
kubectl wait --for=condition=ready pod/pod-almacenamiento-local --timeout=60s
kubectl get pod pod-almacenamiento-local -o wide
kubectl exec pod-almacenamiento-local -- sh -c "cat /tmp-bandeja/pedidos.log && echo '---' && cat /nodo-estante/historial.log"
```
> 💡 **Respuesta esperada (si quedó en el mismo nodo):**
> ```text
> Tue Nov 24 18:51:02 UTC 2026
> ---
> Tue Nov 24 18:50:10 UTC 2026
> Tue Nov 24 18:51:02 UTC 2026
> ```
> `/tmp-bandeja/pedidos.log` (`emptyDir`) reinicia con **1 línea nueva**, mientras que `/nodo-estante/historial.log` (`hostPath`) conserva **2 líneas** (si en un clúster multi-nodo cayó en otro worker distinto, tendrá solo 1 línea).
