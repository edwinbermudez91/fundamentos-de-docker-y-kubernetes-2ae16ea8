---
kind: unit

title: "🐳 Semana 00 • Lab 3: Redes en Docker y Comunicación entre Microservicios"

name: modulo-00-lab-03-redes

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  docker-networking-create-user-defined-bridge: {}
---

# 🧪 Laboratorio 3: Redes en Docker y Comunicación entre Microservicios

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.docker-networking-create-user-defined-bridge
---
::

---

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-00-fundamentos-docker](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

¿Cómo se comunican dos contenedores entre sí? Es muy común intentar conectar el Contenedor A con el Contenedor B usando `http://localhost:8080`, pero esto no funciona debido al aislamiento de red de cada contenedor.

### ☕ La Analogía Paisa: El Walkie-Talkie del Metro
Cada contenedor vive en su propio mundo aislado (**Network Namespace**): su propio `localhost (127.0.0.1)` solo se refiere a sí mismo.  
Para que el carrito del Metro (`carrito-san-antonio`) le pida café a la greca central del sótano (`greca-central`), ambos deben sintonizar la misma frecuencia de radio (**Docker Custom Bridge Network**) y llamarse por su nombre:

![🐳 Semana 00 • Lab 3: Redes en Docker y Comunicación entre Microservicios](__static__/unit-13-diagrama.svg)

### Arquitectura de los Microservicios:
* **Backend (`greca-backend:v1.0`):** Microservicio interno en puerto `8080` que mantiene el inventario de tintos. No necesita exponer puertos al host (`-p`).
* **Cliente (`carrito-cliente:v1.0`):** Microservicio en puerto `8081` que recibe peticiones externas y consulta a `greca-central:8080` utilizando el DNS interno de Docker.

### Paso a paso práctico con Rutas Absolutas:

**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
# 1. Construir las imágenes de ambos microservicios usando rutas absolutas
docker build -t greca-backend:v1.0 $PWD/semana-00-fundamentos-docker/1.ejemplos/03-redes-comunicacion-contenedores/backend-api
docker build -t carrito-cliente:v1.0 $PWD/semana-00-fundamentos-docker/1.ejemplos/03-redes-comunicacion-contenedores/cliente-app

# 2. Crear una red bridge personalizada (aislamiento y DNS automático por nombre)
docker network create red-cafetera

# 3. Iniciar el Backend (Greca Central) dentro de la red (puerto interno 8080)
docker run -d \
  --name greca-central \
  --network red-cafetera \
  greca-backend:v1.0

# 4. Iniciar el Cliente (Carrito San Antonio) en la misma red conectando con el backend por nombre
docker run -d \
  --name carrito-san-antonio \
  --network red-cafetera \
  -p 8081:8081 \
  -e BACKEND_HOST="greca-central" \
  carrito-cliente:v1.0

# 5. Probar la comunicación (Navegador en http://localhost:8081 o con curl)
curl http://localhost:8081

# 6. Inspeccionar la red para ver las IPs privadas asignadas a cada contenedor
docker network inspect red-cafetera

# 7. Escaneo de seguridad y configuración con Trivy usando rutas absolutas
trivy image --severity HIGH,CRITICAL greca-backend:v1.0
trivy image --severity HIGH,CRITICAL carrito-cliente:v1.0
trivy config $PWD/semana-00-fundamentos-docker/1.ejemplos/03-redes-comunicacion-contenedores/backend-api
trivy config $PWD/semana-00-fundamentos-docker/1.ejemplos/03-redes-comunicacion-contenedores/cliente-app

# 8. Limpieza
docker rm -f greca-central carrito-san-antonio
docker network rm red-cafetera
```

> [!NOTE]
> ☸️ **El Puente a Kubernetes:**  
> En Kubernetes, las redes bridge de Docker son reemplazadas por el **CNI (Container Network Interface)** y los contenedores se descubren mediante **Services (`ClusterIP`)** gracias al servicio interno de **CoreDNS**.

---
