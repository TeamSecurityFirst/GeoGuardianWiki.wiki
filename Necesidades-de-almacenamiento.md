# Base de datos Room
GeoGuardian implementa una base de datos Room para almacenar de forma permanente una serie de datos de configuración.
Actualmente se almacena en una tabla config, información referente a la aceptación del EULA y el auth_token utilizado para autenticar al usuario contra el servidor web.

Entidad de la tabla config:
```@Entity
public class ConfigDatabase implements Serializable {

    @PrimaryKey(autoGenerate = true)
    private int id;

    @ColumnInfo(name = "eula")
    private boolean eula;

    @ColumnInfo(name = "auth_token")
    private String auth_token;

    public String getAuth_token() {
        return auth_token;
    }

    public void setAuth_token(String auth_token) {
        this.auth_token = auth_token;
    }

    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public boolean isEula() {
        return eula;
    }

    public void setEula(boolean eula) {
        this.eula = eula;
    }

}```

# Base de datos en línea

Se ha desplegado un entorno de pre-producción en [https://geoguardian.live](https://geoguardian.live) con su respectiva api en [/api](https://geoguardian.live/api/example/). Desde el cliente Android, se lanzan diferentes peticiones al mismo tal y como se define en el documento de [Endpoints del servidor](https://github.com/TeamSecurityFirst/GeoGuardianWiki/wiki/Endpoints-del-servidor), convirtiéndolo, por tanto, en un lugar de almacenamiento en la nube.