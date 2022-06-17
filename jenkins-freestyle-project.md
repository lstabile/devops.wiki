En esta sección veremos como armar un pipeline de estilo libre integrado con gitlab, sonarqube, dockers, kubernetes y slack. En caso de que quisiéramos hacer la integración con github, la misma se describe en [Integración con GitHub](https://github.com/lstabile/devops/wiki/Jenkins#integraci%C3%B3n-con-github).

# Integración con GitLab

Para el caso de GitLab debemos seguir los pasos del siguiente link [Integración con GitLab](https://docs.gitlab.com/ee/integration/jenkins.html). Además es importante tener en cuenta que desde GitLab para agregar el webhook para disparar una tarea de Jenkins, debemos usar el siguiente formato de URL `https://USERID:APITOKEN@JENKINS_URL/project/YOUR_JOB` y no ingresar nada en `Secret Token`.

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
