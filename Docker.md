## Comandos importantes
### Información y gestión
| Comando | Descripción |
| -------------| ------------|
| docker version | Ver versión de Docker |
| docker info | Información del sistema Docker |
| docker images | Listar imágenes locales |
| docker ps -a | Ver todos los contenedores (incluyendo parados) |
| docker logs <container> | Ver logs de un contenedor |
| docker inspect <container> | Ver info detallada de un contenedor |
| docker stats | Monitor en tiempo real de contenedores |

| docker compose -f docker-compose.local.yml down -v | Generar  |
| docker compose -f docker-compose.local.yml up -d | Generar  |
| docker logs -f kafka-local | Generar  |
| docker system prune -a -f --volumes | Generar  |
| docker run --rm confluentinc/cp-kafka:8.0.0 kafka-storage random-uuid | Generar CLUSTER_ID kafka |

### Gestión de contenedores
| Comando | Descripción |
| -------------| ------------|
| docker run -it --rm imagen | Correr un contenedor interactivo temporal |
| docker start <container> | Iniciar contenedor parado |
| docker stop <container> | Parar contenedor corriendo |
| docker restart <container> | Reiniciar contenedor |
| docker exec -it <container> bash | Entrar a la shell de un contenedor |
| docker rm <container> | Borrar contenedor |

### Gestión de imágenes
| Comando | Descripción |
| -------------| ------------|
| docker pull <imagen> | Descargar imagen desde Docker Hub |
| docker build -t nombre:tag . | Construir imagen desde Dockerfile |
| docker rmi <imagen> | Borrar imagen local |

### Volúmenes y redes
| Comando | Descripción |
| -------------| ------------|
| docker volume ls | Listar volúmenes |
| docker volume rm <volumen> | Borrar volumen |
| docker network ls | Listar redes |
| docker network rm <red> | Borrar red |

### Limpiar Docker
| Comando | Descripción |
| -------------| ------------|
| docker system prune -a -f --volumes | Borrar contenedores, imágenes y volúmenes no usados |

## Docker Compose
### Arranque y parada
| Comando | Descripción |
| -------------| ------------|
| docker compose up | Levantar servicios (consola bloqueante) |
| docker compose up -d | Levantar servicios en background |
| docker compose down | Parar y eliminar contenedores, redes y default volumes |
| docker compose down -v | También elimina volúmenes declarados en compose |
| docker compose restart | Reinicia todos los servicios |
| docker compose stop | Para todos los servicios |
| docker compose start | Inicia servicios parados |

### Información y logs
| Comando | Descripción |
| -------------| ------------|
| docker | Borrar |
| docker | Borrar |
| docker | Borrar |
| docker | Borrar |

### Construcción y actualización
| Comando | Descripción |
| -------------| ------------|
| docker | Borrar |
| docker | Borrar |
| docker | Borrar |
| docker | Borrar |

### Otros útiles
| Comando | Descripción |
| -------------| ------------|
| docker | Borrar |
| docker | Borrar |
| docker | Borrar |
| docker | Borrar |