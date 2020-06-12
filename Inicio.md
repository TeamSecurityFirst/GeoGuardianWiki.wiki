## Integrantes
**SecurityFirst**, el equipo encargado del desarrollo de la aplicación está formado por los siguientes integrantes:

* Ares Montes Rey -> CEO
   * Administración de la infraestructura e instalación y mantenimiento de los servicios de rutas de OSRM. Creación de la base de datos cliente y soporte en tareas puntuales. 
* Moisés Romero García -> CTO
   * Gestión de la infraestructura, empaquetado y gestión de geofences. Creación de los endpoints para la autenticación de los usuarios, creación de los endpoints para gestión de geofences y gestión de rutas.
* Jacobo Fiano Salinas -> Backend
   * Activación y envío de las notificaciones. Creación de los endpoints de añadir/consultar/eliminar seguidores y seguidos; posiciones y geobreaks.  
* Luis Fernando Cruz Ramos -> UX
   * Gestión del aspecto general de la aplicación. Soporte en tareas de geolocalización y geofencing.
* Anxo Pérez Vila -> Geolocalización
    * Tareas de geolocalización y geofencing. Gestión y creación de las rutas desde el lado cliente. Sensórica de iluminación y Broadcast de las notificaciones SMS.
* Jorge Viteri Letamendía -> Tareas asíncronas y actualización de las posiciones.
    * Las comunicaciones necesarias para la mantener las posiciones de los usuarios y las listas de estos actualizadas, requiriendo el empleo de tareas asíncronas.

## Descripción
Geoguardian es una aplicación destinada a vigilar los desplazamientos de sus usuarios, de forma que en caso de que ocurra algún suceso inesperado durante el mismo, envíe una notificación de advertencia a una persona o grupo de personas de confianza.

La aplicación permite la creación de rutas para que el usuario llegue a su destino y permite definir zonas de seguridad y de peligro por las que el usuario puede transitar sin riesgo. En caso de que el usuario no llegue a su destino o se retrase, se enviarán notificaciones a las lista de actuación especificadas.

GeoGuardian está especialmente pensada para niños que se desplacen sen supervisión física, personas con demencia o discapacidad, caminantes, transportistas de mercancías valiosas o personas que quieran sentirse más seguras al recorrer zonas o caminos de los que desconfían.
