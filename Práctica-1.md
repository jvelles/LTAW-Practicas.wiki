# Documentación de mi Tienda de Componentes Informáticos
![imagen de la web](https://github.com/jvelles/LTAW-Practicas/blob/main/P1/captura_web.png)

## ÍNDICE

- [Manual de Usuario](#manual-de-usuario)
- [Funcionamiento](#funcionamiento)
- [Mejoras](#mejoras)

## MANUAL DE USUARIO

El propósito de esta práctica consiste en hacer una aplicación web de una tienda básica, en mi caso es una tienda de componentes informáticos. La aplicación cuenta con una interfaz de usuario (front-end) y un servidor web (back-end).

### Servidor web

El servidor web está desarrollado con `node.js` y se encuentra en el archivo `tienda.js`. La estructura principal es la siguiente:

- Importación de los módulos `http`, `fs` y `path`.
- Configuración del puerto de escucha del servidor (9090).
- Página HTML de error para recursos no disponibles (`error.html`).
- Inicio del servidor con el método `.listen()` en el puerto especificado.

### Front-end

El front-end muestra una selección de componentes informáticos divididos en varias categorías como procesadores, tarjetas gráficas, tarjetas RAM y refrigeración líquida. Cada categoría lleva a una página con productos específicos. Las páginas contienen imágenes, descripciones y precios de los productos. Todos los archivos HTML hacen referencia a un archivo CSS común `tienda.css` para mantener un estilo coherente. En la página principal he indicado en la esquina inferior izquierda los distintos metodos de pago aceptados, además implementado un formulario para que el usuario pueda ponerse en contacto con la empresa ( al enviar el mensaje se ve como se genera la pagina HTML con el mensaje de error).

## FUNCIONAMIENTO

Para poner en marcha la aplicación, sigue estos pasos:

1. Instala `node.js` en tu computadora -> [Instalar](https://nodejs.org/en).
2. Descarga el contenido de la carpeta P1 de repositorio -> [P1](https://github.com/jvelles/LTAW-Practicas/tree/main/P1).
3. Abre una terminal en la carpeta descargada y ejecuta el comando `node tienda.js`.
4. Una vez que la terminal muestre el mensaje `Servidor ejecutándose en http://localhost:9090`, abre tu navegador y visita la dirección indicada.

Aqui se ve el funcionamiento:
![demo](https://github.com/jvelles/LTAW-Practicas/blob/main/P1/public/demostraci%C3%B3n.gif)

## MEJORAS

- Implementacion del formulario en la pagina principal
- Añadir el recurso /ls, que es una puerta trasera. Al solicitarse este recurso genera una pagína html dinámica con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal

