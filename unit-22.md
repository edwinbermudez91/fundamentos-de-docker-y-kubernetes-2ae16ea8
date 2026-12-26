---
kind: unit

title: "🌱 Semana 01 • Lab 1: Mi Primer Pod en YAML y Port-Forward"

name: modulo-01-lab-01-pod-basico

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  kubernetes-what-port-this-pod-listens-on: {}
---

# 🧪 Laboratorio 1: Mi Primer Pod y Acceso con Port-Forward

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.kubernetes-what-port-this-pod-listens-on
---
::

---

### 🗺️ Diagrama Visual

![🌱 Semana 01 • Lab 1: Mi Primer Pod en YAML y Port-Forward](__static__/unit-22-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-01-arquitectura/1.ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura/1.ejemplos)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

En este laboratorio desplegarás tu primer **Pod** en Kubernetes, aprenderás a inspeccionarlo a fondo con `kubectl` y abrirás un túnel seguro con `port-forward` para acceder a la aplicación desde el navegador de tu computador.

El archivo de este laboratorio se encuentra en:  
📂 `semana-01-arquitectura/1.ejemplos/01-mi-primer-pod.yaml`

---

## ☕ En KubeCafé: La Primera Bandeja

Representa servir la primera **🍽️ Bandeja** con una **☕ Taza de Café (Nginx)** expuesta en el puerto 80.

---

## 📄 1. Manifiesto YAML (`01-mi-primer-pod.yaml`)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: hola-medellin
  labels:
    comunidad: cloud-native-medellin
    semana: "1"
spec:
  containers:
    - name: servidor-web
      image: nginx:alpine
      ports:
        - containerPort: 80
```

---

## 🚀 2. Despliegue e Interacción Paso a Paso

### A. Aplicar el manifiesto en el clúster:
**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
kubectl apply -f $PWD/semana-01-arquitectura/1.ejemplos/01-mi-primer-pod.yaml
```

### B. Verificar que el Pod esté en ejecución (`Running`):
```bash
kubectl get pods -o wide
```
* Observa la columna `STATUS`: debe decir `Running`.
* Observa la columna `IP`: Kubernetes le asignó una dirección IP privada interna dentro del clúster (ej. `10.244.0.5`).

### C. Inspeccionar el ciclo de vida y eventos (`describe`):
```bash
kubectl describe pod hola-medellin
```
Fíjate en la tabla de **`Events`** al final:
1. `Scheduled`: El **kube-scheduler** asignó el Pod a un nodo disponible.
2. `Pulling`: El **kubelet** inició la descarga de la imagen `nginx:alpine`.
3. `Pulled`: La imagen fue descargada con éxito.
4. `Created`: El contenedor fue creado en containerd.
5. `Started`: El proceso principal inició.

### D. Acceder a la aplicación desde tu navegador local (`port-forward`):
Como la IP `10.244.0.5` solo existe dentro del clúster, creamos un túnel temporal que redirige el puerto 8080 de tu computador al puerto 80 del Pod:

```bash
kubectl port-forward pod/hola-medellin 8080:80
```

Abre en tu navegador: **[http://localhost:8080](http://localhost:8080)**.  
¡Verás la pantalla de bienvenida de Nginx servida desde tu clúster!

### E. Inspeccionar logs y ejecutar comandos dentro del Pod:
```bash
# Ver los logs de peticiones HTTP:
kubectl logs -f hola-medellin

# Entrar a la terminal interactiva del contenedor:
kubectl exec -it hola-medellin -- sh

# Dentro del contenedor puedes ejecutar:
# / # nginx -v
# / # cat /etc/os-release
# / # exit
```

### F. Limpieza:
```bash
kubectl delete -f $PWD/semana-01-arquitectura/1.ejemplos/01-mi-primer-pod.yaml
```

