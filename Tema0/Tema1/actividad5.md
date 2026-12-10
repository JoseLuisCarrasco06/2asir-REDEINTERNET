# Actividad #3


Previamente se recomienda leer:
* [Apache How-To: Access Control](https://httpd.apache.org/docs/2.4/howto/access.html)
* [Apache mod_authz_host: Require Directives](https://httpd.apache.org/docs/2.4/mod/mod_authz_host.html#requiredirectives)
* [The Art of Web: Apache Authorization](https://www.the-art-of-web.com/system/apache-authorization/)

---

## Ejercicios

### 1. Crea un directorio llamado "dir1" y otro llamado "dir2"

Para crear los directorios indicados, puedes utilizar el siguiente comando en la terminal:

```bash
mkdir dir1 dir2
```
<img width="216" height="50" alt="captura_01" src="https://github.com/user-attachments/assets/88828981-08b4-4733-bbc8-ed96911ee2f4" />


### 2. Diferencia entre los bloques de control de acceso y su equivalencia con Require

Primer bloque (Order Deny,Allow):
Se evalúan primero las directivas Deny y luego las Allow. Dado que Deny from All deniega el acceso a todos, pero la regla Allow from 192.168.1.100 permite la entrada a esa IP específica sobrescribiendo la denegación previa, el resultado es que solo se permite el acceso a la IP 192.168.1.100.

Equivalencia en Apache 2.4 (Require):

Apache
Require ip 192.168.1.100
Segundo bloque (Order Allow,Deny):
Se evalúan primero las directivas Allow y a continuación las Deny. Como la directiva Deny from All se aplica al final y bloquea a todo el mundo, el resultado es que se deniega el acceso a absolutamente todos los usuarios (nadie puede entrar).

Equivalencia en Apache 2.4 (Require):

```Apache
Require all denied
```

### 3. Configuración para el directorio `dir1`

Para aplicar estas restricciones al directorio `dir1`, utilizamos bloques `<Directory>` empleando las directivas `Require` de Apache 2.4:

#### a. Permite el acceso de las peticiones provenientes de `10.3.0.100`

```apache
<Directory /var/www/html/dir1>
    Require ip 10.3.0.100
</Directory>
```
Nos metemos en la siguiente carpeta:
```bash
sudo nano /etc/apache2/sites-available/000-default.conf
```

Lo pegamos dentro del bloque principal <VirtualHost *:80>, justo antes de la línea de cierre 

<img width="360" height="81" alt="captura_02" src="https://github.com/user-attachments/assets/78cc5a30-eca5-44f1-bee9-3a032ff526e2" />

#### b. Permite el acceso desde "marisma.intranet"

```
<Directory /var/www/html/dir1>
    Require host marisma.intranet
</Directory>
```

<img width="425" height="72" alt="captura_03" src="https://github.com/user-attachments/assets/adf778b5-6060-4c78-994d-b57991705693" />

#### c. Permite el acceso desde cualquier subdominio de "marisma.intranet"

```
<Directory /var/www/html/dir1>
    Require host .marisma.intranet
</Directory>
```
<img width="412" height="62" alt="captura_04" src="https://github.com/user-attachments/assets/6ae0c939-f8f5-498c-bb80-a091d1e42b4d" />

#### d. Permite el acceso de las peticiones provenientes de 10.3.0.100 con máscara 255.255.0.0

```
<Directory /var/www/html/dir1>
    Require ip 10.3.0.100/255.255.0.0
</Directory>
```
<img width="457" height="82" alt="captura_05" src="https://github.com/user-attachments/assets/4a3e6c88-4bd7-4b86-bebc-bbe1eeaaf2a1" />

Se vería tal que asi:

<img width="1083" height="570" alt="captura_06" src="https://github.com/user-attachments/assets/606f59f0-3ccc-4030-9aa1-c55cf6a09a64" />

### 3. Configuración para el directorio `dir1` (Formato clásico y equivalencia moderna)

#### a. Permite el acceso de las peticiones provenientes de 10.3.0.100
```
Allow from 10.3.0.100 
// equivalente a 
Require ip 10.3.0.100
```
#### b. Permite el acceso desde "marisma.intranet"
```
Allow from marisma.intranet  
// equivalente a 
Require host marisma.intranet
```
#### c. Permite el acceso desde cualquier subdominio de "marisma.intranet"
```
Allow from .marisma.intranet  
// equivalente a 
Require host .marisma.intranet
```
#### d. Permite el acceso de las peticiones provenientes de "10.3.0.100" con máscara "255.255.0.0"
```
Allow from 10.3.0.100/255.255.0.0  
// equivalente a 
Require ip 10.3.0.100/255.255.0.0
```

### 4. Modifica la configuración de forma que el acceso a dir1:

Se permita a "marisma.intranet" y no se permita desde 10.3.0.101"
```
<Directory /var/www/html/dir1>
    Allow from marisma.intranet
    Deny from 10.3.0.101
</Directory>
```

Equivalente moderno (Apache 2.4 con <RequireAll>):
```
<Directory /var/www/html/dir2>
    <RequireAll>
        Require ip 10.3.0.101/8
        Require not host marisma.intranet
    </RequireAll>
</Directory>
```

### 5. Modifica la configuración de forma que el acceso a dir2:

Se permita a "10.3.0.100/8" y no a "marisma.intranet"
```
<Directory /var/www/html/dir2>
    Allow from 10.3.0.101/8
    Deny from marisma.intranet
</Directory>
```

Equivalente moderno (Apache 2.4 con <RequireAll>):
```
<Directory /var/www/html/dir2>
    <RequireAll>
        Require ip 10.3.0.101/8
        Require not host marisma.intranet
    </RequireAll>
</Directory>
```

<img width="1088" height="576" alt="captura_07" src="https://github.com/user-attachments/assets/7e9c88ab-e829-478d-a66d-50fe7d88b7d6" />


Guardamos el archivo y luego comprobaremos que nos haya funcionado con los siguientes comandos

<img width="1095" height="221" alt="captura_08" src="https://github.com/user-attachments/assets/c3575dd1-4f3c-4108-95e2-c445dc4f6763" />
