# Práctica 3
![Imagen](https://github.com/dperezg2021/LTAW-Practicas/blob/main/P0/WIKI/PORTADA2.png)

Esta es la documentación técnica y manual de usuario de mi práctica 3.

# Índice de Contenidos

- [Documentación Técnica](#documentación-técnica)
- [Manual de Usuario](#manual-de-usuario)
- [Mejoras Implementadas](#mejoras-implementadas)
- [Autor](#autor)

---

## Documentación Técnica

### Descripción del Proyecto

Este proyecto es un sistema de chat en tiempo real que permite la comunicación entre múltiples usuarios mediante tecnología WebSocket. Consta de un servidor Node.js con Express y Socket.IO, y una interfaz web responsive.

### Estructura del Proyecto

chat-app/
├── public/
│ ├── index.html # Interfaz principal del chat
│ └── styles.css # Estilos CSS
├── server.js # Servidor Node.js
└── README.md # Documentación del proyect

### Tecnologías Utilizadas

**Front-end:**

- HTML5  
- CSS3  
- JavaScript ES6  
- Socket.IO Client  

**Back-end:**

- Node.js  
- Express  
- Socket.IO  
- Módulos nativos (`http`, `path`)

### Funcionalidades del Servidor

- **Conexión WebSocket:** Maneja conexiones persistentes bidireccionales  
- **Gestión de Usuarios:** Registro y seguimiento de *nicknames*  
- **Broadcast de Mensajes:** Distribución de mensajes a todos los clientes  
- **Mensajería Privada:** Enrutamiento de mensajes directos entre usuarios  
- **Sistema de Comandos:** Procesamiento de comandos especiales (`/help`, `/list`, etc.)
