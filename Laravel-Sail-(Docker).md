### Composer

Instalar Composer: `https://getcomposer.org/download/`

### Creación de un proyecto de Laravel (**desde la terminal de VSC**)

Instalados [PHP](https://windows.php.net/download/) y Composer, se puede crear un nuevo proyecto de Laravel:

```
composer create-project laravel/laravel example-app

cd example-app
```

### Laravel Sail

En esencia, Sail es el archivo **docker-compose.yml** y la secuencia de comandos que se almacenan en la raíz de su proyecto. El script `sail` (o `./vendor/bin/sail`) proporciona una CLI con métodos convenientes para interactuar con los contenedores de Docker definidos por el archivo `docker-compose.yml`.

Laravel Sail es compatible con macOS, Linux y **Windows (a través de WSL2)**.

#### Para usar **Laravel Sail** en **Windows** tendremos que aplicar en nuestros ordenadores Windows la siguiente configuración:

Activar características de Windows
**Panel de control > Programas > Programas y características**
- [x] Plataforma de máquina virtual
- [x] Subsistema de Windows para Linux

![Programas y características](https://github.com/dannylarrea/Laravel/blob/main/resources/Desktop-screenshot.png)

Habilitar el Subsistema de Windows para Linux (**W**indows **S**ubsystem for **L**inux). La forma más sencilla es abrir una terminal de PowerShell como administrador:
![PowerShell](https://github.com/dannylarrea/Laravel/blob/main/resources/2.png)

y ejecutar:

```dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart```

No cerramos la terminal ni reiniciaremos aún

Habilitar la virtualización

Ejecutamos el siguiente comando en la terminal de PowerShell abierta como Admin.

```dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart```

Ahora sí reiniciamos la máquina

Activamos WSL en su versión 2 como predeterminada.

Abrimos otra vez una terminal de PowerShell como administrador y ejecutamos:

```wsl --set-default-version 2```

Veremos un mensaje similar a: "WSL 2 requires an update to its kernel component. For information, please visit https://aka.ms/wsl2kernel". Vamos a la URL y descargamos el paquete siguiendo los pasos del asistente, el típico siguiente – siguiente.

![Image](https://pandorafms.com/blog/wp-content/uploads/2020/11/msedge_ohfI5OFpGm.png)

Descargamos **Ubuntu 20.04 LTS**.

![Image](https://github.com/dannylarrea/Laravel/blob/main/resources/3.png)

Una vez descargado, lo iniciamos y indicamos el nombre y password que tendrá el usuario de la plataforma:

![Ubuntu](https://github.com/dannylarrea/Laravel/blob/main/resources/6.png)

Definición de WSL 2 como versión predeterminada. Ejecutamos el siguiente comando en la PowerSell:

```wsl --set-default-version 2```

#### Si no tenemos la aplicación **Windows Terminal** dentro de nuestro PC, lo instalamos:

![Windows Terminal](https://github.com/dannylarrea/Laravel/blob/main/resources/9.png)

Necesitaremos esta aplicación para ejecutar las ordenes (comandos) de Sail. `sudo ./vendor/bin/sail up -d`, `sudo ./vendor/bin/sail share`, `sudo ./vendor/bin/sail artisan make:controller AuthorController` ...


#### Instalación de Docker

Descargamos Docker desde la web `https://www.docker.com/` y empezamos el proceso de instalación de Docker

![Docker Desktop](https://github.com/dannylarrea/Laravel/blob/main/resources/6.png)

Una vez instalado Docker Desktop, desde el apartado de configuración seleccionamos **WSL Integration** y realizamos el siguiente check

![Image](https://enriquecatala.com/img/posts/createblog/2.png)

### Ejecución de ordenes de Sail

![Image](https://github.com/dannylarrea/Laravel/blob/main/img-CLI.png)

Una vez situados en la terminal de **Ubuntu-20.04** que se visualiza en la imagen anterior, nos situamos en la raíz del proyecto que queremos virtualizar y ya podemos empezar a utilizar [Laravel Sail](https://laravel.com/docs/8.x/sail).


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
networks:
    sail:
        driver: bridge
volumes:
    sailmysql:
        driver: local
```

#### Referencias:
- https://docs.microsoft.com/es-es/windows/wsl/install-win10
- https://pandorafms.com/blog/es/wsl2/
- https://enriquecatala.com/2020/05/28/Creating-my-new-blog-with-Jekyll.html



