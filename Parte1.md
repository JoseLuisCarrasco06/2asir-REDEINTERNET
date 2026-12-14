# Práctica de Servidores Web - Paso 1: Instalación de Apache y Virtual Hosts

En este primer paso se ha instalado el servidor web Apache en la máquina virtual y se han configurado dos dominios virtuales locales mediante el archivo hosts.

1. Despliegue del servidor Apache
Refrescamos la lista de paquetes disponibles e instalamos el servicio apache2:
```
<img width="2356" height="384" alt="image" src="https://github.com/user-attachments/assets/d1013860-5a52-46e5-b28b-5d889741806a" />


(Previamente descargamos apache2 con el siguiente comando: sudo apt update && sudo apt install apache2 -y)
2. Mapeo de nombres en /etc/hosts
Añadimos los dominios locales apuntando a la dirección de bucle local dentro del archivo hosts del equipo:

<img width="1687" height="608" alt="image" src="https://github.com/user-attachments/assets/685efda4-df46-4631-912b-043ceeea7b0b" />


3. Carpetas base y archivos de prueba
Generamos los directorios raíz donde residirá el contenido de cada web:

Bash
sudo mkdir -p /var/www/centro
sudo mkdir -p /var/www/departamentos
```
<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/ec35b756-f179-4dc8-88a1-a6b9d67a5ad8" />


<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/fd5a3707-ba90-42d9-911e-70898dd932f4" />


Crea un archivo index.html sencillo en cada carpeta para comprobar que funcionan luego

<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/f7683eed-9897-4028-9a47-fcddabe6b9c5" />


4. Definición de Virtual Hosts
Redactamos los archivos de configuración correspondientes dentro de /etc/apache2/sites-available/:

centro.conf:

Apache
<VirtualHost *:80>
    ServerName centro.intranet
    DocumentRoot /var/www/centro
    <Directory /var/www/centro>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
<img width="1888" height="542" alt="image" src="https://github.com/user-attachments/assets/17d4eb05-4860-4464-9873-a1b65d72a61a" />

- **`departamentos.conf`**:
```apache
<VirtualHost *:80>
    ServerName departamentos.centro.intranet
    DocumentRoot /var/www/departamentos
    <Directory /var/www/departamentos>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```
<img width="1888" height="543" alt="image" src="https://github.com/user-attachments/assets/bf1a7460-cb4a-43cd-a1fd-55d0900df84c" />

5. Puesta en marcha de los sitios
Activamos ambas configuraciones en Apache y recargamos el demonio para aplicar los cambios:

Bash
sudo a2ensite centro.conf
sudo a2ensite departamentos.conf
sudo systemctl restart apache2
<img width="2265" height="448" alt="image" src="https://github.com/user-attachments/assets/18dc894b-1296-4816-9487-90b598fd32dd" />
