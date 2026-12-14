# Práctica de Servidores Web - Parte 2: Módulos PHP, MySQL y WordPress

En esta sección se han instalado los componentes necesarios para habilitar el soporte de PHP, la base de datos MariaDB y el despliegue del gestor de contenidos WordPress en el dominio `centro.intranet`.

## 1. Despliegue de PHP y sus módulos
Añadimos el intérprete de PHP junto con las extensiones necesarias para su comunicación con Apache y el motor de bases de datos:

Bash
sudo apt install php libapache2-mod-php php-mysql php-cli php-common php-mbstring php-xml php
<img width="1687" height="608" alt="image" src="https://github.com/user-attachments/assets/1699b707-184e-4e04-91d8-7ea6d3cd3997" />


## 2. Preparación y ajuste de MariaDB
Instalamos el sistema gestor de bases de datos, iniciamos su demonio y lo habilitamos en el arranque del sistema:
<img width="2095" height="480" alt="image" src="https://github.com/user-attachments/assets/f5dbdaba-f8cd-479c-9323-e8c19c4c8679" />

<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/17ca0819-4707-49c4-9cdf-0ddf487b9887" />



Creamos la base de datos dedicada a WordPress y un usuario con privilegios exclusivos:
```sql
CREATE DATABASE wordpress_db;
CREATE USER 'wordpress_user'@'localhost' IDENTIFIED BY 'tu_contraseña';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wordpress_user'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
<img width="1460" height="672" alt="image" src="https://github.com/user-attachments/assets/b04fe572-fbbe-4a95-b818-71cd6e1a12be" />


3. Instalación de los archivos de WordPress
Obtenemos la última versión desde el repositorio oficial, extraemos su contenido y lo trasladamos a la carpeta raíz asignada al sitio (/var/www/centro):
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
sudo cp -r wordpress/* /var/www/centro/

<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/47f673c0-8ae2-4d51-8a1f-b7ca76c31f53" />

<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/1efa6e92-19e8-4ae5-ab87-a223b2bfc097" />

##4. Enlace con la base de datos (wp-config.php)
Duplicamos la plantilla de configuración por defecto y definimos las credenciales de acceso hacia MariaDB:

PHP
define( 'DB_NAME', 'wordpress_db' );
define( 'DB_USER', 'wordpress_user' );
define( 'DB_PASSWORD', 'tu_contraseña' );
define( 'DB_HOST', 'localhost' );
<img width="1632" height="638" alt="image" src="https://github.com/user-attachments/assets/a076f5c0-e876-4563-9d0f-77f4479d5aeb" />
