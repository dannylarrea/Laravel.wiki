Creamos un nuevo proyecto de Laravel

> ```composer create-project --prefer-dist laravel/laravel projectLaravel```

**Los siguientes pasos se llevarán acabo dentro del directorio del nuevo proyecto ```/projectLaravel```**

Instalamos Sail

> ```composer require laravel/sail --dev```

Publicamos el fichero ```docker-compose.yml``` en la raíz del proyecto

> ```php artisan sail:install```
PS C:\Users\danny.larrea\Documents\laravel> history

  Id     Duration CommandLine
  --     -------- -----------
   1     2:52.885 composer create-project --prefer-dist laravel/laravel laravel
   2        0.017 cd .\laravel\
   3        8.720 composer require laravel/sail --dev

Si existe algún problema con la creación del fichero ```docker-compose.yml```, podemos crearlo manualmente. El contenido por defecto del fichero ```docker-compose.yml```, para empezar a trabajar, podría ser el siguiente:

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
            healthcheck:
            test: ["CMD", "mysqladmin", "ping"]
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

Finalmente, podemos empezar a visualizar el proyecto. Para iniciar todos los contenedores de Docker en segundo plano, ejecutamos la orden:
> ```sail up -d```

