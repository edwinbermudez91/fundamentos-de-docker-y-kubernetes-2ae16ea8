---
kind: unit

title: "💾 Semana 04 • Conceptos: ConfigMaps, Secrets y Volúmenes (PV/PVC)"

name: modulo-04-conceptos-almacenamiento

createdAt: 2026-10-23
updatedAt: 2026-11-20

challenges:
  kubernetes-pod-image-volume: {}
---

# 💾 Semana 04: Conceptos — Configuración y Datos Persistentes

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.kubernetes-pod-image-volume
---
::

---

En KubeCafé, la receta y los precios del menú (`ConfigMap`) no vienen impresos dentro de la cafetera; las llaves de la caja fuerte (`Secret`) se guardan aparte, y las ventas del día se almacenan en una bodega externa (`PersistentVolume`) para sobrevivir aunque se reinicien los Pods.

### 🗺️ Diagrama de Componentes

![💾 Semana 04 • Conceptos: ConfigMaps, Secrets y Volúmenes (PV/PVC)](__static__/unit-50-diagrama.svg)

## 📦 Paso 0: Clonar / Actualizar el Repositorio
```bash
git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git 2>/dev/null || true
cd Fundamentos-Kubernetes
git pull origin main
```
