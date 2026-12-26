---
kind: unit

title: "🌱 Semana 01 • Lab 6: Observabilidad Sencilla (Prometheus + Logs JSON)"

name: modulo-01-lab-06-observabilidad

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  copy-files-to-from-kubernetes-pod: {}
---

# 📊 Laboratorio 6: Observabilidad Sencilla en Kubernetes

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.copy-files-to-from-kubernetes-pod
---
::

---

### 🗺️ Diagrama Visual

![🌱 Semana 01 • Lab 6: Observabilidad Sencilla (Prometheus + Logs JSON)](__static__/unit-27-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-01-arquitectura/1.ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura/1.ejemplos)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

En este laboratorio aprenderás cómo implementar los **3 pilares de observabilidad** (**Métricas**, **Logs** y **Eventos**) en un entorno local ligero como **Kind**, sin sobrecargar tu computador con plataformas pesadas.

El archivo de este laboratorio se encuentra en:  
📂 `semana-01-arquitectura/1.ejemplos/07-pod-observabilidad-metricas-logs.yaml`

---

## ☕ En KubeCafé: Los 3 Instrumentos de la Cafetería

| Pilar | En ☕ KubeCafé | En nuestro Laboratorio |
| :--- | :--- | :--- |
| **1. Métricas** | 📈 Manómetro de presión y balanza de agua/café | **Metrics Server** (`kubectl top`) + Exportador **Prometheus** (`:9113/metrics`) |
| **2. Logs** | 📢 Comandas cantadas en voz alta en la barra | **`stern`** y `kubectl logs -f` con formato estructurado **JSON** |
| **3. Eventos y Trazabilidad** | 📋 Libro de novedades e incidentes de gerencia | `kubectl get events -w`, **`k9s`** y consola visual **Headlamp** |

```
┌─────────────────────────────────────────────────────────────┐
│ 🍽️📊 Pod: pod-observabilidad-kubecafe                      │
│                                                             │
│   ┌────────────────────────┐      ┌─────────────────────┐   │
│   │ ☕ Contenedor Principal│      │ 📢 Sidecar Logs JSON│   │
│   │   (app-cafetera)       │◄─────┤ (simulador-pedidos) │   │
│   │   Nginx + /stub_status │      │ Petición cada 3 seg │   │
│   └───────────┬────────────┘      └─────────────────────┘   │
│               │ Lee métricas                                │
│               ▼                                             │
│   ┌────────────────────────┐                                │
│   │ 📈 Sidecar Prometheus  │ ──► Expone :9113/metrics       │
│   │ (exportador-metricas)  │                                │
│   └────────────────────────┘                                │
└─────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Paso 1: Activar `Metrics Server` en Kind en 10 Segundos

Para poder usar `kubectl top nodes` y `kubectl top pods`, aplica estos dos comandos:

**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
# 1. Instalar componentes de Metrics Server:
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 2. Habilitar certificados locales de Kind:
kubectl patch deployment metrics-server -n kube-system --type='json' \
  -p='[{"op": "add", "path": "/spec/template/spec/containers/0/args/-", "value": "--kubelet-insecure-tls"}]'
```

Espera unos 20 segundos y prueba:
```bash
# Ver consumo de CPU y RAM de los nodos:
kubectl top nodes

# Ver consumo por Pod y por contenedor individual:
kubectl top pods --containers
```

---

## 📄 2. Manifiesto YAML (`07-pod-observabilidad-metricas-logs.yaml`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-observabilidad-kubecafe
  labels:
    app: kubecafe
    componente: observabilidad
    semana: "1"
spec:
  initContainers:
    - name: configurar-medidor-nginx
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          cat << 'EOF' > /etc/nginx/conf.d/default.conf
          server {
              listen 80;
              location / {
                  root /usr/share/nginx/html;
                  index index.html;
              }
              location /stub_status {
                  stub_status on;
                  access_log off;
              }
          }
          EOF
          echo "<h1>☕ KubeCafe - Estacion Monitoreada</h1>" > /usr/share/nginx/html/index.html
      volumeMounts:
        - name: config-nginx
          mountPath: /etc/nginx/conf.d
        - name: html-nginx
          mountPath: /usr/share/nginx/html

  containers:
    # 1. Contenedor Principal: Nginx
    - name: app-cafetera
      image: nginx:1.27-alpine
      ports:
        - name: http
          containerPort: 80
      resources:
        requests:
          memory: "32Mi"
          cpu: "50m"
        limits:
          memory: "64Mi"
          cpu: "150m"
      volumeMounts:
        - name: config-nginx
          mountPath: /etc/nginx/conf.d
        - name: html-nginx
          mountPath: /usr/share/nginx/html

    # 2. Sidecar de Métricas: Nginx Prometheus Exporter
    - name: exportador-metricas
      image: nginx/nginx-prometheus-exporter:1.3.0
      args:
        - "-nginx.scrape-uri=http://localhost:80/stub_status"
      ports:
        - name: metrics
          containerPort: 9113
      resources:
        requests:
          memory: "16Mi"
          cpu: "25m"
        limits:
          memory: "64Mi"
          cpu: "100m"

    # 3. Sidecar de Logs Estructurados JSON y Tráfico
    - name: simulador-pedidos
      image: busybox:1.36
      command:
        - sh
        - -c
        - |
          CONTADOR=1
          while true; do
            wget -qO /dev/null http://localhost:80/
            FECHA=$(date -u +"%Y-%m-%dT%H:%M:%SZ")
            printf '{"timestamp":"%s","nivel":"INFO","servicio":"kubecafe","pedido_id":%d,"bebida":"espresso","estado":"servido_200_ok"}\n' "$FECHA" "$CONTADOR"
            CONTADOR=$((CONTADOR + 1))
            sleep 3
          done
      resources:
        requests:
          memory: "16Mi"
          cpu: "10m"
        limits:
          memory: "32Mi"
          cpu: "50m"

  volumes:
    - name: config-nginx
      emptyDir: {}
    - name: html-nginx
      emptyDir: {}
```

---

## 🚀 3. Despliegue y Pruebas de Observabilidad

### A. Aplicar el Pod:
```bash
kubectl apply -f $PWD/semana-01-arquitectura/1.ejemplos/07-pod-observabilidad-metricas-logs.yaml

# Verificar que los 3 contenedores estén Ready (3/3):
kubectl get pods
```

### B. Observar Logs JSON en tiempo real:
```bash
# Ver los logs del generador de tráfico:
kubectl logs -f pod-observabilidad-kubecafe -c simulador-pedidos

# O con stern viendo todos los contenedores simultáneamente a color:
stern pod-observabilidad-kubecafe
```

### C. Consultar métricas en formato Prometheus:
Abre un túnel hacia el exportador:
```bash
kubectl port-forward pod/pod-observabilidad-kubecafe 9113:9113
```
En otra terminal o en tu navegador en **`http://localhost:9113/metrics`**:
```bash
curl -s http://localhost:9113/metrics | grep ^nginx_
```
Verás métricas oficiales incrementándose en cada petición:
```text
nginx_connections_active 1
nginx_http_requests_total 35
nginx_up 1
```

### D. Monitorear Eventos del Clúster en vivo:
```bash
kubectl get events --sort-by='.lastTimestamp' -w
```

### E. Limpieza:
```bash
kubectl delete -f $PWD/semana-01-arquitectura/1.ejemplos/07-pod-observabilidad-metricas-logs.yaml
```

