



![](https://github.com/jorgedam96/flipbook/blob/main/img/Diagrama_html_117c1f0d22c7dc33.png)






SQL es un sistema de gestión de bases de datos relacional, multihilo y multiusuario con más de seis millones de instalaciones; usado por muchos sitios web grandes y populares, como Wikipedia, Google (no para búsquedas), Facebook, Twitter, Flickr, y YouTube.

La diferencia conceptual entre SQL y NoSQL, es que resuelven escenarios completamente diferentes y excluyentes el uno del otro; ya que para lo que resulta ideal SQL, no lo es NoSQL y al revés .

 

Algunas diferencias:

SQL permite combinar de forma eficiente diferentes tablas para extraer información relacionada, mientras que NoSQL no lo permite o muy limitadamente.

NoSQL permite distribuir grandes cantidades de información; mientras que SQL facilita distribuir bases de datos relacionales.

SQL permite gestionar los datos junto con las relaciones existentes entre ellos; en NoSQL no existe este tipo de utilidades .


Es por ello que se ha decidido implantar un modelo de base de datos relacional
y con ello SQL.

















Fuente: https://www.facilcloud.com/noticias/sql-vs-nosql-which-one-should-i-use/

Diagrama Entidad-Relación


![](https://github.com/jorgedam96/flipbook/blob/main/img/Captura de pantalla de 2020-11-26 02-04-36.png)

Estructura de la base de datos


![](https://github.com/jorgedam96/flipbook/blob/main/img/Captura de pantalla de 2020-11-26 02-09-23.png)




Diagrama de Clases

En ingeniería de software, un diagrama de clases en Lenguaje Unificado de Modelado (UML) es un tipo de diagrama de estructura estática que describe la estructura de un sistema mostrando las clases del sistema, sus atributos, operaciones (o métodos) y las relaciones entre los objetos.


![](https://github.com/jorgedam96/flipbook/blob/main/img/Captura de pantalla de 2020-11-26 02-02-15.png)



Un usuario puede reservar uno o varios libros.
Un libro puede ser reservado por un usuario.

Un usuario puede subir uno o varios libros.
Un libro puede ser subido por un usuario.

Una reserva se puede hacer de un libro.
Un libro puede tener una o ninguna reserva .

Un libro tiene una localización.
Una localización pertenece a un libro.

Fuente: https://es.wikipedia.org/wiki/Diagrama_de_clases