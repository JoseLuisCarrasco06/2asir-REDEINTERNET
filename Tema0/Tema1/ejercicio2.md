# Actividad #2

1. Apache utilizará el puerto 81 además del 80

2. Añadir el dominio “marisma.intranet” en el fichero “hosts”
	
3. Cambia la directiva “ServerTokens” para mostrar el nombre del producto
	
4. Comprueba si se visualiza el pie de página en las páginas generadas por Apache (por ejemplo, en las páginas de error). Cambia el valor de la directiva “ServerSignature” y comprueba que funciona correctamente
	
5. Crea un directorio “prueba” y otro directorio “prueba2”. Incluye un par de páginas en cada una de ellas
	
6. Redirecciona el contenido de la carpeta “prueba” hacia “prueba2”
	
7. Es posible redireccionar tan solo una página en lugar de toda la carpeta. Pruébalo
	
8. Usa la directiva userdir
	
9. Usa la directiva alias para redireccionar a una carpeta dentro del directorio de usuario
	
10. ¿Para qué sirve la directiva Options y dónde aparece. Comprueba si apache indexa los directorios. Si es así, ¿cómo lo desactivamos?

## 1. Configurar Apache para usar el puerto 81 además del 80

El archivo correcto es /etc/apache2/ports.conf. Por defecto suele tener Listen 80. Para añadir el puerto 81 sin quitar el 80, debes mantener ambas líneas:

Listen 80
Listen 81

<img width="884" height="469" alt="captura_01" src="https://github.com/user-attachments/assets/39c0260b-b3f8-4468-b0fe-b909f8f2fe65" />


## 2. Añadir el dominio “marisma.intranet” en el fichero “hosts”

El archivo se llama /etc/hosts. Además, el dominio debe ir junto marisma.intranet

Abre el archivo con permisos de administrador:

sudo nano /etc/hosts


<img width="191" height="26" alt="captura_02" src="https://github.com/user-attachments/assets/3d598ec1-565e-4bf9-8356-c62257d332e7" />


Y añade la siguiente línea al final:

127.0.0.1   marisma.intranet

<img width="890" height="209" alt="captura_03" src="https://github.com/user-attachments/assets/6c805f7a-852e-4a9d-bfea-e710a40f6201" />


## 3. Modificar la directiva ServerTokens

Se modifica la directiva ServerTokens en la configuración de Apache para mostrar el nombre del producto en las respuestas del servidor HTTP. Para ello, se establece el valor Prod, que muestra únicamente la identificación del producto (Apache) y oculta información adicional sobre su versión y configuración
Para ello entramos en la siguiente carpeta (sudo nano /etc/apache2/conf-available/security.conf) y comprobamos que aparece lo siguiente: ServerTokens Prod (Si no aparece lo añadimos cambiando el que esta)

<img width="882" height="470" alt="captura_04" src="https://github.com/user-attachments/assets/a1b39558-9b17-470d-a8af-74377ab31f30" />



## 4. Modificar la directiva ServerSignature

Se comprueba si Apache muestra un pie de página en las páginas generadas por el servidor, como las páginas de error. Para ello, se modifica la directiva ServerSignature en el archivo security.conf

ServerSignature On

<img width="1014" height="222" alt="captura_05" src="https://github.com/user-attachments/assets/73c9dd4e-1118-4a33-8a0c-928e191beb51" />


Con el valor On, Apache muestra información del servidor en el pie de página de las páginas generadas por él. Para comprobarlo, se provoca un error, por ejemplo, accediendo a una URL inexistente

Después, se cambia el valor a Off para ocultar dicha información y se repite la prueba para verificar que el cambio funciona correctamente

<img width="1015" height="283" alt="captura_06" src="https://github.com/user-attachments/assets/0e428982-14fc-484a-a18b-79c17b770ad3" />

## 5. Crear los directorios prueba y prueba2

Se crean dos directorios dentro del sitio web de Apache, llamados prueba y prueba2. En cada uno se incluyen dos páginas HTML para comprobar que el servidor puede acceder a su contenido

<img width="719" height="43" alt="captura_07" src="https://github.com/user-attachments/assets/1eefc079-b903-4c12-82d1-6117e6049e3a" />

<img width="883" height="128" alt="captura_08" src="https://github.com/user-attachments/assets/acae1981-98d9-4781-8dac-4ca388a03840" />

## 6. Redireccionar el contenido de prueba hacia prueba2

Se configura Apache para redirigir las peticiones realizadas al directorio prueba hacia prueba2. De esta forma, al acceder a una página de prueba, el navegador se dirige al directorio de destino
En la carpeta de la imagen usando "sudo nano" para entrar. En lo ultimo escribimos "Redirect /prueba /prueba2"
<img width="1096" height="483" alt="captura_09" src="https://github.com/user-attachments/assets/ca5b4004-1284-46a1-8f15-d66f1f86d512" />


Luego de eso usamos el comando "Sudo systemctl restart apache2" para reiniciar el servicio


## OJO!!!

Hay que ejecutar el siguiente comando para activar la virtualizacion

<img width="593" height="135" alt="captura_10" src="https://github.com/user-attachments/assets/4c66c721-d9d8-4c64-84bb-f35bfd7de04a" />



## 7. Redirección de una página específica

Es posible acotar la redirección para que afecte únicamente a un archivo concreto en lugar de a todo un directorio completo. 

* **Configuración aplicada:**
  ```apache
  Redirect /prueba/pagina.html /prueba2/nueva_pagina.html

Previamente, en el navegador, comprobamos que nos sale al ejecutar la pagina

<img width="694" height="61" alt="captura_11" src="https://github.com/user-attachments/assets/e7f27eb8-e26a-49c1-bdc9-8174a24cc745" />

Creamos las carpetas que vamos a modificar

<img width="609" height="61" alt="captura_12" src="https://github.com/user-attachments/assets/91f90eda-f22e-4105-939f-f34ba36f1016" />

Ahora si, nos vamos de nuevo al archivo de configuración (/etc/apache2/apche2.conf) y modificamos esa linea mencionada con anterioridad

<img width="288" height="30" alt="captura_13" src="https://github.com/user-attachments/assets/0d60b3f4-6aa2-4a27-b669-765cda47a7aa" />

Con eso ya puesto, nos vamos al navegador y lo comprobamos 

<img width="696" height="64" alt="captura_14" src="https://github.com/user-attachments/assets/6dcad7c4-1277-43b9-99b9-3ceafc865877" />

## 8. Habilitación y configuración del módulo Userdir (`userdir`)

Se configuró el módulo `userdir` de Apache para permitir que los usuarios del sistema operativo puedan alojar y servir páginas web personales desde sus propios directorios home.

Pasos realizados:
1. **Activación del módulo:** Se habilitó `userdir` en el servidor web mediante la terminal:
   ```bash
   sudo a2enmod userdir

<img width="292" height="60" alt="captura_15" src="https://github.com/user-attachments/assets/c7d374fe-7c7c-4dcf-8f1e-62c30b32c28e" />


Reiniciamos Apache
Creamos una carpeta de prueba para nuestro usuario

<img width="313" height="27" alt="captura_16" src="https://github.com/user-attachments/assets/55865a72-2fc7-4495-926e-4d4ca5ac71c6" />


Creamos un archivo index

<img width="518" height="17" alt="captura_17" src="https://github.com/user-attachments/assets/8a08c9ea-30aa-4d8f-bfb0-e35c83932afa" />


Y comprobamos que funciona al escribir en el navegador "http://localhost/~tu_usuario/"

<img width="432" height="68" alt="captura_18" src="https://github.com/user-attachments/assets/0f395baf-b8cf-48c5-bef0-31aff6c02aa4" />


## OJO!!!

Si no te llega a cargar y te sale el error "Forbidden" es porque dicho usuario o carpeta no tiene lo suficientes permisos por lo cual hacemos lo siguiente

<img width="355" height="34" alt="captura_19" src="https://github.com/user-attachments/assets/87e1ce21-c4a6-4ee3-a551-6cc402c85956" />


## 9. Uso de la directiva Alias hacia el directorio de usuario
La directiva Alias permite mapear URLs específicas a directorios físicos que se encuentran fuera del directorio raíz principal del servidor web (DocumentRoot). En este caso, la utilizaremos para redirigir una ruta web hacia una carpeta concreta dentro del directorio de un usuario del sistema.

Modificación del archivo de configuración:
Nos dirigimos al archivo de configuración de Apache (por ejemplo, en /etc/apache2/apache2.conf o dentro de los sitios habilitados en /etc/apache2/sites-available/000-default.conf) para añadir la directiva Alias.

<img width="1098" height="531" alt="captura_20" src="https://github.com/user-attachments/assets/6d83a2a3-10a7-4981-8988-d438b6560765" />

Reiniciar el servidor web:
Para aplicar los cambios realizados en la configuración de Apache, reiniciamos el servicio mediante la terminal:

<img width="617" height="48" alt="captura_21" src="https://github.com/user-attachments/assets/9e4496b0-57a6-4ae8-843c-a988c9ac8b9b" />

Comprobación en el navegador:
Abrimos el navegador web y accedemos a la ruta configurada (http://localhost/mi_alias) para verificar que el contenido de la carpeta del usuario se muestra correctamente.


<img width="662" height="176" alt="captura_22" src="https://github.com/user-attachments/assets/e36484bf-dfa3-44ac-96e7-8b2aab88f706" />



## 10. Uso y configuración de la directiva Options

¿Para qué sirve la directiva `Options` y dónde aparece? Comprueba si Apache indexa los directorios. Si es así, ¿cómo lo desactivamos?

* **¿Para qué sirve la directiva `Options`?**
  Sirve para controlar qué características o funcionalidades del servidor web están activadas o desactivadas en un directorio específico. Permite configurar aspectos como el seguimiento de enlaces simbólicos, la ejecución de scripts o la visualización del listado de archivos.

* **¿Dónde aparece?**
  Aparece dentro de los bloques de configuración de directorios de Apache, específicamente delimitada por etiquetas como `<Directory>` o `<DirectoryMatch>` (por ejemplo, en el archivo `/etc/apache2/sites-available/000-default.conf` o en un archivo `.htaccess`).

<img width="1086" height="534" alt="captura_23" src="https://github.com/user-attachments/assets/87e916a9-9caa-44fb-b6a7-abab9a08fcb8" />

* **Comprobar si Apache indexa los directorios:**
  Puedes comprobarlo fácilmente si entras desde el navegador a una carpeta de tu servidor web que **no** contenga ningún archivo principal de inicio (como `index.html` o `index.php`). Si Apache te muestra en pantalla una lista con los ficheros y subcarpetas que contiene ese directorio en lugar de un error de acceso denegado, significa que **sí está indexando** los directorios.

<img width="1243" height="387" alt="captura_24" src="https://github.com/user-attachments/assets/d8449c8c-439b-4f76-8af5-4e01752ecd8f" />

* **¿Cómo lo desactivamos?**
  Para deshabilitar la indexación automática y evitar que los usuarios puedan ver el contenido de las carpetas, debes anteponer un signo menos a la opción (`-Indexes`)

  Debe quedar configurado de la siguiente manera en tu archivo de Apache:

``apache
<Directory /home/josemariabq/mi_carpeta>
    Options -Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
``

<img width="353" height="170" alt="captura_25" src="https://github.com/user-attachments/assets/8b9c23eb-8b1d-4289-a3fc-bae2793fe80f" />


------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

# Actividad 2.2 

--------

## Descripción del Script (`ports.sh`)

El script está diseñado para ejecutarse en sistemas (específicamente dentro del directorio de configuración de Apache `/etc/apache2`). Su función principal es añadir un nuevo puerto de escucha de forma segura, evitando duplicados y aplicando los cambios automáticamente

### ¿Qué hace el script?
1. **Validación de parámetros:** Comprueba que se le haya pasado un número de puerto como argumento al ejecutarlo.
2. **Comprobación de duplicados:** Busca mediante `grep` si el puerto ya se encuentra configurado en el fichero `ports.conf`
3. **Copia de seguridad:** Si el puerto no existe, crea automáticamente un archivo de respaldo (`ports.bak`) antes de realizar cualquier modificación
4. **Modificación y reinicio:** Añade la directiva `Listen [puerto]` al archivo de configuración y reinicia el servicio de Apache para aplicar los cambios

---

## Instrucciones de uso

1. Colócate en el directorio de configuración de Apache:
   ```bash
   cd /etc/apache2

<img width="498" height="69" alt="captura_26" src="https://github.com/user-attachments/assets/328ea2cf-0eac-4462-8b31-d28a60da1c51" />


2. Crea el siguiente script
```
#!/bin/bash

if [ "$#" -ne 1 ]; then
    echo "[-] Error: Falta indicar el número de puerto."
    echo "[*] Modo de empleo: $0 <puerto>"
    echo "[*] Ejemplo: $0 8080"
    exit 1
fi

PUERTO="$1"
FICHERO="ports.conf"

if [ ! -f "$FICHERO" ]; then
    echo "[-] Error: No se encuentra el fichero $FICHERO en la ruta actual."
    exit 1
fi

if grep -qE "^\s*Listen\s+$PUERTO" "$FICHERO"; then
    echo "[!] Aviso: El puerto $PUERTO ya se encuentra configurado en $FICHERO."
    exit 0
fi

cp "$FICHERO" "${FICHERO}.bak"
echo "[+] Backup generado con éxito (${FICHERO}.bak)"

echo "Listen $PUERTO" >> "$FICHERO"
echo "[+] El puerto $PUERTO ha sido añadido correctamente."

systemctl restart apache2
echo "[+] Servicio de Apache reiniciado correctamente."
```

<img width="1161" height="563" alt="captura_27" src="https://github.com/user-attachments/assets/e60ab535-d6a5-4263-917d-137a6ab230bd" />

3. Hacemos distintas pruebas

<img width="626" height="68" alt="captura_28" src="https://github.com/user-attachments/assets/7af3b6c2-0a04-4a33-9e5a-6976828d1cb4" />


<img width="679" height="71" alt="captura_29" src="https://github.com/user-attachments/assets/d3d49f3b-e36a-4f21-8652-c2de22bb6f72" />

<img width="659" height="106" alt="captura_30" src="https://github.com/user-attachments/assets/675b18d7-0c3c-4f91-be4e-c67f19dadc5c" />

Podremos comprobarlo o quitarlo en la siguiente carpeta

<img width="1156" height="437" alt="captura_31" src="https://github.com/user-attachments/assets/2047de7c-a5d8-4cdc-b65a-a8d9b49c23ae" />



## Añadir dominio e IP al fichero hosts

Este script automatiza el registro de nombres de dominio locales en el archivo `/etc/hosts` de Ubuntu, validando previamente que no existan duplicados y que se introduzcan los parámetros correctos

#### ¿Cómo funciona?
1. **Validación de permisos (`$EUID`):** Comprueba que el script se ejecute con permisos de superusuario (`sudo`), ya que el fichero `/etc/hosts` requiere acceso root para ser modificado
2. **Validación de argumentos (`$#`):** Verifica que se le pasen exactamente **dos argumentos** al script: la dirección IP y el nombre de dominio. Si falta alguno, muestra un mensaje de ayuda y se detiene
3. **Control de duplicados (`grep`):** Utiliza `grep -qw` para buscar si el dominio introducido ya se encuentra registrado en `/etc/hosts`. Si ya existe, avisa al usuario y finaliza la ejecución sin duplicar líneas
4. **Modificación:** Si la comprobación es correcta, añade la línea con la estructura `IP DOMINIO` al final del fichero de configuración

#### Modo de uso:
```bash
sudo ./agregar_host.sh <IP> <dominio>
````

1. Creación del script

Para empezar ejecutamos el siguiente comando:

<img width="622" height="42" alt="captura_32" src="https://github.com/user-attachments/assets/db2e7f9e-d1e8-4677-b4ca-43006857b1e9" />


2. Creamos el script que nos pide:

<img width="1084" height="507" alt="captura_33" src="https://github.com/user-attachments/assets/611c26d7-156d-436f-aa5f-01f0ac0a376a" />


## Script para una pagina web

1. Creamos el script

<img width="425" height="23" alt="captura_34" src="https://github.com/user-attachments/assets/ddd535da-3321-413e-bd1d-5da52578537e" />

2. Contenido del script

<img width="1077" height="517" alt="captura_35" src="https://github.com/user-attachments/assets/351199f7-45d4-4807-af25-639b941940fd" />

3. Pruebas de uso

Le damos permisos

<img width="509" height="37" alt="captura_36" src="https://github.com/user-attachments/assets/f0bcfc29-6f3b-447a-9eda-42c4169a161a" />

Ejecutamos el script

<img width="443" height="132" alt="captura_37" src="https://github.com/user-attachments/assets/5b388660-ce64-4ab1-ac4d-a3deb0380830" />

Comprobamos que se haya creado

<img width="555" height="292" alt="captura_38" src="https://github.com/user-attachments/assets/bbc7241b-310d-41f6-a0a3-1af90c0f6c03" />
