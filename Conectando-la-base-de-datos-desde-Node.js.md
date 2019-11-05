# Conectando la base de datos desde Node.js
Usaremos el módulo node-postgres para crear un grupo de conexiones. De esta manera, no tenemos que abrir un cliente y cerrarlo cada vez que hacemos una consulta.
Debemos crear un archivo llamado queries.js y usar la configuración de nuestra conexión PostgreSQL. Como se puede observar en la siguiente imagen usamos la información de el login y base de datos que creamos al inicio de la guía.
Ejemplo:
`const Pool = require('pg').Pool`\
	`const pool = new Pool({`\
  	  `user: 'Me',`\
  	  `host: 'localhost',`\
  	  `database: 'api',`\
  	  `password: 'contra123',`\
  	  `port: 5432,`\
	`})`\
## Creando rutas
Nuestro objetivo es permitir las operaciones de GET, POST, PUT y DELETE  en nuestra api por lo que tenemos que crear rutas para cada punto y una función que corresponda a cada consulta.
Vamos a crear seis funciones para seis rutas, como se ve en la lista a continuación. Primero, revisaremos y crearemos todas las funciones para cada ruta, luego exportaremos las funciones para que sean accesibles:

* GET — /users | getProducts()
* GET — /users/:id | getProductsId()
* POST — users | createProduct()
* PUT — /users/:id | updateProduct()
* DELETE — /users/:id | deleteProduct ()

En index.js, creamos un app.get () para el endpoint raíz con una función en él. Ahora en queries.js, crearemos endpoints que mostrarán todos los productos, mostrarán un solo producto, crearán un nuevo producto, actualizarán un producto existente y eliminarán un producto.
## GETProducts
Nuestro primer punto final será una solicitud GET. Dentro de pool.query () podemos poner el SQL sin formato que tocará la base de datos de la API. Seleccionaremos a todos los productos y los mostraremos.

![image](https://user-images.githubusercontent.com/49501942/68172477-4eb3b980-ff3d-11e9-96b5-255630208d27.png)

## GetProductsByID
Para nuestra solicitud de id, usaremos una cláusula WHERE para desplegar los resultados que necesitamos
![image](https://user-images.githubusercontent.com/49501942/68172488-5f642f80-ff3d-11e9-99d3-951f0078b693.png)
## CreateNewProduct
La API llevará una solicitud GET y POST al endpoint/ product. En la solicitud POST, agregaremos un nuevo producto.

![image](https://user-images.githubusercontent.com/49501942/68172508-730f9600-ff3d-11e9-9d2e-d3e56bf0267b.png)
## updateProduct.
El endopoint / users /: id también tomará dos solicitudes HTTP: la GET que creamos para getProductById, y también una PUT, para modificar un producto existente. Para esta consulta, combinaremos lo que aprendimos en GET y POST para usar la cláusula UPDATE.
![image](https://user-images.githubusercontent.com/49501942/68172538-933f5500-ff3d-11e9-91e1-79a50035eb98.png)
## DeleteProduct
Finalmente haremos un delete sobre el endpoint /producs/:id para borrar un producto específico.
![image](https://user-images.githubusercontent.com/49501942/68172557-a0f4da80-ff3d-11e9-9a3b-7fa017041359.png)

## Export
Para acceder a estas funciones desde index.js, necesitaremos exportarlas en el archivo. Podemos hacer esto con module.exports, creando un objeto de funciones.
`module.exports = {`\
  `getUsers,`\
  `getUserById,`\
  `createUser,`\
  `updateUser,`\
  `deleteUser,`\
`}`\

## Completando la configuración
Ahora que tenemos todas nuestras consultas, lo último que debemos hacer es colocarlas en el archivo index.js y crear rutas de punto final para todas las funciones de consulta que creamos.
Para obtener todas las funciones exportadas de queries.js, necesitaremos el archivo y lo asignaremos a una variable.

`const db = require('./queries')`
Ahora para cada endpoint, estableceremos el método de solicitud HTTP, la ruta URL del endpoint y la función relevante.
`app.get('/productos, db.getProducts)`\
`app.get('/ productos /:id', db.getProductsById)`\
`app.post('/ productos, db.createProduct)`\
`app.put('/ productos /:id', db.updateProduct)`\
`app.delete('/ productos /:id', db.deleteProduct)`\

Ahora si se vuelve a correr el archivo index.js se debe de estar corriendo el servidor, la base de datos.

* node index.js

Pero ¿cómo podemos probar nuestras solicitudes POST, PUT y DELETE?
Esto se puede hacer con curl, una herramienta de línea de comandos que ya está disponible en su terminal. A continuación, se muestran ejemplos que puede ejecutar en la línea de comandos para probar todos los protocolos.

`curl –data "name=Frijol&img=img.urlquantity=10&date=2015-10-10 10:31:22" 
http://localhost:3000/products`

`curl -X PUT -d "name=Arroz " -d "pic=img.url"-d "quantity=10"-d "2015-10-10 10:31:22"
http://localhost:3000/product/1`

`curl -X "DELETE" http://localhost:3000/products/1`

