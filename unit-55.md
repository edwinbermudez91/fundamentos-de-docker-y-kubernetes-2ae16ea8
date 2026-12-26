---
kind: unit

title: "💾 Semana 04 • Retos: Los 5 Retos Rotos de Configuración y Storage (+50 XP)"

name: modulo-04-retos-rotos

createdAt: 2026-11-20
updatedAt: 2026-12-25

challenges:
  storage-make-service-refuse-to-start-without-data-volume: {}
---

# 💥 Retos Rotos de la Semana 04 (+50 XP)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
::card
---
:challenge: challenges.storage-make-service-refuse-to-start-without-data-volume
---
::

---

### 🗺️ Diagrama Visual

![💾 Semana 04 • Retos: Los 5 Retos Rotos de Configuración y Storage (+50 XP)](__static__/unit-55-diagrama.svg)


Reproduce, diagnostica (`kubectl describe`, `kubectl get pv,pvc,cm,secrets`) y repara los **5 manifiestos rotos** en `semana-04-configuracion-almacenamiento/2.reto-roto/`:

| # | Archivo | Síntoma |
| :-: | :--- | :--- |
| **01** | `01-configmap-clave-inexistente.yaml` | `CreateContainerConfigError` |
| **02** | `02-secret-base64-roto.yaml` | `CreateContainerConfigError` (`secretKeyRef`) |
| **03** | `03-pvc-pendiente-storageclass.yaml` | `PVC` atascado en `Pending` |
| **04** | `04-volumen-mountpath-roto.yaml` | `volumeMounts.name` != `volumes.name` |
| **05** | `05-configmap-volumen-roto.yaml` | `ContainerCreating` (`MountVolume.SetUp failed`) |

### Entrega en GitHub (+50 XP)

**1. Prepara tu rama.** Crea un [fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/fork) si aún no lo tienes. En una terminal con Git, sustituye `TU-USUARIO` por tu nombre de GitHub. Usa una carpeta distinta de la copia de práctica.

```bash
usuario=TU-USUARIO
if [ ! -d "$HOME/kubecafe-entregas/.git" ]; then
  git clone "https://github.com/$usuario/Fundamentos-Kubernetes.git" "$HOME/kubecafe-entregas"
fi
cd "$HOME/kubecafe-entregas" && git remote -v
```

Comprueba que `origin` apunta a tu cuenta. Si ya tienes una entrega en curso, vuelve a su rama con `git switch "$usuario/semana-04"` y pasa al paso 3. Para empezar una nueva, [sincroniza tu fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/como-sincronizar-tu-fork.md) y ejecuta lo siguiente con el árbol de trabajo limpio.

```bash
git switch main && git pull --ff-only origin main && git switch -c "$usuario/semana-04"
```

**2. Copia los retos.** Conserva los nombres originales y edita solo las copias de tu carpeta personal.

```bash
destino="aportes-comunidad/soluciones-retos/$usuario/semana-04"
mkdir -p "$destino"
cp -n semana-04-configuracion-almacenamiento/2.reto-roto/*.yaml "$destino/"
ls "$destino"
```

**3. Corrige y valida.** Debes tener **5 archivos YAML**. Reproduce el fallo, corrige la copia y comprueba el resultado. Repite la validación después de cada cambio.

```bash
./scripts/verificar-reto.sh "$usuario" semana-04
git status --short
```

**4. Envía la solución.** Cuando pase la validación, revisa que solo incluyas tus soluciones. Sigue la [guía de entrega](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/CONTRIBUTING.md) para hacer el commit, subir la rama y abrir el Pull Request hacia `main` del repositorio original. Comprueba en GitHub que las validaciones estén en verde.
