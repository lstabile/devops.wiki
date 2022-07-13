# Introducción

La integración continua (_CI_) es sin duda la que más visibilidad tiene en lo que es el proceso de _DevOps_. C y consiste en automatizar la gestión de los cambios del código que envían múltiples desarrolladores en un único proyecto de Software. Permite a los desarrolladores hacer _merge_ frecuente en un repositorio central, luego permite que la compilación y pruebas automáticas sean ejecutadas. El sistema de control de versiones es la piedra angular de todo el proceso y permite complementar con pruebas de código automático, revisión de sintaxis, etcétera. 

La entrega continua (_CD_) consiste en que una vez que las nuevas características han sido validadas e integradas en la rama principal del repositorio, partiendo de la integración continua, lo que hacemos es desplegar en los diferentes ambientes; más que nada en los ambientes de pruebas pues todavía faltarán algunas pruebas para liberarlo a producción (más que nada pruebas funcionales). Aunque si llegáramos a un nivel de automatización óptimo, podríamos pasar también a lo que es el despliegue en producción. En este último caso ya estaríamos cumpliendo con lo que es el despliegue continuo.

Entonces, en resumen, la primera fase es automatizar toda la integración del código, la segunda es hacer el despliegue en diferentes entornos, y la tercera es ejecutar todas las pruebas automáticas, incluso funcionales, que sean necesarias para garantizar que podemos entregar un producto en producción. Si conseguimos estas tres podremos decir que tenemos el nivel máximo de prácticas de _DevOps_ (pues hemos conseguido optimizar todo el proceso). Es decir, hemos conseguido que la tecnología, los procesos y las personas trabajen de la mano para conseguir entregar productos mucho más rápido, de mayor calidad en menor tiempo y a menor costo. 

A continuación veremos unos conceptos que nos ayudarán durante la instalación de DevOps:

* **Pipeline**: grupo lógico de actividades, que de manera conjunta realizan una tarea
* **Jenkins**: servidor de automatización OpenSource
* **SonarQube**: plataforma OpenSource para la inspección continua de la calidad del código fuente. Puede ejecutar revisiones en automático
* **Selenium**: framework para probar aplicaciones web. Permite escribir test funcionales de manera sencilla. 

# Instalación del servidor de Integración Continua (Jenkins)

Para instalar Jenkins vamos a utilizar la distribución de blueocean que es un poco más linda gráficamente. También vamos a instalar en esa misma imagen maven. La forma más sencilla es crear un archivo `Dockerfile` con el siguiente contenido y a continuación ejecutar `docker build` como mostramos más abajo.

```Dockerfile
FROM jenkinsci/blueocean
USER root
RUN apk update && apk add wget
RUN  wget --no-verbose -O /tmp/apache-maven-3.6.3-bin.tar.gz https://downloads.apache.org/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
RUN tar xzf /tmp/apache-maven-3.6.3-bin.tar.gz -C /opt/ 
RUN ln -s  /opt/apache-maven-3.6.3 /opt/maven 
RUN ln -s /opt/maven/bin/mvn /usr/local/bin 
RUN rm /tmp/apache-maven-3.6.3-bin.tar.gz 
RUN chown jenkins:jenkins /opt/maven;

ENV MAVEN_HOME=/opt/mvn

USER jenkins
```

```console
lstabile@lulu:~$ mkdir jenkins
lstabile@lulu:~$ cd jenkins/
lstabile@lulu:~/jenkins$ touch Dockerfile
lstabile@lulu:~/jenkins$ vi Dockerfile
lstabile@lulu:~/jenkins$ docker build -t jenkins/blueocean_ci --no-cache .
Sending build context to Docker daemon  2.048kB
Step 1/11 : FROM jenkinsci/blueocean
 ---> fc1cfc03f42f
Step 2/11 : USER root
 ---> Running in df8ebf125630
Removing intermediate container df8ebf125630
 ---> c339bd2fcf10
Step 3/11 : RUN apk update && apk add wget
 ---> Running in 0ebdc2c47f32
fetch https://dl-cdn.alpinelinux.org/alpine/v3.15/main/x86_64/APKINDEX.tar.gz
fetch https://dl-cdn.alpinelinux.org/alpine/v3.15/community/x86_64/APKINDEX.tar.gz
v3.15.4-164-g5ff351d78e [https://dl-cdn.alpinelinux.org/alpine/v3.15/main]
v3.15.4-165-gf31a770f5f [https://dl-cdn.alpinelinux.org/alpine/v3.15/community]
OK: 15860 distinct packages available
(1/2) Installing libidn2 (2.3.2-r0)
(2/2) Installing wget (1.21.2-r2)
Executing busybox-1.34.1-r5.trigger
Executing glibc-bin-2.33-r0.trigger
/usr/glibc-compat/sbin/ldconfig: /usr/glibc-compat/lib/ld-linux-x86-64.so.2 is not a symbolic link

OK: 315 MiB in 93 packages
Removing intermediate container 0ebdc2c47f32
 ---> 28c1562e3340
Step 4/11 : RUN  wget --no-verbose -O /tmp/apache-maven-3.6.3-bin.tar.gz https://downloads.apache.org/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
 ---> Running in 7c9066d31f1c
2022-05-25 13:35:46 URL:https://downloads.apache.org/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz [9506321/9506321] -> "/tmp/apache-maven-3.6.3-bin.tar.gz" [1]
Removing intermediate container 7c9066d31f1c
 ---> ededec571c32
Step 5/11 : RUN tar xzf /tmp/apache-maven-3.6.3-bin.tar.gz -C /opt/
 ---> Running in 684a64ce7290
Removing intermediate container 684a64ce7290
 ---> 56458f62e0a7
Step 6/11 : RUN ln -s  /opt/apache-maven-3.6.3 /opt/maven
 ---> Running in 32e9c2952117
Removing intermediate container 32e9c2952117
 ---> 532ef854d87b
Step 7/11 : RUN ln -s /opt/maven/bin/mvn /usr/local/bin
 ---> Running in 6fc765e170ff
Removing intermediate container 6fc765e170ff
 ---> 721ea695671f
Step 8/11 : RUN rm /tmp/apache-maven-3.6.3-bin.tar.gz
 ---> Running in 470db6a7a1b4
Removing intermediate container 470db6a7a1b4
 ---> 347e9c25e9a1
Step 9/11 : RUN chown jenkins:jenkins /opt/maven;
 ---> Running in 27af26ba653f
Removing intermediate container 27af26ba653f
 ---> c5d577d762f8
Step 10/11 : ENV MAVEN_HOME=/opt/mvn
 ---> Running in 3fb0fab3a827
Removing intermediate container 3fb0fab3a827
 ---> 94bcae37229b
Step 11/11 : USER jenkins
 ---> Running in e9512375cd38
Removing intermediate container e9512375cd38
 ---> f91b67957551
Successfully built f91b67957551
Successfully tagged jenkins/blueocean_ci:latest
```

Una vez construida la imagen ejecutamos el comando para instanciar el contenedor por medio de `docker run`.

```console
lstabile@lulu:~/jenkins$ docker run -p 8080:8080 -p 50000:50000 --name jenkinsblue jenkins/blueocean_ci
Running from: /usr/share/jenkins/jenkins.war
webroot: EnvVars.masterEnvVars.get("JENKINS_HOME")
2022-05-25 14:55:58.134+0000 [id=1]     INFO    org.eclipse.jetty.util.log.Log#initialized: Logging initialized @569ms to org.eclipse.jetty.util.log.JavaUtilLog
2022-05-25 14:55:58.219+0000 [id=1]     INFO    winstone.Logger#logInternal: Beginning extraction from war file
2022-05-25 14:55:59.417+0000 [id=1]     WARNING o.e.j.s.handler.ContextHandler#setContextPath: Empty contextPath
2022-05-25 14:55:59.484+0000 [id=1]     INFO    org.eclipse.jetty.server.Server#doStart: jetty-9.4.43.v20210629; built: 2021-06-30T11:07:22.254Z; git: 526006ecfa3af7f1a27ef3a288e2bef7ea9dd7e8; jvm 11.0.15+10
2022-05-25 14:55:59.853+0000 [id=1]     INFO    o.e.j.w.StandardDescriptorProcessor#visitServlet: NO JSP Support for /, did not find org.eclipse.jetty.jsp.JettyJspServlet
2022-05-25 14:55:59.926+0000 [id=1]     INFO    o.e.j.s.s.DefaultSessionIdManager#doStart: DefaultSessionIdManager workerName=node0
2022-05-25 14:55:59.927+0000 [id=1]     INFO    o.e.j.s.s.DefaultSessionIdManager#doStart: No SessionScavenger set, using defaults
2022-05-25 14:55:59.928+0000 [id=1]     INFO    o.e.j.server.session.HouseKeeper#startScavenging: node0 Scavenging every 660000ms
2022-05-25 14:56:00.574+0000 [id=1]     INFO    hudson.WebAppMain#contextInitialized: Jenkins home directory: /var/jenkins_home found at: EnvVars.masterEnvVars.get("JENKINS_HOME")
2022-05-25 14:56:00.862+0000 [id=1]     INFO    o.e.j.s.handler.ContextHandler#doStart: Started w.@70f822e{Jenkins v2.332.3,/,file:///var/jenkins_home/war/,AVAILABLE}{/var/jenkins_home/war}
2022-05-25 14:56:00.899+0000 [id=1]     INFO    o.e.j.server.AbstractConnector#doStart: Started ServerConnector@3fa2213{HTTP/1.1, (http/1.1)}{0.0.0.0:8080}
2022-05-25 14:56:00.900+0000 [id=1]     INFO    org.eclipse.jetty.server.Server#doStart: Started @3336ms
2022-05-25 14:56:00.912+0000 [id=23]    INFO    winstone.Logger#logInternal: Winstone Servlet Engine running: controlPort=disabled
2022-05-25 14:56:01.146+0000 [id=30]    INFO    jenkins.InitReactorRunner$1#onAttained: Started initialization
2022-05-25 14:56:03.584+0000 [id=29]    INFO    hudson.PluginManager#considerDetachedPlugin: Loading a detached plugin as a dependency: /var/jenkins_home/plugins/bouncycastle-api.jpi
2022-05-25 14:56:03.690+0000 [id=29]    INFO    hudson.PluginManager#considerDetachedPlugin: Loading a detached plugin as a dependency: /var/jenkins_home/plugins/command-launcher.jpi
2022-05-25 14:56:03.698+0000 [id=29]    INFO    hudson.PluginManager#considerDetachedPlugin: Loading a detached plugin as a dependency: /var/jenkins_home/plugins/jdk-tool.jpi
2022-05-25 14:56:03.819+0000 [id=28]    INFO    jenkins.InitReactorRunner$1#onAttained: Listed all plugins
2022-05-25 14:56:08.094+0000 [id=31]    INFO    jenkins.InitReactorRunner$1#onAttained: Prepared all plugins
2022-05-25 14:56:08.128+0000 [id=30]    INFO    jenkins.InitReactorRunner$1#onAttained: Started all plugins
2022-05-25 14:56:08.173+0000 [id=29]    INFO    jenkins.InitReactorRunner$1#onAttained: Augmented all extensions
WARNING: An illegal reflective access operation has occurred
WARNING: Illegal reflective access by org.codehaus.groovy.reflection.CachedClass (file:/var/jenkins_home/war/WEB-INF/lib/groovy-all-2.4.21.jar) to method java.lang.Object.finalize()
WARNING: Please consider reporting this to the maintainers of org.codehaus.groovy.reflection.CachedClass
WARNING: Use --illegal-access=warn to enable warnings of further illegal reflective access operations
WARNING: All illegal access operations will be denied in a future release
2022-05-25 14:56:09.682+0000 [id=31]    INFO    jenkins.InitReactorRunner$1#onAttained: System config loaded
2022-05-25 14:56:09.683+0000 [id=31]    INFO    jenkins.InitReactorRunner$1#onAttained: System config adapted
2022-05-25 14:56:09.684+0000 [id=31]    INFO    jenkins.InitReactorRunner$1#onAttained: Loaded all jobs
2022-05-25 14:56:09.691+0000 [id=30]    INFO    jenkins.InitReactorRunner$1#onAttained: Configuration for all jobs updated
2022-05-25 14:56:09.739+0000 [id=45]    INFO    hudson.model.AsyncPeriodicWork#lambda$doRun$1: Started Download metadata
2022-05-25 14:56:09.767+0000 [id=45]    INFO    hudson.util.Retrier#start: Attempt #1 to do the action check updates server
2022-05-25 14:56:10.352+0000 [id=29]    INFO    jenkins.install.SetupWizard#init:

*************************************************************
*************************************************************
*************************************************************

Jenkins initial setup is required. An admin user has been created and a password generated.
Please use the following password to proceed to installation:

2eedd773d6b943a2a09d1a59051c0e51

This may also be found at: /var/jenkins_home/secrets/initialAdminPassword

*************************************************************
*************************************************************
*************************************************************
```

Como vemos en la consola, se generó una clave para el usuario admin y es la que vamos a utilizar para continuar con la instalación. Vamos a la url del servidor y accedemos al puerto 8080. Allí ingresamos el password que aparece en consola y a continuación elegimos `Install suggested plugins`. A continuación ingresamos los datos solicitados para el usuario admin y finalizamos el proceso. En caso de que nos pida reiniciar el contenedor darle ok y luego desde consola lo volvemos a levantar como vemos a continuación:

```console
lstabile@lulu:~/jenkins$ docker ps -a
CONTAINER ID   IMAGE                  COMMAND                  CREATED          STATUS                     PORTS                                                                                  NAMES
774d09f5f096   jenkins/blueocean_ci   "/sbin/tini -- /usr/…"   26 minutes ago   Exited (5) 6 minutes ago                                                                                          cdf38d37a282   sonarqube              "/opt/sonarqube/bin/…"   8 days ago       Up 8 days                  0.0.0.0:9000->9000/tcp, :::9000->9000/tcp, 0.0.0.0:9092->9092/tcp, :::9092->9092/tcp   sonarqube
0cf70aba2a87   sonatype/nexus3        "sh -c ${SONATYPE_DI…"   3 weeks ago      Up 3 weeks                 0.0.0.0:8081->8081/tcp, :::8081->8081/tcp                                              nexus
lstabile@lulu:~/jenkins$ docker start 774d09f5f096
774d09f5f096
```
Una vez iniciado el contenedor, vamos a la url del mismo y nos logueamos con el usuario admin recientemente creado. Si vamos al menú `Administrar Jenkins` y ahí a la parte de `Administrar Plugins` podemos ver que plugins nos instaló por defecto. 

## Instalación de certificados 

Para instalar certificados, por ejemplo el del repositorio podemos seguir los pasos descritos en [link](https://github.com/lstabile/git/wiki/Intro) o deshabilitarlo según vemos a continuación (cosa que no es recomendable). En ambos casos tenemos que ingresar al contenendor por medio de `docker exec -it jenkinsblue /bin/bash`. 

Deshabilitar chequeo de certificados: 
Ejecutamos ´git config --global http.sslVerify false´

# Crear un pipeline de estilo libre con maven y gitlab

A continuación vamos a crear una tarea que se conecte al repositorio de gitlab, descargue el código y lo compile. Hacemos click en el link `New Item` de la página principal de Jenkins (luego de logueado) y le asignamos un nombre, en nuestro caso `compilar`, vamos a la opción `Freestyle Project` y luego click en `OK`. 

En la siguiente pantalla, en la pestaña `Source Code Management` indicamos `Git` e ingresamos la url del repositorio que es básicamente a la que le aplicamos el clone. Seleccionamos las credenciales del mismo del repositorio abajo (en caso de que no exista la creamos en esa misma pantalla). 

En el campo `Branch Specifier (blank for 'any')` elegimos el branch al que queremos descargarnos, por ejemplo `origin/main` (o `origin/master`). En el campo `Repository browser` ingresamos `gitlab` y en la `URL` indicamos la URL del repositorio (por ejemplo: https://repo.in.iantel.com.uy/repo/uda/clientes_ws/remote-generic-client).

Finalmente en la pestaña `Build` elegimos `Invoke top-level Maven targets`, en `Goals` elegimos por ejemplo `clean install` y en `POM` indicamos al ruta al archivo `pom.xml` (si está en la raíz del repo simplemente ponemos `pom.xml`).

Luego de finalizada la tarea podemos ir al contenedor donde esta corrinedo jenkins, ingresar a la consola con el comando `docker exec -it jenkinsblue /bin/bash` y por medio de `ls` en el directorio `/var/jenkins_home/.m2/repository` veremos que se han descargado las dependencias necesarias para compilar el proyecto. En particular si vamos al `groupId` del artefacto que corrimos veremo también su `jar` en el directorio correspondiente. 

Si bien el objetivo del servidor de integración continua es crear los archivos de las aplicaciones, no es ejecutar las mismas. Esto lo vamos a hacer dentro del Cluster de Kubernetes. 
 
# Ejecuciones basadas en eventos con webhooks

En esta parte veremos como conectar nuestro servidor de integración continua con nuestro servidor de código fuente de forma automática, basada en eventos. La idea es que por ejemplo cuando un desarrollador envíe un push al repositorio central, se ejecute un pipeline en nuestro servidor de integración continua y que Jenkins se encargue de ejecutar las tareas que tiene ese pipeline. Para esto vamos a hacer uso de una característica que se conoce como `webhooks` permitiéndonos tener comunicación basada en eventos de tal manera que cuando suceda un evento en nuestro servidor de código ese evento puede ser notificado a diferentes interesados. En este caso quién será notificado será Jenkins que está dentro de nuestro servidor de integración continua. 

## Integración con GitHub

En caso de que el servidor de código fuente esté en internet (por ejemplo GitHub), nuestro servidor de integración continua tendría que ser visible y accesible desde allí. En caso de no serlo podríamos utilizar una herramienta que nos permita hacer de proxy entre nuestro repositorio de código y el servidor de integración continua. Una herraminta bastante utilizada para esto es [ngrok](https://ngrok.com/). Básicamente lo que hace es que cuando se inicia una petición a cierto puerto, ngrok la redirige a nuestro servidor de integración continua. Obviamente ngrok nos va a dar una url pública asociada a nuestro usuario y necesitamos dejar corriendo un agente que es a través del cual se va a comunicar con el servidor. Veremos como hacer este paso en la sección _Configuración de ngrok_ dado que es necesario solo si nuestro servidor de código está en internet.

Lo que vamos a hacer a continuación es ir al repositorio fuente (GitHub). Dentro del proyecto vamos a `Settings`, `Webhooks` y hacemos click en `Add webhooks`. Luego indicamos la url de GitHub seguido del nombre del proyecto. En `Content type` elegimos `application/json`, habilitamos `Enable SSL verification` y en `Which events would you like to trigger this webhooks` elegimos `just the push event`. Dejamos marcado el checkbox `Active` y hacemos click en `Add webhook`. 

A continuación vamos a crear un Pipeline en Jenkins, basado en la configuración de webhook anterior de modo que responda al evento `push`. Vamos a `Manage Jenkins`, `Configure System`, vamos a la parte de GitHub y hacemos click en `Add GitHub Server`. En el formulario le damos un nombre, y en `API URL` dejamos la que viene por defecto que es `https://api.github.com`. En `Credentials` hacemos click en `Add` y luego `jenkins`. En el formulario elegimos la opción `Secret text`. Ese token lo vamos a obtener de nuestra cuenta de GitHub yendo a `Settings` del `Profile`, opción `Developer Settings` y luego a `Personal access token`. En esa pantalla seleccionamos `Generate new token`. En el formulario le asignamos un nombre y seleccionamos el checkbox `repo` y hacemos click en `Generate token`. Copiamos el token generado, volvemos a al formulario de Jenkins y lo pegamos en el campo `Secret`. También le escribimos una descripción para que sea más fácil identificarlo. Hacemos click en `Test connection` para verificar que todo ha ido bien. De ser así hacemos click en `Save`.

Lo que hemos hecho entonces es conectarnos con nuestro servidor de código fuente desde Jenkins. A continuación vamos a crear un nuevo pipeline basado en eventos webhooks por lo que hacemos click en `New Item`, le damos un nombre (por ejemplo: `webhook_pipeline`), seleccionamos `Freestyle project` y le damos `OK`. En el formulario de configuración de este pipeline vamos a seleccionar el checkbox de `GitHub project` e indicamos la URL del repositorio del proyecto (vamos a la página `Code` del proyecto y copiamos la URL de la dirección del browser). Vamos hasta la parte que dice `Source Code Management`, seleccionamos `Git` e ingresamos la URL del repositorio que es la que deberíamos usar en un `git clone` e ingresamos en `Credentials` usuario y contraseña. Luego en la sección `Branches to build` agregamos en el campo `Branch Specifier (blank for 'any')` `origin/master` (todos deben empezar con `origin`; haciendo click en la ayuda están los detalles del campo). 

Luego, en la parte de `Build Triggers` marcamos el checkbox `GitHub hook trigger for GITScm polling`. En la parte de `Build` elegimos `Invoke top-level Maven targets`; en `Goals` ingresamos `clean install`, en la parte de configuración avanzada indicamos la ubicación del archivo POM y para terminar hacemos click en `Save`. 

## Integración con GitLab

Para conectar Jenkins con Gitlab vamos a usar el usuario `automatismos`. El mismo tiene que tener un token de acceso definido. Esto es algo que se hace una vez. Para hacerlo vamos al perfil del usuario `automatismos` y hacemos click en el lápiz arriba a la derecha (`Edit Profile`).

![imagen](https://user-images.githubusercontent.com/1918392/174301322-37a2db9d-83b4-46b9-bdf6-4b61a9b0c07a.png)

A continuación hacemos click en `Access Token` del menú de la izquierda.

![imagen](https://user-images.githubusercontent.com/1918392/174301985-d0db47de-1f77-40c4-a34a-f91945e1f072.png)

En el formulario que aparece le damos un nombre, por ejemplo `jenkins` y marcamos los siguientes `Scopes`: `read_user`, `read_api`, `read_repository`. Por más información sobre los `Scopes` ver [Scopes](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html). Hacemos click en `Create personal access token`. 

![imagen](https://user-images.githubusercontent.com/1918392/174302725-2cdaf732-598b-4988-983f-a4d44a101a22.png)

Esto mostrará luego de hacer click el token generado arriba el cual debemos copiar porque es la única oportunidad que se muestra. Lo vamos a necesitar para agregarlo en Jenkins.

![imagen](https://user-images.githubusercontent.com/1918392/174307081-d7267e7b-7eab-4bac-afa7-6e114eb43c01.png)

El siguiente paso es ir al servidor de Jenkins, loguearnos y hacer click en `Manage Jenkins` > `Configure System`. 

![imagen](https://user-images.githubusercontent.com/1918392/174304074-50300380-70f7-415b-912b-1e5f927e0127.png)

En la sección de GitLab, seleccionamos `Enable authentication for ‘/project’ end-point`, le asignamos el nombre `gitlab` y el repositorio `https://repo.in.iantel.com.uy/repo`. En `Credentials` hacemos click en `Add`, `Jenkins`. En el formularioen `Kind` elegimos `GitLab API Token`, en `API Token` pegamos el token de GitLab y en `Description` ingresamos gitlab.

![imagen](https://user-images.githubusercontent.com/1918392/174308204-a61989fd-77b9-4f3b-9ff3-ae36ca3b2867.png)

Volvemos al formulario, en `Credentials` marcamos `gitlab`. En ese mismo formulario podemos ir a `Advanced...`, hacer click en `Test` y debería mostrar el mensaje de `Success`. 

![imagen](https://user-images.githubusercontent.com/1918392/174308589-2cef4cdb-4f30-4c5d-aa18-86e1bb84496c.png)

![imagen](https://user-images.githubusercontent.com/1918392/174305765-6878879e-a328-495c-ba4a-5e4c8f1b49fc.png)

A continuación hacemos click en Save.

Para esta parte seguimos los pasos del siguiente link [Integración con GitLab](https://docs.gitlab.com/ee/integration/jenkins.html). 

**Para la parte de crear los proyectos tener en cuenta que desde GitLab para agregar el webhook para disparar una tarea de Jenkins, debemos usar el siguiente formato de URL `https://USERID:APITOKEN@JENKINS_URL/project/YOUR_JOB` y no ingresar nada en `Secret Token`**.

Para crear un pipeline simplemente seguimos los pasos ya descritos en [Crear un pipeline de estilo libre con maven y gitlab](https://github.com/lstabile/devops/wiki/Jenkins#crear-un-pipeline-de-estilo-libre-con-maven-y-gitlab).

## Configuración de ngrok

Esta sección solo es necesario si el servidor de Jenkins no tiene IP pública. `TODO: `

# Integración con SonarQube

El siguiente paso es crear una red virtual en docker que nos permita conectar jenkins y sonarqube. Para eso ejecutamos `docker network create jenkins_sonarqube` y nos va a devolver el ID de esa red. De hecho lo podemos verificar ejecutando el comando `docker netowrk ls`


```console
lstabile@lulu:~$ docker network create jenkins_sonarqube
303514c27cdac6278e6d012e9ae785d0a14b71a8d8753a21a81c25a28d46f485
lstabile@lulu:~$ docker network ls
NETWORK ID     NAME                DRIVER    SCOPE
48c9985bf225   bridge              bridge    local
2b2d29868b21   host                host      local
303514c27cda   jenkins_sonarqube   bridge    local
14709b2917f5   none                null      local
```

A continuación lo que hacemos es conectar los dos contenedores a esa red por medio de `docker network connect jenkins_sonarqube jenkinsblue` y `docker network connect jenkins_sonarqube sonarqube`.

```console
lstabile@lulu:~$ docker network connect jenkins_sonarqube jenkinsblue
lstabile@lulu:~$ docker network connect jenkins_sonarqube sonarqube
```

Ya estarían conectados los contenedores. Igual lo podemos verificar por medio del comando `docker container inspect` seguido del nombre del contenedor. Allí, en el json podremos ver dentro de `"Networks"` que efectivamente esta conectado a la red `jenkins_sonarqube`. Esto quiere decir que estos dos contenedores ya pueden hablar entre sí. 

A continuación vamos a la interfaz gráfica de SonarQube. El usuario por defecto es `admin` con clave `admin`. Una vez logueado nos pide que cambiemos la contraseña (si no lo hemos hecho aún). Luego vamos al menú `Administration`, `Security`, `Users` y generamos para un usuario (que puede ser mismo el administrador) un token que utilizaremos para conectarnos desde Jenkins. Lo nombramos jenkins al token para que sea más fácil identificarlo y lo copiamos porque lo vamos a necesitar desde la configuración de Jenkins.

Vamos a Jenkins, en la página principal hacemos click en `Manage Jenkins`, `Manage Plugins` y vamos a la pestaña de los plugins disponibles (`available`). Filtarmos por `sonarqube` e instalamos el plugin `SonarQube Scanner`. Luego de reiniciado Jenkins volvemos a loguearnos y vamos a `Manage Jenkins`, `Configure System` y buscamos la sección que se llama `SonarQube servers`. Allí marcamos el checkbox `Environment variables Enable injection of SonarQube server configuration as build environment variables` y hacemos click en `Add SonarQube`. En ese formulario le indicamos un nombre, por ejemplo `sonarqube`, la url del servidor y el token. En este caso, como creamos una red virtual entre los dos contenedores, como url podemos usar el nombre de ese contenedor que es `sonarqube` más el protocolo y el puerto, es decir `http://sonarqube:9000`. Finalmente vamos a la parte de `Server authentication token` y hacemos click en `Add`. En el formulario de `Add Credentials` elegimos el tipo (`kind`) lo seteamos en `Secret text`, en texto colocamos el token que guardamos desde Sonarqube anteriormente, en `Description` escribimos `sonarqube` para que sea fácil identificarlo. Hacemos click en `Save`.

Desde la página principal, que es donde nos lleva luego de `Save` vamos a `Manage Jenkins`, `Global Tool configuration` y en la sección `SonarQube Scanner` hacemos click en `Add SonarQube Scanner`. En el formulario ingresamos como `Name` `sonarcanner` y seleccionamos el checkbox `Install Automatically` y elegimos la última versión de `SonarQube Scanner` y hacemos click en `Save`. 

Ya tenemos todo lo necesario para agregar SonarQube dentro del pipeline de Jenkins que veníamos trabajando. A continuación veremos como Agregar el escaneo automático a un pipeline.

# Agregar escaneo de código automático a un pipeline

Nos logueamos en Jenkins e ingresamos dentro del pipeline que venimos trabajando. Lo que nos queda por hacer es integrar el pipeline con SonarQube de modo que SonarQube pueda escanear nuestro repositorio de trabajo para hacer un análisis de todo el código que tenemos aquí. 

Dentro del pipeline vamos a `Configure`. La idea es agregar una tarea más por lo que vamos a la pestaña `Build`, hacemos click en el menú `Add build step` y elegimos la opción `Execute SonarQube Scanner`. Nos abrirá un formulario que lo completamos de la siguiente manera:

* En `Task to run` lo dejamos vacío dado que no esta soportado para versiones posteriores a SonarQube 7.6.
* En `JDK` lo dejamos por defecto (toma el JDK que esta utilizando Jenkins).
* En `Path to project properties` no vamos a indicar nada. Esto se utiliza cuando uno define para sonarqube un archivo de propiedades. En nuestro caso, al ser tan pocas propiedades, las mismas las vamos a ingresar directamente en el campo `Analysis properties`.
* En `Analysis properties` ingresamos el siguiente contenido:

```properties
sonar.projectKey=ejemplo 
sonar.source=src/main/java
sonar.java.binaries=target/classes
```

La primera (`sonar.projectKey`) indica el nombre del proyecto en sonarqube. El segundo (`sonar.source`) es la ruta donde se encuentra el código de las clases que nosotros queremos analizar. El tercero (`sonar.java.binaries`) es el directorio donde se encuentran los binarios. 

* Finalmente en `Additional arguments` le indicamos `-X` para activar debugging. 

Otra cosa que podemos hacer acá es cambiar el orden de las actividades arrastrando los formularios desde los tres puntos que aparecen arriba a la izquierda de cada uno. 

Por ejemplo podríamos preferir que antes de compilar ejecute el análisis de código fuente por lo que en ese caso lo ponemos primero en las tareas del build. Para finalizar hacemos click en `Save`. 

Para verificar que haya quedado bien hacemos click (dentro del pipeline) a la opción `Build Now`.
