---
kind: unit

title: "🐳 Semana 00 • Lab 1: Servidor Web Nginx en Alpine"

name: modulo-00-lab-01-nginx

createdAt: 2026-10-23
updatedAt: 2026-11-19

challenges:
  docker-101-container-run: {}
---

# 🧪 Laboratorio 1: Servidor Web Estático con Nginx

### 🎯 Práctica Interactiva en iximiuz Labs (Marca tu progreso automáticamente)
Completa este reto oficial de iximiuz Labs para validar tus conocimientos prácticos y marcar este módulo en verde:

::card
---
:challenge: challenges.docker-101-container-run
---
::

---

* **Repositorio del Taller:** [Fundamentos-Kubernetes / semana-00-fundamentos-docker](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/tree/main/semana-00-fundamentos-docker)
* **Comunidad:** [Cloud Native Medellín (CNCF Chapter)](https://community.cncf.io/cloud-native-medellin/)

### 🗺️ Diagrama: Contenedor Nginx y Port Mapping

![🐳 Semana 00 • Lab 1: Nginx en Alpine](__static__/unit-11-diagrama.svg)

---

> 🎮 **Simulador Visual Interactivo KubeCafé:**  
> Mira en tiempo real cómo viajan las órdenes, cómo operan los Pods, la autorreparación y los Deployments en el navegador:  
> 👉 [**Abrir Simulador Interactivo de Kubernetes (KubeCafé)**](https://edwinbermudez91.github.io/Fundamentos-Kubernetes/recursos/simulador-interactivo-kubernetes.html)

---

Aprende a empaquetar una página web estática dentro de un contenedor Nginx ultra ligero. Los archivos de este laboratorio se encuentran en:  
📂 `semana-00-fundamentos-docker/1.ejemplos/01-servidor-web-html/`

### 1. Archivo HTML (`index.html`):

<div style="max-height: 350px; overflow-y: auto;">

```html
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Mi Primer Contenedor Docker — Cloud Native Medellín</title>
  <style>
    :root {
      --bg: #0d1117;
      --card-bg: #161b22;
      --border: #30363d;
      --text: #c9d1d9;
      --heading: #58a6ff;
      --accent: #00c7b7;
      --code-bg: #21262d;
    }
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }
    body {
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      display: flex;
      justify-content: center;
      align-items: center;
      min-height: 100vh;
      padding: 1.5rem;
    }
    .card {
      background: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 12px;
      max-width: 600px;
      width: 100%;
      padding: 2.5rem;
      box-shadow: 0 12px 28px rgba(0, 0, 0, 0.4);
      text-align: center;
    }
    .badge {
      display: inline-block;
      background: rgba(0, 199, 183, 0.15);
      color: var(--accent);
      border: 1px solid var(--accent);
      padding: 0.35rem 0.85rem;
      border-radius: 9999px;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 1.25rem;
    }
    h1 {
      color: var(--heading);
      font-size: 1.85rem;
      margin-bottom: 0.75rem;
    }
    p {
      line-height: 1.6;
      margin-bottom: 1.5rem;
    }
    .steps {
      text-align: left;
      background: var(--code-bg);
      border-radius: 8px;
      padding: 1.25rem 1.5rem;
      margin-bottom: 1.5rem;
      font-size: 0.95rem;
    }
    .steps ol {
      padding-left: 1.2rem;
    }
    .steps li {
      margin-bottom: 0.5rem;
    }
    .footer {
      font-size: 0.85rem;
      color: #8b949e;
      border-top: 1px solid var(--border);
      padding-top: 1.25rem;
    }
  </style>
</head>
<body>
  <div class="card">
    <span class="badge">🐳 Docker + ☸️ Kubernetes</span>
    <h1>¡Hola desde tu Contenedor!</h1>
    <p>
      Si estás viendo esta página web servida por <strong>Nginx</strong>, significa que tu imagen de Docker fue empaquetada correctamente y está corriendo con éxito.
    </p>

    <div class="steps">
      <strong>¿Qué acaba de ocurrir por debajo?</strong>
      <ol>
        <li>Docker leyó el <code>Dockerfile</code>.</li>
        <li>Descargó la capa base oficial de <code>nginx:alpine</code>.</li>
        <li>Copió este archivo <code>index.html</code> dentro de <code>/usr/share/nginx/html/</code>.</li>
        <li>Expuso el puerto 80 y dejó el proceso escuchando en primer plano.</li>
      </ol>
    </div>

    <div class="footer">
      🏔️ Comunidad Cloud Native Medellín • De Cero a Capitán en Kubernetes ☕
    </div>
  </div>
</body>
</html>
```

</div>

### 2. Archivo `Dockerfile`:
```dockerfile
# Usamos una imagen base oficial ultra ligera basada en Alpine Linux
FROM nginx:alpine

# Copiamos nuestro HTML al directorio público por defecto de Nginx
COPY index.html /usr/share/nginx/html/index.html

# Indicamos que el contenedor escucha en el puerto 80
EXPOSE 80

# Nginx arranca automáticamente en primer plano
CMD ["nginx", "-g", "daemon off;"]
```

### 3. Construye y corre el contenedor con ruta absoluta:
```bash
# 1. Construir la imagen referenciando la ruta absoluta del laboratorio
docker build -t mi-web-estatica:v1.0 $PWD/semana-00-fundamentos-docker/1.ejemplos/01-servidor-web-html

# 2. Correr el contenedor en segundo plano mapeando el puerto 8080:80
docker run -d -p 8080:80 --name mi-servidor-web mi-web-estatica:v1.0

# 3. Probar en terminal o abrir http://localhost:8080
curl -I http://localhost:8080

# 4. Inspeccionar los logs en vivo
docker logs -f mi-servidor-web

# 5. Entrar al contenedor con docker exec
docker exec -it mi-servidor-web sh

# 6. Auditar la imagen y la configuración con Trivy usando ruta absoluta
trivy image --severity HIGH,CRITICAL mi-web-estatica:v1.0
trivy config $PWD/semana-00-fundamentos-docker/1.ejemplos/01-servidor-web-html

# 7. Limpieza
docker rm -f mi-servidor-web
```

> [!TIP]
> 🛡️ **Requisito para el paso #6 (Instalación de Trivy):**  
> Para instalar la herramienta Trivy en tu máquina (Homebrew en macOS, Linux, WSL) o correrla directamente sin instalar nada utilizando el contenedor efímero oficial (`docker run aquasec/trivy`), consulta la [**Guía Completa de Seguridad y Escaneo de Contenedores con Trivy**](https://github.com/edwinbermudez91/Fundamentos-Kubernetes/blob/main/recursos/guia-trivy-seguridad.md).


---
