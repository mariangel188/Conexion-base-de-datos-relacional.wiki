# Trabajo de consulta

* **_¿Qué es JDBC y cuáles son sus componentes?_**

    JDBC (Java Database Connectivity) es un conjunto de herramientas de API utilizadas para conectar aplicaciones escritas en Scala con bases de datos 
    relacionales. Esta API permite realizar solicitudes de acceso utilizando el lenguaje SQL, para que luego sean procesadas por la aplicación 
    encargada de gestionar la base de datos.

    _Sus componentes son los siguientes:_

     - Driver Manager: Administra los controladores de las base de datos y se encarga de establecer las conexiones necesarias.

     - Driver: Actúa como un intermediario entre la aplicación y el gestor de la base de datos.

     - Connection: Representa una conexión establecida con una base de datos específica.

     - Statement: Se utiliza para ejecutar sentencias SQL.

     - ResultSet: Almacena los resultados devueltos por una consulta SQL.+

     - SQLException: Gestiona los errores y excepciones que ocurren durante las operaciones en la base de datos.
***


* _**Documente 2 librerías de Scala que permitan conectarse a una base de datos relacional. En una tabla resuma sus diferencias.**_

|     Librerías de Scala      |                                Diferencias                                                                              |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------|
|    Librería Slick   | Facilita el trabajo con bases de datos relacionales y se puede interactuar con la base de datos casi de la misma manera que se lo hace con las colecciones en scala.  Admite consultas ORM y funcionales y es un soporte para MySQL.                                                      |
|    Librería Doobie  | Es puramente funcional para scala, no es un ORM ni tampoco contiene un álgebra relacional, proporciona una forma basada en contruir programas. Tiene un control preciso de la conexión y tiene una integración con cats y zio.                                                     |

* _**Documentar cómo establecer una conexión a una base de datos relacional (mysql). Siga los siguientes pasos:**_

  - Genere una base de datos en mysql
  - Genere una tabla con datos de prueba

![image](https://github.com/user-attachments/assets/28c44f91-7218-4091-bd80-3ec1cc406835)


* _**Desde Scala establezca la conexión a la base datos (opcional) Desde Scala realice la consulta de todos los datos de la tabla de prueba.**_ 

