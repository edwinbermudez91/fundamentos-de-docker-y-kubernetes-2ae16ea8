---
kind: unit

title: "🛡️ Semana 05 • Conceptos: Operación, Sondas, Límites y RBAC"

name: modulo-05-conceptos-seguridad

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  kubernetes-signal-non-root-container: {}
---

# 🛡️ Módulo 05: Conceptos — Salud, Límites, Seguridad y RBAC

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.kubernetes-signal-non-root-container
---
::

---

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio Oficial:** [Fundamentos-Kubernetes / semana-05-operacion-seguridad](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-05-operacion-seguridad)
* **Diapositivas (PDF):** [5.KubeCafe-Operacion-Salud-y-Seguridad.pdf](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/diapositivas/5.KubeCafe-Operacion-Salud-y-Seguridad.pdf)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://ocgroups.dev/cncf/group/2majk4r)

### 🗺️ Mapa Visual de Operación y Seguridad (☕ KubeCafé)

![🛡️ Semana 05 • Operación y Seguridad](__static__/unit-60-diagrama.svg)

## 🚀 Paso 0: Clonar o Actualizar el Repositorio
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
git pull origin main
```
