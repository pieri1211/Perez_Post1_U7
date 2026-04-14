# API Gestión de Tareas

## Arquitectura
Se implementó una arquitectura en capas:

- Controller → HTTP
- Service → lógica de negocio
- Domain → entidades
- Repository → acceso a datos

## Tecnologías
- Spring Boot
- JPA
- H2 Database

## Ejecución

```bash
mvn spring-boot:run
Endpoints
GET /api/tareas

POST /api/tareas

GET /api/tareas/{id}

PATCH /api/tareas/{id}/estado

DELETE /api/tareas/{id}

Pruebas
Se realizaron pruebas con Postman verificando:

200 OK

201 Created

400 Bad Request

404 Not Found

204 No Content