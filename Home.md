# Generando una base de datos postgreSQL

     Para iniciar la creación de nuestro api primero necesitamos tener una base de datos funcionando. En este caso se utilizará una base de datos PostgreSQL y pgAdmin4 para su manejo. En caso de que no se tenga instalado PostgreSQL o pgAdmin 4 se puede obtener del siguiente enlace: https://www.postgresql.org/download/windows/.
Una vez tenemos instalados los programas necesarios podemos iniciar nuestra creación de la base de datos abriendo pgAdmin 4. Primero debemos crear un login con el cual nos conectaremos a la base de datos desde programas externos.
 
![image](https://user-images.githubusercontent.com/49501942/68171371-13af8700-ff39-11e9-90f2-9c4d841e6483.png)

En nuestro caso le pondremos de nombre “Me” y de contraseña “contra123”. Además, le daremos todos los privilegios que se puedan.

![image](https://user-images.githubusercontent.com/49501942/68171389-288c1a80-ff39-11e9-8130-84fb09bd1467.png)
![image](https://user-images.githubusercontent.com/49501942/68171390-2a55de00-ff39-11e9-9b28-ecc8f9f2d994.png)
![image](https://user-images.githubusercontent.com/49501942/68171391-2c1fa180-ff39-11e9-9ad9-a986ad79e8ec.png)

Ahora que tenemos nuestro login listo podemos crear nuestra base de datos a la cual llamaremos api.

![image](https://user-images.githubusercontent.com/49501942/68171419-4c4f6080-ff39-11e9-9610-64978fb94302.png)
![image](https://user-images.githubusercontent.com/49501942/68171421-4e192400-ff39-11e9-9468-49836b1e67ce.png)

Ahora que tenemos creada nuestra base de datos solo queda crear la tabla sobre la cual trabajaremos. En nuestro caso se creo una tabla llamada productos con los siguientes atributos: idAlimento, nombre, foto, cantidad, fechaCaducidad. La sentencia sql para crear esta tabla se debería ver como la siguiente.

![image](https://user-images.githubusercontent.com/49501942/68171432-5c674000-ff39-11e9-9c23-91e21ba801fd.png)
