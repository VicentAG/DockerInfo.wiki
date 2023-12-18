# Arquitectura de docker
![imagenArquitectura](https://24475242e.blogs.upv.es/files/2023/01/diferencia-arquitecto-maestro-mayor-obras.jpg)

Docker utiliza una arquitectura cliente-servidor para facilitar la creación y gestión de contenedores. Aquí hay una descripción general de la arquitectura de Docker:

## Cliente Docker:
- Es la interfaz de línea de comandos (CLI) que los usuarios utilizan para interactuar con Docker.
- Los comandos emitidos por el usuario a través del cliente Docker se envían al servidor Docker para su procesamiento.

## Demonio Docker (Docker Daemon):
- Es un proceso en segundo plano que gestiona la construcción, ejecución y supervisión de contenedores.
- El demonio Docker es responsable de interactuar con el sistema operativo

## Registros de Docker (Docker Registries):
- Son repositorios que almacenan imágenes de Docker.
- Docker Hub es el registro público predeterminado, pero también puedes utilizar registros privados o locales.
- Los usuarios pueden descargar (pull) y cargar (push) imágenes desde y hacia registros.

## Imágenes de Docker (Docker Images):
- Son plantillas de solo lectura que contienen el sistema operativo, las bibliotecas y las dependencias necesarias para ejecutar una aplicación.
- Las imágenes se utilizan como base para crear contenedores.
- Se almacenan en registros de Docker.

## Contenedores Docker:
- Son instancias en ejecución de imágenes de Docker.
- Un contenedor encapsula una aplicación y sus dependencias, aislándola del entorno del sistema operativo subyacente.
- Los contenedores son ligeros y rápidos de iniciar.

## Redes Docker:
- Docker permite la creación de redes virtuales que conectan contenedores entre sí y con el mundo exterior.
- Estas redes permiten la comunicación entre contenedores y la exposición de puertos para acceder a servicios.

## Volúmenes Docker:
- Son mecanismos de almacenamiento persistentes para los contenedores.
- Los volúmenes permiten compartir datos entre contenedores y persistir datos más allá del ciclo de vida de un contenedor.

## Docker Compose:
- Es una herramienta que permite definir y gestionar aplicaciones multi-contenedor.
- Utiliza un archivo docker-compose.yml para especificar servicios, redes y volúmenes.

En resumen, la arquitectura de Docker se compone de un cliente que interactúa con un demonio Docker para gestionar imágenes, contenedores, redes y volúmenes. Los registros de Docker almacenan y distribuyen imágenes, y los contenedores se ejecutan de forma aislada, permitiendo la portabilidad y escalabilidad de las aplicaciones.