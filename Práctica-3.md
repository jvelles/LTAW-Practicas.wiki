# Documentación de mi Chat App
![imagen de la web](https://github.com/jvelles/LTAW-Practicas/blob/main/P3/image.png)

## Índice
- [Introducción](#introducción)
- [Back-end](#back-end)
  - [Servidor](#servidor)
  - [Cliente](#cliente)
- [Front-end](#front-end)
- [Funcionamiento](#funcionamiento)
- [Animación del Proceso](#animación-del-proceso)

## Introducción

El objetivo de esta práctica es desarrollar una aplicación Web de Chat que permita a múltiples usuarios comunicarse entre sí a través del navegador. La aplicación está compuesta por un programa servidor en Node.js y un cliente web. Cada vez que un usuario se conecta al servidor, este le envía un mensaje de bienvenida visible solo para él, mientras que a los demás participantes se les anuncia la llegada de un nuevo usuario.

## Back-end

### Servidor

El servidor utiliza Node.js y la biblioteca `socket.io` para el intercambio de datos en tiempo real entre los clientes y el servidor. El servidor está configurado para escuchar en el puerto 9091. Las dependencias necesarias incluyen `socket.io`, `http` y `express`. 

El servidor ofrece funcionalidades especiales accesibles a través de comandos que comienzan con `/`:

- `/help`: Muestra una lista de todos los comandos soportados.
- `/list`: Devuelve el número de usuarios conectados.
- `/hello`: Envía un saludo desde el servidor.
- `/date`: Muestra la fecha actual.
- `/hour`: Muestra la hora actual.

Los mensajes que no comienzan con `/` se envían a todos los usuarios conectados.

### Cliente

En el lado del cliente, se manejan las interacciones del usuario y los mensajes. Se implementa una función de audio que reproduce un sonido cada vez que se envía un mensaje. Las principales variables incluyen `username` para el nombre de usuario y `msg_entry` para gestionar los mensajes ingresados. Al enviar un mensaje, este se muestra en pantalla y luego se limpia el campo de entrada para permitir la continuación del chat.

## Front-end

El front-end consiste en un recuadro donde se muestran los mensajes escritos por los clientes. Se utilizan `HTML` y `CSS` para estructurar y estilizar la página.

## Funcionamiento

Para ejecutar la aplicación, seguir los siguientes pasos:

1. Instalar Node.js en el ordenador.
2. Descargar la carpeta [P3](https://github.com/jvelles/LTAW-Practicas/tree/main/P3) del repositorio.
3. Abrir un terminal en la carpeta descargada y ejecutar los comandos siguientes:
- npm install
- npm i express
- npm i http
- npm i socket.io

4. Iniciar el servidor ejecutando `node server.js`.
5. Abrir un navegador y acceder a `http://localhost:9091`.

## Mejoras

- Incluir sonidos cuando se reciben mensajes
- Permitir que los usuarios tengan nicknames
- Mostrar los usuarios que están conectados
- Mensaje cuando uno de los usuarios se desconecta

## Animación del Proceso

Aqui se ve el funcionamiento:

![demo](https://github.com/jvelles/LTAW-Practicas/blob/main/P3/demos.gif)

¡Ahora solo queda disfrutar del chat!

