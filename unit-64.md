---
kind: unit

title: "🛡️ Semana 05 • Retos: Los 4 Retos Rotos de Seguridad (+40 XP)"

name: modulo-05-retos-rotos

createdAt: 2026-11-25
updatedAt: 2026-11-25
playgrounds:
  k3s: {}
---

# 💥 Retos Rotos de la Semana 05 (+40 XP)

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes `k3s`)
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama Visual

![🛡️ Semana 05 • Retos: Los 4 Retos Rotos de Seguridad (+40 XP)](__static__/unit-64-diagrama.svg)


Reproduce, diagnostica (`kubectl describe`, `kubectl logs`, `kubectl auth can-i`) y repara los **4 manifiestos rotos** en [`semana-05-operacion-seguridad/2.reto-roto/`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-05-operacion-seguridad/2.reto-roto):

| # | Archivo | Síntoma |
| :-: | :--- | :--- |
| **01** | `01-liveness-probe-ruta-rota.yaml` | `Unhealthy` HTTP 404 en `livenessProbe` |
| **02** | `02-pod-oomkilled-limite-bajo.yaml` | `OOMKilled` Exit Code `137` |
| **03** | `03-security-context-root-bloqueado.yaml` | `CreateContainerConfigError` (`runAsNonRoot: true`) |
| **04** | `04-rbac-permisos-insuficientes.yaml` | `Role` sin permisos `get`/`list` en `pods` |

### Entrega en GitHub (+40 XP)
```bash
cd Fundamentos-Kubernetes
mkdir -p aportes-comunidad/soluciones-retos/<tu-usuario-github>/semana-05
cp semana-05-operacion-seguridad/2.reto-roto/*.yaml aportes-comunidad/soluciones-retos/<tu-usuario-github>/semana-05/
./scripts/verificar-reto.sh <tu-usuario-github> semana-05
```
