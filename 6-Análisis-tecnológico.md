### Análisis tecnológico

### Dispositivos móviles.
Cuando se lanzó Google Play en 2008 creando un competidor para la App Store, los desarrolladores se vieron preocupados por un desafío simple: cómo crear aplicaciones que puedan ejecutarse en iOS y Android sin duplicar todo el trabajo.
Existe una solución para esto, Kotlin Multiplatform Mobile, es una tecnología bastante nueva, pero está respaldada por una de las empresas de desarrollo más importantes de la actualidad, JetBrains.
 

![](https://github.com/jorgedam96/flipbook/blob/main/img/kmm.jpg)




Con Kotlin Multiplatform, podemos generar una biblioteca que se ejecuta de forma nativa en plataformas iOS y Android.
Esto es un paso importante en la batalla entre iOS y Android. Hasta ahora, ejecutar código de forma nativa en estas dos plataformas requiere bibliotecas C ++ complejas y una alta complejidad de codificación, lo que no es una buena idea para invertir en aplicaciones simples, esto ha cambiado con Kotlin Multiplatform. Ahora, cualquier persona con un conocimiento básico de Kotlin (utilizado para crear aplicaciones Android) puede escribir fragmentos de código que se pueden ejecutar en Android e iOS y es por ello por lo que lo he elegido.
Como otras opciones posibles estaban, Ionic, React Native o Flutter pero me he decidido por Kotlin por que creo que puede ser una opción algo menos costosa.



### Sistema del administrador(Escritorio).
He elegido C# como lenguaje para el sistema del administrador ya que permite crear interfaces vistosas y programas robustos. Además las peticiones HTTP son muy sencillas. 
Microsoft .NET Framework, que proporciona acceso a los elementos de la interfaz de Windows nativas y como interfaz de programación de aplicación gráfica Windows Forms ya que es una tecnología madura y estable.
Como otras posibles opciones estaban Windows Presentation Foundation(WPF) y Java Swing, la primera más vistosa pero la he descartado ya que me llevaría mas tiempo y esta última tiene su parecido visual con la elegida pero he preferido hacerla en C# y así utilizar las diferentes tecnologías aprendidas.






### Servidor.
SpringBoot permite configurar contenedores o servidores web Apache Tomcat, estructurar la aplicación, tener todas las dependencias en un formato legible en un archivo POM para la gestión Maven o conectar con la base de datos, todo en un momento. SpringBoot permite comenzar a desarrollar microservicios casi de inmediato e implementar sin complicaciones, incorpora JPA(Java Persistence Api) como ORM(Object Relational Mapping) así que, ahorraría la mayoría de DML(Data Manipulation Language) y DDL(Data Description Language) en base de datos y podría usar JPQL(Java Persistence Query Language) cuando necesitase una consulta más específica.
Como base de datos he dudado entre PostgreSQL y MySQL pero me he decidido por MySQL ya que es mas sencilla de configurar, aunque, daría igual utilizar una u otra, ya que, gracias a JPA para el programador es transparente la base de datos que haya detrás. Es por esto que lo he elegido como framework para el backend.
Otra opción posible sería hacer un web service con  PHP y Mysql pero lo he descartado ya que no tendría la misma seguridad a parte de JWT y me quedaría un código menos limpio.

![](https://github.com/jorgedam96/flipbook/blob/main/img/microservicios.png)

 