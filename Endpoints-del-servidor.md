Este documento lista los diferentes endpoints que forman la api rest del servidor de la app Geoguardian.

Para cada uno se comenta la URL, el método HTTP necesario y los campos necearios para la llamada.

### Este documento está en construcción (última actualización v.1.0)


## Estado del API
#### Estado
* Descripción: Devuelve un 200 si el servidor es accesible
* URL: _/api/status/_
* Autenticación: No
* Método : GET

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
##### Register
* Registra a un usuario comprobando que existe en Firebase
* URL: _/api/user/register_
* Autenticación: No
* Método : POST
* Params:
    * username
    * firebase_id
    * email

#### Followers
##### Obtener followers
* Recupera todos ids de los seguidores del usuario indicado
* URL: _/api/user/followers_
* Autenticación: Si
* Método : GET
##### Añadir o modificar follower
* Añade o modifica un seguidor al usuario indicado. Por defecto, lo añade como activo.
* URL: _/api/user/followers_
* Autenticación: Si
* Método : POST
* Params:
    * token
    * active (opcional)
##### Eliminar follower
* Elimina el seguidor del usuario indicado.
* URL: _/api/user/followers/<follower_id>_
* Autenticación: Si
* Método : DELETE
#### Followings

##### Obtener followings
* Recupera todos ids de los seguidos del usuario indicado
* URL: _/api/user/following_
* Autenticación: Si
* Método : GET
##### Añadir o modificar following
* Añade o modifica un seguido al usuario indicado. Por defecto, lo añade como activo.
* URL: _/api/user/following_
* Autenticación: Si
* Método : POST
* Params:
    * token
    * active (opcional)
##### Eliminar following
* Elimina el seguido del usuario indicado.
* URL: _/api/user/following/<following_id>_
* Autenticación: Si
* Método : DELETE

#### Geofences
##### Obtener todas las geofences del usuario
* Devuelve los datos de las geofences del usuario que las solicita
* URL: _/api/user/geofences/_
* Autenticación: Si
* Método : GET
##### Crear una geofence
* Crea una geofence con los datos especificados y devuelve los datos con id correspondiente
* URL: _/api/user/geofence/_
* Autenticación: Si
* Método : POST
* Params:
    * name
    * latitude
    * longitude
    * radius
    * geotype
##### Actualizer una geofence
* Actualiza una geofence existente
* URL: _/api/user/geofence/<geoid>_
* Autenticación: Si
* Método : PUT
* Params:
    * geoid
    * name
    * latitude
    * longitude
    * radius
    * geotype
##### Eliminar una geofence
* Actualiza una geofence existente
* URL: _/api/user/geofence/<geoid>_
* Autenticación: Si
* Método : DELETE
* Params:
    * geoid

#### Position
##### Obtener última posicion
* Recupera la última posicion (latitud/longitud) del usuario
* URL: _/api/user/position_
* Autenticación: Si
* Método : GET
##### Actualizar posicion
* Actualiza la útlima posición del usuario indicado.
* URL: _/api/user/position_
* Autenticación: Si
* Método : POST
* Params:
    * altitude
    * longitude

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

## Sincronización Telegram
##### Generación del Telegram Token
* Descripción: Para iniciar la sincronización con Telegram es necesario generar un Token
 que se asociará a un usuario. Posteriormente, el cliente debe enviar un /start con este Token
 al Bot de Telegram para que lo reconozca.
* URL: _/api/telegram/token/_
* Autenticación: Sí
* Método : POST
* Params: Ninguno

##### Eliminar el Telegram Token
* Descripción: Se elimina el telegram token del usuario indicado.
* URL: _/api/telegram/token/_
* Autenticación: Sí
* Método : DELETE

##### Gancho del Telegram Bot
* Descripción: URL únicamente destinada a escuchar las peticiones del Telegram bot que informarán cuando
 se haya recibido un /start de un usuario, para pasar a su sincronización.
* URL: _/api/telegram/sync/_
* Autenticación: No
* Método : POST
* Body: Es necesario pasar un JSON con la información necesaria. Se sube un ejemplo a la rama de documentación.

## Pruebas

#### Ejemplo con autenticación
* Descripción: Devuelve un mensaje si la petición ha sido correcta
* URL: _/api/example-auth_
* Autenticación: Si
* Método : GET