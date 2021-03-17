## Instalación Via Composer

Instalar Composer: `https://getcomposer.org/download/`

## Creación de un proyecto de Laravel (**desde la terminal de VSC**)

```
composer create-project laravel/laravel example-app

cd example-app
```

## Usar Laravel Sail en Windows


# Instalación Docker
Descargamos Docker desde https://www.docker.com/ get-started
Laravel Sail is a light-weight command-line interface for interacting with Laravel's default Docker development environment. Sail provides a great starting point for building a Laravel application using PHP, MySQL, and Redis without requiring prior Docker experience. https://laravel.com/docs/8.x/sail

**docker-compose.yml** file in Laravel project:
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
            - redis
            # - selenium
    # selenium:
    #     image: 'selenium/standalone-chrome'
    #     volumes:
    #         - '/dev/shm:/dev/shm'
    #     networks:
    #         - sail
    #     depends_on:
    #         - laravel.test
    mysql:
        image: 'mysql:8.0'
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

    redis:
        image: 'redis:alpine'
        ports:
            - '${FORWARD_REDIS_PORT:-6379}:6379'
        volumes:
            - 'sailredis:/data'
        networks:
            - sail
    # memcached:
    #     image: 'memcached:alpine'
    #     ports:
    #         - '11211:11211'
    #     networks:
    #         - sail
    mailhog:
        image: 'mailhog/mailhog:latest'
        ports:
            - 1025:1025
            - 8025:8025
        networks:
            - sail
networks:
    sail:
        driver: bridge
volumes:
    sailmysql:
        driver: local
    sailredis:
        driver: local
```
Important: add in ```.env``` file: ```DB_HOST=blog_mysql_1```

Push a image to docker hub:
```
[MacBook-Air-de-Danny:~/Documents/Laravel/blog] danny% docker login  Authenticating with existing credentials...
Login Succeeded
[MacBook-Air-de-Danny:~/Documents/Laravel/blog] danny% docker tag sail-8.0/app dannylarrea/blog:v1
[MacBook-Air-de-Danny:~/Documents/Laravel/blog] danny% docker push dannylarrea/blog:v1

// Otras ejecuciones
docker tag sail-8.0/app dannylarrea/blog:sail-8.0
docker push dannylarrea/blog:sail-8.0
docker tag mysql:8.0 dannylarrea/blog:mysql
docker push dannylarrea/blog:mysql
docker tag phpmyadmin/phpmyadmin dannylarrea/blog:phpmyadmin/phpmyadmin
docker tag phpmyadmin/phpmyadmin dannylarrea/blog:phpmyadmin
docker push dannylarrea/blog:phpmyadmin
docker tag redis:alpine dannylarrea/blog:redis
docker push dannylarrea/blog:redis
docker tag mailhog/mailhog dannylarrea/blog:mailhog
docker push dannylarrea/blog:mailhog
```

# Usar Laravel Sail en Windows (2021)
### Activar características de Windows
**Panel de control > Programas > Programas y características**
- [x] Plataforma de máquina virtual
- [x] Subsistema de Windows para Linux

### Desplegar WSL2
1. Habilitar WSL en nuestro sistema.

La forma más sencilla es abrir una terminal de PowerShell como administrador y ejecutar:

```dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart```

No cerramos la terminal ni reiniciaremos aún.

2. Habilitar la virtualización.

Ejecutamos el siguiente comando en la terminal de PowerShell abierta como Admin.

```dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart```

Ahora sí reiniciamos la máquina.

3. Activamos WSL en su versión 2 como predeterminada.

Abrimos otra vez una terminal de PowerShell como administrador y ejecutamos:

```wsl --set-default-version 2```

Veremos un mensaje similar a: "WSL 2 requires an update to its kernel component. For information, please visit https://aka.ms/wsl2kernel". Vamos a la URL y descargamos el paquete siguiendo los pasos del asistente, el típico siguiente – siguiente.

![Image](https://pandorafms.com/blog/wp-content/uploads/2020/11/msedge_ohfI5OFpGm.png)

4. Descargamos **Ubuntu 20.04 LTS**.

![Image](https://pandorafms.com/blog/wp-content/uploads/2020/11/ApplicationFrameHost_uaQHv3GwZH.png)

5. Definición de WSL 2 como versión predeterminada. Ejecutamos el siguiente comando en la PowerSell:

```wsl --set-default-version 2```

### Configuración de WSL Integration desde el Dashboard de Docker

![Image](https://enriquecatala.com/img/posts/createblog/2.png)

### Ejecución de ordenes de Sail

![Image](https://github.com/dannylarrea/Laravel/blob/main/img-CLI.png)

Una vez situados en la terminal de **Ubuntu-20.04** que se visualiza en la imagen anterior, nos situamos en la raíz del proyecto que queremos virtualizar y ya podemos empezar a utilizar [Laravel Sail](https://laravel.com/docs/8.x/sail).

#### Referencias:
- https://docs.microsoft.com/es-es/windows/wsl/install-win10
- https://pandorafms.com/blog/es/wsl2/
- https://enriquecatala.com/2020/05/28/Creating-my-new-blog-with-Jekyll.html



