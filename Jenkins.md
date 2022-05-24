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
latest: Pulling from jenkinsci/blueocean
df9b9388f04a: Pull complete
caa2071d3c82: Pull complete
8638bf01a5ee: Pull complete
cc97a093f8e8: Pull complete
05543458d7d0: Pull complete
ea18af266852: Pull complete
46ccc7070bae: Pull complete
6936592fc984: Pull complete
88775942d976: Pull complete
3d5d55b046f4: Pull complete
e41fd6a553d4: Pull complete
8f1043079277: Pull complete
5eefb64801a3: Pull complete
68015cce99e1: Pull complete
f2f8661f72b0: Pull complete
9c520de52985: Pull complete
7cd9f1045ce3: Pull complete
0fdd0939b88d: Pull complete
...
```

Una vez construida la imagen ejecutamos el comando para instanciar el contenedor que es:

```console
docker run -p 8080:8080 -p 50000:50000 --name jenkinsblue jenkins/blueocean_ci
```
