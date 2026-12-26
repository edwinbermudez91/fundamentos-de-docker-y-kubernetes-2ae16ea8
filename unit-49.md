---
kind: unit

title: "🌐 Semana 03 • Retos: Los 4 Retos Rotos de Redes y Gateway API (+40 XP)"

name: modulo-03-retos-rotos

createdAt: 2026-11-17
updatedAt: 2026-12-25
playgrounds:
  k3s: {}
---

# 💥 Los 4 Retos Rotos de la Semana 03 (+40 XP)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.access-docker-container-with-no-published-ports
---
::

---

### 🗺️ Diagrama Visual

![🌐 Semana 03 • Retos: Los 4 Retos Rotos de Redes y Gateway API (+40 XP)](__static__/unit-49-diagrama.svg)


Cada archivo en `semana-03-services-gateway/2.reto-roto/` tiene un fallo real de producción. Diagnostícalos, repáralos y sube tus soluciones a `aportes-comunidad/soluciones-retos/TU-USUARIO/semana-03/`.

1. **`01-service-selector-roto.yaml`**: El Service tiene `0` EndpointSlices (`spec.selector` vs `labels`).
2. **`02-service-targetport-incorrecto.yaml`**: *Connection refused* (`targetPort` vs `containerPort`).
3. **`03-nodeport-fuera-de-rango.yaml`**: `nodePort` fuera del rango `30000–32767`.
4. **`04-httproute-parentref-roto.yaml`**: `parentRefs` apunta a un `Gateway` inexistente.

### Entrega en GitHub (+40 XP)

**1. Prepara tu rama.** Crea un [fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/fork) si aún no lo tienes. En una terminal con Git, sustituye `TU-USUARIO` por tu nombre de GitHub. Usa una carpeta distinta de la copia de práctica.

```bash
usuario=TU-USUARIO
if [ ! -d "$HOME/kubecafe-entregas/.git" ]; then
  git clone "https://github.com/$usuario/Fundamentos-Kubernetes.git" "$HOME/kubecafe-entregas"
fi
cd "$HOME/kubecafe-entregas" && git remote -v
```

Comprueba que `origin` apunta a tu cuenta. Si ya tienes una entrega en curso, vuelve a su rama con `git switch "$usuario/semana-03"` y pasa al paso 3. Para empezar una nueva, [sincroniza tu fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/como-sincronizar-tu-fork.md) y ejecuta lo siguiente con el árbol de trabajo limpio.

```bash
git switch main && git pull --ff-only origin main && git switch -c "$usuario/semana-03"
```

**2. Copia los retos.** Conserva los nombres originales y edita solo las copias de tu carpeta personal.

```bash
destino="aportes-comunidad/soluciones-retos/$usuario/semana-03"
mkdir -p "$destino"
cp -n semana-03-services-gateway/2.reto-roto/*.yaml "$destino/"
ls "$destino"
```

**3. Corrige y valida.** Debes tener **4 archivos YAML**. Reproduce el fallo, corrige la copia y comprueba el resultado. Repite la validación después de cada cambio.

```bash
./scripts/verificar-reto.sh "$usuario" semana-03
git status --short
```

**4. Envía la solución.** Cuando pase la validación, revisa que solo incluyas tus soluciones. Sigue la [guía de entrega](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/CONTRIBUTING.md) para hacer el commit, subir la rama y abrir el Pull Request hacia `main` del repositorio original. Comprueba en GitHub que las validaciones estén en verde.

## 📔 ¡Suma +10 XP extra con tu Bitácora Semanal!
Registra tu aprendizaje en el **[Formulario de Bitácora Semanal](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=bitacora-semanal.yml)**.
