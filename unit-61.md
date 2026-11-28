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
- **`startupProbe`**: espera a que la app termine de arrancar antes de activar las demás sondas.
- **`readinessProbe`**: saca el Pod de los `Endpoints` del `Service` si falla (sin reiniciarlo).
- **`livenessProbe`**: reinicia el contenedor si queda colgado.

```bash
cd Fundamentos-Kubernetes
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/01-probes-salud-startup-liveness-readiness.yaml
kubectl wait --for=condition=ready pod -l app=cafetera-probes --timeout=90s
kubectl describe pod -l app=cafetera-probes | grep -E "Startup|Liveness|Readiness"
kubectl get endpoints cafetera-probes-svc

# Simula que /tmp/ready desaparece (Readiness falla -> sale de Endpoints sin reiniciarse):
kubectl exec deployment/cafetera-probes -- rm -f /tmp/ready
sleep 8
kubectl get pods -l app=cafetera-probes
kubectl get endpoints cafetera-probes-svc
```
> 💡 **Respuesta esperada:** el Pod pasa a `0/1 Running` (sin reinicios) y su IP desaparece de `Endpoints` hasta restaurar `/tmp/ready`.

---

## ⚡ Lab 2: `requests`, `limits` y Simulación de `OOMKilled` (`Exit Code 137`)
```bash
kubectl apply -f semana-05-operacion-seguridad/1.ejemplos/02-recursos-limits-oomkilled.yaml
kubectl get pods -l app=oom-demo -w
# Presiona Ctrl+C al ver el reinicio y revisa la causa raíz:
kubectl describe pod -l app=oom-demo | grep -A 8 "Last State"
kubectl top pod -l app=oom-demo
```
> 💡 **Respuesta esperada:** en `Last State` verás **`Reason: OOMKilled`** y **`Exit Code: 137`** al superar `limits.memory: 32Mi`.

---

### 🧹 Limpieza de los Ejemplos
```bash
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/02-recursos-limits-oomkilled.yaml --ignore-not-found
kubectl delete -f semana-05-operacion-seguridad/1.ejemplos/01-probes-salud-startup-liveness-readiness.yaml --ignore-not-found
```
