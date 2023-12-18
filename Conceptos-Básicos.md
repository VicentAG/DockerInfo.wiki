# Conceptos Básicos:

![imagenProfesor](https://cdn.elearningindustry.com/wp-content/uploads/2019/10/professional-development-tools-for-teachers.jpg)

Para enfocarnos en docker vamos a ver los conceptos básicos mas importantes:
## Contenedores:
Los contenedores de Docker son unidades de software livianas y portátiles que encapsulan una aplicación y todas sus dependencias, lo que permite que se ejecute de manera consistente en diferentes entornos. Docker utiliza tecnologías de contenedores de Linux, como cgroups y namespaces, para proporcionar aislamiento de procesos y recursos, permitiendo que múltiples contenedores compartan el mismo sistema operativo host de manera eficiente.

### Comandos relacionados

- Crear y ejecutar un contenedor a partir de una imagen:
```bash
docker run nombre_de_la_imagen[:tag]
```

- Crear y ejecutar un contenedor en segundo plano:
```bash
docker run -d nombre_de_la_imagen[:tag]
```

- Listar contenedores en ejecución:
```bash
docker ps
```

- Listar todos los contenedores (incluso los detenidos):
```bash
docker ps -a
```

- Detener un contenedor en ejecución:
```bash
docker stop ID_del_contenedor
```

- Iniciar un contenedor detenido:
```bash
docker start ID_del_contenedor
```

- Eliminar un contenedor detenido:
```bash
docker rm ID_del_contenedor
```

- Eliminar un contenedor en ejecución (añadir -f para forzarlo):
```bash
docker rm -f ID_del_contenedor
```

## Imágenes:
Una imagen de Docker es un paquete ligero y ejecutable que incluye todo lo necesario para ejecutar una pieza de software, incluidos el código, las bibliotecas, las dependencias y las configuraciones. Está construida a partir de un conjunto de capas, cada una de las cuales representa una instrucción en el archivo Dockerfile (un script que define la configuración de la imagen).

### Características clave de las imágenes de Docker
1. *Reproducibilidad*: Las imágenes de Docker son reproducibles, lo que significa que puedes compartir la imagen con otras personas y garantizar que obtendrán exactamente el mismo entorno.
2. *Ligereza*: Las imágenes de Docker son ligeras en comparación con las máquinas virtuales, ya que comparten el kernel del sistema operativo subyacente y solo contienen lo necesario para ejecutar la aplicación.
3. *Versionamiento*: Las imágenes de Docker se pueden versionar, lo que facilita el seguimiento de cambios y actualizaciones.
4. *Dockerfile*: La construcción de una imagen de Docker se define mediante un archivo llamado Dockerfile. Este archivo incluye instrucciones para cada capa de la imagen, desde la selección de la base de la imagen hasta la configuración de la aplicación.

### Comandos relacionados
- Construir una imagen a partir de un Dockerfile:
```bash
docker build -t nombre_imagen:etiqueta .
```

- Listar imágenes locales:
```bash
docker images
```

- Descargar una imagen desde Docker Hub:
```bash
docker pull nombre_imagen:etiqueta
```

- Eliminar una imagen local:
```bash
docker rmi nombre_imagen:etiqueta
```

- Eliminar todas las imágenes no utilizadas:
```bash
docker image prune
```

- Etiquetar una imagen:
```bash
docker tag nombre_imagen:etiqueta nuevo_nombre_imagen:etiqueta_nueva
```

- Subir una imagen a Docker Hub (o a otro registro):
```bash
docker push nombre_usuario/nombre_imagen:etiqueta
```

- Buscar imágenes en Docker Hub:
```bash
docker search nombre_imagen
```


