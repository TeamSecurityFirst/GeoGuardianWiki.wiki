Este documento lista los diferentes endpoints que forman la api rest del servidor de la app Geoguardian.

Para cada uno se comenta la URL, el método HTTP necesario y los campos necearios para la llamada.

### Este documento está en construcción

## Usuarios

##### Login
* Logea a un usuario y recupera su Token
* URL: _/api/user/login_
* Autenticación: No
* Método : POST
* Params: 
    * username
    * password
##### Logout
* Hace logout del usuario indicado (elimina su token)
* URL: _/api/user/logout_
* Autenticación: Si
* Método : POST
* Params: 
    * username
#### Followers
##### Obtener followers
* Recupera todos ids de los seguidores del usuario indicado
* URL: _/api/user/<user_id>/followers_
* Autenticación: Si
* Método : GET
##### Añadir o modificar follower
* Añade o modifica un seguidor al usuario indicado. Por defecto, lo añade como activo.
* URL: _/api/user/<user_id>/followers_
* Autenticación: Si
* Método : POST
* Params:
    * token
    * active (opcional)
##### Eliminar follower
* Elimina el seguidor del usuario indicado.
* URL: _/api/user/<user_id>/followers/<follower_id>_
* Autenticación: Si
* Método : DELETE
#### Followings

##### Obtener followings
* Recupera todos ids de los seguidos del usuario indicado
* URL: _/api/user/<user_id>/following_
* Autenticación: Si
* Método : GET
##### Añadir o modificar following
* Añade o modifica un seguido al usuario indicado. Por defecto, lo añade como activo.
* URL: _/api/user/<user_id>/following_
* Autenticación: Si
* Método : POST
* Params:
    * user_id
    * active (opcional)
##### Eliminar following
* Elimina el seguido del usuario indicado.
* URL: _/api/user/<user_id>/following/<following_id>_
* Autenticación: Si
* Método : DELETE

## Notificaciones
##### Envío de notificaciones a la lista de seguidores
* Descripción: Para el usuario indicado, envía el mensaje a todos sus seguidores. 
Para ello, utiliza todos los medios de notificación que estos tengan activos.
* URL: _/api/send-notifications/_
* Autenticación: Sí
* Método : POST
* Params:
    * user_id
    * message

## Pruebas

#### Ejemplo sin autenticación
* Descripción: Devuelve un mensaje si la petición ha sido correcta
* URL: _/api/example_
* Autenticación: No
* Método : GET

#### Ejemplo con autenticación
* Descripción: Devuelve un mensaje si la petición ha sido correcta
* URL: _/api/example-auth_
* Autenticación: Si
* Método : GET