---
kind: unit

title: "🛡️ Semana 05 • Retos: Los 4 Retos Rotos de Seguridad (+40 XP)"

name: modulo-05-retos-rotos

createdAt: 2026-11-25
updatedAt: 2026-12-19
playgrounds:
  k3s: {}
---

# 💥 Retos Rotos de la Semana 05 (+40 XP)

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes)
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

Desde la raíz de tu fork, sustituye `TU-USUARIO` por tu usuario de GitHub y copia los retos sin sobrescribir tu trabajo.

```bash
mkdir -p aportes-comunidad/soluciones-retos/TU-USUARIO/semana-05
cp -n semana-05-operacion-seguridad/2.reto-roto/*.yaml aportes-comunidad/soluciones-retos/TU-USUARIO/semana-05/
```

Corrige las copias en tu carpeta personal. Antes de abrir el Pull Request, valida la entrega.

```bash
./scripts/verificar-reto.sh TU-USUARIO semana-05
```
