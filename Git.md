# Gestión de repositorios y control de versiones con Git

## Instalar git y crear un repositorio en github o gitlab

Lo primero que vamos a hacer es ver si ya tenemos instalado git ejecutando `git --version` desde una consola. Veremos la instalación en una máquina con sistema operativo Ubuntu. Ejecutamos `sudo apt-get update` para actualizar la lista de recusos y luego ejecutamos `sudo apt-get install git`. Luego si ejecutamos nuevamente `git --version` debería aparecer la versión instalada.

Procedemos a realizar una pequeña configuración. Vamos a setearle un nombre de usuario y correo. Ejecutamos `git config user.name "Luis Stábile"` y `git config user.email "lstabile@gmail.com"`. Revisamos que haya quedado bien ejecutando `git config --list`.

```console
lulu:~ lstabile$ git config --list
user.name=Luis Stábile
user.email=lstabile@gmail.com
```

El siguiente paso es ir a [GitHub](https://github.com) o [GitLab](https://gitlab.com) y crearnos una cuenta.

