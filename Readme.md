#Documentacion docker

-Version instalada de docker
```docker --version```

-ver la info general de docker
```docker info```

## Imagen
-Descargar una imagen
```docker pull [nombre imagen : version]```


-ver el listado de imagenes
```docker images```

-Eliminar imagen
```docker rmi [nombre/id]```

-construir una imagen desde docker file
```docker build -t [nombre] .[ubicacion]```


## contenedores

-crear y ejecutar un contenedor
```docker run -d--name [nombre contenedor] -p [host:contenedor] [nombre imagen]```

-lista contenedores en ejecucion
```docker ps```

-listar contenedores
```docker ps -a```

-detener un contenedor
```docker stop [nombre/id]```

-eliminar un contenedor
```docker rm [nombre/id]```

-eliminar forzando su detencion
```docker rm -f [nombre/id]```

-iniciar un contenedor
```docker start [nombre/id]```

-reiniciar contenedor
```docker restart [nombre/id]```

-borra las imagenes que no se utilizan/contenedores detenidos y redes
```docker system prune```

# Docker compose
-levantar servicios definidos en el docker-compose.yml
```docker compose up -d```

-detener servicios
```docker compose down```