---
kind: unit

title: "💾 Semana 04 • Lab 4: Volúmenes Efímeros (emptyDir) vs Nodo (hostPath)"

name: modulo-04-lab-04-emptydir-hostpath

createdAt: 2026-11-20
updatedAt: 2026-12-25

playgrounds:
  k3s: {}
---

# ⏳ Lab 4: `emptyDir` (Efímero) vs `hostPath` (Nodo)

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes)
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
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
kubectl apply -f semana-04-configuracion-almacenamiento/1.ejemplos/04-volumen-emptydir-vs-hostpath.yaml
kubectl wait --for=condition=ready pod/pod-almacenamiento-local --timeout=60s

# 1. Ver en qué nodo quedó y revisar Volumes/Mounts con describe
kubectl get pod pod-almacenamiento-local -o wide
kubectl describe pod pod-almacenamiento-local

# 2. Ver los logs y validar carpetas con exec (1 línea en cada archivo)
kubectl logs pod-almacenamiento-local
kubectl exec pod-almacenamiento-local -- ls -la /tmp-bandeja /nodo-estante

# 3. Guardar el nodo actual, borrar el Pod y recrearlo en el MISMO nodo
NODO=$(kubectl get pod pod-almacenamiento-local -o jsonpath='{.spec.nodeName}')
echo "Nodo actual: $NODO"
kubectl delete pod pod-almacenamiento-local
sed "s/^spec:/spec:\n  nodeName: $NODO/" semana-04-configuracion-almacenamiento/1.ejemplos/04-volumen-emptydir-vs-hostpath.yaml | kubectl apply -f -
kubectl wait --for=condition=ready pod/pod-almacenamiento-local --timeout=60s

# 4. Revisar logs y archivos: emptyDir tiene 1 línea y hostPath conserva 2 líneas
kubectl logs pod-almacenamiento-local
kubectl exec pod-almacenamiento-local -- sh -c "cat /tmp-bandeja/pedidos.log && echo '---' && cat /nodo-estante/historial.log"
```
> 💡 **Respuesta esperada:**
> ```text
> === Contenido de /tmp-bandeja/pedidos.log (emptyDir) ===
> [emptyDir] Thu Nov 26 13:57:40 UTC 2026 | nodo: node-01
> === Contenido de /nodo-estante/historial.log (hostPath) ===
> [hostPath] Thu Nov 26 13:56:33 UTC 2026 | nodo: node-01
> [hostPath] Thu Nov 26 13:57:40 UTC 2026 | nodo: node-01
> ```
> `/tmp-bandeja/pedidos.log` (`emptyDir`) reinicia con **1 línea nueva**, mientras que `/nodo-estante/historial.log` (`hostPath`) conserva **2 líneas** en el mismo nodo `$NODO`.
