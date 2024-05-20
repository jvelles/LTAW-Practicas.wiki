# Documentación de mi Tienda de Componentes Informáticos
![imagen de la web](https://github.com/jvelles/LTAW-Practicas/blob/main/P2/image.png)

## ÍNDICE
- [Manual de Usuario](#manual-de-usuario)
- [Funcionamiento](#funcionamiento)
- [Mejoras](#mejoras)

## MANUAL DE USUARIO

El propósito de esta práctica consiste en añadir a la anterior práctica mecanismos que permitan una interacción entre el cliente y el servidor. Las páginas que nos devuelva el servidor serás dinámicas, y contendrán información generada al vuelo

### Servidor web

El servidor web está desarrollado con Node.js y se encuentra en el archivo `tienda.js`. La estructura principal es la siguiente:

1. Importación de los módulos `express`, `body-parser`, `express-session`, y `ejs`

2. Configuración del puerto de escucha del servidor (9090).
3. Configuración de vistas y rutas.
4. Página HTML de error para recursos no disponibles (error.html).
5. Inicio del servidor con el método `.listen()` en el puerto especificado.

### Front-end

El front-end muestra una selección de componentes informáticos divididos en varias categorías como procesadores, tarjetas gráficas, tarjetas RAM y refrigeración líquida. Todos los archivos HTML hacen referencia a un archivo CSS común `tienda.css` para mantener un estilo coherente.

### Usuarios

A continuación se muestra una lista de usuarios con acceso (Sólo podremos acceder si son válidos estos usuarios):

- **Usuario:** root
  - **Nombre Real:** Admin
  - **Correo Electrónico:** admin@example.com
  - **Contraseña:** root

- **Usuario:** javi
  - **Nombre Real:** Javier
  - **Correo Electrónico:** user1@example.com
  - **Contraseña:** 1212

### Login
El acceso a tu cuenta se hará mediante una opción disponible en la página principal. Al acceder a esa opción se pedirá que introduzcas el nombre del usuario. Si el usuario es correcto, aparecerá la página principal y se te indicará que estás conectado como el usuario tal.
Carrito de la compra
Se implementará un carrito de la compra donde se irán añadiendo todos los productos. Para simplificar, no habrá opción de quitar del carrito

### Procesamiento de la compra
Una vez que el usuario ya ha metido productos en el carrito, pinchará en una opción para finalizar la compra. La tienda mostrará una página con el contenido actual del carrito y un formulario para solicituar al usuario los siguientes datos adicionales: dirección de envío y número de tarjeta para realizar el pago. Una vez introducidos, la tienda confirmará que el pedido se ha realizado y almacenará este pedido en la base de datos (fichero tienda.json)

### Búsqueda con autocompletado
La página principal debe ofrecer la opción de buscar un producto mediante una caja de búsqueda. Al escribir 3 ó más caracteres, aparecerá un menú desplegable con las opciones posibles. Al apretar el botón de buscar se enviará esta inforamción, y el servidor devolverá una página con información sobre el producto (o ir directamente a la página del producto)

## FUNCIONAMIENTO

Para poner en marcha la aplicación, sigue estos pasos:

1. Instala Node.js en tu computadora.
2. Descarga el contenido de la carpeta `P2` del repositorio.
3. Abre una terminal en la carpeta descargada y ejecuta el comando `npm install express body-parser express-session ejs` para instalar las dependencias.
4. Ejecuta el comando `node tienda.js`.
5. Una vez que la terminal muestre el mensaje `Servidor ejecutándose en http://localhost:9090`, abre tu navegador y visita la dirección indicada.


Aquí se ve el funcionamiento:

![demo](https://github.com/jvelles/LTAW-Practicas/blob/main/P2/demos.gif)

## MEJORAS

### Control de Stock

Se implementa el control de stock: al añadir un producto al carrito, se decremente el stock y se almacena en la base de datos. Si el stock de un producto es 0, NO aparece la opción de añadir al carrito. Además, si queremos reestablecer el Stock de los productos, con el comando `node scripts/updateStock.js`  se reestablece el stock.

### Usuario

Al acceder al login se pedirá una contraseña para iniciar sesión.

Con esta estructura y las mejoras implementadas, la tienda de componentes informáticos ofrece una experiencia más completa y funcional para los usuarios y administradores.
