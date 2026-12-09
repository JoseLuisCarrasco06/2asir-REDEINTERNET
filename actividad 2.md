ACTIVIDAD 2:
1. Apache utilizará el puerto 81 además del 80Localiza dónde está la directiva Listen con grep:Bashgrep -rn "Listen" /etc/apache2/
Edita /etc/apache2/ports.conf (sudo nano /etc/apache2/ports.conf) y añade Listen 81:ApacheListen 80
Listen 81
(Opcional: si quieres que el VirtualHost por defecto responda también por el 81, edita /etc/apache2/sites-available/000-default.conf y cambia <VirtualHost *:80> por <VirtualHost *:80 *:81>).Recarga Apache y comprueba con curl o ss:Bashsudo systemctl reload apache2
curl -I http://localhost:81
2. Añadir el dominio marisma.intranet en el fichero hostsEdita el fichero /etc/hosts (sudo nano /etc/hosts) y añade la siguiente línea:Plaintext127.0.0.1    marisma.intranet
Comprueba que resuelve correctamente haciendo ping o curl:Bashcurl -I http://marisma.intranet
3. Cambiar ServerTokens para mostrar solo el nombre del productoLocaliza la directiva:Bashgrep -rn "ServerTokens" /etc/apache2/
Edita /etc/apache2/conf-available/security.conf (sudo nano /etc/apache2/conf-available/security.conf), comenta la línea ServerTokens OS y establece Prod (que muestra únicamente Server: Apache):ApacheServerTokens Prod
Recarga Apache (sudo systemctl reload apache2) y comprueba la cabecera HTTP con curl:Bashcurl -I http://marisma.intranet
# Verás: Server: Apache
4. Comprobar y cambiar ServerSignatureEsta directiva también se encuentra en /etc/apache2/conf-available/security.conf.Por defecto viene como ServerSignature On (en Debian/Ubuntu). Si fuerzas un error 404 (por ejemplo, curl [http://marisma.intranet/noexiste](http://marisma.intranet/noexiste)), verás al final del HTML una línea tipo: Apache/2.4.x (Ubuntu) Server at marisma.intranet Port 80.Cámbiala a Off en /etc/apache2/conf-available/security.conf:ApacheServerSignature Off
Recarga Apache (sudo systemctl reload apache2) y repite curl [http://marisma.intranet/noexiste](http://marisma.intranet/noexiste). Comprobarás que desaparece la firma del servidor en el pie de la página de error.5. Crear directorios prueba y prueba2 con páginas dentroCrea ambos directorios dentro de /var/www/html y añade dos archivos HTML en cada uno:Bashsudo mkdir -p /var/www/html/prueba /var/www/html/prueba2

echo "<h1>Pagina 1 de Prueba 1</h1>" | sudo tee /var/www/html/prueba/pag1.html
echo "<h1>Pagina 2 de Prueba 1</h1>" | sudo tee /var/www/html/prueba/pag2.html

echo "<h1>Pagina 1 de Prueba 2</h1>" | sudo tee /var/www/html/prueba2/pag1.html
echo "<h1>Pagina 2 de Prueba 2</h1>" | sudo tee /var/www/html/prueba2/pag2.html
6. Redireccionar el contenido de prueba hacia prueba2Edita la configuración del VirtualHost activo (/etc/apache2/sites-available/000-default.conf) y añade dentro de <VirtualHost *:80> la directiva Redirect (o RedirectMatch):ApacheRedirect /prueba /prueba2
Recarga Apache (sudo systemctl reload apache2) y comprueba con curl -i [http://marisma.intranet/prueba/pag1.html](http://marisma.intranet/prueba/pag1.html) (verás un código 302 Found apuntando a [http://marisma.intranet/prueba2/pag1.html](http://marisma.intranet/prueba2/pag1.html)).7. Redireccionar tan solo una página en lugar de toda la carpetaSustituye la línea anterior en /etc/apache2/sites-available/000-default.conf especificando la ruta exacta del archivo origen y destino:ApacheRedirect /prueba/pag1.html /prueba2/pag1.html
Recarga Apache (sudo systemctl reload apache2) y verifica:curl -I [http://marisma.intranet/prueba/pag1.html](http://marisma.intranet/prueba/pag1.html) $\rightarrow$ Devuelve 302 Found redirigiendo a /prueba2/pag1.html.curl -I [http://marisma.intranet/prueba/pag2.html](http://marisma.intranet/prueba/pag2.html) $\rightarrow$ Devuelve 200 OK cargando el archivo original sin redirigir.8. Usar la directiva UserDirHabilita el módulo userdir y recarga Apache:Bashsudo a2enmod userdir
sudo systemctl restart apache2
Crea la carpeta public_html en el directorio personal de tu usuario y una página web dentro (es vital dar permisos de ejecución/tránsito 755 al directorio home para que el usuario www-data pueda entrar):Bashmkdir -p ~/public_html
chmod 755 ~
chmod 755 ~/public_html
echo "<h1>Web personal de $USER</h1>" > ~/public_html/index.html
Comprueba el acceso en [http://marisma.intranet/~tu_usuario/](http://marisma.intranet/~tu_usuario/) (sustituye tu_usuario por el resultado de whoami). La configuración de este módulo se encuentra en /etc/apache2/mods-available/userdir.conf.9. Usar la directiva Alias para redireccionar a una carpeta dentro del directorio de usuarioCrea una carpeta dentro de tu usuario (por ejemplo, ~/mis_apuntes) y un archivo de prueba:Bashmkdir -p ~/mis_apuntes
chmod 755 ~/mis_apuntes
echo "<h1>Carpeta con Alias</h1>" > ~/mis_apuntes/index.html
Edita /etc/apache2/sites-available/000-default.conf y añade dentro de <VirtualHost *:80> tanto el Alias como el bloque <Directory> concediendo permisos (sin el bloque <Directory>, Apache devolverá error 403 Forbidden):ApacheAlias /apuntes /home/tu_usuario/mis_apuntes

<Directory /home/tu_usuario/mis_apuntes>
    Options Indexes FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
(Recuerda cambiar tu_usuario por tu nombre de usuario real). Recarga Apache (sudo systemctl reload apache2) y accede a [http://marisma.intranet/apuntes](http://marisma.intranet/apuntes).10. Directiva Options: función, ubicación e indexación de directorios¿Para qué sirve?: Controla qué características del servidor están habilitadas o deshabilitadas en un directorio concreto (por ejemplo: listar archivos si no hay un index.html, seguir enlaces simbólicos, ejecutar scripts CGI, etc.).¿Dónde aparece?: En /etc/apache2/apache2.conf (dentro de los bloques <Directory /var/www/>), en /etc/apache2/mods-available/userdir.conf y en los ficheros de los VirtualHosts.Comprobación de indexación: Si entras a [http://marisma.intranet/prueba/](http://marisma.intranet/prueba/) (donde creaste pag1.html y pag2.html, pero no existe index.html), verás un listado generado por Apache (Index of /prueba) con los archivos del directorio. Esto ocurre porque está activa la opción Indexes.Cómo desactivarla: Edita /etc/apache2/apache2.conf (o el <Directory> específico en tu VirtualHost) y elimina la palabra Indexes o añade un signo menos delante (-Indexes):Apache<Directory /var/www/>
    Options -Indexes +FollowSymLinks
    AllowOverride None
    Require all granted
</Directory>
Tras ejecutar sudo systemctl reload apache2, al volver a pedir [http://marisma.intranet/prueba/](http://marisma.intranet/prueba/) Apache devolverá un error 403 Forbidden en lugar de mostrar el listado de archivos.Actividad #2.2: Scripts en BashRecuerda dar permisos de ejecución a cada script tras crearlo (chmod +x nombre_script.sh) antes de subirlos a tu repositorio de GitHub.1. Script para añadir un puerto de escucha en Apache (add_puerto.sh)Bash#!/bin/bash

# Comprobar que se pasa exactamente 1 parámetro
if [ $# -ne 1 ]; then
    echo "Error: Número de parámetros incorrecto."
    echo "Sintaxis correcta: sudo $0 <puerto>"
    exit 1
fi

PUERTO=$1
FICHERO="/etc/apache2/ports.conf"

# Validar que el parámetro sea un número válido entre 1 y 65535
if ! [[ "$PUERTO" =~ ^[0-9]+$ ]] || [ "$PUERTO" -lt 1 ] || [ "$PUERTO" -gt 65535 ]; then
    echo "Error: '$PUERTO' no es un número de puerto válido (1-65535)."
    exit 1
fi

# Comprobar permisos de root
if [ "$EUID" -ne 0 ]; then
    echo "Error: Este script debe ejecutarse con privilegios de administrador (sudo)."
    exit 1
fi

# Comprobar si el puerto ya está configurado usando grep con expresión regular exacta
if grep -Eq "^[[:space:]]*Listen[[:space:]]+$PUERTO([[:space:]]|$)" "$FICHERO"; then
    echo "Aviso: El puerto $PUERTO ya se encuentra configurado en $FICHERO."
    exit 1
else
    # Añadir la directiva Listen debajo de Listen 80 usando sed o al final del fichero
    sed -i "/^Listen 80/a Listen $PUERTO" "$FICHERO"
    echo "Puerto $PUERTO añadido correctamente a $FICHERO."
    systemctl reload apache2 && echo "Servicio Apache recargado."
fi
2. Script para añadir dominio e IP al fichero hosts (add_host.sh)Bash#!/bin/bash

# Comprobar que se pasan exactamente 2 parámetros (IP y Dominio)
if [ $# -ne 2 ]; then
    echo "Error: Número de parámetros incorrecto."
    echo "Sintaxis correcta: sudo $0 <ip> <dominio>"
    exit 1
fi

IP=$1
DOMINIO=$2
FICHERO="/etc/hosts"

# Comprobar permisos de root
if [ "$EUID" -ne 0 ]; then
    echo "Error: Este script debe ejecutarse con privilegios de administrador (sudo)."
    exit 1
fi

# Comprobar si el dominio ya existe en /etc/hosts (ignorando comentarios)
if grep -Ev "^[[:space:]]*#" "$FICHERO" | grep -wq "$DOMINIO"; then
    echo "Aviso: El dominio '$DOMINIO' ya existe en $FICHERO."
    exit 1
else
    echo -e "$IP\t$DOMINIO" >> "$FICHERO"
    echo "Entrada '$IP $DOMINIO' añadida correctamente a $FICHERO."
fi
3. Script para crear una página web HTML (crear_web.sh)Bash#!/bin/bash

# Comprobar que se pasan 4 parámetros: ruta/fichero, título, cabecera y mensaje
if [ $# -ne 4 ]; then
    echo "Error: Número de parámetros incorrecto."
    echo "Sintaxis correcta: $0 <ruta_archivo.html> \"<titulo>\" \"<cabecera>\" \"<mensaje>\""
    exit 1
fi

ARCHIVO=$1
TITULO=$2
CABECERA=$3
MENSAJE=$4

# Generar la estructura HTML5 en el archivo indicado
cat <<EOF > "$ARCHIVO"
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>$TITULO</title>
</head>
<body>
    <h1>$CABECERA</h1>
    <p>$MENSAJE</p>
</body>
</html>
EOF

if [ $? -eq 0 ]; then
    echo "Página web generada correctamente en: $ARCHIVO"
else
    echo "Error: No se pudo crear el archivo $ARCHIVO. Comprueba los permisos de la ruta."
    exit 1
fi
Ejemplo de ejecución y subida a GitHubBash# Dar permisos de ejecución
chmod +x add_puerto.sh add_host.sh crear_web.sh

# Pruebas de ejecución
sudo ./add_puerto.sh 8080
sudo ./add_host.sh 127.0.0.1 prueba.intranet
./crear_web.sh /var/www/html/bienvenida.html "Mi Web" "Bienvenido a ASIR" "Página generada mediante script en Bash."
