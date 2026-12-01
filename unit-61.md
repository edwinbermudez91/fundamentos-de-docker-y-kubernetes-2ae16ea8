---
kind: unit

title: "🛡️ Semana 05 • Labs 1 y 2: Sondas de Salud y OOMKilled"

name: modulo-05-lab-01-02-probes-oom

createdAt: 2026-11-25
updatedAt: 2026-11-25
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


## 🌡️ Lab 1: Sondas de Salud (`Startup`, `Readiness` y `Liveness`)

### 🧩 ¿Qué es cada ítem en `01-probes-salud-startup-liveness-readiness.yaml`?
- **`startupProbe` (`exec: cat /tmp/ready`):** protege aplicaciones lentas al arrancar. Mientras no pase, Kubernetes **no ejecuta** ni `readinessProbe` ni `livenessProbe` (`failureThreshold: 10`, `periodSeconds: 2`).
- **`readinessProbe` (`exec: cat /tmp/ready`):** decide si el Pod puede recibir tráfico del `Service`. Si falla `2` veces (`periodSeconds: 4`), Kubernetes **quita su IP del `EndpointSlice`** sin reiniciar el contenedor *(nota: `EndpointSlice` de `discovery.k8s.io/v1` reemplaza al antiguo `Endpoints`, deprecado desde Kubernetes v1.33+)*.
- **`livenessProbe` (`httpGet / :80`):** vigila si el proceso sigue sano por HTTP. Si falla `3` veces (`periodSeconds: 5`), Kubernetes **mata y reinicia** el contenedor.
- **`cafetera-probes-svc` (`ClusterIP`):** el `Service` que balancea tráfico hacia los Pods `app=cafetera-probes` que estén `Ready`.

```bash
cd Fundamentos-Kubernetes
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
- **Script `stress-mem`:** espera `20s` iniciales (para que `metrics-server` registre el Pod) y luego asigna `2 MiB` cada `4s` hasta rebasar `32Mi`, provocando **`OOMKilled`** (`Exit Code 137`).

```bash
# Paso 1: Aplica el Deployment y observa en vivo cómo sube la RAM hasta OOMKilled
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/02-recursos-limits-oomkilled.yaml
kubectl get pods -l app=oom-demo -w
# (Opcional en otra terminal si tienes metrics-server: while true; do kubectl top pod -l app=oom-demo; sleep 5; done)
# Presiona Ctrl+C al ver OOMKilled / CrashLoopBackOff y revisa la causa raíz:
kubectl describe pod -l app=oom-demo | grep -A 8 "Last State"
```
> 💡 **Respuesta esperada:** en `Last State` verás **`Reason: OOMKilled`** y **`Exit Code: 137`** al superar `limits.memory: 32Mi`.
>
> ⚠️ **¿Quieres usar `kubectl top pod` y te sale `error: Metrics API not available`?**  
> Instala `metrics-server` en Kind con `--kubelet-insecure-tls` (o revisa el evento sin él con `kubectl get events | grep -i oom`):
> ```bash
> kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
> kubectl patch deployment metrics-server -n kube-system --type='json' \
>   -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'
> kubectl wait --for=condition=Available deployment/metrics-server -n kube-system --timeout=90s
> kubectl top pod -l app=oom-demo
> ```

---

### 🧹 Limpieza de los Ejemplos
```bash
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/02-recursos-limits-oomkilled.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/01-probes-salud-startup-liveness-readiness.yaml --ignore-not-found
```
