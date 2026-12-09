---
kind: unit

title: "⚓ Semana 06 • Retos: Los 6 Retos Rotos de Helm (+60 XP)"

name: modulo-06-retos-rotos

createdAt: 2026-11-25
updatedAt: 2026-11-25
playgrounds:
  k3s: {}
---

# ⚓ Los 6 Retos Rotos de la Semana 06 (+60 XP)

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes con Helm)
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama Visual

![⚓ Semana 06 • Retos: Los 6 Retos Rotos de Helm (+60 XP)](__static__/unit-73-diagrama.svg)


Reproduce, diagnostica (`helm lint`, `helm template`, `helm test`) y repara los **6 retos** en [`semana-06-helm/2.reto-roto/`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-06-helm/2.reto-roto):

| # | Carpeta | Síntoma / Objetivo |
| :-: | :--- | :--- |
| **01** | `01-chart-metadata-roto/` | `Chart.yaml` con `apiVersion` y SemVer inválidos |
| **02** | `02-template-values-roto/` | `{{ .Values.imagen.tag }}` inexistente |
| **03** | `03-template-indentacion-nindent/` | Falta `\| nindent 12` en `resources` |
| **04** | `04-service-port-mismatch/` | `Service` con `selector` y `targetPort` desalineados |
| **05** | `05-helm-hook-test-roto/` | *(Interactivo `helm test`)* Repara el puerto del hook hasta lograr `Phase: Succeeded` |
| **06** | `06-helm-cli-upgrade-rollback/` | *(Interactivo CLI)* `install` ➔ `upgrade` ➔ `history` ➔ `rollback`, entrega `values-prod.yaml` + `solucion.sh` |

### Entrega en GitHub (+60 XP)
```bash
cd Fundamentos-Kubernetes
mkdir -p aportes-comunidad/soluciones-retos/<tu-usuario-github>/semana-06
cp -r semana-06-helm/2.reto-roto/* aportes-comunidad/soluciones-retos/<tu-usuario-github>/semana-06/
./scripts/verificar-reto.sh <tu-usuario-github> semana-06
```

¡Felicitaciones por completar las 7 semanas con **Cloud Native Medellín**! 🏔️☕

---

### 🚀 Siguiente paso: `🎓 Proyecto Final — KubeCafé Express (+250 XP)`
Integra **Docker + Harbor Registry (Helm) + StatefulSet + NetworkPolicy (`PSS: restricted`) + Helm + Argo CD GitOps + Prometheus & Grafana** y avanza hacia el rango máximo **🏆 Almirante K8s (`1,000 XP`)**:
- 👉 [**Guía Completa del Proyecto Final (`proyecto-final/`)**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/proyecto-final)
- 👉 [**Formulario de Bonus Comunidad (`+250 XP`)**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=bonus-comunidad.yml)
