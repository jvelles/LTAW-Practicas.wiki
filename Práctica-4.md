# Documentación de mi Electron App
![imagen de la web](https://github.com/jvelles/LTAW-Practicas/blob/main/P4/captura.png)

# Índice
1. [Manual de Usuario](#manual-de-usuario)
2. [Funcionamiento](#funcionamiento)
3. [Mejoras](#mejoras)

# Manual de Usuario
El objetivo de esta práctica es convertir el chat de la Práctica 3 en una aplicación nativa con Electron. La interfaz gráfica muestra la versión de Node.js, la de Electron y la de Chrome, el número de usuarios conectados, la URL a la que se deben conectar los clientes para chatear, un botón de pruebas para enviar un mensaje a todos los clientes conectados. y como mejora un código QR para facilitar la conexión.

# Funcionamiento
Para que la aplicación funcione correctamente, sigue estos pasos:

1. **Instalar Node.js en tu ordenador**: 
    - Descarga e instala Node.js desde [nodejs.org](https://nodejs.org).

2. **Descargar la carpeta del proyecto desde mi repositorio**:
    - Clona o descarga el repositorio que contiene la carpeta del proyecto [P4](https://github.com/jvelles/LTAW-Practicas/tree/main/P4).

3. **Abrir un terminal en la carpeta descargada**:
    - Navega hasta la carpeta del proyecto `P4` utilizando el terminal.

4. **Instalar las dependencias necesarias**:
    ```sh
    npm install express http socket.io electron qrcode
    ```

5. **Iniciar la aplicación**:
    - Escribe en el terminal:
    ```sh
    npm start
    ```
    - Esto abrirá directamente la aplicación de Electron. Si quieres acceder al chat desde un navegador, copia la dirección IP mostrada en la aplicación y pégala en cualquier navegador.

6. **¡Disfrutar!**:
    - Ahora puedes disfrutar de tu aplicación de chat.

Podemos ver una animación de todo el proceso de funcionamiento:

![Animación del proceso de funcionamiento](https://github.com/jvelles/LTAW-Practicas/blob/main/P4/demo.gif)