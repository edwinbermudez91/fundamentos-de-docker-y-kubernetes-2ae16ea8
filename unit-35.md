---
kind: unit

title: "🔄 Semana 02 • Retos: Los 4 Retos Rotos de Deployments (+40 XP)"

name: modulo-02-retos-rotos

createdAt: 2026-11-15
updatedAt: 2026-11-19
challenges:
  kubernetes-pull-private-image: {}
---

# 💥 Los 4 Retos Rotos de la Semana 02

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.kubernetes-pull-private-image
---
::

---

### 🗺️ Diagrama Visual

![🔄 Semana 02 • Retos: Los 4 Retos Rotos de Deployments (+40 XP)](__static__/unit-35-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-02-deployments/2.reto-roto](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-02-deployments/2.reto-roto)
* **Guía de Contribución:** [CONTRIBUTING.md](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/CONTRIBUTING.md)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://ocgroups.dev/cncf/group/2majk4r)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

En este módulo te enfrentarás a **4 incidentes reales de Deployments en Kubernetes**. Cada archivo contiene fallos a propósito para que entrenes tus habilidades de diagnóstico y acumules **+40 XP** en el ranking oficial.

| # | Archivo del Reto | Nivel | Error / Síntoma Principal | XP |
| :-: | :--- | :---: | :--- | :---: |
| **01** | [`01-deployment-selector-roto.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-02-deployments/2.reto-roto/01-deployment-selector-roto.yaml) | 🟢 Principiante | `matchLabels` no coincide con `template.metadata.labels`. | **+10 XP** |
| **02** | [`02-deployment-imagen-caida-rollback.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-02-deployments/2.reto-roto/02-deployment-imagen-caida-rollback.yaml) | 🟡 Intermedio | Imagen inexistente que causa `ImagePullBackOff` y bloquea el rollout (`0/3 READY`). | **+10 XP** |
| **03** | [`03-deployment-estrategia-invalida.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-02-deployments/2.reto-roto/03-deployment-estrategia-invalida.yaml) | 🟡 Intermedio | Typo en el valor de la estrategia y parámetros fuera del bloque `rollingUpdate`. | **+10 XP** |
| **04** | [`04-deployment-yaml-identacion.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-02-deployments/2.reto-roto/04-deployment-yaml-identacion.yaml) | 🔴 Ninja | `apiVersion` obsoleto (`v1`) e indentación rota en el bloque `template.spec`. | **+10 XP** |

---

## 🧪 Comandos para probar y diagnosticar los 4 Retos Rotos

```bash
# Reto 01: Selector Roto
kubectl apply -f $PWD/semana-02-deployments/2.reto-roto/01-deployment-selector-roto.yaml

# Reto 02: Imagen Caída / ImagePullBackOff
kubectl apply -f $PWD/semana-02-deployments/2.reto-roto/02-deployment-imagen-caida-rollback.yaml
kubectl get deployments,replicasets,pods
kubectl describe deployment <nombre-del-deployment>

# Reto 03: Estrategia Inválida
kubectl apply -f $PWD/semana-02-deployments/2.reto-roto/03-deployment-estrategia-invalida.yaml

# Reto 04: Error de Indentación YAML y apiVersion
kubectl apply -f $PWD/semana-02-deployments/2.reto-roto/04-deployment-yaml-identacion.yaml
```

### Herramientas clave de diagnóstico:
* `kubectl get deployments,replicasets,pods`
* `kubectl describe deployment <nombre>` *(revisa los `Events` y `Conditions`)*
* `kubectl rollout status deployment <nombre>`
* `kubectl explain deployment.spec.strategy --recursive`

---

## 🏆 ¿Cómo entregar tus soluciones y ganar +40 XP?

1. **Copia los 4 archivos a tu carpeta personal** dentro de tu fork del repositorio:
   ```bash
   mkdir -p aportes-comunidad/soluciones-retos/<tu-usuario-github>/semana-02
   cp $PWD/semana-02-deployments/2.reto-roto/*.yaml aportes-comunidad/soluciones-retos/<tu-usuario-github>/semana-02/
   ```
2. **Corrige cada archivo** dentro de `aportes-comunidad/soluciones-retos/<tu-usuario-github>/semana-02/` manteniendo los nombres exactos y agregando comentarios `#` explicando cuál era el error y cómo lo solucionaste.
3. **Valida que todos apliquen limpio** en tu clúster local antes de subirlos:
   ```bash
   kubectl apply -f aportes-comunidad/soluciones-retos/<tu-usuario-github>/semana-02/
   kubectl get deployments
   ./scripts/verificar-reto.sh <tu-usuario-github> semana-02
   ```
4. **Envía tu Pull Request** a la rama `main` de [Fundamentos-Kubernetes](https://github.com/edwinbermudez91/Fundamentos-Kubernetes).  
   Al aprobarse, el sistema evaluará tus manifiestos, sumará **+40 XP** en [`ASISTENTES.md`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/ASISTENTES.md) y actualizará automáticamente tu **Portafolio Profesional** y tu **Tarjeta PNG para LinkedIn**.
