---
kind: unit

title: "🔄 Semana 02 • Lab 4: Barista IA — Microservicio de Inferencia Escalable"

name: modulo-02-lab-04-barista-ia

createdAt: 2026-11-15
updatedAt: 2026-12-25
challenges:
  kubernetes-signal-container: {}
---

# 🤖 Laboratorio 4: Barista IA — Inferencia Escalable

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.kubernetes-signal-container
---
::

---

### 🗺️ Diagrama Visual

![🔄 Semana 02 • Lab 4: Barista IA — Microservicio de Inferencia Escalable](__static__/unit-34-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-02-deployments/1.ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-02-deployments/1.ejemplos)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://ocgroups.dev/cncf/group/2majk4r)

---

## 🎯 Objetivo del Laboratorio

Desplegar un microservicio de recomendación de café con IA (`barista-ia`) que devuelve respuestas JSON con latencia e identificador del Pod que atendió la petición, probarlo mediante `kubectl port-forward` y escalarlo horizontalmente.

---

## 📄 Manifiesto: `05-deployment-ia-inferencia.yaml`

Ubicación en el repositorio:  
📂 `semana-02-deployments/1.ejemplos/05-deployment-ia-inferencia.yaml`

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: barista-ia
  labels:
    app: barista-ia
    servicio: inferencia
spec:
  replicas: 2
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: barista-ia
  template:
    metadata:
      labels:
        app: barista-ia
        servicio: inferencia
        version: "v1.0"
    spec:
      containers:
        - name: api-ia
          image: python:3.12-alpine
          command: ["sh", "-c"]
          args:
            - |
              python -c '
              import http.server, socketserver, json, time, os, random
              RECOMMENDATIONS = [
                  "Te recomiendo un Espresso doble con granos de origen Huila (tueste medio).",
                  "Para esta tarde va perfecto un Cold Brew con notas cítricas y panela.",
                  "Prueba un Cappuccino con leche texturizada a 65°C y café de Jericó.",
                  "Nuestra recomendación de hoy: Filtrado V60 con café Geisha de Fredonia."
              ]
              class AIHandler(http.server.SimpleHTTPRequestHandler):
                  def do_GET(self):
                      self.send_response(200)
                      self.send_header("Content-type", "application/json; charset=utf-8")
                      self.end_headers()
                      response = {
                          "modelo": "KubeCafe-Barista-AI-v1",
                          "pod": os.environ.get("HOSTNAME", "desconocido"),
                          "recomendacion": random.choice(RECOMMENDATIONS),
                          "latencia_inferencia_ms": round(random.uniform(12.5, 35.8), 2),
                          "timestamp": time.time()
                      }
                      self.wfile.write(json.dumps(response, ensure_ascii=False).encode("utf-8") + b"\n")
              with socketserver.TCPServer(("", 8080), AIHandler) as httpd:
                  print("Barista IA escuchando en el puerto 8080...")
                  httpd.serve_forever()
              '
          ports:
            - containerPort: 8080
              name: http-ia
          resources:
            requests:
              cpu: "60m"
              memory: "64Mi"
            limits:
              cpu: "250m"
              memory: "128Mi"
          readinessProbe:
            httpGet:
              path: /
              port: 8080
            initialDelaySeconds: 2
            periodSeconds: 4
```

---

## 🛠️ Paso a Paso en Terminal

### Paso 1: Desplegar el Barista IA
**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
kubectl apply -f $PWD/semana-02-deployments/1.ejemplos/05-deployment-ia-inferencia.yaml
kubectl rollout status deployment/barista-ia
```

### Paso 2: Abrir túnel y probar recomendaciones JSON
```bash
# En una terminal abre el port-forward
kubectl port-forward deployment/barista-ia 8080:8080
```

En otra terminal (o en tu navegador):
```bash
curl http://localhost:8080/
```

Respuesta esperada:
```json
{
  "modelo": "KubeCafe-Barista-AI-v1",
  "pod": "barista-ia-5f8cb47d9f-x9j2",
  "recomendacion": "Te recomiendo un Espresso doble con granos de origen Huila (tueste medio).",
  "latencia_inferencia_ms": 18.4,
  "timestamp": 1793836800.0
}
```

### Paso 3: Escalar horizontalmente para alta demanda
```bash
kubectl scale deployment barista-ia --replicas=5
kubectl get pods -l app=barista-ia
```

---

## 🧹 Limpieza de todos los laboratorios de la Semana 02
```bash
kubectl delete -f $PWD/semana-02-deployments/1.ejemplos/
```
