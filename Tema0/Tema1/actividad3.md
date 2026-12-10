# Actividad 1: Análisis de directivas en Apache HTTP Server

Busca información sobre las siguientes directivas de Apache, el valor que toman por defecto y el lugar donde se encuentran definidas:

- **Directivas de identificación:** `ServerName`, `ServerAdmin`, `ServerTokens`
- **Directivas de localización de ficheros:** `DocumentRoot`, `ErrorLog`, `CustomLog`, `ServerRoot`
- **Directivas de control de la conexión:** `Timeout`, `KeepAlive`, `MaxKeepAliveRequests`, `KeepAliveTimeout`
- **Otras:** `LogLevel`, `LogFormat`

---

## Solución

### Directivas de identificación

- **`ServerName`**
  - **Descripción:** Define el nombre de host y el puerto que el servidor utiliza para identificarse a sí mismo.
  - **Ubicación:** `sites-enabled/000-default.conf` (dentro del bloque `VirtualHost`, o en `apache2.conf` si se aplica de forma global).
  - **Valor por defecto:** Suele aparecer comentado o sin especificar; en ejemplos de configuración figura habitualmente como `www.example.com` (o el nombre de host del sistema).

- **`ServerAdmin`**
  - **Descripción:** Especifica la dirección de correo electrónico del responsable o administrador del servidor, mostrada en páginas de error generadas por Apache.
  - **Ubicación:** `sites-enabled/000-default.conf`
  - **Valor por defecto:** `webmaster@localhost`

- **`ServerTokens`**
  - **Descripción:** Controla qué nivel de información sobre el servidor y el sistema operativo se envía en la cabecera HTTP `Server`.
  - **Ubicación:** `apache2.conf` (o en `conf-available/security.conf` / `security.conf` según la distribución)
  - **Valor por defecto:** `Full` (en algunas distribuciones o configuraciones endurecidas puede venir ajustado a `OS` o `Minimal`)

### Directivas de localización de ficheros

- **`DocumentRoot`**
  - **Descripción:** Fija la carpeta base desde la cual Apache sirve los archivos públicos del sitio web.
  - **Ubicación:** `sites-enabled/000-default.conf`
  - **Valor por defecto:** `/var/www/html`

- **`ErrorLog`**
  - **Descripción:** Indica la ruta del archivo donde se guardan los fallos y eventos de diagnóstico del servidor.
  - **Ubicación:** `sites-enabled/000-default.conf` (y en `apache2.conf` a nivel general)
  - **Valor por defecto:** `${APACHE_LOG_DIR}/error.log` *(Nota: la variable `APACHE_LOG_DIR` se define en `/etc/apache2/envvars`, por ejemplo como `export APACHE_LOG_DIR=/var/log/apache2`)*

- **`CustomLog`**
  - **Descripción:** Determina el fichero donde se registran las peticiones recibidas y el formato aplicado a cada línea.
  - **Ubicación:** `sites-enabled/000-default.conf`
  - **Valor por defecto:** `${APACHE_LOG_DIR}/access.log combined`

- **`ServerRoot`**
  - **Descripción:** Establece el directorio raíz donde residen los archivos de configuración, módulos y estructura base del servidor.
  - **Ubicación:** `apache2.conf`
  - **Valor por defecto:** `/etc/apache2`

### Directivas de control de la conexión

- **`Timeout`**
  - **Descripción:** Marca el tiempo máximo (en segundos) que Apache espera en determinadas operaciones de red antes de dar por vencida una petición.
  - **Ubicación:** `apache2.conf`
  - **Valor por defecto:** `60` (en versiones muy antiguas era `300`)

- **`KeepAlive`**
  - **Descripción:** Activa o desactiva la reutilización de una misma conexión TCP para atender varias peticiones consecutivas del cliente.
  - **Ubicación:** `apache2.conf`
  - **Valor por defecto:** `On`

- **`MaxKeepAliveRequests`**
  - **Descripción:** Fija el tope de peticiones HTTP que pueden cursarse dentro de una única conexión persistente (`0` implica sin límite).
  - **Ubicación:** `apache2.conf`
  - **Valor por defecto:** `100`

- **`KeepAliveTimeout`**
  - **Descripción:** Define cuántos segundos aguarda el servidor una nueva petición en una conexión ya abierta antes de cerrarla.
  - **Ubicación:** `apache2.conf`
  - **Valor por defecto:** `5`

### Otras directivas

- **`LogLevel`**
  - **Descripción:** Regula la gravedad mínima de los mensajes que se escriben en el registro de errores (`emerg`, `alert`, `crit`, `error`, `warn`, `notice`, `info`, `debug`, etc.).
  - **Ubicación:** `apache2.conf`
  - **Valor por defecto:** `warn`

- **`LogFormat`**
  - **Descripción:** Crea plantillas de registro con un nombre o alias para poder reutilizarlas después en directivas como `CustomLog`.
  - **Ubicación:** `apache2.conf`
  - **Formatos habituales por defecto:**

```apache
LogFormat "%v:%p %h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" vhost_combined
LogFormat "%h %l %u %t \"%r\" %>s %O \"%{Referer}i\" \"%{User-Agent}i\"" combined
LogFormat "%h %l %u %t \"%r\" %>s %O" common
LogFormat "%{Referer}i -> %U" referer
LogFormat "%{User-agent}i" agent
```
