---
kind: unit

title: "🌐 Semana 03 • Conceptos: Services, EndpointSlices, CoreDNS y Cilium Gateway API"

name: modulo-03-redes-services-gateway

createdAt: 2026-10-23
updatedAt: 2026-11-19
challenges:
  kubernetes-identify-workloads-behind-unexpected-requests: {}
---

# 🌐 Semana 03: Conectando Todo — Services, CoreDNS y Cilium Gateway API

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.kubernetes-identify-workloads-behind-unexpected-requests
---
::

---

### 🗺️ Diagrama Visual

![🌐 Semana 03 • Conceptos: Services, EndpointSlices, CoreDNS y Cilium Gateway API](__static__/unit-40-diagrama.svg)

### Workshop De Cero a Capitán en Kubernetes — Cloud Native Medellín 🏔️☕

* **Repositorio Oficial:** [Fundamentos-Kubernetes en GitHub](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-03-services-gateway)
* **Diapositivas (PDF):** [3.KubeCafe-Services-y-Gateway-API.pdf](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/diapositivas/3.KubeCafe-Services-y-Gateway-API.pdf)
* **Panel Interactivo 360°:** [Abrir en el Navegador](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/panel-interactivo-kubecafe.html)

---

## 🎯 Objetivo de la Semana 03

En la Semana 02 vimos cómo un `Deployment` crea y reemplaza Pods automáticamente (*Self-Healing* y *Rolling Updates*). Pero eso trae un problema: **cada Pod nuevo nace con una IP diferente**.

En esta semana aprenderás cómo darles **conectividad estable** a tus aplicaciones:
1. **Services (`ClusterIP` y `NodePort`)**: IP virtual y puerto estables frente a Pods efímeros.
2. **EndpointSlices**: La lista dinámica de IPs de Pods sanos detrás de un Service.
3. **CoreDNS**: Cómo los Pods se encuentran por **nombre** (`cocina-svc`) sin memorizar IPs.
4. **Cilium Gateway API (`Gateway` + `HTTPRoute`)**: El estándar moderno de enrutamiento HTTP/HTTPS que reemplaza al antiguo `Ingress`.

---

## ☕ Analogía en KubeCafé

| Concepto Kubernetes | Analogía en KubeCafé | Función |
| :--- | :--- | :--- |
| **Pod (IP efímera)** | Mesa de Barismo | Cambia de ubicación/IP si un barista se reemplaza. |
| **Service (`ClusterIP`)** | Mesero Interno | Punto fijo interno: siempre responde en la misma IP virtual. |
| **Service (`NodePort`)** | Ventanilla en la Calle (`:30080`) | Expone un puerto fijo en todos los Worker Nodes (`30000–32767`). |
| **EndpointSlices** | Libreta del Mesero | Lista actualizada de qué baristas están sanos (`Ready`) y atendiendo. |
| **CoreDNS** | Directorio Telefónico | Traduce `cocina-svc` a la IP del Service automáticamente. |
| **Gateway (Cilium)** | Puerta Principal | Único punto de entrada HTTP/HTTPS al clúster. |
| **HTTPRoute** | Recepcionista | Lee la ruta (`/cocina`, `/menu`) y envía al Service correcto. |

---

## 📚 Documentación Oficial de Referencia

* [Service en Kubernetes](https://kubernetes.io/es/docs/concepts/services-networking/service/)
* [EndpointSlices](https://kubernetes.io/docs/concepts/services-networking/endpoint-slices/)
* [DNS para Services y Pods (CoreDNS)](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
* [Kubernetes Gateway API](https://gateway-api.sigs.k8s.io/)
* [Cilium Gateway API](https://docs.cilium.io/en/stable/network/servicemesh/gateway-api/gateway-api/)
