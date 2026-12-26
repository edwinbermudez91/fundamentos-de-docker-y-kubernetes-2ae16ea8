---
kind: unit

title: "💾 Semana 04 • Conceptos: ConfigMaps, Secrets y Volúmenes (PV/PVC)"

name: modulo-04-conceptos-almacenamiento

createdAt: 2026-10-23
updatedAt: 2026-12-25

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

En KubeCafé, la receta y los precios del menú (`ConfigMap`) no vienen impresos dentro de la cafetera; las llaves de la caja fuerte (`Secret`) se guardan aparte, y las ventas del día se almacenan en una bodega externa (`PersistentVolume`) o en una base de datos con identidad estable (`StatefulSet` + `Headless Service`) para sobrevivir aunque se reinicien los Pods.

* **Diapositivas (PDF):** [4.KubeCafe-Configuracion-y-Almacenamiento.pdf](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/diapositivas/4.KubeCafe-Configuracion-y-Almacenamiento.pdf)
* **Documentación Oficial:** [ConfigMaps](https://kubernetes.io/es/docs/concepts/configuration/configmap/) • [Secrets](https://kubernetes.io/es/docs/concepts/configuration/secret/) • [PV/PVC](https://kubernetes.io/es/docs/concepts/storage/persistent-volumes/) • [StorageClasses](https://kubernetes.io/es/docs/concepts/storage/storage-classes/) • [Rancher `local-path-provisioner`](https://github.com/rancher/local-path-provisioner) • [StatefulSets](https://kubernetes.io/es/docs/concepts/workloads/controllers/statefulset/) • [Headless Services](https://kubernetes.io/es/docs/concepts/services-networking/service/#headless-services)

### 🗺️ Diagrama de Componentes

![💾 Semana 04 • Conceptos: ConfigMaps, Secrets y Volúmenes (PV/PVC)](__static__/unit-50-diagrama.svg)

## 📦 Paso 0: Clonar / Actualizar el Repositorio
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
git pull origin main
```
