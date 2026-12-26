---
kind: unit

title: "🐳 Semana 00 • Lab 4: Almacenamiento y Volúmenes (Datos Persistentes)"

name: modulo-00-lab-04-volumenes

createdAt: 2026-10-23
updatedAt: 2026-12-25
challenges:
  docker-named-vs-anonymous-volumes: {}
---

# 🧪 Laboratorio 4: Almacenamiento y Volúmenes (Datos Efímeros vs. Persistentes)

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial en iximiuz Labs para validar tus conocimientos y marcar esta sección en verde:

::card
---
:challenge: challenges.docker-named-vs-anonymous-volumes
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

Por defecto, los contenedores son **efímeros e inmutables**. Poseen una capa de lectura y escritura temporal (*Copy-on-Write*). Si un contenedor se elimina (`docker rm`), **todo lo que escribió dentro de él se destruye**.

### ☕ La Analogía Paisa: El Libro Contable del Carrito
Un carrito de tintos se puede dañar o cambiar, pero la **libreta de cuentas** (`ventas.json`) donde anotas las ventas no puede quemarse con el carrito. Necesitas guardarla en un casillero seguro: **un volumen de Docker**.

![🐳 Semana 00 • Lab 4: Almacenamiento y Volúmenes (Datos Persistentes)](__static__/unit-14-diagrama.svg)

En este laboratorio utilizamos la aplicación de ventas **`app-ventas:v1.0`** ubicada en `📂 $PWD/semana-00-fundamentos-docker/1.ejemplos/04-almacenamiento-y-volumenes/`, la cual persiste registros en `/app/datos/ventas.json`.

### 🔨 Paso Previo: Construir la imagen con ruta absoluta
**Antes de ejecutar los ejemplos**, abre la copia de práctica en esta terminal.

```bash
# Abre la copia de práctica o descárgala si es tu primera sesión
if [ ! -d "$HOME/Fundamentos-Kubernetes/.git" ]; then
  git clone https://github.com/edwinbermudez91/Fundamentos-Kubernetes.git "$HOME/Fundamentos-Kubernetes"
fi
cd "$HOME/Fundamentos-Kubernetes" && ls -d semana-00-*
```

```bash
docker build -t app-ventas:v1.0 $PWD/semana-00-fundamentos-docker/1.ejemplos/04-almacenamiento-y-volumenes
```

### 🧪 Experimento 1: Sin Volumen (La Tragedia de los Datos Efímeros)
```bash
# 1. Iniciar contenedor sin montar volúmenes
docker run -d -p 8080:8080 --name test-efimero app-ventas:v1.0

# 2. Registrar ventas por HTTP
curl "http://localhost:8080/vender?tipo=Tinto+Campesino&cliente=Carlos"
curl "http://localhost:8080/vender?tipo=Perico&cliente=Mariana"
curl http://localhost:8080/api

# 3. Simular caída y destruir el contenedor
docker rm -f test-efimero

# 4. Volver a crear el contenedor
docker run -d -p 8080:8080 --name test-efimero app-ventas:v1.0
curl http://localhost:8080/api
# 💥 RESULTADO: "total_registros": 0. ¡Todos los datos se perdieron para siempre!
docker rm -f test-efimero
```

### 🧪 Experimento 2: Con Named Volume (Persistencia Real con `docker volume`)
```bash
# 1. Crear un volumen administrado por Docker
docker volume create datos-tintos

# 2. Iniciar el primer contenedor montando el volumen en /app/datos
docker run -d -p 8080:8080 --name carrito-1 -v datos-tintos:/app/datos app-ventas:v1.0

# 3. Registrar ventas
curl "http://localhost:8080/vender?tipo=Tinto+Especial&cliente=Don+Guillermo"
curl "http://localhost:8080/vender?tipo=Cafe+Origen&cliente=Sofia"
curl http://localhost:8080/api

# 4. ¡Destruir el contenedor sin piedad!
docker rm -f carrito-1

# 5. Iniciar un segundo contenedor completamente nuevo usando el MISMO volumen
docker run -d -p 8080:8080 --name carrito-2 -v datos-tintos:/app/datos app-ventas:v1.0

# 6. Consultar los datos en el nuevo contenedor
curl http://localhost:8080/api
# 🎉 ¡Todas las ventas de Don Guillermo y Sofía siguen intactas!
docker rm -f carrito-2
```

### 🧪 Experimento 3: Sincronización en vivo con Bind Mount (`-v host:cont`)
```bash
# 1. Crear carpeta local en tu máquina y darle permisos de escritura para el usuario no-root (UID 10001)
mkdir -p $PWD/mis-datos-locales
chmod 777 $PWD/mis-datos-locales

# 2. Montar la carpeta local en el contenedor usando ruta absoluta $PWD
docker run -d -p 8080:8080 --name carrito-bind -v "$PWD/mis-datos-locales:/app/datos" app-ventas:v1.0

# 3. Registrar una venta
curl "http://localhost:8080/vender?tipo=Tinto+con+Panela&cliente=Estudiante+Cloud+Native"

# 4. Comprobar que el archivo existe y se actualizó en tu máquina física
cat $PWD/mis-datos-locales/ventas.json

# 5. Limpieza
docker rm -f carrito-bind
docker volume rm datos-tintos
rm -rf $PWD/mis-datos-locales
```

> [!IMPORTANT]
> 🛡️ **Permisos en Bind Mounts con usuario no-root (UID 10001):**  
> Como nuestro `Dockerfile` sigue las mejores prácticas de seguridad ejecutándose con `appuser` (UID 10001), la carpeta montada del host requiere permisos de escritura (`chmod 777`) para permitirle al contenedor crear el archivo `ventas.json`. Si no tiene permisos, el servidor responderá un error 500 explicativo indicando la solución.


### 🧪 Experimento 4: Escaneo de Seguridad y Configuración con Trivy
```bash
trivy image --severity HIGH,CRITICAL app-ventas:v1.0
trivy config $PWD/semana-00-fundamentos-docker/1.ejemplos/04-almacenamiento-y-volumenes
```

---
