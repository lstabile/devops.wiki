# Introducción

# Instalación
Desde el home del usuario ejecutamos docker pull sonatype/nexus como mostramos abajo. Ejecutamos luego docker image ls para verificar que se haya descargado correctamente.

```console
lstabile@lulu:~$ docker pull sonatype/nexus3
Using default tag: latest
latest: Pulling from sonatype/nexus3
3de00bb8554b: Pull complete
c530010fb61c: Pull complete
7702e8da5f17: Pull complete
17eb9ed9829d: Pull complete
43371288717f: Pull complete
Digest: sha256:66fe12b1eb3e97bae72eb3c2c4e436499d41ff144cdfd1dcd0718df738304732
Status: Downloaded newer image for sonatype/nexus3:latest
docker.io/sonatype/nexus3:latest
lstabile@lulu:~$ docker image ls
REPOSITORY        TAG       IMAGE ID       CREATED       SIZE
sonatype/nexus3   latest    b7c023b6a9b9   4 weeks ago   655MB
```

## Volumen nominado

A continuación crearemos un volumen nominado para persistir los datos de nexus. Ejecutamos entonces (siguiendo la documentación de la imagen en [docker-hub](https://hub.docker.com/r/sonatype/nexus3)) de abajo para crear el volumen y levantamos el contenedor a partir de la imagen con docker run. Luego, para probarlo ejecutamos curl http://localhost:8081/.

```console
lstabile@lulu:~$ docker volume create --name nexus-data
nexus-data
lstabile@lulu:~$ docker volume ls
DRIVER    VOLUME NAME
local     nexus-data
lstabile@lulu:~$ docker run -d -p 8081:8081 --name nexus -v nexus-data:/nexus-data sonatype/nexus3
0cf70aba2a87abff7093bfeca8491bebb107bb91968e5c8355e60b0e8c3ba10c
```
Una vez levantado el contenedor, vamos a la url http://10.97.68.121:8081/ y nos logueamos con el usuario admin. La clave generada para el mismo está dentro del volumen nominado nexus-data, en un archivo que se llama admin.password. Para ver donde está montado el volumen ejecutamos docker inspect volume nexus-data desde la consola y luego desplegamos el contenido del archivo por medio del comando cat.

````console
lstabile@lulu:~$ sudo cat /var/lib/docker/volumes/nexus-data/_data/admin.password
dbed78dc-3209-4855-b89c-9eb647f4800alstabile@vmhlx-docker-uda-prod:~$ docker inspect nexus-data
[
    {
        "CreatedAt": "2022-05-03T16:46:59Z",
        "Driver": "local",
        "Labels": {},
        "Mountpoint": "/var/lib/docker/volumes/nexus-data/_data",
        "Name": "nexus-data",
        "Options": {},
        "Scope": "local"
    }
]
lstabile@vlulu:~$ sudo cat /var/lib/docker/volumes/nexus-data/_data/admin.password
```

Ingresamos al sistema con esa clave, la cambiamos y creamos los usuarios necesarios.

A continuación de solicitamos acceso desde la IP 10.97.68.121 a [repo1.maven.org/maven2](http://repo1.maven.org/maven2) (199.232.32.209) por medio del puerto 80 y 443 con el objetivo de utilizar el repositorio actual como proxy.

# Configuración en settings.xml y pom.xml

settings.xml

```xml
<?xml version="1.0" encoding="UTF-8" standalone="no"?>
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0" 
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
	xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
<!--
<settings xmlns="http://maven.apache.org/SETTINGS/1.0.0"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/SETTINGS/1.0.0 http://maven.apache.org/xsd/settings-1.0.0.xsd">
-->

	<localRepository>~/.m2/repository</localRepository>

 <!--	<proxies>
 		<proxy>
			<id>proxy-intranet</id>
			<active>true</active>
			<protocol>http</protocol>
			<username>lstabile</username>
			<password>clave</password>
			<host>proxy.dominio</host>
			<port>80</port>
		</proxy>
	</proxies> -->

	<servers>
		<server>
			<id>nexus-central</id>
			<username>lstabile</username>
			<password>clave</password>
			<filePermissions>664</filePermissions>
			<directoryPermissions>775</directoryPermissions>
			<configuration></configuration>
		</server>
		<server>
			<id>nexus-snapshots</id>
			<username>lstabile</username>
			<password>clave</password>
			<filePermissions>664</filePermissions>
			<directoryPermissions>775</directoryPermissions>
			<configuration></configuration>
		</server>
		<server>
			<id>nexus-releases</id>
			<username>usuario</username>
			<password>clave</password>
			<filePermissions>664</filePermissions>
			<directoryPermissions>775</directoryPermissions>
			<configuration></configuration>
		</server>		
	</servers>
</settings>
```

pom.xml

```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>uy.lstabile.ejemplo</groupId>
  <artifactId>ejemplo</artifactId>
  <version>0.0.1-SNAPSHOT</version>
  <name>Ejemplo</name>
  <description>Ejemplo de proyecto que utiliza nexus recientemente instalado</description>
  
  <repositories>
        <repository>
            <id>nexus-central</id>
            <url>http://nexus.dominio/repository/maven-central/</url>
        </repository>
        <repository>
            <id>releases</id>
            <url>http://nexus.dominio/repository/maven-releases/</url>
        </repository>
        <repository>
            <id>snapshots</id>
            <url>http://nexus.dominio/repository/maven-snapshots/</url>
        </repository>
    </repositories>

    <distributionManagement>
        <repository>
            <id>nexus-releases</id>
            <uniqueVersion>false</uniqueVersion>
            <name>Internal Releases</name>
            <url>http://nexus.dominio/repository/maven-releases//</url>
        </repository>

        <snapshotRepository>
            <id>nexus-snapshots</id>
            <uniqueVersion>false</uniqueVersion>
            <name>Internal Snapshots</name>
            <url>http://nexus.dominio/repository/maven-snapshots/</url>
        </snapshotRepository>
    </distributionManagement>


    <build>
        <defaultGoal>install</defaultGoal>
        <plugins>
            <plugin>
                <artifactId>maven-compiler-plugin</artifactId>
                <version>${maven-compiler-plugin.version}</version>
                <configuration>
                    <source>${source.version}</source>
                    <target>${target.version}</target>
                </configuration>
            </plugin>
        </plugins>
    </build>

    <properties>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        
       <!-- plugin -->
        <source.version>1.8</source.version>
        <target.version>1.8</target.version>
        <maven-compiler-plugin.version>3.3</maven-compiler-plugin.version>
    </properties>
</project>
```

