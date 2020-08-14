

WIKI 
“Sistema Gestor de Ayudantes”


Frontend
Instalación Local
Para poder montar la parte de Frontend localmente,  supondremos que nuestro proyecto almacenado en GIT está clonado dentro de la carpeta “htdocs” de XAMPP, para poder montarlo localmente. Además, necesitaremos ciertas dependencias instaladas, las que se pueden ver a continuación:

1.1) Node.js
Node.js es una plataforma de ejecución de JavaScript. Para nuestro programa/Página web, es necesario instalar la versión estable de esta (12.18.3 LTS actualmente).
Luego de tener instalado Node.js en nuestro sistema, debemos instalar los paquetes necesarios para que este sea utilizado por nuestro programa.
Dentro de la carpeta “frontend” de nuestro proyecto, debemos ejecutar el siguiente comando:
-	“npm install”

Al terminar la instalación, actualizamos lo que hemos instalado para asegurarnos que no exista ningún error:
-	“npm update” 


Al terminar esto, tendremos todo listo por parte de Frontend, excepto la comunicación con Backend. Para configurar esto, debemos modificar el archivo “index.js” que se encuentra en el directorio “frontend/src/store/index.js”. Dentro de este, debemos modificar la variable “rutaDinamica” por la ruta que tiene nuestro Backend (en este caso de forma local).
Montar Frontend
Montar en servidor AWS
Para instalar el frontend en un servidor de AWS es necesario crear una S3, en primera instancia creamos un bucker rellenando los siguientes datos:

El nombre es el más importante porque se utilizará a continuación, luego de crear el bucket es necesario entrar al apartado de permisos y en bloqueo de acceso público hay que desmarcar el  bloquear todo acceso público:

Luego de esto hay que ir a política de bucket y editar la política ingresando lo siguiente:

Es importante dónde está frontinho2 poner el nombre que puso en el bucket.
Luego de esto es necesario en el proyecto realizar el comando npm run build para crear una carpeta que se llama dist, de esta carpeta es necesario que copie lo de adentro y lo pegue en el bucket:

Para terminar la configuración debe ir al apartado de propiedades y activar el usar este bucket para alojar un sitio web, luego el documento de indice y error hay que colocar index.html.

La url del frontend es el punto de enlace que aparece en la imagen, con esto podrá hacer uso del sistema
Backend

2.1) Dependencias necesarias


2.2) Instalación de laravel


2.3) Configuración de variables de entorno

Toda la configuración del sistema de laravel se encuentra dentro del archivo “.env”, este archivo no se encuentra en el repositorio dado que se configura para cada servidor por separado. El siguiente ejemplo contiene los datos de configuración que se utilizaron para probar el sistema de forma local.

APP_NAME=GestorDeAyudantes
APP_ENV=log
APP_KEY=base64:Bl2v4p6IufSHdp7iZhJZ2YfG9j0UDA87/eQaIDCmVEQ=
APP_DEBUG=true
APP_URL=http://localhost

LOG_CHANNEL=stack

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=backend
DB_USERNAME=root
DB_PASSWORD=

BROADCAST_DRIVER=log
CACHE_DRIVER=file
QUEUE_CONNECTION=sync
SESSION_DRIVER=file
SESSION_LIFETIME=120

REDIS_HOST=127.0.0.1
REDIS_PASSWORD=null
REDIS_PORT=6379

MAIL_DRIVER=smtp
MAIL_HOST=smtp.googlemail.com
MAIL_PORT=465
MAIL_USERNAME=sdiUtalca@gmail.com
MAIL_PASSWORD=nchaxmggghrtmtbd
MAIL_ENCRYPTION=ssl
MAIL_FROM_ADDRESS=sdiUtalca@gmail.com
MAIL_FROM_NAME="${APP_NAME}"

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=

PUSHER_APP_ID=
PUSHER_APP_KEY=
PUSHER_APP_SECRET=
PUSHER_APP_CLUSTER=mt1

MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"

JWT_SECRET=6lIPL4h4jZN1rmlzdJ5wcByzaYVy1HDCWxascNfUrrBkJtvSTPczMzJETtE2b6bv

2.3.1) Variables de entorno básicas
APP_NAME= nombre de la aplicación.
APP_ENV= estado del sistema, esto hace referencia si está en producción en en fase de programación, valores que puede tomar(production/log).
APP_KEY= Esta clave se genera con el comando php artisan key:generate.
APP_DEBUG= esta variable permite mostrar errores si surgen, valores que puede tomar(true/false), se recomienda dejarlo en true y en la carpeta resource encontrará un archivo con el log de los problemas si es que surgen, esto podría ser de utilidad para el administrador del problema.
APP_URL=aca va la url de la aplicación.

2.3.2) Variables de entorno base de datos:
DB_CONNECTION= determina el gestor de base de datos(mysql/postgres/...)
DB_HOST= ip de la base la base de datos (ruta)
DB_PORT= puerto de la base de datos (3306)
DB_DATABASE= nombre de la base de datos
DB_USERNAME= nombre del usuario que utilizara la aplicación para realizar uso de esta. (se recomienda no utilizar root)
DB_PASSWORD= clave del usuario.
2.3.3) Variables de entorno correo electrónico

MAIL_MAILER= protocolo de envío de email
MAIL_HOST= protocolo del host
MAIL_PORT= puerto del host
MAIL_USERNAME= correo
MAIL_PASSWORD= clave del correo
MAIL_ENCRYPTION= método de encriptación del correo
MAIL_FROM_ADDRESS= no se utiliza
MAIL_FROM_NAME= no se utiliza

2.3.4) Ayuda para configurar en diferentes proveedores de correos electrónicos

Referencia: https://ourcodeworld.com/articles/read/247/how-to-send-an-email-gmail-outlook-and-zoho-in-laravel

Gmail
MAIL_DRIVER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=465
MAIL_USERNAME=MyGoogleAccount
MAIL_PASSWORD=MyGooglePassword
MAIL_ENCRYPTION=ssl

Outlok
MAIL_DRIVER=smtp
MAIL_HOST=smtp-mail.outlook.com
MAIL_PORT=587
MAIL_USERNAME=MyOutlookAccount
MAIL_PASSWORD=MyOutlookPassword
MAIL_ENCRYPTION=tls

Zoho
MAIL_DRIVER=smtp
MAIL_HOST=smtp.zoho.com
MAIL_PORT=465
MAIL_USERNAME=MyZohoEmail
MAIL_PASSWORD=MyZohoPassword
MAIL_ENCRYPTION=ssl

2.4) Montar el servidor de manera local
2.4.1) Instalar las dependencias php
Para la instalación de laravel en primera instancia usted necesita instalar las siguientes dependencias:
 
PHP >= 7.4 o superior
BCMath PHP Extension
Ctype PHP Extension
Fileinfo PHP extension
JSON PHP Extension
Mbstring PHP Extension
OpenSSL PHP Extension
PDO PHP Extension
Tokenizer PHP Extension
XML PHP Extension

Esto se puede agilizar con la instalación de xampp en su computadora que puede simular el ambiente de un servidor.
2.4.2) Instalación de composer
Si se instala en windows debe descargar el composer_Setup.exe que se encuentra en la página inicial o en linux seguir los pasos que se utilizaron en el servidor online.

2.4.3) Base de datos

Para trabajar con base de datos usted en primera instancia debe instalar una herramienta de base de datos y crear una, luego de esto en el archivo .env la sección de base de datos debe indicar:
DB_CONNECTION= sistema de gestión base de datos
DB_HOST=punto de enlace
DB_PORT=puerto de enlace
DB_DATABASE=nombre de la base de datos
DB_USERNAME=nombre de usuario
DB_PASSWORD=clave del usuario

Luego de configurar este archivo puede utilizar el siguiente comando para crear las tablas en la base de datos:
php artisan migrate

Nota: es importante mencionar que para utilizar este comando debe estar dentro de la carpeta de backend.

Luego de esto esto tiene que realizar el siguiente comando:

php artisan db:seed
Este comando permite el ingreso de los permisos del sistema, con esto se hace correcto el manejo de rutas en el sistema de backend.

Para ejecutar el sistema solamente debe utilizar el siguiente comando:
php artisan serve
Esto permite simular el servicio de backend de manera local.

2.5) Montar el servidor en AWS
Para montar el servidor en AWS es necesario en primer lugar crear una instancia con ubuntu, en mi caso se utilizo ubuntu server 20.04, es necesario que al momento de configurarla se abra el puerto 80 y 8080 para permitir el funcionamiento del protocolo http y https.
2.5.1)  Instalar las dependencias php
Dentro de la máquina de ubuntu es necesario actualizar el sistema con:

sudo apt-get update
sudo apt-get upgrade
sudo apt-get update

Luego de esto usted necesita instalar las siguientes dependencias:
PHP >= 7.4 o superior
BCMath PHP Extension
Ctype PHP Extension
Fileinfo PHP extension
JSON PHP Extension
Mbstring PHP Extension
OpenSSL PHP Extension
PDO PHP Extension
Tokenizer PHP Extension
XML PHP Extension

Los comandos necesarios para realizar esto son los siguientes:
sudo apt-get install apache2
sudo apt-get install php7.4
sudo apt-get install libapache2-mod-php
sudo apt-get install unzip
sudo apt-get install php7.4-zip
sudo apt-get install php7.4-mysql
sudo apt-get install php7.4-gd
sudo apt-get install php7.4-bcmath
sudo apt-get install php7.4-mbstring
sudo apt-get install php7.4-curl
sudo service apache 2 restart
sudo a2enmod rewrite
sudo service apache 2 restart

Luego de esto es necesario configurar 2 archivos de configuración de apache para poder mostrar el backend:
sudo nano /etc/apache2/apache2.conf



sudo nano /etc/apache2/sites-enabled/000-default.conf

2.5.2) Instalación de composer
Para la instalación de composer es necesario realizar los siguientes comandos:

php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('sha384', 'composer-setup.php') === 'e5325b19b381bfd88ce90a5ddb7823406b2a38cff6bb704b0acc289a09c8128d4a8ce2bbafcd1fcbdc38666422fe2806') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php composer-setup.php
php -r "unlink('composer-setup.php');"
mv composer.phar /usr/local/bin/composer
2.5.3) Descargar el proyecto
Para obtener el proyecto es necesario instalar git pero en amazon web service viene incluido, con esto solamente se utiliza el siguiente comando para la descarga:
wget https://github.com/lgsilvestre/StudentTimeLine_G1/archive/master.zip
Luego de descargarlo es necesario descomprimirlo:
unzip StudentTimeLine_G1.zip
Para finalizar es necesario configurar las variables de entorno y los paquetes para ejecutarse, en primera instancia utilice el siguiente comando:
composer install

2.5.4) Base de datos
Para trabajar con base de datos usted en primera instancia debe instalar una RDS en AWS, esta debe tener las siguientes características:
Standard create
MariaDB
Templates Free tier
Cualquier nombre, usuario y password
En connectivity el publicly accessible debe estar en yes

Al finalizar la instalación debe tener el siguiente puerto de enlace:


Entonces lo siguiente que queda por hacer es configurar el archivo .env que copiamos el .env.example:

DB_CONNECTION= sistema de gestión base de datos (mysql)
DB_HOST=punto de enlace (endpoint)
DB_PORT=puerto de enlace (3306)
DB_DATABASE=nombre de la base de datos
DB_USERNAME=nombre de usuario
DB_PASSWORD=clave del usuario

Con esto el sistema debe estar funcionando.
