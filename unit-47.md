---
kind: unit

title: "🌐 Semana 03 • Lab 7: Service LoadBalancer con Cilium (IPPool + L2)"

name: modulo-03-lab-07-cilium-loadbalancer

createdAt: 2026-11-17
updatedAt: 2026-12-25

challenges:
  networking-reach-endpoint-through-another-interface: {}
---

# ⚖️ Laboratorio 7: Service `LoadBalancer` con Cilium (`IPPool` + `L2 Announcements`)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.networking-reach-endpoint-through-another-interface
---
::

---

En un clúster propio o en **iximiuz Kubernetes Cluster Playground** (red `172.16.0.0/24` sobre `eth0`), un `Service` de tipo `LoadBalancer` queda en `<pending>` a menos que un controlador asigne IPs. **Cilium** asigna IPs de un rango y las anuncia por ARP en la red local.

### 🗺️ Diagrama de Componentes

![🌐 Semana 03 • Lab 7: Service LoadBalancer con Cilium (IPPool + L2)](__static__/unit-47-diagrama.svg)

### 🧩 ¿Qué hace cada recurso?
- **`CiliumLoadBalancerIPPool` (`10a`):** Define la "caja de IPs disponibles" (`172.16.0.200` a `172.16.0.240`).
- **`CiliumL2AnnouncementPolicy` (`10a`):** Le dice a Cilium en qué interfaz (`eth0`) debe anunciar esas IPs por ARP (*"yo tengo esta IP"*).
- **`Deployment` (`10b`):** Crea 2 Pods con una página web KubeCafé UTF-8 que muestra qué Pod responde (`$HOSTNAME`).
- **`Service LoadBalancer` (`10b`):** Toma una `EXTERNAL-IP` del Pool y reparte el tráfico entre los 2 Pods (`allocateLoadBalancerNodePorts: false` evita abrir un `NodePort` extra).

### Paso 1: Verifica y habilita L2 Announcements en Cilium
```bash
cilium config view | grep -E "enable-l2-announcements|l2-pod-announcements"
helm repo add cilium https://helm.cilium.io/ && helm repo update
helm upgrade cilium cilium/cilium --namespace kube-system --reuse-values \
  --set l2announcements.enabled=true --set externalIPs.enabled=true
kubectl -n kube-system rollout restart deployment/cilium-operator daemonset/cilium
cilium status --wait
```

### Paso 2: Aplica primero la configuración de Cilium (`10a`) y luego la App (`10b`)
```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
kubectl apply -f semana-03-services-gateway/1.ejemplos/10a-cilium-ippool-l2.yaml
kubectl apply -f semana-03-services-gateway/1.ejemplos/10b-service-loadbalancer-app.yaml
kubectl get ciliumloadbalancerippool,ciliuml2announcementpolicy
kubectl get svc kubecafe-lb-svc
```

### Paso 3: Prueba en terminal y en navegador externo (Contenedor Firefox `:3000`)
```bash
LB_IP=$(kubectl get svc kubecafe-lb-svc -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
echo "IP del LoadBalancer: $LB_IP"

# Verificar cabeceras HTTP 200 OK:
curl -I http://$LB_IP

# Probar 6 peticiones seguidas viendo el balanceo entre Pods:
for i in $(seq 1 6); do
  printf "Petición %d -> " "$i"
  curl -s http://$LB_IP | grep -o "kubecafe-lb-app-[a-z0-9-]*"
done

# Navegador gráfico dentro de iximiuz:
docker run -d --name firefox -p 3000:3000 --shm-size="1gb" lscr.io/linuxserver/firefox:latest
```
> 💡 **Respuesta esperada:** Verás `HTTP/1.1 200 OK` en `curl -I` y 6 líneas alternando entre los 2 Pods `kubecafe-lb-app-...`. En **Expose HTTP(S) Ports** elige `dev-machine`, puerto **`3000`**, haz clic en **EXPOSE** y abre `http://172.16.0.200`.
