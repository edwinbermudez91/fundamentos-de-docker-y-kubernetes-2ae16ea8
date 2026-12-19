---
kind: unit

title: "💾 Semana 04 • Retos: Los 5 Retos Rotos de Configuración y Storage (+50 XP)"

name: modulo-04-retos-rotos

createdAt: 2026-11-20
updatedAt: 2026-12-19

challenges:
  storage-make-service-refuse-to-start-without-data-volume: {}
---

# 💥 Retos Rotos de la Semana 04 (+50 XP)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
::card
---
:challenge: challenges.storage-make-service-refuse-to-start-without-data-volume
---
::

---

### 🗺️ Diagrama Visual

![💾 Semana 04 • Retos: Los 5 Retos Rotos de Configuración y Storage (+50 XP)](__static__/unit-55-diagrama.svg)


Reproduce, diagnostica (`kubectl describe`, `kubectl get pv,pvc,cm,secrets`) y repara los **5 manifiestos rotos** en `semana-04-configuracion-almacenamiento/2.reto-roto/`:

| # | Archivo | Síntoma |
| :-: | :--- | :--- |
| **01** | `01-configmap-clave-inexistente.yaml` | `CreateContainerConfigError` |
| **02** | `02-secret-base64-roto.yaml` | `CreateContainerConfigError` (`secretKeyRef`) |
| **03** | `03-pvc-pendiente-storageclass.yaml` | `PVC` atascado en `Pending` |
| **04** | `04-volumen-mountpath-roto.yaml` | `volumeMounts.name` != `volumes.name` |
| **05** | `05-configmap-volumen-roto.yaml` | `ContainerCreating` (`MountVolume.SetUp failed`) |

### Entrega en GitHub (+50 XP)

Desde la raíz de tu fork, sustituye `TU-USUARIO` por tu usuario de GitHub y copia los retos sin sobrescribir tu trabajo.

```bash
mkdir -p aportes-comunidad/soluciones-retos/TU-USUARIO/semana-04
cp -n semana-04-configuracion-almacenamiento/2.reto-roto/*.yaml aportes-comunidad/soluciones-retos/TU-USUARIO/semana-04/
```

Corrige las copias en tu carpeta personal. Antes de abrir el Pull Request, valida la entrega.

```bash
./scripts/verificar-reto.sh TU-USUARIO semana-04
```
Consulta el [Manual de la Comunidad](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/aportes-comunidad/README.md).
