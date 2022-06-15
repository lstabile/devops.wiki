# Introducción

Sonarqube es una herramienta para realizar análisis de código fuente de forma automática para detectar posibles bugs, errores de codificación así como convenciones de codificación, detectar puntos de mejora, entre otros. La idea es que lo podamos ejecutar desde un pipeline de Jenkins por lo que vamos a necesitar crear una red entre ellos para conectarlos. El primer paso será entonces instalar Sonarqube.

# Instalación

Para instalar Sonarqube simplemente vamos a una consola y ejecutamos `docker pull sonarqube` y luego la levantamos con `docker run -d --name sonarqube -p 9000:9000 -p 9092:9092 sonarqube`. Podemos chequear que efectivamente se haya levantado por medio de `docker ps -a`. 

```console 
lstabile@lulu:~$ docker pull sonarqube
...
lstabile@lulu:~$ docker run -d --name sonarqube -p 9000:9000 -p 9092:9092 sonarqube
e3dbbaadfb4bd7f43e2300e252b327fec5d433458de14830c3561865c77d652b
lstabile@lulu:~$ docker ps -a
CONTAINER ID   IMAGE                  COMMAND                  CREATED          STATUS          PORTS                                                                                      NAMES
e3dbbaadfb4b   sonarqube              "/opt/sonarqube/bin/…"   17 seconds ago   Up 16 seconds   0.0.0.0:9000->9000/tcp, :::9000->9000/tcp, 0.0.0.0:9092->9092/tcp, :::9092->9092/tcp       sonarqube
774d09f5f096   jenkins/blueocean_ci   "/sbin/tini -- /usr/…"   13 days ago      Up 57 minutes   0.0.0.0:8080->8080/tcp, :::8080->8080/tcp, 0.0.0.0:50000->50000/tcp, :::50000->50000/tcp   jenkinsblue
0cf70aba2a87   sonatype/nexus3        "sh -c ${SONATYPE_DI…"   5 weeks ago      Up 5 weeks      0.0.0.0:8081->8081/tcp, :::8081->8081/tcp
```

En la documentación indica que por defecto la imagen utiliza una base de datos _H2_ por lo que la misma no es adecuada para un ambiente de producción. A continuación configuraremos que la misma utilice volumenes y una base de datos postgres. 

## Volúmenes nominados

Crear los siguientes volúmenes nos ayuda a prevenir pérdida de información cuando actualicemos a una nueva versión. Por tal motivo creamos los siguientes volúmenes

* `sonarqube_data`: contiene archivos de datos tales como los embebidos en la base de datos `H2`
* `sonarqube_conf`: contiene archivos de configuración tales como sonar.properties
* `sonarqube_logs`: contiene logs de acceso, procesamiento web y Elasticsearch
* `sonarqube_extensions`: contendrá cualquier plugin que instalemos

Creamos los volúmenes con los siguientes comandos:

```console
lstabile@lulu:~$ docker volume create --name sonarqube_data
sonarqube_data
lstabile@lulu:~$ docker volume create sonarqube_conf
sonarqube_conf
lstabile@lulu:~$ docker volume create --name sonarqube_logs
sonarqube_logs
lstabile@lulu:~$ docker volume create --name sonarqube_extensions
sonarqube_extensions
```

Levantamos sonarqube con el siguiente comando:

```console
lstabile@lulu:~$ docker run -d --name sonarqube -p 9000:9000 -p 9092:9092 \
 -v sonarqube_data:/opt/sonarqube/data \
 -v sonarqube_conf:/opt/sonarqube/conf \
 -v sonarqube_extensions:/opt/sonarqube/extensions \
 -v sonarqube_logs:/opt/sonarqube/logs \
 sonarqube
0fc260960d4c77582afd857e5312bf30357568db99b5bd6a3d7ef57b0a42d8f5
```

https://docs.sonarqube.org/latest/setup/install-server/

## Base de datos

A continuación descargamos la imagen de postgres y creamos un volumen nominado para almacenar los datos de Postgres con el siguiente comando:

```console
lstabile@lulu:~$ docker pull postgres
Using default tag: latest
latest: Pulling from library/postgres
42c077c10790: Pull complete
3c2843bc3122: Pull complete
12e1d6a2dd60: Pull complete
9ae1101c4068: Pull complete
fb05d2fd4701: Pull complete
9785a964a677: Pull complete
16fc798b0e72: Pull complete
f1a0bfa2327a: Pull complete
fd2d68720749: Pull complete
83b23beac012: Pull complete
7962517582d4: Pull complete
6b4a569b8013: Pull complete
ad029fbc8984: Pull complete
Digest: sha256:2d1e636f07781d4799b3f2edbff78a0a5494f24c4512cb56a83ebfd0e04ec074
Status: Downloaded newer image for postgres:latest
docker.io/library/postgres:latest
lstabile@lulu:~$ docker volume create postgres_data
postgres_data
```

Levantamos la imagen de postgres con `docker run` y accedemos a la misma por medio del comando `docker exec -it postgres "psql" "--username=automatismos" "--dbname=postgres"`:

```console
lstabile@vmhlx-docker-uda-prod:~$ docker run -d -p 5432:5432 \
  -v postgres_data:/var/lib/postgresql/data \
  -e POSTGRES_USER=automatismos \
  -e POSTGRES_PASSWORD=grupeteASF \
  -e POSTGRES_DB=postgres \
  --name=postgres postgres
ffc710d5a9e4cad33413dd6850877c57696a4b7a0da2123e989952ddd5c26fee
lstabile@vmhlx-docker-uda-prod:~$ docker exec -it postgres "psql" "--username=automatismos" "--dbname=postgres"
psql (14.3 (Debian 14.3-1.pgdg110+1))
Type "help" for help.

postgres=# create role sonarqube with login encrypted password 'grupeteASF';
CREATE ROLE
postgres=# ALTER USER sonarqube SET search_path to sonarqube;
ALTER ROLE
postgres=# \du
                                     List of roles
  Role name   |                         Attributes                         | Member of
--------------+------------------------------------------------------------+-----------
 automatismos | Superuser, Create role, Create DB, Replication, Bypass RLS | {}
 sonarqube    |                                                            | {}

postgres=# alter user sonarqube with CREATEDB;
ALTER ROLE
postgres=# \l
                                       List of databases
   Name    |    Owner     | Encoding |  Collate   |   Ctype    |       Access privileges
-----------+--------------+----------+------------+------------+-------------------------------
 postgres  | automatismos | UTF8     | en_US.utf8 | en_US.utf8 |
 sonarqube | automatismos | UTF8     | en_US.utf8 | en_US.utf8 |
 template0 | automatismos | UTF8     | en_US.utf8 | en_US.utf8 | =c/automatismos              +
           |              |          |            |            | automatismos=CTc/automatismos
 template1 | automatismos | UTF8     | en_US.utf8 | en_US.utf8 | =c/automatismos              +
           |              |          |            |            | automatismos=CTc/automatismos
(4 rows)
postgres=# alter database sonarqube owner to sonarqube;
ALTER DATABASE
postgres=# \l
                                       List of databases
   Name    |    Owner     | Encoding |  Collate   |   Ctype    |       Access privileges
-----------+--------------+----------+------------+------------+-------------------------------
 postgres  | automatismos | UTF8     | en_US.utf8 | en_US.utf8 |
 sonarqube | sonarqube    | UTF8     | en_US.utf8 | en_US.utf8 |
 template0 | automatismos | UTF8     | en_US.utf8 | en_US.utf8 | =c/automatismos              +
           |              |          |            |            | automatismos=CTc/automatismos
 template1 | automatismos | UTF8     | en_US.utf8 | en_US.utf8 | =c/automatismos              +
           |              |          |            |            | automatismos=CTc/automatismos
(4 rows)

postgres=# \connect sonarqube
You are now connected to database "sonarqube" as user "automatismos".
sonarqube=# create schema sonarqube;
CREATE SCHEMA
sonarqube=# grant all on schema sonarqube to sonarqube;
GRANT
```

Dentro de la consola del `psql` creamos un `role` sonarqube con la clave de arriba, le asignamos por defecto el esquema `sonarqube` y le asignamos permisos para poder crear bases de datos. Salimos de la consola del `psql`` con `\q`.

Creamos una red para conectar postgres y sonarqube con `docker network create sonarqube_postgres` y conectamos el contenedor de postgres a la misma. Con el comando `docker network ls` vemos todas las redes y con `docker network connect` establecemos la conexión. Con `docker inspect postgres` por ejemplo podríamos chequear que haya quedado conectada pero en realidad si el comando devuelve vacío es porque salió todo bien.

```console
lstabile@lulu:~$ docker network ls
NETWORK ID     NAME                 DRIVER    SCOPE
48c9985bf225   bridge               bridge    local
2b2d29868b21   host                 host      local
303514c27cda   jenkins_sonarqube    bridge    local
14709b2917f5   none                 null      local
44d87231cdfd   sonarqube_postgres   bridge    local
lstabile@vmhlx-docker-uda-prod:~$ docker network connect sonarqube_postgres postgres
```

A continuación levantamos el contenedor de sonarqube sin los parámetros de la base de datos de modo que levante la base H2. 

```console
lstabile@lulu:~$ docker run -d --name sonarqube -p 9000:9000 \
  -v sonarqube_data:/opt/sonarqube/data \
  -v sonarqube_conf:/opt/sonarqube/conf \
  -v sonarqube_extensions:/opt/sonarqube/extensions \
  -v sonarqube_logs:/opt/sonarqube/logs \
  --network sonarqube_postgres sonarqube
```

Ingreresamos al contenedor de sonarqube para agregar en el archivo `/opt/sonarqube/conf/sonar.properties` la siguiente información referente a la conexión de la base de datos.

```console
lstabile@lulu:~$ docker exec -it sonarqube "/bin/bash"
bash-5.1# ls
COPYING                  conf                     dependency-license.json  extensions               logs                     web
bin                      data                     elasticsearch            lib                      temp
bash-5.1# vi conf/sonar.properties
```

```properties
sonar.jdbc.username=sonarqube
sonar.jdbc.password=grupeteASF
sonar.jdbc.url=jdbc:postgresql://postgres/sonarqube
```

Debemos ejecutar el siguiente comando para que elastic search no falle:

```console
 sudo sysctl -w vm.max_map_count=262144
```

## Levantar la imagen

```console
 sudo sysctl -w vm.max_map_count=262144
```

```console
lstabile@lulu:~$ lstabile@vmhlx-docker-uda-prod:~$ docker run -d -p 5432:5432 -v pgdata:/var/lib/postgresql/data -e POSTGRES_PASSWORD=grupeteASF -e POSTGRES_USER=automatismos --network sonarqube_postgres --name=postgres  -d  postgres
2a6209ee4895698db967e9b26e144e41881ebbc9604f583c2709d2d0ab663f8b
```

```console
lstabile@lulu:~$ docker run -d --name sonarqube -p 9000:9000 -e SONAR_JDBC_URL=jdbc:postgresql://postgres/postgres  -e SONAR_JDBC_USERNAME=automatismos   -e SONAR_JDBC_PASSWORD=grupeteASF   -v sonarqube_data:/opt/sonarqube/data   -v sonarqube_conf:/opt/sonarqube/conf   -v sonarqube_extensions:/opt/sonarqube/extensions   -v sonarqube_logs:/opt/sonarqube/logs   --network sonarqube_postgres sonarqube
```


## Integración con Jenkins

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

A continuación vamos a la interfaz gráfica de SonarQube. El usuario por defecto es `admin` con clave `admin`. Una vez logueado nos pide que cambiemos la contraseña. Luego vamos al menú `Administration`, `Security`, `Users` y generamos para un usuario (que puede ser mismo el administrador) un token que utilizaremos para conectarnos desde Jenkins. Lo nombramos jenkins al token para que sea más fácil identificarlo y lo copiamos porque lo vamos a necesitar desde la configuración de Jenkins.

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




