Actividad 0.4 - Usando cUrl
¿Qué es cURL?
cURL (Client URL) es una herramienta de línea de comandos y biblioteca creada por Daniel Stenberg utilizada para transferir datos desde o hacia un servidor utilizando una amplia variedad de protocolos (HTTP, HTTPS, FTP, FTPS, SFTP, SCP, SMTP, etc.).

Es fundamental en el desarrollo web y la administración de sistemas para probar APIs, automatizar descargas y diagnosticar conexiones de red.

5 Ejemplos Prácticos de Uso
1. Obtener el contenido de una URL y guardarlo en un archivo (-o)
Descarga el contenido HTML de un sitio web y lo guarda con un nombre específico en tu equipo:

<img width="1431" height="283" alt="image" src="https://github.com/user-attachments/assets/1792bc33-571d-456b-b11a-c9bcc56a71b2" />


Imagen

2. Guardar el archivo conservando su nombre original (-O)
Descarga un archivo remoto y utiliza el mismo nombre que tiene en el servidor:

<img width="1456" height="173" alt="image" src="https://github.com/user-attachments/assets/cdbc9adf-c94b-45e7-bdfe-95f5bcd63967" />


Imagen

3. Inspeccionar encabezados HTTP (-I)
Obtiene únicamente las cabeceras de la respuesta (código de estado, tipo de contenido, servidor) sin descargar el cuerpo.

<img width="1457" height="588" alt="image" src="https://github.com/user-attachments/assets/cae4f727-683e-41ff-a676-b8472c404a83" />

Imagen

4. Seguir redirecciones de URL (-L)
Si el servidor responde con una redirección (301 o 302), fuerza a cURL a seguir la nueva dirección hasta la respuesta final.

<img width="1457" height="597" alt="image" src="https://github.com/user-attachments/assets/a8223228-aae5-459c-8b30-727be78129e7" />


Imagen

5. Enviar una petición POST con parámetros (-d)
Envía datos en el cuerpo de la solicitud HTTP POST hacia una API o formulario.

<img width="1418" height="704" alt="image" src="https://github.com/user-attachments/assets/682ca107-e411-43e9-b7f5-5824db4de63b" />


Imagen
