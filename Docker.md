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
| docker compose -f docker-compose.local.yml up -d | Levantar servicios en background desde archivo |
| docker compose down | Parar y eliminar contenedores, redes y default volumes |
| docker compose down -v | También elimina volúmenes declarados en compose |
| docker compose -f docker-compose.local.yml down -v | También elimina volúmenes declarados en compose desde archivo|
| docker compose restart | Reinicia todos los servicios |
| docker compose stop | Para todos los servicios |
| docker compose start | Inicia servicios parados |

### Información y logs
| Comando | Descripción |
| -------------| ------------|
| docker compose ps | Ver estado de los servicios |
| docker compose logs | Ver logs de todos los servicios |
| docker compose logs -f <servicio> | Ver logs de un servicio en real |
| docker compose config | Validar y ver la configuración final del compose |

### Construcción y actualización
| Comando | Descripción |
| -------------| ------------|
| docker compose build | Construir/reconstruir servicios |
| docker compose pull | Traer las imágenes del registro |
| docker compose up --build | Levantar y forzar build de servicios |

### Otros útiles
| Comando | Descripción |
| -------------| ------------|
| docker compose exec <servicio> bash | Entrar a la shell de un contenedor del compose |
| docker compose run <servicio> bash | Correr un comando ad-hoc en un servicio |
| docker compose top | Mostrar procesos dentro de los contenedores |
| docker run --rm confluentinc/cp-kafka:8.0.0 kafka-storage random-uuid | Generar CLUSTER_ID kafka |