En esta sección veremos como armar un pipeline de estilo libre integrado con gitlab, sonarqube, dockers, kubernetes y slack. 

# Agregar un webhook desde gitlab hacia Jenkins

Ingresamos a GitLab y en la lista de proyectos seleccionamos el que queremos vincularlo con Jenkins. Dentro del proyecto vamos al menú `Settings` y hacemos click en `Webhooks`. En el formulario ingresamos en el campo `URL` la url del proyecto de Jenkins previamente creado. Por ejemplo: `http://automatismos:CLAVE@jenkins-uda.in.iantel.com.uy/project/webhook-build-remote-generic-client` donde en clave debemos ingresar la contraseña del usuario `automatismos`. El campo `Secret Token` lo dejamos vacío, en `Trigger` marcamos `Push events` y en el campo podríamos indicar el branch (o wildcard pattern) que deseamos. Si lo dejamos vacío se aplica para todo. Vamos a elegir `master` por ejemplo.

![imagen](https://user-images.githubusercontent.com/1918392/174313671-34f42a08-ef03-49d4-8f71-18acd37726bb.png)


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
