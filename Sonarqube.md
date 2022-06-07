# Introducción

Sonarqube es una herramienta para realizar análisis de código fuente de forma automática para detectar posibles bugs, errores de codificación así como convenciones de codificación, detectar puntos de mejora, entre otros. 

# Instalación

Para instalarlo simplemente vamos a una consola y ejecutamos `docker pull sonarqube` y luego la levantamos con `docker run -d --name sonarqube -p 9000:9000 -p 9092:9092 sonarqube`. Podemos chequear que efectivamente se haya levantado por medio de `docker ps -a`.
