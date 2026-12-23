# Lista de tareas — demo del curso

Aplicación de lista de tareas que construiremos durante el curso: una **API ASP.NET Core** en capas y un **frontend React**. Este README es la guía para personas. Si usas un asistente de código, él debe leer `AGENTS.md`.

**Versión actual:** 0.2 (23 de diciembre de 2026)

## Qué vamos a construir

Un CRUD de tareas:

- crear una tarea
- listarlas
- marcarlas como completadas
- eliminarlas

La interfaz y los mensajes de la API van en **español**.

## Cómo está organizada la solución

No es un monolito con vistas en el servidor. Cada parte tiene un papel:

| Pieza | Para qué sirve |
| --- | --- |
| **API** (controladores) | Expone HTTP. Recibe peticiones y devuelve JSON. No contiene las reglas de negocio. |
| **Servicios** | Orquestan el caso de uso: “crear tarea”, “completar tarea”, etc. |
| **Negocio** | Reglas e invariantes (título obligatorio, estados válidos…). No sabe de HTTP ni de SQLite. |
| **Datos** | Entity Framework Core y **SQLite**. Persistencia y migraciones. |
| **React** | La UI. Habla con la API por HTTP. |

Flujo típico:

```
Navegador (React)  →  API (controladores)  →  Servicios  →  Negocio
                                                      ↘  Datos (EF / SQLite)
```

Los proyectos concretos (`*.csproj`, carpeta `frontend/`, etc.) irán apareciendo **a medida que avancemos el temario**. Si abres el repo al principio y ves poco código, es normal.

## Requisitos

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) (LTS) para el frontend
- Un editor (Visual Studio, VS Code o Cursor)
- Opcional: `dotnet-ef` cuando lleguemos a migraciones (`dotnet tool install --global dotnet-ef`)

## Cómo ejecutarlo

Cuando existan los proyectos, desde la raíz del repositorio:

**API**

```bash
dotnet restore
dotnet run --project src/DemoCURDEV.Api
```

**Frontend** (otra terminal)

```bash
cd frontend
npm install
npm run dev
```

La SPA de desarrollo (Vite, por ejemplo `http://localhost:5173`) llamará a la API. Las URLs exactas y CORS se fijarán cuando montemos esas piezas.

**Tests**

```bash
dotnet test
```

La base SQLite suele ser un archivo local (por ejemplo `todos.db`). No hace falta instalar SQL Server. Ese archivo no se versiona; las **migraciones** sí.

## Documentación del repo

| Archivo | Quién lo usa |
| --- | --- |
| `README.md` (este) | Nosotras y nosotros: contexto del curso, arranque, mapa de la solución |
| `AGENTS.md` | El asistente de código: convenciones, capas y la regla de no adelantar el temario |

Si algo de este README se queda atrás respecto al código (puerto, nombre de proyecto, script de npm), actualízalo en el mismo cambio o deja constancia. No hace falta duplicar aquí las reglas internas del agente.

## Versiones

Control básico del estado del repositorio. Cada fila es un hito en `main`. Al avanzar el temario, se sube la versión y se añade una fila.

| Versión | Fecha | Qué incluye |
| --- | --- | --- |
| 0.1 | 2026-12-23 | Arranque del repo: `README.md`, `AGENTS.md`, `.gitignore` y configuración de VS Code |
| 0.2 | 2026-12-23 | Skill de mensajes de commit en `.cursor/skills/commit-messages` |
