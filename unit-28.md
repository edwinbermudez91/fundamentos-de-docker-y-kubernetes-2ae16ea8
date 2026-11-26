---
kind: unit

title: "🌱 Semana 01 • Retos: Los 4 Retos Rotos de Pods y Diagnóstico"

name: modulo-01-retos-rotos

createdAt: 2026-10-23
updatedAt: 2026-11-19
challenges:
  kubernetes-pod-with-sleepy-init-sequence: {}
---

# 💥 Los 4 Retos Rotos de la Semana 01

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.kubernetes-pod-with-sleepy-init-sequence
---
::

---

### 🗺️ Diagrama Visual

![🌱 Semana 01 • Retos: Los 4 Retos Rotos de Pods y Diagnóstico](__static__/unit-28-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-01-arquitectura/2.reto-roto](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura/2.reto-roto)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

En este módulo te enfrentarás a **4 incidentes reales en Kubernetes**. Cada archivo contiene fallos a propósito para que entrenes tus habilidades de diagnóstico con `kubectl get`, `describe` y `logs`:

| # | Archivo del Reto | ¿Qué pasó en ☕ KubeCafé? | Estado / Síntoma |
| :-: | :--- | :--- | :--- |
| **01** | [`01-pod-con-errores.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-01-arquitectura/2.reto-roto/01-pod-con-errores.yaml) | El barista buscó una 📦 **bolsa de café** con etiqueta mal escrita y puerto inválido. | `ImagePullBackOff` / Error de puerto |
| **02** | [`02-pod-crashloop.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-01-arquitectura/2.reto-roto/02-pod-crashloop.yaml) | La ☕ **taza se sirve pero se derrama** al instante porque el comando falla. | `CrashLoopBackOff` |
| **03** | [`03-pod-pendiente-infinito.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-01-arquitectura/2.reto-roto/03-pod-pendiente-infinito.yaml) | La orden del pedido pide **64 cafeteras (CPU)** y ninguna 🪵 mesa tiene capacidad. | `Pending` (`Insufficient cpu`) |
| **04** | [`04-pod-yaml-molesto.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-01-arquitectura/2.reto-roto/04-pod-yaml-molesto.yaml) | El archivo de pedido entregado en 🛎️ **Caja (`apiserver`)** tiene errores de escritura y formato YAML. | Error de validación al hacer `apply` |

---

## 🕵️‍♂️ Diccionario de Diagnóstico Rápido: ¿Qué le duele a mi Pod?

| Estado del Pod | En ☕ KubeCafé | ¿Qué significa técnicamente? | Comando para descubrir el culpable |
| :--- | :--- | :--- | :--- |
| **`Pending`** | 📋 El **Despachador (`scheduler`)** dejó el pedido en sala de espera porque ninguna mesa tiene tanta agua o cafeteras libres. | Ningún Worker Node tiene suficiente RAM/CPU libre o hay una restricción (`taint`/`nodeSelector`). | `kubectl describe pod <nombre>` *(Mira la tabla de `Events` al final)*. |
| **`ImagePullBackOff`** / **`ErrImagePull`** | 👨‍🍳 El **Barista (`kubelet`)** fue a la bodega pero esa 📦 **bolsa de café** no existe o está bajo llave. | La imagen de Docker está mal escrita, el tag no existe o el repositorio es privado. | `kubectl describe pod <nombre>` *(Revisa qué imagen intentó descargar)*. |
| **`CrashLoopBackOff`** | ☕ La **taza se sirve pero se cae al piso** una y otra vez apenas el barista la suelta. | El contenedor arrancó, pero el proceso principal adentro terminó con error o se apagó. | `kubectl logs <nombre>` *(Lee el error que arrojó la aplicación)*. |
| **`Error de validación al hacer apply`** | 🛎️ La **Caja Registradora (`apiserver`)** rechazó la orden porque el formulario YAML está mal escrito o mal indentado. | El archivo YAML tiene un error de sintaxis, indentación o un campo mal escrito. | Usa `kubectl explain pod --recursive` o revisa la línea del error en terminal. |

---

## 🧪 Comandos para probar los 4 Retos Rotos con Rutas Absolutas

```bash
# Reto 01: Pod con Errores de Imagen y Puerto
kubectl apply -f $PWD/semana-01-arquitectura/2.reto-roto/01-pod-con-errores.yaml
kubectl get pods # Observa ImagePullBackOff
kubectl describe pod reto-01-imagen
kubectl delete -f $PWD/semana-01-arquitectura/2.reto-roto/01-pod-con-errores.yaml

# Reto 02: Pod con CrashLoopBackOff
kubectl apply -f $PWD/semana-01-arquitectura/2.reto-roto/02-pod-crashloop.yaml
kubectl get pods # Observa CrashLoopBackOff
kubectl logs reto-02-crash # Observa 'echho: not found'
kubectl delete -f $PWD/semana-01-arquitectura/2.reto-roto/02-pod-crashloop.yaml

# Reto 03: Pod Pendiente Infinito
kubectl apply -f $PWD/semana-01-arquitectura/2.reto-roto/03-pod-pendiente-infinito.yaml
kubectl get pods # Observa Pending perpetuo
kubectl describe pod reto-03-exigente # Observa '0/1 nodes are available: 1 Insufficient cpu, 1 Insufficient memory'
kubectl delete -f $PWD/semana-01-arquitectura/2.reto-roto/03-pod-pendiente-infinito.yaml

# Reto 04: YAML Molesto (Error de validación de sintaxis)
kubectl apply -f $PWD/semana-01-arquitectura/2.reto-roto/04-pod-yaml-molesto.yaml
# Observa error: error: error validating data: ValidationError(Pod.spec.containers[0]): unknown field "imaeg"
```

---

## 🏆 ¿Cómo solucionar los retos y ganar +40 XP en el Ranking?

1. Crea tu solución copiando cada archivo corregido dentro de tu carpeta personal:  
   `aportes-comunidad/soluciones-retos/<tu-usuario>/semana-01/`:
   * `01-pod-con-errores.yaml` (+10 XP)
   * `02-pod-crashloop.yaml` (+10 XP)
   * `03-pod-pendiente-infinito.yaml` (+10 XP)
   * `04-pod-yaml-molesto.yaml` (+10 XP)
2. Cada archivo resuelto que pase la validación estricta de contenido sumará **+10 XP** inmediatamente.
3. Al completar los 4 retos de la Semana 01, valida localmente con `./scripts/verificar-reto.sh <tu-usuario> semana-01` — ¡tu semana contará como **100% Completada** para ascender a **🧭 Timonel** o **⚓ Capitán K8s**!
4. Abre tu **Pull Request** y nuestro bot actualizará la tabla de posiciones en [`ASISTENTES.md`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/ASISTENTES.md).

