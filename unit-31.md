---
kind: unit

title: "🔄 Semana 02 • Lab 1: Primer Deployment, Self-Healing y Escalado en Vivo"

name: modulo-02-lab-01-primer-deployment

createdAt: 2026-11-15
updatedAt: 2026-12-25
challenges:
  edit-file-in-running-kubernetes-pod: {}
---

# 🚀 Laboratorio 1: Tu Primer Deployment, Self-Healing y Escalado

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.edit-file-in-running-kubernetes-pod
---
::

---

### 🗺️ Diagrama Visual

![🔄 Semana 02 • Lab 1: Primer Deployment, Self-Healing y Escalado en Vivo](__static__/unit-31-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-02-deployments/1.ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-02-deployments/1.ejemplos)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://ocgroups.dev/cncf/group/2majk4r)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo el Controlador de Réplicas recrea un Pod eliminado:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

## 🎯 Objetivo del Laboratorio

Desplegar un servicio web con **3 réplicas garantizadas**, observar la jerarquía `Deployment ➔ ReplicaSet ➔ Pods`, comprobar la **autorreparación (*Self-Healing*)** al eliminar un Pod en vivo y practicar **escalado horizontal** (imperativo y declarativo).

---

## 📄 Manifiesto: `01-primer-deployment-replicas.yaml`

Ubicación en el repositorio:  
📂 `semana-02-deployments/1.ejemplos/01-primer-deployment-replicas.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: cafecito-app
  labels:
    app: cafecito
    entorno: produccion
spec:
  replicas: 3
  selector:
    matchLabels:
      app: cafecito
  template:
    metadata:
      labels:
        app: cafecito
        entorno: produccion
    spec:
      containers:
        - name: servidor-web
          image: nginx:alpine
          ports:
            - containerPort: 80
              name: http
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
```

---

## 🛠️ Paso a Paso en Terminal

### Paso 1: Verificar tu clúster y aplicar el Deployment
**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
# Verificar nodos activos
kubectl get nodes

# Aplicar el primer Deployment desde la raíz del repositorio
kubectl apply -f $PWD/semana-02-deployments/1.ejemplos/01-primer-deployment-replicas.yaml
```

### Paso 2: Observar la jerarquía (`Deployment ➔ ReplicaSet ➔ Pods`)
```bash
kubectl get deployments,replicasets,pods -l app=cafecito
```

Verás una salida similar a:
```text
NAME                            READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/cafecito-app    3/3     3            3           20s

NAME                                       DESIRED   CURRENT   READY   AGE
replicaset.apps/cafecito-app-6d8bfd8858    3         3         3       20s

NAME                                READY   STATUS    RESTARTS   AGE
pod/cafecito-app-6d8bfd8858-4k2lp   1/1     Running   0          20s
pod/cafecito-app-6d8bfd8858-9x7zm   1/1     Running   0          20s
pod/cafecito-app-6d8bfd8858-m8p1q   1/1     Running   0          20s
```

### Paso 3: El Experimento de Autorreparación (*Self-Healing*) 🔥
Elige uno de los Pods automáticamente y bórralo a la fuerza:
```bash
# Guarda el nombre del primer Pod
POD_NAME=$(kubectl get pods -l app=cafecito -o jsonpath='{.items[0].metadata.name}')
echo "Borrando pod: $POD_NAME"

# Elimina el Pod manualmente
kubectl delete pod $POD_NAME

# Observa de inmediato: Kubernetes ya creó un reemplazo idéntico
kubectl get pods -l app=cafecito -o wide
```

> 💡 **¿Qué ocurrió?**  
> El **Controlador de Réplicas (`kube-controller-manager`)** detectó en milisegundos que `Actual: 2 != Desired: 3` y ordenó al `kube-scheduler` y `kubelet` crear un nuevo Pod idéntico para cumplir la promesa de 3 réplicas activas.

---

## 📈 Paso 4: Escalado Horizontal en Vivo (Hora Pico en KubeCafé)

¿Llegó la hora pico de la tarde y necesitamos duplicar la capacidad de atención?

### Forma Imperativa (rápida para emergencias):
```bash
kubectl scale deployment cafecito-app --replicas=6
kubectl get pods -l app=cafecito -w
```
*(Presiona `Ctrl + C` para salir del modo watch cuando los 6 Pods estén en `Running`)*.

### Forma Declarativa (buena práctica GitOps en producción):
En `01-primer-deployment-replicas.yaml`, cambia `replicas: 3` a `replicas: 4` y vuelve a aplicar:
```bash
kubectl apply -f $PWD/semana-02-deployments/1.ejemplos/01-primer-deployment-replicas.yaml
kubectl get deployments -l app=cafecito
```

---

## 🧹 Limpieza rápida del Lab 1
```bash
kubectl delete -f $PWD/semana-02-deployments/1.ejemplos/01-primer-deployment-replicas.yaml
```
