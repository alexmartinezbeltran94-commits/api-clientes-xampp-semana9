# API REST XAMPP Clientes - Semana 9

Actividad Práctica Sumativa correspondiente a la Semana 9 de la asignatura Taller de Plataformas Web, Unidad 3: Introducción a los sistemas de bases de datos.

El proyecto consiste en una API REST conectada a una base de datos relacional MySQL, desarrollada en PHP y ejecutada mediante Apache en XAMPP. La API permite realizar operaciones CRUD sobre la entidad clientes, aplicando consultas preparadas mediante PDO para prevenir inyección SQL.

## Tecnologías utilizadas

- PHP
- XAMPP
- Apache
- MySQL
- PDO
- Postman
- GitHub

## Modelo de datos

Base de datos:

api_clientes_db

Entidad principal:

clientes

Campos principales:

- id
- nombre
- correo
- telefono
- creado_en

También se incluye la tabla pedidos como parte del modelo entregado por la profesora.

## Estructura del proyecto

api_clientes_semana9

- api_clientes
  - clientes.php
  - conexion.php
  - config.php
  - database.sql
  - pedidos.php
  - utils.php

- assets
  - architecture.png
  - erd.png
  - hero_api.png
  - postman.png
  - security.png

- postman
  - API_REST_XAMPP_CLIENTES.postman_collection.json
  - API_REST_XAMPP_CLIENTES_actualizada.postman_collection.json

## Configuración de la base de datos

El archivo database.sql permite crear la base de datos api_clientes_db, junto con las tablas clientes y pedidos.

Para ejecutar el proyecto, se debe importar o ejecutar el archivo:

api_clientes/database.sql

en MySQL o MySQL Workbench.

## Configuración de conexión

La conexión a la base de datos se configura en el archivo:

api_clientes/config.php

Configuración utilizada:

DB_HOST: localhost  
DB_NAME: api_clientes_db  
DB_USER: api_user  
DB_PASS: Api12345.

## Ejecución del proyecto

Para ejecutar la API, se debe iniciar Apache desde XAMPP y ubicar el proyecto dentro de la carpeta htdocs.

Ruta local del proyecto:

C:\xampp\htdocs\api_clientes_semana9

URL principal de clientes:

http://localhost/api_clientes_semana9/api_clientes/clientes.php

URL principal de pedidos:

http://localhost/api_clientes_semana9/api_clientes/pedidos.php

## Endpoints principales

GET clientes.php

Permite listar todos los clientes registrados.

GET clientes.php?id=1

Permite obtener un cliente específico mediante su ID.

POST clientes.php

Permite crear un nuevo cliente enviando datos en formato JSON.

Ejemplo:

{
  "nombre": "Carlos Soto",
  "correo": "carlos.soto@correo.cl",
  "telefono": "+56944444444"
}

PUT clientes.php?id=5

Permite actualizar un cliente existente mediante su ID.

Ejemplo:

{
  "nombre": "Carlos Soto Actualizado",
  "correo": "carlos.actualizado@correo.cl",
  "telefono": "+56955555555"
}

DELETE clientes.php?id=5

Permite eliminar un cliente mediante su ID.

## Manejo de errores

La API maneja respuestas HTTP según el resultado de cada operación.

Ejemplos:

- 200 OK: consulta o actualización correcta.
- 201 Created: cliente creado correctamente.
- 404 Not Found: cliente no encontrado.
- 409 Conflict: correo electrónico duplicado.

## Seguridad

La conexión se realiza mediante PDO y las consultas SQL se ejecutan utilizando consultas preparadas. Esto evita concatenar directamente los datos ingresados por el usuario y ayuda a prevenir ataques de inyección SQL.

## Pruebas con Postman

El proyecto incluye una colección de Postman actualizada en la carpeta postman.

Archivo principal:

API_REST_XAMPP_CLIENTES_actualizada.postman_collection.json

Las pruebas realizadas incluyen:

- GET listar clientes.
- GET cliente por ID.
- POST crear cliente.
- PUT actualizar cliente.
- DELETE eliminar cliente.
- Validación de ID inexistente.
- Validación de correo duplicado con respuesta 409 Conflict.
- GET listar pedidos.
- POST crear pedido.

## Autor

Alex Martínez Beltrán