---
kind: unit

title: "⚓ Semana 06 • Retos: Los 6 Retos Rotos de Helm (+60 XP)"

name: modulo-06-retos-rotos

createdAt: 2026-11-25
updatedAt: 2026-12-19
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

Desde la raíz de tu fork, sustituye `TU-USUARIO` por tu usuario de GitHub y copia los retos sin sobrescribir tu trabajo.

```bash
mkdir -p aportes-comunidad/soluciones-retos/TU-USUARIO/semana-06
cp -Rn semana-06-helm/2.reto-roto/0* aportes-comunidad/soluciones-retos/TU-USUARIO/semana-06/
```

Corrige las copias en tu carpeta personal. Antes de abrir el Pull Request, valida la entrega.

```bash
./scripts/verificar-reto.sh TU-USUARIO semana-06
```

### 🎓 Al terminar las siete semanas

Comprueba que tu nombre figure en el [Muro de Asistentes](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/ASISTENTES.md) y que GitHub haya validado los **32 retos**. Tras la aprobación del organizador, podrás descargar el PDF desde tu portafolio. La [guía del certificado](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/certificados/README.md) explica cómo verificarlo y cómo actualizarlo si completas el proyecto más adelante.

---

### 🚀 Proyecto opcional · `🎓 Proyecto Final — KubeCafé Express (+250 XP)`
Integra **Docker + Harbor Registry (Helm) + StatefulSet + NetworkPolicy (`PSS: restricted`) + Helm + Argo CD GitOps + Prometheus & Grafana** y avanza hacia el rango máximo **🏆 Almirante K8s (`1,000 XP`)**:
- 👉 [**Guía Completa del Proyecto Final (`proyecto-final/`)**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/proyecto-final)
- 👉 [**Formulario de Bonus Comunidad (`+250 XP`)**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=bonus-comunidad.yml)

### Para seguir practicando

Explora los laboratorios de [seguridad en Kubernetes](https://github.com/edwinbermudez91/blindando-kubernetes), [observabilidad con Prometheus y Grafana](https://github.com/edwinbermudez91/labs-observabilidad) y [GitOps con Argo CD](https://github.com/edwinbermudez91/argocd).
