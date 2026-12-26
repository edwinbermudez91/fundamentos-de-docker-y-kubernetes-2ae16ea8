---
kind: training

title: |-
  Fundamentos De Docker y Kubernetes — De Cero a Capitán

description: |-
  Workshop práctico de 7 semanas + Proyecto Final «KubeCafé Express» por Cloud Native Medellín. Aprende desde Docker hasta Kubernetes (Pods, Deployments, Cilium, Storage, Seguridad PSS, Helm y Argo CD GitOps) con laboratorios reales, la analogía del tinto colombiano, «Retos Rotos» y la ruta a Almirante K8s (1,000 XP).

workingTitle: De Cero a Capitán en Kubernetes (Cloud Native Medellín)
note: Training oficial basado en el repositorio https://github.com/edwinbermudez91/Fundamentos-Kubernetes de la comunidad Cloud Native Medellín.

categories:
- containers
- kubernetes

tagz:
- k8s
- CloudNativeMedellin
- HandsOn

createdAt: 2026-10-23
updatedAt: 2026-12-25

cover: __static__/cover.png
---

# ☸️ De Cero a Capitán en Kubernetes
### Workshop Práctico de 7 Semanas + Proyecto Final KubeCafé Express — Cloud Native Medellín 🏔️☕

![De Cero a Capitán en Kubernetes — Cloud Native Medellín](__static__/cover.png)

> **Un entrenamiento vivo, interactivo y abierto, construido por y para la comunidad.**  
> Aprende haciendo, rompe cosas sin miedo en tu laboratorio y da tus primeros pasos en el ecosistema Cloud Native y Open Source.

| ☸️ **Orquestación:** [Kubernetes](https://kubernetes.io/es/) | 🐳 **Contenedores:** [Docker](https://www.docker.com/) | 🏔️ **Comunidad:** [Cloud Native Medellín](https://community.cncf.io/cloud-native-medellin/) |
| :--- | :--- | :--- |
| 🐙 **Repositorio GitHub:** [Fundamentos-Kubernetes](https://github.com/edwinbermudez91/Fundamentos-Kubernetes) | 🎮 **Simulador K8s:** [KubeCafé Interactivo](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html) | 📺 **YouTube:** [@CloudNativeColombia](https://www.youtube.com/@CloudNativeColombia) |

---

## Empieza aquí

1. Abre **Semana 00 → Fundamentos de Docker** y continúa con **Lab 1 · Nginx en Alpine**. En la terminal, ejecuta `docker version`. Debes ver las secciones `Client` y `Server`. Si falta la segunda, inicia Docker o abre una consola con Docker disponible.
2. Ejecuta los bloques en orden. En una consola nueva, vuelve a preparar el repositorio. Cuando veas `semana-00-fundamentos-docker`, ya estás en la carpeta correcta. Los ejemplos que usan `$PWD` parten de ahí.
3. Comprueba el resultado antes de limpiar. En el primer laboratorio, busca **HTTP 200** en la respuesta de Nginx. Libera el puerto 8080 antes de pasar a Python.
4. Al final de cada semana, abre **Retos Rotos**. Para guardar tus soluciones en GitHub, sigue la sección de entrega en tu propia copia del repositorio (*fork*). Guarda el trabajo antes de cerrar una sesión temporal.

**¿Ya empezaste?** Consulta la [matriz de competencias](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/competencias.md) para elegir qué repasar y la [guía para sincronizar tu fork](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/como-sincronizar-tu-fork.md) para incorporar cambios de la [edición 1.0.1](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/CHANGELOG.md).

---

## 🔗 Enlaces Oficiales y Comunidad

* 🎮 **Simulador Visual Interactivo KubeCafé (Cómo Opera Kubernetes):**  
  [https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

* 📺 **Canal de YouTube Oficial con Grabaciones de Clases:**  
  [https://www.youtube.com/@CloudNativeColombia](https://www.youtube.com/@CloudNativeColombia)

* 🐙 **Repositorio del Workshop en GitHub:**  
  [https://github.com/edwinbermudez91/Fundamentos-Kubernetes](https://github.com/edwinbermudez91/Fundamentos-Kubernetes)  
  *(Aquí encontrarás todos los códigos fuente, manifiestos YAML, retos semanales y guías paso a paso)*.

* 🏔️ **Comunidad Cloud Native Medellín (Capítulo Oficial CNCF):**  
  [https://community.cncf.io/cloud-native-medellin/](https://community.cncf.io/cloud-native-medellin/)  
  *(Únete para asistir a meetups presenciales y virtuales, workshops y conectar con la comunidad)*.

* 🌐 **Sitio Web de Cloud Native Medellín:**  
  [https://cloudnativemedellin.com/](https://cloudnativemedellin.com/)

* 🇨🇴 **Hub Nacional Cloud Native Colombia (Linktree):**  
  [https://linktr.ee/colombiacloudnative](https://linktr.ee/colombiacloudnative)  
  *(Acceso a capítulos regionales de Medellín, Bogotá, Cali, Barranquilla y conferencias KCD Colombia)*.

---

## 🎯 ¿De qué se trata este entrenamiento?

Este training condensa el contenido del workshop **«De Cero a Capitán en Kubernetes»** diseñado por la comunidad de **Cloud Native Medellín**. El objetivo es llevarte de forma progresiva y sin tecnicismos innecesarios desde cómo funciona un contenedor aislado en Docker hasta desplegar, escalar, conectar y proteger arquitecturas multinivel en Kubernetes.

### 💡 Filosofía de aprendizaje:
1. **Aprender haciendo (Hands-on):** Menos diapositivas y más terminal. Cada concepto viene acompañado de laboratorios interactivos y manifiestos reproducibles.
2. **Caza de errores reales (Retos Rotos):** En cada módulo te enfrentarás a un manifiesto YAML que falla a propósito con errores típicos de la vida real (`ImagePullBackOff`, `CrashLoopBackOff`, errores de puertos, problemas de sintaxis) para que aprendas a diagnosticar como un profesional.
3. **Gamificación y Open Source:** Al resolver retos y enviar tus Pull Requests al repositorio oficial en GitHub, irás subiendo en los rangos de navegación marítima de la tripulación.

---

## ☕ La Analogía del Tinto Colombiano (El Hilo Conductor)

Para entender Kubernetes sin dolor de cabeza, a lo largo de este workshop usamos una analogía 100% colombiana: **una red de carritos de tinto en las estaciones del Metro de Medellín**:

| Componente | Analogía del Tinto Paisa ☕ | Explicación Técnica |
| :--- | :--- | :--- |
| **Código Fuente** | Los granos de café crudos | Tu aplicación (`app.py`, `index.js`, `main.go`). |
| **`Dockerfile`** | La receta secreta del café | Instrucciones paso a paso para tostar, moler y empaquetar la app. |
| **Imagen OCI / Docker** | La bolsa de café molido sellada al vacío | Paquete inmutable y estándar que sabe igual aquí o en cualquier servidor del mundo. |
| **Contenedor** | La greca encendida preparando tinto | La instancia en ejecución de la imagen, lista para despachar peticiones. |
| **Pod** | El carrito de tintos completo | La unidad mínima en K8s. Agrupa la greca, vasitos y azúcar compartiendo red (IP) y almacenamiento. |
| **Worker Node** | La estación física del Metro (ej. San Antonio) | El servidor físico o virtual que provee CPU, RAM y red para alojar los carritos. |
| **Control Plane** | La administración central del Metro | El cerebro de Kubernetes: monitorea la demanda, planifica y envía reemplazos si una greca se apaga. |
| **Deployment** | La flota estándar de carritos autorreparables | Mantiene siempre la cantidad deseada de carritos activos y permite cambiarlos sin suspender el servicio. |
| **Service** | El punto de información y fila única | Da una IP y DNS estable para que los usuarios compren tinto sin importar qué carrito atienda. |
| **Gateway API (Cilium)** | La puerta principal y recepcionista de KubeCafé | Dirige el tráfico HTTP/HTTPS que viene de la calle hacia el Service adecuado según la ruta URL (`HTTPRoute`). |

---

## 🗺️ Mapa de Ruta del Programa (Semanas 00–06 + Proyecto Final)

```
[Semana 00] 🐳 Fundamentos de Docker: De Código a Contenedor
     │
     ▼
[Semana 01] 🌱 Arquitectura y Pods: El motor por dentro y tu primer Pod
     │
     ▼
[Semana 02] 🔄 Deployments y Réplicas: Despliegues sin caídas y autorreparación
     │
     ▼
[Semana 03] 🌐 Redes en K8s: Services, EndpointSlices, CoreDNS y Cilium Gateway API
     │
     ▼
[Semana 04] 💾 Configuración y Persistencia: ConfigMaps, Secrets y PVCs
     │
     ▼
[Semana 05] 🛡️ Salud y Seguridad: Probes, Requests/Limits y RBAC
     │
     ▼
[Semana 06] ⚓ Helm: Empaquetado, Go templates, upgrade/rollback y helm test
     │
     ▼
[Proyecto Final] 🎓 KubeCafé Express: Docker + Harbor + StatefulSet + NetworkPolicy + Helm + Argo CD + Prometheus/Grafana (+250 XP)
```

### Tabla de Módulos

| Semana | Módulo | Temas Clave | Guía y retos |
| :---: | :--- | :--- | :---: |
| **00** | **🐳 Semana 00: Fundamentos de Docker** | `Dockerfile`, capas OCI, redes, volúmenes, Harbor, Ollama (IA), Trivy y Kind load. | [5 retos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-00-fundamentos-docker/README.md) |
| **01** | **🌱 Semana 01: Arquitectura K8s y Pods** | Control Plane vs Nodos, `kubectl`, manifiestos YAML, Pods multicontenedor y Headlamp. | [4 retos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-01-arquitectura/README.md) |
| **02** | **🔄 Semana 02: Deployments y Autorreparación** | ReplicaSets, Deployments, *Rolling Updates*, *Rollbacks*, *Self-healing* y Probes. | [4 retos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-02-deployments/README.md) |
| **03** | **🌐 Semana 03: Redes en Kubernetes** | `ClusterIP`, `NodePort`, `LoadBalancer` (Cilium L2), `CoreDNS`, **Gateway API** y **AI Gateway**. | [4 retos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-03-services-gateway/README.md) |
| **04** | **💾 Semana 04: Configuración y Almacenamiento** | `ConfigMaps`, `Secrets`, `emptyDir` vs `hostPath`, `PV/PVC`, `StorageClass`, `StatefulSet` (MySQL) + `Headless Service` y **5 Retos Rotos**. | [5 retos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-04-configuracion-almacenamiento/README.md) |
| **05** | **🛡️ Semana 05: Operación y Seguridad** | `Startup/Liveness/Readiness Probes`, `OOMKilled`, `ResourceQuota`, `SecurityContext`, `RBAC` y `NetworkPolicy` nativa. | [4 retos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-05-operacion-seguridad/README.md) |
| **06** | **⚓ Semana 06: Empaquetado con Helm** | `Helm Charts`, `values.yaml`, Go templates, `lint`/`template`, `upgrade`/`rollback`, `helm test` y **6 Retos**. | [6 retos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-06-helm/README.md) |
| **PF** | **🎓 Proyecto Final: KubeCafé Express** | Docker `non-root`, **Harbor Registry (Helm)**, PostgreSQL `StatefulSet`, `NetworkPolicy` Zero Trust, `PSS: restricted`, Helm, **Argo CD GitOps** y **Prometheus + Grafana**. | [Opcional](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/proyecto-final/README.md) |

### 📂 Explorar Unidades por Semana (Contraer / Expandir)

<details>
<summary><b>🐳 Semana 00: Fundamentos de Docker (8 unidades — Conceptos, 6 Labs y 5 Retos)</b></summary>

- **Conceptos:** `unit-10` — [Guía Semana 00](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker)
- **Labs 1–6:** [Ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker/1.ejemplos) — Nginx Alpine (`unit-11`), API Python (`unit-12`), Redes (`unit-13`), Volúmenes (`unit-14`), Harbor (`unit-15`), Ollama (`unit-16`)
- **Retos:** [5 Retos Rotos de Docker](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker/2.reto-roto) (`unit-17`)

</details>

<details>
<summary><b>🌱 Semana 01: Arquitectura de Kubernetes y Pods (9 unidades — Conceptos, 7 Labs y 4 Retos)</b></summary>

- **Conceptos:** `unit-20` — [Guía Semana 01](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura)
- **Labs 1–7:** [Ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura/1.ejemplos) — Kind + Headlamp (`unit-21`), Primer Pod (`unit-22`), Multi-contenedor (`unit-23`), Recursos y Env (`unit-24`), Init Containers (`unit-25`), Health Checks (`unit-26`), Ollama y Observabilidad (`unit-27`)
- **Retos:** [4 Retos Rotos de Pods](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-01-arquitectura/2.reto-roto) (`unit-28`)

</details>

<details>
<summary><b>🔄 Semana 02: Deployments y Autorreparación (6 unidades — Conceptos, 5 Labs y 4 Retos)</b></summary>

- **Conceptos:** `unit-30` — [Guía Semana 02](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-02-deployments)
- **Labs 1–5:** [Ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-02-deployments/1.ejemplos) — Primer Deployment (`unit-31`), Rolling Update y Rollback (`unit-32`), Recreate (`unit-33`), Recursos y Probes (`unit-34`)
- **Retos:** [4 Retos Rotos de Deployments](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-02-deployments/2.reto-roto) (`unit-35`)

</details>

<details>
<summary><b>🌐 Semana 03: Redes, Services y Gateway API (13 unidades — Conceptos, 10 Labs y 4 Retos)</b></summary>

- **Conceptos:** `unit-40` — [Guía Semana 03](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-03-services-gateway)
- **Labs 1–10:** [Ejemplos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-03-services-gateway/1.ejemplos) — `ClusterIP` (`unit-41`), `NodePort` (`unit-42`), `CoreDNS` (`unit-43`), `Gateway API` (`unit-44`–`unit-46`), Frontend + Backend y Canary (`unit-47`), AI Gateway y Cilium LoadBalancer (`unit-48`–`unit-48c`) · [🎯 Mock Exams CKNE (Isovalent)](https://labs.isovalent.com/#/ckne)
- **Retos:** [4 Retos Rotos de Redes](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-03-services-gateway/2.reto-roto) (`unit-49`)

</details>

<details>
<summary><b>💾 Semana 04: Configuración y Almacenamiento (8 unidades — Conceptos, 8 Labs y 5 Retos)</b></summary>

- **Conceptos:** `unit-50` — [Guía Semana 04](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-04-configuracion-almacenamiento)
- **Labs 1–2:** [01-configmap-variables-entorno.yaml](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-04-configuracion-almacenamiento/1.ejemplos/01-configmap-variables-entorno.yaml) y [02-configmap-volumen-archivo.yaml](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-04-configuracion-almacenamiento/1.ejemplos/02-configmap-volumen-archivo.yaml) (`unit-51`)
- **Lab 3:** [03-secret-credenciales.yaml](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-04-configuracion-almacenamiento/1.ejemplos/03-secret-credenciales.yaml) (`unit-52`)
- **Lab 4:** [04-volumen-emptydir-vs-hostpath.yaml](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-04-configuracion-almacenamiento/1.ejemplos/04-volumen-emptydir-vs-hostpath.yaml) (`unit-53`)
- **Lab 5:** [05-pv-pvc-paso-a-paso.yaml](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-04-configuracion-almacenamiento/1.ejemplos/05-pv-pvc-paso-a-paso.yaml) (`unit-53a`)
- **Labs 6–7:** [06-pv-pvc-almacenamiento-persistente.yaml](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-04-configuracion-almacenamiento/1.ejemplos/06-pv-pvc-almacenamiento-persistente.yaml) y [07-storageclass-dinamico-stateful.yaml](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-04-configuracion-almacenamiento/1.ejemplos/07-storageclass-dinamico-stateful.yaml) (`unit-54`)
- **Lab 8:** [08-statefulset-mysql-headless-app.yaml](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-04-configuracion-almacenamiento/1.ejemplos/08-statefulset-mysql-headless-app.yaml) (`unit-54a`)
- **Retos:** [5 Retos Rotos de Configuración y Storage](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-04-configuracion-almacenamiento/2.reto-roto) (`unit-55`)

</details>

<details>
<summary><b>🛡️ Semana 05: Operación, Seguridad y RBAC (5 unidades — Conceptos, 6 Labs y 4 Retos) — 🟢 Disponible</b></summary>

- **Conceptos:** `unit-60` — [Guía Semana 05](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-05-operacion-seguridad)
- **Labs 1–2:** [Probes](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-05-operacion-seguridad/1.ejemplos/01-probes-salud-startup-liveness-readiness.yaml) y [OOMKilled](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-05-operacion-seguridad/1.ejemplos/02-recursos-limits-oomkilled.yaml) (`unit-61`)
- **Labs 3–4:** [ResourceQuota/LimitRange](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-05-operacion-seguridad/1.ejemplos/03-namespace-resourcequota-limitrange.yaml) y [SecurityContext](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-05-operacion-seguridad/1.ejemplos/04-security-context-nonroot.yaml) (`unit-62`)
- **Labs 5–6:** [RBAC (`05a`–`05c`)](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-05-operacion-seguridad/1.ejemplos/05a-serviceaccount.yaml) y [NetworkPolicy (`06a`–`06d`)](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/semana-05-operacion-seguridad/1.ejemplos/06a-pods-y-servicio.yaml) (`unit-63`)
- **Retos:** [4 Retos Rotos de Seguridad](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-05-operacion-seguridad/2.reto-roto) (`unit-64`)

</details>

<details>
<summary><b>⚓ Semana 06: Empaquetado con Helm (4 unidades — Conceptos, 5 Labs y 6 Retos)</b></summary>

- **Conceptos:** `unit-70` — [Guía Semana 06](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-06-helm)
- **Labs 1–2:** `bitnami/nginx` y [kubecafe-chart/](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-06-helm/1.ejemplos/kubecafe-chart) (`unit-71`)
- **Labs 3–5:** [Guía Helm](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-06-helm/1.ejemplos) — `lint`/`template`, `upgrade`/`rollback` y `helm test` (`unit-72`)
- **Retos:** [6 Retos Rotos de Helm](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-06-helm/2.reto-roto) (`unit-73`)

</details>

<details open>
<summary><b>🎓 Proyecto Final: KubeCafé Express — GitOps, StatefulSet &amp; Zero Trust (🔥 Activo — +250 XP · Ruta a 1,000 XP)</b></summary>

- **Guía Completa (6 Misiones):** [Proyecto Final KubeCafé Express](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/proyecto-final)
- **Bitácora (+50 XP):** [Plantilla Paso a Paso](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/proyecto-final/bitacora.md)
- **Registry OCI:** [Guía Harbor vía Helm (`harbor.local:30002`)](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/proyecto-final/registry/install-harbor.md)
- **GitOps:** [Guía Argo CD (`NodePort HTTP`)](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/proyecto-final/gitops/install-argocd.md)
- **Observabilidad:** [Guía Prometheus + Grafana (`Helm`)](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/proyecto-final/observability/install-monitoring.md)
- **Bonus Comunidad (+250 XP):** [Formulario Visual de Bonus](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=bonus-comunidad.yml)

</details>

---

## 🎓 Certificado de participación

1. Confirma tu nombre completo en el [Muro de Asistentes](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/ASISTENTES.md). Puedes corregirlo con el [formulario de registro](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=registro-asistente.yml).
2. Entrega los **32 retos de las semanas 00 a 06** mediante Pull Requests y comprueba que pasen las validaciones de GitHub. Las bitácoras semanales, los puntos adicionales y el proyecto final son opcionales para el certificado.
3. Cuando el organizador apruebe la solicitud automática, abre tu [portafolio](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/aportes-comunidad/soluciones-retos) y selecciona **Descargar mi certificado**.

El [certificado](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/certificados/README.md) indica **7 semanas** o **7 semanas + Proyecto Final**. Escanea el QR o introduce el ID `KCF-...` en el [portal de verificación](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/certificados/).

## 🏆 Rangos de Navegación (Gamificación)

A medida que avances en las unidades y envíes tus Pull Requests resolviendo retos o registres tu bitácora semanal en GitHub ([ASISTENTES.md](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/ASISTENTES.md)), sumarás puntos (**+10 XP** registro inicial, **+10 XP** por cada reto roto validado, **+10 XP Bonus** por bitácora semanal, **+250 XP** por el Proyecto Final y hasta **+350 XP** en bonus de producción/comunidad) e irás ascendiendo de rango:

* ⛵ **Marinero (10 XP base):** Te registraste en el muro de tripulantes de `ASISTENTES.md` mediante el [Formulario Visual de Registro](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=registro-asistente.yml).
* 🧭 **Timonel K8s (2+ Semanas al 100%):** Resolviste y validaste todos los *Retos Rotos* de al menos **2 semanas**.
* ⚓ **Capitán K8s** — Registro y 32 retos validados (330 XP). Las siete bitácoras suman hasta 70 XP adicionales.
* 🎓 **Arquitecto K8s** — Proyecto final aprobado con bitácora (+250 XP).
* 🏆 **Almirante K8s — Élite (7 Semanas + `1,000 XP`):** Completaste las 7 semanas, el Proyecto Final KubeCafé Express (`+250 XP`) y la Ruta Bonus de Producción + Comunidad (`+350 XP` vía [Formulario de Bonus](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=bonus-comunidad.yml)).

---

## 🛠️ Herramientas de Laboratorio Recomendadas

Consulta la [matriz de compatibilidad](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/COMPATIBILIDAD.md) antes de elegir tu entorno. Encontrarás las guías en [Recursos](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/README.md) y los comandos de preparación y validación en [Scripts](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/scripts/README.md).

1. **Laboratorio en iximiuz Labs / Navegador:**  
   Entorno interactivo con terminal Linux lista para usar sin instalar nada en tu máquina física.
2. **GitHub Codespaces (Opcional en navegador):**  
   Abre VS Code + Docker + `kind` + `kubectl` + `helm` + `k9s` en tu cuenta gratuita de GitHub ([ver guía y disclaimers](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/codespaces.md)).
3. **Laboratorio Local (Tu Computador):**
   * **Contenedores:** Docker Desktop o Docker Engine.
   * **Clúster Local:** [Kind](https://kind.sigs.k8s.io/) (`setup-lab.sh`) o [Minikube](https://minikube.sigs.k8s.io/).
   * **CLI:** `kubectl` y `helm`.
   * **Consola Visual Open Source:** [Headlamp](https://headlamp.dev/) para visualizar Pods, Nodos y eventos gráficamente.

---

## 🤝 Cómo Contribuir y Sumarte a la Tripulación

1. Realiza un **Fork** del repositorio oficial: [https://github.com/edwinbermudez91/Fundamentos-Kubernetes](https://github.com/edwinbermudez91/Fundamentos-Kubernetes).
2. Regístrate en el muro con el [Formulario Visual de Registro](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=registro-asistente.yml), consulta las [Diapositivas PDF](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/recursos/diapositivas), el [Cheatsheet (`kubectl` + Helm)](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/cheatsheet-kubectl.md) y las [Preguntas Frecuentes (FAQ)](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/faq.md) si tienes dudas.
3. Antes de abrir un Pull Request con tus soluciones, reemplaza `TU-USUARIO` por tu usuario de GitHub y valida desde la raíz de tu fork.
   ```bash
   ./scripts/verificar-reto.sh TU-USUARIO
   # Si entregas el Proyecto Final (usa --borrador mientras avanzas):
   ./proyecto-final/scripts/verificar-proyecto-final.sh TU-USUARIO
   ```
4. ¡Abre tu **Pull Request** y el bot de Cloud Native Medellín validará tus retos y actualizará tu portafolio automáticamente!
