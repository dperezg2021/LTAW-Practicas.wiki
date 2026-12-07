# Práctica 2 — Vinyl Vibes (Tienda Online de Vinilos)

![Portada del Proyecto](https://github.com/dperezg2021/LTAW-Practicas/blob/main/P0/WIKI/PORTADA2.png)

Documentación técnica y manual de usuario de la segunda versión de la tienda online de vinilos.

## Índice de Contenidos

1. [Documentación Técnica](#documentación-técnica)
2. [Manual de Usuario](#manual-de-usuario)
3. [Mejoras Implementadas](#mejoras-implementadas)
4. [Autor](#autor)

---

# Documentación Técnica

## Descripción del Proyecto

Esta segunda versión evoluciona la tienda online de vinilos original, transformándola de una web estática a una aplicación dinámica cliente-servidor. La arquitectura actual incorpora autenticación mediante API REST, unificación del estado de sesión y carrito mediante `localStorage`, búsqueda en tiempo real y renderizado dinámico de fichas de producto.

## Arquitectura y Módulos Principales

### 1. Gestión Centralizada del Estado (`storage.js`)
- Módulo compartido (`StoreState`) encargado de unificar la persistencia de datos en `localStorage`.
- Separa de forma limpia la sesión del usuario (`store_user`) y los artículos del carrito (`store_cart`), evitando conflictos entre scripts y asegurando que completar un pedido vacíe el carrito sin cerrar la sesión activa.

### 2. Autenticación de Usuarios (`login.html` y `sesion.js`)
- **`login.html`**: Interfaz de acceso para usuarios registrados.
- **`sesion.js`**: Gestiona la barra de estado de sesión en la cabecera y envía las credenciales mediante `POST` al endpoint `/api/login`, evitando exponer los datos de los usuarios en el navegador.

### 3. Carrito de Compras (`carrito.html`, `carrito.js` y `carritoempty.html`)
- **`carrito.js`**: Controlador único encargado de añadir productos (mediante delegación de eventos), validar el stock disponible, actualizar cantidades, eliminar artículos y calcular subtotales en tiempo real.
- **`carrito.html` / `carritoempty.html`**: Vistas para la gestión de la cesta y estado vacío.

### 4. Búsqueda en Tiempo Real (`search.js`)
- Realiza peticiones asíncronas (`fetch`) con *debounce* al endpoint `/api/search?q=...` del servidor.
- Filtra coincidencias por título del álbum o nombre del artista y muestra sugerencias desplegables con portada y enlace directo.

### 5. Fichas de Producto Dinámicas (`producto.html` y `tienda.json`)
- Sustituye las antiguas páginas estáticas individuales por una única plantilla dinámica que carga la información del disco desde `tienda.json` según el parámetro `?id=` de la URL.

### 6. Proceso de Pedido (`pedido.html` y `pedido.js`)
- Verifica que exista una sesión activa antes de permitir la compra, recupera los artículos desde `StoreState`, calcula el importe total y limpia el carrito tras confirmar el envío.

## Estructura del Proyecto

### Front-end (Vistas y Estilos)
- `index.html`: Catálogo principal con buscador integrado y acceso a productos.
- `producto.html`: Plantilla dinámica de detalle de producto y *tracklist*.
- `login.html`: Formulario de inicio de sesión.
- `carrito.html`: Tabla interactiva de gestión del carrito.
- `carritoempty.html`: Vista informativa de carrito vacío.
- `pedido.html`: Formulario de envío y resumen final de compra.
- `404.html`: Página personalizada para recursos no encontrados.
- `style.css`: Hoja de estilos global.
- `MEDIA/`: Recursos gráficos, portadas de álbumes e iconos.

### Lógica de Cliente (JavaScript)
- `storage.js`: Capa de persistencia unificada sobre `localStorage`.
- `sesion.js`: Autenticación y control de interfaz de usuario conectado.
- `carrito.js`: Lógica de carrito, control de stock y cálculo de totales.
- `search.js`: Buscador predictivo con *debounce*.
- `pedido.js`: Validación de formulario y tramitación del pedido.

### Back-end (Servidor y Datos)
- `tienda.js`: Servidor HTTP nativo en Node.js que sirve archivos estáticos de forma segura y expone los endpoints `/api/login` y `/api/search`.
- `tienda.json`: Base de datos en formato JSON con el catálogo de productos y credenciales de usuarios.

## Flujo de la Aplicación

1. El usuario accede a la tienda (`http://localhost:8001`).
2. Puede explorar el catálogo (`index.html`), utilizar el buscador (`search.js`) o consultar la ficha completa de cualquier vinilo (`producto.html`).
3. Para añadir artículos al carrito (`carrito.js`), inicia sesión desde `login.html` (`sesion.js` -> `POST /api/login`).
4. Gestiona las unidades de su compra en `carrito.html` y tramita el pedido en `pedido.html` (`pedido.js`), vaciándose el carrito al finalizar mientras mantiene su sesión abierta.

## Tecnologías Utilizadas
- **Front-end**: HTML5, CSS3, JavaScript (ES6+, Fetch API, DOM Delegation, Web Storage API).
- **Back-end**: Node.js (módulos nativos `http`, `fs`, `path` y `URL`).

---

# Manual de Usuario

## Requisitos
- **Node.js** instalado en el sistema (v18 o superior recomendado).
- Navegador web moderno.

## Instalación y Ejecución
1. Clona el repositorio o descarga los archivos del proyecto.
2. Abre una terminal en la carpeta raíz del proyecto.
3. Inicia el servidor ejecutando:
   ```bash
   node tienda.js
     ```
   - Abre un navegador y visita `http://localhost:8001` para acceder a la tienda.
   - Al ingresar a la tienda, los usuarios pueden:

- **Explorar el catálogo completo** de vinilos con imágenes detalladas y descripciones
- **Iniciar sesión** para poder comenzar a comprar con el usuario Root y la contraseña root
- **Acceder al carrito funcional** donde pueden:
  - Ver los productos añadidos con sus precios
  - Eliminar items individualmente
  - Visualizar el total acumulado
  - Proceder al checkout (simulado)
- **Buscar productos** mediante el buscador inteligente que filtra por:
  - Nombre del álbum
  - Artista
  - Género musical
- **Ver detalles completos** de cada producto al hacer clic, incluyendo:
  - Portada en alta resolución
  - Lista completa de canciones (tracklist)
  - Información del artista
  - Disponibilidad en stock
- **Añadir productos al carrito** directamente desde la vista previa o la página de detalle
- **Gestionar su sesión** mediante:
  - Inicio/cierre de sesión
  - Historial de pedidos (simulado)

![Imagen](https://github.com/dperezg2021/LTAW-Practicas/blob/main/P0/WIKI/P2.png)


## Características Adicionales

- **Navegación Fácil:** La tienda cuenta con una interfaz intuitiva para que los usuarios puedan desplazarse fácilmente entre productos y volver a la página principal.
- **Enlace a Spotify:** Desde la página de cada producto, se incluye un enlace directo al perfil del artista en Spotify para escuchar su música.
- **Sistema de Valoración** (1-5 estrellas).
- **Compatibilidad Total:** La tienda es accesible desde distintos dispositivos, tanto ordenadores como móviles y tablets.

## Notas

Si se intenta acceder a un recurso inexistente, el sistema mostrará una página de error indicando que el archivo solicitado no está disponible.


# Mejoras Implementadas

1. **Página de Error 404 Personalizada**: Se ha añadido una página de error 404 personalizada para mejorar la experiencia del usuario, con un diseño amigable y enlaces de navegación que ayudan a redirigir al usuario a otras secciones de la página.

2. **Listado Dinámico de Archivos**: La ruta `/ls` ahora muestra un listado dinámico de los archivos en el directorio público, lo cual es útil para debugging y monitoreo del sistema.

3. **Favicon Implementado**: Se ha añadido un favicon para personalizar la pestaña del navegador, mejorando la identidad visual del sitio.

4. **9 Productos Agregados**: Se han añadido 9 productos al catálogo, con imágenes, descripciones y precios para mejorar la oferta disponible a los usuarios.

5. **Contraseña login**: Se ha incorporado para iniciar sesión tener que introducir una contraseña.

6. **Cantidad de Productos**: Se puede aumentar la cantidad de un mismo producto desde la página de pedidos. 

# Autor 
Daniel Pérez 



