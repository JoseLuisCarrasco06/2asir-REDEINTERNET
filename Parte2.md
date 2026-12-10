# Práctica de Servidores Web - Parte 2: Módulos PHP, MySQL y WordPress

En esta sección se han instalado los componentes necesarios para habilitar el soporte de PHP, la base de datos MariaDB y el despliegue del gestor de contenidos WordPress en el dominio `centro.intranet`.

## 1. Instalación de PHP y Extensiones Requeridas
Instalamos PHP junto con los módulos de integración con Apache y MySQL:
```bash
sudo apt install php libapache2-mod-php php-mysql php-cli php-common php-mbstring php-xml php-curl -y
```
<img width="1687" height="608" alt="image" src="https://github.com/user-attachments/assets/1699b707-184e-4e04-91d8-7ea6d3cd3997" />


## 2. Instalación y Configuración de MariaDB
Instalamos el servidor de bases de datos y lo configuramos para que arranque automáticamente:
```bash
sudo apt install mariadb-server mariadb-client -y
sudo systemctl start mariadb
sudo systemctl enable mariadb
```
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


## 3. Despliegue de WordPress
Descargamos el paquete oficial de WordPress, lo descomprimimos y lo movemos al directorio raíz del Virtual Host (`/var/www/centro`):
```bash
cd /tmp
wget https://wordpress.org/latest.tar.gz
tar -xzvf latest.tar.gz
sudo cp -r wordpress/* /var/www/centro/
```

Asignamos los permisos correctos al usuario del servidor web (`www-data`):
```bash
sudo chown -R www-data:www-data /var/www/centro
sudo chmod -R 755 /var/www/centro
```
<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/47f673c0-8ae2-4d51-8a1f-b7ca76c31f53" />

<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/1efa6e92-19e8-4ae5-ab87-a223b2bfc097" />

## 4. Configuración de Conexión (`wp-config.php`)
Copiamos el archivo de configuración de ejemplo y establecemos los parámetros de conexión con MariaDB:
```php
define( 'DB_NAME', 'wordpress_db' );
define( 'DB_USER', 'wordpress_user' );
define( 'DB_PASSWORD', 'tu_contraseña' );
define( 'DB_HOST', 'localhost' );
```
<img width="1632" height="638" alt="image" src="https://github.com/user-attachments/assets/a076f5c0-e876-4563-9d0f-77f4479d5aeb" />
