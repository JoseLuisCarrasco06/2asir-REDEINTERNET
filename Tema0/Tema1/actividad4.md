# Actividad 2: Directivas de contexto y bloques en Apache HTTP Server

Investiga la utilidad de las siguientes directivas y contenedores de configuración de Apache, y añade un ejemplo práctico de uso para cada uno.

---

## Solución

### Contenedor `IfModule` (`<IfModule>`)
Agrupa un bloque de directivas que solo se aplicará si el módulo indicado está cargado y disponible en el servidor.

- **Referencia:** [Documentación oficial de Apache - IfModule](https://httpd.apache.org/docs/2.4/mod/core.html#ifmodule)

```apache
# Ejemplo en /etc/apache2/ports.conf
<IfModule ssl_module>
    Listen 443
</IfModule>
```

---

### Directiva `LoadModule`
Incorpora y habilita un módulo dinámico en tiempo de ejecución dentro del servidor Apache.

- **Referencia:** [Documentación oficial de Apache - LoadModule](https://httpd.apache.org/docs/2.4/mod/mod_so.html#loadmodule)

```apache
# Ejemplo en /etc/apache2/mods-enabled/alias.load
LoadModule alias_module /usr/lib/apache2/modules/mod_alias.so
```

---

### Directiva `Include`
Importa el contenido de otro archivo o conjunto de archivos de configuración dentro del punto en el que se invoca.

- **Referencia:** [Documentación oficial de Apache - Include](https://httpd.apache.org/docs/2.4/mod/core.html#include)

```apache
# Ejemplo en /etc/apache2/apache2.conf
Include ports.conf
```

---

### Contenedor `Directory` (`<Directory>`)
Limita la aplicación de un conjunto de directivas a una ruta del sistema de archivos y a todos sus subdirectorios.

- **Referencia:** [Documentación oficial de Apache - Directory](https://httpd.apache.org/docs/2.4/mod/core.html#directory)

```apache
# Ejemplo en /etc/apache2/apache2.conf
<Directory/>
    Options FollowSymLinks
    AllowOverride None
    Require all denied
</Directory>
```

---

### Contenedor `Files` (`<Files>`)
Aplica las directivas contenidas únicamente a uno o varios archivos concretos que coincidan con el nombre o patrón indicado.

- **Referencia:** [Documentación oficial de Apache - Files](https://httpd.apache.org/docs/2.4/mod/core.html#files)

```apache
# Ejemplo en /etc/apache2/apache2.conf
<FilesMatch "^\.ht">
    Require all denied
</FilesMatch>
```

---

### Contenedor `Location` (`<Location>`)
Restringe un grupo de directivas a peticiones que correspondan con una ruta URL determinada, independientemente de su correspondencia directa con el sistema de ficheros.

- **Referencia:** [Documentación oficial de Apache - Location](https://httpd.apache.org/docs/2.4/mod/core.html#location)

```apache
# Ejemplo en /etc/apache2/mods-enabled/status.conf
<Location /server-status>
    SetHandler server-status
    Require local
    # Require ip 192.0.2.0/24
</Location>
```

---

### Contenedor `VirtualHost` (`<VirtualHost>`)
Define parámetros específicos para un servidor virtual (por IP, puerto o nombre de dominio), permitiendo alojar distintos sitios en una misma instancia de Apache.

- **Referencia:** [Documentación oficial de Apache - VirtualHost](https://httpd.apache.org/docs/2.4/mod/core.html#virtualhost)

```apache
# Ejemplo en /etc/apache2/sites-enabled/000-default.conf
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html
</VirtualHost>
```

---

### ¿Qué son los archivos `.htaccess`?
Son ficheros de configuración distribuidos que se colocan dentro de un directorio para modificar el comportamiento de Apache en ese nivel y en los subdirectorios inferiores sin tener que editar los archivos principales del servidor (siempre que `AllowOverride` lo permita).

- **Referencia:** [Guía oficial de Apache sobre archivos .htaccess](https://httpd.apache.org/docs/2.4/howto/htaccess.html)
