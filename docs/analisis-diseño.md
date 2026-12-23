# Análisis y diseño — DemoCURDEV

Documento de diseño previsto de la demo del curso. Describe la aplicación que se construirá a lo largo del temario. Las piezas de código (API, servicios, negocio, datos y React) se documentan aquí como diseño; este archivo no las crea.

**Estado del repositorio al redactar:** versión 0.2. Existen `README.md`, `AGENTS.md` y documentación auxiliar. Aún no hay solución .NET, proyectos `src/`, carpeta `frontend/` ni tests.

## 1. Objetivo del proyecto

DemoCURDEV es una aplicación didáctica de lista de tareas: crear, listar, completar y eliminar tareas, con la regla de que una tarea no puede repetirse y con la posibilidad de crear tareas repetitivas. Sirve para enseñar un CRUD con API ASP.NET Core en capas, persistencia con Entity Framework Core y SQLite, y un frontend React que consume esa API.

La interfaz de usuario y los mensajes de la API van en español. El alcance funcional parte de esas cuatro operaciones del README y añade, a petición de diseño, la unicidad de tareas y la recurrencia. Quedan fuera autenticación, plantillas y paginación.

## 2. Stack tecnológico

| Tecnología | Versión | Rol |
|---|---|---|
| .NET / ASP.NET Core | 10 | API REST con controladores (`[ApiController]`) |
| Entity Framework Core | 10 | ORM y acceso a datos |
| SQLite | — | Base de datos embebida (archivo local, p. ej. `todos.db`) |
| React | — | SPA que consume la API (TypeScript si el proyecto se crea así) |
| Node.js | LTS | Entorno para el frontend |
| Vite | — | Servidor de desarrollo de la SPA (origen típico `http://localhost:5173`) |
| xUnit | — | Tests (cuando el temario llegue a ellos) |
| `dotnet-ef` | — | Herramienta opcional para migraciones, cuando toque persistir el esquema |

No se añaden paquetes NuGet ni dependencias npm que no estén pedidos. La validación de entrada usará Data Annotations o FluentValidation solo si esa pieza ya está en el proyecto.

## 3. Arquitectura de capas

La solución se organiza en capas con dependencias en una sola dirección. React habla con la API por HTTP. Los controladores delegan en servicios. Los servicios coordinan reglas de negocio y persistencia.

```
React (frontend)
    → HTTP →  Api (controladores)
                  → Servicios
                        → Negocio (reglas / entidades de dominio)
                        → Datos (EF Core, DbContext, SQLite)
```

| Capa | Responsabilidad |
|---|---|
| **Api** | HTTP, DTOs de request/response, códigos de estado y CORS para React. Controladores delgados. |
| **Servicios** | Casos de uso: coordinar negocio y persistencia. Sin detalles HTTP. |
| **Negocio** | Reglas e invariantes (título obligatorio, no completar dos veces, título único, recurrencia). Sin EF, ASP.NET ni React. |
| **Datos** | `DbContext`, entidades de persistencia y migraciones SQLite. Sin HTTP ni reglas de UI. |
| **Frontend** | UI React y llamadas HTTP a la API. La API es la fuente de verdad. |

Estructura esperada (nombres reales cuando existan los `.csproj` / `package.json`):

```
DemoCURDEV.slnx
src/
  DemoCURDEV.Api/              # Program.cs, Controllers/, DTOs de API
  DemoCURDEV.Services/         # servicios de aplicación
  DemoCURDEV.Business/         # lógica de negocio
  DemoCURDEV.Data/             # AppDbContext, entidades EF, Migrations/
frontend/                      # app React
tests/
```

Reglas de diseño:

- Controladores delgados: inyectan **servicios**, no `DbContext`.
- DTOs en el borde HTTP; entidades de dominio en negocio; entidades EF en datos.
- Mapear entre esas representaciones. No exponer entidades EF al cliente.
- La capa de negocio no referencia EF ni ASP.NET Core.
- Async de punta a punta; `CancellationToken` en acciones y en llamadas a EF.
- Un solo `DbContext`; Fluent API en `OnModelCreating`.

## 4. Modelo de datos

El modelo principal es una **tarea**. Campos mínimos:

| Campo | Tipo | Descripción |
|---|---|---|
| Identificador | `int` (o equivalente) | Clave de la tarea. Lo asigna la persistencia al crear. |
| Título | `string` | Texto de la tarea. Obligatorio; no puede estar vacío ni ser solo espacios. **Único** entre las tareas que no deban coexistir (ver unicidad). |
| Completado | `bool` | Indica si la tarea está hecha. SQLite lo mapea a entero. |
| Fecha de creación | `DateTime` | Instantánea de alta, en **UTC**. |
| Es repetitiva | `bool` | Indica si la tarea se puede volver a generar según una regla de recurrencia. |
| Frecuencia | enumeración o `string` | Periodicidad de una tarea repetitiva (p. ej. diaria, semanal, mensual). Vacío si no es repetitiva. |
| Fecha de vencimiento | `DateTime` (UTC), opcional | Próxima fecha en la que corresponde la ocurrencia. Útil para tareas repetitivas. |

Separación prevista entre representaciones:

| Representación | Capa | Campos típicos | Uso |
|---|---|---|---|
| Entidad de dominio | Negocio | Identificador, título, completado, fecha de creación, es repetitiva, frecuencia, fecha de vencimiento | Invariantes: título obligatorio, título único, no completar dos veces, reglas de recurrencia. |
| Entidad de persistencia | Datos | Los mismos campos, mapeados con EF Core | Tabla SQLite. No sale de la capa de datos. |
| DTO de request (alta) | Api | Título; opcionalmente si es repetitiva, frecuencia y fecha de vencimiento | Cuerpo de `POST /api/todos`. |
| DTO de response | Api | Identificador, título, completado, fecha de creación, es repetitiva, frecuencia, fecha de vencimiento | JSON que ve el cliente. |

**Unicidad.** No pueden existir dos tareas con el mismo título. La comparación ignora mayúsculas y espacios al inicio o al final. Un alta duplicada se rechaza con `400`.

**Tareas repetitivas.** Al crear se puede marcar la tarea como repetitiva e indicar frecuencia. Completar una ocurrencia no reabre esa instancia: queda completada. La siguiente ocurrencia es una tarea nueva (o una nueva fila) con el mismo título y la siguiente fecha. Por eso la unicidad aplica a las tareas **pendientes**: puede haber historial de ocurrencias completadas con el mismo título, pero solo una pendiente a la vez.

No se añaden otras entidades de negocio (usuarios, categorías, plantillas). La recurrencia se modela en la propia tarea.

## 5. Endpoints API REST

Recurso: **tareas** (`TodosController`, ruta base `api/[controller]` → `/api/todos`). Controladores (`[ApiController]`), no Minimal APIs.

| Verbo | Ruta | Descripción | Respuesta OK | Errores |
|---|---|---|---|---|
| `GET` | `/api/todos` | Listar todas las tareas | `200` + array de tareas | — |
| `POST` | `/api/todos` | Crear una tarea (puntual o repetitiva) | `201` + tarea creada | `400` si el título falta, está vacío, ya existe una pendiente con ese título, o la recurrencia es inválida |
| `PATCH` | `/api/todos/{id}/completar` | Marcar una tarea como completada | `200` + tarea actualizada | `404` si no existe; `400` si ya estaba completada |
| `DELETE` | `/api/todos/{id}` | Eliminar una tarea | `204` sin cuerpo | `404` si no existe |

Notas:

- Completar es una **acción de dominio**, no un reemplazo genérico del recurso. La ruta `/completar` deja explícito el caso de uso y permite aplicar la regla de no completar dos veces.
- Si la tarea completada es repetitiva, el servicio genera la siguiente ocurrencia pendiente, respetando la unicidad de título entre pendientes.
- Los mensajes de error de la API van en español.
- `CancellationToken` en cada acción.

## 6. Decisiones de diseño

- **SQLite frente a SQL Server.** La demo es local y didáctica. Un archivo embebido evita instalar un servidor. El archivo `*.db` no se versiona; las migraciones sí.
- **Controladores frente a Minimal APIs.** El curso enseña `[ApiController]`, rutas por atributo y controladores delgados. Las Minimal APIs quedan fuera salvo petición explícita.
- **Arquitectura en capas (proyectos separados) frente a un monolito.** Cada capa tiene una responsabilidad y una dirección de dependencias. Evita Razor Pages o MVC con vistas en el servidor.
- **Inyección de dependencias por constructor.** Los controladores reciben servicios; los servicios reciben negocio y acceso a datos. `DbContext` con lifetime scoped; no se inyecta un scoped en un singleton.
- **DTOs en la API; entidades de dominio en negocio; entidades EF en datos.** El cliente no ve el modelo de persistencia. El mapeo aísla cambios de esquema y de contrato HTTP.
- **Migraciones de EF Core, no `EnsureCreated()`.** El esquema se versiona con migraciones. `EnsureCreated()` solo si se pide de forma explícita.
- **Mensajes de API y textos de UI en español.** Alineado con el público del curso.
- **React como SPA; la API es la fuente de verdad.** El frontend no duplica las reglas de negocio del servidor ni simula un backend paralelo cuando la API existe.
- **Completar mediante `PATCH /api/todos/{id}/completar`.** Completar no es editar el título ni un `PUT` del recurso entero. Es una transición de estado con invariante: si la tarea ya está completada, la API responde `400`.
- **Las tareas no se pueden repetir.** El título identifica la tarea de forma única entre las pendientes. Evita duplicados accidentales en el alta. La regla vive en negocio, no solo en la UI.
- **Tareas repetitivas como capacidad de alta.** Una tarea puede crearse como puntual o como repetitiva. La recurrencia no contradice la unicidad: cada ocurrencia completada pasa al historial y solo queda una pendiente con ese título.
- **Generar la siguiente ocurrencia al completar.** Encaja con el caso de uso ya previsto (`completar`) y evita un proceso en segundo plano en esta demo.
- **Sin `EnsureCreated()` ni código de aplicación en este documento.** El diseño se escribe ahora; el código llega cuando el temario lo pida. El README y `AGENTS.md` siguen describiendo el CRUD base del curso; este documento recoge además las reglas pedidas en el análisis.

## 7. Pendientes / Preguntas abiertas

### Pendiente de temario (aún no implementado)

- Creación de la solución `DemoCURDEV.slnx` y de los proyectos de Api, Servicios, Negocio y Datos.
- Creación de la app React en `frontend/` (¿JavaScript o TypeScript?).
- URLs exactas de la API y del frontend en desarrollo, y configuración de CORS (origen típico de Vite: `http://localhost:5173`).
- Cadena de conexión SQLite definitiva (`Data Source=...`) y nombre del archivo `.db`.
- Nombres definitivos de clases (`ITodoService` / `TodoService`, entidad de dominio, entidad EF) cuando existan los proyectos.
- Mecanismo de validación de entrada: Data Annotations o FluentValidation, cuando esa pieza entre en el proyecto.
- Tipo concreto del identificador (`int` frente a `Guid`) al crear el modelo.
- Tests con xUnit (y tests de frontend, si el temario los incluye).
- Registro de dependencias en `Program.cs` cuando ese archivo exista.
- Unicidad: ¿el título único aplica solo a pendientes o también al historial de completadas?
- Unicidad: ¿comparación exacta tras normalizar, o también se ignoran acentos?
- Recurrencia: frecuencias admitidas (diaria, semanal, mensual u otras) y si hace falta fecha de fin.
- Recurrencia: si al completar se crea una tarea nueva o se reprograma la misma fila.
- Recurrencia: si una tarea repetitiva se puede eliminar solo la ocurrencia actual o toda la serie.
- Recurrencia: si el alta exige fecha de vencimiento cuando la tarea es repetitiva.

### Fuera de alcance actual

- Autenticación y autorización.
- Paginación, filtros y ordenación del listado.
- Edición del título de una tarea.
- Plantillas o categorías.
- Desmarcar una tarea completada (el alcance es completar, no reabrir).
- Despliegue, contenedores o base de datos distinta de SQLite.
