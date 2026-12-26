---
kind: unit

title: "🛡️ Semana 05 • Labs 1 y 2: Sondas de Salud y OOMKilled"

name: modulo-05-lab-01-02-probes-oom

createdAt: 2026-11-25
updatedAt: 2026-12-25
playgrounds:
  k3s: {}
---

# 🌡️ Labs 1 y 2: Probes (`Startup`/`Readiness`/`Liveness`) y `OOMKilled`

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes)
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama Visual

![🛡️ Semana 05 • Labs 1 y 2: Sondas de Salud y OOMKilled](__static__/unit-61-diagrama.svg)

---

## 📊 Antes de Empezar: ¿Cómo ver las métricas? — ¿Cuál escoger?

| Opción | Qué instala | ¿Guarda historial tras `OOMKilled`? | ¿Cuál escoger? |
| :--- | :--- | :---: | :--- |
| **A · Logs `cgroup` + [Headlamp](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-01-arquitectura/headlamp.md)** | **Nada** *(0 RAM extra)* | En logs en vivo | Si prefieres ir directo sin instalar nada extra ([ver guía paso a paso de Headlamp](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-01-arquitectura/headlamp.md)). |
| **B · `metrics-server`** | Solo `kubectl top` | **No** *(solo estado vivo)* | Solo para habilitar `kubectl top pods` y gráficas básicas en Headlamp. |
| **C · Prometheus + Grafana (NodePort)** | Stack en `monitoring` | **Sí** *(gráfica completa)* | **Recomendado** para ver la curva exacta de RAM en Grafana *(conecta con Lab 09 de `Blindando-Kubernetes`)*. |

### Paso a paso (Opción A — Logs en vivo + Headlamp)
1. Si aún no tienes **Headlamp** abierto, sigue la [**Guía paso a paso de Headlamp**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-01-arquitectura/headlamp.md) (o la unidad `Lab 0: Preparación del Clúster` de la Semana 01).
2. En el **Lab 2** aplica el Deployment y observa la RAM en vivo con `kubectl logs -f -l app=oom-demo` y los eventos en Headlamp (**Workloads ➔ Pods ➔ Events**).

### Paso a paso (Opción B — `metrics-server` para `kubectl top` y Headlamp)
```bash
# Paso 1: Instalar el manifiesto oficial de metrics-server
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Paso 2 (Kind / iximiuz / Docker Desktop): permitir certificados autofirmados del kubelet
kubectl patch deployment metrics-server -n kube-system --type='json' \
  -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'

# Paso 3: Esperar a que esté disponible y comprobar métricas
kubectl wait --for=condition=Available deployment/metrics-server -n kube-system --timeout=90s
kubectl top nodes
kubectl top pods -A
```

### Paso a paso (Opción C — Prometheus + Grafana en NodePort `30300`)
```bash
# Paso 1: Agregar repo Helm
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# Paso 2: Instalar Prometheus + Grafana expuesto por NodePort 30300
helm upgrade --install kube-prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace \
  --set grafana.adminPassword=prom-operator \
  --set grafana.service.type=NodePort \
  --set grafana.service.nodePort=30300 \
  --set alertmanager.enabled=false

# Paso 3: Esperar a Grafana y obtener la URL
kubectl wait --for=condition=Available deployment/kube-prometheus-grafana -n monitoring --timeout=5m
export NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
echo "📊 Grafana: http://$NODE_IP:30300  (usuario: admin | pass: prom-operator)"
```
> 📈 **En Grafana:** ve a **Dashboards ➔ Kubernetes / Compute Resources / Pod**, o consulta en **Explore**: `container_memory_working_set_bytes{pod=~"oom-demo.*", container="stress-mem"} / 1024 / 1024`.

---

## 🌡️ Lab 1: Sondas de Salud (`Startup`, `Readiness` y `Liveness`)

### 🧩 ¿Qué es cada ítem en `01-probes-salud-startup-liveness-readiness.yaml`?
- **`startupProbe` (`exec: cat /tmp/ready`):** protege aplicaciones lentas al arrancar. Mientras no pase, Kubernetes **no ejecuta** ni `readinessProbe` ni `livenessProbe` (`failureThreshold: 10`, `periodSeconds: 2`).
- **`readinessProbe` (`exec: cat /tmp/ready`):** decide si el Pod puede recibir tráfico del `Service`. Si falla `2` veces (`periodSeconds: 4`), Kubernetes **quita su IP del `EndpointSlice`** sin reiniciar el contenedor *(nota: `EndpointSlice` de `discovery.k8s.io/v1` reemplaza al antiguo `Endpoints`, deprecado desde Kubernetes v1.33+)*.
- **`livenessProbe` (`httpGet / :80`):** vigila si el proceso sigue sano por HTTP. Si falla `3` veces (`periodSeconds: 5`), Kubernetes **mata y reinicia** el contenedor.
- **`cafetera-probes-svc` (`ClusterIP`):** el `Service` que balancea tráfico hacia los Pods `app=cafetera-probes` que estén `Ready`.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
# Paso 1: Despliega la cafetera y compara la IP del Pod (-o wide) con el EndpointSlice
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/01-probes-salud-startup-liveness-readiness.yaml
kubectl wait --for=condition=ready pod -l app=cafetera-probes --timeout=90s
kubectl describe pod -l app=cafetera-probes | grep -E "Startup|Liveness|Readiness"
kubectl get pods -l app=cafetera-probes -o wide
kubectl get endpointslices -l kubernetes.io/service-name=cafetera-probes-svc
kubectl describe endpointslices.discovery.k8s.io -l kubernetes.io/service-name=cafetera-probes-svc

# (Opcional en otra terminal) Deja tráfico curl continuo para ver en vivo 200 -> SIN SERVICIO -> 200:
# kubectl run cliente-curl --rm -i --tty --restart=Never --image=curlimages/curl -- sh -c 'while true; do curl -s -o /dev/null -w "HTTP %{http_code}\n" --max-time 2 http://cafetera-probes-svc || echo "SIN SERVICIO"; sleep 1; done'

# Paso 2: Simula que /tmp/ready desaparece (Readiness falla -> Ready: false sin reiniciar el Pod)
kubectl exec deployment/cafetera-probes -- rm -f /tmp/ready
sleep 8
kubectl get pods -l app=cafetera-probes -o wide
kubectl get endpointslices -l kubernetes.io/service-name=cafetera-probes-svc
kubectl describe endpointslices.discovery.k8s.io -l kubernetes.io/service-name=cafetera-probes-svc

# Recupera el Pod manualmente restaurando /tmp/ready (en producción se usan replicas >= 2):
kubectl exec deployment/cafetera-probes -- touch /tmp/ready
kubectl get pods -l app=cafetera-probes

# Paso 3: Simula fallo de Liveness (httpGet / devuelve 404 -> Kubernetes reinicia el contenedor automáticamente)
kubectl exec deployment/cafetera-probes -- rm -f /usr/share/nginx/html/index.html
sleep 20
kubectl get pods -l app=cafetera-probes -o wide
kubectl describe pod -l app=cafetera-probes | tail -n 10
kubectl describe endpointslices.discovery.k8s.io -l kubernetes.io/service-name=cafetera-probes-svc
```
> 💡 **Respuesta esperada:**
> - Con `Readiness`, el Pod pasa a `0/1 Running` (`RESTARTS: 0`). En `kubectl get endpointslices` la IP **sigue visible**, pero en `kubectl describe endpointslices.discovery.k8s.io` verás **`Conditions: Ready: false, Serving: false`** (por eso deja de recibir tráfico).
> - Con `Liveness`, verás `Liveness probe failed: HTTP probe failed with statuscode: 404`, el Pod se reinicia solo (`RESTARTS: 1`) y vuelve a **`1/1 Running`** con **`Ready: true`** en el `EndpointSlice`.

---

## ⚡ Lab 2: `requests`, `limits` y Simulación de `OOMKilled` (`Exit Code 137`)

### 🧩 ¿Qué es cada ítem en `02-recursos-limits-oomkilled.yaml`?
- **`resources.requests` (`cpu: "50m"`, `memory: "16Mi"`):** mínimo garantizado que el *Scheduler* reserva en el nodo para agendar el Pod.
- **`resources.limits` (`cpu: "200m"`, `memory: "32Mi"`):** techo máximo permitido. Si supera CPU sufre *throttling*; si supera `32Mi` de RAM, el kernel Linux lo mata con **`OOMKilled`** (`Exit Code 137`).
- **Script `stress-mem`:** lee el consumo real desde el `cgroup` (`/sys/fs/cgroup/memory.current`) e imprime la RAM cada `3s` hasta rebasar `32Mi`, provocando **`OOMKilled`** (`Exit Code 137`).

```bash
# Paso 1: Aplica el Deployment y mira subir la RAM real en vivo (también en Headlamp -> Logs)
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/02-recursos-limits-oomkilled.yaml
kubectl logs -f deployment/oom-demo

# En otra terminal observa el estado y revisa la causa raíz:
# kubectl get pods -l app=oom-demo -w
kubectl describe pod -l app=oom-demo | grep -A 8 "Last State"
```
> 💡 **Respuesta esperada en Logs y `kubectl describe`:**
> - En `kubectl logs -f` verás subir la RAM cada `3s` (`+2 MiB` por paso) hasta acercarse a **`32 MiB`**, momento en que el kernel mata el proceso de golpe.
> - En `Last State` aparecerá **`Reason: OOMKilled`** y **`Exit Code: 137`**.
>
> 📊 **Comportamiento esperado si usas Grafana (Opción C):**
> - **Línea naranja (`limits: 32 MiB`) y roja (`requests: 16 MiB`):** muestran el techo máximo y la memoria reservada.
> - **Línea verde (`stress-mem`) en "diente de sierra":** cada subida seguida de una caída a `~3–4 MiB` es un reinicio tras **`OOMKilled`**. Es normal que el pico visible en Grafana aparezca debajo de `32 MiB` (ej. ~9–25 MiB), porque Prometheus muestrea cada `15–30s` y el Pod muere rápido entre muestras.
> - **`CPU Usage` y `CPU Throttling`:** se mantienen cerca de `0` y `0%` porque el script solo reserva RAM (falta de CPU frena el proceso; exceso de RAM lo mata con `OOMKilled`).

### Paso 2: ¿Cómo solucionarlo para estabilizar el Pod?
El script asigna `~40 MiB` en total (`Python + 15 × 2 MiB`) y luego queda estable. Sube `limits.memory` a **`64Mi`** (y `requests.memory` a `32Mi`):

```bash
kubectl set resources deployment/oom-demo --requests=cpu=50m,memory=32Mi --limits=cpu=200m,memory=64Mi
kubectl rollout status deployment/oom-demo
kubectl get pods -l app=oom-demo
```
> 💡 **Resultado esperado:** el Pod completa los `15` pasos sin `OOMKilled`, queda en `1/1 Running` (`RESTARTS: 0`) y en **Grafana** la curva se estabiliza en `~40 MiB` debajo de la línea límite de `64 MiB`.
>
> ⚠️ **¿Te salió `error: Metrics API not available` al usar `kubectl top`?**  
> Instala `metrics-server` en Kind con `--kubelet-insecure-tls`:
> ```bash
> kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
> kubectl patch deployment metrics-server -n kube-system --type='json' \
>   -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'
> kubectl wait --for=condition=Available deployment/metrics-server -n kube-system --timeout=90s
> kubectl top pod -l app=oom-demo
> ```
>
> 📊 **Nivel producción (historial de métricas):** `kubectl top` y las gráficas de Headlamp dependen de `metrics-server` (sin historial tras morir el Pod). Para guardar métricas históricas (`container_memory_working_set_bytes`) usa **Prometheus + Grafana** del [**Lab 09 de Blindando-Kubernetes**](https://github.com/edwinbermudez91/blindando-kubernetes/tree/main/09-monitoring-prometheus-grafana).

---

### 🧹 Limpieza de los Ejemplos
```bash
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/02-recursos-limits-oomkilled.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/01-probes-salud-startup-liveness-readiness.yaml --ignore-not-found
```
