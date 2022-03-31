## Instalación de Docker Engine y Docker Compose en Windows sin Docker Desktop

### Windows Subsystem for Linux

La idea de esa sección es instalar _Docker Engine_ sin _Docker Desktop_. Lo primeros que debemos hacer es instalar _wsl_ (Windows Subsystem for Linux) siguiendo los pasos que se muestran en el link [https://docs.microsoft.com/en-us/windows/wsl/install](https://docs.microsoft.com/en-us/windows/wsl/install).

A continuación abrimos una terminal _Power Shell_ como _Administrador_ y ejecutamos `wsl -l -v` para ver las distribuciones instaladas

```console
PS C:\> wsl -l -v
  NAME      STATE           VERSION
* Ubuntu    Running         2
```

En caso de no tener ninguna distribución, vemos las disponibles con `wsl -l --online` e instalamos una con `wsl --install -d DISTRIBUCION`. Por ejemplo `Ubuntu`.

```console
PS C:\> wsl --install -d Ubuntu
```

Luego ejecutamos los siguientes comandos para establecer WSL2 y la distribución Ubuntu por defecto respectivamente.

```console
PS C:\> wsl --set-default-version 2
PS C:\> wsl --set-default Ubuntu
PS C:\> wsl --set-version Ubuntu 2
```

Luego lo iniciamos con `wsl` o `wsl -d Ubuntu`.

```console
PS C:\> wsl
Welcome to Ubuntu 20.04.4 LTS (GNU/Linux 5.10.16.3-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Wed Mar 30 14:52:36 -03 2022

  System load:  0.0                Processes:                21
  Usage of /:   1.3% of 250.98GB   Users logged in:          0
  Memory usage: 13%                IPv4 address for docker0: 172.17.0.1
  Swap usage:   0%                 IPv4 address for eth0:    172.25.117.97

  => There are 4 zombie processes.

44 updates can be applied immediately.
23 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable

This message is shown once a day. To disable it please create the
/home/lstabile/.hushlogin file.
lstabile@T0300242:/mnt/c$
```

### Instalación de Docker

En caso de estar dentro de una red corporativa, primero debemos actualizar los servidores de nombre de dominio del archivo `resolv.conf`. Si no es el caso, seguimos con la siguiente sección. 

#### Configuración del DNS, Proxy y Gateway

```console
# Eliminamos el archivo de configuración del DNS
lstabile@T0300242:/mnt/c$ sudo rm /etc/resolv.conf

# Abrir un editor de texto
lstabile@T0300242:/mnt/c$ sudo nano /etc/resolv.conf
```

Agregamos las siguientes líneas en el archivo y guardamos.

```console
domain net.in.iantel.com.uy
nameserver 10.34.16.3
nameserver 10.34.16.4

search net.in.iantel.com.uy in.iantel.com.uy
```

Para que el archivo mismo no se autogenere debemos agregar la siguiente contenido al archivo `/etc/wsl.conf`.

```console
[network]
generateResolvConf = false
```

Una vez actualizado el archivo de configuración del DNS, agregamos los proxies en el archivo `$HOME/.bashrc`. 

```console
lstabile@T0300242:/mnt/c$ nano $HOME/.bashrc
```

Agregamos al final el siguiente contenido.

```console
export HTTP_PROXY='http://vmlx-k8sm-mdm-prod.in.iantel.com.uy:30128'
export HTTPS_PROXY='http://vmlx-k8sm-mdm-prod.in.iantel.com.uy:30128'

export NO_PROXY='10.*,intranet.*,*.in.iantel.com.uy,192.*'
```

El siguiente paso es ejecutar desde la consola con `source $HOME/.bashrc`. Salimos del wsl con el comando `logout`. Desde la consola de windows ejecutamos wsl `--shutdown` para reiniciar el ubuntu. Lo levantamos nuevamente con `wsl` y seguimos con la siguiente sección.

#### Instalación de Docker 



