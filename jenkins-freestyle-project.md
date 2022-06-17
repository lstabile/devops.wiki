En esta sección veremos como armar un pipeline de estilo libre integrado con gitlab, sonarqube, dockers, kubernetes y slack. 

# Crear un pipeline de estilo libre con maven y gitlab

A continuación vamos a crear una tarea que se conecte al repositorio de gitlab, descargue el código y lo compile. Hacemos click en el link `New Item` de la página principal de Jenkins (luego de logueado) y le asignamos un nombre, en nuestro caso `build-remote-generic-client`, vamos a la opción `Freestyle Project` y luego click en `OK`. 

![imagen](https://user-images.githubusercontent.com/1918392/174318689-4567d017-3ced-4ef5-9a7e-02de1faa85b2.png)

En la siguiente pantalla, en la pestaña `Source Code Management` indicamos `Git` e ingresamos url del repositorio que es básicamente a la que le aplicamos el clone. Seleccionamos las credenciales del mismo del repositorio abajo (en caso de que no exista la creamos en esa misma pantalla). 

En el campo `Branch Specifier (blank for 'any')` elegimos el branch al que queremos descargarnos, por ejemplo `origin/main` (o `origin/master`). En el campo `Repository browser` ingresamos `gitlab` y en URL indicamos la URL del repositorio (por ejemplo: `https://repo.in.iantel.com.uy/repo/uda/clientes_ws/remote-generic-client`).

![imagen](https://user-images.githubusercontent.com/1918392/174355324-4d7b2168-4a03-4e0c-80a0-c14d79c7f7cf.png)

Finalmente en la pestaña `Build` elegimos `Invoke top-level Maven targets`, en `Goals` escribimos por ejemplo `clean install`. Hacemos click en el botón `Advanced...` y en `POM` indicamos al ruta al archivo `pom.xml` (si está en la raíz del repo simplemente ponemos `pom.xml`). Hacemos click en `Save`. 

![imagen](https://user-images.githubusercontent.com/1918392/174317755-1eaa6462-e270-4e44-ae70-51f8eb911d1a.png)

# Agregar un webhook desde GitLab hacia Jenkins

Ingresamos a GitLab y en la lista de proyectos seleccionamos el que queremos vincularlo con Jenkins. Dentro del proyecto vamos al menú `Settings` y hacemos click en `Webhooks`. 

![imagen](https://user-images.githubusercontent.com/1918392/174313671-34f42a08-ef03-49d4-8f71-18acd37726bb.png)

En el formulario ingresamos en el campo `URL` la url del proyecto de Jenkins previamente creado. Todos los proyectos van a estar dentro del recurso `project` por lo que si por ejemplo el proyecto se llama `build-remote-generic-client`, la url será: `http://automatismos:CLAVE@jenkins-uda.in.iantel.com.uy/project/build-remote-generic-client` donde en clave debemos ingresar la contraseña del usuario `automatismos`. El campo `Secret Token` lo dejamos vacío, en `Trigger` marcamos `Push events` y en el campo podríamos indicar el branch (o wildcard pattern) que deseamos. Si lo dejamos vacío se aplica para todo. Vamos a elegir `master` por ejemplo. 

![imagen](https://user-images.githubusercontent.com/1918392/174315870-21e3ebb1-da9c-471d-9037-dc1af6824b5d.png)

Habilitamos `Enable SSL verification` y hacemos click en `Add webhook`. Abajo también podríamos probarlo haciendo click en `Test` y eligiendo `Push events`. 

# Agregar escaneo de código automático con SonarQube al pipeline

Nos logueamos en Jenkins e ingresamos dentro del pipeline que venimos trabajando. Lo que nos queda por hacer es integrar el pipeline con SonarQube de modo que SonarQube pueda escanear nuestro repositorio de trabajo para hacer un análisis de todo el código que tenemos aquí. 

Dentro del pipeline vamos a `Configure`. La idea es agregar una tarea más por lo que vamos a la pestaña `Build`, hacemos click en el menú `Add build step` y elegimos la opción `Execute SonarQube Scanner`. Nos abrirá el formulario que vemos a continuación el cual debemos completar como se indica más abajo.

![imagen](https://user-images.githubusercontent.com/1918392/174319433-c6f73c15-214e-4647-a15e-9883bacdec15.png)

* En `Task to run` lo dejamos vacío dado que no esta soportado para versiones posteriores a SonarQube 7.6.
* En `JDK` lo dejamos por defecto (toma el JDK que esta utilizando Jenkins).
* En `Path to project properties` no vamos a indicar nada. Esto se utiliza cuando uno define para sonarqube un archivo de propiedades. En nuestro caso, al ser tan pocas propiedades, las mismas las vamos a ingresar directamente en el campo `Analysis properties`.
* En `Analysis properties` ingresamos el siguiente contenido:

```properties
sonar.projectKey=remote-generic-client
sonar.source=src/main/java
sonar.java.binaries=target/classes
```

La primera (`sonar.projectKey`) indica el nombre del proyecto que veremos en SonarQube. El segundo (`sonar.source`) es la ruta donde se encuentra el código de las clases que nosotros queremos analizar. El tercero (`sonar.java.binaries`) es el directorio donde se encuentran los binarios. 

* Finalmente en `Additional arguments` le indicamos `-X` para activar debugging. 

Otra cosa que podemos hacer acá es cambiar el orden de las actividades arrastrando los formularios desde los tres puntos que aparecen arriba a la izquierda de cada uno. 

Por ejemplo podríamos preferir que antes de compilar ejecute el análisis de código fuente por lo que en ese caso lo ponemos primero en las tareas del build. Para finalizar hacemos click en `Save`. 

Para verificar que haya quedado bien hacemos click (dentro del pipeline) a la opción `Build Now`. También (o mejor en este caso) podemos ir al webhook del proyecto de GitLab y hacer click en `Test`, `Push event` para simular que se realizó un push. Deberíamos ver en Jenkins, dentro del proyecto y dentro de `Console` la ejecución del pipeline.

