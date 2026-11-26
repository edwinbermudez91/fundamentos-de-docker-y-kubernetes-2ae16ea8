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

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes `k3s`)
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
```
> 💡 **Respuesta esperada:** tanto `recetario-pv` como `recetario-pvc` pasan a **`Bound`** (`CLAIM: default/recetario-pvc`).

### Paso 3: Crea un primer Pod (`pod-escritor`), guarda un archivo y bórralo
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
kubectl exec pod-escritor -- cat /datos/index.html
kubectl delete pod pod-escritor
```
> 💡 **Respuesta esperada:** imprime `<h1>☕ Receta Persistente Guardada por Pod 1</h1>` y luego `pod "pod-escritor" deleted`.

### Paso 4: Conecta un segundo Pod distinto (`nginx`) al mismo `PVC`
```bash
cd Fundamentos-Kubernetes
kubectl apply -f semana-04-configuracion-almacenamiento/1.ejemplos/05-pv-pvc-paso-a-paso.yaml
kubectl wait --for=condition=ready pod/recetario-web --timeout=60s
kubectl exec recetario-web -- cat /usr/share/nginx/html/index.html
kubectl exec recetario-web -- wget -qO- http://localhost
```
> 💡 **Respuesta esperada:** `<h1>☕ Receta Persistente Guardada por Pod 1</h1>` — el segundo Pod (`nginx`) lee exactamente lo que escribió el primero (`busybox`) antes de ser eliminado.
