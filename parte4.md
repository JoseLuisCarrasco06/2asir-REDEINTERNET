# Práctica de Servidores Web - Parte 4: AWStats y Segundo Servidor Nginx

En este bloque final se ha incorporado el análisis de tráfico web con AWStats para el servidor Apache principal y se ha levantado una segunda instancia web con Nginx en el puerto 8080 bajo servidor2.centro.intranet, con soporte PHP y phpMyAdmin para administrar las bases de datos.

## 1. Puesta a punto de AWStats
Instalación del paquete
Descargamos e instalamos AWStats desde los repositorios oficiales del sistema:

Bash
sudo apt install awstats -y

<img width="1570" height="608" alt="image" src="https://github.com/user-attachments/assets/9cf792c3-06d3-4cf9-b23e-cf93df4f4ded" />


### Ajuste para el dominio (centro.intranet)
Copiamos la plantilla base de configuración dándole el nombre correspondiente al sitio principal:

<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/796ab51a-a63f-4799-a254-3e360fbfe685" />


Modificamos los ajustes clave en /etc/awstats/awstats.centro.intranet.conf para indicar la ruta del log de Apache y el nombre del dominio:

Ini, TOML
LogFile="/var/log/apache2/centro_access.log"
SiteDomain="centro.intranet"
HostAliases="localhost 127.0.0.1 centro.intranet"

<img width="1600" height="633" alt="image" src="https://github.com/user-attachments/assets/2122ddcc-2050-4fe8-9b9b-819c60de653e" />


### Generación y actualización de estadísticas
Ejecutamos la actualización inicial de datos:
```bash
sudo awstats -update -config=centro.intranet
```
<img width="2035" height="480" alt="image" src="https://github.com/user-attachments/assets/0e74fd24-efa1-4c1d-af3f-39123341dd3b" />


---

## 2. Segundo servidor web: Nginx en el puerto 8080
Instalación de Nginx y PHP-FPM
Instalamos Nginx junto con PHP-FPM para delegar el procesamiento de scripts PHP mediante FastCGI:

Bash
sudo apt install nginx php-fpm -y
sudo systemctl enable nginx
sudo systemctl start nginx

<img width="2035" height="480" alt="image" src="https://github.com/user-attachments/assets/2057bfe6-fbe2-4cbf-be59-bf2147d377f2" />

<img width="1797" height="544" alt="image" src="https://github.com/user-attachments/assets/acc4d72a-6189-43e3-81f2-4c14e03a962a" />


Nota importante: Si el servicio falla o no responde, revisa posibles conflictos de puertos (por ejemplo, con apache2):

1.Comprobar procesos en el puerto 80: Averigua qué servicio está escuchando en el puerto 80 desde la terminal:

Bash
sudo ss -tulpn | grep :80
2.Revisar sitios activos en Nginx: Comprueba si sigue habilitada la configuración por defecto que intenta tomar el puerto 80:

Bash
ls -l /etc/nginx/sites-enabled/
3.Si aparece un enlace llamado default o default_server, elimínalo con:

Bash
sudo rm /etc/nginx/sites-enabled/default
Comprobar el archivo de servidor2: Abre /etc/nginx/sites-available/servidor2 para confirmar que solo escucha en el 8080 y no en el 80:

Bash
sudo nano /etc/nginx/sites-available/servidor2
Verifica que el bloque comience exactamente así:

Nginx
server {
    listen 8080;
    server_name servidor2.centro.intranet;
    ...
}
### Resolución local (/etc/hosts)
Agregamos el nuevo dominio servidor2.centro.intranet apuntando a 127.0.0.1 en /etc/hosts:

Plaintext
127.0.0.1   centro.intranet departamentos.centro.intranet servidor2.centro.intranet

<img width="1881" height="544" alt="image" src="https://github.com/user-attachments/assets/0a6f548d-199f-4ee2-86cf-abe15c3a1e03" />


### Configuración del Server Block en Nginx
Preparamos la carpeta /var/www/servidor2 y creamos /etc/nginx/sites-available/servidor2 escuchando en el puerto 8080:

Nginx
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
<img width="1977" height="512" alt="image" src="https://github.com/user-attachments/assets/1ac1c446-ce99-4e08-a67b-dd71bc9184c0" />
d)



<img width="1728" height="544" alt="image" src="https://github.com/user-attachments/assets/17b1a985-b076-449c-9a18-2157cd7d2e0c" />


Activamos la configuración, comprobamos la sintaxis y reiniciamos el servicio:
Bash
sudo ln -s /etc/nginx/sites-available/servidor2 /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl restart nginx
<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/9659b37a-c959-431d-aa5b-755a2c1a9c92" />


---

## Soporte PHP y despliegue de phpMyAdmin
Prueba de funcionamiento de PHP
Creamos un info.php de prueba para confirmar que Nginx envía correctamente los archivos PHP a PHP-FPM:

Bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/servidor2/info.php

<img width="2928" height="155" alt="image" src="https://github.com/user-attachments/assets/08ab4bba-58e5-4f71-91be-be46d09068fe" />


<img width="1280" height="816" alt="image" src="https://github.com/user-attachments/assets/c0ede984-16f7-461d-818b-3fc6064ab47f" />

### Instalación de phpMyAdmin
Obtenemos el paquete oficial de phpMyAdmin y lo ubicamos dentro del directorio raíz de Nginx para administrar MariaDB desde el navegador:

Bash
cd /tmp
wget https://www.phpmyadmin.net/downloads/phpMyAdmin-latest-all-languages.tar.gz
tar -xzvf phpMyAdmin-latest-all-languages.tar.gz
sudo mv phpMyAdmin-*-all-languages /var/www/servidor2/phpmyadmin

<img width="1838" height="560" alt="image" src="https://github.com/user-attachments/assets/d1a8e8b6-26f7-4a8a-9fd2-d8d09a605301" />
<img width="1235" height="670" alt="image" src="https://github.com/user-attachments/assets/266dfea5-86d0-4afb-9024-c246cff22fb0" />
