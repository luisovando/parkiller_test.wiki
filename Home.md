# Parkiller Demo

## Configuración
* Cliente Web
En js/config.js se puede editar la url SERVER_TEST_PRODUCTION o SERVER_TEST_LOCAL segun sea el caso de prueba.
En CURRENT_SERVER_TYPE Se establece el tipo de entorno, por defecto es local.

* API REST
Es necesario crear un virtualhost en caso de utilizar apache o nginx Ej http://api.parkillerdemo.app este mismo es el que deberá ir en la configuración del cliente para que exista la conexión entre ambos.

* Bases de datos
Crear una base de datos llamada parkiller y ejecutar las migraciones que incluye el proyecto con el comando **php artisan migrate**
