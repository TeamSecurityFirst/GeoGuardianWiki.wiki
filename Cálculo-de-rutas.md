En un principio, ibamos a delegar la funcionalidad del cálculo de tiempo y distancia de nuestras rutas a los servicios de Google Maps. Sin embargo, viendo que el servicio se había vuelvo de pago, tuvimos que barajar otras opciones.

En un primer momento pensamos en calcular la distancia euclídea entre los puntos que indicase el usuario (su ubicación actual y el punto de destino). Este método no era nada eficaz, sobre todo en ciudades, ya que la línea recta casi nunca es una opción para el desplazamiento.

Al final nos decidimos por emplear [OSRM](https://github.com/Project-OSRM/osrm-backend) (Open Source Routing Machine) para el cálculo de las mismas. La hemos considerado la implementación más estable dentro que estaba a nuestro alcance.  

