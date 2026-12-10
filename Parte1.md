# Práctica de Servidores Web - Paso 1: Instalación de Apache y Virtual Hosts

En este primer paso se ha instalado el servidor web Apache en la máquina virtual y se han configurado dos dominios virtuales locales mediante el archivo hosts.

## 1. Instalación de Apache
Actualizamos los repositorios e instalamos el paquete `apache2`:
```bash
sudo apt update && sudo apt install apache2 -y
```
<img width="2356" height="384" alt="image" src="https://github.com/user-attachments/assets/d1013860-5a52-46e5-b28b-5d889741806a" />


(Previamente descargamos apache2 con el siguiente comando: sudo apt update && sudo apt install apache2 -y)
## 2. Configuración de Resolución Local (`/etc/hosts`)
Asociamos los dominios solicitados a la IP local en el archivo de configuración del sistema:
```text
127.0.0.1   centro.intranet departamentos.centro.intranet
```
<img width="1942" height="512" alt="image" src="https://github.com/user-attachments/assets/a4afde98-44e3-4a66-96d5-f3e107c87af8" />


## 3. Creación de Directorios y Páginas de Prueba
Creamos las estructuras de directorios para cada sitio web:
```bash
sudo mkdir -p /var/www/centro
sudo mkdir -p /var/www/departamentos
```
<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/ec35b756-f179-4dc8-88a1-a6b9d67a5ad8" />


<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/fd5a3707-ba90-42d9-911e-70898dd932f4" />


Crea un archivo index.html sencillo en cada carpeta para comprobar que funcionan luego

<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/f7683eed-9897-4028-9a47-fcddabe6b9c5" />


## 4. Configuración de los Virtual Hosts
Creamos los archivos de configuración en `/etc/apache2/sites-available/`:

- **`centro.conf`**:
```apache
<VirtualHost *:80>
    ServerName centro.intranet
    DocumentRoot /var/www/centro
    <Directory /var/www/centro>
        Options Indexes FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```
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

## 5. Activación de Sitios y Comprobación
Habilitamos los Virtual Hosts y reiniciamos el servicio:
```bash
sudo a2ensite centro.conf
sudo a2ensite departamentos.conf
sudo systemctl restart apache2
```
<img width="2265" height="448" alt="image" src="https://github.com/user-attachments/assets/18dc894b-1296-4816-9487-90b598fd32dd" />
