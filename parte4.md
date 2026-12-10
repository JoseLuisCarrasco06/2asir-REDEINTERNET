# Práctica de Servidores Web - Parte 4: AWStats y Segundo Servidor Nginx

En esta última sección se ha implementado el análisis de estadísticas web mediante **AWStats** para el servidor Apache principal, y se ha desplegado un segundo servidor web (**Nginx**) configurado en el puerto **8080** bajo el dominio `servidor2.centro.intranet` con soporte para **PHP** y administración de bases de datos mediante **phpMyAdmin**

---

## 1. Instalación y Configuración de AWStats

### Instalación del paquete
Instalamos AWStats desde los repositorios oficiales:
```bash
sudo apt install awstats -y
```

<img width="1570" height="608" alt="image" src="https://github.com/user-attachments/assets/9cf792c3-06d3-4cf9-b23e-cf93df4f4ded" />


### Configuración del dominio (`centro.intranet`)
Duplicamos el archivo de configuración base asignándole el nombre de nuestro dominio principal:
```bash
sudo cp /etc/awstats/awstats.conf /etc/awstats/awstats.centro.intranet.conf
```

<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/796ab51a-a63f-4799-a254-3e360fbfe685" />


Editamos los parámetros principales en `/etc/awstats/awstats.centro.intranet.conf` para apuntar al registro de accesos de Apache y definir el dominio:
```text
LogFile="/var/log/apache2/centro_access.log"
SiteDomain="centro.intranet"
HostAliases="localhost 127.0.0.1 centro.intranet"
```

<img width="1600" height="633" alt="image" src="https://github.com/user-attachments/assets/2122ddcc-2050-4fe8-9b9b-819c60de653e" />


### Generación y actualización de estadísticas
Ejecutamos la actualización inicial de datos:
```bash
sudo awstats -update -config=centro.intranet
```
<img width="2035" height="480" alt="image" src="https://github.com/user-attachments/assets/0e74fd24-efa1-4c1d-af3f-39123341dd3b" />


---

## 2. Segundo Servidor Web: Nginx en el Puerto 8080

### Instalación de Nginx y PHP-FPM
Instalamos el servidor web Nginx junto con el gestor de procesos FastCGI para interpretar PHP:
```bash
sudo apt install nginx php-fpm -y
sudo systemctl enable nginx
sudo systemctl start nginx
```

<img width="2035" height="480" alt="image" src="https://github.com/user-attachments/assets/2057bfe6-fbe2-4cbf-be59-bf2147d377f2" />

<img width="1797" height="544" alt="image" src="https://github.com/user-attachments/assets/acc4d72a-6189-43e3-81f2-4c14e03a962a" />


## Importante
En caso de no funcionar, deberemos de comprobar si el puerto que usa ya esta ocupado (en este caso por apache2)

1.Comprobar qué proceso ocupa el puerto:Verifica qué programa está usando el puerto 80 ejecutando en tu terminal:
```Bashsudo ss -tulpn | grep :80```

2.Revisar la configuración por defecto de Nginx:A veces Nginx tiene activado un sitio por defecto (default) que intenta usar el puerto 80. Comprueba los archivos en los sitios habilitados de Nginx:
```ls -l /etc/nginx/sites-enabled/```

Si ves un enlace llamado default o default_server, desactívalo con:
```sudo rm /etc/nginx/sites-enabled/default```

3.Verificar el archivo de configuración de servidor2:Abre tu archivo de configuración de Nginx para asegurarte de que solo escucha en el puerto 8080 y no en el 80:
```sudo nano /etc/nginx/sites-available/servidor2```

Asegúrate de que la primera línea de bloque sea exactamente:
```
Nginxserver {
    listen 8080;
    server_name servidor2.centro.intranet;
    ...
}
```

### Resolución local (`/etc/hosts`)
Añadimos el nuevo subdominio `servidor2.centro.intranet` al archivo `/etc/hosts`:
```text
127.0.0.1   centro.intranet departamentos.centro.intranet servidor2.centro.intranet
```

<img width="1881" height="544" alt="image" src="https://github.com/user-attachments/assets/0a6f548d-199f-4ee2-86cf-abe15c3a1e03" />


### Configuración del Server Block (Virtual Host en Nginx)
Creamos el directorio raíz `/var/www/servidor2` y definimos el archivo de configuración `/etc/nginx/sites-available/servidor2` escuchando en el puerto **8080**:

<img width="1977" height="512" alt="image" src="https://github.com/user-attachments/assets/1ac1c446-ce99-4e08-a67b-dd71bc9184c0" />
d)

```nginx
server {
    listen 8080;
    server_name servidor2.centro.intranet;

    root /var/www/servidor2;
    index index.php index.html index.htm;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/var/run/php/php-fpm.sock;
    }
}
```

<img width="1728" height="544" alt="image" src="https://github.com/user-attachments/assets/17b1a985-b076-449c-9a18-2157cd7d2e0c" />


Activamos la configuración, comprobamos la sintaxis y reiniciamos el servicio:
```bash
sudo ln -s /etc/nginx/sites-available/servidor2 /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
```
<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/9659b37a-c959-431d-aa5b-755a2c1a9c92" />


---

## 3. Despliegue de PHP y phpMyAdmin

### Verificación de PHP
Creamos un archivo de prueba `info.php` para comprobar que Nginx procesa correctamente código PHP:
```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/servidor2/info.php
```

<img width="2928" height="155" alt="image" src="https://github.com/user-attachments/assets/08ab4bba-58e5-4f71-91be-be46d09068fe" />


<img width="1280" height="816" alt="image" src="https://github.com/user-attachments/assets/c0ede984-16f7-461d-818b-3fc6064ab47f" />

### Instalación de phpMyAdmin
Descargamos y desplegamos phpMyAdmin dentro del directorio raíz de Nginx para gestionar las bases de datos de MariaDB desde el navegador:
```bash
cd /tmp
wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz
tar -xzvf phpMyAdmin-latest-all-languages.tar.gz
sudo mv phpMyAdmin-*-all-languages /var/www/servidor2/phpmyadmin
```

<img width="1838" height="560" alt="image" src="https://github.com/user-attachments/assets/d1a8e8b6-26f7-4a8a-9fd2-d8d09a605301" />
<img width="1235" height="670" alt="image" src="https://github.com/user-attachments/assets/266dfea5-86d0-4afb-9024-c246cff22fb0" />
