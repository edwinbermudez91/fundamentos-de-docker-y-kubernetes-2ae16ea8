---
kind: unit

title: "🌱 Semana 01 • Lab 0: Preparación del Clúster (Kind + Headlamp)"

name: modulo-01-prepara-tu-laboratorio

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  docker-networking-connect-local-registry-to-kind-cluster: {}
---

# 🛠️ Prepara tu Laboratorio de Kubernetes — Módulo 01

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.docker-networking-connect-local-registry-to-kind-cluster
---
::

---
### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-01-arquitectura/0.prepara-tu-laboratorio](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura/0.prepara-tu-laboratorio)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

### 🗺️ Flujo Local: Docker Build ➔ Kind Cluster

![🌱 Semana 01 • Preparación del Clúster Kind](__static__/unit-21-diagrama.svg)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

Alista en tu computador el kit completo de herramientas que utiliza un ingeniero Cloud Native en el día a día: **Docker**, **`kubectl`**, **Kind**, **`kubectx` / `kubens`**, **`k9s`**, **`stern`** y **Headlamp**.

---

## 🧱 Paso 0: Prerrequisito — Docker en Ejecución

Como utilizaremos **Kind** (*Kubernetes in Docker*), cada nodo de nuestro clúster correrá como un contenedor. Por lo tanto, **es indispensable tener Docker activo**.

### Requisitos recomendados de tu máquina:
* **CPU:** Mínimo 2 vCPUs asignadas a Docker (recomendado **4 vCPUs**).
* **RAM:** Mínimo **4 GB de RAM** libres para Docker (recomendado **6 GB a 8 GB**).
* **Disco:** Al menos **15 GB** libres.

```bash
# Comprobar que Docker responda correctamente:
docker --version
docker ps
```

---

## ☸️ Paso 1: Instalar `kubectl` y Documentación Oficial

* 🌐 **Documentación Principal (Español):** [https://kubernetes.io/es/docs/home/](https://kubernetes.io/es/docs/home/)
* ⚡ **Cheat Sheet Oficial:** [https://kubernetes.io/es/docs/reference/kubectl/cheatsheet/](https://kubernetes.io/es/docs/reference/kubectl/cheatsheet/)

### Instalación según tu sistema operativo:

* **🍏 macOS:**
  ```bash
  brew install kubectl
  ```
* **🐧 Linux (Ubuntu / Debian):**
  ```bash
  sudo apt-get update && sudo apt-get install -y apt-transport-https ca-certificates curl gnupg
  curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.32/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
  echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.32/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
  sudo apt-get update && sudo apt-get install -y kubectl
  ```
* **🪟 Windows (PowerShell Administrador):**
  ```powershell
  winget install -e --id Kubernetes.kubectl
  ```

### ⌨️ Autocompletado con Tab y Alias `k`

Acelera tu velocidad configurando el alias `k=kubectl` con autocompletado en tu shell:

* **En Zsh (`~/.zshrc`):**
  ```zsh
  cat << 'EOF' >> ~/.zshrc
  autoload -Uz compinit && compinit
  source <(kubectl completion zsh)
  alias k=kubectl
  compdef __start_kubectl k
  EOF
  source ~/.zshrc
  ```
* **En Bash (`~/.bashrc`):**
  ```bash
  sudo apt-get update && sudo apt-get install -y bash-completion
  cat << 'EOF' >> ~/.bashrc
  source <(kubectl completion bash)
  alias k=kubectl
  complete -o default -F __start_kubectl k
  EOF
  source ~/.bashrc
  ```

---

## ⚡ Despliegue Completo en 1 Comando (`setup-lab.sh`) — Recomendado

El asistente interactivo **`setup-lab.sh`** crea y configura todo el entorno oficial del workshop en minutos sin necesidad de escribir YAMLs manuales.

### 📦 Prerrequisitos (4 herramientas)
Asegúrate de tener instaladas y activas antes de correr el script:
* **Docker** (corriendo): `docker info >/dev/null && echo "OK"`
* **Kind**: `kind version`
* **kubectl**: `kubectl version --client`
* **Helm**: `helm version`

### ▶️ Comando para ejecutar el script

**Opción A — Directo sin clonar el repositorio:**
```bash
curl -fsSL https://raw.githubusercontent.com/edwinbermudez91/Fundamentos-Kubernetes/main/semana-01-arquitectura/0.prepara-tu-laboratorio/setup-lab.sh -o /tmp/setup-lab.sh && bash /tmp/setup-lab.sh
```
*(Se guarda en `/tmp/setup-lab.sh` y se ejecuta con `bash` para que las preguntas interactivas funcionen correctamente).*

**Opción B — Desde el repositorio ya clonado:**
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
bash semana-01-arquitectura/0.prepara-tu-laboratorio/setup-lab.sh
```

### 🛠️ ¿Qué aprovisiona exactamente y qué te pregunta?
Puedes presionar **Enter** en cada pregunta para aceptar los valores recomendados por defecto:

| Componente / Pregunta | Valor por Defecto | Qué aprovisiona en el clúster |
| :--- | :---: | :--- |
| **Clústeres previos** | `1` (Crear nuevo) | Permite crear uno nuevo, eliminar uno o `todos` (`kind delete`), o recrear desde cero. |
| **Nombre del clúster** | `kubecafe` | Nombre del clúster **Kind** y del contexto en `kubectl` (`kind-kubecafe`). |
| **Nodos Worker** | `2` | Siempre crea `1 control-plane` + `N` workers (`0` = 1 nodo para PCs con 4 GB RAM; `2` = 3 nodos totales recomendado). |
| **Cilium CNI + Gateway API** | `S` (Sí) | Deshabilita `kindnet`, instala los **7 CRDs de Gateway API v1.6.3** y despliega **Cilium** via Helm con `kubeProxyReplacement=true` y `gatewayAPI.enabled=true`. |
| **LoadBalancer (`IPPool` + `L2`)** | `S` (Sí) | Detecta la subred de Docker (`docker network inspect kind`), propone un rango automático (ej. `172.18.255.200–172.18.255.240`) y aplica `CiliumLoadBalancerIPPool` + `CiliumL2AnnouncementPolicy`. |
| **`metrics-server`** | `S` (Sí) | Despliega `metrics-server` parchado con `--kubelet-insecure-tls` para habilitar `kubectl top nodes` y `kubectl top pods`. |
| **Consola visual Headlamp** | `S` (Sí) | Instala **Headlamp** via Helm en `kube-system` (expuesto por `LoadBalancer` o `NodePort`), crea el `Secret headlamp-admin` e imprime la **URL** y el **token JWT** de acceso. |

### ✅ Verificación al terminar
```bash
kubectl get nodes -o wide
kubectl -n kube-system get pods,svc
kubectl top nodes
```
> 🍏 **Tip macOS (Docker Desktop):** para abrir la IP de LoadBalancer (`http://172.18.x.x`) directo desde tu navegador usa `brew install chipmk/tap/docker-mac-net-connect && sudo brew services restart chipmk/tap/docker-mac-net-connect`, o abre un túnel con `kubectl -n kube-system port-forward svc/headlamp 8080:80`.

> 📖 Guía completa de requisitos y opciones de `setup-lab.sh`: [`semana-01-arquitectura/0.prepara-tu-laboratorio/README.md`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura/0.prepara-tu-laboratorio)

---

## 🐳 Paso 2: Instalación Manual y Creación de Clúster con Kind

**Kind** simula los nodos de Kubernetes usando simples contenedores de Docker, consumiendo una fracción de memoria frente a máquinas virtuales tradicionales.

### Instalación de Kind:
* **macOS:** `brew install kind`
* **Windows:** `winget install Kubernetes.kind` o `choco install kind`
* **Linux:**
  ```bash
  [ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.27.0/kind-linux-amd64
  chmod +x ./kind && sudo mv ./kind /usr/local/bin/kind
  ```

### Crear clúster básico:
```bash
# Crear clúster con nombre cnm-lab
kind create cluster --name cnm-lab

# Verificar que el nodo esté Ready
kubectl get nodes
```

### 🚀 Clonar el Repositorio para Clústeres Avanzados:
Para utilizar los archivos de configuración multi-nodo o Ingress con rutas `$PWD`, asegúrate de clonar el repositorio oficial y situarte en su raíz:
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

### Crear clúster avanzado con recetas YAML de `0.prepara-tu-laboratorio/`:
Los archivos de configuración se encuentran en:  
📂 `semana-01-arquitectura/0.prepara-tu-laboratorio/`
```bash
# Clúster multi-nodo (1 Control Plane + 2 Workers):
kind create cluster --name cnm-multi --config $PWD/semana-01-arquitectura/0.prepara-tu-laboratorio/kind-multinode.yaml

# Clúster preparado para Ingress Nginx (puertos 80 y 443 expuestos):
kind create cluster --name cnm-ingress --config $PWD/semana-01-arquitectura/0.prepara-tu-laboratorio/kind-ingress.yaml

# Borrar un clúster cuando no lo uses:
kind delete cluster --name cnm-lab
```

---

## 🧰 Paso 3: Kit de Supervivencia CLI (`kubectx`, `k9s` y `stern`)

### 🔀 `kubectx` y `kubens`: Cambia de clúster y namespace en 1 segundo
* **Instalación:** `brew install kubectx` (macOS/Linux) o `winget install ahmetb.kubectx` (Windows).
* **Uso:**
  ```bash
  # Cambiar de clúster:
  kubectx kind-cnm-lab
  kubectx -              # Regresar al anterior

  # Cambiar de namespace por defecto:
  kubens kube-system
  kubens default
  ```

### 🐶 `k9s`: Panel interactivo en tu terminal
* **Instalación:** `brew install k9s` (macOS/Linux) o `winget install Inuits.k9s` (Windows).
* **Uso:** Ejecuta simplemente `k9s`.
* **Atajos clave:**
  * `:pods` (Ver pods) | `:nodes` (Ver nodos) | `:ns` (Cambiar namespace).
  * `d` (Describe) | `l` (Logs) | `s` (Shell adentro) | `Ctrl+d` (Eliminar pod) | `:q` (Salir).

### 📢 `stern`: Logs de múltiples Pods en tiempo real
* **Instalación:** `brew install stern` (macOS/Linux) o `winget install stern.stern` (Windows).
* **Uso:**
  ```bash
  stern hola                 # Tailing de todos los pods que contengan "hola"
  stern -l app=kubecafe      # Filtrar por label
  stern . -n kube-system     # Ver todos los logs del sistema
  ```

---

## 🖥️ Paso 4: Consola Visual Web con Headlamp

Para una visualización gráfica moderna y completa de tu clúster:

### Opción A: Aplicación Nativa de Escritorio
* **macOS:** `brew install --cask headlamp`
* **Windows:** `winget install Kinvolk.Headlamp`

### Opción B: Como contenedor Docker local
```bash
docker run -d -p 9090:9090 -v ~/.kube/config:/.kube/config:ro headlamp-k8s/headlamp:latest
```
Abre en tu navegador: **[http://localhost:9090](http://localhost:9090)**.

👉 Guía completa de Headlamp: [semana-01-arquitectura/headlamp.md](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-01-arquitectura/headlamp.md)

