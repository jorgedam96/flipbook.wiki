Presentación.

Se trata de un sistema de Bookcrossing donde los usuarios dejarán libros en lugares públicos para que los recojan otros lectores, que después harán lo mismo.


En el sistema móvil (APP) encontramos las siguientes características/funciones:

-Los libros disponibles podrán localizarse por GPS.

-Línea de tiempo con los libros más populares indicando su estado, puntuación, comentarios.

-Un listado de contactos donde podemos seleccionar uno de ellos para quedar e intercambiar libros.

-Una línea de tiempo donde veremos el historial de nuestras lecturas.

-Una zona de perfil público con el nombre, descripción del usuario, número de seguidores, fotografía de perfil, lecturas recientes y un código QR único para que otros usuarios puedan añadirnos como contacto.

-Un buscador de libros en todo el sistema.

-La reserva de un libro se realiza a través de su código de barras, escaneándolo desde la aplicación e indicando la fecha de devolución.

-A la hora de mostrar los datos de un libro nos debe indicar en qué puntos de recogida podemos obtenerlo y la ruta para llegar.

-Podremos tener un listado de usuarios de nuestra plataforma e intercambiar información con ellos.

-Para agregar a un usuario o seguirlo, podemos buscar su nombre de usuario o simplemente escanear el QR que nos puede mandar o mostrar por su pantalla.

-El sistema de creación de cuentas e identificación, puede ser propio y además implementará los sistemas de autorización de Google y Twitter.

-Podremos recibir notificaciones en todo momento.


En el sistema de administración (Programa para PC) encontramos las siguientes características/funciones:

-Gestión de libros.

-Gestión de reservas. 

-Análisis de reservas. 

-Toma de medidas para usuarios que hacen mal uso del sistema o no devuelven libros en la fecha indicada.

-Notificaciones y correos.

-Informes detallados.


En el servidor encontramos las siguientes características/funciones:

-Todos los datos se almacenan remotamente en un servidor (imágenes, usuarios, historial, etc.)

-La autorización se hará utilizando el sistema de Firebase o en su defecto JWT. 

-Las aplicaciones móviles serán multiplataforma y funcionar en Android o iOS.

-La aplicación debe cumplirrá con los patrones de diseño Material o iOS, debe ser usable y asegurar una correcta experiencia de uso.

-Los datos se almacenarán remotamente en una base de datos tipo relacional PostgreSQL o No-SQL MongoDB/Firebase.

-Se usarán tecnologías de cámara, geolocalización y geoposiconamiento, así como navegación.

-El acceso a almacenamiento se hará́ a través de una API REST propia en SpringBoot u otro mecanismo, estará securizada (JWT) y será probable y testeable completamente sin aplicación cliente con herramientas como POSTMAN.
