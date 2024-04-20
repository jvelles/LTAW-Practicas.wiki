# Documentación de mi Chat App
![imagen de la web](https://github.com/jvelles/LTAW-Practicas/blob/main/P3/image.png)

# ÍNDICE

- [Manual de Usuario](#manual-de-usuario)
- [Funcionamiento](#funcionamiento)
- [Mejoras](#mejoras)

## MANUAL DE USUARIO

### Objetivo

Desarrollar una aplicación web de chat que permite a múltiples usuarios comunicarse en tiempo real a través del navegador.

### Arquitectura

La aplicación consta de tres componentes principales:

1. **Servidor (`server.js`)**: Gestiona las conexiones, mensajes y comandos de los usuarios.
2. **Cliente (`client.js`)**: Interfaz de usuario que se ejecuta en el navegador.
3. **Página Web (`index.html`)**: Muestra el chat y captura la interacción del usuario.

### Funcionalidades del Servidor

El servidor utiliza Node.js y la biblioteca `socket.io` para la comunicación en tiempo real:

```javascript
// server.js
const express = require('express');
const http = require('http');
const socketIo = require('socket.io');

const app = express();
const server = http.createServer(app);
const io = socketIo(server);

app.get('/', (req, res) => {
    res.sendFile(__dirname + '/index.html');
});

let users = {};

io.on('connection', (socket) => {
    console.log('Nuevo usuario conectado');
    socket.emit('message', 'Bienvenido al chat!');
    // Más eventos y comandos aquí...
});

server.listen(9091, () => {
    console.log('Servidor corriendo en http://localhost:9091');
});
