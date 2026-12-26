---
kind: unit

title: "🔄 Semana 02 • Retos: Los 4 Retos Rotos de Deployments (+40 XP)"

name: modulo-02-retos-rotos

createdAt: 2026-11-15
updatedAt: 2026-12-25
challenges:
  kubernetes-pull-private-image: {}
---

# 💥 Los 4 Retos Rotos de la Semana 02

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.kubernetes-pull-private-image
---
::

---

### 🗺️ Diagrama Visual

![🔄 Semana 02 • Retos: Los 4 Retos Rotos de Deployments (+40 XP)](__static__/unit-35-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-02-deployments/2.reto-roto](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-02-deployments/2.reto-roto)
* **Guía de Contribución:** [CONTRIBUTING.md](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/CONTRIBUTING.md)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://ocgroups.dev/cncf/group/2majk4r)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

En este módulo te enfrentarás a **4 incidentes reales de Deployments en Kubernetes**. Cada archivo contiene fallos a propósito para que entrenes tus habilidades de diagnóstico y acumules **+40 XP** en el ranking oficial.

| # | Archivo del Reto | Nivel | Error / Síntoma Principal | XP |
| :-: | :--- | :---: | :--- | :---: |
| **01** | [`01-deployment-selector-roto.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-02-deployments/2.reto-roto/01-deployment-selector-roto.yaml) | 🟢 Principiante | `matchLabels` no coincide con `template.metadata.labels`. | **+10 XP** |
| **02** | [`02-deployment-imagen-caida-rollback.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-02-deployments/2.reto-roto/02-deployment-imagen-caida-rollback.yaml) | 🟡 Intermedio | Imagen inexistente que causa `ImagePullBackOff` y bloquea el rollout (`0/3 READY`). | **+10 XP** |
| **03** | [`03-deployment-estrategia-invalida.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-02-deployments/2.reto-roto/03-deployment-estrategia-invalida.yaml) | 🟡 Intermedio | Typo en el valor de la estrategia y parámetros fuera del bloque `rollingUpdate`. | **+10 XP** |
| **04** | [`04-deployment-yaml-identacion.yaml`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-02-deployments/2.reto-roto/04-deployment-yaml-identacion.yaml) | 🔴 Ninja | `apiVersion` obsoleto (`v1`) e indentación rota en el bloque `template.spec`. | **+10 XP** |

---

## 🧪 Comandos para probar y diagnosticar los 4 Retos Rotos

**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
# Reto 01: Selector Roto
kubectl apply -f $PWD/semana-02-deployments/2.reto-roto/01-deployment-selector-roto.yaml

# Reto 02: Imagen Caída / ImagePullBackOff
kubectl apply -f $PWD/semana-02-deployments/2.reto-roto/02-deployment-imagen-caida-rollback.yaml
kubectl get deployments,replicasets,pods
kubectl describe deployment reto-02-imagen

# Reto 03: Estrategia Inválida
kubectl apply -f $PWD/semana-02-deployments/2.reto-roto/03-deployment-estrategia-invalida.yaml

# Reto 04: Error de Indentación YAML y apiVersion
kubectl apply -f $PWD/semana-02-deployments/2.reto-roto/04-deployment-yaml-identacion.yaml
```

### Herramientas clave de diagnóstico:
* `kubectl get deployments,replicasets,pods`
* `kubectl describe deployment <nombre>` *(revisa los `Events` y `Conditions`)*
* `kubectl rollout status deployment <nombre>`
* `kubectl explain deployment.spec.strategy --recursive`

---

### Entrega en GitHub (+40 XP)

**1. Prepara tu rama.** Crea un [fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/fork) si aún no lo tienes. En una terminal con Git, sustituye `TU-USUARIO` por tu nombre de GitHub. Usa una carpeta distinta de la copia de práctica.

```bash
usuario=TU-USUARIO
if [ ! -d "$HOME/kubecafe-entregas/.git" ]; then
  git clone "https://github.com/$usuario/Fundamentos-Kubernetes.git" "$HOME/kubecafe-entregas"
fi
cd "$HOME/kubecafe-entregas" && git remote -v
```

Comprueba que `origin` apunta a tu cuenta. Si ya tienes una entrega en curso, vuelve a su rama con `git switch "$usuario/semana-02"` y pasa al paso 3. Para empezar una nueva, [sincroniza tu fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/como-sincronizar-tu-fork.md) y ejecuta lo siguiente con el árbol de trabajo limpio.

```bash
git switch main && git pull --ff-only origin main && git switch -c "$usuario/semana-02"
```

**2. Copia los retos.** Conserva los nombres originales y edita solo las copias de tu carpeta personal.

```bash
destino="aportes-comunidad/soluciones-retos/$usuario/semana-02"
mkdir -p "$destino"
cp -n semana-02-deployments/2.reto-roto/*.yaml "$destino/"
ls "$destino"
```

**3. Corrige y valida.** Debes tener **4 archivos YAML**. Reproduce el fallo, corrige la copia y comprueba el resultado. Repite la validación después de cada cambio.

```bash
./scripts/verificar-reto.sh "$usuario" semana-02
git status --short
```

**4. Envía la solución.** Cuando pase la validación, revisa que solo incluyas tus soluciones. Sigue la [guía de entrega](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/CONTRIBUTING.md) para hacer el commit, subir la rama y abrir el Pull Request hacia `main` del repositorio original. Comprueba en GitHub que las validaciones estén en verde.
