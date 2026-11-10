# Java

Todos los proyectos usan **Maven** y **MySQL**. Los de Spring Boot traen el wrapper (`mvnw`), así que no hace falta instalar Maven.

## 1. Sistema de estudiantes con JDBC — `Java/Clase 1/estudiante`

Primer CRUD contra MySQL sin frameworks.

| Paquete | Contenido |
|---|---|
| `UTN.conexion` | Clase `Conexion` que abre la conexión JDBC |
| `UTN.dominio` | Entidad `Estudiante` |
| `UTN.datos` | `EstudianteDAO`: listar, buscar por id, agregar, modificar y eliminar |
| `UTN.presentacion` | `SistemaEstudiantesApp`: menú de consola |

El script de la base está en `Java/Clase 1/Conexion01.sql`.

## 2. Sistema de estudiantes con Spring Boot — `Java/Leccion01/estudiantes`

El mismo sistema, rehecho con Spring Boot y Spring Data JPA, en capas:

- `modelo` → entidad `Estudiante`
- `repositorio` → `EstudianteRepositorio` (JpaRepository)
- `servicio` → `IEstudianteServicio` y su implementación
- Aplicación de consola con `CommandLineRunner`, `Logger` y un menú con `switch` (`ejecutarOpciones`), con manejo de entradas no numéricas.

Base: `jdbc:mysql://localhost:3306/estudiante`.

## 3. Tienda de libros — `Java/Leccion03/tienda_libros`

Aplicación de escritorio con **Spring Boot + JPA + Swing**.

- `modelo` → `Libro`; `repositorio` → `LibroRepositorio`; `servicio` → `LibroServicio`; `vista` → formulario Swing.
- La ventana muestra los libros en una `JTable` y tiene botones **Agregar**, **Modificar**, **Eliminar**, **Limpiar** y **Salir**, con validaciones.
- La tabla no se edita directamente ni permite selección múltiple: al hacer clic en una fila se cargan los datos en el formulario.
- La base `tienda_libros_db` se crea sola (`createDatabaseIfNotExist=true`, `ddl-auto=update`).

Para ejecutarla: abrir `tienda_libros` en IntelliJ, configurar usuario y contraseña de MySQL y correr la clase principal.

## 4. Planificador de tareas — `Java/Clase10-12/planificador_tareas`

Proyecto final de Java. Tiene página propia: [[Planificador de tareas|Planificador-de-tareas]].
