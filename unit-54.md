---
kind: unit

title: "💾 Semana 04 • Labs 6 y 7: PV + PVC Manual y StorageClass Dinámico"

name: modulo-04-lab-06-07-pv-pvc-storageclass

createdAt: 2026-11-20
updatedAt: 2026-11-25

playgrounds:
  k3s: {}
---

# 📦 Labs 6 y 7: `PV` + `PVC` Manual y `StorageClass` Dinámico

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes `k3s`)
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
cd Fundamentos-Kubernetes
kubectl apply -f semana-04-configuracion-almacenamiento/1.ejemplos/06-pv-pvc-almacenamiento-persistente.yaml
kubectl get pv,pvc
kubectl describe pvc bodega-kubecafe-pvc
kubectl wait --for=condition=ready pod/inventario-bodega-pod --timeout=60s
kubectl describe pod inventario-bodega-pod
kubectl logs inventario-bodega-pod
kubectl exec inventario-bodega-pod -- ls -la /datos
```
> 💡 **Respuesta esperada:** Tanto el `PV` como el `PVC` mostrarán estado **`Bound`**.  
> ℹ️ **Diferencia clave con el Lab 7:** en el **Lab 6** usamos `storageClassName: manual` (etiqueta que **no** existe en `kubectl get sc`) para emparejar el `PVC` con un `PV` creado a mano. En el **Lab 7** no creas ningún `PV`: usas el **`StorageClass` real** del clúster (`local-path` en `k3s`, `standard` en `Kind`) y Kubernetes crea el `PV` automáticamente.

### Lab 7: `StorageClass` Dinámico + Prueba de Persistencia
```bash
kubectl get storageclass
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
