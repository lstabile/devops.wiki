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

Dentro de la consola del `psql` creamos un `role` sonarqube con la clave de arriba, le damos permisos para la creación de bases de datos. Creamos una que llamamos sonarqube, nos conectamos, creamos el esquema sonarqube y le damos todos los permisos al usuario. Salimos de la consola del `psql` con `\q`.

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

Para levantar la imagen simplemente volvemos a ejecutar el siguiente comando. La diferencia ahora es que va a lenvantar la configuración que pusimos en el archivo `sonar.properties`.

```console
lstabile@lulu:~$ docker run -d --name sonarqube -p 9000:9000 \
  -v sonarqube_data:/opt/sonarqube/data \
  -v sonarqube_conf:/opt/sonarqube/conf \
  -v sonarqube_extensions:/opt/sonarqube/extensions \
  -v sonarqube_logs:/opt/sonarqube/logs \
  --network sonarqube_postgres sonarqube
```

# Ingreso a la aplicación

A continuación vamos a la interfaz gráfica de SonarQube que se encuentra en la ip pública del contenedor y puerto 9000. El usuario por defecto es `admin` con clave `admin`. Una vez logueado nos pide que cambiemos la contraseña. Ya desde allí se pueden agregar proyectos de forma manual. Igual nuestro objetivo es integrarlo con Jenkins por lo que veremos dicha integración en el siguiente módulo.




