---
kind: unit

title: "🔄 Semana 02 • Lab 3: Estrategia Recreate y Estándar de Producción"

name: modulo-02-lab-03-recreate-produccion

createdAt: 2026-11-15
updatedAt: 2026-12-25
challenges:
  edit-file-in-running-non-root-kubernetes-pod: {}
---

# 🛡️ Laboratorio 3: Estrategia `Recreate` y Estándar de Producción

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.edit-file-in-running-non-root-kubernetes-pod
---
::

---

### 🗺️ Diagrama Visual

![🔄 Semana 02 • Lab 3: Estrategia Recreate y Estándar de Producción](__static__/unit-33-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-02-deployments/1.ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-02-deployments/1.ejemplos)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://ocgroups.dev/cncf/group/2majk4r)

---

## 🎯 Objetivo del Laboratorio

1. Comprender cuándo y cómo usar la estrategia **`Recreate`** (apagado total previo).
2. Desplegar un **estándar profesional de producción** con usuario sin privilegios (`runAsNonRoot`), `requests`/`limits`, `livenessProbe`, `readinessProbe` y `revisionHistoryLimit`.

---

## 🧹 Parte 1: Estrategia `Recreate` (`03-estrategia-recreate.yaml`)

Ideal cuando dos versiones **no pueden coexistir** (por ejemplo, migraciones de base de datos o volúmenes exclusivos `ReadWriteOnce`). En KubeCafé equivale a cerrar temporalmente el salón para cambiar toda la tubería.

Ubicación: 📂 `semana-02-deployments/1.ejemplos/03-estrategia-recreate.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: batch-procesador-recreate
  labels:
    app: batch-procesador
spec:
  replicas: 2
  strategy:
    type: Recreate # Apaga la versión anterior al 100% antes de encender la nueva
  selector:
    matchLabels:
      app: batch-procesador
  template:
    metadata:
      labels:
        app: batch-procesador
        version: "v1.0"
    spec:
      containers:
        - name: worker
          image: busybox:latest
          command: ["sh", "-c", "echo 'Procesando pedidos v1.0...' && sleep 3600"]
          resources:
            requests:
              cpu: "30m"
              memory: "32Mi"
            limits:
              cpu: "100m"
              memory: "64Mi"
```

### Pruébalo en vivo:
**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
kubectl apply -f $PWD/semana-02-deployments/1.ejemplos/03-estrategia-recreate.yaml
kubectl get pods -l app=batch-procesador

# Actualiza la imagen y observa cómo terminan primero las 2 réplicas antes de nacer las nuevas
kubectl set image deployment/batch-procesador-recreate worker=busybox:1.36
kubectl get pods -l app=batch-procesador -w
```

---

## 🛡️ Parte 2: Estándar de Producción (`04-deployment-con-recursos-y-probes.yaml`)

Este manifiesto (`portal-clientes-prod`) combina **seguridad rootless (UID `10001`)**, límites de CPU/RAM, variables de entorno y sondas HTTP (`livenessProbe` y `readinessProbe`).

Ubicación: 📂 `semana-02-deployments/1.ejemplos/04-deployment-con-recursos-y-probes.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: portal-clientes-prod
  labels:
    app: portal-clientes
    tier: frontend
    version: "v1.0"
spec:
  replicas: 3
  revisionHistoryLimit: 10
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: portal-clientes
      tier: frontend
  template:
    metadata:
      labels:
        app: portal-clientes
        tier: frontend
        version: "v1.0"
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 10001
        runAsGroup: 10001
      containers:
        - name: web
          image: nginxinc/nginx-unprivileged:alpine
          ports:
            - containerPort: 8080
              name: http
          env:
            - name: ENTORNO
              value: "produccion"
            - name: SUCURSAL
              value: "KubeCafe-Medellin-Poblado"
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "250m"
              memory: "128Mi"
          livenessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 5
            periodSeconds: 10
            timeoutSeconds: 2
            failureThreshold: 3
          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 3
            periodSeconds: 5
            timeoutSeconds: 2
            successThreshold: 1
            failureThreshold: 2
```

### Despliega y verifica seguridad + tráfico:
```bash
kubectl apply -f $PWD/semana-02-deployments/1.ejemplos/04-deployment-con-recursos-y-probes.yaml
kubectl get pods -l app=portal-clientes

# Comprobar que el contenedor NO corre como root (uid=10001)
kubectl exec deployment/portal-clientes-prod -- id

# Abrir túnel local hacia el puerto 8080 del portal
kubectl port-forward deployment/portal-clientes-prod 8080:8080
```
Abre `http://localhost:8080` en tu navegador (o usa `curl http://localhost:8080`) para confirmar que Nginx unprivileged responde correctamente.

---

## 🧹 Limpieza rápida del Lab 3
```bash
kubectl delete -f $PWD/semana-02-deployments/1.ejemplos/03-estrategia-recreate.yaml
kubectl delete -f $PWD/semana-02-deployments/1.ejemplos/04-deployment-con-recursos-y-probes.yaml
```
