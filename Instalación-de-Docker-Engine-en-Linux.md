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

Luego probamos ejecutando `docker version`. También lo podemos probar con `sudo docker run hello-world`. En este último comando tuvimos que agregar el comando `sudo`. 

**Referencias:** [https://docs.docker.com/engine/install/ubuntu/](https://docs.docker.com/engine/install/ubuntu/)

### Agregamos al usuario actual al grupo de docker

Para evitar tener que agregar `sudo` cada vez que ejecutamos `docker`, vamos a realizar una pequeña configuración a continuación. Básicamente lo que hacemos es agregar al usuario actual `lstabile` al grupo de `docker`. El grupo `docker` se crea por defecto cuando se instala la herramienta. En caso de que no exista se agrega con `sudo groupadd docker`. Agregamos al usuario con `sudo usermod -aG docker ${USER}`. Este cambio no se verá reflejado hasta que no cambiemos de sesión. Una vez que cambiamos de sesión (logout y login) ejecutamos como antes `docker run hello-world` pero esta vez sin `sudo` al principio.

### Instalación de docker compose

Desde la consola lo instalamos con el siguiente comando habiendo visto cual es la última versión en la URL de arriba. En este caso es `v2.5.0`. También le damos permisos de ejecución, creamos link simbólico y lo probamos.

```console
lulu:~ lstabile$ DOCKER_CONFIG=${DOCKER_CONFIG:-$HOME/.docker}
lulu:~ lstabile$ mkdir -p $DOCKER_CONFIG/cli-plugins
lulu:~ lstabile$ curl -SL https://github.com/docker/compose/releases/download/v2.5.0/docker-compose-linux-x86_64 -o $DOCKER_CONFIG/cli-plugins/docker-compose
lulu:~ lstabile$ chmod +x $DOCKER_CONFIG/cli-plugins/docker-compose
lulu:~ lstabile$ docker compose version
Docker Compose version v2.5.0
```

