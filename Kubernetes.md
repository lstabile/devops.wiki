# Escalabiliad

La escalabiliad se define como la capacidad que tienen los sistemas en adaptarse al crecimiento por demanda y complejidad. Veremos dos tipos de escalabilidad:  

* _vertical_: agregar más recursosal mismo nodo y aumentar su poder de cómputo (más CPU, más memoria).
* _horizontal_: agregar más nodos que se adapten a la carga de trabajo (más nodos).

# Introducción

**Kubernetes** es un sistma opensource para automatizar el despliegue, escalado y la administración de aplicaciones en contenedores. También conocido como **k8s**. Nos sirve para gestionar un cluster el cual está formado por varios nodos que tienen capacidad de cómputo. Fue creado por google y donado a Cloud Native Computing Fundation (parte de linux fundation). 

Por mencionar algunas características, kubernetes permite escalado horizontal y vertical; autosanado de aplicaciones (recuperarse cuando algo esta saliendo mal), balanceo de carga, entre otros. 

## Principales componentes

En kubernetes todo se conoce como objetos. Básicamente lo que vamos a hacer es definir un objeto y lo enviamos por medio de una herramienta que lo envía a una API hacia el cluster de kubernetes y quedan almacenados ahí. Esos objetos se clasifican en:

* **PODS**: es la unidad más pequeña que se puede desplegar y gestionar en kubernetes. Es un grupo de uno o más contenedores que comparten almacenamiento, red y especificaciones de como ejecutarse. Son efímeros. 
* **Deployments**: describe el estado deseado de una implementación. Aquí vamos a definir el número de réplicas, de la aplicación, reemplazar las que están defectuosas o no responden. 
* **Services**: define como exponer una aplicación que se ejecuta en un conjunto de pods como un servicio de red. Por defecto se usa round robin para el balanceo de carga. 
* **Config Maps**: permiten desacoplar la aplicación de la configuración para hacer las imágenes más portables. Almacenan variables de entorno, argumentos de línea de comandos, o configuración de volúmenes que pueden consumir los pods. Tener en cuenta que no soportan encriptación por lo que no debemos tener aquí datos sensibles como contraseñas por ejemplo.  
* **Labels**: pares clave valor que sirven para organizar los objetos. Por ejemplo ("environment": "prod"). Se usan para organizar, seleccionar, consultar y monitorear objetos de forma más eficiente. 
* **Selectores**: mecanismo para hacer consultas de las etiquetas (labels).

# Arquitectura


