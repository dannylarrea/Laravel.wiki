**Laravel** proporciona `Sail`, una solución incorporada para ejecutar un proyecto de Laravel usando Docker.

**Docker** es una herramienta para ejecutar aplicaciones y servicios en "contenedores" pequeños y livianos que no interfieren con el software o la configuración instalados en su computadora local. Esto significa que no hay que preocuparse por configurar herramientas de desarrollo complicadas como servidores web y bases de datos en nuestra computadora personal. Para comenzar, solo necesita instalar Docker Desktop.

**Laravel Sail** es una **interfaz de línea de comandos** (CLI) liviana para interactuar con la configuración predeterminada de Docker de Laravel. Sail proporciona un excelente punto de partida para crear una aplicación Laravel usando PHP, MySQL y Redis sin requerir experiencia previa en Docker. En esencia, **Sail** es el archivo **docker-compose.yml** y la secuencia de comandos que se almacenan en la raíz del proyecto de **Laravel**. El script `sail` (o `./vendor/bin/sail`) proporciona una CLI con métodos convenientes para interactuar con los contenedores de Docker definidos por el archivo **docker-compose.yml**.

Una vez habilitado el WSL e instalado Composer, PHP , Ubuntu, Windows Terminal y Docker en nuestro PC Windows, **¿Cómo empiezo un proyecto de Laravel?**

### Crear proyectos de Laravel utilizando Laravel Sail y Docker

Creación de un nuevo proyecto de Laravel (**desde la terminal de VSC**)

Instalados [PHP](https://windows.php.net/download/) y Composer, se puede crear un nuevo proyecto de Laravel:

```
composer create-project laravel/laravel example-app

cd example-app
```


### Ejecución de ordenes de Sail

![Image](https://github.com/dannylarrea/Laravel/blob/main/img-CLI.png)

Una vez situados en la terminal de **Ubuntu-20.04** que se visualiza en la imagen anterior, nos situamos en la raíz del proyecto que queremos virtualizar y ya podemos empezar a utilizar [Laravel Sail](https://laravel.com/docs/8.x/sail).

> Creamos un archivo `docker-compose.yml` en la raíz de nuestro proyecto y procedemos a asignarle el siguiente contenido:

```
# For more information: https://laravel.com/docs/sail
version: '3'
services:
    laravel.test:
        build:
            context: ./vendor/laravel/sail/runtimes/8.0
            dockerfile: Dockerfile
            args:
                WWWGROUP: '${WWWGROUP}'
        image: sail-8.0/app
        ports:
            - '${APP_PORT:-80}:80'
        environment:
            WWWUSER: '${WWWUSER}'
            LARAVEL_SAIL: 1
        volumes:
            - '.:/var/www/html'
        networks:
            - sail
        depends_on:
            - mysql
    mysql:
        image: 'mysql:8.0.4'
        ports:
            - '${FORWARD_DB_PORT:-3306}:3306'
        environment:
            MYSQL_ROOT_PASSWORD: '${DB_PASSWORD}'
            MYSQL_DATABASE: '${DB_DATABASE}'
            MYSQL_USER: '${DB_USERNAME}'
            MYSQL_PASSWORD: '${DB_PASSWORD}'
            MYSQL_ALLOW_EMPTY_PASSWORD: 'yes'
        volumes:
            - 'sailmysql:/var/lib/mysql'
        networks:
            - sail
    phpmyadmin:
        image: phpmyadmin/phpmyadmin
        restart: always
        container_name: phpmyadmin
        depends_on:
            - mysql
        ports:
            - "8081:80"
        environment:
            MYSQL_USERNAME: "${DB_USERNAME}"
            MYSQL_ROOT_PASSWORD: "${DB_PASSWORD}"
            PMA_HOST: mysql
        networks:
            - sail
networks:
    sail:
        driver: bridge
volumes:
    sailmysql:
        driver: local
```
