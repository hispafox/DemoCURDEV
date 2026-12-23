---
name: diseno-analisis
description: 'Genera el documento de análisis y diseño completo de DemoCURDEV. Úsalo cuando quieras crear o regenerar el análisis de la aplicación, necesites documentar la arquitectura en capas, diseñar los endpoints de la API, definir el modelo de datos, o producir el documento de diseño inicial del proyecto.'
---

# Skill: Diseño y Análisis del Proyecto

Skill de este repositorio (`DemoCURDEV`). Genera o regenera el documento de análisis y diseño. No implementa código, no crea proyectos ni capas, y no adelanta el temario.

## Cuándo usar este skill

- El usuario pide "hacer el análisis", "generar el diseño", "crear el documento de análisis"
- Se quiere documentar la arquitectura antes de empezar a codificar
- Se necesita regenerar o actualizar el documento de diseño

## Procedimiento

### Paso 1 — Leer el contexto del proyecto

Leer los siguientes ficheros para entender el proyecto antes de generar nada:

- [`README.md`](../../../README.md) — objetivos del curso, CRUD previsto y mapa de la solución
- [`AGENTS.md`](../../../AGENTS.md) — stack, capas, convenciones y regla de no adelantar el temario

Si ya existe código o `docs/analisis-diseño.md`, leer también lo que haya en el repo para no contradecir decisiones ya tomadas.

### Paso 2 — Crear el fichero de análisis

Crear el fichero `docs/analisis-diseño.md` (la carpeta `docs/` ya existe en este repo; no la borres ni toques otros documentos de `docs/`).

El documento describe el **diseño previsto** de la demo. Si alguna pieza aún no está en el código (API, servicios, negocio, datos, React), documentarla como diseño; **no crear** esos proyectos ni ficheros de código.

El alcance funcional es el del README: crear, listar, completar y eliminar tareas. No inventar features extra (plantillas, recurrencia, autenticación, paginación) salvo que el usuario las pida.

El documento debe incluir las siguientes secciones **en este orden**:

#### 1. Objetivo del proyecto

Descripción en 2-3 frases de qué hace la aplicación y para qué sirve. Demo didáctica de curso: CRUD de tareas con API ASP.NET Core en capas y frontend React. Interfaz y mensajes de API en español.

#### 2. Stack tecnológico

Tabla con cada tecnología, su versión y su rol:

| Tecnología | Versión | Rol |
|---|---|---|
| ASP.NET Core | 10 | API REST con controladores |
| Entity Framework Core | 10 | ORM / acceso a datos |
| SQLite | — | Base de datos embebida |
| React | — | SPA que consume la API |
| xUnit | — | Tests (cuando el temario llegue a ellos) |

Ajustar versiones y piezas al estado real del repo y a `AGENTS.md`. No añadir paquetes ni librerías que no estén pedidos.

#### 3. Arquitectura de capas

Describir la arquitectura en capas de `AGENTS.md`, con responsabilidad de cada una y la estructura de carpetas **esperada** (aunque aún no exista):

```
React (frontend)
    → HTTP →  Api (controladores)
                  → Servicios
                        → Negocio (reglas / entidades de dominio)
                        → Datos (EF Core, DbContext, SQLite)
```

| Capa | Responsabilidad |
|---|---|
| Api | HTTP, DTOs, códigos de estado, CORS |
| Servicios | Casos de uso: coordinar negocio y persistencia |
| Negocio | Reglas e invariantes; sin EF ni ASP.NET |
| Datos | DbContext, entidades EF, migraciones SQLite |
| Frontend | UI React; la API es la fuente de verdad |

Estructura esperada (nombres reales cuando existan los `.csproj` / `package.json`):

```
DemoCURDEV.slnx
src/
  DemoCURDEV.Api/
  DemoCURDEV.Services/
  DemoCURDEV.Business/
  DemoCURDEV.Data/
frontend/
tests/
```

Reglas a dejar explícitas: controladores delgados; inyectar servicios, no `DbContext`; DTOs en el borde HTTP; no exponer entidades EF al cliente; negocio sin EF ni ASP.NET.

#### 4. Modelo de datos

Definir el modelo principal de una tarea con campos, tipos y descripción. Como mínimo: identificador, título, completado y fecha de creación (UTC). Separar, si aporta claridad, entidad de dominio, entidad de persistencia y DTOs de request/response.

No añadir entidades que el alcance actual no necesite.

#### 5. Endpoints API REST

Tabla completa de los endpoints del CRUD. Usar controladores (`[ApiController]`), no Minimal APIs. Códigos coherentes: `200`/`201` éxito, `400` validación, `404` no encontrado.

| Verbo | Ruta | Descripción | Respuesta OK |
|---|---|---|---|
| GET | /api/todos | Listar todas las tareas | 200 + array |
| POST | /api/todos | Crear una tarea | 201 + tarea |
| … | … | Completar y eliminar según el diseño | … |

Agrupar por recurso. Incluir verbo, ruta, descripción, respuesta OK y errores. Completar una tarea es una acción de dominio (no completar dos veces); documentar la ruta elegida y justificarla en decisiones de diseño.

#### 6. Decisiones de diseño

Lista de decisiones y su justificación, alineadas con `AGENTS.md`. Cubrir al menos:

- SQLite frente a SQL Server
- Controladores frente a Minimal APIs
- Arquitectura en capas (proyectos separados) frente a un monolito
- Inyección de dependencias por constructor
- DTOs en la API; entidades de dominio en negocio; entidades EF en datos
- Migraciones de EF Core, no `EnsureCreated()`
- Mensajes de API y textos de UI en español
- React como SPA; la API es la fuente de verdad

#### 7. Pendientes / Preguntas abiertas

Lista de aspectos no definidos aún: CORS y URLs exactas, TypeScript en React, paginación, autenticación, validación (Data Annotations / FluentValidation), nombres definitivos de rutas si el código aún no existe, etc. Distinguir lo pendiente de temario de lo que queda fuera de alcance.

### Paso 3 — Confirmar la creación

Informar al usuario de la ruta del fichero generado y hacer un resumen de 3-4 líneas con las decisiones de diseño más relevantes.

No modificar `README.md` ni `AGENTS.md` salvo que el usuario lo pida. No crear código de la aplicación.
