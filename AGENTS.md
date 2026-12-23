# AGENTS.md

Instrucciones para agentes que trabajen en esta demo del curso: lista de tareas con API ASP.NET Core, capas separadas, SQLite/EF Core y frontend React. Léelo al inicio de cada sesión.

`README.md` es para **humanos** (alumnos y formadores): qué es el curso, cómo arrancar, mapa de la solución. Este archivo es para **ti**. No copies estas reglas al README. No reescribas el README para “completar” una tarea de código. Si piden un cambio en el README, cambia solo lo pedido. Si falta el README y nadie lo ha pedido, no lo crees: dilo.

## Regla principal: solo lo pedido

En **cada** petición haz únicamente lo que se te pide.

Si para completar esa petición falta otra pieza —una clase, una interfaz, un controlador, un servicio, una capa, el frontend, el propio proyecto/solución, o el `README.md`— **no la crees**. Para y di con claridad:

1. Qué pieza falta (nombre y capa).
2. Por qué la necesitas para lo pedido.
3. Qué hay que crear antes (sin crearlo).

No adelantes el temario. No “completes” el esqueleto. No scaffolds un proyecto, una capa o un `package.json` porque “hace falta para que compile”. Si el usuario pide un método en un servicio que no existe, no inventes el servicio: nómbralo y espera.

Ejemplos:

- Piden un `TodosController` y no hay proyecto API → no crees la solución; indica que falta el proyecto web/API.
- Piden un endpoint y no existe `ITodoService` → no crees el servicio; indica que falta.
- Piden persistir y no hay `AppDbContext` ni capa de datos → no crees EF ni el `.db`; indica que faltan.
- Piden un componente React y no hay app frontend → no ejecutes `create-vite`; indica que falta el proyecto React.

Excepción: archivos que el usuario **acaba de pedir explícitamente** en ese mensaje (o lista numerada de ese mensaje). Nada más.

## Qué es este proyecto

Demo de curso: CRUD de tareas (crear, listar, completar, eliminar). Backend en **español** para mensajes de API y textos de UI. Arquitectura en capas, no monolito Razor Pages ni MVC con vistas.

## Stack

- **.NET 10 / ASP.NET Core 10** — API REST con **controladores** (`[ApiController]`), no Minimal APIs salvo que se pida.
- **Servicios** — orquestación de casos de uso; los controladores no hablan con EF.
- **Capa de negocio** — proyecto aparte: reglas, validaciones de dominio, entidades de negocio.
- **Entity Framework Core + SQLite** — persistencia; migraciones, no `EnsureCreated()` salvo petición explícita.
- **React** — SPA que consume la API (TypeScript si el proyecto React ya está creado así).

No añadas paquetes NuGet ni dependencias npm sin que se pidan.

## Arquitectura de capas

Cuando existan, respeta esta dirección de dependencias. No las crees por tu cuenta.

```
React (frontend)
    → HTTP →  Api (controladores)
                  → Servicios
                        → Negocio (reglas / entidades de dominio)
                        → Datos (EF Core, DbContext, SQLite)
```

| Capa | Responsabilidad | No debe |
| --- | --- | --- |
| **Api** | HTTP, DTOs de request/response, códigos de estado, CORS para React | Lógica de negocio, `DbContext` directo, SQL |
| **Servicios** | Casos de uso: coordinar negocio + persistencia | Detalles HTTP (`HttpContext`, `IActionResult`) |
| **Negocio** | Reglas e invariantes (título obligatorio, no completar dos veces, etc.) | EF, ASP.NET, React |
| **Datos** | `DbContext`, entidades de persistencia, migraciones SQLite | HTTP, reglas de UI |
| **Frontend** | UI React, llamadas `fetch`/cliente HTTP a la API | Duplicar reglas de negocio del servidor |

Controlador delgado → servicio → negocio y/o repositorio/contexto. DTOs en el borde HTTP; entidades de dominio en negocio; entidades EF en datos. Mapear entre ellas; no exponer entidades EF al cliente.

## Estructura esperada (cuando esté creada)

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

Nombres reales: los de los `.csproj` / `package.json` que haya en el repo. Si aún no hay solución, **no la crees**; dilo.

## Comandos (solo si el proyecto ya existe)

```bash
dotnet restore
dotnet build
dotnet run --project src/DemoCURDEV.Api
dotnet test
dotnet format --verify-no-changes
```

Migraciones (proyecto de datos + startup API):

```bash
dotnet ef migrations add NombreMigracion --project src/DemoCURDEV.Data --startup-project src/DemoCURDEV.Api
dotnet ef database update --project src/DemoCURDEV.Data --startup-project src/DemoCURDEV.Api
```

Frontend, si existe `frontend/package.json`:

```bash
npm install
npm run dev
npm run build
npm test
```

No commitear `*.db`. Sí commitear migraciones cuando el usuario pida persistir el esquema.

## API (controladores)

- `ControllerBase` + `[ApiController]` + `[Route("api/[controller]")]`.
- Inyectar **servicios**, no `DbContext`.
- Códigos HTTP coherentes: `200/201` éxito, `400` validación, `404` no encontrado.
- Validación de entrada con Data Annotations o FluentValidation **si ya está en el proyecto**; si no está, no lo añadas por iniciativa.
- CORS: solo lo que el usuario pida, típicamente el origen de Vite en desarrollo.
- Async de punta a punta; `CancellationToken` en acciones y llamadas a EF.

## Servicios y negocio

- Interfaz + implementación (`ITodoService` / `TodoService`) cuando esa pieza exista o se pida.
- El servicio no contiene reglas profundas: las delega a la capa de negocio.
- La capa de negocio no referencia EF ni ASP.NET Core.
- Registrar lifetimes en `Program.cs` **solo si ese archivo ya existe** y la petición incluye el registro. DbContext scoped; no inyectar scoped en singleton.

## Entity Framework Core + SQLite

- Un `DbContext`. Fluent API en `OnModelCreating`.
- Cadena `Data Source=...` en `appsettings.json`. Sin secretos.
- APIs async (`ToListAsync`, `SaveChangesAsync`). Nada de `.Result` / `.Wait()`.
- Fechas en UTC. `bool` para completado (SQLite lo mapea a entero).
- Tras cambiar el modelo: el usuario debe pedir la migración; no la generes de rebote.

## React

- Componentes funcionales. Estado local o el que ya use el proyecto (no instales Redux/React Query sin pedirlo).
- Textos de UI en español.
- La API es la fuente de verdad; no simules un backend paralelo si la API existe.
- No mezcles estilos ni librerías UI nuevas sin petición.

## Estilo C#

- Nullable habilitado; no introducir avisos nuevos.
- File-scoped namespaces. Clases `sealed` salvo herencia intencionada.
- Constructores primarios para DI.
- Records para DTOs cuando encajen.

## Pruebas

- Cubrir lo que el usuario pida (servicio, negocio, controlador). No inventes una suite completa.
- No borres ni saltes un test para que pase.
- Si hay tests: `dotnet test` (y el de frontend si aplica) antes de dar por hecho. Si no pudiste ejecutarlos, dilo.

## Acuerdo de trabajo

- Una frase con la tarea y los archivos **existentes** que vas a tocar.
- Diff mínimo. Sin refactors, renames ni capas extra.
- Si falta una pieza: **para**, lista lo que falta, no escribas código de esas piezas.
- No commits salvo que se pidan.
- Entrega: qué cambió, cómo se verificó, qué sigue faltando (si algo).
