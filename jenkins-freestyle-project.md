En esta sección veremos como armar un pipeline de estilo libre integrado con gitlab, sonarqube, dockers, kubernetes y slack. En caso de que quisiéramos hacer la integración con github, la misma se describe en [Integración con GitHub](https://github.com/lstabile/devops/wiki/Jenkins#integraci%C3%B3n-con-github).

# Integración con GitLab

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

Volvemos al formulario, en `Credentials` marcamos `gitlab`. En ese mismo formulario podemos ir a `Advances Options`, hacer click en `Test` y debería mostrar el mensaje de `Success`. 

![imagen](https://user-images.githubusercontent.com/1918392/174305765-6878879e-a328-495c-ba4a-5e4c8f1b49fc.png)

A continuación hacemos click en Save.

![imagen](https://user-images.githubusercontent.com/1918392/174308589-2cef4cdb-4f30-4c5d-aa18-86e1bb84496c.png)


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
