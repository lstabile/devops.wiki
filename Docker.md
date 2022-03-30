# Introducción

Docker es un software que permite ejecutar contentedores a partir de imágenes. Esto permite distribuir aplicaciones de forma más sencilla dado que toda la configuración necesaria para correr las mismas se encuentran en la imagen, la cual obviamente puede ser parametrizada. 

Es una tendencia que se usa muchísimo ahora. Las compañías, independiente del tamañao están usando muchísimo esta tecnología para administrar toda su infraestructura, ya sea para usarlo en una _cloud_ o _on premise_ porque facilita muchísimo el trabajo, la gestión de la infraestructura y la entrega de las aplicaciones. Para iniciar vamos a instalarlo.

# Instalación

## Instalación de Docker Engine y Docker Compose en Linux

Vamos a realizar la instalación de Docker Engine y Docker Compose (que nos va a servir para hacer orquestaciones) en una máquina con sistema operativo Linux y distribución Ubuntu según la documentación oficial publicada en el siguiente enlace [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/). 

Como vemos en la documentación oficial, podríamos descargarnos los binarios e instalarlo manual o actualizar el respositorio e instalarlo desde la consola. Vamos a hacerlo desde la consola que es la manera más sencilla para hacerlo desde Ubuntu. Seguimos los siguientes pasos:

#### Actualización del repositorio
1. Actualizamos la lista de paquetes de `apt`e instalamos paquetes para permitir a `apt` usar respositorios con HTTPS:

```console
lstabile@vmhlx-uda-prod:~$ sudo apt-get update
...
lstabile@vmhlx-uda-prod:~$ sudo apt-get install \
     ca-certificates \
     curl \
     gnupg \
     lsb-release
Reading package lists... Done
Building dependency tree
Reading state information... Done
```

2. Agregamos la clave oficial GPG de Docker (GPG is the tool used in secure apt to sign files and check their signatures) utilizando las utilidades que descargamos con el comando anterior. Esto es para que nuestro sistema operativo pueda confiar en el repositorio que vamos a agregar luego.

```console
lstabile@vmhlx-uda-prod:~$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
```

3. A continuación agregamos el respositorio 

```console
lstabile@vmhlx-uda-prod:~$ echo \
   "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
   $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

#### Instalar Docker Engine

1. Actuaizamos la los índices de los respositorio de `apt` e instalamos la última versión de Docker Engine y containerd. 

```console
lstabile@vmhlx-uda-prod:~$ sudo apt-get update
...
lstabile@vmhlx-uda-prod:~$ sudo apt-get install docker-ce docker-ce-cli containerd.io
```

**Referencias:** [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)

## Instalación de Docker Engine y Docker Compose en Mac

Si bien la opción más sencilla es instalar _Docker Desktop_, la misma consume demasiado recursos y por esa razón veremos otra alternativa. En primer lugar vamos a desinstalar _Docker Desktop_ con `brew uninstall docker`. 

### Instalar Hyperkit
El siguiente paso es instalar `hyperkit`. Lo hacemos con `brew install hyperkit`. Ejecutamos `hyperkit -v` para chequear que el mismo se ha instalado correctamente.

```console
lulu:~ lstabile$ hyperkit -v
hyperkit: 0.20200908

Homepage: https://github.com/docker/hyperkit
License: BSD
```

### Instalar Docker CLI

Para instalar _Docker CLI_ ejecutamos `brew install docker`. Este comando no instalará Docker daemon (`dockerd`). Podemos chequearlo ejecutando `docker info`. 

```console
lulu:~ lstabile$ brew install docker
...
lulu:~ lstabile$ docker info
Client:
 Context:    default
 Debug Mode: false

Server:
ERROR: Cannot connect to the Docker daemon at unix:///var/run/docker.sock. Is the docker daemon running?
errors pretty printing info
```

**Referencias**: [https://itnext.io/goodbye-docker-desktop-hello-minikube-3649f2a1c469](https://itnext.io/goodbye-docker-desktop-hello-minikube-3649f2a1c469)

### Docker Engine con Minikube
#### Instalamos Kubectl

Instalamos `kubectl` y chequeamos con `kubectl version --client`. 

```console
lulu:~ lstabile$ brew install kubectl

==> Cloning https://github.com/kubernetes/kubernetes.git
Updating /Users/lstabile/Library/Caches/Homebrew/kubernetes-cli--git
==> Checking out tag v1.23.5
HEAD is now at c285e781331 Release commit for Kubernetes v1.23.5
HEAD is now at c285e781331 Release commit for Kubernetes v1.23.5
==> make WHAT=cmd/kubectl
==> hack/update-generated-docs.sh
==> Caveats
Bash completion has been installed to:
  /usr/local/etc/bash_completion.d
==> Summary
🍺  /usr/local/Cellar/kubernetes-cli/1.23.5: 227 files, 54.3MB, built in 17 minutes 47 seconds
==> Running `brew cleanup kubernetes-cli`...
Disable this behaviour by setting HOMEBREW_NO_INSTALL_CLEANUP.
Hide these hints with HOMEBREW_NO_ENV_HINTS (see `man brew`).
Removing: /usr/local/Cellar/kubernetes-cli/1.23.4... (227 files, 56.8MB)
lulu:~ lstabile$ kubectl version --client
Client Version: version.Info{Major:"1", Minor:"23", GitVersion:"v1.23.5", GitCommit:"c285e781331a3785a7f436042c65c5641ce8a9e9", GitTreeState:"clean", BuildDate:"2022-03-16T15:51:05Z", GoVersion:"go1.18", Compiler:"gc", Platform:"darwin/amd64"}
```

#### Instalamos Minikube (y el demonio de Docker)

Con Hyperkit desplegado, estamos prontos para desplegar el cluster de Kubernetes y en el proceso obtener el dominio de Docker. Instalamos `minikube`, un cluster de Kubernetes liviano para desarrollo. Con los comandos `minikube config set cpus 2` y `minikube config set memory 2g` establecemos los límites de cpu y memoria respectivamente. 

```console
lulu:~ lstabile$ brew install minikube
...
lulu:~ lstabile$ minikube config set cpus 2
❗  These changes will take effect upon a minikube delete and then a minikube start
lulu:~ lstabile$ minikube config set memory 2g
❗  These changes will take effect upon a minikube delete and then a minikube start
```

Finalmente levantamos el Cluster de Kubernetes utilizando como _container runtime_ (software responsable de ejecutar los contenedores) _Docker_.

```console
lulu:~ lstabile$ minikube start --kubernetes-version=v1.19.14 --driver=hyperkit --container-runtime=docker
```

Chequeamos que el Cluster esté levantado con el comando `kubectl get nodes`. 

```console
lulu:~ lstabile$ kubectl get nodes
NAME       STATUS   ROLES    AGE    VERSION
minikube   Ready    master   109m   v1.19.14
```

En este punto tenemos el Cluster corriendo y como usamos el driver de Docker también tenemos el demonio corriendo. Para apuntar la consola en la que ejecutamos al demonio de Docker de minikube ejecutamos `eval $(minikube -p minikube docker-env)`.

```console
lulu:~ lstabile$ minikube -p minikube docker-env
export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://192.168.64.3:2376"
export DOCKER_CERT_PATH="/Users/lstabile/.minikube/certs"
export MINIKUBE_ACTIVE_DOCKERD="minikube"

# To point your shell to minikube's docker-daemon, run:
# eval $(minikube -p minikube docker-env)
lulu:~ lstabile$ eval $(minikube -p minikube docker-env)
```

Revisamos ahora que haya levantado el demonio de docker.

```console
lulu:~ lstabile$ docker info
Client:
 Context:    default
 Debug Mode: false

Server:
 Containers: 19
  Running: 14
  Paused: 0
  Stopped: 5
 Images: 13
 Server Version: 20.10.12
```

Para probarlo levantando el contenedor hello-world del repositorio central de Docker con `docker run hello-world`.

```console
lulu:~ lstabile$ docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
2db29710123e: Pull complete 
Digest: sha256:97a379f4f88575512824f3b352bc03cd75e239179eea0fecc38e597b2209f49a
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

O una prueba más ambiciosa con `docker run -it ubuntu bash`.

```console
lulu:~ lstabile$ docker run -it ubuntu bash
Unable to find image 'ubuntu:latest' locally
latest: Pulling from library/ubuntu
08c01a0ec47e: Pull complete 
Digest: sha256:669e010b58baf5beb2836b253c1fd5768333f0d1dbcb834f7c07a4dc93f474be
Status: Downloaded newer image for ubuntu:latest
root@6602c37dbd0a:/# 
```

**Referencias**: [https://itnext.io/goodbye-docker-desktop-hello-minikube-3649f2a1c469](https://itnext.io/goodbye-docker-desktop-hello-minikube-3649f2a1c469)

### Docker Engine con Docker Machine

Instalamos `docker-machine` con el siguiente comando `brew install docker-machine`. 

```console
lulu:~ lstabile$ brew install docker-machine
Running `brew update --preinstall`...
==> Auto-updated Homebrew!
Updated 2 taps (homebrew/cask and homebrew/core).
==> New Formulae
rslint
==> Updated Formulae
Updated 23 formulae.
==> Updated Casks
Updated 4 casks.
...
```

A continuación creamos una máquina virtual con el comando `docker-machine create` como mostramos a continuación.

```console
lulu:~ lstabile$ docker-machine create --virtualbox-cpu-count "2" --virtualbox-memory "2048" --virtualbox-disk-size "4000" default
Running pre-create checks...
Creating machine...
(default) Copying /Users/lstabile/.docker/machine/cache/boot2docker.iso to /Users/lstabile/.docker/machine/machines/default/boot2docker.iso...
(default) Creating VirtualBox VM...
(default) Creating SSH key...
(default) Starting the VM...
(default) Check network to re-create if needed...
(default) Waiting for an IP...
Waiting for machine to be running, this may take a few minutes...
Detecting operating system of created instance...
Waiting for SSH to be available...
Detecting the provisioner...
Provisioning with boot2docker...
Copying certs to the local machine directory...
Copying certs to the remote machine...
Setting Docker configuration on the remote daemon...
Checking connection to Docker...
Docker is up and running!
To see how to connect your Docker Client to the Docker Engine running on this virtual machine, run: docker-machine env default
```

Con `eval $(docker-machine env)` vinculamos el cliente de _Docker_ (_Docker CLI_) con Docker Engine utilizando _Docker Machine_.

```console
lulu:~ lstabile$ docker-machine env
export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://192.168.99.101:2376"
export DOCKER_CERT_PATH="/Users/lstabile/.docker/machine/machines/default"
export DOCKER_MACHINE_NAME="default"
# Run this command to configure your shell: 
# eval $(docker-machine env)
lulu:~ lstabile$ eval $(docker-machine env)
```

A continuación ejecutamos `docker run` con la imagen `hello-world` para verificar que todo haya ido bien.

```console
lulu:~ lstabile$ docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
2db29710123e: Pull complete 
Digest: sha256:6d60b42fdd5a0aa8a718b5f2eab139868bb4fa9a03c9fe1a59ed4946317c4318
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

**Referencias**: [https://www.datamachines.io/blog/how-to-install-a-docker-machine-on-a-macos](https://www.datamachines.io/blog/how-to-install-a-docker-machine-on-a-macos)

## Instalación de Docker Compose

Docker compose permite hacer orquestaciones con las imágines definiendo en un mismo archivo de configuración yaml varios contenedores, redes y administrarlo de una manera más centralizada. 

Descargamos _Docker Compose_ de [https://github.com/docker/compose/releases](https://github.com/docker/compose/releases). Debemos moverlo a un directorio donde permanecerá el ejecutable y agregar la ruta al _PATH_ para poder ejecutarlo desde cualquier directorio. Luego, con `docker-compose --version` chequeamos que haya quedado correctamente instalado. 

## Instalación de Docker Engine y Docker Compose en Windows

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

```console
lstabile@T0300242:/mnt/c$ 
```

# Trabajando con imágenes y contenedores

Veremos a continuación como trabajar con imágenes y contenedores. Básicamente como descargar imágenes de un repositorio y como iniciar las aplicaciones.

## Descargar una imagen

```console
lulu:~ lstabile$ docker pull sotobotero/udemy-devops:0.0.1
0.0.1: Pulling from sotobotero/udemy-devops
801bfaa63ef2: Pull complete 
b1242e25d284: Pull complete 
7453d3e6b909: Pull complete 
07ce7418c4f8: Pull complete 
e295e0624aa3: Pull complete 
7423857fcdfd: Pull complete 
cb94b3a1256c: Pull complete 
e0b72dbcb635: Pull complete 
6112168fe668: Pull complete 
0f10d06d16e3: Pull complete 
3c54b7ca75b3: Pull complete 
95d16baf9842: Pull complete 
Digest: sha256:1ab27182ad67fc0392230c8c2b724e3ec220dbf7c02c9d90c5dee948bf66dd8e
Status: Downloaded newer image for sotobotero/udemy-devops:0.0.1
docker.io/sotobotero/udemy-devops:0.0.1
```

Si ejecutamos `docker image ls` veremos la misma descargada. El siguiente paso es instanciar un contenedor con esa imagen (los contenedores son los procesos en ejecución). 

```console
lulu:~ lstabile$ docker image ls
REPOSITORY                TAG       IMAGE ID       CREATED         SIZE
sotobotero/udemy-devops   0.0.1     37af101e3eb7   13 months ago   189MB
```

Una vez descargada la imagen tenemos todo lo necesario para levantar un contenedor con la aplicación. Con el siguiente comando le decimos a _docker engine_ que ejecute un contenedor partiendo de cierta imagen. Con la opción `-p` mapeamos el puerto del sistema operativo con la del contenedor. Le pasamos dos porque uno es del frontend y el otro del backend. Con la opción `--name` le asignamos nombre. El último el el nombre de la imagen a instanciar.

```console
lulu:~ lstabile$ docker run -p 80:80 -p 8080:8080 --name billingapp sotobotero/udemy-devops:0.0.1

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.3.4.RELEASE)
...
```

Si abrimos un navegador y vamos a la url [http://localhost](http://localhost) veremos la aplicación web levantada. Incluso podemos ir a [http://localhost:8080](http://localhost:8080) y accederemos directamente a la interfaz de los microservicios de Swagger. 

Con Control-C salimos de la consola. Con el comando `docker ps -a` podremos ver el contenedor finalizado. 

```console
lulu:~ lstabile$ docker ps -a
CONTAINER ID   IMAGE                           COMMAND             CREATED         STATUS                            PORTS     NAMES
5e52a4166ef2   sotobotero/udemy-devops:0.0.1   "sh /appshell.sh"   6 minutes ago   Exited (130) About a minute ago             billingapp
```

Los logs lo podemos ver con `docker logs 5e52a4166ef2` o `docker logs billingapp`. 

```console
lulu:Projects lstabile$ docker logs billingapp

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.3.4.RELEASE)
...
```

Para iniciar la ejecución de un contenedor ya instanciado ejecutamos `docker start CONTAINER_ID`. Para obtener el listado de los contenedores instancias utilizamos el comando `docker ps -a`.

```console
lulu:~ lstabile$ docker ps -a
CONTAINER ID   IMAGE                           COMMAND             CREATED          STATUS                       PORTS     NAMES
5e52a4166ef2   sotobotero/udemy-devops:0.0.1   "sh /appshell.sh"   13 minutes ago   Exited (130) 8 minutes ago             billingapp
lulu:Projects lstabile$ docker start billingapp
billingapp
lulu:Projects lstabile$ docker ps -a
CONTAINER ID   IMAGE                           COMMAND             CREATED          STATUS              PORTS                                        NAMES
5e52a4166ef2   sotobotero/udemy-devops:0.0.1   "sh /appshell.sh"   14 minutes ago   Up About a minute   0.0.0.0:80->80/tcp, 0.0.0.0:8080->8080/tcp   billingapp
```

Para detener la ejecución de un contenedor ejecutamos `docker stop CONTAINER_ID`. 

```console
lulu:Projects lstabile$ docker stop billingapp
billingapp
lulu:Projects lstabile$ docker ps -a
CONTAINER ID   IMAGE                           COMMAND             CREATED          STATUS                        PORTS     NAMES
5e52a4166ef2   sotobotero/udemy-devops:0.0.1   "sh /appshell.sh"   17 minutes ago   Exited (137) 12 seconds ago             billingapp
```

Finalmente para eliminar un contenedor (bajar la instancia), la que debe estar detenida (_stopped_) ejecutamos `docker rm CONTAINER_ID`. Luego, para eliminar una imagen ejecutamos `docker image rm IMAGE_ID`.

```console
lulu:Projects lstabile$ docker ps -a
CONTAINER ID   IMAGE                           COMMAND             CREATED          STATUS                        PORTS     NAMES
5e52a4166ef2   sotobotero/udemy-devops:0.0.1   "sh /appshell.sh"   17 minutes ago   Exited (137) 12 seconds ago             billingapp
lulu:Projects lstabile$ docker rm 5e52a4166ef2
5e52a4166ef2
lulu:Projects lstabile$ docker image ls
REPOSITORY                TAG       IMAGE ID       CREATED         SIZE
sotobotero/udemy-devops   0.0.1     37af101e3eb7   13 months ago   189MB
lulu:Projects lstabile$ docker image rm 37af101e3eb7
Untagged: sotobotero/udemy-devops:0.0.1
Untagged: sotobotero/udemy-devops@sha256:1ab27182ad67fc0392230c8c2b724e3ec220dbf7c02c9d90c5dee948bf66dd8e
Deleted: sha256:37af101e3eb7f2eea38f18368599461bf076ea119e7f00125d8609321fb08c85
Deleted: sha256:2d44d45b5f54fbd181da7ce80b386e9eb3feef86adaaa51fddef52b19434e7a4
Deleted: sha256:906f797ff79e96affd5a2df85fbed3c8bad0df0f78e7b2f1d9e6951878eeda8a
Deleted: sha256:d8b9925381b15be3884d0276df9753d9193f08419988542b1c9c2b55d67e877b
Deleted: sha256:3547fd5283e8ce85acf68bf1325f06a9248f8347ec933ffb733e5cc5abd722fc
Deleted: sha256:f98bbea4e09c4a6b06004e84e289a3e3dcf84f0c6d025759ebc6bd92cd902018
Deleted: sha256:732778f7f6137346ed9141156ea015685de2a281c71b3e04d83d620e475739c5
Deleted: sha256:5ec5038fe0ffd1e2b1ce07d5ca025d3e16aa5c5f815452d2d58cfda8da9fb025
Deleted: sha256:41d2e92ec9d933298115cd01bae2d829a74fdab4817485c525825a1006a115bb
Deleted: sha256:8c8641668583c076b6b0ab21acb272b9e693df25789c45efdd74e4f66c3249b3
Deleted: sha256:ba6fbd74fed2b1637de4430d2030389a419c0243a9f0b64443f2df032e46fa20
Deleted: sha256:9eb5ffb63a02018a7a90c5e26345e773faefe07eec78b155e6c994c2a35f97b9
Deleted: sha256:777b2c648970480f50f5b4d0af8f9a8ea798eea43dbcf40ce4a8c7118736bdcf
lulu:Projects lstabile$ docker image ls
REPOSITORY   TAG       IMAGE ID   CREATED   SIZE
```

# _Docker Hub y Docker Compose_

_Docker Hub_ es un repositorio de imágnes disponible en: [https://hub.docker.com/](https://hub.docker.com/). Allí mismo podremos ver imágenes oficiales como ser Postgres, Oracle, Java8 y de terceros. 

A continuación veremos un ejemplo para utilizar una imagen de postres. Tenemos dos alternativas, por un lado podríamos descargarla como hasta ahora utilizando `docker pull postres` y luego `docker run --name some-postgres -e POSTGRES_PASSWORD=mysecretpassword -d postgres` tal como se indica en la url `https://hub.docker.com/_/postgres`, sección _"How to use this image"_. La otra alternativa es por medio de un archivo _yml_ y utilizando _docker-compose_. En esta seccion iremos por la segunda alternativa.

Creamos un directorio con el nombre _ejemplo-postgres_ y un archivo _docker-compose.yml_ con el siguiente contenido:

```yml
# Use postgres/example user/password credentials
version: '3.1'

services:

  db:
    container_name: postgres
    image: postgres
    restart: always
    ports:
      - 5432:5432
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: qwerty
      POSTGRES_DB: postgres

  adminer:
    container_name: adminer
    image: adminer
    restart: always
    depends_on:
      - db
    ports:
      - 9090:8080
```

Podríamos nombrarlo diferente al archivo _yml_ pero en ese caso al momento de ejecutarlo tendríamos que referenciarlo directamente. Con _docker-compose.yml_ ya lo carga directamente al ejecutar el comando _docker-compose_. Notar en el archivo la dependencia, el servicio `adminer` depende de `db` la cual instancia a la imagen `postgres`. Para descargar las imágenes ejecutamos `docker-compose pull`

```console
lulu:docker-ejemplo lstabile$ docker-compose pull
Pulling db      ... done
Pulling adminer ... done
lulu:docker-ejemplo lstabile$ ls
docker-compose.yml
lulu:docker-ejemplo lstabile$ docker image ls
REPOSITORY   TAG       IMAGE ID       CREATED        SIZE
adminer      latest    a1eba4435d86   29 hours ago   92.2MB
postgres     latest    f98d2cc7f971   2 days ago     374MB
```

Si el archivo _yml_ se llamara por ejemplo _stackdb.yml_ debemos indicarlo con la opción `-f stackdb.yml`. Por ejemplo:

```console
lulu:docker-ejemplo lstabile$ docker-compose -f stackdb.yml pull
Pulling db      ... done
Pulling adminer ... done
```

Una vez descargadas las imágenes procedemos a inicializar dos contenedores con esas imágenes partiendo del _yml_ dado que todo lo administramos en el mismo conjunto. 

```console
lulu:docker-ejemplo lstabile$ docker-compose -f stackdb.yml up -d
Recreating postgres ... done
Creating adminer    ... done
lulu:docker-ejemplo lstabile$ docker ps -a
CONTAINER ID   IMAGE      COMMAND                  CREATED         STATUS         PORTS                    NAMES
5fe0533f1984   adminer    "entrypoint.sh docke…"   6 seconds ago   Up 4 seconds   0.0.0.0:9090->8080/tcp   adminer
2d9a464a3866   postgres   "docker-entrypoint.s…"   7 seconds ago   Up 5 seconds   0.0.0.0:5433->5432/tcp   postgres
```

Vemos que el contenedor que instancia la imagen `adminer` esta escuchando en el puerto externo 9090 y en el puerto interno 8080. También vemos que el contenedor que instancia la imagen `postgres` esta escuchando en el puerto externo 5433 y en el puerto interno 5432. 

Luego vamos a un navegador e ingresamos la url [http://localhost:9090](http://localhost:9090) y veremos la interfaz de _adminer_. Tener en cuenta que el nombre del servidor es el que especificamos como servicio `db` con `container_name: postgres`. 

Luego para detener los contenedores ejecutamos `docker stop adminer` y `docker stop postgres`. 

```console
lulu:docker-ejemplo lstabile$ docker stop adminer
adminer
lulu:docker-ejemplo lstabile$ docker stop postgres
postgres
lulu:docker-ejemplo lstabile$ docker ps -a
CONTAINER ID   IMAGE      COMMAND                  CREATED          STATUS                     PORTS     NAMES
5fe0533f1984   adminer    "entrypoint.sh docke…"   14 minutes ago   Exited (0) 9 seconds ago             adminer
2d9a464a3866   postgres   "docker-entrypoint.s…"   14 minutes ago   Exited (0) 3 seconds ago             postgres
```

# Orquestar un servicio con dos imágenes 

Las buenas prácticas indican que armemos una imagen para cada servicio y luego hagamos la orquestación. No obstante, en algunas situaciones lo haremos por facilidad todo en una misma imagen, como por ejemplo para hacer alguna prueba de concepto, pasárselo a otro desarrollador, etc.

Para crear una imagen se utilizan ciertas palabras reservadas que entiende el _Docker Engine_. 
* **FROM **indica la imagen base que vamos a tomar. La misma la podemos buscar en [https://hub.docker.com/](https://hub.docker.com/). Por ejemplo nginx que es una imagen de linux. En _docker hub_ podemos buscarla y ver que esa imagen tiene un `tag` que es `alpine` lo cual indica una distribución de linux que es muy liviana.
* **RUN** permite ejecutar comandos durante la construcción de la imagen. Por ejemplo, en una distribución `alpine` podemos ejecutar `apk -U` para actualizar los paquetes, y un `add `para instalar `openjdk8`. Seguido podríamos eliminar todo el contenido del un directorio cache como en el ejemplo de abajo. Si tenemos varios comandos en la misma línea seprados con `&&` la sentencia la finalizamos con `;`.
* **ENV** permite definir variables de entorno.
* **ARG** permite pasar argumentos al momento de instanciar la imagen en un contenedor.
* **ADD** permite copiar un archivo local dentro de la imagen y eventualmente renombrarla.
* **VOLUME** permite definir un volumen de modo de poder compartir almacenamiento desde el sistema operativo (donde corren todos los contenedores) y el contenedor instanciado a partir de la imagen. En lugar de usar el filesystem del contenedor estaría utilizando el filesystem del sistema operativo.
* **COPY** permite copiar archivos del sistema operativo al contenedor
* **ENTRYPOINT** permite indicar el comando a ejecutar cuando se instancie la imagen en un contenedor a diferencia del resto que se ejecutan al construir ("compilación") la imagen. Cada imagen tiene un proceso principal que es el que se pone aquí. 

```Dockerfile
FROM nginx:alpine

# install java 8
RUN apk -U add openjdk8 \
    && rm -rf /var/cache/apk/*;

# Install java microservice
RUN apk add ttf-dejavu
ENV JAVA_OPT=""
ARG JAR_FILE
# Install app on nginx serve
ADD ${JAR_FILE} app.jar

# use a volume is more efficient than a filesystem
VOLUME /tmp

RUN rm -rf /usr/share/nginx/html/*
# nginx.conf is hte nginx configuration file
COPY nginx.conf /etc/nginx/nginx.conf

# angular app
COPY dist/billingApp /usr/share/nginx/html
COPY appshell.sh appshell.sh

# expose ports 8080 for java swagger app and 80 for nginx app
EXPOSE 80 8080
ENTRYPOINT ["sh", /appshell.sh]
```

Para este caso, al tratarse de dos servicios lo que hacemos es levantarlo desde el script appshell.sh que vemos abajo. En primer lugar levantamos el microservicio con `java -jar`, consultamos el estado y en caso de que haya ejecutado bien continua levantando el servidor web de nginx. Luego hay un chequeo cada un minuto para ver que los dos procesos estén ejecutando correctamente. 

```sh
#!/bin/bash

# Start the java app
java -jar /app.jar &
status=$?
if [ $status -ne 0 ]; then
  echo "Failed to start java microservice: $status"
  exit $status
fi
# Start the second process
nginx &
status=$?
if [ $status -ne 0 ]; then
  echo "Failed to start nginx process: $status"
  exit $status
fi

# Naive check runs checks once a minute to see if either of the processes exited.
# This illustrates part of the heavy lifting you need to do if you want to run
# more than one service in a container. The container exits with an error
# if it detects that either of the processes has exited.
# Otherwise it loops forever, waking up every 60 seconds

while sleep 60; do
  ps aux |grep app.jar |grep -q -v grep
  PROCESS_1_STATUS=$?
  ps aux |grep nginx |grep -q -v grep
  PROCESS_2_STATUS=$?
  # If the greps above find anything, they exit with 0 status
  # If they are not both 0, then something is wrong
  if [ $PROCESS_1_STATUS -ne 0 -o $PROCESS_2_STATUS -ne 0 ]; then
    echo "One of the processes has already exited."
    exit 1
  fi
done
```

## Proceso de _compilación_ y subida a _docker hub_.

En primer lugar vamos a la terminal y analizamos las imágenes que tenemos descargadas con `docker image ls`. En caso de que aparezca la imagen buillingApp ejecutamos `docker image rm buillingApp:prod`. Notar que `prod` es el tag asociado a la imagen y el cual se muestra en la columna TAG del comando `docker image ls`. En caso de no poder eliminarse seguramente sea porque esta siendo utilizado por algún contenedor. Debemos eliminar el contenedor con `docker rm CONTAINER_ID`. En caso de que siga dando el error podemos forzar la eliminación con la opción `--force` del comando `docker image rm buillingApp`. 

A continuación vamos al directorio donde se encuentra el Dockerfile del proyecto y ejecutamos el comando `docker build` para compilar la imagen a partir del Dockerfile. Los parámetros `-t billingapp:prod --no-cache --build-arg JAR_FILE=target/billing-0.0.1-SNAPSHOT.jar .` indican el nombre de la imagen (billingapp) y su tag (prod), el no uso de cache, el parámetro JAR_FILE indicado en el Dockerfile y el contexto de ejecución del del `docker build`.

```console
lulu:docker-buillingApp lstabile$ ls -la
total 32
drwxr-xr-x@  8 lstabile  staff   272 Feb  8  2021 .
drwxrwxrwx  11 lstabile  staff   374 Mar  7 11:03 ..
-rw-r--r--@  1 lstabile  staff   552 Feb  8  2021 Dockerfile
-rw-r--r--@  1 lstabile  staff  1044 Feb  6  2021 appshell.sh
drwxr-xr-x@  3 lstabile  staff   102 Feb  6  2021 dist
-rw-r--r--@  1 lstabile  staff   225 Feb  6  2021 nginx.conf
-rw-r--r--@  1 lstabile  staff   395 Feb  8  2021 stackdb.yml
drwxr-xr-x@  3 lstabile  staff   102 Feb  6  2021 target
lulu:docker-buillingApp lstabile$ docker build -t billingapp:prod --no-cache --build-arg JAR_FILE=target/billing-0.0.1-SNAPSHOT.jar .
[+] Building 26.0s (13/13) FINISHED                                                                                                     
 => [internal] load build definition from Dockerfile                                                                               0.2s
 => => transferring dockerfile: 120B                                                                                               0.0s
 => [internal] load .dockerignore                                                                                                  0.1s
 => => transferring context: 2B                                                                                                    0.0s
 => [internal] load metadata for docker.io/library/nginx:alpine                                                                    3.4s
 => CACHED [1/8] FROM docker.io/library/nginx:alpine@sha256:da9c94bec1da829ebd52431a84502ec471c8e548ffb2cedbf36260fd9bd1d4d3       0.0s
 => [internal] load build context                                                                                                  0.1s
 => => transferring context: 1.71kB                                                                                                0.0s
 => [2/8] RUN apk -U add openjdk8     && rm -rf /var/cache/apk/*;                                                                 14.5s
 => [3/8] RUN apk add ttf-dejavu                                                                                                   2.0s 
 => [4/8] ADD target/billing-0.0.1-SNAPSHOT.jar app.jar                                                                            1.7s 
 => [5/8] RUN rm -rf /usr/share/nginx/html/*                                                                                       0.5s 
 => [6/8] COPY nginx.conf /etc/nginx/nginx.conf                                                                                    0.2s 
 => [7/8] COPY dist/billingApp /usr/share/nginx/html                                                                               0.3s 
 => [8/8] COPY appshell.sh appshell.sh                                                                                             0.1s 
 => exporting to image                                                                                                             2.8s
 => => exporting layers                                                                                                            2.6s
 => => writing image sha256:0a1575351beaaa55f5b9272b99ee1423bfcaa522a055953c1310a352fda19bbf                                       0.0s
 => => naming to docker.io/library/billingapp:prod    
```

Antes de subirla al repositorio vamos a probarla con el comando `docker run`.

```console
lulu:docker-buillingApp lstabile$ docker run -p 80:80 -p 8080:8080 --name billingapp buillingapp:prod
Unable to find image 'buillingapp:prod' locally
docker: Error response from daemon: pull access denied for buillingapp, repository does not exist or may require 'docker login': denied: requested access to the resource is denied.
See 'docker run --help'.
lulu:docker-buillingApp lstabile$ docker run -p 80:80 -p 8080:8080 --name billingapp billingapp:prod

  .   ____          _            __ _ _
 /\\ / ___'_ __ _ _(_)_ __  __ _ \ \ \ \
( ( )\___ | '_ | '_| | '_ \/ _` | \ \ \ \
 \\/  ___)| |_)| | | | | || (_| |  ) ) ) )
  '  |____| .__|_| |_|_| |_\__, | / / / /
 =========|_|==============|___/=/_/_/_/
 :: Spring Boot ::        (v2.3.4.RELEASE)

2022-03-07 15:36:51.532  INFO 7 --- [           main] c.p.billing.InvoiceApplication           : Starting InvoiceApplication v0.0.1-SNAPSHOT on cdfe3da15b80 with PID 7 (/app.jar started by root in /)
2022-03-07 15:36:51.551  INFO 7 --- [           main] c.p.billing.InvoiceApplication           : No active profile set, falling back to default profiles: default
2022-03-07 15:36:56.560  INFO 7 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Bootstrapping Spring Data JPA repositories in DEFERRED mode.
2022-03-07 15:36:56.981  INFO 7 --- [           main] .s.d.r.c.RepositoryConfigurationDelegate : Finished Spring Data repository scanning in 378ms. Found 1 JPA repository interfaces.
2022-03-07 15:36:59.692  INFO 7 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat initialized with port(s): 8080 (http)
2022-03-07 15:36:59.743  INFO 7 --- [           main] o.apache.catalina.core.StandardService   : Starting service [Tomcat]
2022-03-07 15:36:59.744  INFO 7 --- [           main] org.apache.catalina.core.StandardEngine  : Starting Servlet engine: [Apache Tomcat/9.0.38]
2022-03-07 15:37:00.044  INFO 7 --- [           main] o.a.c.c.C.[Tomcat].[localhost].[/]       : Initializing Spring embedded WebApplicationContext
2022-03-07 15:37:00.044  INFO 7 --- [           main] w.s.c.ServletWebServerApplicationContext : Root WebApplicationContext: initialization completed in 7901 ms
2022-03-07 15:37:01.062  INFO 7 --- [           main] o.s.s.concurrent.ThreadPoolTaskExecutor  : Initializing ExecutorService 'applicationTaskExecutor'
2022-03-07 15:37:01.207  INFO 7 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Starting...
2022-03-07 15:37:02.533  INFO 7 --- [           main] com.zaxxer.hikari.HikariDataSource       : HikariPool-1 - Start completed.
2022-03-07 15:37:02.926  INFO 7 --- [         task-1] o.hibernate.jpa.internal.util.LogHelper  : HHH000204: Processing PersistenceUnitInfo [name: default]
2022-03-07 15:37:03.188  WARN 7 --- [           main] JpaBaseConfiguration$JpaWebConfiguration : spring.jpa.open-in-view is enabled by default. Therefore, database queries may be performed during view rendering. Explicitly configure spring.jpa.open-in-view to disable this warning
2022-03-07 15:37:03.785  INFO 7 --- [         task-1] org.hibernate.Version                    : HHH000412: Hibernate ORM core version 5.4.21.Final
2022-03-07 15:37:05.065  INFO 7 --- [         task-1] o.hibernate.annotations.common.Version   : HCANN000001: Hibernate Commons Annotations {5.1.0.Final}
2022-03-07 15:37:06.124  INFO 7 --- [         task-1] org.hibernate.dialect.Dialect            : HHH000400: Using dialect: org.hibernate.dialect.H2Dialect
2022-03-07 15:37:07.243  INFO 7 --- [           main] o.s.s.web.DefaultSecurityFilterChain     : Creating filter chain: any request, [org.springframework.security.web.context.request.async.WebAsyncManagerIntegrationFilter@332729ad, org.springframework.security.web.context.SecurityContextPersistenceFilter@3e6f3f28, org.springframework.security.web.header.HeaderWriterFilter@c7045b9, org.springframework.web.filter.CorsFilter@75d2da2d, org.springframework.security.web.authentication.logout.LogoutFilter@3c01cfa1, org.springframework.security.web.authentication.www.BasicAuthenticationFilter@13d4992d, org.springframework.security.web.savedrequest.RequestCacheAwareFilter@2474f125, org.springframework.security.web.servletapi.SecurityContextHolderAwareRequestFilter@5717c37, org.springframework.security.web.authentication.AnonymousAuthenticationFilter@4278284b, org.springframework.security.web.session.SessionManagementFilter@6aa61224, org.springframework.security.web.access.ExceptionTranslationFilter@327af41b, org.springframework.security.web.access.intercept.FilterSecurityInterceptor@418c5a9c]
2022-03-07 15:37:09.025  INFO 7 --- [           main] o.s.b.w.embedded.tomcat.TomcatWebServer  : Tomcat started on port(s): 8080 (http) with context path ''
2022-03-07 15:37:10.555  INFO 7 --- [           main] DeferredRepositoryInitializationListener : Triggering deferred initialization of Spring Data repositories…
2022-03-07 15:37:10.563  INFO 7 --- [         task-1] o.h.e.t.j.p.i.JtaPlatformInitiator       : HHH000490: Using JtaPlatform implementation: [org.hibernate.engine.transaction.jta.platform.internal.NoJtaPlatform]
2022-03-07 15:37:10.625  INFO 7 --- [         task-1] j.LocalContainerEntityManagerFactoryBean : Initialized JPA EntityManagerFactory for persistence unit 'default'
2022-03-07 15:37:11.613  INFO 7 --- [           main] DeferredRepositoryInitializationListener : Spring Data repositories initialized!
2022-03-07 15:37:11.649  INFO 7 --- [           main] c.p.billing.InvoiceApplication           : Started InvoiceApplication in 22.175 seconds (JVM running for 23.936)
```

Para subir la imagen a docker hub vamos al sitio web [https://hub.docker.com](https://hub.docker.com), opción Repositories y _Create Repository_ y elegimos un nombre y una descripción para el mismo. Desde la consola ejecutamos el comando de abajo para referenciar por medio de tag al nombre indicado en _docker hub_. 

```console
lulu:docker-buillingApp lstabile$ docker tag billingapp:prod lstabile/billingapp:0.0.1
lulu:docker-buillingApp lstabile$
```

Luego, con `docker login` nos logueamos a _docker hub_ desde la consola. 

```console
lulu:docker-buillingApp lstabile$ docker login
Login with your Docker ID to push and pull images from Docker Hub. If you don't have a Docker ID, head over to https://hub.docker.com to create one.
Username: lstabile
Password: 
Login Succeeded
```

Luego chequeamos que tenemos la imagen `lstabile/billingapp` local con el tag `0.0.1` y lo subimos con `docker push` como mostramos abajo.

```console
lulu:docker-buillingApp lstabile$ docker image ls
REPOSITORY            TAG       IMAGE ID       CREATED          SIZE
billingapp            prod      0a1575351bea   39 minutes ago   193MB
lstabile/billingapp   0.0.1     0a1575351bea   39 minutes ago   193MB
adminer               latest    a1eba4435d86   4 days ago       92.2MB
postgres              latest    f98d2cc7f971   5 days ago       374MB
lulu:docker-buillingApp lstabile$ docker push lstabile/billingapp:0.0.1
The push refers to repository [docker.io/lstabile/billingapp]
8f30a0cb139b: Pushed 
594149116e90: Pushed 
45a706072fef: Pushed 
17c047275123: Pushed 
6491803e1b00: Pushed 
9fc6799be8f7: Pushed 
3b4d5e60e544: Pushed 
6fda88393b8b: Mounted from library/nginx 
a770f8eba3cb: Mounted from library/nginx 
318191938fd7: Mounted from library/nginx 
89f4d03665ce: Mounted from library/nginx 
67bae81de3dc: Mounted from library/nginx 
8d3ac3489996: Mounted from library/nginx 
0.0.1: digest: sha256:d308bba35619fbdd33dd46626914268da6d50b5d304339b2b8239759abde8bb4 size: 3034
```

# Componentes

* **Docker** es la tecnología que nos permite crear contenedores. Básicamente nos referimos al _docker engine_ y por medio del cual creamos imágenes, contenedores y levantar aplicaciones.
* **Dockerfile** es un archivo descriptivo que define las imágenes.
* **Docker-compose** es un sistema auxiliar a _docker engine_ que nos permite definir orquestaciones. Esto es, servicios que requieren múltiples imágenes y múltiples contenedores, de modo que lo podamos gestionar de forma sencilla. Es un orquestador de contenedores, al igual que Kubernetes.
* **Archivo docker compose yml** es el archivo sobre el cual trabaja _docker-compose_. 
* **Docker Desktop** es una aplicación disponible para Windows y Mac que trae todo lo descrito arriba de forma integrada. Se suele utilizar en ambiente de desarrollo. 

En caso de instalarse de forma separada en sistemas operativos linux, es importante respetar la tabla de compatibilidad disponible en [https://docs.docker.com/compose/compose-file/](https://docs.docker.com/compose/compose-file/) dado que el archivo que utiliza _docker-compose_ debe ser compatible con la versión de _Docker_. Ese número de versión es el que se especifica mismo en el archivo yml. 

# Volúmenes y puertos

## Volúmenes

Cuando una aplicación necesita datos, ya sea a nivel de filesystem o base de datos, los mismos deben estar afuera del contenedor. Esto es porque los contenedores deben poder renacer como ave fenix. Esto es, cada contenedor no debe mantener estado interno que sea necesario para volver a levantar la aplicación, pues, cada contenedor debe ser capaz de darse de baja cuando se requiera sin que afecte a la aplicación. 

De esta idea surge la necesidad de poder montar en el sistema operativo volumenes que serán utilizados en desde los contenedores. Un volumen es en definitiva almacenamiento estático para los contenedores. Se usan para logs, base de datos e incluso para levantar archivos de configuración. Estructura de un volumen esta compuesto por la ruta en el filesystem local del sistema operativo, seguido de dos puntos y luego el punto de montaje dentro de ese contenedor. Es decir:

```yml
local_file_system_path: container_mount_path
```
Por ejemplo:

```yml
volumes:
  - /var/lib/postgres_data: /var/lib/postgresql/data
```

## Puerto

Mapeo entre los puertos del sistema operativo donde corre _docker engine_ y los contenedores. La sintaxis para definir el mapeo es el puerto del sistema operativo, dos puntos y el puerto del contendor al que se mapea el primero. Por ejemplo:

```yml
ports:
  - 8082:8080
```

Es decir que toda solicitud que llegue al host, puerto 8082 va a ser dirigida al puerto 8080 del _docker engine_ que será atendido por el contenedor que lo mapea.

# Docker Compose

Entre la versión 1 y la 2 de docker compose cambió la semántica del comando como vemos abajo. Siempre que ejecutemos `docker compose` estaremos usando la versión nueva de docker compose y siempre que usemos el guión en el medio (`docker-compose`) estaremos usando la vieja.

```console
lulu:docker-billingapp lstabile$ docker-compose --version
docker-compose version 1.29.2, build 5becea4c
lulu:docker-billingapp lstabile$ docker compose version
Docker Compose version v2.2.3
```

Instanciamos la imagen billingapp en un contenedor:

```console
lulu:docker-billingapp lstabile$ docker compose -f stackdb.yml up -d
[+] Running 2/2
 ⠿ Container postgres  Started                                                                                                     1.0s
 ⠿ Container adminer   Started
```

## Orquestación con imágenes independientes

Una orquestación con imágenes independientes la podemos gestionar con _docker compose_, _kubernetes_ o alguna otra herramienta. En esta sección veremos como hacerlo con _docker compose_. En el ejemplo que veremos tenemos tres imágenes que son un **frontend **hecho en _angular_, un **backend **hecho en _java8_ y un **motor de base de datos** _postgres_ y una aplicación _adminer_ para administrar la base desarrollada por un tercero. Aparte de los tres directorios necesitamos el archivo que describe la orquestación que llamamos _stack-billing.yml_ el cual tendrá 4 servicios; uno por cada aplicación. 

El archivo  _stack-billing.yml_ se compone de la versión y la lista de servicios, uno para aplicación. Para el manejador de base de datos y para la aplicación _adminer_ no tenemos un archivo _Dockerfile_ porque como mencionamos antes son descargadas de _docker hub_. Para las otras dos aplicaciones tenemos un directorio _angular_ y otro _java_ para el frontend y backend respectivamente. También tenemos un directorio _dbfiles_ con un archivo de configuración para la base de datos según la documentación [https://hub.docker.com/_/postgres](https://hub.docker.com/_/postgres). 

Abajo mostramos el contenido del archivo _stack-billing.yml_. La versión tiene que ser compatible con la versión de _docker engine_ y _docker compose_ según la tabla vista arriba. Los servicios (`services`) básicamente representan las aplicaciones que vamos a tener. Abajo las vemos como: `postgres_db`, `adminer`, `billingapp-back` y `billingapp-front`. Para los primeros dos no estamos creando una imagen personalizada; las va a descargar directamente del repositorio de _docker hub_,  mientras que para los dos servicios funcionales que son `billingapp-back` y `billingapp-front` si lo hemos hecho. 

Notar que para funcionales le estamos indicando en el `build` el `context` (contexto) que es básicamente donde se encuentra el _Dockerfile_. También notar que en el servicio `billingapp-back` le pasamos el argumento que espera el _Dockerfile_ para construir la imagen. También indicamos el `container_name`, definimos la variable de entorno _JAVA_OPT_ con `environment`, la dependencia (`depends_on`) al manejador de base de datos y el mapeo de puertos. El `container_name` cuando escalemos lo vamos a evitar para evitarnos problemas. También debemos observar que el servicio `billingapp-front` depende de `billingapp-back`.

```yml
version: '3.1'

services:
#database engine service
  postgres_db:
    container_name: postgres
    image: postgres:latest
    restart: always
    environment:
    ports:
      - 5432:5432
    volumes:
        #allow *.sql, *.sql.gz, or *.sh and is execute only if data directory is empty
      - ./dbfiles:/docker-entrypoint-initdb.d
      - /var/lib/postgres_data:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: qwerty
      POSTGRES_DB: postgres    
#database admin service
  adminer:
    container_name: adminer
    image: adminer
    restart: always
    depends_on: 
      - postgres_db
    ports:
       - 9090:8080
#Billin app backend service
  billingapp-back:
    build:
      context: ./java
      args:
        - JAR_FILE=*.jar
    container_name: billingApp-back      
    environment:
       - JAVA_OPTS=
         -Xms256M 
         -Xmx256M         
    depends_on:     
      - postgres_db
    ports:
      - 8080:8080 
#Billin app frontend service
  billingapp-front:
    build:
      context: ./angular 
    container_name: billingApp-front
    depends_on:     
      - billingapp-back
    ports:
      - 80:80 
```

A continuación mostramos los archivo _Dockerfile_ de cada aplicación. 

### **Dockerfile** de la aplicación en _Angular_

```Dockerfile
FROM nginx:alpine
 # use a volume is mor efficient and speed that filesystem
VOLUME /tmp
RUN rm -rf /usr/share/nginx/html/*
COPY nginx.conf /etc/nginx/nginx.conf
COPY billingApp /usr/share/nginx/html
#expose app and 80 for nginx app
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### **Dockerfile** de la aplicación en Java8

En la segunda línea creamos el grupo _devopsc_ y el usuario _javams_ el cual utilizaremos para ejecutar el resto de los comandos por medio de la instrucción **USER**. Notar que en este caso partimos de la imagen _openjdk:8-jdk-alpine_. Notar también que hemos cambiado en **ENTRYPOING**.

```Dockerfile
FROM openjdk:8-jdk-alpine
RUN addgroup -S devopsc && adduser -S javams -G devopsc
USER javams:devopsc
ENV JAVA_OPTS=""
ARG JAR_FILE
ADD ${JAR_FILE} app.jar
 # use a volume is mor efficient and speed that filesystem
VOLUME /tmp
EXPOSE 8080
ENTRYPOINT [ "sh", "-c", "java $JAVA_OPTS -Djava.security.egd=file:/dev/./urandom -jar /app.jar" ]
```

### init-user-db.sh de postgres_db
```sh
#!/bin/bash
set -e

psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" <<-EOSQL
    CREATE USER billingapp WITH PASSWORD 'qwerty';
    CREATE DATABASE billingapp_db;
    GRANT ALL PRIVILEGES ON DATABASE billingapp_db TO billingapp;
EOSQL
```

### Ejecutar, administrar y probar la orquestación 

Terminada la escritura de la composición (o la orquestación) en el archivo _yml_ de nuestro _docker compose_, lo que nos queda es construir esas imágenes a partir de los _Dockerfile_, iniciar los diferentes contenedores y empezar a trabajar con estas aplicaciones. Trabajar con estas aplicaciones quiere decir, arrancarlas, detenerlas, escalarlas, etc. Esto es básicamente lo que haremos en esta sección.

#### Paso 1  Previo a construir las imágenes

Previo a construir las imágenes vamos a limpiar todo. Arrancamos listando los contenedores levantados con `docker ps -a` y eliminaremos los que estén detenidos (y consideremos pertinentes) con `docker rm CONTAINER_ID`. También podemos bajar todos los que estén detenidos con el comando `docker system prune`. 

```console
lulu:docker-billingapp-v2 lstabile$ docker ps -a
CONTAINER ID   IMAGE      COMMAND                  CREATED        STATUS        PORTS                    NAMES
7ab8b2cfcbb2   adminer    "entrypoint.sh docke…"   41 hours ago   Up 24 hours   0.0.0.0:9090->8080/tcp   adminer
64dc08204579   postgres   "docker-entrypoint.s…"   41 hours ago   Up 24 hours   0.0.0.0:5432->5432/tcp   postgres
lulu:docker-billingapp-v2 lstabile$ docker system prune
WARNING! This will remove:
  - all stopped containers
  - all networks not used by at least one container
  - all dangling images
  - all dangling build cache

Are you sure you want to continue? [y/N] y
Deleted Containers:
7ab8b2cfcbb2992158cbe46fb68756e174eabc3e4421d4960190e6ba43305eee
64dc08204579241d27e26fb514f8e39bfda9797f042f184f70c5f6626f0a5e96

Total reclaimed space: 169.8MB
````

Chequeamos el estado ejecutando nuevamente `docker ps -a`. Haremos lo mismo con las imágenes (`docker image ls` y `docker rmi $(docker images -a -q)`) y los volúmenes (`docker volume ls` y `docker volume prune`). 

```console
lulu:docker-billingapp-v2 lstabile$ docker image ls
REPOSITORY            TAG       IMAGE ID       CREATED        SIZE
lstabile/billingapp   0.0.1     0a1575351bea   45 hours ago   193MB
billingapp            prod      0a1575351bea   45 hours ago   193MB
adminer               latest    a1eba4435d86   5 days ago     92.2MB
postgres              latest    f98d2cc7f971   7 days ago     374MB
lulu:docker-billingapp-v2 lstabile$ docker rmi $(docker images -a -q)
Untagged: adminer:latest
Untagged: adminer@sha256:9643bc451c1325f983c305690d3cd6149986029693c6f80218d65a07034962e9
Deleted: sha256:a1eba4435d869d32cc69dd4e290868c07a6fbca6d38798b9f768b226dad1a389
...
lulu:docker-billingapp-v2 lstabile$ docker volume ls
DRIVER    VOLUME NAME
local     3f1cf4f1adcf680b6259432d914ed056eb4a2d82a50226760ef504c09df5c413
local     6f1a0710dcccaa7a4dd19086a29d6fed8e705ae4f25cbdba46fb65d83cfde389
local     9bce3df0732ead282564e3fbf7e46652bd8191e5e1260439995745ffeca97715
local     81a26b26046014bba743ae866bab3a659aaae348a2abf259c5f3023532f4596b
local     b0691e731076c7bfc58d3a173af297dde3410de7038cecf6a72036aa60aaf7ae
local     ca1c0c5f2e1136abfd77bb22b7f465e2008e5eceafbe15f95857f8b608422be4
lulu:docker-billingapp-v2 lstabile$ docker volume prune
WARNING! This will remove all local volumes not used by at least one container.
Are you sure you want to continue? [y/N] y
Deleted Volumes:
6f1a0710dcccaa7a4dd19086a29d6fed8e705ae4f25cbdba46fb65d83cfde389
ca1c0c5f2e1136abfd77bb22b7f465e2008e5eceafbe15f95857f8b608422be4
9bce3df0732ead282564e3fbf7e46652bd8191e5e1260439995745ffeca97715
b0691e731076c7bfc58d3a173af297dde3410de7038cecf6a72036aa60aaf7ae
3f1cf4f1adcf680b6259432d914ed056eb4a2d82a50226760ef504c09df5c413
81a26b26046014bba743ae866bab3a659aaae348a2abf259c5f3023532f4596b

Total reclaimed space: 86.91MB
```

#### Paso 2 Construimos las imágenes

Dado que tenemos dos imágenes personalizadas definidas, con `docker compose build` las construimos. 

```console
lulu:docker-billingapp-v2 lstabile$ docker compose -f stack-billing.yml build
[+] Building 37.0s (18/18) FINISHED                                                                                                     
 => [docker-billingapp-v2_billingapp-back internal] load build definition from Dockerfile                                          0.2s
 => => transferring dockerfile: 461B                                                                                               0.1s
 => [docker-billingapp-v2_billingapp-front internal] load build definition from Dockerfile                                         0.2s
...
```

#### Paso 3 Inicializamos los servicios definidos en la orquestación

Una vez construidas todas la imágenes necesarias, con `docker compose up -d` inicializamos todos los servicios definidos en el archivo _yml_. Con el parámetro `-d` le indicamos que lo ejecute en background (daemon). En caso de que el archivo se llame diferente a docker-compose.yml, indicamos en nombre con el parámetro `-f`. Luego, con `docker ps -a` chequeamos que se hayan levantado los contenedores. Al trabajar de esta manera todos los servicios definidos en la orquestación están en la misma red y por lo tanto se comunican entre si. 

```console
lulu:docker-billingapp-v2 lstabile$ docker compose -f stack-billing.yml up -d
```

Luego de levantarlo chequeamos que la aplicación de frontend esté disponible en [http://localhost:80](http://localhost:80) y la aplicación adminer en [http://localhost:8080](http://localhost:8080). 

Luego para detener los servicios definidos en la orquestación, utilizamos `docker compose stop`. 

```console
lulu:docker-billingapp-v2 lstabile$ docker compose -f stack-billing.yml stop
[+] Running 4/4
 ⠿ Container adminer           Stopped                                                                                             0.1s
 ⠿ Container billingApp-front  Stopped                                                                                             0.1s
 ⠿ Container billingApp-back   Stopped                                                                                             0.1s
 ⠿ Container postgres          Stopped                                                                                             0.0s
```

### Escalar servicios

A continuación veremos como instanciar los mismos servicios de arriba pero para el _billingApp-front_ utilizaremos un escalamiento de 3 contenedores. Esto se indica o bien en el _yml_ o en el mismo comando de `docker compose`. Para hacerlo en el mismo comando utilizamos la opción `--scale  billingapp-front=3`. Pero en este caso, como en el archivo de orquestación definimos un nombre para ese contenedor, nos dará un conflicto de que no puede crear tres contenedores con el mismo nombre. Por esa razón debemos eliminar el _container_name_ en el _yml_ de _billingApp-front_. Pasa lo mismo con el puerto; al indicarle solo el puerto 80, no podrá levantar los contenedores en ese puerto. Debemos definirle un rango; por ejemplo 80-85. Hacemos los cambios en el _yml_ para este servicio.

```yml
...
#Billin app frontend service
  billingapp-front:
    build:
      context: ./angular 
#    container_name: billingApp-front
    depends_on:     
      - billingapp-back
#rango de puertos para escalar    
    ports:
      - 80-85:80 
```

Ejecutamos a continuación

```console
lulu:docker-billingapp-v2 lstabile$ docker-compose -f stack-billing.yml up --scale  billingapp-front=3 -d --force-recreate
Recreating postgres ... done
Creating billingApp-back ... done
Recreating adminer       ... 
WARNING: The "billingapp-front" service specifies a port on the host. If multiple containers for this service are created on a single host, the port wi
Recreating adminer                                 ... done
Creating docker-billingapp-v2_billingapp-front_1   ... done
Creating docker-billingapp-v2_billingapp-front_2   ... done
Creating docker-billingapp-v2_billingapp-front_3   ... done
```

Luego, con `docker ps -a` veremos los servicios levantados con las tres instancias del servicio de frontend.

Resulta interesante poder limitar el uso de recursos utilizados por cada contenedor. Esto lo haremos directamente en el archivo de orquestación. Agregamos un tag deploy con la cantidad de replicas y recursos por ejemplo:

```yml
#Billin app frontend service
  billingapp-front:
    build:
      context: ./angular 
    deploy:
        replicas: 3
        resources:
           limits: 
              cpus: "0.15"
              memory: 250M
#recusos dedicados, mantiene los recursos disponibles del host para el contenedor
           reservations:
              cpus: "0.1"
              memory: 128M
    #container_name: billingApp-front
    depends_on:     
      - billingapp-back
#rango de puertos para escalar    
    ports:
      - 80-85:80 
```

Lo especificado en el tag `replicas` es equivalente a lo que hicimos con el parámetro `--scale  billingapp-front=3`. En cuanto a los recursos, hay dos tipos: `limits` y `reservations`. El primero indica el máximo que puede llegar a ser utilizado por el contenedor, por ejemplo no puede utilizar más del _15% de CPU_ y _250M de memoria_. El segundo indica los recursos reservados que tiene por defecto. Con eso ya tenemos controlado el uso de recursos.

Lo que vamos a hacer a continuación es eliminar todos los contenedores con `docker system prune` y levantar la orquestación. 

```console
lulu:docker-billingapp-v2 lstabile$ docker-compose -f stack-billing.yml up -d --force-recreate
Creating network "docker-billingapp-v2_default" with the default driver
Creating postgres ... done
Creating docker-billingapp-v2_billingapp-back_1    ... done
Creating adminer                                   ... done
Creating docker-billingapp-v2_billingapp-front_1   ... done
Creating docker-billingapp-v2_billingapp-front_2   ... done
Creating docker-billingapp-v2_billingapp-front_3   ... done
```

Con `docker stats` podemos ver los recursos que tienen asignados a cada contenedor. 

```console
lulu:docker-billingapp-v2 lstabile$ docker stats
CONTAINER ID   NAME                                      CPU %     MEM USAGE / LIMIT     MEM %     NET I/O           BLOCK I/O         PIDS
e2cb8c9624f5   docker-billingapp-v2_billingapp-front_3   0.00%     1.75MiB / 250MiB      0.70%     908B / 0B         4.1kB / 12.3kB    2
5ee13f4d36d5   docker-billingapp-v2_billingapp-front_2   0.00%     1.742MiB / 250MiB     0.70%     908B / 0B         8.19kB / 12.3kB   2
a897b3d765ae   docker-billingapp-v2_billingapp-front_1   0.00%     1.719MiB / 250MiB     0.69%     908B / 0B         0B / 16.4kB       2
7efc71ab9fb6   adminer                                   0.01%     3.785MiB / 1.939GiB   0.19%     908B / 0B         0B / 0B           1
c54d0b0c0515   postgres                                  0.00%     16.07MiB / 1.939GiB   0.81%     3.91kB / 2.44kB   0B / 45.1kB       7
```

# Redes virtuales y múltiples entornos

Permiten separar las aplicaciones y los ambientes. Vamos a ver como tener dos ambientes separados en el mismo host. A su vez en cada ambiente vamos a tener dos contenedores.

Arrancamos analizando los cambios más relevantes en la orquestación (archivo _yml_). El primer cambio es la incorporación del tag `networks`. Cuando no especificamos este tag, todos los servicios de la orquestación se pueden comunicar entre ellos pero cuando lo hacemos de manera explícita, en cada uno de los servicios debemos especificar cual es la red que vamos a utilizar. 

Abajo vemos que hemos definido dos redes, una `env_prod` y la otra `env_prep`. En cada una de ellas tenemos diferentes segmentos que lo hacemos con subnet. También se define el gateway de cada una indicándolo tanto para IPv4 como IPv6.

```yml
networks:
  env_prod:
    driver: bridge  
    #activate ipv6
    driver_opts: 
            com.docker.network.enable_ipv6: "true"
    #IP Adress Manager
    ipam: 
        driver: default
        config:
        - 
          subnet: 172.16.232.0/24
          gateway: 172.16.232.1
        - 
          subnet: "2001:3974:3979::/64"
          gateway: "2001:3974:3979::1"
  env_prep:   
    driver: bridge  
    #activate ipv6
    driver_opts: 
            com.docker.network.enable_ipv6: "true"
    #IP Adress Manager
    ipam:
        driver: default
        config:
        - 
          subnet: 172.16.235.0/24
          gateway: 172.16.235.1
        - 
          subnet: "2001:3984:3989::/64"
          gateway: "2001:3984:3989::1"
```

Los cambios que hacemos a nivel de los servicios es que los hemos clonado básicamente (copy, paste). Uno para un ambiente (ej: `postgres_db_prod`) y otro para el otro (`postgres_db_prep`). Hemos cambiado entonces el nombre del servicio y también el nombre del contenedor, el puerto y el volumen donde se almacenan los datos. Además a cada uno le hemos agregado la etiqueta `networks` con el nombre de la red en la que debe estar cada uno de los contenedores. Lo mismo hacemos para la etiqueta `ports`, lo cual el puerto externo es el puerto salvo por el primer dígito. 

```yml
services:
#database engine service
  postgres_db_prod:
    container_name: postgres_prod
    image: postgres:latest
    restart: always
    networks:
      - env_prod      
    environment:
    ports:
      - 5432:5432
    volumes:
        #allow *.sql, *.sql.gz, or *.sh and is execute only if data directory is empty
      - ./dbfiles:/docker-entrypoint-initdb.d
      - /var/lib/postgres_data_prod:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: qwerty
      POSTGRES_DB: postgres  
#database engine service
  postgres_db_prep:
    container_name: postgres_prep
    image: postgres:latest
    restart: always
    networks:     
      - env_prep
    environment:
    ports:
      - 4432:5432
    volumes:
        #allow *.sql, *.sql.gz, or *.sh and is execute only if data directory is empty
      - ./dbfiles:/docker-entrypoint-initdb.d
      - /var/lib/postgres_data_prep:/var/lib/postgresql/data
    environment:
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: qwerty
      POSTGRES_DB: postgres
```

Para el adminer que es el administrador de base de datos no es necesario tener ninguna réplica porque con el mismo nos podemos conectar a cualquier base de datos. Lo que si es importante agregarle la etiqueta `networks` indicándole a las redes que se puede conectar (`env_prep`, `env_prod`). Agregamos también las dependencias a ambos contenedores de postgres (`postgres_db_prep` y `postgres_db_prod`).

```yml
#database admin service
#Use for All enviroments
  adminer:
    container_name: adminer
    image: adminer
    restart: always
    networks:
      - env_prod
      - env_prep
    depends_on: 
      - postgres_db_prod
      - postgres_db_prep   
    ports:
       - 9090:8080
```

Si miramos el servicio `billingapp-back-prod` y `billingapp-back-prep` vemos que uno levanta una versión diferente del jar (`billing-0.0.3-SNAPSHOT.jar` y `billing-0.0.2-SNAPSHOT.jar` respectivamente). Esto es porque cada jar tiene la configuración necesaria para el ambiente. Veremos más adelante como hacer ésto de forma más óptima. 

```yml
#ENV_PROD
#Billin app backend service
  billingapp-back-prod:
    build:
      context: ./java
      args:
        - JAR_FILE=billing-0.0.3-SNAPSHOT.jar
    networks:
      - env_prod     
    container_name: billingApp-back-prod     
    environment:
       - JAVA_OPTS=
         -Xms256M 
         -Xmx256M         
    depends_on:     
      - postgres_db_prod
    ports:
      - 8080:8080 
#Billin app frontend service
  billingapp-front_prod:
    build:
      context: ./angular 
    networks:
      - env_prod      
    deploy:
        replicas: 2
        resources:
           limits: 
              cpus: "0.15"
              memory: 250M
#recusos dedicados, mantiene los recursos disponibles del host para el contenedor
           reservations:
              cpus: "0.1"
              memory: 128M
    #container_name: billingApp-front
    depends_on:     
      - billingapp-back-prod
#rango de puertos para escalar    
    ports:
      - 8081-8082:80


#ENV_PREP
#Billin app backend service
  billingapp-back-prep:
    build:
      context: ./java
      args:
        - JAR_FILE=billing-0.0.2-SNAPSHOT.jar
    networks:    
      - env_prep
    container_name: billingApp-back-prep      
    environment:
       - JAVA_OPTS=
         -Xms256M 
         -Xmx256M         
    depends_on:     
      - postgres_db_prep
    ports:
      - 7080:7080 

#Billin app frontend service
  billingapp-front-prep:
    build:
      context: ./angular 
    networks:     
      - env_prep
    deploy:
        replicas: 2
        resources:
           limits: 
              cpus: "0.15"
              memory: 250M
#recusos dedicados, mantiene los recursos disponibles del host para el contenedor
           reservations:
              cpus: "0.1"
              memory: 128M
    #container_name: billingApp-front
    depends_on:     
      - billingapp-back-prep
#rango de puertos para escalar    
    ports:
      - 7081-7082:81
```

Una vez finalizado el archivo de orquestación, pasamos a levantar los contenedores. Arrancamos deteniendo todos los contenedores y eliminando todas las redes con los comandos `docker stop $(docker ps -a -q)` y `docker network prune` respectivamente. Luego pasamos a recrear las imágenes con esa misma orquestación. 

```console
lulu:docker-billingapp-v3 lstabile$ docker compose -f stack-billing.yml build --no-cache
[+] Building 27.5s (24/27)                                                                                                                             
 => [docker-billingapp-v3_billingapp-back-prod internal] load build definition from Dockerfile   0.2s
 => => transferring dockerfile: 461B                                                             0.1s
 => [docker-billingapp-v3_billingapp-front_prod internal] load build definition from Dockerfile  0.1s
 => => transferring dockerfile: 484B                                                             0.0s
```

Una vez finalizado, inicializamos los contenedores y verificamos que se hayan iniciado correctamente los servicios con `docker ps -a`.

```console
lulu:docker-billingapp-v3 lstabile$ docker compose -f stackdb.yml up -d --force-recreate
stat /Users/lstabile/Courses/Docker/docker-billingapp-v3/stackdb.yml: no such file or directory
lulu:docker-billingapp-v3 lstabile$ docker compose -f stack-billing.yml up -d --force-recreate
[+] Running 8/111
 ⠿ Network docker-billingapp-v3_env_prep                   Created                              1.8s
...
```

En caso de recibir el error de que el puerto esta en uso, podemos ver los puertos utilizados con el siguiente comando (en Mac):

```console
lulu:docker-billingapp-v3 lstabile$ sudo lsof -PiTCP -sTCP:LISTEN
Password:
COMMAND     PID     USER   FD   TYPE             DEVICE SIZE/OFF NODE NAME
TracSrvWr   106     root   10u  IPv4 0x8483142a56709429      0t0  TCP localhost:7778 (LISTEN)
mysqld      108   _mysql   18u  IPv6 0x8483142a56703101      0t0  TCP *:3306 (LISTEN)
rapportd    502 lstabile    4u  IPv4 0x8483142a60e24ac1      0t0  TCP *:56486 (LISTEN)
rapportd    502 lstabile    5u  IPv6 0x8483142a5ba4e6c1      0t0  TCP *:56486 (LISTEN)
Kite        628 lstabile    7u  IPv4 0x8483142a64da3ac1      0t0  TCP localhost:46624 (LISTEN)
Dropbox   10667 lstabile   74u  IPv6 0x8483142a5ba4c441      0t0  TCP *:17500 (LISTEN)
Dropbox   10667 lstabile   75u  IPv4 0x8483142a64da4429      0t0  TCP *:17500 (LISTEN)
Dropbox   10667 lstabile  108u  IPv4 0x8483142a64da27f1      0t0  TCP localhost:17600 (LISTEN)
Dropbox   10667 lstabile  116u  IPv4 0x8483142a5958dd91      0t0  TCP localhost:17603 (LISTEN)
cupsd     11463     root    5u  IPv6 0x8483142a5ba4fdc1      0t0  TCP localhost:631 (LISTEN)
cupsd     11463     root    6u  IPv4 0x8483142a6b423159      0t0  TCP localhost:631 (LISTEN)
```

Con el comando `npx kill-port 3306` podemos liberar los puertos indicados separados por espacio.

```console
lulu:docker-billingapp-v3 lstabile$ npx kill-port 3306
```



# Comandos útiles

## Docker

| Comando | Descripción |
|:--------|:------------|
| `docker pull sotobotero/udemy-devops:0.0.1` | descargar una imagen |
| `docker image ls` | listar imágenes |
| `docker rmi $(docker images -a -q)` | eliminar todas las imágenes |
| `docker ps -a` | listar contenedores |
| `docker system prune` | eliminar todos los contenedores detenidos |
| `docker stop $(docker ps -a -q)` | detener todos los contenedores |
| `docker volume ls` | listar todos los volumenes |
| `docker volume prune` | eliminar todos los volumenes |
| `docker network ls` | listar las redes virtuales |
| `docker network create NETWORK_NAME` | crear una red virtual con el nombre especificado |
| `docker network connect NETWORK_NAME CONTAINER_NAME` | conectar el contenedor CONTAINER_NAME a la red virtual NETWORK_NAME |
| `docker network prune` | eliminar las redes virtuales |
| `docker run -d -p 81:80 docker/getting-started` | instanciar el contenedor getting-started como demonio en el puerto 81 y traducirlo al 80 |
| `docker start CONTAINER_ID` | Iniciar el contenedor con el ID indicado (puede ser el nombre también) |
| `docker logs CONTAINER_ID ` | Ver logs del contenedor con el ID indicado (puede ser el nombre también) |
| `docker stop CONTAINER_ID ` | Detener la ejecución de un contenedor (puede ser el nombre también) |
| `docker rm CONTAINER_ID` | eliminar el contenedor con el ID indicado (puede ser el nombre también) |
| `docker image rm IMAGE_ID` | eliminar la imagen con el ID indicado |
| `docker tag IMAGE_ID:TAG NEW_IMAGE_ID:NEW_TAG` | renombrar una imagen local |
| `docker login` | loguearnos desde consola a docker hub |
| `docker push IMAGE_ID:TAG` | subir la imagen IMAGE_ID:TAG a docker hub |
| `docker stats` | ver los recursos asignados a cada contenedor |
| `docker container inspect CONTAINER_NAME` | mostrar los detalles del contenedor CONTAINER_NAME |

## Docker compose

| Comando | Descripción |
|:--------|:------------|
| `docker compose -f FILENAME.yml build` | construir las imágenes definidas en la orquestación |
| `docker compose -f FILENAME.yml up -d` | inicializar los contenedores de los servicios de la orquestación |
| `docker compose -f FILENAME.yml stop` | detener todos los servicios definidos en la orquestación |
| `docker-compose -f FILENAME.yml build --no-cache` | reconstruir las imágenes |
| `docker-compose -f FILENAME.yml up -d --force-recreate` | reconstruir los contenedores de la orquestación |


