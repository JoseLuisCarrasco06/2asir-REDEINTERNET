# Actividad #1


Lee el siguiente artículo e instala Apache en Ubuntu:
https://www.digitalocean.com/community/tutorials/how-to-install-linux-apache-mysql-php-lamp-stack-on-ubuntu-20-04-es

## 1.Instalar Apache y actualizar el firewall

Para comenzar con la configuración del servidor web en mi máquina Ubuntu, en primer lugar procedo a actualizar la lista de paquetes del gestor `apt` e instalar el paquete correspondiente a Apache

### 1.1. Actualizar el índice de paquetes

Ejecuto el siguiente comando para asegurarme de obtener la información más reciente de los repositorios:

```sudo apt update```

### Capturas de pantalla
<img width="1403" height="334" alt="image" src="https://github.com/user-attachments/assets/f2fd9b0f-5a03-485a-92ce-f661ef1c75f5" />


```sudo apt install apache2```

### Capturas de pantalla
<img width="1207" height="684" alt="image" src="https://github.com/user-attachments/assets/bde5cc33-51f7-4048-96ff-b105fc70fb76" />



## 1.2 Configuración del firewall (UFW)

Una vez completada la instalación de Apache, procedo a ajustar la configuración del firewall (`ufw`) para permitir el tráfico web

### 1.2.1 Listar los perfiles de aplicaciones disponibles en UFW

Para verificar qué perfiles de aplicación reconoce el firewall, ejecuto el siguiente comando:

```sudo ufw app list```

### Capturas de pantalla
<img width="1366" height="383" alt="image" src="https://github.com/user-attachments/assets/7b04df36-4481-4342-9aff-a26c4392e214" />


### 1.2.2 Análisis de los perfiles de Apache
Analizo las opciones disponibles para seleccionar la más adecuada:

Apache: Abre únicamente el puerto 80 (tráfico web HTTP no cifrado)

Apache Full: Abre el puerto 80 (HTTP) y el puerto 443 (tráfico cifrado HTTPS con TLS/SSL)

Apache Secure: Abre únicamente el puerto 443 (HTTPS cifrado)

Dado que acabo de realizar la instalación base de Apache y aún no dispongo de un certificado TLS/SSL configurado, selecciono el perfil Apache para permitir el tráfico por el puerto 80


### 1.2.3 Permitir el tráfico en el puerto 80

Para habilitar únicamente el tráfico web no cifrado mediante el perfil **Apache**, ejecuto el siguiente comando:

```sudo ufw allow in "Apache```

### Capturas de pantalla
<img width="1424" height="191" alt="image" src="https://github.com/user-attachments/assets/43ce0cd2-6253-471b-8075-c471a20c0108" />


### 1.2.4 Comprobar el estado del firewall
A continuación, verifico que la regla se ha aplicado correctamente y que el tráfico para Apache está permitido:

```sudo ufw status```

### Capturas de pantalla
<img width="1318" height="187" alt="image" src="https://github.com/user-attachments/assets/23fa7f0e-d892-4559-9b03-d590c3d8e5a1" />


### 1.2.5 Verificación de funcionamiento en el navegador
Para comprobar que todo se ha configurado de manera correcta, me dirijo a un navegador web e introduzco la dirección IP pública de mi servidor:

http://TU_DIRECCION_IP

### Capturas de pantalla

<img width="993" height="639" alt="image" src="https://github.com/user-attachments/assets/45227b28-5125-40fb-b436-71c6a167325e" />


## 1.3 Identificar la IP pública del servidor y verificar Apache

Para acceder a la página web predeterminada de Apache desde un navegador, procedo a obtener la dirección IP pública de mi servidor

### 1.3.1. Obtener la IP mediante las herramientas del sistema (`iproute2`)

En primer lugar, consulto la dirección IP asignada a la interfaz de red ejecutan el siguiente comando:

```ip addr show eth0 | grep inet | awk '{ print $2; }' | sed 's/\/.*$//'```

<img width="1460" height="134" alt="image" src="https://github.com/user-attachments/assets/d579d736-2517-41ac-8cb1-e606f5364548" />


## 2. Instalar MySQL

Una vez configurado y verificado el servidor web Apache, procedo a instalar el sistema gestor de bases de datos **MySQL**, necesario para almacenar y administrar los datos del sitio web

### 2.1 Instalación del servidor MySQL

Para descargar e instalar el paquete `mysql-server`, ejecuto en la terminal el siguiente comando:

```sudo apt install mysql-server```

<img width="1377" height="721" alt="image" src="https://github.com/user-attachments/assets/354d2550-1306-4e83-a90a-29a5b0e73ba0" />



### 2.2 Ejecutar el script de seguridad (mysql_secure_installation)
Una vez completada la instalación, ejecuto la secuencia de comandos de seguridad interactiva que viene preinstalada con MySQL. Este paso es recomendable para eliminar ajustes predeterminados inseguros y restringir el acceso a la base de datos:

```sudo mysql_secure_installation```

<img width="1159" height="720" alt="image" src="https://github.com/user-attachments/assets/0ff62125-b749-465a-95af-5b5593d325ce" />



### 2.3 Configuración del plugin de validación de contraseñas (VALIDATE PASSWORD PLUGIN)
Al iniciar el script, la terminal me hace la primera pregunta sobre la activación del plugin de validación de contraseñas:

VALIDATE PASSWORD PLUGIN can be used to test passwords
and improve security. It checks the strength of password
and allows the users to set only those passwords which are
secure enough. Would you like to setup VALIDATE PASSWORD plugin?
Press y|Y for Yes, any other key for No:

<img width="805" height="542" alt="image" src="https://github.com/user-attachments/assets/a0e9e528-86e2-4b3f-81b2-b520daed71bf" />

Cuando termine, compruebe si puede iniciar sesión en la consola de MySQL al escribir lo siguiente:

```sudo mysql```

<img width="1418" height="548" alt="image" src="https://github.com/user-attachments/assets/9cb17c79-10fd-4340-aaa7-ace77c926a15" />



# 3. Instalación de PHP

Ya contamos con Apache para la interfaz visual y MySQL para la gestión de la información. Ahora incorporamos PHP, encargado de ejecutar el código para generar páginas dinámicas

Para lograrlo, instalamos el paquete principal junto con dos complementos indispensables: `libapache2-mod-php` (para que Apache interprete archivos PHP) y `php-mysql` (para conectar PHP con la base de datos)

Ejecutamos el siguiente comando en la terminal:

\`\`\`bash
sudo apt install php libapache2-mod-php php-mysql
\`\`\`


<img width="1204" height="676" alt="image" src="https://github.com/user-attachments/assets/00d8e87a-0b75-4bde-882a-7f23e27d5a2d" />


## 3.1 Comprobación de la Instalación de PHP

Una vez finalizada la instalación, podemos verificar que todo funcione correctamente y comprobar la versión instalada ejecutando el siguiente comando en la terminal:

\`\`\`bash
php -v
\`\`\`


<img width="2320" height="463" alt="image" src="https://github.com/user-attachments/assets/b035ed6b-e39f-4577-a34a-ec646491471c" />



# 4. Creación de un Host Virtual para el Sitio Web

Apache permite utilizar hosts virtuales para gestionar múltiples dominios desde un mismo servidor. En esta guía emplearemos `JMBQ` como ejemplo (debes cambiarlo por tu dominio real).

Ubuntu 20.04 incluye un sitio web predeterminado en `/var/www/html`. Para evitar modificarlo y facilitar la administración de varios sitios, crearemos una nueva estructura de carpetas dentro de `/var/www` para nuestro dominio, manteniendo la carpeta predeterminada solo como respaldo.

Creamos la carpeta correspondiente para el dominio utilizando el siguiente comando:

\`\`\`bash
sudo mkdir /var/www/JMBQ
\`\`\`


<img width="2912" height="244" alt="image" src="https://github.com/user-attachments/assets/7648b228-91a3-4879-b83d-f58a5733fc21" />


Luego, asignamos la propiedad del directorio a nuestro usuario actual mediante la variable de entorno `$USER`:

\`\`\`bash
sudo chown -R $USER:$USER /var/www/JMBQ
\`\`\`


<img width="2928" height="272" alt="image" src="https://github.com/user-attachments/assets/47077524-09e5-4d7a-8d9a-639dca5b8102" />


Abrimos un nuevo archivo de configuración dentro del directorio `sites-available` de Apache utilizando el editor `nano`:

\`\`\`bash
sudo nano /etc/apache2/sites-available/joseluis.conf
\`\`\`


<img width="1368" height="768" alt="image" src="https://github.com/user-attachments/assets/eb8c1054-546f-4515-8b95-2dbb8f778fa9" />


Esto abrirá un archivo en blanco donde pegaremos la siguiente estructura de configuración básica:



Con esta configuración le indicamos a Apache que sirva el sitio desde la ruta `/var/www/JMBQ`. Si deseas realizar pruebas sin un dominio configurado, puedes comentar las líneas `ServerName` y `ServerAlias` agregando un símbolo `#` al inicio.

A continuación, habilitamos el nuevo host virtual con el comando `a2ensite`:

\`\`\`bash
sudo a2ensite
\`\`\`



Si no empleas un nombre de dominio personalizado, es obligatorio desactivar el sitio predeterminado de Apache para evitar que sobrescriba nuestra configuración. Para ello, ejecutamos:

\`\`\`bash
sudo a2dissite 000-default
\`\`\`



Verificar y Aplicar la Configuración
Antes de reiniciar el servidor, es fundamental comprobar que la configuración de Apache no tenga errores de sintaxis:

\`\`\`bash
sudo apache2ctl configtest
\`\`\`



Si todo es correcto, recarga el servicio de Apache para aplicar los cambios:

\`\`\`bash
sudo systemctl reload apache2
\`\`\`



Crear la Página de Prueba
El sitio web ya está activo, pero el directorio raíz (\`/var/www/JMBQ\`) está vacío. Crea un archivo \`index.html\` para verificar que el host virtual funciona correctamente:

\`\`\`bash
sudo nano /var/www/joseluis/index.html
\`\`\`



Añade el siguiente código HTML de prueba dentro del archivo:

\`\`\`html
<h1>It works!</h1>
<p>This is the landing page of <strong>JMBQ</strong>.</p>
\`\`\`



Verificar en el Navegador
Una vez realizados los pasos anteriores, abre tu navegador web y escribe el nombre de dominio o la dirección IP de tu servidor para comprobar que todo funciona correctamente:

\`\`\`text
http://server_domain_or_IP
\`\`\`




Configurar la Prioridad de Archivos (DirectoryIndex)
Si deseas cambiar el comportamiento predeterminado de cómo Apache sirve los archivos de inicio (por ejemplo, para que priorice \`index.php\` sobre \`index.html\`), edita el archivo de configuración del módulo:

\`\`\`bash
sudo nano /etc/apache2/mods-enabled/dir.conf
\`\`\`



Asegúrate de que el orden de los archivos en la directiva \`DirectoryIndex\` quede configurado de la siguiente manera:

\`\`\`apache
<IfModule mod_dir.c>
        DirectoryIndex index.php index.html index.cgi index.pl index.xhtml index.htm
</IfModule>
\`\`\`



Una vez guardados y cerrados los cambios, recarga Apache para aplicarlos:

\`\`\`bash
sudo systemctl reload apache2
\`\`\`


# 5. Probar el procesamiento de PHP en su servidor web

Ahora que dispone de una ubicación personalizada para alojar los archivos y las carpetas de su sitio web, crearemos una secuencia de comandos PHP de prueba para verificar que Apache pueda gestionar solicitudes y procesar solicitudes de archivos PHP.
Cree un archivo nuevo llamado info.php dentro de su carpeta root web personalizada:

\`\`\`bash
nano /var/www/joseluis/info.php
\`\`\`


<img width="2796" height="368" alt="image" src="https://github.com/user-attachments/assets/3a9b9f0f-3be7-4382-bd6c-4ec55706fa14" />


Con esto se abrirá un archivo vacío. Añada el siguiente texto, que es el código PHP válido, dentro del archivo:


/var/www/joseluis/info.php



<img width="2709" height="368" alt="image" src="https://github.com/user-attachments/assets/f501daff-958e-47a9-9329-0f528399f61f" />

Cuando termine, guarde y cierre el archivo.
Para probar esta secuencia de comandos, diríjase a su navegador web y acceda al nombre de dominio o la dirección IP de su servidor, seguido del nombre de la secuencia de comandos, que en este caso es info.php:

\`\`\`text
http://server_domain_or_IP/info.php
\`\`\`

Verá una página similar a la siguiente:


<img width="1007" height="603" alt="image" src="https://github.com/user-attachments/assets/e8dce325-f14c-46f9-af9b-cd8d90295025" />

Tras comprobar la información pertinente sobre su servidor PHP a través de esa página, es recomendable que elimine el archivo que creó

\`\`\`bash
sudo rm /var/www/JMBQ/info.php
\`\`\`




# 6. Probar la conexión con la base de datos desde PHP (opcional)

Si desea probar si PHP puede establecer conexión con MySQL y ejecutar consultas a la base de datos, puede crear una tabla de prueba con datos ficticios y realizar consultas relacionadas con su contenido con una secuencia de comandos PHP. Para poder hacerlo, debemos crear una base de datos de prueba y un nuevo usuario de MySQL debidamente configurado para acceder a ella.
Primero, establezca conexión con la consola de MySQL usando la cuenta root:

\`\`\`bash
sudo mysql
\`\`\`




Para crear una base de datos nueva, ejecute el siguiente comando desde su consola de MySQL:

\`\`\`sql
CREATE DATABASE example_database;
\`\`\`




Definimos la contraseña de este usuario como password, pero debe sustituir este valor por una contraseña segura de su elección.

\`\`\`sql
CREATE USER 'example_user'@'%' IDENTIFIED WITH mysql_native_password BY 'password';
\`\`\`


Ahora, debemos darle permiso a este usuario a la base de datos example_database:

\`\`\`sql
GRANT ALL ON example_database.* TO 'example_user'@'%';
\`\`\`




Ahora, cierre el shell de MySQL con lo siguiente:

\`\`\`sql
exit
\`\`\`

Puede verificar si el usuario nuevo tiene los permisos adecuados al volver a iniciar sesión en la consola de MySQL, esta vez, con las credenciales de usuario personalizadas:

\`\`\`bash
mysql -u example_user -p
\`\`\`



Después de iniciar sesión en la consola de MySQL, confirme que tenga acceso a la base de datos example_database:

\`\`\`sql
SHOW DATABASES;
\`\`\`




A continuación, crearemos una tabla de prueba denominada todo_list: Desde la consola de MySQL, ejecute la siguiente instrucción:

\`\`\`sql
CREATE TABLE example_database.todo_list (
	item_id INT AUTO_INCREMENT,
	content VARCHAR(255),
	PRIMARY KEY(item_id)
);
\`\`\`




Inserte algunas filas de contenido en la tabla de prueba. Es posible que quiera repetir el siguiente comando algunas veces, usando valores diferentes:

\`\`\`sql
INSERT INTO example_database.todo_list (content) VALUES ("My first important item");
\`\`\`


Para confirmar que los datos se guardaron correctamente en su tabla, ejecute lo siguiente:

\`\`\`sql
SELECT * FROM example_database.todo_list;
\`\`\`




Después de confirmar que haya datos válidos en su tabla de prueba, puede cerrar la consola de MySQL:

\`\`\`sql
exit
\`\`\`

Cree un nuevo archivo PHP en su directorio web root personalizado usando su editor preferido. En este caso, usaremos nano:

\`\`\`bash
nano /var/www/joseluis/todo_list.php
\`\`\`

Si hay un problema con la conexión de la base de datos, generará una excepción. Copie este contenido en su secuencia de comandos todo_list.php:


Guarde y cierre el archivo cuando finalice la edición.

Ahora, puede acceder a esta página en su navegador web al visitar el nombre de dominio o la dirección IP pública de su sitio web seguido de /todo_list.php:

\`\`\`text
http://joseluis/todo_list.php
\`\`\`

