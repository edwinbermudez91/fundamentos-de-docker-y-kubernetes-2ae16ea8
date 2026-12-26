---
kind: unit

title: "💾 Semana 04 • Labs 6 y 7: PV + PVC Manual y StorageClass Dinámico"

name: modulo-04-lab-06-07-pv-pvc-storageclass

createdAt: 2026-11-20
updatedAt: 2026-12-25

playgrounds:
  k3s: {}
---

# 📦 Labs 6 y 7: `PV` + `PVC` Manual y `StorageClass` Dinámico

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes)
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama de Componentes (Lab 7 — Persistencia ante Caídas)

![💾 Semana 04 • Labs 6 y 7: PV, PVC y StorageClass Dinámico](__static__/unit-54-diagrama.svg)

### Lab 6: `PV` + `PVC` Manual (`Bound`)
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
kubectl apply -f semana-04-configuracion-almacenamiento/1.ejemplos/06-pv-pvc-almacenamiento-persistente.yaml
kubectl get pv,pvc
kubectl describe pvc bodega-kubecafe-pvc
kubectl wait --for=condition=ready pod/inventario-bodega-pod --timeout=60s
kubectl describe pod inventario-bodega-pod
kubectl logs inventario-bodega-pod
kubectl exec inventario-bodega-pod -- ls -la /datos
```
> 💡 **Respuesta esperada:** Tanto el `PV` como el `PVC` mostrarán estado **`Bound`**.  
> ℹ️ **Diferencia clave con el Lab 7:** en el **Lab 6** usamos `storageClassName: manual` (etiqueta que **no** existe en `kubectl get sc`) para emparejar el `PVC` con un `PV` creado a mano. En el **Lab 7** no creas ningún `PV`: usas el **`StorageClass` real** del clúster (`local-path` en iximiuz Labs, `standard` en Kind) y Kubernetes crea el `PV` automáticamente.

### Lab 7: `StorageClass` Dinámico + Prueba de Persistencia
En este lab **no creas ningún `PV` a mano**. Usamos **Rancher `local-path-provisioner`**:
- **`volumeBindingMode: WaitForFirstConsumer`**: espera a que Kubernetes decida en qué nodo correrá el Pod para crear allí el disco.
- **Carpeta automática**: un `helperPod` temporal crea una carpeta en `/opt/local-path-provisioner/`, genera el `PV` y pasa tu `PVC` a **`Bound`**.
- **`reclaimPolicy: Delete`**: al borrar el `PVC`, elimina el `PV` automáticamente.

```bash
# 1. Ver si existe un StorageClass por defecto:
kubectl get storageclass

# Si no aparece ninguno ("No resources found"), instala local-path y márcalo como default:
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.37/deploy/local-path-storage.yaml
kubectl patch storageclass local-path -p '{"metadata": {"annotations":{"storageclass.kubernetes.io/is-default-class":"true"}}}'
kubectl get storageclass

# 2. Aplicar el PVC dinámico y el Deployment:
kubectl apply -f semana-04-configuracion-almacenamiento/1.ejemplos/07-storageclass-dinamico-stateful.yaml
kubectl wait --for=condition=available deployment/caja-persistente --timeout=90s
kubectl get pvc,pv
kubectl describe pod -l app=caja-persistente

# Simula una caída borrando el Pod y comprueba que los datos sobreviven:
kubectl delete pod -l app=caja-persistente
kubectl wait --for=condition=ready pod -l app=caja-persistente --timeout=60s
kubectl logs deployment/caja-persistente
kubectl exec deployment/caja-persistente -- cat /var/lib/kubecafe/ventas.log
```
> 💡 **Respuesta esperada:** Verás **2 líneas** en `ventas.log` con el nombre del Pod anterior y el Pod nuevo.
