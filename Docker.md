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
| docker run -it --rm imagen | Generar  |
| docker | Generar  |
| docker | Generar  |