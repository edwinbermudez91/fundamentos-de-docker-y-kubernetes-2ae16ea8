---
kind: unit

title: "🌐 Semana 03 • Lab 9: Canary Deployment con Gateway API (80% / 20%)"

name: modulo-03-lab-09-canary-gateway

createdAt: 2026-11-19
updatedAt: 2026-12-25

challenges:
  linux-inspect-network-interfaces-and-routes: {}
---

# 🚦 Laboratorio 9: Canary con Gateway API (`80%` / `20%`) + Monitor Visual

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.linux-inspect-network-interfaces-and-routes
---
::

---

A diferencia del **Laboratorio 6** (donde el porcentaje dependía del número de Pods detrás de un mismo `Service`), con **Gateway API** controlas el porcentaje exacto (`weight: 80` / `weight: 20`) en el `HTTPRoute` sin importar cuántas réplicas tenga cada Deployment.

### 🗺️ Diagrama de Componentes

![🌐 Semana 03 • Lab 9: Canary Deployment con Gateway API (80% / 20%)](__static__/unit-48a-diagrama.svg)

### Paso 1: Aplica el manifiesto y prueba por CLI
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
kubectl apply -f semana-03-services-gateway/1.ejemplos/07-gateway-canary-deployment.yaml
kubectl get httproute menu-canary-route

GW_IP=$(kubectl get gateway kubecafe-gateway -o jsonpath='{.status.addresses[0].value}')
echo "Gateway IP: $GW_IP"

for i in $(seq 1 10); do
  curl -s http://$GW_IP/canary
done
```
> 💡 **Observa:** Alrededor de **8 respuestas** dirán `Menu v1.0 (Estable - 80%)` y **2** dirán `Menu v2.0 (Canary - 20%)`. Para pasar el 100% del tráfico a `v2`, solo cambia `weight: 0` en `menu-v1-svc` y `weight: 100` en `menu-v2-svc`.

### Paso 2: Visualizar en navegador externo (Contenedor Firefox `:3000`)
Si aún no tienes corriendo el contenedor Firefox en `dev-machine`:
```bash
docker run -d --name firefox -p 3000:3000 --shm-size="1gb" lscr.io/linuxserver/firefox:latest
```
Abre **Expose HTTP(S) Ports** en iximiuz (`dev-machine`, puerto **`3000`**), haz clic en **EXPOSE** y entra a:
```text
http://<GW_IP>/canary-ui
```
