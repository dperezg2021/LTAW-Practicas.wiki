# Documentación Técnica

## Descripción del Proyecto
Este proyecto es una tienda online de vinilos que consta de un servidor web (back-end) y una interfaz de usuario (front-end). El servidor está implementado con Node.js y sirve archivos estáticos (HTML, CSS, imágenes) para la presentación de la tienda. La aplicación permite a los usuarios ver los productos disponibles y acceder a detalles específicos de cada vinilo.

## Estructura del Proyecto
- **`index.html`**: Página principal de la tienda, que muestra los productos disponibles.
- **`style.css`**: Archivo CSS para estilizar la interfaz de usuario.
- **`MEDIA/`**: Directorio que contiene las imágenes de los productos y el logo.
- **`server.js`**: Archivo principal del servidor Node.js.
- **`404.html`**: Página de error personalizada para rutas no encontradas.
- **`ProductoN.html`** : Página del producto N \( N \in \mathbb{Z}, \quad 1 \leq N \leq 9 \) esto \( N \in [1,9] \cap \mathbb{Z} \)


## Tecnologías Utilizadas
- **Front-end**:
  - HTML5
  - CSS3
- **Back-end**:
  - Node.js
  - Módulos nativos de Node.js (`http`, `fs`, `path`)

#Manual de Usuario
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

## Funcionalidades del Servidor
- **Servidor HTTP**: Maneja solicitudes y respuestas HTTP.
- **Servicio de Archivos Estáticos**: Sirve archivos HTML, CSS, imágenes y otros recursos.
- **Manejo de Errores 404**: Si un archivo no existe, se sirve una página de error personalizada (`404.html`).
- **Listado de Archivos**: Accediendo a la ruta `/ls`, se muestra un listado de los archivos en el directorio público.

# Mejoras Implementadas
1. **Página de Error 404 Personalizada**: Se ha añadido una página de error 404 personalizada para mejorar la experiencia del usuario.
2. **Listado Dinámico de Archivos**: La ruta `/ls` muestra un listado dinámico de los archivos en el directorio público, útil para debugging.

---

# Conclusión
Este proyecto es una implementación básica pero funcional de una tienda online de vinilos. El servidor Node.js maneja las solicitudes y sirve los archivos estáticos, mientras que el front-end proporciona una interfaz intuitiva para los usuarios. Las mejoras implementadas, como la página de error 404 y el listado de archivos, añaden valor al proyecto y facilitan su mantenimiento y depuración.