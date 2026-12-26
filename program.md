---
kind: program
---

# 📋 Programa Detallado del Entrenamiento: De Cero a Capitán en Kubernetes
### Workshop Oficial — Cloud Native Medellín 🏔️☕

* **Repositorio Oficial en GitHub:** [https://github.com/edwinbermudez91/Fundamentos-Kubernetes](https://github.com/edwinbermudez91/Fundamentos-Kubernetes)
* **🎮 Simulador Visual Interactivo K8s:** [KubeCafé en GitHub Pages](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)
* **📺 Grabaciones de Clases:** [Canal @CloudNativeColombia en YouTube](https://www.youtube.com/@CloudNativeColombia)
* **Comunidad CNCF Medellín:** [https://community.cncf.io/cloud-native-medellin/](https://community.cncf.io/cloud-native-medellin/)
* **Sitio Web:** [https://cloudnativemedellin.com/](https://cloudnativemedellin.com/)
* **Duración:** 7 Módulos (Semanas 00–06, teórico-prácticos con retos interactivos)
* **[Certificado de participación](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/certificados/README.md)** — Registro y 32 retos validados. El proyecto final es opcional.
* **Nivel:** Principiante a Intermedio (No se requiere experiencia previa en Kubernetes)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

Antes de empezar, revisa la [matriz de competencias](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/competencias.md). Al terminar cada semana, comprueba que puedas repetir la práctica y explicar cómo verificaste el resultado.

## 🎯 Objetivos de Aprendizaje

Al finalizar este entrenamiento serás capaz de:
1. Comprender a fondo qué es un contenedor y cómo el kernel de Linux (`namespaces` y `cgroups`) aísla procesos sin duplicar sistemas operativos.
2. Escribir `Dockerfiles` siguiendo las mejores prácticas de la industria (imágenes ligeras, multi-stage builds, usuarios sin privilegios `root`).
3. Dominar la arquitectura interna de Kubernetes: Control Plane (`kube-apiserver`, `etcd`, `kube-scheduler`, `kube-controller-manager`) y Worker Nodes (`kubelet`, `kube-proxy`, container runtime).
4. Diseñar, desplegar y depurar manifiestos declarativos en YAML para Pods, Deployments, Services, ConfigMaps, Secrets y Volúmenes.
5. Gestionar el ciclo de vida de aplicaciones en producción: despliegues continuos sin caídas (*Rolling Updates*), autorreparación (*Self-healing*) y reversiones (*Rollbacks*).
6. Configurar enrutamiento avanzado con Services (`ClusterIP`, `NodePort`) e `Ingress`.
7. Operar con resiliencia y seguridad: sondas de salud (`liveness`/`readiness`), límites de consumo de CPU/RAM para evitar `OOMKilled`, y control de acceso basado en roles (`RBAC`).
8. Empaquetar aplicaciones complejas con **Helm** y desplegar una arquitectura multinivel lista para producción.

---

## 🗓️ Calendario Curricular por Módulos

---

### 🐳 Módulo 00: Fundamentos de Docker — De Código a Contenedor para Kubernetes

**Descripción:**  
Antes de que Kubernetes pueda orquestar aplicaciones, necesitamos empaquetarlas de manera estándar e inmutable. En esta semana desmitificamos qué es un contenedor frente a una máquina virtual pesada y construimos nuestras primeras imágenes OCI, gestionamos redes, volúmenes, registros empresariales con Harbor y corremos modelos de IA en contenedores con Ollama.

* **Conceptos Teóricos:**
  * La metáfora del tinto colombiano: café (código), receta (`Dockerfile`), bolsa sellada (imagen), greca activa (contenedor).
  * Máquinas Virtuales vs. Contenedores: hipervisores vs. Kernel compartido de Linux.
  * Tecnologías base del contenedor: `Namespaces` (aislamiento de red, procesos PID y filesystem) y `Cgroups` (límites de CPU y memoria).
  * Anatomía del `Dockerfile`: `FROM`, `WORKDIR`, `COPY`, `RUN`, `EXPOSE`, `ENV`, `CMD` vs `ENTRYPOINT`.
  * Buenas prácticas de seguridad y optimización: imágenes Alpine, usuario no-root (`USER`), `COPY --chown`, `dockerignore` y gestión de señales PID 1 (`SIGTERM`).
  * Auditoría de vulnerabilidades con **Trivy** (CVEs en SO, dependencias y malas prácticas de Dockerfile).
  * Registros OCI empresariales con **Harbor**: control de acceso (RBAC), Cuentas Robot y políticas de prevención.
  * Inferencia de Inteligencia Artificial local en contenedores con **Ollama** (CPU y GPU).
* **Laboratorios Prácticos (6 Laboratorios Oficiales):**
  * `01-servidor-web-html`: Servidor Nginx estático sobre Alpine Linux (~25 MB) y proceso en primer plano.
  * `02-app-python-api`: API REST en Python con usuario sin privilegios (`appuser`), variables `ENV`, `.dockerignore` y UI web interactiva.
  * `03-redes-comunicacion-contenedores`: Comunicación entre microservicios (Greca Backend y Carrito Cliente) en red bridge personalizada con resolución DNS interna por nombre.
  * `04-almacenamiento-y-volumenes`: Persistencia real con Named Volumes (`docker volume`) vs Bind Mounts (`-v`) frente al almacenamiento efímero.
  * `05-registro-imagenes-harbor`: Ciclo de distribución OCI completo: autenticación con Cuentas Robot, `docker tag`, `docker push` y escaneo con Trivy en el portal.
  * `06-ia-local-ollama`: Inferencia de LLM (Qwen2.5) en CPU con límites de memoria y cores, `Modelfile` para asistente DevOps y API REST en `127.0.0.1:11434`.
  * Escaneo de seguridad obligatorio con **Trivy CLI** en cada imagen construida.
  * Puente local a Kubernetes: cómo cargar imágenes locales en clústeres de Kind con `kind load docker-image`.
* **Los 5 Retos Rotos de la Semana 00:**
  * `Reto 01`: Proceso en segundo plano apaga el contenedor (PID 1).
  * `Reto 02`: Contenedor crashea por falta de variable de entorno (`ENV`).
  * `Reto 03`: Contenedor vulnerable ejecutándose como `root` (Seguridad).
  * `Reto 04`: Fuga de contraseñas y secretos por ausencia de `.dockerignore`.
  * `Reto 05`: Conexión rechazada por enlazar a `127.0.0.1` y puerto desalineado.

---

### 🌱 Módulo 01: El Motor por Dentro y tu Primer Pod

**Descripción:**  
Entendemos qué hace Kubernetes por debajo, cómo interactúan sus componentes internos (Control Plane vs. Worker Nodes) mediante la analogía de **☕ KubeCafé**, y desplegamos nuestras primeras unidades de cómputo estructuradas en subsecciones prácticas que abarcan Pods básicos, Sidecars, recursos, sondas de salud, inferencia de IA local con Ollama y observabilidad ligera.

* **Conceptos Teóricos:**
  * ¿Por qué necesitamos un orquestador? Caídas de servidores, balanceo de carga y escalabilidad automática.
  * La metáfora de **☕ KubeCafé**: Oficina de Gerencia (`Control Plane`), Mesas de Barismo (`Worker Nodes`), Baristas (`kubelet`), Pedidos escritos (`YAML`) y Bandejas (`Pods`).
  * Arquitectura del **Control Plane (Oficina de Gerencia)**:
    * `kube-apiserver`: Ventanilla única / Caja registradora (el único componente que habla con `etcd`).
    * `etcd`: La base de datos clave-valor distribuida e inmutable (Libro contable).
    * `kube-scheduler`: El despachador que evalúa CPU/RAM libre para ubicar la bandeja en la mesa adecuada.
    * `kube-controller-manager`: El supervisor que reconcilia el estado actual con el deseado y garantiza auto-curación (*Self-healing*).
  * Arquitectura del **Worker Node (Mesa de Barismo)**:
    * `kubelet`: El barista líder en cada nodo que recibe órdenes de gerencia y cuida los contenedores.
    * `kube-proxy`: Gestiona el enrutamiento y reglas de red local (iptables/IPVS).
    * Container Runtime: `containerd` o `CRI-O`.
  * Anatomía de un Pod: ¿Por qué Kubernetes no corre contenedores sueltos? Red compartida (`localhost`), IP única y volúmenes compartidos.
  * **Modo Imperativo vs. Declarativo**: Pedido a viva voz (`k run`, `k exec`) vs. Orden oficial escrita en Git (`k apply -f`).
  * El truco ninja de productividad: generación de plantillas YAML con `--dry-run=client -o yaml`, `--help`, `kubectl explain --recursive` y exportación.
* **Laboratorios Prácticos (Subsecciones):**
  * `Lab 0`: Preparación del entorno con **Kind**, `kubectl`, alias `k` con autocompletado, `kubectx`/`kubens`, `k9s`, `stern` y consola visual **Headlamp**.
  * `Lab 1`: Despliegue de un Pod básico Nginx y túnel de acceso seguro con `kubectl port-forward`.
  * `Lab 2`: Pod multi-contenedor con patrón **Sidecar** comunicándose por volumen compartido `emptyDir`.
  * `Lab 3`: Dosificador de recursos (`requests`/`limits` de CPU y RAM) y variables dinámicas con Downward API (`spec.nodeName`, `status.podIP`).
  * `Lab 4`: Tareas bloqueantes previas con `initContainers` y sondas de salud (`readinessProbe` y `livenessProbe`).
  * `Lab 5`: Inferencia de Inteligencia Artificial local en CPU con **Ollama** (`smollm2:135m`), volumen de modelos `emptyDir` y API REST.
  * `Lab 6`: Observabilidad sencilla: activación de **Metrics Server** en Kind (`kubectl top`), exportador oficial de **Prometheus** (`:9113/metrics`), logs estructurados JSON y radar de eventos.
* **Retos Rotos de la Semana 01 (4 Retos Oficiales):**
  * `Reto 01`: Pod con errores de imagen y puerto desalineado (`ImagePullBackOff`).
  * `Reto 02`: Contenedor que crashea al instante (`CrashLoopBackOff`).
  * `Reto 03`: Pod en estado `Pending` infinito por solicitud desmedida de recursos (`Insufficient cpu/memory`).
  * `Reto 04`: Manifiesto con errores de sintaxis y campos no reconocidos (`ValidationError`).

---

### 🔄 Módulo 02: Despliegues Sin Caídas y Autorreparación

**Descripción:**  
En producción los Pods son efímeros y nunca se despliegan de forma solitaria. En la analogía de KubeCafé, contratamos al **Supervisor de Salón (`Controller Manager` + `ReplicaSet`)** para garantizar que siempre haya baristas activos en la barra (`Desired State vs Actual State`) y cambiar recetas en caliente sin cerrar la cafetería (*Zero Downtime*).

* **Conceptos Teóricos:**
  * De Pods aislados a controladores declarativos: Por qué nunca desplegar Pods sueltos en producción.
  * Jerarquía de 3 niveles: Deployment (Estrategia) ➔ ReplicaSet (Reconciliación) ➔ Pods (Contenedores físicos).
  * `ReplicaSet`: Bucle de reconciliación permanente para garantizar `N` réplicas activas (*Desired State*).
  * Estrategias de actualización:
    * `RollingUpdate`: Relevo progresivo de Pods taza por taza con `maxSurge` y `maxUnavailable`.
    * `Recreate`: Apagado total previo al 100%, ideal para migraciones de bases de datos o volúmenes exclusivos (`ReadWriteOnce`).
  * Mecanismo de autorreparación (*Self-healing*): regeneración automática de Pods caídos o eliminados en milisegundos.
  * Reversión instantánea (*Rollback*) con `kubectl rollout undo` ante versiones fallidas (`ImagePullBackOff` o errores críticos).
  * Estándar de producción: Usuario no privilegiado (`securityContext.runAsNonRoot`), límites de recursos y sondas `livenessProbe` / `readinessProbe`.
* **Laboratorios Prácticos (5 Laboratorios Oficiales):**
  * `01-primer-deployment-replicas.yaml`: Despliegue de `cafecito-app` con 3 réplicas balanceadas y prueba de autorreparación borrando Pods en vivo.
  * `02-rolling-update-cero-caidas.yaml`: Despliegue de `api-pedidos-rolling` con `maxSurge: 1`, `maxUnavailable: 0`, readinessProbe y actualización en caliente con `VERSION=v2.0`.
  * `03-estrategia-recreate.yaml`: Procesador batch (`batch-procesador-recreate`) con estrategia `Recreate` para evitar concurrencia de versiones.
  * `04-deployment-con-recursos-y-probes.yaml`: Portal de clientes en producción (`portal-clientes-prod`) con usuario rootless (UID 10001), sondas HTTP y `revisionHistoryLimit`.
  * `05-deployment-ia-inferencia.yaml`: Microservicio del **Barista IA** (`barista-ia`) con API JSON de recomendaciones escalable horizontalmente.
* **Los 4 Retos Rotos de la Semana 02 (+40 XP):**
  * `Reto 01`: `01-deployment-selector-roto.yaml` — Incompatibilidad entre `matchLabels` y `template.metadata.labels`.
  * `Reto 02`: `02-deployment-imagen-caida-rollback.yaml` — Imagen inexistente (`ImagePullBackOff`), bloqueo del despliegue y solución con rollback.
  * `Reto 03`: `03-deployment-estrategia-invalida.yaml` — Error tipográfico en `RollingUpdate` e indentación de parámetros `maxSurge`.
  * `Reto 04`: `04-deployment-yaml-identacion.yaml` — `apiVersion` obsoleto (`v1`) e indentación rota en el bloque `template.spec`.

---

### 🌐 Módulo 03: Conectando Todo: Redes en Kubernetes

**Descripción:**  
Dado que los Pods nacen y mueren recibiendo IPs dinámicas impredecibles, necesitamos una capa de abstracción estable para la comunicación interna y externa.

* **Conceptos Teóricos:**
  * El modelo de red de Kubernetes: "Cada Pod tiene su propia IP y todos los Pods se comunican entre sí sin NAT".
  * Tipos de **Services**:
    * `ClusterIP`: IP interna virtual accesible únicamente dentro del clúster (ideal para bases de datos y microservicios internos).
    * `NodePort`: Abre un puerto estático (rango 30000-32767) en cada nodo del clúster.
    * `LoadBalancer`: Exposición externa con **Cilium IPPool + L2 Announcements**.
  * Service Discovery y **CoreDNS**: Resolución de nombres internos (`<servicio>.<namespace>.svc.cluster.local`).
  * **Gateway API (Cilium)**: Enrutamiento moderno capa 7 (`Gateway` + `HTTPRoute`), Canary Deployments y **AI Gateway** con Ollama.
* **Laboratorios Prácticos:**
  * Exponer aplicaciones internas (`ClusterIP`) y externas (`NodePort`, `LoadBalancer` con Cilium L2).
  * Conectar Frontend y Backend por nombre DNS interno (`CoreDNS`) y probar Canary con `Service` (`75%/25%`).
  * Configurar **Cilium Gateway API** (`Gateway` + `HTTPRoute`), Canary `80%/20%` y **AI Gateway** multi-modelo.
* **Los 4 Retos Rotos de la Semana 03 (+40 XP):**
  * `01-service-selector-roto.yaml`, `02-service-targetport-incorrecto.yaml`, `03-nodeport-fuera-de-rango.yaml` y `04-httproute-parentref-roto.yaml`.

---

### 💾 Módulo 04: Configuración y Datos Persistentes

**Descripción:**  
Las aplicaciones modernas deben desacoplar su código de su configuración (The Twelve-Factor App) y manejar datos persistentes que sobrevivan al ciclo de vida del contenedor.

* **Conceptos Teóricos:**
  * Configuración desacoplada: Variables de entorno vs. archivos de configuración inyectados.
  * `ConfigMaps`: Almacenamiento de configuración en texto plano (puertos, endpoints, temas).
  * `Secrets`: Almacenamiento seguro de credenciales, tokens y llaves (codificados en Base64 / integrables con KMS).
  * Almacenamiento efímero (`emptyDir`) vs. almacenamiento persistente.
  * La tríada del almacenamiento en K8s:
    * `PersistentVolume` (PV): El disco físico aprovisionado en la infraestructura.
    * `PersistentVolumeClaim` (PVC): El ticket de solicitud de almacenamiento que hace el Pod.
    * `StorageClass`: Aprovisionamiento dinámico de discos bajo demanda.
    * `StatefulSet` y `Headless Service` (`clusterIP: None`): Identidad DNS estable (`mysql-0`) y `volumeClaimTemplates` para bases de datos.
* **Laboratorios Prácticos (8 labs paso a paso):**
  * Inyección de variables de entorno y archivos Nginx con `ConfigMap` (incluyendo rotación de ConfigMap).
  * App de 3 capas con `Secret` (Frontend Nginx ➔ Backend Python ➔ PostgreSQL).
  * Comparación de `emptyDir` vs `hostPath`, ciclo de vida `PV` (`Available`) ➔ `PVC` (`Bound`), y `StorageClass` dinámico.
  * Despliegue de **MySQL en `StatefulSet`** con `Headless Service`, Backend y Frontend (`NodePort :30086`), probando caída de `mysql-0` y escalado.
* **Los 5 Retos Rotos de la Semana 04 (+50 XP):**
  * Diagnóstico de `CreateContainerConfigError` (`ConfigMap` / `Secret` Base64), `PVC` atascado en `Pending` (`StorageClass`), desajuste de `volumeMounts.name` vs `volumes.name` y `MountVolume.SetUp failed`.

---

### 🛡️ Módulo 05: Salud, Límites y Seguridad Básica

**Descripción:**  
Aprende a operar aplicaciones en entornos de producción reales con resiliencia, control de recursos y control de acceso.

* **Conceptos Teóricos:**
  * Sondas de salud (*Probes*):
    * `StartupProbe`: Para aplicaciones lentas al arrancar.
    * `LivenessProbe`: Detecta bloqueos o *deadlocks* y reinicia el contenedor.
    * `ReadinessProbe`: Detiene el envío de tráfico a Pods que aún no están listos para responder.
  * Tipos de verificación: `httpGet`, `tcpSocket` y `exec`.
  * Gestión de recursos:
    * `requests`: Recursos mínimos garantizados para el agendamiento del Pod.
    * `limits`: Techo máximo de CPU (estrangulamiento / throttling) y Memoria (`OOMKilled`).
  * Aislamiento lógico con `Namespaces`.
  * Seguridad básica con `RBAC`: `ServiceAccount`, `Role`, `ClusterRole`, `RoleBinding`.
* **Laboratorios Prácticos:**
  * Sondas `Startup`, `Readiness` y `Liveness` en Deployment.
  * Prueba de estrés de memoria (`OOMKilled` Exit Code 137) y `ResourceQuota` + `LimitRange`.
  * Endurecimiento con `SecurityContext`, `RBAC` (`ServiceAccount` + `Role`) y `NetworkPolicy` nativa de Kubernetes (`networking.k8s.io/v1`).
* **Los 4 Retos Rotos de la Semana 05 (+40 XP):**
  * `01-liveness-probe-ruta-rota.yaml`, `02-pod-oomkilled-limite-bajo.yaml`, `03-security-context-root-bloqueado.yaml` y `04-rbac-permisos-insuficientes.yaml`.

---

### ⚓ Módulo 06: Empaquetado y Despliegues con Helm

**Descripción:**  
En el mundo profesional no aplicamos decenas de archivos YAML sueltos. Utilizamos **Helm**, el gestor de paquetes de Kubernetes, para parametrizar, validar, versionar y desplegar aplicaciones completas.

* **Conceptos Teóricos:**
  * ¿Por qué Helm? El dolor de mantener múltiples YAMLs para desarrollo, staging y producción.
  * Anatomía de un Helm Chart:
    * `Chart.yaml`: Metadatos y versión SemVer del paquete.
    * `values.yaml`: Valores por defecto configurables (y `values-prod.yaml`).
    * `templates/`: Plantillas Go template (`{{ .Values... }}`, `nindent`), `NOTES.txt` y `tests/`.
  * Comandos esenciales: `helm create`, `helm lint`, `helm template`, `helm install`, `helm upgrade`, `helm history`, `helm rollback`, `helm test`.
* **Laboratorios Prácticos:**
  * Repositorios públicos (`bitnami/nginx`) y exploración de `kubecafe-chart/`.
  * Validación con `helm lint` / `helm template` y despliegue multi-entorno (`dev` vs `prod`).
  * Ciclo de vida (`upgrade`, `history`, `rollback`) y pruebas automatizadas con `helm test`.
* **Los 6 Retos Rotos de la Semana 06 (+60 XP):**
  * `01-chart-metadata-roto`, `02-template-values-roto`, `03-template-indentacion-nindent`, `04-service-port-mismatch`, `05-helm-hook-test-roto` (interactivo `helm test`) y `06-helm-cli-upgrade-rollback` (interactivo CLI).

---

## 🎓 Proyecto Final: KubeCafé Express (`+250 XP` · Ruta a `1,000 XP` / 🏆 Almirante K8s)

Consulta la [guía del proyecto](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/proyecto-final/README.md) para elegir entre un clúster local e iximiuz Labs. Prepara un entorno virtual de Python con `PyYAML`, `Pillow` y `jsonschema` para validar los manifiestos y las capturas.

* **Arquitectura Integrada (6 Misiones):**
  * **Misión 1:** Personalización con `preparar-mi-sucursal.sh` (`mi-sucursal.yaml`, `argocd-application.yaml`).
  * **Misión 2:** 3 microservicios endurecidos (`Mostrador` Nginx + `Caja` Python + `Barista` Worker) corriendo como `UID 10001` no-root.
  * **Misión 3:** **Harbor Registry vía Helm** (persistencia + Trivy + DNS interno `harbor.local:30002`) + despliegue Helm + PostgreSQL en `StatefulSet` con `StorageClass` dinámico y `helm test`.
  * **Misión 4:** Pruebas de fuego CKA/CKAD/CKS (escalado paralelo, caos en `bodega-db-0`, `NetworkPolicy` Zero Trust y `Pod Security Standards: restricted`).
  * **Misión 5:** GitOps con **Argo CD** (`Auto-Sync` y `Self-Heal`) desde tu propio Fork.
  * **Misión 6 (+60 XP)** — Completa la bitácora (+50 XP), adjunta las capturas, ejecuta `verificar-proyecto-final.sh` y abre el PR (+10 XP).

### Bonus de producción y comunidad

Para practicar el escalado manual de Barista, deja `hpa.enabled` en `false`. Para el bonus de producción (+100 XP), activa `hpa.enabled` y `monitoring.serviceMonitor.enabled` y sigue la [guía de Prometheus y Grafana](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/proyecto-final/observability/install-monitoring.md). Observa el escalado con `kubectl get hpa -n kubecafe-express -w`.

Envía enlaces públicos en el [formulario de comunidad](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/issues/new?template=bonus-comunidad.yml) para obtener hasta 250 XP adicionales. Solo suman las evidencias con estado **verificado**. Si aparece **corregir**, revisa el enlace y actualiza la entrega.

---

## 🧭 Metodología de los "Retos Rotos"

Consulta la [guía de contribución](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/CONTRIBUTING.md) y sigue estos pasos para cada reto.

1. Navega a la carpeta semanal correspondiente en el repositorio oficial.
2. Copia el reto a `aportes-comunidad/soluciones-retos/TU-USUARIO/semana-XX/` en tu fork y reproduce el fallo siguiendo la guía semanal.
3. Investiga con comandos de diagnóstico: `kubectl get`, `kubectl describe`, `kubectl logs`.
4. Corrige tu copia y ejecuta `./scripts/verificar-reto.sh TU-USUARIO semana-XX` con tu usuario y la semana correspondiente.
5. Envía tu Pull Request para que sea revisado por los mentores de Cloud Native Medellín.
