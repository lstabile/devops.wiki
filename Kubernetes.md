# Escalabiliad

La escalabiliad se define como la capacidad que tienen los sistemas en adaptarse al crecimiento por demanda y complejidad. Veremos dos tipos de escalabilidad:  

* _vertical_: agregar más recursosal mismo nodo y aumentar su poder de cómputo (más CPU, más memoria).
* _horizontal_: agregar más nodos que se adapten a la carga de trabajo (más nodos).

# Introducción

**Kubernetes** es un sistma opensource para automatizar el despliegue, escalado y la administración de aplicaciones en contenedores. También conocido como **k8s**. Nos sirve para gestionar un cluster el cual está formado por varios nodos que tienen capacidad de cómputo. Fue creado por google y donado a Cloud Native Computing Fundation (parte de linux fundation). 

Por mencionar algunas características, kubernetes permite escalado horizontal y vertical; autosanado de aplicaciones (recuperarse cuando algo esta saliendo mal), balanceo de carga, entre otros. 

## Principales componentes

En kubernetes todo se conoce como objetos. Básicamente lo que vamos a hacer es definir un objeto y lo enviamos por medio de una herramienta que lo envía a una API hacia el cluster de kubernetes y quedan almacenados ahí. Esos objetos se clasifican en:

* **PODS**: es la unidad más pequeña que se puede desplegar y gestionar en kubernetes. Es un grupo de uno o más contenedores que comparten almacenamiento, red y especificaciones de como ejecutarse. Son efímeros. 
* **Deployments**: describe el estado deseado de una implementación. Aquí vamos a definir el número de réplicas, de la aplicación, reemplazar las que están defectuosas o no responden. 
* **Services**: define como exponer una aplicación que se ejecuta en un conjunto de pods como un servicio de red. Por defecto se usa round robin para el balanceo de carga. 
* **Config Maps**: permiten desacoplar la aplicación de la configuración para hacer las imágenes más portables. Almacenan variables de entorno, argumentos de línea de comandos, o configuración de volúmenes que pueden consumir los pods. Tener en cuenta que no soportan encriptación por lo que no debemos tener aquí datos sensibles como contraseñas por ejemplo.  
* **Labels**: pares clave valor que sirven para organizar los objetos. Por ejemplo ("environment": "prod"). Se usan para organizar, seleccionar, consultar y monitorear objetos de forma más eficiente. 
* **Selectores**: mecanismo para hacer consultas de las etiquetas (labels).

# Arquitectura

El cluster de kubernetes es donde vamos a ejecutar nuestras aplicaciones. Por tratarse de un cluster, no solo vamos a necesitar los nodos (hardware) que presten capacidad de cómputo sino también un software que gestione todo ese hardware en conjunto para poder desplegar esas aplicaciones. Entonces un cluster de kubernetes consta de un conjunto de máquinas (worker machines) llamadas nodos que ejecutan aplicaciones en contenedores y un software para su administración (control pane). Los nodos alojan los pods que son los componenetes de la carga de trabajo de la aplicación.

A grades rasgos en un cluster de kubernetes nos vamos a encontrar con un nodo maestro que contiene el panel de control que se encarga de gestionar todos los demás nodos (worker machine). Es decir que los nodos son quienes ejecutan nuestra aplicación y son controlados por el nodo maestro. Otro enfoque podría ser que cada nodo tenga su propio panel de control pero no es una buena práctica. Lo ideal es qu haya un nodo maestro que gestione al resto.

![imagen](https://user-images.githubusercontent.com/1918392/157884857-56955a4d-4698-4418-b305-8edc323ee18c.png)

Vamos a comentar brevemente los distintos comoponentes que tiene kubernetes:

* **kube-apiserver**: provee la interacción para las herramientas de administración `kubectl` o _kubernetes dashboard_. 
* **etcd**: almacenamiento que mantiene la configuración y, el estado del cluster y cada uno de los nodos workers.
* **kube-scheduler**: al crear o escalar la aplicación, es el responsable por seleccionar el _nodo_ para los _pods_ a ejecutar y los ejecuta.
* **kube-controller-manager**: supervisa controladores más pequeños que ejecutan tareas de replicar _pods_ y manejar operaciones de los _nodos_. Es el controlador general que se encarga de gestionar todos los procesos que se ejecutan en los nodos.

Hay distintos tipos de instalaciones. Lo más habitual en las empresas es que haya un cluster gestionado adquirido de un proveedor. Las empresas pagan por un servicio de cluster en donde pueden gestionar sus aplicaciones y se olvidan de la parte de gestión y mantenimiento. Algunos ejemplos de **Managed Kubernetes**:

* AKS: Azure Kubernetes Service
* EKS: Amazon Elastic Kubernetes Service
* GKE: Google Kubernetes Engine 
* IBM Cloud

Otras, que por el tamaño no pueden invertir en eso lo que hacen es instalar su propio cluster *OnPremise*. Algunos tipos de instalación son:

* **All in one**: Se instala todo en un único nodo usando mini kube para propósitos educativos y pruebas
* **Single master and multiworker**: Un nodo para el panel de control y uno o más nodos controlados por el master
* **Single master, single etc and multiworker**: Un nodo para el panel de control, un nodo para almacenar la configuración y el estado, y uno o más nodos controlados por el master. 
**Multi master and multi worker**: Múltipes nodos para el panel de control y uno o más nodos controlados por el master en HA (High Availability).

# Instalación de minikube y kubectl

En esta sección vamos a instalar minikube, que trae todo lo necesario para que podamos trabajar como si tuvieramos un cluster a pesar de que tenemos un único nodo pues solo contamos con una máquina. Seguimos los pasos descriptos en [https://minikube.sigs.k8s.io/docs/start/](https://minikube.sigs.k8s.io/docs/start/). 

Vamos a instalar también `kubectl` que es la herramienta que vamos a usar por línea de comandos para interactuar con el cluster de kubernetes por medio de la api.

Arrancamos instalando `kubectl` en Mac según lo indicado en la url [https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/](https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/)`` por medio de `brew`. Para eso ejecutamos el siguiente comando:

```console
lulu:~ lstabile$ brew install kubectl
``` 

Luego chequeamos que haya quedado correctamente instalado ejecutando el comando `kubectl version --client`. 

```console
lulu:~ lstabile$ kubectl version --client
Client Version: version.Info{Major:"1", Minor:"22", GitVersion:"v1.22.5", GitCommit:"5c99e2ac2ff9a3c549d9ca665e7bc05a3e18f07e", GitTreeState:"clean", BuildDate:"2021-12-16T08:38:33Z", GoVersion:"go1.16.12", Compiler:"gc", Platform:"darwin/amd64"}
```

El siguiente paso es instalar `minikube` y lo hacemos ejecutando los siguientes comandos:

```console
lulu:~ lstabile$ brew install minikube
```

A continuación levantamos el servicio con `minikube start`. Podríamos indicarle cual va a ser el driver de _Hipervisor_ que vamos a usar aunque si no se lo especificamos por defecto va a usar _Docker_. 

```console
lulu:~ lstabile$ minikube start
😄  minikube v1.25.2 on Darwin 10.13.6
✨  Automatically selected the docker driver. Other choices: virtualbox, ssh
👍  Starting control plane node minikube in cluster minikube
🚜  Pulling base image ...
    > gcr.io/k8s-minikube/kicbase: 379.06 MiB / 379.06 MiB  100.00% 5.73 MiB p/
🔥  Creating docker container (CPUs=2, Memory=1985MB) ...
🐳  Preparing Kubernetes v1.23.3 on Docker 20.10.12 ...
    ▪ kubelet.housekeeping-interval=5m
    ▪ Generating certificates and keys ...
    ▪ Booting up control plane ...
    ▪ Configuring RBAC rules ...
🔎  Verifying Kubernetes components...
❗  Executing "docker container inspect minikube --format={{.State.Status}}" took an unusually long time: 4.930122285s
💡  Restarting the docker service may improve performance.
    ▪ Using image gcr.io/k8s-minikube/storage-provisioner:v5
🌟  Enabled addons: storage-provisioner, default-storageclass
🏄  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
```

Luego, con `minikube status` podemos ver el estado y con `minikube stop` lo detenemos.

```console
lulu:~ lstabile$ minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured

lulu:~ lstabile$ minikube stop
✋  Stopping node "minikube"  ...
❗  Executing "docker container inspect minikube --format={{.State.Status}}" took an unusually long time: 2.262074542s
💡  Restarting the docker service may improve performance.
🛑  Powering off "minikube" via SSH ...
🛑  1 node stopped.
```

Una vez levantado nuevamente con `minikube start`, si ejecutamos `docker ps -a` deberíamos ver el contenedor de docker para minikube ejecutándose.

```console
lulu:~ lstabile$ docker ps -a
CONTAINER ID   IMAGE                                 COMMAND                  CREATED             STATUS         PORTS                                                                                                                                  NAMES
89699a565dfd   gcr.io/k8s-minikube/kicbase:v0.0.30   "/usr/local/bin/entr…"   About an hour ago   Up 3 minutes   127.0.0.1:53705->22/tcp, 127.0.0.1:53706->2376/tcp, 127.0.0.1:53708->5000/tcp, 127.0.0.1:53709->8443/tcp, 127.0.0.1:53707->32443/tcp   minikube
```

Si queremos tener una vista un poco más tangible de minikube podemos habilitar el dashboard web con `minikube dashboard` y dirigirnos a la url que aparezca en consola.

```console
lulu:~ lstabile$ minikube dashboard
```

## Inicializar minikube utilizando hipervisor VirtualBox

Como mencionamos anteriormente, por defecto minikube levanta utilizando Docker. En esta sección veremos como hacerlo usando VirtualBox. En primer lugar lo que tenemos que hacer es detener minikube, instalar VirtualBox y levantarlo utilizando hipervisor Virtualbox. Esta parte es opcional dado que podríamos seguir usando solamente _Docker_ como hasta ahora.

Para instalar VirtualBox vamos a la página web [https://www.virtualbox.org](https://www.virtualbox.org) y descargamos el instalable para el sistema operativo que utilicemos. Una vez instalado, comprobamos que el estado de minikube con `minikube status` sea `stopped` y lo inicializamos usando el driver de VirtualBox. Dado que ya habíamos iniciado el cluster con _Docker_, al intentarlo levantar con _VirtualBox_ nos va a mostrar el error `The existing "minikube" cluster was created using the "docker" driver`. 

```console
lulu:~ lstabile$ minikube status
❗  Executing "docker container inspect minikube --format={{.State.Status}}" took an unusually long time: 2.569770967s
💡  Restarting the docker service may improve performance.
minikube
type: Control Plane
host: Stopped
kubelet: Stopped
apiserver: Stopped
kubeconfig: Stopped
lulu:~ lstabile$ minikube start --driver=virtualbox
😄  minikube v1.25.2 on Darwin 10.13.6
❗  Deleting existing cluster minikube with different driver docker due to --delete-on-failure flag set by the user. 

💢  Exiting due to GUEST_DRIVER_MISMATCH: The existing "minikube" cluster was created using the "docker" driver, which is incompatible with requested "virtualbox" driver.
💡  Suggestion: Delete the existing 'minikube' cluster using: 'minikube delete', or start the existing 'minikube' cluster using: 'minikube start --driver=docker'
```

Utilizamos `minikube delete` para borrar el cluster de docker y lo levantamos nuevamente con `minikube start --driver=virtualbox`. El estado lo podemos verificar o bien desde VirtualBox o desde la consola con `minikube status`.

```console
lulu:~ lstabile$ minikube delete
🔥  Deleting "minikube" in virtualbox ...
💀  Removed all traces of the "minikube" cluster.
lulu:~ lstabile$ minikube start --driver=virtualbox
😄  minikube v1.25.2 on Darwin 10.13.6
✨  Using the virtualbox driver based on user configuration
👍  Starting control plane node minikube in cluster minikube
⌛  Another minikube instance is downloading dependencies... 
🔥  Creating virtualbox VM (CPUs=2, Memory=2200MB, Disk=20000MB) ...
🐳  Preparing Kubernetes v1.23.3 on Docker 20.10.12 ...
    ▪ kubelet.housekeeping-interval=5m
    ▪ Generating certificates and keys ...
    ▪ Booting up control plane ...
    ▪ Configuring RBAC rules ...
    ▪ Using image gcr.io/k8s-minikube/storage-provisioner:v5
🌟  Enabled addons: storage-provisioner, default-storageclass
🔎  Verifying Kubernetes components...
🏄  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
lulu:docker-billingapp-v3 lstabile$ minikube status
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

Lo que vamos a hacer a continuación es detenerlo, eliminarlo y quedarnos con el de _Docker_. 

```console
lulu:~ lstabile$ minikube stop
✋  Stopping node "minikube"  ...
🛑  1 node stopped.
lulu:docker-billingapp-v3 lstabile$ minikube delete
🔥  Deleting "minikube" in virtualbox ...
💀  Removed all traces of the "minikube" cluster.
lulu:docker-billingapp-v3 lstabile$ minikube start 
😄  minikube v1.25.2 on Darwin 10.13.6
✨  Automatically selected the docker driver. Other choices: virtualbox, ssh
👍  Starting control plane node minikube in cluster minikube
🚜  Pulling base image ...
🔥  Creating docker container (CPUs=2, Memory=1985MB) ...
🐳  Preparing Kubernetes v1.23.3 on Docker 20.10.12 ...
    ▪ kubelet.housekeeping-interval=5m
    ▪ Generating certificates and keys ...
    ▪ Booting up control plane ...
    ▪ Configuring RBAC rules ...
🔎  Verifying Kubernetes components...
    ▪ Using image gcr.io/k8s-minikube/storage-provisioner:v5
🌟  Enabled addons: storage-provisioner, default-storageclass
🏄  Done! kubectl is now configured to use "minikube" cluster and "default" namespace by default
```

# Orquestación de servicios con Kubernetes

## Crear un pod y un servicio desde línea de comandos

Para familiarizarnos con Kubernetes vamos a crear un POD y exponer un servicio. La idea para comenzar es empezar a vre también los comandos más utilizados. Como vimos hasta ahora, con el comando `kubectl` vamos a interactuar con el cluster por medio de la API. Lo que vamos a terminar haciendo es pubilcar un servicio para que un usuario final pueda acceder a él por medio de un navegador web.  Para ello necesitamos tres cosas básicas:

1- Una imagen, que en nuestro caso ya la tenemos en _Docker Hub_
2- Crear el POD con un volumen y una IP. Esta IP igualmente de por sí no es accesible desde afuera del cluster.
3- Crear un servicio asociado al POD para que la funcionalidad sea accesible desde afuera del cluster.

Antes de arrancar vamos a eliminar todos los contenedores creados con `docker compose`. Recordar que `docker compose` sirve también para gestionar orquestaciones, aunque de menor escala. En una terminal ejecutamos `docker ps -a`. El único que deberíamos tener es el contenedor de docker para `minikube`. El siguiente paso es revisar el estado de nuestro cluster de kubernetes con `minikube status`.

```console
lulu:~ lstabile$ docker ps -a
CONTAINER ID   IMAGE                                 COMMAND                  CREATED        STATUS        PORTS                                                                                                                                  NAMES
746cc1cb76e8   gcr.io/k8s-minikube/kicbase:v0.0.30   "/usr/local/bin/entr…"   47 hours ago   Up 47 hours   127.0.0.1:57999->22/tcp, 127.0.0.1:58000->2376/tcp, 127.0.0.1:58002->5000/tcp, 127.0.0.1:58003->8443/tcp, 127.0.0.1:58001->32443/tcp   minikube
lulu:docker-billingapp-v3 lstabile$ minikube status
❗  Executing "docker container inspect minikube --format={{.State.Status}}" took an unusually long time: 2.741080062s
💡  Restarting the docker service may improve performance.
minikube
type: Control Plane
host: Running
kubelet: Running
apiserver: Running
kubeconfig: Configured
```

En caso de tenerlo detenido ejecutamos `minikube start` para que iniciar el cluster. En otra terminal iniciamos el dashboard para ir monitoreando el cluster con `minikube dashboard`. En la parte de PODs debería estar vacía y en la parte de servicios solo debería aparecer uno que es un servicio del cluster. 

Con el nombre de la imagen en docker hub, debemos armar el siguiente comando: `kubectl run kbillingapp --image=sotobotero/udemy-devops:0.0.1 --port=80 80` lo cual indica el nombre del pod que queremos crear `kbillingapp`, el nombre de la imagen y el puerto. Deberá indicar que el pod ha sido creado. con el comando `kubectl get pods` podemos verificar todos los pods.

```console
lulu:~ lstabile$ kubectl run kbillingapp --image=sotobotero/udemy-devops:0.0.1 --port=80 80
pod/kbillingapp created
lulu:~ lstabile$ kubectl get pods
NAME          READY   STATUS    RESTARTS   AGE
kbillingapp   1/1     Running   0          4m40s
```

Para ver los detalles particulares de algún pod, podemos ejecutar `kubectl describe pod NAME` como vemos a continuación:

```console
lulu:docker-billingapp-v3 lstabile$ kubectl describe pod kbillingapp
Name:         kbillingapp
Namespace:    default
Priority:     0
Node:         minikube/192.168.49.2
Start Time:   Mon, 14 Mar 2022 10:57:43 -0300
Labels:       run=kbillingapp
Annotations:  <none>
Status:       Running
IP:           172.17.0.5
IPs:
  IP:  172.17.0.5
Containers:
  kbillingapp:
    Container ID:  docker://d014caad076e6c254d6809bfb991fb03c394312764d7e9e907727a4e2d4dcaa2
    Image:         sotobotero/udemy-devops:0.0.1
    Image ID:      docker-pullable://sotobotero/udemy-devops@sha256:1ab27182ad67fc0392230c8c2b724e3ec220dbf7c02c9d90c5dee948bf66dd8e
    Port:          80/TCP
    Host Port:     0/TCP
    Args:
      80
    State:          Running
      Started:      Mon, 14 Mar 2022 10:58:20 -0300
    Ready:          True
    Restart Count:  0
    Environment:    <none>
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-9dcn4 (ro)
Conditions:
  Type              Status
  Initialized       True 
  Ready             True 
  ContainersReady   True 
  PodScheduled      True 
Volumes:
  kube-api-access-9dcn4:
    Type:                    Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:  3607
    ConfigMapName:           kube-root-ca.crt
    ConfigMapOptional:       <nil>
    DownwardAPI:             true
QoS Class:                   BestEffort
Node-Selectors:              <none>
Tolerations:                 node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                             node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Events:
  Type    Reason     Age   From               Message
  ----    ------     ----  ----               -------
  Normal  Scheduled  15m   default-scheduler  Successfully assigned default/kbillingapp to minikube
  Normal  Pulling    15m   kubelet            Pulling image "sotobotero/udemy-devops:0.0.1"
  Normal  Pulled     14m   kubelet            Successfully pulled image "sotobotero/udemy-devops:0.0.1" in 30.5816156s
  Normal  Created    14m   kubelet            Created container kbillingapp
  Normal  Started    14m   kubelet            Started container kbillingapp
```

Podemos obtener la misma información por medio del dashboard, yendo a Pods e ingresando en este particular. Vemos que el pod esta ejecutándose y la IP es 172.17.0.5; sin embargo la misma no es accesible de afuera del cluster. Solo puede ser accedido por otros pod u otros servicios dentro del cluster. Para que el pod sea accedido desde afuera del cluster, tenemos que asociarle un servicio al pod y es lo que haremos a continuación:

```console
lulu:docker-billingapp-v3 lstabile$ kubectl expose pod kbillingapp --type=LoadBalancer --port=8080 --target-port=80
service/kbillingapp exposed
```

Básicamente lo que hacemos es exponer el pod kbillingapp hacia afuera por medio del puerto 8080 y las peticiones a ese puerto se hacen por medio de un balanceador de carga hacia el puerto 80 del pod que es el que definimos en el mismo. Con `kubectl get services` vemos el servicio que hemos creado. De forma similar, con `kubectl describe service kbillingapp` mostramos la información de los servicios asociados al pod.

```console
lulu:docker-billingapp-v3 lstabile$ kubectl get services
NAME          TYPE           CLUSTER-IP     EXTERNAL-IP   PORT(S)          AGE
kbillingapp   LoadBalancer   10.98.82.102   <pending>     8080:31560/TCP   6m5s
kubernetes    ClusterIP      10.96.0.1      <none>        443/TCP          2d
```

Este servicio es accesible desde el navegador a través de la IP externa pero en la salida de arriba observamos que en `EXTERNAL-IP` figura `<pending>`. Esto es porque en minikube, para exponerlo tenemos que ejecutar el comando de abajo. Si estuviéramos trabajando con un cúlster gestionado o con un clúster que tenga varios nodos (en un entorno real), con que hubiésemos hecho lo de arriba ya estaría expuesto hacia afuera.

```console
lulu:~ lstabile$ minikube service kbillingapp
```

Luego, para eliminar un servicio ejecutamos `kubectl delete service kbillingapp` y un pod con `kubectl delete pod kbillingapp`

```console
lulu:~ lstabile$ kubectl delete service kbillingapp
service "kbillingapp" deleted
```

## Crear servicios más complejos con archivos de configuración

Hasta ahora hemos creado los pods y lo servicios por línea de comandos. A partir de ahora crearemos un servicio un poco más complejo por lo que utilizaremos archivos de configuración. Básicamente tendremos dos pods que van a respresentar dos aplicaciones que son: un manejador de base de datos Postgres y un administrador de base de datos web que es PgAdmin. Por encima montaremos un servicio que podrá acceder a esos dos pods de tal manera que un usuario pueda acceder por medio de un navegador web y realizar la administración de la base de datos directamente al motor o al  PgAdmin.  También dejaremos un servicio alternativo que el cliente puede acceder desde afuera a una interfaz web que acceda directamente a la base de datos. 

![k8s-postgres](https://user-images.githubusercontent.com/1918392/158636757-cd38740a-6128-4cd1-a528-9fc0c1d7f306.png)

El pod de base de datos lo que contiene es un una imagen de Postgres, un volumen que es donde vamos a almacenar todos los datos. Lo montamos como un volumen de modo que cuando el pod se elimine no afecte a la información ingresada. Montaremos también otro volumen que es donde mantendremos los scripts de inicialización de ese pod de tal manera que cuando ese pod se inicie, se cree una base de datos propia que usaremos más adelante y unos usuarios. 

Vamos a terminar con toda la infraestructura necesaria para trabajar con una base de datos, antes que pasemos a instalar la aplicación. 

Lo primero que vamos a hacer es crear los archivos o manifiestos de las aplicaciones (de los pods). Vamos a crear un deployment para _Postgres_ y otro para el _PgAdmin_. El deployment del _Postgres_ va a utilizar archivos de configuración para almacenar usuarios y contraseñas, y también lo que es la definición de los volúmenes para almacenar los datos de la base. 

Arrancamos por crear los archivos de configuración que van a tener los usuarios para la base de datos y los usuarios para acceder al _PgAdmin_. Cuando trabajamos con _Kubernetes_ tenemos diferentes tipos de archivos de configuración como ser _deployments_, _volumes_, _secrets_, _configMaps_, etc. Comenzamos viendo los archivos de tipo _secret_.

### Encriptar variables de entorno sensibles (Secrets)

Los archivos _secrets_ los vamos a utilizar para almacenar información que es confidencial por lo que lo tenemos que tener encriptado. Creamos entonces un archivo que llamamos _secret-dev.yml_. _Secret_ refiere al tipo del archivo y _dev_ a que lo utilizaremos para el ambiente de desarrollo. El contenido del mismo es el de abajo y lo explicaremos a continuación:

```yml
#object that store enviroments variables that could be have sensitive data like a password
apiVersion: v1
kind: Secret
metadata:
  name: postgres-secret
  labels:
    app: postgres
    #meant that we can use arbitrary key pair values
type: Opaque
data:
  POSTGRES_DB: cG9zdGdyZXM=
  POSTGRES_USER: cG9zdGdyZXM=
  POSTGRES_PASSWORD: cXdlcnR5
```

El primer atributo que debemos indicar es la versión de la api que vamos a utilizar. Esto es la versión de la api-server  del cluster de Kubernetes que vamos a utilizar. Para saber cual es esa versión podemos ejecutar `kubectl api-versions`. El siguiente atributo es el tipo de archivo, para que el clúster que lo esta procesando sepa como tratarlo. Por ejemplo si se trata de un _Secret_ sabrá que la información que se encuentra en la sección `data` esta codificada en base 64. En la sección `data` los datos indican básicamente la base de datos por defecto, el usuario y la contraseña. Esa información está encriptada lo cual lo podemos hacer de forma bien sencilla ejecutando `echo -n "postgres" | base64`, lo cual devuelve la el resultado de codificar la palabra "postgres" en base 64. Para saber cual es el valor podemos ejecutar el reverso con `echo cG9zdGdyZXM= | base64 -d` lo cual devuelve `postgres`.

El atributo `type: Opaque` indica que lo que vamos a definir en la sección `data` son datos arbitrarios. Lo que se encuenta en la sección metadata es justamente eso, información del propio archivo como ser el nombre (`name`) y las etiquetas (`labels`). Las etiquetas nos van a servir para luego agrupar y poder hacer consultas. 

Este es básicamente el primer archivo que necesitamos para crear nuestro primer pod (el del manejador de base de datos Postgres). 

Ahora nos vamos a crear otro archivo para el otro pod (PgAdmin) que llamamos `secret-pgadmin.yml` con el siguiente contenido. 

```yml
#object that store enviroments variables that could be have sensitive data like a password
apiVersion: v1
kind: Secret
metadata:
  name: pgadmin-secret
  labels:
    app: postgres
    #meant that we can use arbitrary key pair values
type: Opaque
data:
  PGADMIN_DEFAULT_EMAIL: YWRtaW5AYWRtaW4uY29t
  PGADMIN_DEFAULT_PASSWORD: cXdlcnR5
  PGADMIN_PORT: ODA=
```

Como podemos observar el contenido de este otro archivo tiene la misma estructura que el definido anteriormente para el otro pod. Lo único que cambian son las variables y esto es porque son los nombres que entienen tanto una (postgres) como la otra imagen (pgadmin). Estas variables las tomamos de la documantación de la misma publicada en _docker hub_. 

Entonces ahora ya tenemos definidos los parámetros que vamos a usar para ambas imágenes. Nos queda definir los volúmenes y las imágenes de cada uno de los pods.

## Almacenamiento: _Persistence Volumes_, _Claims_ y _ConfigMaps_

El _Persistence Volume_ no es otra cosa más que almacenamiento. Es como si tuvieramos un disco duro. Es capacidad de almacenamiento independiente del ciclo de vida de los _pods_ que lo utilicen. Como vimos antes, los _pods_ son efímeros por lo que en cualquier momento se pueden eliminar y volver a recrear. Con el fin de que no perder información estamos usando volúmenes. En el archivo de _Persistence Volume_ justamente lo que hacemos es definir entonces un volumen.

Creamos un archivo con el nombre _persistence-volume.yml_ con el siguiente contenido, el cual detallamos a continuación.

```yml
#persistence volumen (PV) is a piece of storage that have idependent lifecycle from pods 
#thees preserve data throug restarting, rescheduling and even deleting pods
#PersistenceVolumeCalin is a request for storage by the user that can be fulfilled by teh PV
kind: PersistentVolume
#version of ApiServer on control panel node (/api/v1) check using kubectl api-versions
apiVersion: v1
metadata:
  name: postgres-volume
  labels:
    #it is a plugin support many like amazon EBS azure disk etc.  local = local storage devices mounted on nodes.
    type: local
    app: postgres
spec:
  storageClassName: manual
  capacity:
    storage: 5Gi
    #many pods on shcheduled on differents nodes can read and write
  accessModes:
    - ReadWriteMany
    #path on cluster's node
  hostPath:
    path: "/mnt/data/"
```

La primera parte es muy parecida al _Secret_ y casi que está presente en todos los archivos. En el archivo de configuración estamos inidcando que vamos a usar almacenamiento local (`type: local`). Vamos a estar utilizando una partición del disco duro de la máquina en la que nosotros estamos trabajando. Abajo en `spec:` le vamos a especificar algunos atributos. 

Con `storageClassName: manual` le indicamos que lo vamos a crear de forma manual (hay varias formas de crearlo). Le damos una capaciad de `5Gi` con tipo de acceso de lectura y escritura. También indicamos que varios pods van a poder acceder al mismo con `ReadWriteMany`. El punto de montaje lo indicamos con `path: /mnt/data/` debajo del atributo `hostPath`.

Luego creamos un _Persistence Volume Claim_ que es la petición que tiene que realzar una aplicación para poder hacer uso de un _Persistence Volume_. Para tal creamos otro archivo que llamamos `persistence-volume-claim.yml` con el siguiente contenido:

```yml
#it is a reques of resource (persistence volume) from a pod by example, the pod claim by a storage throug PVC
kind: PersistentVolumeClaim
apiVersion: v1
metadata:
  name: postgres-claim
  labels:
    app: postgres
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 2Gi
```

En este archivo inidcamos que con este Claim (petición de almacenamiento), vamos a tomar `2Gi` y que vamos a necesitar acceso de lectura y escritura desde múltiples pods. Es importante también el nombre para que lo podamos utilizar (`name: postgres-claim`). 

Finalmente vamos a agregar un último archivo de configuración que es el que tiene las instrucciones para inicializar la base de datos. Creamos entonces el archivo `configmap-postgres-initbd.yml`. Los _ConfigMaps_ hay de muchos tipos y se pueden utilizar de diferentes maneras. A continuación el contenido.

```yml
apiVersion: v1
kind: ConfigMap
metadata:
  name: postgres-init-script-configmap
data:
  initdb.sh: |-
   #!/bin/bash
   set -e
   psql -v ON_ERROR_STOP=1 --username "$POSTGRES_USER" --dbname "$POSTGRES_DB" <<-EOSQL
    CREATE USER billingapp WITH PASSWORD 'qwerty';
    CREATE DATABASE billingapp_db;
    GRANT ALL PRIVILEGES ON DATABASE billingapp_db TO billingapp;
   EOSQL
```

En este caso lo vamos a utilizar para pasar unos comandos a la shell. Básicamente que se conecte a la base de datos, que nos cree un usuario y que le asigne una contraseña. Luego le indicamos que cree una base de datos y que le asigne privilegios a ese usuario a esa base de datos. La parte de arriba es al igual que hasta ahora la metadata del archivo. Como vemos el tipo es _ConfigMap_ (`kind: ConfigMap`) y no le pasamos ningun label. En la parte de los datos simplemente una shell que se va a ejecutar. 

Lo que nos queda por hacer es construir el pods como tal para unir todo ésto con las imágenes. Esto lo haremos por medio de un archivo de configuración de tipo `deployment`. En lugar de crearnos un pod, vamos a crearnos un deployment, el cual contiene el estado deseado de la aplicación. 

## Definir el estado deseado de la aplicación (deployment o manifiesto)

Lo que nos queda por hacer es construir los pods como tal junto con las imágenes que ya están publicadas en _docker hub_. Ésto lo vamos a meter dentro de un archivo de configuración que se llama `deployment`. 

A través de éste archivo de configuración definimos el estado deseado de las las aplicaciones. Arrancamos por la aplicación _Postgres_ y seguimos por _PgAdmin_. 

Arrancamos con la aplicación _Postgres_. Creamos un archivo llamado `deployment-postgres.yml` con el contenido de abajo el cual detallaremos a continuación.

```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: postgres-deployment
  labels:
    app: postgres
spec:
#Pods number replicates
  replicas: 1
  #Define how the Deployment identify the pods that it could manage
  selector: 
    matchLabels:
     app: postgres
     #pod template specification
  template:
    metadata:
    #define the labels for all pods
      labels:
        app: postgres       
    spec:
      containers:
        - name: postgres
          image: postgres:latest
          imagePullPolicy: IfNotPresent
          #open the port to allow send and receive traffic in teh container
          ports:
            - containerPort: 5432
            #read envars from secret file
          envFrom:
            - secretRef:
                name: postgres-secret
          volumeMounts:
          #This is the path in the container on which the mounting will take place.
            - mountPath: /var/lib/postgresql/data
              name: postgredb
            - mountPath: /docker-entrypoint-initdb.d
              name : init-script
      volumes:
        - name: postgredb
          persistentVolumeClaim:
            claimName: postgres-claim
        - name: init-script
          configMap:
             name: postgres-init-script-configmap
```

Al igual que todos, la primera parte es metadata y allí definimos el tipo (`kind: Deployment`), la versión de la api (`apiVersion: apps/v1`), nombre (`name: postgres-deployment`) y etiquetas (`labels:`). Luego en la especificación (`spec:`) lo que hacemos es definir todos los detalles de la imagen y los _pods_ que vamos a tener. Recordamos que los _pods_ son los que se encargan de ejecutar la aplicación. Para una misma aplicación uno puede tener uno o más _pods_. En este caso por tratarse de un manejador de base de datos, para evitar potenciales problemas de concurrencia, etc. vamos a trabajar con un único _pod_ (`replicas: 1`). Por eso no creamos el pod manualmente. Cuando este archivo de configuración se ejecute se va a crear uno o varios _pods_; los que nosotros indiquemos en `replicas`.

En la parte de selectores (`selector`) le estamos indicando como va a identificar los distintos _pods_. Básicamente en la parte de `matchLabels:` le estamos indicando que cuando se creen esos pods le asigne la etiqueta (`label`) que está dentro del `template` `app: postgres`. Es para que el clúster como tal sepa como identificar los pods que pertenezcan a esta misma aplicación. 

```yml
  #Pods number replicates
  replicas: 1
  #Define how the Deployment identify the pods that it could manage
  selector: 
    matchLabels:
     app: postgres
     #pod template specification
  template:
    metadata:
    #define the labels for all pods
      labels:
        app: postgres 
```

Luego, debajo del segundo `sprec` tenemos la definición del contenedor como tal. Le asignamos un nombre y le indicamos la imagen de la cual va a partir. Con `imagePullPolicy: IfNotPresent` le indicamos que la descargue de _docker hub_ en caso de que no la tenga local. También le indicamos los puertos (`ports`) mediante los cuales va a estar escuchando el contenedor (`containerPort`). En este caso es `5432`. A continuación le inidicamos diferentes parámetros que son las variables de entorno (`envFrom`). Aquí es donde nosotros le vamos a indicar el archivo de configuración `Secret` que definimos anteriormente por medio del atributo `secretRef`. De este modo cuando el pod se inicialice el clúster va a poblar las variables de entorno dentro del contenedor con los valores que tiene definido en el archivo `secret-dev.yml`. 

```yml
    spec:
      containers:
        - name: postgres
          image: postgres:latest
          imagePullPolicy: IfNotPresent
          #open the port to allow send and receive traffic in teh container
          ports:
            - containerPort: 5432
            #read envars from secret file
          envFrom:
            - secretRef:
                name: postgres-secret
```

Luego vamos a utilizar los volúmenes (`volumeMounts`). Como la base de datos por defecto utiliza la ruta a continuación para almacenar la información, la referenciamos con el atributo `mountPath: /var/lib/postgresql/data`. Esta información sale de la documentación de la imagen en _docker hub_. Este volumen no es efímero y mantiene un ciclo de vida independiente del _pod_. Lo referenciamos con el nombre `name: postgredb` el cual describimos un poco más abajo en ese mismo archivo en donde definimos dos volúmenes. El primero `postgredb` es el que tiene que ver con toda la parte de almacenar los datos y el otro `init-script` ese el que guarda el script de inicialización que definimos en el _configMap_. Este último lo estamos cargando como un volúmen aunque ahí solo tendremos el archivo `configmap-postgres-initdb.yml`. En cuanto al primer volumen, el mismo va a ser variable porque es donde vamos a ir almacenando toda la información de la base de datos. La petición para hacer uso de ese volumen lo hacemos por medio del _Persistence Volume Claim_ definido en el archivo `persistence-volume-claim.yml` por medio del nombre `postgres-claim`. Todas las referencias se hacen por medio del atributo de metadata `name`. 

En cuanto al `mountPath: /docker-entrypoint-initdb.d` se obtiene también de la documentación de la imagen de Postgres publicada en _docker hub_ ([https://hub.docker.com/_/postgres](https://hub.docker.com/_/postgres) en la sección _Initialization Script_) y es justamente donde tiene que estar los scripts de inicialización de la base de datos. 

```yml
          volumeMounts:
          #This is the path in the container on which the mounting will take place.
            - mountPath: /var/lib/postgresql/data
              name: postgredb
            - mountPath: /docker-entrypoint-initdb.d
              name : init-script
      volumes:
        - name: postgredb
          persistentVolumeClaim:
            claimName: postgres-claim
        - name: init-script
          configMap:
             name: postgres-init-script-configmap
```

Esto es todo lo que necesitamos para la primera aplicación de _Postgres_. Para la aplicación del _PgAdmin_ definimos otro archivo que llamamos `deployment-pgadmin.yml` con el siguiente contenido.

```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pgadmin-deployment
spec:
  selector:
   matchLabels:
    app: pgadmin
  replicas: 1
  template:
    metadata:
      labels:
        app: pgadmin
    spec:
      containers:
        - name: pgadmin4
          image: dpage/pgadmin4        
          envFrom:
            - secretRef:
                name: pgadmin-secret
          ports:
            - containerPort: 80
              name: pgadminport
```

Nuevamente en la primera sección le especificamos el tipo `Deployment`. En la metadata el nombre (`name: pgadmin-deployment`) es como lo vamos a referenciar desde el servicio. Luego en `spec` inidcamos como va a ser el _pod_, el cual va a tener una única réplica, y la especificación de la imagen. Específicamente va a descargar la imagen `dpage/pgadmin4` y le va a dar el nombre `pgadmin4`. Al igual que la imagen de _Postgres_ esta haciendo referencia a un configMap con variables de entorno (puerto por defecto, usuario y contraseña) que habíamos definido en el archivo `secret-pgadmin.yml`. Lo último tenemos el puerto que nosotros abrimos dentro del contenedor (`containerPort: 80`). 

Lo que nos queda por hacer es definir los servicos. Si bien ya tenemos las aplicaciones corriendo en el clúster, las mismas no son visibles desde afuera. 

## Acceso a las aplicaciones desde afuera del clúster (definición de servicios)

En esta sección habilitaremos el acceso a las aplicaciones desde afuera del clúster. Haremos un servicio para el contenedor que corre _PgAdmin_ y otro para _Postgres_. Definiremos dos dos archivos, uno para cada servicio. El primero, que es para el servicio de _Postgres_ se llama `service-postgres.yml` cuyo contenido aparece a continuación.

````yml
kind: Service
apiVersion: v1
metadata:
  name: postgres-service
  labels:
    app: postgres
spec:  
  ports:
  - name: postgres
    port: 5432
    nodePort : 30432 
  #type: LoadBalancer
  type: NodePort
  selector:
   app: postgres
````

Como hasta ahora en la primera parte del archivo definimos el tipo (`kind: Service`) y la versión de la API (`apiVersion: v1`). En la sección de metadatos definimos el nombre (`name: postgres-service`) y las etiquetas (`app: postgres`) al igual que lo hicimos hasta ahora. En la especificación (`sprec:`) le indicamos que vamos a tener un puerto interno (`port: 5432`) y que vamos a exponer hacia el exterior un puerto externo `nodePort : 30432`. El tipo, al ser una unico pod le asignamos `NodePort`. Si tuviéramos más de un pod eligiríamos `LoadBalancer` para balancear la carga entre los _pods_. 

El siguiente servicio será para el contenedor de _PgAdmin_ por lo que creamos un archivo con el nombre `service-pgadmin.yml`. Casi es idéntico al anterior, con el nodo interno `80` y el externo `30200` definido en la sección `ports`. 

```yml
apiVersion: v1
kind: Service
metadata:
  name: pgadmin-service
  labels:
    app: pgadmin
spec:
  selector:
   app: pgadmin
  type: NodePort
  ports:
   - port: 80
     nodePort: 30200
```

Definido los archivos lo que resta es hacer la ejecución con el cluster de Kubernetes. Por medio de la herramienta `kubectl` nos vamos a conectar con el clúster haciéndo uso de la api-server. 

## Crear los  objetos en el clúster y probar los servicios

Para crear los objetos en el clúster, abrimos una consola y vamos al directorio donde se encuentran los archivos de configuración definidos hasta ahora. 

```console
/Users/lstabile/Courses/Devops/Kubernetes/devops_v4
lulu:devops_v4 lstabile$ ls -la
total 72
drwxr-xr-x@ 11 lstabile  staff   374 Feb 19  2021 .
drwxr-xr-x@  7 lstabile  staff   238 Mar 15 12:30 ..
-rw-r--r--@  1 lstabile  staff   375 Feb 18  2021 configmap-postgres-initbd.yaml
-rw-r--r--@  1 lstabile  staff   454 Feb 18  2021 deployment-pgadmin.yaml
-rw-r--r--@  1 lstabile  staff  1263 Feb 18  2021 deployment-postgres.yaml
-rw-r--r--@  1 lstabile  staff   327 Feb 18  2021 persistence-volume-claim.yaml
-rw-r--r--@  1 lstabile  staff   800 Feb 19  2021 persistence-volume.yaml
-rw-r--r--@  1 lstabile  staff   341 Feb 18  2021 secret-dev.yaml
-rw-r--r--@  1 lstabile  staff   355 Feb 18  2021 secret-pgadmin.yaml
-rw-r--r--@  1 lstabile  staff   184 Feb 18  2021 service-pgadmin.yaml
-rw-r--r--@  1 lstabile  staff   232 Feb 18  2021 service-postgres.yaml
```

Revisamos el estado del cluster con `minikube status`. Con la herramienta `kubectl` que utilizaremos para interactuar con el clúster podemos crear uno a uno los objetos o todos a la vez. Arrancaremos con la primera alternativa y luego lo haremos todo en conjunto.

Para crear el objeto `Secret` ejecutamos `kubectl apply -f secret-dev.yaml`.

```console
lulu:devops_v4 lstabile$ kubectl apply -f secret-dev.yaml 
secret/postgres-secret created
```

Podemos abrir en dashboard ejecutando desde otra consola `minikube dashboard` e ir a la sección _Config and Storage_ donde veremos el objeto con nombre `postgres-secret`. Podemos ingresar y ver los detalles. Repetimos el proceso para el siguiente Secret `secret-pgadmin.yaml` (`kubectl apply -f secret-pgadmin.yaml`).

Ahora que ya tenemos los Secrets, vamos a aplicar el ConfigMap.

```console
lulu:devops_v4 lstabile$ kubectl apply -f configmap-postgres-initbd.yaml 
configmap/postgres-init-script-configmap created
```

Al igual que antes podemos verlo en el dashboard, también en la sección _Config and Storage_. Ya tenemos los Secrets y los ConfigMaps por lo que vamos a aplicar la parte de los Volúmenes `persistence-volume.yaml` y `persistence-volume-claim.yaml`. En el dashboard lo verificamos en la parte de _Volumes_.

```console
lulu:devops_v4 lstabile$ kubectl apply -f persistence-volume.yaml 
persistentvolume/postgres-volume created
lulu:devops_v4 lstabile$ kubectl apply -f persistence-volume-claim.yaml 
persistentvolumeclaim/postgres-claim created
```

Una vez creados los _Secrets_, _ConfigMaps_, _PV_ y _PVC_ ya podemos crear los _Deployments_.

```console
lulu:devops_v4 lstabile$ kubectl apply -f deployment-postgres.yaml 
deployment.apps/postgres-deployment created
lulu:devops_v4 lstabile$ kubectl apply -f deployment-pgadmin.yaml 
deployment.apps/pgadmin-deployment created
```

En el dashboard vamos a la parte de _Deployments_ y los veremos los dos objetos creados. Esto nos debió haber creado también los _Pods_ por lo que aprovechamos el dashboard para verificarlo también. En la parte de los _Pods_, haciendo click en los tres puntitos que aparecen para cada uno en la derecha podemos ver entre varias opciones los _Logs_ asociados al mismo. 

Lo que nos queda es levantar los servicios.

```console
lulu:devops_v4 lstabile$ kubectl apply -f service-postgres.yaml 
service/postgres-service created
lulu:devops_v4 lstabile$ kubectl apply -f service-pgadmin.yaml 
service/pgadmin-service created
```

Al igual que antes, lo verificamos en el dashboard. También lo podríamos haber hecho desde la consola ejecutando `kubectl get all`. Podemos también ejecutar `kubectl get pods`, `kubectl get services`, etcétera.

```console
lulu:devops_v4 lstabile$ kubectl get all
NAME                                      READY   STATUS    RESTARTS   AGE
pod/pgadmin-deployment-54db4cf9d4-2nrb7   1/1     Running   0          11m
pod/postgres-deployment-b489494bf-zlc9j   1/1     Running   0          12m

NAME                       TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
service/kubernetes         ClusterIP   10.96.0.1       <none>        443/TCP          3d2h
service/pgadmin-service    NodePort    10.104.163.17   <none>        80:30200/TCP     3m58s
service/postgres-service   NodePort    10.96.213.51    <none>        5432:30432/TCP   4m5s

NAME                                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/pgadmin-deployment    1/1     1            1           12m
deployment.apps/postgres-deployment   1/1     1            1           12m

NAME                                            DESIRED   CURRENT   READY   AGE
replicaset.apps/pgadmin-deployment-54db4cf9d4   1         1         1       12m
replicaset.apps/postgres-deployment-b489494bf   1         1         1       12m
```

Nos queda por probar que todo esté funcionando. Este procedimiento es para Docker sobre Linux. Sirve también para VirtualBox sobre Linux y Mac. En caso de estar utilizando _Docker Desktop_ (Mac o Windows) ir a la sección de más abajo titulada [Problemas para acceder a los servicios](https://github.com/lstabile/devops/wiki/Kubernetes#problemas-al-acceder-a-los-servicios).  Lo primero que tenemos que saber es la IP del clúster, la cual la podemos saber a través de `minikube ip`. Luego, el puerto de cada uno de los servicios lo podemos obtener por medio del comando `kubectl get services`. 

```console
lulu:devops_v4 lstabile$ minikube ip
192.168.49.2
lulu:devops_v4 lstabile$ kubectl get services
NAME               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
kubernetes         ClusterIP   10.96.0.1       <none>        443/TCP          3d3h
pgadmin-service    NodePort    10.104.163.17   <none>        80:30200/TCP     18m
postgres-service   NodePort    10.96.213.51    <none>        5432:30432/TCP   18m
```

Por lo que accediendo desde un navegador a 192.168.49.2:30200 accedemos al _PgAdmin_ y a  192.168.49.2:30432 al _Postgres_. Desde el PgAdmin creamos una conexión a manejador de base de datos. Esta puede ser por medio de la IP y puerto interno, es decir, `10.96.213.51:5432` o, dado que se presenta como un servicio hacia afuera, con la IP del clúster y el puerto externo que es `192.168.49.2:30432`. 

De esta forma concluimos lo que es levantar un servicio de base de datos utilizando dos Pods utilizando el clúster de Kubernetes. Nos va a quedar luego levantar una aplicación _Angular_, que se expodrá hacia afura a través de otro servicio y una aplicación de backend que es una api de microservicios sobre _Spring Boot_. 

## Eliminar y recrear la orquestación del servicio

En esta sección veremos como eliminar todo y volverlo a recrear. Lo que hacemos es parados en el directorio donde están los archivos de configuración de los objetos ejecutamos `kubectl delete -f ./` lo que se interpreta como dar de baja todos los objetos cuyos archivos de configuración están en el directorio actual. 

```console
lulu:devops_v4 lstabile$ kubectl delete -f ./
configmap "postgres-init-script-configmap" deleted
deployment.apps "pgadmin-deployment" deleted
deployment.apps "postgres-deployment" deleted
persistentvolumeclaim "postgres-claim" deleted
persistentvolume "postgres-volume" deleted
secret "postgres-secret" deleted
secret "pgadmin-secret" deleted
service "pgadmin-service" deleted
service "postgres-service" deleted
```

Como el clúster lo tenemos como un contenedor de _Docker_, podemos ver el estado ejecutando `docker ps -a`. De esta forma podemos ver la información del contenedor de minikube ejecutándose sobre _Docker_. Lo que queremos ver ahora es si en esa máquina virtual tenemos la información de la base de datos. Ejecutamos `docker exec -it minikube /bin/bash` para acceder al nodo del clúster de minikube y levantar una consola bash. Desde esa consola podemos ver el contendido del directorio donde montamos los datos del manejador de base de datos (`ls -la /mnt/data/`).

```console
lulu:devops_v4 lstabile$ docker exec -it minikube /bin/bash
root@minikube:/# ls -la /mnt/data/
total 132
drwx------ 19  999 root    4096 Mar 15 17:54 .
drwxr-xr-x  1 root root    4096 Mar 15 16:54 ..
-rw-------  1  999 docker     3 Mar 15 16:54 PG_VERSION
drwx------  6  999 docker  4096 Mar 15 16:55 base
drwx------  2  999 docker  4096 Mar 15 16:56 global
drwx------  2  999 docker  4096 Mar 15 16:54 pg_commit_ts
drwx------  2  999 docker  4096 Mar 15 16:54 pg_dynshmem
-rw-------  1  999 docker  4821 Mar 15 16:54 pg_hba.conf
-rw-------  1  999 docker  1636 Mar 15 16:54 pg_ident.conf
drwx------  4  999 docker  4096 Mar 15 17:54 pg_logical
drwx------  4  999 docker  4096 Mar 15 16:54 pg_multixact
drwx------  2  999 docker  4096 Mar 15 16:54 pg_notify
drwx------  2  999 docker  4096 Mar 15 16:54 pg_replslot
drwx------  2  999 docker  4096 Mar 15 16:54 pg_serial
drwx------  2  999 docker  4096 Mar 15 16:54 pg_snapshots
drwx------  2  999 docker  4096 Mar 15 17:54 pg_stat
drwx------  2  999 docker  4096 Mar 15 17:54 pg_stat_tmp
drwx------  2  999 docker  4096 Mar 15 16:54 pg_subtrans
drwx------  2  999 docker  4096 Mar 15 16:54 pg_tblspc
drwx------  2  999 docker  4096 Mar 15 16:54 pg_twophase
drwx------  3  999 docker  4096 Mar 15 16:54 pg_wal
drwx------  2  999 docker  4096 Mar 15 16:54 pg_xact
-rw-------  1  999 docker    88 Mar 15 16:54 postgresql.auto.conf
-rw-------  1  999 docker 28835 Mar 15 16:54 postgresql.conf
-rw-------  1  999 docker    36 Mar 15 16:55 postmaster.opts
root@minikube:/# 
```

Podemos ver que los archivos se han creado hace unos pocos minutos, empezamos a trabajar. De hecho podemos ver que por más que hayamos eliminado todos los objetos del clúster, los datos permanecen ahí. Una vez que lo iniciemos nuevamente, la aplicación va a volver a leer desde aquí. Nos desconectamos simplemente con `exit`. 

Para levantar todo junto ejecutamos `kubectl apply -f ./` para indicarle que aplique toda la configuración en el directorio actual.

```console
lulu:devops_v4 lstabile$ kubectl apply -f ./
configmap/postgres-init-script-configmap created
deployment.apps/pgadmin-deployment created
deployment.apps/postgres-deployment created
persistentvolumeclaim/postgres-claim created
persistentvolume/postgres-volume created
secret/postgres-secret created
secret/pgadmin-secret created
service/pgadmin-service created
service/postgres-service created
```

### Problemas al acceder a los servicios

En caso de trabajar con _Docker Desktop_, al intentar acceder al servicio desde afuera es posible que obtengamos el siguiente mensaje, se abra el navegador pero nos devuelva un error de que no se pudo conectar.

```console
lulu:devops_v4 lstabile$ minikube service pgadmin-service
🏃  Starting tunnel for service pgadmin-service.
🎉  Opening service default/pgadmin-service in default browser...
❗  Because you are using a Docker driver on darwin, the terminal needs to be open to run it.
```

Para ver todos los servicios disponibles en el clúster ejecutamos `minikube service list`. También, para abrir una solicitud podemos ejecutar `minikube service NAME` siendo `NAME` el nombre del servicio. Con `docker port minikube` cuando el túnel esté abierto podemos ver los puertos que expone el cluster si utilizamos _Docker_.

Si ejecutáramos `minikube ssh` podemos acceder al contenedor de minikube y ejecutar `curl` para ver que el servicio está efectivamente levantado. 

#### Workaround para trabajar con Docker

La forma de manejar la interfaz de red en Mac es diferente a como se hace en Linux ([issue#7332](https://github.com/kubernetes/minikube/issues/7332#issuecomment-608133325)). El túnel se crea entre la Mac y el Clúster en lugar del Node IP ejecutando el comando `minikube service pgadmin-service` desde una consola aparte. Los pasos que debemos seguir para acceder al servicio son los siguientes:

1. Obtener la IP del clúster. En este caso para acceder al servicio pgadmin-service es `10.109.77.68`.

```console
lulu:devops_v4 lstabile$ kubectl get svc -o wide
NAME               TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE     SELECTOR
kubernetes         ClusterIP   10.96.0.1       <none>        443/TCP          2m48s   <none>
pgadmin-service    NodePort    10.109.77.68    <none>        80:30200/TCP     29s     app=pgadmin
postgres-service   NodePort    10.98.195.115   <none>        5432:30432/TCP   28s     app=postgres
```
2. Obtener el puerto del túnel. Es `62546` (el cual está antes de la IP del Clúster).

```console
lulu:devops_v4 lstabile$ ps -ef | grep ssh
  501 89988 89962   0 10:22AM ttys001    0:00.03 ssh -o UserKnownHostsFile=/dev/null -o StrictHostKeyChecking=no -N docker@127.0.0.1 -p 62057 -i /Users/lstabile/.minikube/machines/minikube/id_rsa -L 62546:10.109.77.68:80
``` 

3. Acceder desde localhost

```console
lulu:devops_v4 lstabile$ curl http://127.0.0.1:62546
<!DOCTYPE HTML PUBLIC "-//W3C//DTD HTML 3.2 Final//EN">
<title>Redirecting...</title>
<h1>Redirecting...</h1>
<p>You should be redirected automatically to target URL: <a href="/login?next=%2F">/login?next=%2F</a>. If not click the link.
```

En caso de estar trabajando con el objeto _Ingress_ dirigirse a [issue#12089](https://github.com/kubernetes/minikube/pull/12089)

Fuente: [issue#13788](https://github.com/kubernetes/minikube/issues/13788)

#### VirtualBox o Hyperkit

Otra alternativa es trabajar con _VirtualBox_ o _hyperkit_. Para levantar el clúster con _VirtualBox_, iniciando minikube con `minikube start --driver=virtualbox` en caso de que tengamos VirtualBox instalado. 

Para levantar el clúster utilizando _hyperkit_, previo a ejecutar `minikube start --driver=hyperkit` debemos instalarlo con `brew install hyperkit`.

## Orquestar la aplicación Billing App

Ya tenemos claro como realizar orquestaciones dentro de _Kubernetes_ y como trabajar con los principales comandos. Lo que nos queda por hacer es la orquestación de nuestro servicio de facturación, el que hemos venido trabajando. Simplemente vamos a exponer dos servicios más; el frontend que es un servidor _nginx_ que tiene la aplicación en _Angular_ y el backend, que es el microservicio escrito en _Spring Boot_. Lo que vamos a hacer es deplegar alta disponibilidad teniendo dos _Pods _para la parte del _frontend_ y tres _Pods_ para la parte del _backend_. 

Como los servidores de _backend_ necesitan acceder al servicio de _Postgres_ lo que hacemos es definirle al mismo una IP fija. Esto se debe a que, como vimos, los Pods son efímeros; entonces cada vez que se eliminan y crean las IPs cambian. Otro detalle a tener en cuenta es las dependencias entre en en _frontend_ y el _backend_. Esto es así básicamente porque la aplicación que corre en el frontend es una aplicación _Angular_ entonces los request hacia el _backend_ van a venir directamente de ahí, sin el preprocesamiento del _nginx_. 

![k8s-billingapp](https://user-images.githubusercontent.com/1918392/158694171-157a2f77-7d32-4c54-8aae-3284dfa6728d.png)

Hasta ahora hemos trabajado con imágenes de _docker hub_. Veremos más adelante como hacer para que en _engine_ de _docker_ apunte al repositorio de minikube de modo que las imágenes que nosotros creemos se creen en el repositorio de minikube y podamos trabajar con imágenes locales. Pasamos entonces a crear dos archivos de _deployment_ y dos _services_ más.

Creamos entonces un directorio _db_ dentro del directorio de trabajo _devops_v5_ y donde colocamos todos los archivos de configuración que tenemos hasta ahora para el servicio de base de datos. Creamos un directorio billingApp_images_v4 con lo que se necesita para generar las imágenes, y otro directorio _billingApps_ en donde vamos a colocar los archivos de configuración para los dos _deployments_ y para los dos _services_. 

Arrancamos apuntando al _engine_ de _docker_ apuntando al repositorio de _minikube_. El comando `minikube docker-env` vemos la configuración necesaria para apuntar al repositorio de _minikube_. Lo aplicamos con el comando `eval $(minikube -p minikube docker-env)`, tal como se muestra al final del primero. Esta configuración solo tendrá efecto dentro de la terminal donde estamos. Cuando salgamos y volvamos a abrir una volverá a apuntar al _docker hub_. 

```console
lulu:devops_v5 lstabile$ minikube docker-env
❗  Executing "docker container inspect minikube --format={{.State.Status}}" took an unusually long time: 2.88405412s
💡  Restarting the docker service may improve performance.
export DOCKER_TLS_VERIFY="1"
export DOCKER_HOST="tcp://127.0.0.1:62058"
export DOCKER_CERT_PATH="/Users/lstabile/.minikube/certs"
export MINIKUBE_ACTIVE_DOCKERD="minikube"

# To point your shell to minikube's docker-daemon, run:
# eval $(minikube -p minikube docker-env)
lulu:devops_v5 lstabile$  eval $(minikube -p minikube docker-env)
```

Continuamos ingresando al directorio _billingApp_images_v4/java_ y construimos la imagen con `docker build` como mostramos a continuación.

```console
lulu:devops_v5 lstabile$ cd billingApp_images_v4/
lulu:billingApp_images_v4 lstabile$ ls
angular	java
lulu:billingApp_images_v4 lstabile$ cd java/
lulu:java lstabile$ ls
Dockerfile			billing-0.0.4-SNAPSHOT.jar
lulu:java lstabile$ cat Dockerfile 
FROM openjdk:8-jdk-alpine
RUN addgroup -S devopsc && adduser -S javams -G devopsc
USER javams:devopsc
ENV JAVA_OPTS=""
ARG JAR_FILE
ADD ${JAR_FILE} app.jar
 # use a volume is mor efficient and speed that filesystem
VOLUME /tmp
EXPOSE 7080
ENTRYPOINT [ "sh", "-c", "java $JAVA_OPTS -Djava.security.egd=file:/dev/./urandom -jar /app.jar" ]

lulu:java lstabile$ docker build -t billingapp-back:0.0.4 --no-cache --build-arg JAR_FILE=./*.jar .
Sending build context to Docker daemon  47.88MB
Step 1/9 : FROM openjdk:8-jdk-alpine
...
Successfully built 40f4e5359bd9
Successfully tagged billingapp-back:0.0.4
```

De la misma manera generamos la imagen del frontend.

```console
lulu:java lstabile$ cd ..
lulu:billingApp_images_v4 lstabile$ cd angular/
lulu:angular lstabile$ ls
Dockerfile	billingApp	nginx.conf
lulu:angular lstabile$ cat Dockerfile 
FROM nginx:alpine
 # use a volume is mor efficient and speed that filesystem
VOLUME /tmp
RUN rm -rf /usr/share/nginx/html/*
COPY nginx.conf /etc/nginx/nginx.conf
COPY billingApp /usr/share/nginx/html
#expose app and 80 for nginx app
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

lulu:angular lstabile$ docker build -t billingapp-front:0.0.4 --no-cache .
Sending build context to Docker daemon  6.591MB
Step 1/7 : FROM nginx:alpine
alpine: Pulling from library/nginx
...
Successfully built 1045bf74b8ac
Successfully tagged billingapp-front:0.0.4
```

Podemos comprobar que se hayan creado correctamente las imágenes ejecutando `docker images ls`.

```console
lulu:angular lstabile$ docker image ls
REPOSITORY                                TAG            IMAGE ID       CREATED         SIZE
billingapp-front                          0.0.4          1045bf74b8ac   2 minutes ago   30MB
billingapp-back                           0.0.4          40f4e5359bd9   6 minutes ago   153MB
...
```

Volvemos la directorio de buillingApp que es donde vamos a colocar los archivos de configuración para crear los _deployments_ y los _services_ que nos faltan. Arrancamos creando un archivo que llamamos `deployment-billing-app-back.yaml` con el siguiente contenido.

```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: billing-app-back-deployment
spec:
  selector:
   matchLabels:
    app: billing-app-back
  replicas: 3
  template:
    metadata:
      labels:
        app: billing-app-back
    spec:
      containers:
        - name: billing-app-back
          image: billingapp-back:0.0.4       
          ports:
            - containerPort: 7080
              name: billingappbport
```

Básicamente le estamos indicando que cree `3` réplicas, que utilice la imagen que acabamos de crear y que utilice el puerto `7080`. 

Creamos a continuación otro archivo con el nombre `deployment-builling-app-front.yaml` con el siguiente contenido.

```yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: billing-app-front-deployment
spec:
  selector:
   matchLabels:
    app: billing-app-front
  replicas: 2
  template:
    metadata:
      labels:
        app: billing-app-front
    spec:
      containers:
        - name: billing-app-front
          image: billingapp-front:0.0.4 
          ports:
            - containerPort: 80
              name: billingappfport
```

De la misma manera le indicamos que genere `2` replicas, use la imagen recién creada y que utilice el puerto 80. 

Continuamos con los servicios por lo que creamos otro archivo `service-billingapp-back.yaml` con el siguiente contenido.

```yml
kind: Service
apiVersion: v1
metadata:
  name: billing-app-back-service
  labels:
    app: billing-app-back
spec:   
  ports:
  - name: billing-app-back
    port: 7080
    nodePort : 30780 
  #type: LoadBalancer
  type: NodePort
  selector:
   app: billing-app-back
```

Nada nuevo en este archivo por lo que pasamos al siguiente. Creamos uno más con el nombre `service-billingapp-front.yaml` cuyo contenido es el siguiente.

```yml
apiVersion: v1
kind: Service
metadata:
  name: billing-app-front-service
  labels:
    app: billing-app-front
spec:
  selector:
   app: billing-app-front
  type: NodePort 
  ports:
   - port: 80
     nodePort: 30100
```

Creado los cuatro archivos pasamos a aplicarlos con `kubectl apply -f ./`.

```console
lulu:billingApp lstabile$ kubectl apply -f ./
deployment.apps/billing-app-back-deployment created
deployment.apps/billing-app-front-deployment created
service/billing-app-back-service created
service/billing-app-front-service created
```

Podemos ver los objetos creados yendo al dashboard (`minikube dashboard`) o ver los objetos desde consola ejecutando `kubectl get all`.

# Comandos útiles

## Minikube

| Comando | Descripción |
|:--------|:------------|
| `minikube start` | iniciar el cluster. Levanta el contenedor de minikube en docker |
| `minikube stop` | detener el contenedor de minikube |
| `minikube status` | mostrar el estado del contenedor de minikube |
| `minikube delete` | eliminar el cluster de minikube |
| `minikube dashboard` | levantar el sitio web de minikube dashboard |
| `minikube service list` | listar los servicios disponibles del cluster |
| `minikube service NAME` | abrir una solicitud para el servicio con nombre `NAME` |
| `minikube config set cpus 2` | configurar el límite de cpu en 2 |
| `minikube config set memory 2g` | configurar el límite de memoria a 2 gigas |

## Kubernetes
| Comando | Descripción |
|:--------|:------------|
| `kubectl run NOMBRE_POD --image=NOMBRE_IMG --port=PORT PORT` | crea un pod y lo ejecuta |
| `kubectl get pods` | listar los pods |
| `kubectl describe pod NOMBRE_POD` | mostrar la información del pod |
| `kubectl delete pod NOMBRE_POD` | eliminar un pod |
| `kubectl expose pod NOMBRE_POD --type=LoadBalancer --port=EXTERNAL_PORT --target-port=INTERNAL_PORT` | exponer un servicio asociado al pod indicado |
| `kubectl get services` | listar los servicios |
| `kubectl describe services NOMBRE_SERVICE` | mostrar la información del servicio NOMBRE_SERVICE |
| `kubectl delete service NOMBRE_SERVICE` | eliminar el servicio |
| `kubectl apply -f FILENAME.yml` | aplicar la configuración indicada en el archivo FILENAME |
| `kubectl get all` | mostrar un resumen de los objetos ejecutándose en el cluster |
| `kubectl apply -f ./` | levantar todos los objetos según la configuraciones del directorio actual |
| `kubectl delete -f ./` | bajar todos los objetos cuyo archivo de configuración está en el directorio actual |
