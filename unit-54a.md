---
kind: unit

title: "💾 Semana 04 • Lab 8: StatefulSet (MySQL) + Headless Service + App"

name: modulo-04-lab-08-statefulset-mysql-headless

createdAt: 2026-11-25
updatedAt: 2026-12-25

playgrounds:
  k3s: {}
challenges:
  kubecafe-s04-statefulset-mysql-c5e6583d: {}
---

# 🗄️ Lab 8: `StatefulSet` (MySQL) + `Headless Service` + Backend + Frontend

### 🎯 Reto Interactivo con Validación Automática en iximiuz Labs
::card
---
:challenge: challenges.kubecafe-s04-statefulset-mysql-c5e6583d
---
::

### 💡 Consola Libre en iximiuz Labs
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama de Arquitectura (Lab 8)

![💾 Semana 04 • Lab 8: StatefulSet MySQL y Headless Service](__static__/unit-54a-diagrama.svg)

### 💡 ¿Por qué usar `StatefulSet` y `Headless Service` para una Base de Datos?
En un `Deployment`, los Pods tienen nombres aleatorios y comparten un mismo disco. Para una base de datos como **MySQL**, necesitamos:
1. **Identidad fija:** el Pod siempre se llama `mysql-0` (y si escalas: `mysql-1`, `mysql-2`).
2. **Disco privado por Pod:** mediante `volumeClaimTemplates`, Kubernetes crea automáticamente un PVC dedicado (`mysql-data-mysql-0`, `mysql-data-mysql-1`).
3. **`Headless Service` (`clusterIP: None`):** a diferencia de un `Service` normal que da una IP virtual de balanceo, un `Headless Service` **no asigna IP virtual** (`CLUSTER-IP: None`) y hace que CoreDNS devuelva **directamente la IP real del Pod**:
   `mysql-0.mysql-headless.default.svc.cluster.local`

### Paso 1: Despliega MySQL, el `Headless Service`, el Backend y el Frontend
> *(Requisito: asegúrate de tener un `StorageClass` por defecto con `kubectl get sc`. Si no hay ninguno, instálalo como en el Lab 7 con `local-path-provisioner` + `kubectl patch storageclass local-path ...`).*

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
kubectl apply -f semana-04-configuracion-almacenamiento/1.ejemplos/08-statefulset-mysql-headless-app.yaml
kubectl rollout status statefulset/mysql --timeout=120s
kubectl wait --for=condition=available deployment/kubecafe-mysql-backend deployment/kubecafe-mysql-frontend --timeout=120s
```
> 💡 **Respuesta esperada:** verás creados `mysql-secret`, `mysql-headless`, `statefulset.apps/mysql`, `kubecafe-mysql-backend` y `kubecafe-mysql-frontend`, y los tres rollouts completos.

### Paso 2: Inspecciona el `StatefulSet`, el `Headless Service` (`None`) y el `PVC`
```bash
kubectl get statefulset,pods,svc,pvc
kubectl get endpoints mysql-headless
kubectl get pod mysql-0 -o wide
```
> 💡 **Respuesta esperada:**
> - El Pod de MySQL se llama exactamente **`mysql-0`**.
> - `service/mysql-headless` muestra **`None`** en `CLUSTER-IP`.
> - Existe el PVC **`mysql-data-mysql-0`** en estado **`Bound`**.
> - La IP en `ENDPOINTS` de `mysql-headless` coincide con la IP de `mysql-0`.

### Paso 3: Comprueba cómo CoreDNS resuelve el `Headless Service`
```bash
kubectl exec deployment/kubecafe-mysql-backend -- nslookup mysql-0.mysql-headless.default.svc.cluster.local
```
> 💡 **Respuesta esperada:** `Address: 10.244.x.y` (la IP directa del Pod `mysql-0`, sin pasar por una IP virtual de `ClusterIP`).

### Paso 4: Prueba la app completa (`Frontend ➔ Backend ➔ MySQL`) por `NodePort` (`:30086`)
```bash
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')

curl -s -X POST http://$NODE_IP:30086/api/pedidos -H "Content-Type: application/json" -d '{"bebida":"Tinto Campesino"}' | jq
curl -s -X POST http://$NODE_IP:30086/api/pedidos -H "Content-Type: application/json" -d '{"bebida":"Capuccino Vainilla"}' | jq
curl -s http://$NODE_IP:30086/api/pedidos | jq
```
> 💡 **Respuesta esperada:** JSON con `"status": "ok"`, `"mysql_pod_hostname": "mysql-0"`, `"total_pedidos": 2` y los 2 pedidos guardados en MySQL.

### Paso 5: Borra `mysql-0` y comprueba que recupera nombre, DNS y datos
```bash
kubectl delete pod mysql-0
kubectl rollout status statefulset/mysql --timeout=120s
kubectl get pod mysql-0 -o wide
curl -s http://$NODE_IP:30086/api/pedidos | jq
```
> 💡 **Respuesta esperada:** renace exactamente como **`mysql-0`**, CoreDNS actualiza la nueva IP y **`total_pedidos` sigue siendo `2`**.

### Paso 6 (Bonus): Escala a 2 réplicas y observa el orden + limpieza
```bash
kubectl scale statefulset/mysql --replicas=2
kubectl rollout status statefulset/mysql --timeout=120s
kubectl get pods,pvc -l app=mysql
kubectl exec deployment/kubecafe-mysql-backend -- nslookup mysql-headless.default.svc.cluster.local
kubectl scale statefulset/mysql --replicas=1
```
> 💡 **Respuesta esperada:** nace `mysql-1` con su propio PVC `mysql-data-mysql-1`, y `mysql-headless` devuelve ambas IPs.
