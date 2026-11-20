# Post-contenido — Unidad 7: Gestión de Tareas con Spring Boot

## Descripción
Repositorio del laboratorio de la Unidad 7 de Programación Web — Séptimo
Semestre. Un único proyecto Spring Boot (un solo `pom.xml`, paquete raíz
`com.universidad.tareas`) con dos capas sobre el mismo `TareaService`: una
vista Thymeleaf (`@Controller`, Parte 1) y una API REST (`@RestController`,
Parte 2). Ambas capas comparten los mismos datos en memoria porque el
servicio es un bean singleton gestionado por Spring.

## Prerrequisitos
- JDK 17 o superior en el PATH
- Apache Maven 3.8+ (o el wrapper `mvnw`, si se genera con Spring Initializr)
- IDE: IntelliJ IDEA (recomendado) o VS Code con Extension Pack for Java
- Navegador web (Chrome o Firefox)
- Postman Desktop o curl para probar la API

## Estructura del proyecto
```
kher-post1-u7/
├── pom.xml
├── README.md
├── capturas/
└── src/main/
    ├── java/com/universidad/tareas/
    │   ├── TareasApplication.java
    │   ├── model/        (Tarea, Prioridad)
    │   ├── service/      (TareaService)
    │   └── controller/   (TareaController, TareaApiController, ApiErrorHandler)
    └── resources/
        ├── application.properties
        └── templates/tareas/  (lista.html, formulario.html)
```

## Parte 1 — Vista Thymeleaf con @Controller
`TareaController` expone `/tareas` con filtrado por `@RequestParam`
(prioridad, completada), formularios validados con `@Valid` +
`BindingResult`, y las acciones completar/eliminar implementadas como POST
(no GET) para no introducir efectos secundarios en peticiones de solo
lectura. Todas las operaciones que modifican estado siguen el patrón
Post/Redirect/Get.

## Parte 2 — API REST con @RestController
`TareaApiController` expone `/api/tareas` con los verbos GET, POST, PUT,
PATCH y DELETE, inyectando por constructor la MISMA instancia de
`TareaService` que usa la Parte 1. `ApiErrorHandler` traduce los errores de
`@Valid` en JSON estructurado (400 Bad Request), en lugar de la pantalla de
error HTML por defecto de Spring Boot.

### Endpoints
| Método | URL | Éxito | Error | Descripción |
|--------|-----|-------|-------|-------------|
| GET | `/api/tareas` | 200 OK | — | Lista de tareas, filtrable con `?prioridad=` y/o `?completada=` |
| GET | `/api/tareas/{id}` | 200 OK | 404 | Retorna la tarea con el ID indicado |
| POST | `/api/tareas` | 201 Created | 400 | Crea una tarea; 400 si falla la validación |
| PUT | `/api/tareas/{id}` | 200 OK | 404 / 400 | Reemplaza todos los campos de la tarea |
| PATCH | `/api/tareas/{id}/completar` | 200 OK | 404 | Actualización parcial: `completada = true` |
| DELETE | `/api/tareas/{id}` | 204 No Content | 404 | Elimina la tarea |

## Decisiones de diseño
- Inyección por constructor (no `@Autowired` en campo) en ambos
  controladores: mejora la testabilidad y hace explícita la dependencia.
- `@FutureOrPresent` en lugar de `@Future` en `fechaLimite`: permite tareas
  con vencimiento el mismo día de su creación.
- POST (no GET) para completar/eliminar en `TareaController`: una petición
  GET debe ser segura y no debe modificar estado del servidor.
- PATCH (no PUT) para `/api/tareas/{id}/completar`: representa una
  actualización parcial de un único campo, no el reemplazo del recurso.
- Manejo de validación separado por capa: `BindingResult` para la vista
  HTML, `@RestControllerAdvice` para la API JSON — cada una responde en el
  formato que le corresponde.
- Persistencia en memoria (`Map` en `TareaService`) en lugar de
  JPA/Hibernate: la persistencia real se introduce formalmente en la
  Unidad 8.

## Cómo compilar y ejecutar
1. Clonar el repositorio: `git clone [URL-del-repo]`
2. Abrir la carpeta como proyecto Maven en IntelliJ IDEA
3. Ejecutar `mvn spring-boot:run` (o `./mvnw spring-boot:run`)
4. Vista web: http://localhost:8080/tareas
   API REST: http://localhost:8080/api/tareas (probar con Postman o curl)

## Pruebas rápidas con curl
```bash
# Listar con filtro
curl "http://localhost:8080/api/tareas?prioridad=ALTA&completada=false"

# Crear (201)
curl -X POST http://localhost:8080/api/tareas -H "Content-Type: application/json" \
  -d '{"titulo":"Documentar la API","descripcion":"Agregar ejemplos de uso","prioridad":"MEDIA","fechaLimite":"2026-12-10"}'

# Crear inválido (400)
curl -X POST http://localhost:8080/api/tareas -H "Content-Type: application/json" \
  -d '{"titulo":"","prioridad":"ALTA","fechaLimite":"2026-12-10"}'

# Completar (PATCH)
curl -X PATCH http://localhost:8080/api/tareas/4/completar

# Eliminar (204) y verificar (404)
curl -X DELETE http://localhost:8080/api/tareas/4 -i
curl http://localhost:8080/api/tareas/4 -i
```

## Capturas de pantalla
![Lista de tareas con filtros](capturas/lista-tareas.png)
![Formulario con error de validación](capturas/formulario-error.png)
![POST 201 Created en Postman](capturas/postman-post-201.png)
![POST 400 Bad Request en Postman](capturas/postman-post-400.png)
