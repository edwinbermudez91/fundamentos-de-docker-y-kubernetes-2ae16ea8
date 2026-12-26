---
kind: unit

title: "🌱 Semana 01 • Conceptos: Arquitectura de K8s y el Ciclo del Pod"

name: modulo-01-arquitectura-conceptos

createdAt: 2026-10-23
updatedAt: 2026-12-25
tutorials:
  containers-vs-pods: {}
---

# 🌱 Módulo 01: El Motor por Dentro y tu Primer Pod — Conceptos y Arquitectura

### 📖 Lectura / Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Revisa este tutorial oficial en iximiuz Labs para marcar esta sección en verde:

::card
---
:content: tutorials.containers-vs-pods
---
::

---
### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Módulo:** [Fundamentos-Kubernetes / semana-01-arquitectura](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura)
* **Diapositivas (PDF):** [1.KubeCafe-De-Docker-a-Kubernetes.pdf](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/diapositivas/1.KubeCafe-De-Docker-a-Kubernetes.pdf)
* **Comunidad Oficial CNCF:** [Cloud Native Medellín en CNCF Community Groups](https://ocgroups.dev/cncf/group/2majk4r)
* **Documentación Oficial:** [Kubernetes Docs (Español)](https://kubernetes.io/es/docs/home/) • [kubectl Cheat Sheet](https://kubernetes.io/es/docs/reference/kubectl/cheatsheet/) • [Guía de Pods](https://kubernetes.io/es/docs/concepts/workloads/pods/)

### 🗺️ Arquitectura de Kubernetes (Control Plane vs Worker Node)

![🌱 Semana 01 • Arquitectura de Kubernetes](__static__/unit-20-diagrama.svg)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

## 🎯 ¿Qué vas a dominar en esta unidad?

1. Por qué Docker por sí solo no basta en producción y por qué necesitamos un **Orquestador de Contenedores**.
2. La arquitectura interna de Kubernetes: **Control Plane (Oficina de Gerencia)** vs. **Worker Nodes (Mesas de Barismo)**.
3. Qué es un **Pod** y por qué es la unidad atómica y mínima de despliegue en Kubernetes.
4. La diferencia crítica entre el **Modo Imperativo (Interactivo)** y el **Modo Declarativo (Producción / GitOps)**.
5. El secreto de velocidad: uso de `--dry-run=client -o yaml`, `--help`, `kubectl explain --recursive` y exportación a archivos.
6. La analogía unificada de **☕ KubeCafé** y el glosario cotidiano para entender cada rol técnico.

---

## ☕ La Analogía de KubeCafé: La Oficina de Gerencia y las Mesas de Barismo

En la **Semana 00** aprendimos a tostar el **🌱 Grano verde** (`Código`), seguir la **📜 Receta** (`Dockerfile`), empacar la **📦 Bolsa sellada** (`Imagen Docker`) y servir una **☕ Taza de café** (`Contenedor`).

Ahora en la **Semana 01** abrimos nuestra cafetería de especialidad (**KubeCafé**), donde todo está organizado entre la **🏢 Oficina de Gerencia (`Control Plane`)** y las **🪵 Mesas de Barismo (`Worker Nodes`)**:

> 💡 **Palabras clave de la cafetería en lenguaje cotidiano:**
> * **👨‍🍳 Barista:** Es la persona experta que prepara las bebidas de café detrás de la barra y maneja la cafetera (en Kubernetes es el **`kubelet`**).
> * **🪵 Barismo / Mesa de barismo:** El *barismo* es el oficio de preparar buen café. Una *mesa de barismo* es el mesón o estación de trabajo donde están conectados los cafeteras (**CPU**) y el agua (**RAM**) para preparar las tazas (representa un **`Worker Node`** o servidor).
> * **🧾 Pedido / Orden:** La solicitud escrita donde se detalla exactamente qué recursos o características necesita la aplicación (representa tu archivo manifiesto **`.yaml`**).
> * **🥛 Sidecar (Acompañante):** Como el vasito de agua que te sirven en la misma bandeja junto al café; es un contenedor auxiliar que acompaña al contenedor principal dentro del mismo **`Pod`**.

| Componente Técnico | En ☕ KubeCafé | ¿Cuál es su función en la cafetería y en el clúster? |
| :--- | :--- | :--- |
| **Contenedor** | ☕ **Taza de café servida** | La bebida lista y ejecutándose en memoria/CPU. |
| **Pod** | 🍽️ **Bandeja de servicio** | Unidad mínima de K8s: lleva la **☕ taza de café principal** + el **🥛 vaso de agua** (*Sidecar*). Nunca se sirven tazas sueltas sin bandeja. |
| **Worker Node** | 🪵 **Mesa de barismo** | Estación de trabajo física o virtual con agua (**RAM**) y cafeteras (**CPU**). |
| **Kubelet** | 👨‍🍳 **Barista de la mesa** | Agente en cada nodo: recibe órdenes de gerencia y vigila que las tazas no se enfríen. |
| **Control Plane** | 🏢 **Oficina de Gerencia** | Coordina toda la cafetería sin preparar café directamente. |
| **kube-apiserver** | 🛎️ **Caja / Mostrador** | Ventanilla única: todos tus comandos (`kubectl`) y reportes entran por aquí. |
| **etcd** | 📖 **Libro contable** | Base de datos llave-valor inmutable donde se registran todas las órdenes activas y el estado de las mesas. |
| **kube-scheduler** | 📋 **Despachador de mesas** | Mira qué mesa de barismo tiene cafetera y agua libre para asignar la bandeja (`Pod`). |
| **Controller Manager** | 🧐 **Supervisor de salón** | Si una taza se derrama, detecta la falta y ordena preparar otra inmediatamente. |

```
       👨‍💻 Tú (kubectl)
             │
             ▼ 1. Envías tu orden (k apply -f pod.yaml)
    🛎️ kube-apiserver (Caja Registradora) <───> 📖 etcd (Libro Contable)
             │
             ▼ 2. Despachador busca mesa con CPU/RAM libre
    📋 kube-scheduler ───> 🧐 Controller Manager (Vigila salud)
             │
             ▼ 3. Ordena al barista preparar la bandeja
    🪵 Worker Node (Mesa de Barismo)
       └── 👨‍🍳 kubelet (Barista líder)
             └── 🍽️ Pod (Bandeja: IP 10.244.0.5)
                   ├── ☕ Contenedor Nginx (Puerto 80)
                   └── 🥛 Contenedor Sidecar (Proxy / Auxiliar)
```

---

## ⚖️ Modo Imperativo (Interactivo) vs. Modo Declarativo

En Kubernetes existen dos filosofías para crear y administrar recursos:

| Característica | ⚡ Modo Imperativo / Interactivo | 📜 Modo Declarativo (Producción / GitOps) |
| :--- | :--- | :--- |
| **En ☕ KubeCafé** | Pides en el mostrador a viva voz: *"¡Sírvanme un espresso rápido!"*. | Entregas una orden escrita y firmada con la receta exacta que queda archivada. |
| **¿Qué le dices a K8s?** | **Cómo** hacer algo mediante órdenes directas en la terminal. | **Qué** estado final deseas alcanzar descrito en un archivo `.yaml`. |
| **Comandos típicos** | `k run`, `k create`, `k expose`, `k edit`, `k delete pod X` | `k apply -f archivo.yaml`, `k diff -f archivo.yaml`, `k delete -f archivo.yaml` |
| **Trazabilidad** | ❌ Baja (si no guardas el comando, nadie sabe qué cambiaste). | ✅ Alta (el archivo YAML vive en Git con historial de commits y PRs). |
| **Idempotencia** | ❌ Si ejecutas `k run mi-pod` dos veces, la segunda vez falla (`AlreadyExists`). | ✅ Si ejecutas `k apply -f pod.yaml` 10 veces, K8s solo aplica cambios si los hay. |
| **¿Cuándo usarlo?** | Laboratorios rápidos, diagnósticos en vivo y exámenes (**CKA / CKAD**). | **Siempre en Producción**, ambientes compartidos, CI/CD y GitOps. |

---

## ⚡ Creación Interactiva e Imperativa (`k run`, `k exec`)

Sin escribir una sola línea de YAML, puedes pedirle a Kubernetes que cree Pods o abrir consolas interactivas:

```bash
# 1. Crear un Pod rápido con etiquetas (labels) y puerto:
kubectl run pod-rapido --image=nginx:alpine --port=80 --labels="entorno=lab,semana=1"

# 2. Crear un Pod temporal de diagnóstico que se destruye solo al salir (--rm -it):
kubectl run debug-red --rm -it --image=busybox:1.36 --restart=Never -- sh
# Dentro puedes probar: nslookup kubernetes.default o wget -qO- http://localhost

# 3. Abrir terminal interactiva dentro de un Pod existente:
kubectl exec -it pod-rapido -- sh
```

---

## 🧪 El Truco Ninja: Generar YAML con `--dry-run` y Redirección (`>`)

> **Regla de Oro:** Nunca escribas un manifiesto YAML desde una página en blanco. Usa `--dry-run=client -o yaml` para que `kubectl` te genere la plantilla oficial perfecta:

```bash
# 1. Ver en pantalla el YAML generado sin crear nada en el clúster:
kubectl run mi-servidor --image=nginx:alpine --port=80 --dry-run=client -o yaml

# 2. Exportar la plantilla a un archivo listo para versionar en Git:
kubectl run mi-servidor --image=nginx:alpine --port=80 --dry-run=client -o yaml > mi-servidor.yaml

# 3. Validar contra el API Server real sin guardar en etcd (--dry-run=server):
kubectl apply -f mi-servidor.yaml --dry-run=server

# 4. Exportar el YAML de un Pod que ya está corriendo en el clúster:
kubectl get pod hola-medellin -o yaml > hola-medellin-backup.yaml
```

---

## 📖 Diccionario Integrado: `--help`, `kubectl explain` y `--recursive`

Kubernetes incluye toda su documentación oficial dentro del comando `kubectl`:

```bash
# Consultar ejemplos reales de sintaxis:
kubectl run --help
kubectl apply --help

# Consultar la documentación y tipos de dato de cualquier campo YAML:
kubectl explain pod
kubectl explain pod.spec.containers
kubectl explain pod.spec.containers.resources
kubectl explain pod.spec.containers.livenessProbe

# Ver el árbol jerárquico completo de propiedades con --recursive:
kubectl explain pod --recursive
kubectl explain pod.spec --recursive | grep -i -C 3 "probe"
```

---

## 📄 Anatomía Estándar de un Manifiesto YAML

Todo objeto en Kubernetes se define con **4 campos raíz obligatorios**:

```yaml
apiVersion: v1            # 1. Versión de la API de Kubernetes (v1, apps/v1, etc.)
kind: Pod                 # 2. Tipo de objeto (Pod, Deployment, Service, etc.)
metadata:                 # 3. Metadatos de identificación
  name: mi-primer-pod     # Nombre único dentro del Namespace
  labels:                 # Etiquetas clave-valor para agrupar y filtrar
    app: kubecafe
    semana: "1"
spec:                     # 4. Especificación: el estado deseado
  containers:
  - name: servidor-web
    image: nginx:alpine
    ports:
    - containerPort: 80
```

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
> A lo largo de toda esta unidad y en cada uno de sus laboratorios prácticos, **todos los comandos utilizan la variable de entorno `$PWD`** (ej. `$PWD/semana-01-arquitectura/1.ejemplos/...`) para construir la **ruta absoluta** exacta en tu sistema o en la terminal web de iximiuz Labs.  
> Esto garantiza que **puedes ejecutar cualquier comando desde la raíz del repositorio sin necesidad de cambiar de carpeta (`cd`) entre laboratorios**, eliminando por completo los errores de archivos no encontrados.

---

## 📑 Ruta de Aprendizaje del Módulo 01

Continúa con las subsecciones prácticas de este módulo:

* 🛠️ **[Módulo 01 — Preparación del Laboratorio (Kind, kubectl, k9s, stern, Headlamp)](./unit-21.md)**
* 🧪 **[Módulo 01 — Lab 1: Pod Básico y Acceso con Port-Forward](./unit-22.md)**
* 🧪 **[Módulo 01 — Lab 2: Pod Multi-Contenedor (Patrón Sidecar)](./unit-23.md)**
* 🧪 **[Módulo 01 — Lab 3: Recursos (Requests/Limits) y Variables de Entorno](./unit-24.md)**
* 🧪 **[Módulo 01 — Lab 4: InitContainers y Sondas de Salud (Liveness/Readiness)](./unit-25.md)**
* 🤖 **[Módulo 01 — Lab 5: Pod de Inferencia de IA Local con Ollama](./unit-26.md)**
* 📊 **[Módulo 01 — Lab 6: Observabilidad Sencilla (Prometheus + Logs JSON + Metrics Server)](./unit-27.md)**
* 💥 **[Módulo 01 — Los 4 Retos Rotos de la Semana 01](./unit-28.md)**
