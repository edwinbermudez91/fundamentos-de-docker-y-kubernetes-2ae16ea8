---
kind: unit

title: "🌱 Semana 01 • Lab 2: Pod Multi-Contenedor (Patrón Sidecar)"

name: modulo-01-lab-02-pod-sidecar

createdAt: 2026-10-23
updatedAt: 2026-12-25
tutorials:
  kubernetes-native-sidecars: {}
---

# 🧪 Laboratorio 2: Pod Multi-Contenedor (Patrón Sidecar)

### 📖 Lectura / Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Revisa este tutorial oficial en iximiuz Labs para marcar esta sección en verde:

::card
---
:content: tutorials.kubernetes-native-sidecars
---
::

---

### 🗺️ Diagrama Visual

![🌱 Semana 01 • Lab 2: Pod Multi-Contenedor (Patrón Sidecar)](__static__/unit-23-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-01-arquitectura/1.ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura/1.ejemplos)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

En este laboratorio aprenderás cómo dos o más contenedores pueden colaborar estrechamente dentro del mismo **Pod**, compartiendo almacenamiento temporal (`emptyDir`) y el mismo espacio de red (`localhost`).

El archivo de este laboratorio se encuentra en:  
📂 `semana-01-arquitectura/1.ejemplos/02-pod-multi-contenedor.yaml`

---

## ☕ En KubeCafé: La Taza Principal y el Vaso de Agua

En **KubeCafé**, una bandeja (`Pod`) lleva la **☕ Taza Principal de Café (Nginx)** acompañada de un **🥛 Vaso de Agua / Sidecar (Busybox)** que va actualizando el contenido periódicamente.

```
┌─────────────────────────────────────────────────────────────┐
│ 🍽️ Pod: pod-dos-contenedores (IP Única / Localhost)        │
│                                                             │
│   ┌────────────────────────┐      ┌─────────────────────┐   │
│   │ ☕ Contenedor Principal│      │ 🥛 Contenedor Sidecar│  │
│   │   (servidor-web)       │      │ (generador-contenido│   │
│   │   Nginx en puerto 80   │      │ Busybox bucle cada 5│   │
│   └───────────┬────────────┘      └──────────┬──────────┘   │
│               │ Lee y sirve                  │ Escribe      │
│               ▼                              ▼              │
│       ┌──────────────────────────────────────────────┐      │
│       │ 💾 Volumen Compartido: contenido-compartido     │      │
│       │              (tipo: emptyDir)                │      │
│       └──────────────────────────────────────────────┘      │
└─────────────────────────────────────────────────────────────┘
```

---

## 📄 1. Manifiesto YAML (`02-pod-multi-contenedor.yaml`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-dos-contenedores
  labels:
    comunidad: cloud-native-medellin
    semana: "1"
    patron: sidecar
spec:
  # Volumen temporal compartido entre los contenedores dentro del mismo Pod
  volumes:
    - name: contenido-compartido
      emptyDir: {}

  containers:
    # Contenedor 1: Servidor web principal que sirve los archivos
    - name: servidor-web
      image: nginx:alpine
      ports:
        - containerPort: 80
      volumeMounts:
        - name: contenido-compartido
          mountPath: /usr/share/nginx/html

    # Contenedor 2: Sidecar que genera y actualiza periódicamente el contenido
    - name: generador-contenido
      image: busybox:1.36
      command: ["/bin/sh", "-c"]
      args:
        - |
          while true; do
            cat <<EOF > /datos/index.html
          <!DOCTYPE html>
          <html>
          <head>
            <meta charset="utf-8">
            <title>Pod Multi-contenedor</title>
            <style>
              body { font-family: sans-serif; background: #0f172a; color: #f8fafc; padding: 2rem; }
              .card { background: #1e293b; border-radius: 8px; padding: 1.5rem; max-width: 600px; margin: auto; box-shadow: 0 4px 6px -1px rgba(0,0,0,0.3); }
              .badge { background: #38bdf8; color: #0f172a; padding: 4px 8px; border-radius: 4px; font-weight: bold; }
              code { background: #0f172a; padding: 2px 6px; border-radius: 4px; color: #38bdf8; }
            </style>
          </head>
          <body>
            <div class="card">
              <h1>🚀 Hola desde un Pod con 2 Contenedores</h1>
              <p><span class="badge">Patrón Sidecar</span> Cloud Native Medellín</p>
              <hr style="border-color: #334155; margin: 1rem 0;">
              <p>🕒 <strong>Última actualización:</strong> $(date)</p>
              <p>📦 <strong>Generado por:</strong> Contenedor <code>generador-contenido</code> (Busybox)</p>
              <p>🌐 <strong>Servido por:</strong> Contenedor <code>servidor-web</code> (Nginx)</p>
            </div>
          </body>
          </html>
          EOF
            sleep 5
          done
      volumeMounts:
        - name: contenido-compartido
          mountPath: /datos
```

---

## 🚀 2. Despliegue y Pruebas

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
kubectl apply -f $PWD/semana-01-arquitectura/1.ejemplos/02-pod-multi-contenedor.yaml
```

### B. Observar la columna READY:
```bash
kubectl get pods
```
Notarás que la columna `READY` muestra **`2/2`**, lo que confirma que ambos contenedores están corriendo dentro del mismo Pod.

### C. Inspeccionar logs de un contenedor específico con `-c`:
Cuando un Pod tiene múltiples contenedores, debes especificar el nombre del contenedor con `-c`:
```bash
# Ver logs del servidor Nginx:
kubectl logs pod-dos-contenedores -c servidor-web

# Ver la salida del generador sidecar:
kubectl logs pod-dos-contenedores -c generador-contenido

# O ver los logs de ambos simultáneamente y a color con stern:
stern pod-dos-contenedores
```

### D. Abrir túnel con port-forward:
```bash
kubectl port-forward pod/pod-dos-contenedores 8080:80
```
Abre en tu navegador **[http://localhost:8080](http://localhost:8080)** y refresca la página cada pocos segundos para ver la fecha/hora actualizarse dinámicamente.

### E. Limpieza:
```bash
kubectl delete -f $PWD/semana-01-arquitectura/1.ejemplos/02-pod-multi-contenedor.yaml
```

