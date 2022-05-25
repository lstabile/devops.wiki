# Introducción

La integración continua (_CI_) es sin duda la que más visibilidad tiene en lo que es el proceso de _DevOps_. Consiste en automatizar la gestión de los cambios del código que envían múltiples desarrolladores en un único proyecto de Software. Permite a los desarrolladores hacer _merge_ frecuentemente en un repositorio central, luego permite que la compilación y pruebas automáticas sean ejecutadas. El sistema de control de versiones es la piedra angular de todo el proceso y permite complementar con pruebas de código automático, revisión de sintaxis, etcétera. 

La entrega continua (_CD_) consiste en que una vez que las nuevas características han sido validadas e integradas en la rama principal del repositorio, partiendo de la integración continua, lo que hacemos es desplegar en los diferentes entornos; más que nada en los entornos de pruebas. Más que nada porque todavía faltarán algunas pruebas, más que nada funcionales, por ejecutarse. Aunque si llegáramos a un nivel de automatización óptimo, podríamos pasar también a lo que es el despliegue en producción. En este último caso ya estaríamos cumpliendo con lo que es el despliegue continua.

Entonces, en resumen, la primera fase es automatizar toda la integración del código, la segunda es hacer el despliegue en diferentes entornos, y la tercera es ejecutar todas las pruebas automáticas, incluso funcionales, que sean necesarias para garantizar que podemos entregar un producto en producción. Si conseguimos estas tres podremos decir que tenemos el nivel máximo de prácticas de _DevOps_. Porque hemos conseguido optimizar todo el proceso. Es decir, hemos conseguido que la tecnología, los procesos y las personas trabajen de la mano para conseguir entregar productos mucho más rápido, de mayor calidad en menor tiempo y a menor costo. 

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
 ---> Running in 706b219b8735
Removing intermediate container 706b219b8735
 ---> f3c94c232376
Step 3/11 : RUN apk update && apk add wget
 ---> Running in f79386f82fe1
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
Removing intermediate container f79386f82fe1
 ---> 9d4b1593a6a8
Step 4/11 : RUN  wget --no-verbose -O /tmp/apache-maven-3.6.3-bin.tar.gz https://downloads.apache.org/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz
 ---> Running in c87b0ac9c73d
2022-05-25 13:31:28 URL:https://downloads.apache.org/maven/maven-3/3.6.3/binaries/apache-maven-3.6.3-bin.tar.gz [9506321/9506321] -> "/tmp/apache-maven-3.6.3-bin.tar.gz" [1]
Removing intermediate container c87b0ac9c73d
 ---> d20a5eb662e5
Step 5/11 : RUN tar xzf /tmp/apache-maven-3.6.3-bin.tar.gz -C /opt/
 ---> Running in 7c99c7b911cd
Removing intermediate container 7c99c7b911cd
 ---> d23046819e61
Step 6/11 : RUN ln -s  /opt/apache-maven-3.6.3 /opt/maven
 ---> Running in 1b2c5984f227
Removing intermediate container 1b2c5984f227
 ---> 38c77a936078
Step 7/11 : RUN ln -s /opt/maven/bin/mvn /usr/local/bin
 ---> Running in 9de07345811a
Removing intermediate container 9de07345811a
 ---> b4728b23176f
Step 8/11 : RUN rm /tmp/apache-maven-3.6.3-bin.tar.gz
 ---> Running in ca363f006a72
Removing intermediate container ca363f006a72
 ---> 5ef615becf29
Step 9/11 : RUN chown jenkins:jenkins /opt/maven;
 ---> Running in 3be79714b4b0
Removing intermediate container 3be79714b4b0
 ---> 860a436ddfcb
Step 10/11 : ENV MAVEN_HOME=/opt/mvn
 ---> Running in 9b9d8e0dbf26
Removing intermediate container 9b9d8e0dbf26
 ---> f07c8f181a9d
Step 11/11 : USER jenkins
 ---> Running in e001eca19977
Removing intermediate container e001eca19977
 ---> c0214eb95b95
Successfully built c0214eb95b95
Successfully tagged jenkins/blueocean_ci:latest
lstabile@vmhlx-docker-uda-prod:~/jenkins$ docker build -t jenkins/blueocean_ci --no-cache .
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

Una vez construida la imagen ejecutamos el comando para instanciar el contenedor que es:

```console
docker run -p 8080:8080 -p 50000:50000 --name jenkinsblue jenkins/blueocean_ci
```
