---
kind: unit

title: "💾 Semana 04 • Lab 5: PV y PVC Paso a Paso (Available ➔ Bound)"

name: modulo-04-lab-05-pv-pvc-paso-a-paso

createdAt: 2026-11-25
updatedAt: 2026-11-25

playgrounds:
  k3s: {}
---

# 🧱 Lab 5: `PV` y `PVC` Paso a Paso (`Available` ➔ `Bound` ➔ Persistencia)

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes)
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama de Flujo (Lab 5)

![💾 Semana 04 • Lab 5: PV y PVC Paso a Paso](__static__/unit-53a-diagrama.svg)

### 💡 ¿Qué aprenderás?
Vamos a crear cada pieza **por separado** para ver con claridad cómo se conectan un `PersistentVolume` (`PV`), un `PersistentVolumeClaim` (`PVC`) y dos Pods distintos.

### Paso 1: Crea solo el `PV` y verifica su estado `Available`
```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolume
metadata:
  name: recetario-pv
spec:
  capacity:
    storage: 500Mi
  accessModes:
    - ReadWriteOnce
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual-lab5
  hostPath:
    path: /tmp/kubecafe-recetario-pv
EOF

kubectl get pv recetario-pv
```
> 💡 **Respuesta esperada:** `STATUS` aparece como **`Available`** y `CLAIM` está vacío.  
> ℹ️ **Nota:** `storageClassName: manual-lab5` **no crea un objeto `StorageClass`** (`kubectl get sc` no lo mostrará). En `PV`/`PVC` manuales sirve solo como etiqueta de coincidencia para emparejar el `PV` con el `PVC` sin activar el aprovisionador dinámico.

### Paso 2: Crea el `PVC` y observa cómo ambos pasan a `Bound`
```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: recetario-pvc
spec:
  accessModes:
    - ReadWriteOnce
  storageClassName: manual-lab5
  resources:
    requests:
      storage: 200Mi
EOF

kubectl get pv recetario-pv
kubectl get pvc recetario-pvc
kubectl describe pv recetario-pv
kubectl describe pvc recetario-pvc
```
> 💡 **Respuesta esperada:** tanto `recetario-pv` como `recetario-pvc` pasan a **`Bound`** (`CLAIM: default/recetario-pvc`), y en `kubectl describe pvc recetario-pvc` verás `Used By: <none>` y la sección `Events:`.

### Paso 3: Crea un primer Pod (`pod-escritor`), revisa sus eventos (`describe`) y bórralo
```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: pod-escritor
spec:
  containers:
    - name: escritor
      image: busybox:1.36
      command: ["sh", "-c", "echo '<h1>☕ Receta Persistente Guardada por Pod 1</h1>' > /datos/index.html && sleep 3600"]
      volumeMounts:
        - name: disco
          mountPath: /datos
  volumes:
    - name: disco
      persistentVolumeClaim:
        claimName: recetario-pvc
EOF

kubectl wait --for=condition=ready pod/pod-escritor --timeout=60s
kubectl describe pod pod-escritor
kubectl describe pvc recetario-pvc | grep -E "Status:|Volume:|Used By:"
kubectl exec pod-escritor -- cat /datos/index.html
NODO=$(kubectl get pod pod-escritor -o jsonpath='{.spec.nodeName}')
kubectl delete pod pod-escritor
```
> 💡 **Respuesta esperada:** en `kubectl describe pod pod-escritor` verás `Events:` (`Scheduled`, `Pulled`, `Created`, `Started`), en el PVC `Used By: pod-escritor`, luego imprime `<h1>☕ Receta Persistente Guardada por Pod 1</h1>` y `pod "pod-escritor" deleted`.

### Paso 4: Conecta un segundo Pod distinto (`nginx`) al mismo `PVC` y revisa sus eventos
```bash
kubectl apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: recetario-web
  labels:
    app: recetario-web
spec:
  nodeName: $NODO
  containers:
    - name: nginx
      image: nginx:alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: disco-recetario
          mountPath: /usr/share/nginx/html
  volumes:
    - name: disco-recetario
      persistentVolumeClaim:
        claimName: recetario-pvc
EOF

kubectl wait --for=condition=ready pod/recetario-web --timeout=60s
kubectl describe pod recetario-web
kubectl describe pvc recetario-pvc
kubectl exec recetario-web -- cat /usr/share/nginx/html/index.html
kubectl exec recetario-web -- wget -qO- http://localhost
```
> 💡 **Respuesta esperada:**
> - En `kubectl describe pvc recetario-pvc` verás `Used By: recetario-web` y en `Conditions:` **`Unused: False`** con **`Reason: PodUsingPVC`** (*«Falso que esté sin usar»* = **sí está en uso** por un Pod, activando la protección contra borrado accidental; al eliminar el Pod cambia a `Unused: True`).
> - En `describe pod` verás los eventos de arranque, y `cat`/`wget` muestran `<h1>☕ Receta Persistente Guardada por Pod 1</h1>` intacto.

### Paso 5: Exponer `recetario-web` rápidamente como `NodePort` por comando
```bash
kubectl expose pod recetario-web --type=NodePort --port=80 --name=recetario-web-svc
kubectl get svc recetario-web-svc

NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
NODE_PORT=$(kubectl get svc recetario-web-svc -o jsonpath='{.spec.ports[0].nodePort}')
curl -s http://$NODE_IP:$NODE_PORT
```
> 💡 **Respuesta esperada:** `service/recetario-web-svc exposed`, `TYPE: NodePort` (`80:3xxxx/TCP`) y `curl` devuelve `<h1>☕ Receta Persistente Guardada por Pod 1</h1>`.
