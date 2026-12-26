---
kind: unit

title: "🔄 Semana 02 • Conceptos: Deployments, ReplicaSets y Autorreparación"

name: modulo-02-deployments-replicas

createdAt: 2026-10-23
updatedAt: 2026-12-25
tutorials:
  kubernetes-vs-virtual-machines: {}
---

# 🔄 Semana 02: Despliegues sin Caídas y Autorreparación

### 📖 Lectura / Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Revisa este tutorial oficial en iximiuz Labs para marcar esta sección en verde:

::card
---
:content: tutorials.kubernetes-vs-virtual-machines
---
::

---
### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Módulo:** [Fundamentos-Kubernetes / semana-02-deployments](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-02-deployments)
* **Diapositivas (PDF):** [2.KubeCafe-De-un-Pod-al-Deployment.pdf](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/diapositivas/2.KubeCafe-De-un-Pod-al-Deployment.pdf)
* **Comunidad Oficial CNCF:** [Cloud Native Medellín en CNCF Community Groups](https://ocgroups.dev/cncf/group/2majk4r)
* **Documentación Oficial:** [Deployments en Kubernetes](https://kubernetes.io/es/docs/concepts/workloads/controllers/deployment/) • [ReplicaSets](https://kubernetes.io/es/docs/concepts/workloads/controllers/replicaset/) • [Rollouts Cheat Sheet](https://kubernetes.io/es/docs/reference/kubectl/cheatsheet/#scaling-resources)
* **Canal de Grabaciones:** [YouTube @CloudNativeColombia](https://www.youtube.com/@CloudNativeColombia)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

> *"En KubeCafé, si a un barista se le cae una jarra o se enferma a mitad del turno, no cerramos la tienda: hay un supervisor vigilando en todo momento que siempre haya exactamente tres baristas en la barra sirviendo café."*

---

## 🎯 Objetivos de Aprendizaje

Al finalizar este módulo serás capaz de:
1. **Comprender la diferencia crucial entre un Pod y un Deployment**, y por qué nunca debes desplegar Pods aislados en producción.
2. **Entender el rol del ReplicaSet** como el mecanismo de reconciliación que garantiza el estado deseado (*Desired State vs. Actual State*).
3. **Comprobar la autorreparación (*Self-Healing*) en vivo**: eliminar Pods manualmente y ver cómo el controlador los recrea en milisegundos.
4. **Dominar las estrategias de despliegue**:
   - `RollingUpdate` (*cero tiempo de inactividad* con `maxSurge` y `maxUnavailable`).
   - `Recreate` (*todo o nada*, ideal para migraciones de bases de datos o volúmenes exclusivos `ReadWriteOnce`).
5. **Realizar Rollbacks instantáneos** con `kubectl rollout undo` ante versiones fallidas con `ImagePullBackOff` o errores fatales.
6. **Configurar recursos (Requests/Limits) y Probes (Liveness/Readiness)** para proteger la estabilidad de los nodos.
7. **Resolver los 4 retos rotos de la semana** y acumular **+40 XP** en el marcador de la comunidad.

---

## ☕ La Analogía de KubeCafé: El Supervisor de Turno

En la [Semana 01](./unit-20.md) aprendiste qué es un **Pod**: es el barista individual preparando tu taza de café.  
¿El problema? Si el barista se resbala o se va a almorzar, **nadie atiende a los clientes**.

![🔄 Semana 02 • Conceptos: Deployments, ReplicaSets y Autorreparación](__static__/unit-30-diagrama.svg)

* **Deployment:** Es la orden de contratación y la receta del café. Define: *"Quiero siempre 3 baristas con uniforme v1.0. Si sale el uniforme v2.0, cámbialos uno a uno sin parar la atención"*.
* **ReplicaSet:** Es el supervisor de barra que cuenta cuántos baristas hay trabajando en cada instante. Si hay 2, crea 1. Si hay 4, apaga 1.
* **Pod:** Es el contenedor en ejecución física dentro del nodo.

---

## 🚀 Preparación del Entorno: Clonar el Repositorio

Para ejecutar las prácticas de este módulo con total seguridad, evitar errores de contexto (*context not found*) o rutas relativas incorrectas, **clona el repositorio oficial** en tu terminal y sitúate en la raíz del proyecto:

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

> [!IMPORTANT]
> 📁 **Regla de Oro: Rutas Absolutas con `$PWD`:**  
> A lo largo de toda esta unidad, **todos los comandos utilizan la variable de entorno `$PWD`** (ej. `$PWD/semana-02-deployments/1.ejemplos/...`) para construir la **ruta absoluta** exacta en tu sistema o en la terminal web de iximiuz Labs.  
> Esto garantiza que **puedes ejecutar cualquier comando desde la raíz del repositorio sin necesidad de cambiar de carpeta (`cd`) entre laboratorios**.

---

## 🛠️ Comandos Esenciales para Deployments

| Comando | Descripción |
| :--- | :--- |
| `kubectl get deployments` | Lista los deployments y sus réplicas deseadas/actuales |
| `kubectl describe deployment <nombre>` | Muestra eventos, estrategia, selector y réplicas |
| `kubectl scale deployment <nombre> --replicas=5` | Escala horizontalmente el número de Pods |
| `kubectl rollout status deployment <nombre>` | Monitorea en tiempo real el progreso de actualización |
| `kubectl rollout history deployment <nombre>` | Muestra las revisiones del historial de despliegue |
| `kubectl rollout undo deployment <nombre>` | Vuelve a la versión anterior inmediatamente |
| `kubectl rollout undo deployment <nombre> --to-revision=1` | Vuelve a una revisión específica |
| `kubectl rollout restart deployment <nombre>` | Reinicia todos los Pods en secuencia ordenada |

---

## 🌟 Buenas Prácticas para Producción

1. **Nunca uses `replicas: 1` en producción**: Pierdes la alta disponibilidad durante reinicios de nodos. Usa mínimo 2 o 3.
2. **Define siempre `requests` y `limits`**: Evita que un Pod con fuga de memoria agote el nodo (*OOMKilled* a nivel de sistema).
3. **Configura `readinessProbe` con Rolling Updates**: Si no defines un probe de preparación, Kubernetes asume que el Pod está listo en cuanto el contenedor inicia, enviándole tráfico antes de que la aplicación haya calentado.
4. **No uses la etiqueta `:latest` en producción**: Hace imposible saber qué versión de código corre en cada revisión y dificulta los rollbacks fiables. Usa tags semánticos (ej: `v1.2.3` o hash de commit git).
5. **Alinea siempre `matchLabels` con `template.metadata.labels`**: La inmutabilidad del selector impedirá que apliques cambios si no coinciden.
