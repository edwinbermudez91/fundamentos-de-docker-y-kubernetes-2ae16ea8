---
kind: unit

title: "🌐 Semana 03 • Retos: Los 4 Retos Rotos de Redes y Gateway API (+40 XP)"

name: modulo-03-retos-rotos

createdAt: 2026-11-17
updatedAt: 2026-11-19
playgrounds:
  k3s: {}
---

# 💥 Los 4 Retos Rotos de la Semana 03 (+40 XP)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.access-docker-container-with-no-published-ports
---
::

---

### 🗺️ Diagrama Visual

![🌐 Semana 03 • Retos: Los 4 Retos Rotos de Redes y Gateway API (+40 XP)](__static__/unit-49-diagrama.svg)


Cada archivo en `semana-03-services-gateway/2.reto-roto/` tiene un fallo real de producción. Diagnostícalos, repáralos y sube tus soluciones a `aportes-comunidad/soluciones-retos/<tu-usuario-github>/semana-03/`.

1. **`01-service-selector-roto.yaml`**: El Service tiene `0` EndpointSlices (`spec.selector` vs `labels`).
2. **`02-service-targetport-incorrecto.yaml`**: *Connection refused* (`targetPort` vs `containerPort`).
3. **`03-nodeport-fuera-de-rango.yaml`**: `nodePort` fuera del rango `30000–32767`.
4. **`04-httproute-parentref-roto.yaml`**: `parentRefs` apunta a un `Gateway` inexistente.

> 🧪 **Valida antes de subir tu PR:** ejecuta `./scripts/verificar-reto.sh <tu-usuario> semana-03` en la raíz del repositorio.

## 📔 ¡Suma +10 XP extra con tu Bitácora Semanal!
Registra tu aprendizaje en el **[Formulario de Bitácora Semanal](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=bitacora-semanal.yml)**.
