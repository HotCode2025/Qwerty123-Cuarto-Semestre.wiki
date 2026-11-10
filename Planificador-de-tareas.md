# Planificador de tareas

Aplicación web para crear, editar, filtrar, finalizar y eliminar tareas. Las tareas se guardan en MySQL y se ordenan por fecha y hora. Carpeta: `Java/Clase10-12/planificador_tareas/`.

Proyecto de las clases 10, 11 y 12 de Java del tutor **Matías Carballo**, basado en su proyecto ToDo ([repositorio de referencia](https://github.com/lokywolf2295/ToDo_Front_-_API)) y ampliado por el grupo. El README del proyecto incluye un agradecimiento y homenaje a su memoria.

## Tecnologías

| Parte | Tecnologías |
|---|---|
| Backend | Java 21, Spring Boot 3.3.5, Spring Data JPA, Bean Validation, Lombok |
| Base de datos | MySQL 8 (H2 en memoria solo para los tests) |
| Documentación | OpenAPI / Swagger UI (springdoc 2.6.0) |
| Frontend | HTML, CSS y JavaScript puro, SweetAlert2, tema claro y oscuro |
| Pruebas | JUnit 5, Mockito, MockMvc y Postman |

## Arquitectura

**Controller → Service → Repository → MySQL**. La entidad `Tarea` nunca se expone: entra un `TareaRequest` y sale un `TareaResponse`. Los errores se manejan en un solo lugar (`GlobalExceptionHandler`) con un JSON uniforme.

## API

Base: `http://localhost:8080/api/v1/tareas`

| Método | Ruta | Qué hace |
|---|---|---|
| POST | `/` | Crear una tarea |
| GET | `/` | Listar (filtros opcionales `?finalizada=` y `?prioridad=ALTA\|MEDIA\|BAJA`) |
| GET | `/{id}` | Obtener una tarea |
| PUT | `/{id}` | Editar una tarea |
| PATCH | `/{id}/finalizada/{true\|false}` | Marcar como finalizada o pendiente |
| DELETE | `/{id}` | Eliminar una tarea |

Documentación interactiva: Swagger UI con el backend corriendo.

## Cómo ejecutarlo

1. Crear el `.env` con la contraseña de MySQL (`DB_PASSWORD`).
2. Backend: `cd backend` → `mvn spring-boot:run`.
3. Frontend: abrir `frontend/index.html` en el navegador (o con Live Server).

## Pruebas

- `mvn test` corre 11 tests (5 de service, 5 de controller y 1 de repository) sin necesitar MySQL.
- La colección `postman/Planificador.postman_collection.json` prueba toda la API, incluidos los errores 400 y 404.

## Mejoras respecto al original

Edición de tareas, prioridad y filtros, indicador de vencidas, panel de 4 contadores (total, pendientes, completadas, vencidas), validación en línea del formulario, tema claro/oscuro, DTOs, manejo central de errores y tests de las tres capas.

## Versiones

| Tag | Hito |
|---|---|
| `planificador-v0.1.0` | Base de datos y modelo |
| `planificador-v0.2.0` | API REST completa |
| `planificador-v0.3.0` | Backend testeado |
| `planificador-v0.4.0` | Front completo |
| `planificador-v1.1.0` | Versión final con documentación |

El plan completo de commits y tags está en `docs/PLAN_COMMITS.md` del proyecto.
