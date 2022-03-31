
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