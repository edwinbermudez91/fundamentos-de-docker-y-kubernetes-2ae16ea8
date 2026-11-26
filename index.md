---
kind: training

title: |-
  Fundamentos De Docker y Kubernetes — De Cero a Capitán

description: |-
  Workshop práctico de 7 módulos (Semanas 00 a 06) desarrollado por la comunidad Cloud Native Medellín: «De Cero a Capitán en Kubernetes». Aprende desde los fundamentos de contenedores con Docker hasta la orquestación avanzada en Kubernetes (Arquitectura, Pods, Deployments, Redes, Almacenamiento, Seguridad y Helm) mediante laboratorios prácticos, la analogía del tinto colombiano y retos reales con errores a solucionar («Retos Rotos»).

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
updatedAt: 2026-11-25

cover: __static__/cover.png
---

# ☸️ De Cero a Capitán en Kubernetes
### Workshop Práctico de 7 Módulos (Semanas 00–06) — Cloud Native Medellín 🏔️☕

![De Cero a Capitán en Kubernetes — Cloud Native Medellín](__static__/cover.png)

> **Un entrenamiento vivo, interactivo y abierto, construido por y para la comunidad.**  
> Aprende haciendo, rompe cosas sin miedo en tu laboratorio y da tus primeros pasos en el ecosistema Cloud Native y Open Source.

| ☸️ **Orquestación:** [Kubernetes](https://kubernetes.io/es/) | 🐳 **Contenedores:** [Docker](https://www.docker.com/) | 🏔️ **Comunidad:** [Cloud Native Medellín](https://community.cncf.io/cloud-native-medellin/) |
| :--- | :--- | :--- |
| 🐙 **Repositorio GitHub:** [Fundamentos-Kubernetes](https://github.com/edwinbermudez91/Fundamentos-Kubernetes) | 🎮 **Simulador K8s:** [KubeCafé Interactivo](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html) | 📺 **YouTube:** [@CloudNativeColombia](https://www.youtube.com/@CloudNativeColombia) |

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Aprende visualmente cómo opera Kubernetes paso a paso (Pods, Nodos, Schedulers, Kubelet y Autorreparación de Deployments) directamente en tu navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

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

## 🗺️ Mapa de Ruta del Programa (Semanas 00–06)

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
[Semana 06] 🚀 Helm y Proyecto Final: Empaquetado y graduación como Capitán
```

### Tabla de Módulos

| Semana | Módulo | Temas Clave | Estado |
| :---: | :--- | :--- | :---: |
| **00** | **🐳 Semana 00: Fundamentos de Docker** | `Dockerfile`, capas OCI, redes, volúmenes, Harbor, Ollama (IA), Trivy y Kind load. | 🟢 Activo |
| **01** | **🌱 Semana 01: Arquitectura K8s y Pods** | Control Plane vs Nodos, `kubectl`, manifiestos YAML, Pods multicontenedor y Headlamp. | 🟢 Activo |
| **02** | **🔄 Semana 02: Deployments y Autorreparación** | ReplicaSets, Deployments, *Rolling Updates*, *Rollbacks*, *Self-healing* y Probes. | 🟢 Disponible |
| **03** | **🌐 Semana 03: Redes en Kubernetes** | `ClusterIP`, `NodePort`, `LoadBalancer` (Cilium L2), `CoreDNS`, **Gateway API** y **AI Gateway**. | 🟢 Disponible |
| **04** | **💾 Semana 04: Configuración y Almacenamiento** | `ConfigMaps`, `Secrets`, `emptyDir` vs `hostPath`, `PV/PVC`, `StorageClass`, `StatefulSet` (MySQL) + `Headless Service` y **5 Retos Rotos**. | 🔥 En curso |
| **05** | **🛡️ Semana 05: Operación y Seguridad** | `Startup/Liveness/Readiness Probes`, `OOMKilled`, `ResourceQuota`, `SecurityContext`, `RBAC` y `NetworkPolicy`. | 🟢 Disponible |
| **06** | **⚓ Semana 06: Empaquetado con Helm** | `Helm Charts`, `values.yaml`, Go templates, `lint`/`template`, `upgrade`/`rollback`, `helm test` y **6 Retos**. | 🟢 Disponible |

### 📂 Explorar Unidades por Semana (Contraer / Expandir)

<details>
<summary><b>🐳 Semana 00: Fundamentos de Docker (8 unidades — Conceptos, 6 Labs y 5 Retos)</b></summary>

- **Conceptos:** `unit-10` — Fundamentos de Docker (De Código a Contenedor)
- **Labs 1–6:** Nginx Alpine (`unit-11`), API Python + `.dockerignore` (`unit-12`), Redes Docker (`unit-13`), Volúmenes (`unit-14`), Registry Harbor (`unit-15`), IA Local con Ollama (`unit-16`)
- **Retos:** 5 Retos Rotos de Docker (`unit-17`)

</details>

<details>
<summary><b>🌱 Semana 01: Arquitectura de Kubernetes y Pods (9 unidades — Conceptos, 7 Labs y 4 Retos)</b></summary>

- **Conceptos:** `unit-20` — Control Plane vs Worker Nodes y Ciclo del Pod
- **Labs 0–7:** Kind + Headlamp (`unit-21`), Primer Pod (`unit-22`), Pod Multi-contenedor (`unit-23`), Recursos y Env (`unit-24`), Init Containers (`unit-25`), Health Checks (`unit-26`), Ollama en Pod y Observabilidad (`unit-27`)
- **Retos:** 4 Retos Rotos de Pods (`unit-28`)

</details>

<details>
<summary><b>🔄 Semana 02: Deployments y Autorreparación (6 unidades — Conceptos, 5 Labs y 4 Retos)</b></summary>

- **Conceptos:** `unit-30` — ReplicaSets, Estado Deseado y Self-Healing
- **Labs 1–5:** Primer Deployment (`unit-31`), Rolling Update y Rollback (`unit-32`), Estrategia Recreate (`unit-33`), Recursos y Probes (`unit-34`)
- **Retos:** 4 Retos Rotos de Deployments (`unit-35`)

</details>

<details>
<summary><b>🌐 Semana 03: Redes, Services y Gateway API (13 unidades — Conceptos, 10 Labs y 4 Retos)</b></summary>

- **Conceptos:** `unit-40` — IPs efímeras, Services, CoreDNS y Gateway API
- **Labs 1–10:** `ClusterIP` (`unit-41`), `NodePort` (`unit-42`), `CoreDNS` (`unit-43`), `Gateway API` y variantes (`unit-44`–`unit-46`), Frontend + Backend y Canary (`unit-47`), AI Gateway y Cilium LoadBalancer (`unit-48`–`unit-48c`)
- **Retos:** 4 Retos Rotos de Redes (`unit-49`)

</details>

<details open>
<summary><b>💾 Semana 04: Configuración y Almacenamiento (8 unidades — Conceptos, 8 Labs y 5 Retos) — 🔥 En curso</b></summary>

- **Conceptos:** `unit-50` — `ConfigMaps`, `Secrets` y Volúmenes (`PV/PVC`)
- **Labs 1–2:** `ConfigMaps` (Variables y Archivos en Nginx + rotación) (`unit-51`)
- **Lab 3:** `Secrets` (App 3 Capas: Frontend ➔ Backend ➔ PostgreSQL + ConfigMap `index.html`) (`unit-52`)
- **Lab 4:** Volúmenes efímeros (`emptyDir`) vs Nodo (`hostPath`) (`unit-53`)
- **Lab 5:** `PV` y `PVC` Paso a Paso (`Available` ➔ `Bound` ➔ Persistencia entre Pods) (`unit-53a`)
- **Labs 6–7:** `PV` + `PVC` Manual y `StorageClass` Dinámico (`unit-54`)
- **Lab 8:** `StatefulSet` (MySQL) + `Headless Service` + Backend + Frontend (`unit-54a`)
- **Retos:** 5 Retos Rotos de Configuración y Storage (`unit-55`)

</details>

<details>
<summary><b>🛡️ Semana 05: Operación, Seguridad y RBAC (5 unidades — Conceptos, 6 Labs y 4 Retos)</b></summary>

- **Conceptos:** `unit-60` — Salud, Límites, Seguridad y RBAC
- **Labs 1–2:** Sondas (`Startup`/`Readiness`/`Liveness`) y `OOMKilled` (`unit-61`)
- **Labs 3–4:** `ResourceQuota`, `LimitRange` y `SecurityContext` (`unit-62`)
- **Labs 5–6:** `RBAC` y `NetworkPolicy` (`unit-63`)
- **Retos:** 4 Retos Rotos de Seguridad (`unit-64`)

</details>

<details>
<summary><b>⚓ Semana 06: Empaquetado con Helm (4 unidades — Conceptos, 5 Labs y 6 Retos)</b></summary>

- **Conceptos:** `unit-70` — Arquitectura de Helm (`Chart.yaml`, `values.yaml`, `templates/`)
- **Labs 1–2:** Repositorios públicos (`bitnami/nginx`) y anatomía de `kubecafe-chart/` (`unit-71`)
- **Labs 3–5:** `lint`/`template` (`dev` vs `prod`), `upgrade`/`history`/`rollback` y `helm test` (`unit-72`)
- **Retos:** 6 Retos Rotos de Helm, incluyendo `helm test` e interactivo CLI (`unit-73`)

</details>

---

## 🏆 Rangos de Navegación (Gamificación)

A medida que avances en las unidades y envíes tus Pull Requests resolviendo retos o registres tu bitácora semanal en GitHub ([ASISTENTES.md](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/ASISTENTES.md)), sumarás puntos (**+10 XP** registro inicial, **+10 XP** por cada reto roto validado y **+10 XP Bonus** por bitácora semanal) e irás ascendiendo de rango:

* ⛵ **Marinero (10 XP base):** Te registraste en el muro de tripulantes de `ASISTENTES.md` mediante el [Formulario Visual de Registro](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=registro-asistente.yml).
* 🧭 **Timonel K8s (2+ Semanas al 100%):** Resolviste y validaste todos los *Retos Rotos* de al menos **2 semanas**.
* ⚓ **Capitán K8s (6 Semanas al 100%):** Dominas la navegación del clúster, completaste todos los módulos del workshop y el proyecto final.

---

## 🛠️ Herramientas de Laboratorio Recomendadas

Para ejecutar las prácticas de este workshop puedes usar:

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
2. Regístrate en el muro con el [Formulario Visual de Registro](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=registro-asistente.yml) y revisa las [Preguntas Frecuentes (FAQ)](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/faq.md) si tienes dudas.
3. Antes de abrir un Pull Request con tus soluciones, valídalas localmente con:
   ```bash
   ./scripts/verificar-reto.sh <tu-usuario-github>
   ```
4. ¡Abre tu **Pull Request** y el bot de Cloud Native Medellín validará tus retos y actualizará tu portafolio automáticamente!
