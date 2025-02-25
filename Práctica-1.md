# Documentación Técnica

## Descripción del Proyecto
Este proyecto es una tienda online de vinilos que consta de un servidor web (back-end) y una interfaz de usuario (front-end). El servidor está implementado con Node.js y sirve archivos estáticos (HTML, CSS, imágenes) para la presentación de la tienda. La aplicación permite a los usuarios ver los productos disponibles y acceder a detalles específicos de cada vinilo.

## Estructura del Proyecto
- **`index.html`**: Página principal de la tienda, que muestra los productos disponibles.
- **`style.css`**: Archivo CSS para estilizar la interfaz de usuario.
- **`MEDIA/`**: Directorio que contiene las imágenes de los productos y el logo.
- **`server.js`**: Archivo principal del servidor Node.js.
- **`404.html`**: Página de error personalizada para rutas no encontradas.
- **`ProductoN.html`** : Página del producto N 

## Tecnologías Utilizadas
- **Front-end**:
  - HTML5
  - CSS3
- **Back-end**:
  - Node.js
  - Módulos nativos de Node.js (`http`, `fs`, `path`)

## Instalación y Puesta en Marcha
1. **Requisitos**:
   - Node.js instalado en el sistema.
   - Navegador web moderno.

2. **Pasos para ejecutar el proyecto**:
   - Clona el repositorio o descarga los archivos del proyecto.
   - Abre una terminal en el directorio del proyecto.
   - Ejecuta el siguiente comando para iniciar el servidor:
     ```bash
     node server.js
     ```
   - Abre un navegador y visita `http://localhost:8001` para acceder a la tienda.

3. **Estructura de Archivos**: