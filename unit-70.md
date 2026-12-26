---
kind: unit

title: "⚓ Semana 06 • Conceptos: Empaquetado y Despliegues con Helm"

name: modulo-06-conceptos-helm

createdAt: 2026-10-23
updatedAt: 2026-12-25
playgrounds:
  k3s: {}
---

# ⚓ Módulo 06: Conceptos — Empaquetado y Despliegues con Helm

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes con Helm)
::card
---
:playground: playgrounds.k3s
---
::

---

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio Oficial:** [Fundamentos-Kubernetes / semana-06-helm](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-06-helm)
* **Diapositivas (PDF):** [6.KubeCafe-Helm-Charts-y-Despliegues-Parametrizados.pdf](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/diapositivas/6.KubeCafe-Helm-Charts-y-Despliegues-Parametrizados.pdf)
* **Cheatsheet (`kubectl` + Helm):** [recursos/cheatsheet-kubectl.md](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/cheatsheet-kubectl.md)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://ocgroups.dev/cncf/group/2majk4r)

### 🗺️ Flujo de Trabajo de Helm (☕ Kit de Franquicia KubeCafé)

![⚓ Semana 06 • Empaquetado y Despliegues con Helm](__static__/unit-70-diagrama.svg)

## 🚀 Paso 0: Clonar o Actualizar el Repositorio
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
git pull origin main
```
