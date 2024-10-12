# Gestión de Publicaciones

Este servicio corresponde a la creación de publicaciones de rutas, su consulta y su eliminación. 

## Índice

1. [Estructura](#estructura)
2. [Ejecución](#ejecución)
3. [Uso](#uso)
4. [Otras Caracteristicas](#Otras\_Caracteristicas)
5. [Autor](#autor)


## Estructura
Segun lo recomendado se construyeron las siguientes carpetas
- **src:** LA cual contiene el codigo y logica del servicio
  - **src/models:** Esta carpeta contiene la capa de persistencia, donde se definen el modelo de la entidad usuario.
  - **src/commands:** Contiene el codigo para cada caso de uso, por ejemplo "crear usuario", "generar token, etc"
  - **src/blueprints:** Esta carpeta alberga la capa de aplicación de nuestro microservicio, encargada de definir y desarrollar cada servicio API que exponemos.
  - **src/errors:** Para devolver errores HTTP en los blueprints
- **tests:** En la cual estan implementados los tests unitarios
- **Dockerfile:** Define cómo se debe construir la imagen de la aplicación.
- **docker-compose.yml:** Encargado de montar la base de datos y la aplicación.
- **.env:** Almacena variables de entorno como configuraciones y credenciales de manera segura

## Ejecución
En la raiz del servicio utilizar como plantilla el archivo "env.template" y crear uno denominado "env.development", con la siguiente informacion:
VERSION=1.0
* DB_USER=postgres
* DB_PASSWORD=postgres
* DB_HOST=post_db
* DB_PORT=5432
* DB_NAME=post_db
* USER_PATH="http://users:3000"

Seguidamente, ejecutar el siguiente comando:
```bash
docker-compose up --build
```
## Uso
Despues de iniciarse los contenedores, puede ejecutar los endpoints de acuerdo a la siguiente detale:

# Servicio de Gestión de Publicaciones

El servicio de gestión de publicaciones permite crear, buscar, eliminar y consultar publicaciones.

## 1. Creación de Publicación

Crea una publicación asociada al usuario al que pertenece el token.

- **Método:** `POST`
- **Ruta:** `/posts`
- **Parámetros:** N/A
- **Encabezados:**
  - `Authorization: Bearer token`
- **Cuerpo:**
  ```json
  {
    "routeId": "id del trayecto",
    "expireAt": "fecha y hora máxima en que se recibirán ofertas en formato ISO"
  }

## Pruebas
- Ejecutar la BD de pruebas
```
docker run --name postgres-pruebas-local \
  -e POSTGRES_USER=user_management_user \
  -e POSTGRES_PASSWORD=user_management_pass \
  -e POSTGRES_DB=user_management_db \
  -p 5432:5432 \
  -d postgres:13
```
- Dirigirse a la carpeta  "user_management"
- Activar el entorno virtual, puede utilizar los siguientes comandos en linux:
  - python3 -m venv venv
  - source venv/bin/activate
- Instalar las dependencias:
  - pip install -r requirements.txt
- Ejecutar las pruebas:
  - pytest --cov-fail-under=70 --cov=src

### Respuestas

| Código | Descripción                                                                | Cuerpo                                                                                                                                |
|--------|----------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| 401    | El token no es válido o está vencido.                                      | N/A                                                                                                                                   |
| 403    | No hay token en la solicitud.                                              | N/A                                                                                                                                   |
| 400    | Alguno de los campos no está presente en la solicitud o no tiene el formato esperado. | N/A                                                                                                                                   |
| 412    | La fecha de expiración no es en el futuro o no es válida.                  | `{ "msg": "La fecha expiración no es válida" }`                                                                                       |
| 201    | La publicación se ha creado con éxito.                                     | `{ "id": "id de la publicación", "userId": "id del usuario que creó la publicación", "createdAt": "fecha y hora de creación en formato ISO" }` |

### 2. Ver y filtrar publicaciones

Retorna el listado de publicaciones que coinciden con los parámetros brindados. Solo un usuario autorizado puede realizar esta operación.

- **Método:** GET
- **Ruta:** `/posts?expire={true|false}&route={routeId}&owner={id|me}`
- **Parámetros:** Todos los parámetros son opcionales, y su funcionamiento es de tipo AND.
  - `expire`: filtra por publicaciones expiradas o no expiradas.
  - `route`: id del trayecto que se desea usar para el envío.
  - `owner`: dueño de la publicación. Se reciben ids o el valor `me` que indica al usuario del token.

  En el caso de que ninguno esté presente se devolverá la lista de datos sin filtrar. Es decir, todas las publicaciones.

- **Encabezados:** 
  - `Authorization: Bearer token`

- **Cuerpo:** N/A

#### Respuestas

| Código | Descripción                                                                  | Cuerpo                                                                                                                              |
|--------|------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| 401    | El token no es válido o está vencido.                                        | N/A                                                                                                                                 |
| 403    | No hay token en la solicitud.                                                | N/A                                                                                                                                 |
| 400    | Alguno de los campos de búsqueda no tiene el formato esperado.               | N/A                                                                                                                                 |
| 200    | Listado de publicaciones que corresponden a la búsqueda.                     | `[ { "id": "id de la publicación", "routeId": "id del trayecto", "userId": "id del usuario owner de la publicación", "expireAt": "fecha y hora máxima en que se recibirán ofertas en formato ISO", "createdAt": "fecha y hora de creación de la publicación en formato ISO" } ]` |

### 3. Consultar una publicación

Retorna una publicación, solo un usuario autorizado puede realizar esta operación.

- **Método:** GET
- **Ruta:** `/posts/{id}`
- **Parámetros:** 
  - `id`: identificador de la publicación

- **Encabezados:** 
  - `Authorization: Bearer token`

- **Cuerpo:** N/A

#### Respuestas

| Código | Descripción                                             | Cuerpo                                                                                                                            |
|--------|---------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| 401    | El token no es válido o está vencido.                   | N/A                                                                                                                               |
| 403    | No hay token en la solicitud.                           | N/A                                                                                                                               |
| 400    | El id no es un valor string con formato UUID.           | N/A                                                                                                                               |
| 404    | La publicación con ese id no existe.                    | N/A                                                                                                                               |
| 200    | Publicación que corresponde al identificador.           | `{ "id": "id de la publicación", "routeId": "id del trayecto", "userId": "id del usuario owner de la publicación", "expireAt": "fecha y hora máxima en que se recibirán ofertas en formato ISO", "createdAt": "fecha y hora de creación de la publicación en formato ISO" }` |


### 4. Eliminar publicación

Elimina una publicación, solo un usuario autorizado puede realizar esta operación.

- **Método:** DELETE
- **Ruta:** `/posts/{id}`
- **Parámetros:** 
  - `id`: identificador de la publicación.

- **Encabezados:** 
  - `Authorization: Bearer token`

- **Cuerpo:** N/A

#### Respuestas

| Código | Descripción                                             | Cuerpo                              |
|--------|---------------------------------------------------------|-------------------------------------|
| 401    | El token no es válido o está vencido.                   | N/A                                 |
| 403    | No hay token en la solicitud.                           | N/A                                 |
| 400    | El id no es un valor string con formato UUID.           | N/A                                 |
| 404    | La publicación con ese id no existe.                    | N/A                                 |
| 200    | La publicación fue eliminada.                           | `{ "msg": "la publicación fue eliminada" }` |


### 5. Consulta de salud del servicio

Usado para verificar el estado del servicio.

- **Método:** GET
- **Ruta:** `/posts/ping`
- **Parámetros:** N/A
- **Encabezados:** N/A
- **Cuerpo:** N/A

#### Respuestas

| Código | Descripción                                    | Cuerpo |
|--------|------------------------------------------------|--------|
| 200    | Solo para confirmar que el servicio está arriba. | `pong` |

### 6. Restablecer base de datos

Usado para limpiar la base de datos del servicio.

- **Método:** POST
- **Ruta:** `/posts/reset`
- **Parámetros:** N/A
- **Encabezados:** N/A
- **Cuerpo:** N/A

#### Respuestas

| Código | Descripción                        | Cuerpo                                   |
|--------|------------------------------------|------------------------------------------|
| 200    | Todos los datos fueron eliminados. | `{ "msg": "Todos los datos fueron eliminados" }` |


## Otras Caracteristicas
- El servicio fue desarrollado en  Python con Flask
- Para la persistencia en base de datos, se utilizó Postgresql

## Autor
Cristian Arnulfo Arias Vargas
- correo: ca.ariasv1@uniandes.edu.co