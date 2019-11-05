# Iniciando un servidor Express

En este punto hemos finalizado la creación y configuración de base de datos postgres, y podemos iniciar con la configuración de nuestra aplicación en Node.js y un servidor Express.
Lo primero que debemos hacer es crear la ubicación donde queremos iniciar nuestra aplicación. Usando el comando mkdir ‘nombre’ en la ubicación donde queremos crear nuestra carpeta e ingresar al a esa carpeta con el comando cd ‘nombre’. Como se aprecia en la siguiente ilustración.

![image](https://user-images.githubusercontent.com/49501942/68171547-d4356a80-ff39-11e9-8076-ee2c8475733c.png)

Se debe crear un archivo package.json con el comando npm init -y, o de forma manual se crea ese archivo tipo json y se ingresa la siguiente información:

`{`\
  `"name": "node-api-postgres",`\
  `"version": "1.0.0",`\
  `"description": "RESTful API with Node.js, Express, and PostgreSQL",`\
  `"main": "index.js",`\
  `"license": "MIT"`\
`}`

Debemos instalar Express para el servidor y node-postgres (pg) para poder conectarnos a PostgreSQL. Para hacer la instalación ingresamos a la línea de comandos e ingresamos el siguiente comando.
* npm i express pg

Ahora debemos crear un archivo index.js, que usaremos como punto de entrada para nuestro servidor. En la parte superior, necesitaremos el módulo express, y configuraremos las variables de nuestra aplicación y puerto.
(A continuación, se presenta el código de configuración)

`const express = require('express')`\
`const bodyParser = require('body-parser')`\
`const app = express()`\
`const port = 3000`\
`app.use(bodyParser.json())`\
`app.use(`\
  `bodyParser.urlencoded({`\
    `extended: true,`\
  `})`\
`)`

También agregamos una ruta que busque un GET en la raíz ( / ) del URL y retorne información general en forma de JSON .
  `app.get('/', (request, response) => {`\
  `response.json({ info: 'Node.js, Express, and Postgres API' })`\
`})`

Ahora vamos a configurar la aplicación para escuchar en el puerto que se requiera.
`app.listen(port, () => {`\
  `console.log(`App running on port ${port}.)`\
`})`

Finalmente podemos guardar el archivo y en la línea de comandos podemos iniciar el servidor con el siguiente comando.
* node index.js
Ahora al ir a **http://localhost:3000** en el navegador, se podrá visualizar la información general en formato Json que se configuro anteriormente.
El servidor Express se está ejecutando ahora, pero solo está enviando algunos datos JSON estáticos que creamos. El siguiente paso es conectarse a PostgreSQL desde Node.js para poder realizar consultas dinámicas.