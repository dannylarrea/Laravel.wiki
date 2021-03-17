## Instalación Via Composer

Instalar Composer: `https://getcomposer.org/download/`

## Creación de un proyecto de Laravel (**desde la terminal de VSC**)

```
composer create-project laravel/laravel example-app

cd example-app
```

## Laravel Sail en Windows

Activar características de Windows
**Panel de control > Programas > Programas y características**
- [x] Plataforma de máquina virtual
- [x] Subsistema de Windows para Linux

Desplegar WSL2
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



