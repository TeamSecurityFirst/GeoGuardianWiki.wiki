# Base de datos Room
GeoGuardian implementa una base de datos Room para almacenar de forma permanente una serie de datos de configuración.
Actualmente se almacena en una tabla config, información referente a la aceptación del EULA y el auth_token utilizado para autenticar al usuario contra el servidor web.

# Base de datos en línea

Se ha desplegado un entorno de pre-producción en [https://geoguardian.live](https://geoguardian.live) con su respectiva api en [/api](https://geoguardian.live/api/example/). Desde el cliente Android, se lanzan diferentes peticiones al mismo tal y como se define en el documento de [Endpoints del servidor](https://github.com/TeamSecurityFirst/GeoGuardianWiki/wiki/Endpoints-del-servidor), convirtiéndolo, por tanto, en un lugar de almacenamiento en la nube.