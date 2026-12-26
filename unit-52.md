---
kind: unit

title: "💾 Semana 04 • Lab 3: Secrets (Credenciales Sensibles)"

name: modulo-04-lab-03-secrets

createdAt: 2026-11-20
updatedAt: 2026-12-25

playgrounds:
  k3s: {}
---

# 🔐 Lab 3: `Secrets` para Credenciales Sensibles (`Opaque`)

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes)
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama de Componentes

![💾 Semana 04 • Lab 3: Secrets (Credenciales Sensibles)](__static__/unit-52-diagrama.svg)

### 💡 Explicación sencilla
- Los **`Secrets`** guardan contraseñas, tokens o API Keys separados del código (codificados en Base64 en `etcd`).
- En este lab desplegamos una **app de 3 capas** compartiendo `kubecafe-receta-secreta`: **Frontend Nginx** (`NodePort :30085`, inyecta `X-API-Key` del `Secret`) ➔ **Backend Python** (`ClusterIP :5000`, valida la `API_KEY` montada `readOnly`) ➔ **PostgreSQL** (`ClusterIP :5432`, arranca con `DB_USER`/`DB_PASS` del `Secret`).

### Paso a paso y Respuesta Esperada
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
kubectl apply -f semana-04-configuracion-almacenamiento/1.ejemplos/03-secret-credenciales.yaml
kubectl wait --for=condition=available deployment/db-postgres deployment/backend-api deployment/frontend-secret-web --timeout=120s

# 1. Listar Secrets y ver sus claves (sin exponer los valores)
kubectl get secrets
kubectl describe secret kubecafe-receta-secreta
kubectl get secret kubecafe-receta-secreta -o yaml
kubectl get secret kubecafe-receta-secreta -o jsonpath='{.data.DB_PASS}' | base64 -d && echo

# 2. Revisar en el Backend los Secrets (Environment y Mounts) y validar con exec
kubectl describe pod -l app=backend-api
kubectl exec deployment/backend-api -- env | grep -E "DB_USER|DB_PASS|POSTGRES_DB"
kubectl exec deployment/backend-api -- cat /etc/kubecafe/API_KEY

# 3. Probar la app vía Frontend NodePort (:30085) y verificar que sin API_KEY rechaza (401)
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
curl -s http://$NODE_IP:30085/api/status
```
> 💡 **Respuesta esperada en `/api/status`:**
> ```json
> {"status": "ok", "auth": "API_KEY del Secret validada", "db": "db-postgres-svc:5432 CONECTADA", "db_user": "barista_admin", "db_name": "kubecafe"}
> ```

#### Paso 4: Modificar el `ConfigMap` de `index.html` y reiniciar/borrar el Pod (`frontend-secret-web`)
Cuando actualizas un `ConfigMap` montado como volumen, Kubernetes tarda ~60s en sincronizarlo; para aplicarlo **al instante**, reinicia el `Deployment` o borra el Pod:

**1. Actualiza el `ConfigMap` `frontend-secret-html` con el nuevo `index.html` (v2):**
```bash
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: frontend-secret-html
data:
  index.html: |
    <!DOCTYPE html>
    <html lang="es">
    <head><meta charset="UTF-8"><title>KubeCafé v2 — Secret + ConfigMap</title></head>
    <body style="font-family:sans-serif;background:#0f172a;color:#f8fafc;padding:2rem;">
      <h1>🔐 KubeCafé v2 — Frontend ➔ Backend ➔ PostgreSQL (ConfigMap actualizado)</h1>
      <p>El Frontend reenvía <code>X-API-Key</code> desde el <b>Secret</b> hacia el Backend:</p>
      <pre id="out" style="background:#1e293b;padding:1rem;border-radius:8px;">Consultando /api/status...</pre>
      <script>
        fetch('/api/status')
          .then(r => r.json())
          .then(d => document.getElementById('out').textContent = JSON.stringify(d, null, 2))
          .catch(e => document.getElementById('out').textContent = 'Error: ' + e);
      </script>
    </body>
    </html>
EOF
```
> 💡 **Respuesta esperada:** `configmap/frontend-secret-html configured`

**2. Reinicia el `Deployment` (o borra el Pod) para que tome el cambio de inmediato:**
```bash
# Opción A: Reinicio ordenado
kubectl rollout restart deployment/frontend-secret-web
kubectl rollout status deployment/frontend-secret-web

# Opción B (alternativa): Borrar el Pod manualmente
# kubectl delete pod -l app=frontend-secret-web
# kubectl wait --for=condition=ready pod -l app=frontend-secret-web --timeout=60s
```
> 💡 **Respuesta esperada:**
> ```text
> deployment.apps/frontend-secret-web restarted
> deployment "frontend-secret-web" successfully rolled out
> ```

**3. Verifica el nuevo `index.html` y la conexión con el Backend vía `NodePort` (`:30085`):**
```bash
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
curl -s http://$NODE_IP:30085 | grep h1
curl -s http://$NODE_IP:30085/api/status
```
> 💡 **Respuesta esperada:**
> - HTML: `<h1>🔐 KubeCafé v2 — Frontend ➔ Backend ➔ PostgreSQL (ConfigMap actualizado)</h1>`
> - API: `{"status": "ok", "auth": "API_KEY del Secret validada", "db": "db-postgres-svc:5432 CONECTADA", "db_user": "barista_admin", "db_name": "kubecafe"}`
