# Práctica de Servidores Web - Parte 3: Aplicación Python WSGI y Autenticación

En este apartado se ha habilitado la ejecución de código Python sobre el dominio departamentos.centro.intranet empleando WSGI, incorporando además control de acceso mediante autenticación básica HTTP.

## 1. Instalación del módulo WSGI
Añadimos los paquetes necesarios para conectar Python 3 con el servidor web Apache:

Bash
sudo apt install libapache2-mod-wsgi-py3 python3-dev -y
<img width="2144" height="478" alt="image" src="https://github.com/user-attachments/assets/d82791b9-e798-4037-b37f-4fc07dbbfe11" />


2. Creación de la app en Python y el enlace WSGI
Preparamos el código de la aplicación (app.py) y el punto de entrada WSGI (app.wsgi) dentro de /var/www/departamentos:


Python
def application(environ, start_response):
    status = '200 OK'
    output = b'Hola desde la aplicacion Python WSGI - Departamentos Centro'
    response_headers = [('Content-type', 'text/plain; charset=utf-8'),
                        ('Content-Length', str(len(output)))]
    start_response(status, response_headers)
    return [output]
app.wsgi:

Python
import sys
sys.path.insert(0, '/var/www/departamentos')
from app import application

<img width="2816" height="352" alt="image" src="https://github.com/user-attachments/assets/6214aa70-6584-4a48-a76d-0004c7d20798" />



<img width="2100" height="480" alt="image" src="https://github.com/user-attachments/assets/dd1c0b8e-108a-4c70-9b71-bd26ab9b4d32" />



- **`app.wsgi`**:

<img width="709" height="24" alt="image" src="https://github.com/user-attachments/assets/ec44a802-a834-467a-a454-4c6ab9714542" />



```python
import sys
sys.path.insert(0, '/var/www/departamentos')
from app import application
```

<img width="2256" height="416" alt="image" src="https://github.com/user-attachments/assets/370b8152-6a29-4adc-9b9c-d19f3ac6b425" />

3. Ajuste de la autenticación básica
Instalamos las utilidades de Apache y creamos el archivo con la clave cifrada para el usuario admin_dep:

Bash
sudo apt install apache2-utils -y
sudo htpasswd -c /etc/apache2/.htpasswd admin_dep
<img width="2464" height="415" alt="image" src="https://github.com/user-attachments/assets/b931ac81-1116-4590-80e6-5a6e2567992a" />


## 4. Modificación del Virtual Host (departamentos.conf)
Editamos /etc/apache2/sites-available/departamentos.conf para enlazar el proceso WSGI y proteger el directorio con usuario y contraseña:

Apache
<VirtualHost *:80>
    ServerName departamentos.centro.intranet
    DocumentRoot /var/www/departamentos

    WSGIDaemonProcess departamentos python-path=/var/www/departamentos
    WSGIScriptAlias / /var/www/departamentos/app.wsgi

    <Directory /var/www/departamentos>
        WSGIProcessGroup departamentos
        WSGIApplicationGroup %{GLOBAL}

        AuthType Basic
        AuthName "Area Restringida - Departamentos"
        AuthUserFile /etc/apache2/.htpasswd
        Require valid-user
    </Directory>
</VirtualHost>
<img width="1575" height="608" alt="image" src="https://github.com/user-attachments/assets/c0ef7ce8-b1b2-495c-9fbe-be6bbc374a61" />

<img width="835" height="254" alt="image" src="https://github.com/user-attachments/assets/2931f65f-8f80-4036-a102-1ab9eef28d3e" />

<img width="834" height="395" alt="image" src="https://github.com/user-attachments/assets/75dc92ff-0d23-4b69-9b8e-4854405ed558" />
