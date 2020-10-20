
Requisitos funcionales:

Un requisito funcional define una función del sistema de software o sus componentes. Una función es descrita como un conjunto de entradas, comportamientos y salidas.

-RF1: El sistema debe permitir geolocalizar libros.

-RF2: El sistema debe mostrar una línea de tiempo con los libros más populares indicando su estado, puntuación, comentarios.

-RF3: El sistema debe mostrar un listado de contactos donde podemos seleccionar uno de ellos para quedar e intercambiar libros.

-RF4: El sistema debe mostrar una línea de tiempo donde veremos el historial de nuestras lecturas.

-RF5: El sistema debe mostrar una zona de perfil público con el nombre, descripción del usuario, número de seguidores, fotografía de perfil, lecturas recientes y un código QR.

-RF6: El sistema debe disponer de un buscador de libros.

-RF7: El sistema debe permitir reservar un libro.

-RF8: El sistema debe mostrar los datos de recogida de un libro

-RF9: El sistema debe mostrar un listado de usuarios de nuestra plataforma.

-RF10: El sistema debe permitir intercambiar información con los otros usuarios.

-RF11: El sistema debe permitir agregar usuarios.

-RF12: El sistema debe disponer de un sistema de creación de cuentas.

-RF13: El sistema debe permitir la identificación de un usuario.

-RF14: El sistema debe disponer de notificaciones en todo momento.

-RF15: El sistema debe permitir gestionar los libros subidos.

-RF16: El sistema debe permitir al usuario editar su perfil.

-RF17: El sistema debe estar securizado.

-RF18: El sistema debe ser testeable.


Requisitos no funcionales:

Un requisito no funcional o atributo de calidad es, en la ingeniería de sistemas y la ingeniería de software, un requisito que sabe bien y especifica criterios que pueden usarse para juzgar la operación de un sistema en lugar de sus comportamientos específicos, ya que estos corresponden a los requisitos funcionales. 


-RNF1: El sistema debe cumplir los patrones de diseño Material.

-RNF2: El sistema debe cumplir los patrones de diseño iOS.

-RNF3: El sistema debe ser usable.

-RNF4: El sistema debe asegurar una correcta experiencia de uso.

-RNF5: Los datos del sistema se almacenarán remotamente en una base de 
datos tipo relacional PostgreSQL o No-SQL MongoDB/Firebase.

-RNF6: El sistema debe permitir leer el código de barras o QR con la cámara del 
móvil.

-RNF7: El acceso a almacenamiento se hará́ a través de una API REST.

-RNF8: El sistema se desarrollará con un framework para apps híbridas.

-RNF9: El sistema debe ser probable y testeable completamente con herramientas como POSTMAN.

-RNF10: El sistema debe estar desplegado y accesible desde cualquier momento o lugar utilizando Docker, Heroku, AWS, Servidor y Tienda de Apps.

-RNF11: El método de autenticación del sistema debe implementar los
sistemas de autorización de Google y Twitter.


Requisitos de información:

Son aquellos requisitos que se refieren a los datos tratados en el programa.
    
-RI1: Usuario. Representa el modelo con el que se tratará para la gestión de los usuarios, sus campos son: id, nombre, apellidos, email, contraseña, foto de perfil, fecha de registro.

-RI2: Libro. Representa el modelo con el que se tratará para la gestión de los libros, sus campos son: id, titulo, autor, genero.

-RI3: localización. Representa el modelo con el que se tratará para la gestión de las localizaciones de los libros, sus campos son: id, idLibro ,latitud, longitud.

-RI4: Reserva. Representa el modelo con el que se tratará para la gestión de las reservas de los libros, sus campos son: id, idUsuario, idLibro, fechaReserva, fechaDevolucion.