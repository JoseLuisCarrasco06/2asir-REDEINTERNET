# 2asir-REDEINTERNET

# act 1:
1. Instalación de Apache y configuración del Firewall
Actualiza la lista de paquetes e instala Apache:

Bash
sudo apt update
sudo apt install apache2
Permite el tráfico web en el cortafuegos UFW (si lo tienes activo):

Bash
sudo ufw allow in "Apache Full"
Verificación: Abre un navegador y entra en http://tu_ip_servidor (o http://localhost si estás en la misma máquina). Debe aparecer la página predeterminada de Apache2 Ubuntu.

2. Instalación de MySQL
Instala el servidor de bases de datos MySQL:

Bash
sudo apt install mysql-server
Ejecuta el asistente de seguridad para asegurar la instalación:

Bash
sudo mysql_secure_installation
(Sigue las indicaciones: configura el plugin de validación de contraseñas si lo deseas, establece contraseña de root si lo pide, elimina usuarios anónimos, deshabilita el login remoto de root y borra la base de datos de prueba).

Verificación: Accede a la consola de MySQL con sudo mysql y escribe exit para salir.

3. Instalación de PHP
Instala PHP junto con el módulo de Apache y el conector para MySQL:

Bash
sudo apt install php libapache2-mod-php php-mysql
Verificación: Ejecuta php -v en la terminal; debe mostrarte la versión de PHP instalada.

4. Creación del Virtual Host (your_domain)
Crea el directorio para el nuevo sitio web (sustituye your_domain por el nombre que elijas, por ejemplo practica.local):

Bash
sudo mkdir /var/www/your_domain
sudo chown -R $USER:$USER /var/www/your_domain
Crea el archivo de configuración del Virtual Host:

Bash
sudo nano /etc/apache2/sites-available/your_domain.conf
Añade el siguiente contenido dentro del archivo, guarda (Ctrl + O, Enter) y cierra (Ctrl + X):

Apache
<VirtualHost *:80>
    ServerName your_domain
    ServerAlias www.your_domain
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/your_domain
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
Activa el nuevo sitio, desactiva el sitio por defecto, comprueba la sintaxis y recarga Apache:

Bash
sudo a2ensite your_domain
sudo a2dissite 000-default
sudo apache2ctl configtest
sudo systemctl reload apache2
Nota local: Si pruebas desde el mismo equipo sin un dominio real, añade la línea 127.0.0.1 your_domain al final de /etc/hosts (sudo nano /etc/hosts).

5. Probar el procesamiento de páginas PHP
Crea un archivo info.php dentro de tu nuevo directorio web:

Bash
nano /var/www/your_domain/info.php
Escribe lo siguiente y guarda:

PHP
<?php
phpinfo();
?>
Verificación: Entra en http://your_domain/info.php (o http://localhost/info.php) desde el navegador. Debe cargarse la tabla morada y gris con toda la información de configuración de PHP. (Por seguridad, bórralo al terminar las capturas con rm /var/www/your_domain/info.php).

6. Probar la conexión con la base de datos desde PHP
Entra en MySQL para crear una base de datos y un usuario de prueba:

Bash
sudo mysql
Ejecuta estas sentencias SQL dentro de MySQL:

SQL
CREATE DATABASE ejemplo_db;
CREATE USER 'usuario_ejemplo'@'localhost' IDENTIFIED BY 'Password123!';
GRANT ALL ON ejemplo_db.* TO 'usuario_ejemplo'@'localhost';
FLUSH PRIVILEGES;
EXIT;
Crea una tabla e inserta un dato de prueba iniciando sesión con el nuevo usuario:

Bash
mysql -u usuario_ejemplo -p
(Introduce Password123! y ejecuta):

SQL
USE ejemplo_db;
CREATE TABLE tareas (id INT AUTO_INCREMENT PRIMARY KEY, contenido VARCHAR(255));
INSERT INTO tareas (contenido) VALUES ('Conexión PHP y MySQL exitosa');
EXIT;
Ahora crea el archivo PHP que leerá esos datos:

Bash
nano /var/www/your_domain/lista_tareas.php
Pega el siguiente código y guarda:

PHP
<?php
$user = "usuario_ejemplo";
$password = "Password123!";
$database = "ejemplo_db";
$table = "tareas";

try {
    $db = new PDO("mysql:host=localhost;dbname=$database", $user, $password);
    echo "<h2>Tareas</h2><ol>";
    foreach($db->query("SELECT contenido FROM $table") as $row) {
        echo "<li>" . $row['contenido'] . "</li>";
    }
    echo "</ol>";
} catch (PDOException $e) {
    print "Error!: " . $e->getMessage() . "<br/>";
    die();
}
?>
Verificación: Abre http://your_domain/lista_tareas.php en el navegador. Debe aparecer el encabezado Tareas con el punto 1. Conexión PHP y MySQL exitosa.

7. Pasos finales requeridos en la actividad
Nota sobre una errata en tu enunciado: En el punto 2 de la imagen pone sudo a2ensite your_domain para deshabilitar el Virtual Host, pero el comando correcto para deshabilitar es a2dissite (con dis de disable).

Ejecuta estos comandos para dejar el servidor como pide el ejercicio:

Habilitar nuevamente el Virtual Host por defecto:

Bash
sudo a2ensite 000-default
Deshabilitar el Virtual Host your_domain:

Bash
sudo a2dissite your_domain
Comprobar sintaxis y reiniciar/recargar Apache:

Bash
sudo apache2ctl configtest
sudo systemctl reload apache2
