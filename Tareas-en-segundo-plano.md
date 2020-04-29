# Rastreamiento de la localización en segundo plano.

Como el principal objetivo de la aplicación es monitorizar los desplazamientos de los usuarios, para que, en caso de ocurrir algún desvío o problema inesperado, se pueda avisar a quien haya prefijado con antelación, creemos que es necesario tener un servicio en segundo plano relacionado con esta tarea.

Se ha pensado tener un servicio que, en cuanto se abra la aplicación, este comprobando con una frecuencia relativamente alta(rango mínimo todavía por establecer) la posición actual de los usuarios. Para esto, se ha creado un servicio que envíe peticiones a nuestro servidor de manera que notifique estos cambios constamente.

En este servicio también se incluirán comprobaciones acerca de las Geofences. Los futuros usuarios podrán configurar tanto zonas seguras, como zonas peligrosas, permitiendo establecer un radio de acción para generar posibles avisos. Aprovechando estas actualizaciones constantes, también se verificará que el usuario este dentro de sus zonas seguras configuradas, de la misma manera, que no entre en ninguna zona "peligrosa".

En etapas iniciales, aún no hemos conseguido establecer una comunicación correcta con el servidor, por lo que actualmente, la única función del servicio, es iniciarse una vez se realice un login correcto, y registrar la posición del usuario cada unos pocos _ms_.

El desarrollo actual del servicio se puede encontrar 
[aquí](https://github.com/TeamSecurityFirst/GeoGuardian/blob/client-maps/client/app/src/main/java/com/securityfirst/geoguardian/services/GeoLocationService.java) 

El acceso a este servicio se produce en el fragmento correspondiente al mapa(donde se indicará la localización actual del usuario) de tal manerá que implantaremos el método OnServiceConnected para corroborar que esta conexión se ha realizado con éxito.

```java
   private ServiceConnection mConnection = new ServiceConnection() {

        @Override
        public void onServiceConnected(ComponentName className, IBinder service) {
            Log.v("Check", "Service Connected");
            GeoLocationService.LocalBinder binder = (GeoLocationService.LocalBinder) service;
            geoLocationService = binder.getService();
            List<GeofenceGuardian> myGeofenceGuardians = geoLocationService.getMyGeofences();
            printGeofences(myGeofenceGuardians);

            mBound = true;
        }

```
