---
kind: unit

title: "⚓ Semana 06 • Retos: Los 6 Retos Rotos de Helm (+60 XP)"

name: modulo-06-retos-rotos

createdAt: 2026-11-25
updatedAt: 2026-12-25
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

**1. Prepara tu rama.** Crea un [fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/fork) si aún no lo tienes. En una terminal con Git, sustituye `TU-USUARIO` por tu nombre de GitHub. Usa una carpeta distinta de la copia de práctica.

```bash
usuario=TU-USUARIO
if [ ! -d "$HOME/kubecafe-entregas/.git" ]; then
  git clone "https://github.com/$usuario/Fundamentos-Kubernetes.git" "$HOME/kubecafe-entregas"
fi
cd "$HOME/kubecafe-entregas" && git remote -v
```

Comprueba que `origin` apunta a tu cuenta. Si ya tienes una entrega en curso, vuelve a su rama con `git switch "$usuario/semana-06"` y pasa al paso 3. Para empezar una nueva, [sincroniza tu fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/como-sincronizar-tu-fork.md) y ejecuta lo siguiente con el árbol de trabajo limpio.

```bash
git switch main && git pull --ff-only origin main && git switch -c "$usuario/semana-06"
```

**2. Copia los retos.** Conserva los nombres originales y edita solo las copias de tu carpeta personal.

```bash
destino="aportes-comunidad/soluciones-retos/$usuario/semana-06"
mkdir -p "$destino"
cp -Rn semana-06-helm/2.reto-roto/0* "$destino/"
ls "$destino"
```

**3. Corrige y valida.** Debes tener **6 carpetas**. Reproduce el fallo, corrige la copia y comprueba el resultado. Repite la validación después de cada cambio.

```bash
./scripts/verificar-reto.sh "$usuario" semana-06
git status --short
```

**4. Envía la solución.** Cuando pase la validación, revisa que solo incluyas tus soluciones. Sigue la [guía de entrega](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/CONTRIBUTING.md) para hacer el commit, subir la rama y abrir el Pull Request hacia `main` del repositorio original. Comprueba en GitHub que las validaciones estén en verde.

### 🎓 Al terminar las siete semanas

Comprueba que tu nombre figure en el [Muro de Asistentes](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/ASISTENTES.md) y que GitHub haya validado los **32 retos**. Tras la aprobación del organizador, podrás descargar el PDF desde tu portafolio. La [guía del certificado](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/certificados/README.md) explica cómo verificarlo y cómo actualizarlo si completas el proyecto más adelante.

---

### 🚀 Proyecto opcional · `🎓 Proyecto Final — KubeCafé Express (+250 XP)`
Integra **Docker + Harbor Registry (Helm) + StatefulSet + NetworkPolicy (`PSS: restricted`) + Helm + Argo CD GitOps + Prometheus & Grafana** y avanza hacia el rango máximo **🏆 Almirante K8s (`1,000 XP`)**:
- 👉 [**Guía Completa del Proyecto Final (`proyecto-final/`)**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/proyecto-final)
- 👉 [**Formulario de Bonus Comunidad (`+250 XP`)**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=bonus-comunidad.yml)

### Para seguir practicando

Explora los laboratorios de [seguridad en Kubernetes](https://github.com/edwinbermudez91/blindando-kubernetes), [observabilidad con Prometheus y Grafana](https://github.com/edwinbermudez91/labs-observabilidad) y [GitOps con Argo CD](https://github.com/edwinbermudez91/argocd).
