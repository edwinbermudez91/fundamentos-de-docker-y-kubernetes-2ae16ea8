---
kind: unit

title: "⚓ Semana 06 • Labs 1 y 2: Repositorios Públicos y kubecafe-chart"

name: modulo-06-lab-01-02-charts-anatomia

createdAt: 2026-11-25
updatedAt: 2026-12-25
playgrounds:
  k3s: {}
---

# 📦 Labs 1 y 2: Repositorios Públicos y Anatomía de un Chart

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes con Helm)
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama Visual

![⚓ Semana 06 • Labs 1 y 2: Repositorios Públicos y kubecafe-chart](__static__/unit-71-diagrama.svg)


## 📦 Lab 1: Repositorios y Charts Públicos
```bash
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update
helm search repo bitnami/nginx
helm show values bitnami/nginx | head -n 30
helm install demo-nginx bitnami/nginx --dry-run --debug | head -n 40
```
> 💡 **Respuesta esperada:** verás el árbol de valores por defecto y los manifiestos renderizados sin haberse aplicado todavía al clúster (`--dry-run`).

---

## 🏗️ Lab 2: Anatomía de `kubecafe-chart/` y `helm create`
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
ls -R semana-06-helm/1.ejemplos/kubecafe-chart
# (Opcional) Crear un esqueleto de práctica en /tmp:
helm create /tmp/mi-primer-chart
```
- **`Chart.yaml`**: metadatos y versión SemVer (`version: 0.1.0`).
- **`values.yaml`**: valores por defecto (réplicas, imagen, puerto, recursos).
- **`templates/`**: plantillas Go (`{{ .Values.replicaCount }}`), `NOTES.txt` y `tests/`.

---

### 🧹 Limpieza de los Ejemplos
```bash
rm -rf /tmp/mi-primer-chart
```

> 📖 **Guía extendida con salidas completas:** [semana-06-helm/1.ejemplos/README.md](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-06-helm/1.ejemplos/README.md)
