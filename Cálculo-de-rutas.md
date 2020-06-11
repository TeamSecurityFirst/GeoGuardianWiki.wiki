En un principio, ibamos a delegar la funcionalidad del cálculo de tiempo y distancia de nuestras rutas a los servicios de Google Maps. Sin embargo, viendo que el servicio se había vuelvo de pago, tuvimos que barajar otras opciones.

En un primer momento pensamos en calcular la distancia euclídea entre los puntos que indicase el usuario (su ubicación actual y el punto de destino). Este método no era nada eficaz, sobre todo en ciudades, ya que la línea recta casi nunca es una opción para el desplazamiento.

Al final nos decidimos por emplear [OSRM](https://github.com/Project-OSRM/osrm-backend) (Open Source Routing Machine) para el cálculo de las mismas. La hemos considerado la implementación más estable dentro que estaba a nuestro alcance.

Con el procedimiento aquí descrito se pueden arrancar una o varias instancias de Open Street Routing Machine para realizar cálculos sobre rutas del mundo real.

El procedimiento requiere de una máquina **Linux** con **docker** instalado. Además, es necesario tener instalado **docker-compose** o, en su defecto, **portainer**, como microservicio ejecutándose en un contenedor.

El archivo *process.sh* tiene las instrucciones a seguir para crear y preparar los archivos de mapa necesarios. En este caso, crea 3 perfiles (andando, bici y coche) para el mapa de España.
**Atención**: Ejecutar process.sh es lento y consume una alta cantidad de recursos de RAM y CPU. Se recomiendan mínimo 4 cores y 24 GB de RAM.

Una vez ejecutado *process.sh*, el *docker-compose.yml* indica cómo crear el stack de contenedores. Este docker-compose está en versión 2, por lo que es compatible de forma nativa con el administrador de stacks de portainer.

Ejecutados estos pasos, la máquina estaría ejecutando 3 servicios en los puertos 5000, 5001 y 5002 para cada uno de los endpoints: andando, coche y bici, respectivamente. El argumento **--mmap** hace que estos endpoints sean más lentos a cambio de no consumir prácticamente nada de RAM, al contrario que el funcionamento normal e instantáneo pero con un coste de RAM de entre 16-32 GB.

Finalmente, se podría publicar un endpoint unificando haciendo uso de un proxy inverso como Nginx usando la siguiente configuración de refenrecia:

```
server {
 listen 443 ssl http2;
 include ssl.conf;
 server_name osrm.example.com;

 location ~ ^/[a-z]+/v1/walk   { proxy_pass http://localhost:5000; proxy_set_header Host $http_host;}
 location ~ ^/[a-z]+/v1/car   { proxy_pass http://localhost:5001; proxy_set_header Host $http_host;}
 location ~ ^/[a-z]+/v1/bike   { proxy_pass http://localhost:5002; proxy_set_header Host $http_host;}

}
```  

