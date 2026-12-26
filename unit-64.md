---
kind: unit

title: "🛡️ Semana 05 • Retos: Los 4 Retos Rotos de Seguridad (+40 XP)"

name: modulo-05-retos-rotos

createdAt: 2026-11-25
updatedAt: 2026-12-25
playgrounds:
  k3s: {}
---

# 💥 Retos Rotos de la Semana 05 (+40 XP)

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes)
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama Visual

![🛡️ Semana 05 • Retos: Los 4 Retos Rotos de Seguridad (+40 XP)](__static__/unit-64-diagrama.svg)


Reproduce, diagnostica (`kubectl describe`, `kubectl logs`, `kubectl auth can-i`) y repara los **4 manifiestos rotos** en [`semana-05-operacion-seguridad/2.reto-roto/`](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-05-operacion-seguridad/2.reto-roto):

| # | Archivo | Síntoma |
| :-: | :--- | :--- |
| **01** | `01-liveness-probe-ruta-rota.yaml` | `Unhealthy` HTTP 404 en `livenessProbe` |
| **02** | `02-pod-oomkilled-limite-bajo.yaml` | `OOMKilled` Exit Code `137` |
| **03** | `03-security-context-root-bloqueado.yaml` | `CreateContainerConfigError` (`runAsNonRoot: true`) |
| **04** | `04-rbac-permisos-insuficientes.yaml` | `Role` sin permisos `get`/`list` en `pods` |

### Entrega en GitHub (+40 XP)

**1. Prepara tu rama.** Crea un [fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/fork) si aún no lo tienes. En una terminal con Git, sustituye `TU-USUARIO` por tu nombre de GitHub. Usa una carpeta distinta de la copia de práctica.

```bash
usuario=TU-USUARIO
if [ ! -d "$HOME/kubecafe-entregas/.git" ]; then
  git clone "https://github.com/$usuario/Fundamentos-Kubernetes.git" "$HOME/kubecafe-entregas"
fi
cd "$HOME/kubecafe-entregas" && git remote -v
```

Comprueba que `origin` apunta a tu cuenta. Si ya tienes una entrega en curso, vuelve a su rama con `git switch "$usuario/semana-05"` y pasa al paso 3. Para empezar una nueva, [sincroniza tu fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/como-sincronizar-tu-fork.md) y ejecuta lo siguiente con el árbol de trabajo limpio.

```bash
git switch main && git pull --ff-only origin main && git switch -c "$usuario/semana-05"
```

**2. Copia los retos.** Conserva los nombres originales y edita solo las copias de tu carpeta personal.

```bash
destino="aportes-comunidad/soluciones-retos/$usuario/semana-05"
mkdir -p "$destino"
cp -n semana-05-operacion-seguridad/2.reto-roto/*.yaml "$destino/"
ls "$destino"
```

**3. Corrige y valida.** Debes tener **4 archivos YAML**. Reproduce el fallo, corrige la copia y comprueba el resultado. Repite la validación después de cada cambio.

```bash
./scripts/verificar-reto.sh "$usuario" semana-05
git status --short
```

**4. Envía la solución.** Cuando pase la validación, revisa que solo incluyas tus soluciones. Sigue la [guía de entrega](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/CONTRIBUTING.md) para hacer el commit, subir la rama y abrir el Pull Request hacia `main` del repositorio original. Comprueba en GitHub que las validaciones estén en verde.
