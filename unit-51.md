---
kind: unit

title: "💾 Semana 04 • Lab 1 y 2: ConfigMaps (Variables y Archivos)"

name: modulo-04-lab-01-02-configmaps

createdAt: 2026-11-20
updatedAt: 2026-12-25

playgrounds:
  k3s: {}
---

# 🧂 Labs 1 y 2: `ConfigMaps` como Variables de Entorno y Archivos

### 🎯 Consola Interactiva en iximiuz Labs (Clúster Kubernetes)
::card
---
:playground: playgrounds.k3s
---
::

---

### 🗺️ Diagrama de Componentes (Lab 2 — Nginx con `ConfigMap`)

![💾 Semana 04 • Lab 1 y 2: ConfigMaps (Variables y Archivos)](__static__/unit-51-diagrama.svg)

### Lab 1: `ConfigMap` como Variables de Entorno (`envFrom`)
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
kubectl apply -f semana-04-configuracion-almacenamiento/1.ejemplos/01-configmap-variables-entorno.yaml
kubectl wait --for=condition=ready pod/barista-config-env --timeout=60s

# 1. Listar y acceder al contenido del ConfigMap (forma corta: cm)
kubectl get cm
kubectl describe configmap kubecafe-config
kubectl get configmap kubecafe-config -o yaml

# 2. Ver en el Pod que está leyendo el ConfigMap (Environment Variables from)
kubectl describe pod barista-config-env

# 3. Ver logs y validar las variables dentro del contenedor con exec
kubectl logs barista-config-env
kubectl exec barista-config-env -- env | grep -E "NOMBRE_LOCAL|MONEDA|PRECIO_TINTO|MODO_DEBUG"
```
> 💡 **Respuesta esperada:**
> ```text
> === Configuración de KubeCafé Medellín ===
> Moneda: COP | Precio Tinto: 3500 | Debug: false
> ```

### Lab 2: `ConfigMap` para HTML, Config de Nginx (`default.conf`) y `Service NodePort`
```bash
kubectl apply -f semana-04-configuracion-almacenamiento/1.ejemplos/02-configmap-volumen-archivo.yaml
kubectl wait --for=condition=ready pod -l app=menu-config-web --timeout=60s
kubectl get cm
kubectl get svc menu-config-svc

# Verificar ambos archivos montados desde ConfigMaps dentro del contenedor
kubectl exec deployment/menu-config-web -- ls -la /usr/share/nginx/html /etc/nginx/conf.d
kubectl exec deployment/menu-config-web -- cat /usr/share/nginx/html/index.html
kubectl exec deployment/menu-config-web -- cat /etc/nginx/conf.d/default.conf

# Probar el Service NodePort (:30084) directo contra el nodo
NODE_IP=$(kubectl get nodes -o jsonpath='{.items[0].status.addresses[?(@.type=="InternalIP")].address}')
curl -i http://$NODE_IP:30084/healthz
curl -s http://$NODE_IP:30084 | grep -E "h1|li"
```
> 💡 **Respuesta esperada:** En `/healthz` verás `OK - Nginx configurado desde ConfigMap`, y en `/` el header `X-KubeCafe-Config: ConfigMap-Nginx` junto al menú HTML de KubeCafé.

#### Cambiar a otro `ConfigMap` y recrear el Pod (`v2`)
```bash
# 1. Crear el nuevo ConfigMap (kubecafe-nginx-conf-v2)
kubectl apply -f - <<'EOF'
apiVersion: v1
kind: ConfigMap
metadata:
  name: kubecafe-nginx-conf-v2
data:
  default.conf: |
    server {
        listen 80;
        server_name localhost;
        location / {
            root /usr/share/nginx/html;
            index index.html;
            add_header X-KubeCafe-Config "ConfigMap-Nginx-v2" always;
        }
        location /healthz {
            default_type text/plain;
            return 200 "OK - Nginx v2 desde nuevo ConfigMap\n";
        }
    }
EOF

# 2. Apuntar el Deployment al nuevo ConfigMap (recrea el Pod automáticamente)
kubectl patch deployment menu-config-web --type=strategic -p '{
  "spec": {
    "template": {
      "spec": {
        "volumes": [
          {
            "name": "nginx-conf-vol",
            "configMap": {
              "name": "kubecafe-nginx-conf-v2"
            }
          }
        ]
      }
    }
  }
}'

kubectl rollout status deployment/menu-config-web
kubectl describe pod -l app=menu-config-web | grep -A 3 "nginx-conf-vol"
curl -i http://$NODE_IP:30084/healthz
```
