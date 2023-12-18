# Conceptos Básicos:

![imagenProfesor](https://cdn.elearningindustry.com/wp-content/uploads/2019/10/professional-development-tools-for-teachers.jpg)

Para enfocarnos en docker vamos a ver los conceptos básicos mas importantes:
## Contenedores:
Los contenedores de Docker son unidades de software livianas y portátiles que encapsulan una aplicación y todas sus dependencias, lo que permite que se ejecute de manera consistente en diferentes entornos. Docker utiliza tecnologías de contenedores de Linux, como cgroups y namespaces, para proporcionar aislamiento de procesos y recursos, permitiendo que múltiples contenedores compartan el mismo sistema operativo host de manera eficiente.

### Comandos relacionados

Crear y ejecutar un contenedor a partir de una imagen:
```bash
docker run nombre_de_la_imagen[:tag]
```

Crear y ejecutar un contenedor en segundo plano:
```bash
docker run -d nombre_de_la_imagen[:tag]
```

Listar contenedores en ejecución:
```bash
docker ps
```

Listar todos los contenedores (incluso los detenidos):
```bash
docker ps -a
```

Detener un contenedor en ejecución:
```bash
docker stop ID_del_contenedor
```

Iniciar un contenedor detenido:
```bash
docker start ID_del_contenedor
```

Eliminar un contenedor detenido:
```bash
docker rm ID_del_contenedor
```

Eliminar un contenedor en ejecución (añadir -f para forzarlo):
```bash
docker rm -f ID_del_contenedor
```

## Imágenes:
Las imágenes de Docker son plantillas de solo lectura que contienen el sistema operativo y las aplicaciones necesarias.