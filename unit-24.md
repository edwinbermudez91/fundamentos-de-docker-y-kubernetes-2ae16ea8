---
kind: unit

title: "🌱 Semana 01 • Lab 3: Recursos (Requests/Limits) y Variables de Entorno"

name: modulo-01-lab-03-recursos-env

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  start-pod-with-limited-resources: {}
---

# 🧪 Laboratorio 3: Recursos (Requests/Limits) y Variables de Entorno

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.start-pod-with-limited-resources
---
::

---

### 🗺️ Diagrama Visual

![🌱 Semana 01 • Lab 3: Recursos (Requests/Limits) y Variables de Entorno](__static__/unit-24-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-01-arquitectura/1.ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura/1.ejemplos)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

Aprende a proteger la estabilidad de tu clúster mediante **`requests` y `limits` de CPU y Memoria RAM**, y a inyectar metadatos del clúster directamente en tu aplicación mediante la **Downward API**.

El archivo de este laboratorio se encuentra en:  
📂 `semana-01-arquitectura/1.ejemplos/03-pod-con-recursos-y-env.yaml`

---

## ☕ En KubeCafé: El Dosificador de Agua y Granos

* **`requests` (Garantía mínima):** Es la cantidad mínima de agua (**RAM**) y cafeteras (**CPU**) que el barista reserva en la mesa antes de preparar la taza. Si la mesa no tiene eso disponible, el **Scheduler** busca otra mesa.
* **`limits` (Techo máximo):** Si la taza se desborda y sobrepasa el límite de memoria, Kubernetes la cancela de inmediato (**`OOMKilled`**) para evitar que apague las demás tazas de la mesa.

---

## 📄 1. Manifiesto YAML (`03-pod-con-recursos-y-env.yaml`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-recursos-y-variables
  labels:
    comunidad: cloud-native-medellin
    semana: "1"
    tipo: produccion-ready
spec:
  containers:
    - name: app-demo
      image: busybox:1.36
      command: ["/bin/sh", "-c"]
      args:
        - |
          echo "=== Contenedor con variables y límites configurados ==="
          echo "Entorno: $ENTORNO_APP"
          echo "Mensaje: $MENSAJE_BIENVENIDA"
          echo "Nombre del Pod (Downward API): $MI_POD_NOMBRE"
          echo "IP del Pod: $MI_POD_IP"
          while true; do
            echo "[$(date)] Pod '$MI_POD_NOMBRE' operando normalmente con memoria y CPU limitadas..."
            sleep 15
          done
      env:
        # Variables con valores literales directos
        - name: ENTORNO_APP
          value: "laboratorio-medellin"
        - name: MENSAJE_BIENVENIDA
          value: "Bienvenidos a Fundamentos de Kubernetes"
        # Variables obtenidas dinámicamente de metadatos de Kubernetes (Downward API)
        - name: MI_POD_NOMBRE
          valueFrom:
            fieldRef:
              fieldPath: metadata.name
        - name: MI_POD_IP
          valueFrom:
            fieldRef:
              fieldPath: status.podIP
      resources:
        # Requests: recursos mínimos garantizados que el scheduler busca en el nodo
        requests:
          memory: "64Mi"
          cpu: "50m"
        # Limits: techo máximo de consumo (evita que un proceso sature el nodo)
        limits:
          memory: "128Mi"
          cpu: "200m"
```

---

## 🚀 2. Despliegue y Comprobación

### A. Aplicar el Pod:
**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
kubectl apply -f $PWD/semana-01-arquitectura/1.ejemplos/03-pod-con-recursos-y-env.yaml
```

### B. Verificar que el Pod esté en ejecución:
```bash
kubectl get pod pod-recursos-y-variables
```

### C. Comprobar que las variables de entorno y Downward API se inyectaron:
```bash
# Opción 1: Ver los logs del script que imprime variables periódicamente:
kubectl logs pod-recursos-y-variables -f

# Opción 2: Consultar las variables de entorno dentro del contenedor:
kubectl exec pod-recursos-y-variables -- env | grep -E "ENTORNO|MENSAJE|MI_POD"
```
Verás valores reales como:
```text
ENTORNO_APP=laboratorio-medellin
MENSAJE_BIENVENIDA=Bienvenidos a Fundamentos de Kubernetes
MI_POD_NOMBRE=pod-recursos-y-variables
MI_POD_IP=10.244.0.7
```

### D. Inspeccionar los límites de recursos:
```bash
kubectl describe pod pod-recursos-y-variables | grep -A 8 "Limits:"
```

### E. Limpieza:
```bash
kubectl delete -f $PWD/semana-01-arquitectura/1.ejemplos/03-pod-con-recursos-y-env.yaml
```

