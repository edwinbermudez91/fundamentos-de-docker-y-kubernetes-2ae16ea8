---
kind: unit

title: "🌱 Semana 01 • Lab 4: InitContainers y Sondas de Salud (Liveness/Readiness)"

name: modulo-01-lab-04-init-healthchecks

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  kubernetes-pod-with-faulty-init-sequence: {}
---

# 🧪 Laboratorio 4: InitContainers y Sondas de Salud (Liveness/Readiness)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.kubernetes-pod-with-faulty-init-sequence
---
::

---

### 🗺️ Diagrama Visual

![🌱 Semana 01 • Lab 4: InitContainers y Sondas de Salud (Liveness/Readiness)](__static__/unit-25-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-01-arquitectura/1.ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura/1.ejemplos)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

En este laboratorio dominarás dos conceptos fundamentales para la resiliencia en Kubernetes:
1. **`initContainers`:** Contenedores de inicialización que se ejecutan **de forma secuencial y bloqueante** antes de que arranque la aplicación principal.
2. **Sondas de Salud (`Probes`):** Mecanismos para que Kubernetes sepa si la aplicación está lista para recibir tráfico (`readinessProbe`) y si continúa viva (`livenessProbe`).

Los archivos de este laboratorio se encuentran en:  
📂 `semana-01-arquitectura/1.ejemplos/04-pod-con-init-container.yaml`  
📂 `semana-01-arquitectura/1.ejemplos/05-pod-con-health-checks.yaml`

---

## ☕ En KubeCafé: Limpiar la Máquina y el Termómetro de Entrega

* **`initContainer`:** Es la tarea previa obligatoria del barista: lavar el portafiltro y calentar el agua antes de colar la primera taza. Si el agua no calienta, no se sirve café.
* **`readinessProbe` (¿Está lista la taza?):** El mesero (`Service`) no lleva la bandeja a la mesa del cliente hasta que el café haya terminado de filtrarse (`200 OK`).
* **`livenessProbe` (¿Sigue caliente el café?):** Si el café se enfría o se daña, el supervisor retira la taza y ordena preparar una nueva automáticamente.

---

## 📄 1. Manifiesto con `initContainers` (`04-pod-con-init-container.yaml`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-con-init-container
  labels:
    comunidad: cloud-native-medellin
    semana: "1"
    patron: init-container
spec:
  volumes:
    - name: datos-inicio
      emptyDir: {}

  # 🧼 CONTENEDOR DE INICIALIZACIÓN: Se ejecuta primero y debe terminar con éxito (exit 0)
  initContainers:
    - name: inicializador
      image: busybox:1.36
      command: ["/bin/sh", "-c"]
      args:
        - |
          echo "[InitContainer] Preparando archivos y verificando dependencias..."
          sleep 4
          cat <<EOF > /trabajo/index.html
          <!DOCTYPE html>
          <html>
          <body style="font-family: sans-serif; background: #042f2e; color: #ccfbf1; padding: 2rem;">
            <h2>✅ Inicialización Exitosa</h2>
            <p>Este archivo fue generado por el <strong>initContainer</strong> antes de que Nginx iniciara.</p>
          </body>
          </html>
          EOF
          echo "[InitContainer] Finalizado con éxito."
      volumeMounts:
        - name: datos-inicio
          mountPath: /trabajo

  # ☕ CONTENEDOR PRINCIPAL: Solo arranca cuando el initContainer finaliza
  containers:
    - name: servidor-web
      image: nginx:alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: datos-inicio
          mountPath: /usr/share/nginx/html
```

### Probar el `initContainer`:
**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
# 1. Aplicar el manifiesto y vigilar la transición en tiempo real:
kubectl apply -f $PWD/semana-01-arquitectura/1.ejemplos/04-pod-con-init-container.yaml && kubectl get pod pod-con-init-container -w

# Observa la columna STATUS mientras arranca:
# Verás primero 'Init:0/1' (dura 4s) y luego pasará a 'PodInitializing' y finalmente 'Running'.

# 2. Ver los logs del initContainer que ya finalizó:
kubectl logs pod-con-init-container -c inicializador

# 3. Comprobar que Nginx sirve la página generada por el initContainer:
kubectl port-forward pod/pod-con-init-container 8080:80
# Abre http://localhost:8080 o ejecuta: curl http://localhost:8080
```

---

## 📄 2. Manifiesto con Sondas de Salud (`05-pod-con-health-checks.yaml`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-con-health-checks
  labels:
    comunidad: cloud-native-medellin
    semana: "1"
    tipo: resiliencia
spec:
  containers:
    - name: servidor-saludable
      image: nginx:alpine
      ports:
        - containerPort: 80
      # 🌡️ READINESS PROBE: ¿Está listo para recibir tráfico?
      readinessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 3
        periodSeconds: 5
      # 🌡️ LIVENESS PROBE: ¿Sigue viva la aplicación?
      livenessProbe:
        httpGet:
          path: /
          port: 80
        initialDelaySeconds: 5
        periodSeconds: 10
```

### Probar las sondas y simular Auto-Recuperación (Self-Healing):
```bash
# 1. Aplicar y observar el retardo inicial (initialDelaySeconds: 3):
kubectl apply -f $PWD/semana-01-arquitectura/1.ejemplos/05-pod-con-health-checks.yaml && kubectl get pod pod-con-health-checks -w
# Verás 0/1 durante 3 segundos y luego cambiará a 1/1 Running.

# 2. Inspeccionar la configuración de las sondas:
kubectl describe pod pod-con-health-checks | grep -E "Liveness|Readiness" -A 3

# 3. 🧪 Experimento de autorreparación: romper el archivo para forzar falla de sondas:
# En otra terminal renombra el index:
kubectl exec pod-con-health-checks -- mv /usr/share/nginx/html/index.html /usr/share/nginx/html/index.bak

# Observa cómo readinessProbe falla (pasa a 0/1 NotReady) y luego livenessProbe
# reinicia automáticamente el contenedor (la columna RESTARTS pasará a 1).
```

### Limpieza:
```bash
kubectl delete -f $PWD/semana-01-arquitectura/1.ejemplos/04-pod-con-init-container.yaml
kubectl delete -f $PWD/semana-01-arquitectura/1.ejemplos/05-pod-con-health-checks.yaml
```

