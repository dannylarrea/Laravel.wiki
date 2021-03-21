### Laravel Sail

En esencia, **Sail** es el archivo **docker-compose.yml** y la secuencia de comandos que se almacenan en la raíz del proyecto de **Laravel**. El script `sail` (o `./vendor/bin/sail`) proporciona una CLI con métodos convenientes para interactuar con los contenedores de Docker definidos por el archivo **docker-compose.yml**.

Laravel Sail es compatible con macOS, Linux y Windows (a través de WSL2).

Necesitaremos tener instalados/configurados, dentro de nuestro PC, los siguientes elementos:
1. Composer y PHP
2. Configurar Windows para usar Sail
3. Ubuntu 20.04 LTS
4. Windows Terminal
5. Docker

### Composer y PHP

Instalar Composer: [https://getcomposer.org/download/](https://getcomposer.org/download/) y [PHP](https://windows.php.net/download/). Este último recurso, a estas alturas del curso, ya suele estar instalado. Se puede observar la versión ejecutando: `php --version`.


### Para usar **Laravel Sail** en **Windows** tendremos que configurarlos previamente

Activar características de Windows:
**Panel de control > Programas > Programas y características**
- [x] Plataforma de máquina virtual
- [x] Subsistema de Windows para Linux

![Programas y características](https://github.com/dannylarrea/Laravel/blob/main/resources/Desktop-screenshot.png)

**Habilitar el Subsistema de Windows para Linux (**W**indows **S**ubsystem for **L**inux).** La forma más sencilla es abrir una terminal de PowerShell como administrador:
![PowerShell](https://github.com/dannylarrea/Laravel/blob/main/resources/2.png)

y ejecutar:

```dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart```

No cerramos la terminal ni reiniciaremos aún.

**Habilitar la virtualización.** Ejecutamos el siguiente comando en la terminal de PowerShell abierta como Admin.

```dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart```

Ahora sí reiniciamos la máquina.

**Activamos WSL en su versión 2 como predeterminada.** Abrimos otra vez una terminal de PowerShell como administrador y ejecutamos:

```wsl --set-default-version 2```

Veremos un mensaje similar a: "_WSL 2 requires an update to its kernel component. For information, please visit https://aka.ms/wsl2kernel_". Vamos a la URL y descargamos el paquete siguiendo los pasos del asistente, el típico siguiente – siguiente.

![Image](https://pandorafms.com/blog/wp-content/uploads/2020/11/msedge_ohfI5OFpGm.png)

### Ubuntu 20.04 LTS

Descargamos **Ubuntu 20.04 LTS** de Microsoft Store.

![Image](https://github.com/dannylarrea/Laravel/blob/main/resources/3.png)

Una vez descargado, lo iniciamos y indicamos **username** y **password**:

![Ubuntu](https://github.com/dannylarrea/Laravel/blob/main/resources/4.png)

**Definición de WSL 2 como versión predeterminada.** Ejecutamos el siguiente comando en la PowerSell:

```wsl --set-default-version 2```

### Windows Terminal

Si no tenemos la aplicación **Windows Terminal** dentro de nuestro PC, la instalamos:

![Windows Terminal](https://github.com/dannylarrea/Laravel/blob/main/resources/9.png)

Necesitaremos esta aplicación para ejecutar las ordenes de Sail, por ejemplo: `sudo ./vendor/bin/sail up -d`, `sudo ./vendor/bin/sail share`, `sudo ./vendor/bin/sail artisan make:controller RandomController`, ...


### Instalación de Docker

Descargamos Docker desde la web https://www.docker.com/ y empezamos el proceso de instalación:

![Docker Desktop](https://github.com/dannylarrea/Laravel/blob/main/resources/8.png)

Una vez instalado **Docker Desktop**, abrimos el apartado de configuración seleccionamos **WSL Integration** y asignamos el siguiente check:

![Image](https://github.com/dannylarrea/Laravel/blob/main/resources/12.png)

### Referencias:
- https://docs.microsoft.com/es-es/windows/wsl/install-win10
- https://pandorafms.com/blog/es/wsl2/
- https://enriquecatala.com/2020/05/28/Creating-my-new-blog-with-Jekyll.html