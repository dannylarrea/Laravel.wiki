**Laravel** proporciona `Sail`, una solución incorporada para ejecutar un proyecto de Laravel usando Docker.

**Docker** es una herramienta para ejecutar aplicaciones y servicios en "contenedores" pequeños y livianos que no interfieren con el software o la configuración instalados en su computadora local. Esto significa que no hay que preocuparse por configurar herramientas de desarrollo complicadas como servidores web y bases de datos en nuestra computadora personal. Para comenzar, solo necesita instalar Docker Desktop.

**Laravel Sail** es una **interfaz de línea de comandos** (CLI) liviana para interactuar con la configuración predeterminada de Docker de Laravel. Sail proporciona un excelente punto de partida para crear una aplicación Laravel usando PHP, MySQL y Redis sin requerir experiencia previa en Docker. En esencia, **Sail** es el archivo **docker-compose.yml** y la secuencia de comandos que se almacenan en la raíz del proyecto de **Laravel**. El script `sail` (o `./vendor/bin/sail`) proporciona una CLI con métodos convenientes para interactuar con los contenedores de Docker definidos por el archivo **docker-compose.yml**.

Una vez habilitado el WSL e instalado Composer, PHP , Ubuntu, Windows Terminal y Docker en nuestro PC Windows, **¿Cómo empiezo un proyecto de Laravel?**

## Crear proyectos de Laravel utilizando Laravel Sail y Docker

Desde la terminal de Visual Studio Code (VSC) ejecutamos:

`composer create-project laravel/laravel example-app`

![Image](https://github.com/dannylarrea/Laravel/blob/main/resources/14.png)

`cd example-app`

![Image](https://github.com/dannylarrea/Laravel/blob/main/resources/15.png)

`composer require laravel/sail --dev`

![Image](https://github.com/dannylarrea/Laravel/blob/main/resources/16.png)


Ahora creamos un archivo **docker-compose.yml** en la raíz de nuestro proyecto y añadimos como contenido las siguientes líneas:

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

![Image](https://github.com/dannylarrea/Laravel/blob/main/resources/18.png)

Esta definición del **docker-compose.yml** descargará las siguientes imágenes:

- image: sail-8.0/app
- image: 'mysql:8.0.4'
- image: phpmyadmin/phpmyadmin

Estas imágenes nos proporcionarán los servicios que necesitamos para correr un proyecto de Laravel.

**Especificaciones posteriores:**

1. Dentro del fichero **docker-compose.yml** se ha de cambiar el nombre de la imagen asociada al servicio **phpmyadmin**:

    `container_name: phpmyadmin` por `container_name: phpmyadmin_example-app # Cambiar example-app por el nombre real del proyecto`

    > Si no se cambia puede ocasionar errores en el momento de levantar el contenedor.

2. Dentro del fichero **.env** se ha de cambiar la variable **DB_HOST**.

    `DB_HOST=127.0.0.1` por `DB_HOST=mysql`

    > Si no se cambia ocasiona errores en el momento de usar la base de datos (localhost:8081).


## Sail: uso de la interfaz de línea de comandos (CLI)

Para ello abrimos **Windows PowerShell** > **Ubuntu-20.04**

![Image](https://github.com/dannylarrea/Laravel/blob/main/resources/10.png)

Una vez situados en la terminal de **Ubuntu-20.04** que se visualiza en la imagen anterior, nos situamos en la raíz del proyecto que queremos virtualizar  (`cd`) y ya podemos empezar a utilizar [Laravel Sail](https://laravel.com/docs/8.x/sail).

- Para iniciar todos los contenedores de Docker en segundo plano, iniciamos Sail en modo "detached" (_separado/segundo plano_):
    
    `sudo ./vendor/bin/sail up -d`

- Para detener todos los contenedores, simplemente presionamos **Control + C** para detener la ejecución del contenedor. O, si los contenedores se ejecutan en segundo plano, puede usar el comando `down`:

    `sudo ./vendor/bin/sail down`


- Para compartir el proyecto, podemos usar el comando `share`. Después de ejecutar este comando, se emitirá una URL random _laravel-sail.site_ que podemos usar para acceder a la aplicación:

    `sudo ./vendor/bin/sail share`


    Si deseamos elegir el subdominio para el sitio compartido, podemos proporcionar la opción `subdomain` al ejecutar el comando `share`:

    `sudo ./vendor/bin/sail share --subdomain=my-sail-site`

- Podemos utilizar los comandos que ya conocemos:

    `php artisan make:model ...`

    `php artisan make: controller ...`

    `php artisan migrate`

    ...

    Para ello tenemos que usar `sudo ./vendor/bin/sail ...` en lugar de `php`. Por ejemplo:

    `sudo ./vendor/bin/sail artisan make:model ... -mcr`

    `sudo ./vendor/bin/sail artisan make: controller ...`
    
    `sudo ./vendor/bin/sail artisan migrate`

    ...

### Errores frecuentes

Si al entrar a localhost:8081 existe algún problema, por ejemplo:

![Image](https://github.com/dannylarrea/Laravel/blob/main/resources/21.png)

Podemos eliminar, **de todos los contenedores (Containers / Apps)**, las imágenes asociadas al **mysql:8.0.4**, por ejemplo:

![Image](https://github.com/dannylarrea/Laravel/blob/main/resources/22.png)

Después eliminamos **la imagen (Images)** asociada al **mysql 8.0.4**:

![Image](https://github.com/dannylarrea/Laravel/blob/main/resources/23.png)

Y volvemos a levantar los servicios asociados al proyecto en el cual estamos trabajando: 

`sudo ./vendor/bin/sail up -d`

Si en este último paso surge algún error, lo conveniente es cerrar la **terminal de Ubuntu-20.04** en la cual estamos trabajando, abrirla nuevamente e intentar levantar los servicios.

`sudo ./vendor/bin/sail up -d`