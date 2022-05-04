# Windows Subsystem for Linux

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

En caso de al iniciar la distribución instalada informa el siguiente error, debemos seguir los pasos de abajo. 

![Screen Shot 2022-03-31 at 12 55 21 PM](https://user-images.githubusercontent.com/1918392/161098571-bc91e1a0-7c14-4ead-a60c-6a9f1761e509.png)

Descargamos el ejecutable del siguiente link [NoLsp.exe](http://www.proxifier.com/tmp/Test20200228/NoLsp.exe). Desde la consola, como Administrador, ejecutamos `NoLsp.exe C:\Windows\system32\wsl.exe` y luego ejecutamos nuevamente el comando `wsl`.

**Referencias**: [https://wangyj.medium.com/the-solution-to-wsl-error-the-attempted-operation-is-not-supported-for-the-type-of-object-aa559854d1e3](https://wangyj.medium.com/the-solution-to-wsl-error-the-attempted-operation-is-not-supported-for-the-type-of-object-aa559854d1e3)

# Instalación de Docker

En caso de estar dentro de una red corporativa, primero debemos actualizar los servidores de nombre de dominio del archivo `resolv.conf`. Si no es el caso, seguimos con la siguiente sección. 

## Configuración del DNS, Proxy y Gateway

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

El siguiente paso es ejecutar desde la consola con `source $HOME/.bashrc`. Salimos del wsl con el comando `logout`. Desde la consola de windows ejecutamos `wsl --shutdown` para reiniciar el ubuntu. Lo levantamos nuevamente con `wsl` y seguimos con la siguiente sección.

## Instalación de Docker 

En caso de tener habilitado un firewall de un antivirus de windows como ser _Symantec Endpoint Protection_ debemos deshabilitarlo yendo a `Network and Host Exploit Mitigation Settings` y sacar el chechbox que dice `Enable Firewall`.

![Screen Shot 2022-03-31 at 10 09 16 AM](https://user-images.githubusercontent.com/1918392/161062448-fe201a1f-79ea-43c6-8e9e-bcf567b153a9.png)

Deshabilitado el firewall, levantamos nuevamente la distribución de Ubuntu con `wsl` y a continuación ejecutamos `sudo apt-get update` y `sudo apt-get install docker.io -y` para instalarlo. 

```console
PS C:\Users\e216108> wsl
Welcome to Ubuntu 20.04.4 LTS (GNU/Linux 5.10.16.3-microsoft-standard-WSL2 x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Thu Mar 31 10:16:41 -03 2022

  System load:  0.0                Processes:             8
  Usage of /:   1.3% of 250.98GB   Users logged in:       0
  Memory usage: 0%                 IPv4 address for eth0: 172.25.114.166
  Swap usage:   0%

44 updates can be applied immediately.
23 of these updates are standard security updates.
To see these additional updates run: apt list --upgradable



This message is shown once a day. To disable it please create the
/home/lstabile/.hushlogin file.
lstabile@T0300242:/mnt/c/Users/e216108$
lstabile@T0300242:/mnt/c/Users/e216108$ sudo apt-get update
[sudo] password for lstabile:
Hit:1 http://archive.ubuntu.com/ubuntu focal InRelease
Get:2 http://security.ubuntu.com/ubuntu focal-security InRelease [114 kB]
...
lstabile@T8100242:/mnt/c/Users/e216108$ sudo apt-get install docker.io -y
...
lstabile@T0300242:/mnt/c/Users/e216108$
```

En caso de fallar el comando `sudo apt-get update`, forzamos que utilice el proxy `sudo apt-get -o Acquire::http::proxy="http://USUARIO:PASSWORD@proxy.in.iantel.com.uy:80/" install docker.io -y`.

A continuación habilitamos el inicio automático del demonio de docker en wsl2 y agregamos al final del archivo, donde $USER debemos cambiarlo por el nombre del usuario de linux en wsl.

```console
lstabile@T0300242:/mnt/c/$ sudo visudo
```

```shell
$USER ALL=(ALL) NOPASSWD: /usr/bin/dockerd
```

Iniciamos el demonio por defecto. Ejecutamos `sudo nano $HOME/.bashrc` y le agregamos el siguiente contenido al final del archivo.

```shell
# Start Docker daemon automatically when logging in if not running.
RUNNING=`ps aux | grep dockerd | grep -v grep`
if [ -z "$RUNNING" ]; then
 sudo dockerd > /dev/null 2>&1 &
 disown
fi
```

Agregamos al usuario al grupo de docker (Importante: sustituir $USER por el usuario de linux en wsl).

```console
lstabile@T0300242:/mnt/c/$ sudo usermod -aG docker $USER
```

## Autenticación en Docker corporativo.

Para autenticarnos debemos hacer login mediante el comando:

```console
lstabile@T0300242:/mnt/c/$ docker login registry.in.iantel.com.uy:443
```

Si al intentar autenticarnos nos muestra el siguiente error:

```console
Error response from daemon: Get https://registry.in.iantel.com.uy:443/v2/: x509: certificate signed by unknown authority
```

Debemos confiar en el certificado. Lo hacemos de forma manual descargando el certificado del link [Certificado](https://corp.antel.com.uy/wiki/download/attachments/634880138/registryiniantelcomuy.crt?version=1&modificationDate=1557162090485&api=v2). Lo copiamos en la carpeta `/usr/local/share/ca-certificates/` y ejecutamos `update-ca-certificates`. 

Luego lo agregamos al archivo `/etc/docker/daemon.json` el siguiente el siguiente atributo.

```json
{
    "insecure-registries": ["registry.in.iantel.com.uy:443"]
}
```

Finalmente reiniciamos el servidor de Docker para que tome el cambio con el comando a continuación.

```console
lstabile@T0300242:/mnt/c/$ systemctl restart docker
```

A continuación probamos descargar la imagen de sonarqube y levantarla.


```console
lstabile@T0300242:/mnt/c/$ docker pull sonarqube
...

```
