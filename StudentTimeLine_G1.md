Backend
Dependencias necesarias
PHP >= 7.2.5
composer
Instalación de laravel
Cabe destacar que la instalación de laravel no es necesaria para la ejecución del programa, pero si es necesarios tener las dependencias anterior mencionadas para la ejecución del sistema.
Configuración de variables de entorno
Toda la configuración del sistema de laravel se centra dentro del archivo .env, este archivo no se encuentra en el repositorio dado que se configura para cada servidor por separado, el ejemplo anterior va a contener el que se utilizó para probar el sistema de forma local.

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

Variables de entorno básicas:
APP_NAME= nombre de la aplicación.
APP_ENV= estado del sistema, esto hace referencia si esta en produccion en en fase de programación, valores que puede tomar(production/log).
APP_KEY= Esta clave se genera con el comando php artisan key:generate.
APP_DEBUG= esta variable permite mostrar errores si surgen, valores que puede tomar(true/false), se recomienda dejarlo en true y en la carpeta resource encontrará un archivo con el log de los problemas si es que surgen, esto podría ser de utilidad para el administrador del problema.
APP_URL=aca va la url de la aplicación.

Variables de entorno base de datos:
DB_CONNECTION= determina el gestor de base de datos(mysql/postgres/...)
DB_HOST= ip de la base la base de datos (ruta)
DB_PORT= puerto de la base de datos (3306)
DB_DATABASE= nombre de la base de datos
DB_USERNAME= nombre del usuario que utilizara la aplicación para realizar uso de esta. (se recomienda no utilizar root)
DB_PASSWORD= clave del usuario.

Variables de entorno correo electrónico:
MAIL_MAILER= protocolo de envío de email
MAIL_HOST= protocolo del host
MAIL_PORT= puerto del host
MAIL_USERNAME= correo
MAIL_PASSWORD= clave del correo
MAIL_ENCRYPTION= método de encriptación del correo
MAIL_FROM_ADDRESS= no se utiliza
MAIL_FROM_NAME= no se utiliza

Ayuda para configurar en diferentes proveedores de correos electrónicos
Referencia:https://ourcodeworld.com/articles/read/247/how-to-send-an-email-gmail-outlook-and-zoho-in-laravel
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

Montar el servidor de manera local
Instalar las dependencias php
composer install
Instalar las dependencias js (no lo se si es necesario)
npm install
npm run dev
Crear tablas en la base de datos
php artisan migrate
Ingresar datos a la base de datos
php artisan db:seed
