
Lo primer que hacemos para poder instalar GItk, es hacer una actualización del sistema:

sudo apt update && sudo apt upgrade -y

Una vez hecho eso tenemos que instalar gitk con el comando:

sudo apt install gitk -y

Una vez lo tengamos instalado lo que hacemos es instalar Apache en caso de no tenerlo ya instalado:

sudo apt update && sudo apt install apache2

Y ahora verificamos que este funcionando:

sudo systemctl status apache2

En caso de estar activo deberiamos de meternos al navefador predeterminado que tengamos y abrir localhost. Debería de mostrar la página inicial de Apache.

![[Pasted image 20251127102033.png]]

Ahora para cambiar toda la confuguracion de la carpeta de Apache lo primero que tenemos que hacer es dirigirnos a la ruta en la que queremos cambiar permisos y archivos:

cd /var/www/html

Ahora hay que borrar todos los archivos que tengamos en esa carpeta que en ese caso será únicamente index.hmtl:

sudo rm -rf *

Ahora vamos a cambiar los permisos para poder trabajar comodamente:

sudo chown -R traybi:traybi /var/www/html (no pongo el "dolar" en el usuario porque Obsidian lo coge como un carácter especial)

Ahora en el repositorio tenemos que iniciar un repositorio GIT:

git init

Ahora pide que creemos un archivo index.html y le agregemos una estructura:

sudo nano index.html, y añadimos todo la estructura

Una vez hecho tenemos que hacer el commit para mandar estos primeros cambios. Pero primero para hacer el commit tenemos que hacer un:

git add index.html

git commit -m "Añade la bandera inicial (España)"

Ahora tenemos que modificar el archivo y cambiar colores para que sea la de Italia, y después de eso hacer un commit.

Este proceso, lo repetimos con la bandera de Franciaa y Alemania

En el siguiente paso tenemos que hacer lo mismo pero alternando ramas para que cuando abramos el navegador con esa rama puesta se nos muestre la bandera.

git checkout -b "paía"

La "-b" significa que creamos esa rama y a la vez cambiamos a ella.

Ahora tenemos que comprobar con gitk los commits y todas las ramas creadas:

gitk --all

![[Pasted image 20251127111020.png]]

Ahora cremos un nuevo repositorio




