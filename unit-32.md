---
kind: unit

title: "🔄 Semana 02 • Lab 2: Rolling Update Cero Caídas y Rollback en 3 Segundos"

name: modulo-02-lab-02-rolling-update-rollback

createdAt: 2026-11-15
updatedAt: 2026-12-25
playgrounds:
  k3s: {}
---

# 🔄 Laboratorio 2: Rolling Update Cero Caídas y Rollback

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.docker-101-connect-multi-container-app
---
::

---

### 🗺️ Diagrama Visual

![🔄 Semana 02 • Lab 2: Rolling Update Cero Caídas y Rollback en 3 Segundos](__static__/unit-32-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-02-deployments/1.ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-02-deployments/1.ejemplos)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://ocgroups.dev/cncf/group/2majk4r)

---

## 🎯 Objetivo del Laboratorio

Desplegar una API de pedidos con estrategia `RollingUpdate` (`maxSurge: 1`, `maxUnavailable: 0`) y `readinessProbe`, actualizarla en caliente de `v1.0` a `v2.0` sin interrumpir el servicio, provocar un fallo intencional (`ImagePullBackOff`) y revertirlo en segundos con `kubectl rollout undo`.

---

## 📄 Manifiesto: `02-rolling-update-cero-caidas.yaml`

Ubicación en el repositorio:  
📂 `semana-02-deployments/1.ejemplos/02-rolling-update-cero-caidas.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-pedidos-rolling
  labels:
    app: api-pedidos
spec:
  replicas: 4
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1        # Máximo de Pods extra permitidos durante el cambio (5 Pods temporalmente)
      maxUnavailable: 0  # 0 Pods apagados; garantiza 100% de disponibilidad continua
  selector:
    matchLabels:
      app: api-pedidos
  template:
    metadata:
      labels:
        app: api-pedidos
        version: "v1.0"
    spec:
      containers:
        - name: api
          image: python:3.12-alpine
          env:
            - name: VERSION
              value: "v1.0"
          command: ["sh", "-c"]
          args:
            - |
              python -c '
              import http.server, socketserver, os
              class Handler(http.server.SimpleHTTPRequestHandler):
                  def do_GET(self):
                      version = os.environ.get("VERSION", "v1.0")
                      self.send_response(200)
                      self.send_header("Content-type", "application/json")
                      self.end_headers()
                      body = f"{{\"mensaje\":\"KubeCafe API {version} - Origen Huila\",\"estado\":\"sirviendo\"}}\n"
                      self.wfile.write(body.encode("utf-8"))
              with socketserver.TCPServer(("", 8080), Handler) as httpd:
                  httpd.serve_forever()
              '
          ports:
            - containerPort: 8080
              name: api-port
          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 2
            periodSeconds: 3
          resources:
            requests:
              cpu: "50m"
              memory: "64Mi"
            limits:
              cpu: "150m"
              memory: "128Mi"
```

---

## 🛠️ Paso a Paso en Terminal

### Paso 1: Desplegar la versión `v1.0`
**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
kubectl apply -f $PWD/semana-02-deployments/1.ejemplos/02-rolling-update-cero-caidas.yaml

# Monitorear estado en vivo hasta que los 4 Pods estén listos
kubectl rollout status deployment/api-pedidos-rolling
```

### Paso 2: Actualizar a `v2.0` en caliente (Zero Downtime)
```bash
# Cambiar la variable VERSION en el Deployment
kubectl set env deployment/api-pedidos-rolling VERSION=v2.0

# Observar cómo Kubernetes reemplaza los Pods uno a uno sin apagar el servicio
kubectl rollout status deployment/api-pedidos-rolling

# Consultar el historial de revisiones
kubectl rollout history deployment/api-pedidos-rolling
```

> 💡 **¿Por qué no hubo caída?**  
> Gracias a `maxUnavailable: 0` y al `readinessProbe`, Kubernetes **primero** espera a que el nuevo Pod `v2.0` responda HTTP `200` en `:8080` antes de apagar uno de los Pods `v1.0`.

---

## 🚨 Paso 3: Botón de Pánico (*Rollback* en 3 Segundos)

Simulemos un despliegue roto usando una imagen que no existe:
```bash
# Provocar fallo intencional
kubectl set image deployment/api-pedidos-rolling api=python:version-fantasma-999

# Observar cómo el rollout se bloquea pero los 4 Pods viejos siguen vivos (cero caídas)
kubectl rollout status deployment/api-pedidos-rolling --timeout=15s
kubectl get pods -l app=api-pedidos
```

Verás que el nuevo Pod queda en `ImagePullBackOff` / `ErrImagePull`, mientras tus **4 Pods anteriores siguen sirviendo tráfico**.

Ahora ejecuta el **Rollback** inmediato a la última revisión estable:
```bash
kubectl rollout undo deployment/api-pedidos-rolling
kubectl rollout status deployment/api-pedidos-rolling
```

---

## 🧹 Limpieza rápida del Lab 2
```bash
kubectl delete -f $PWD/semana-02-deployments/1.ejemplos/02-rolling-update-cero-caidas.yaml
```
