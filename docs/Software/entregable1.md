# CE021 - Entregable 1: Requerimientos y Diseño del Sistema

## 1. Descripción

Este entregable define, valida y diseña la solución **Yana** antes de su construcción. Incluye la especificación de requerimientos funcionales y no funcionales, las reglas de negocio de la Academia SERUNA, el prototipo navegable (sistema de diseño *Antigravity* + manual de marca Yana), el diseño arquitectónico sobre Next.js 16 y Supabase, y los modelos de diseño detallado (UML) de los flujos críticos: chat RAG con materiales, generación de sesiones de clase con IA y control de pensiones.

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE02: Ingeniería de Software
* **Entregable:** Entregable 1: Requerimientos y Diseño del Sistema
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-I
* **Fecha:** Julio 2026

### Resumen Ejecutivo

La Academia SERUNA (≈200 alumnos en primaria, secundaria y pre-universitaria) gestiona su operación académica y financiera de forma manual: los docentes invierten gran parte de su tiempo en tareas administrativas, los padres no tienen visibilidad del rendimiento de sus hijos y la dirección no controla la morosidad de pensiones en tiempo real.

Yana responde a ese problema con una plataforma web multi-rol construida sobre Next.js 16 y Supabase, con un núcleo de IA (Google Gemini) que permite a los alumnos "chatear" con sus materiales de estudio (estilo NotebookLM), a los docentes generar sílabos y sesiones de clase con un clic, y a la dirección monitorear finanzas, morosidad y costos de IA desde dashboards dedicados.

Este documento especifica **5 módulos** (Alumno, Docente, Padre, Dueño, Admin) con sus requerimientos funcionales y no funcionales, valida el alcance con los stakeholders de la academia, y define una arquitectura de tres capas — cliente (React Server Components + islas interactivas), servidor (Server Actions y API Routes) y servicios gestionados (Supabase para datos/auth/storage y Gemini para IA) — con trazabilidad completa entre requerimientos, prototipo y diseño.

### Sección 1: Especificación de Requerimientos

#### 1.1 Requerimientos Funcionales

**Módulo Alumno (RF-A)**

| ID | Requerimiento | Prioridad |
|---|---|---|
| RF-A01 | El alumno puede crear cuadernos de estudio IA y subir/vincular fuentes (PDF, texto, web, YouTube) para chatear con ellas | Alta |
| RF-A02 | La IA genera resúmenes, mapas mentales, quizzes, flashcards, tablas e infografías a partir de las fuentes del cuaderno | Alta |
| RF-A03 | El alumno visualiza rutas de aprendizaje gamificadas (nodos con XP, monedas y niveles jefe) por curso | Alta |
| RF-A04 | El alumno rinde simuladores de examen con retroalimentación inmediata de la IA | Alta |
| RF-A05 | El sistema registra XP, rachas de días consecutivos, monedas, nivel e insignias del alumno | Media |
| RF-A06 | El alumno accede a la biblioteca digital de recursos por sesión (videos, documentos) | Media |
| RF-A07 | El alumno avanza por sesiones de clase estructuradas en pasos (Propósito, Motivación, Explica, Aplica, Crea) con registro de progreso | Alta |

**Módulo Docente (RF-D)**

| ID | Requerimiento | Prioridad |
|---|---|---|
| RF-D01 | El docente genera la dosificación del sílabo por semanas a partir del libro guía usando IA (plantillas de sílabo) | Alta |
| RF-D02 | El docente genera la estructura de la sesión del día con IA: Propósito, Motivación, Explica, Aplica, Crea | Alta |
| RF-D03 | El docente gestiona unidades, sesiones, recursos, tareas y evaluaciones de sus cursos asignados | Alta |
| RF-D04 | El docente registra asistencia por curso y fecha (presente, tardanza, falta, justificada) | Alta |
| RF-D05 | El docente registra notas y califica entregas de tareas con comentarios | Alta |
| RF-D06 | La IA genera bancos de preguntas (opción múltiple, V/F, desarrollo) a partir del material subido | Media |
| RF-D07 | El docente administra su calendario de clases, reuniones, exámenes y tareas | Baja |

**Módulo Padre (RF-P)**

| ID | Requerimiento | Prioridad |
|---|---|---|
| RF-P01 | El padre visualiza el rendimiento (notas, asistencia, progreso) de sus hijos vinculados en tiempo real | Alta |
| RF-P02 | El padre consulta su estado de cuenta de pensiones (pendiente, pagado, vencido) con cronograma | Alta |
| RF-P03 | El padre recibe comunicados y circulares de la academia | Media |
| RF-P04 | El padre recibe alertas inteligentes cuando el alumno baja su rendimiento o registra inasistencias | Media |

**Módulo Dueño (RF-O)**

| ID | Requerimiento | Prioridad |
|---|---|---|
| RF-O01 | El dueño visualiza ingresos vs. gastos mensuales en el dashboard financiero | Alta |
| RF-O02 | El sistema genera el reporte de morosidad automático (quién debe, cuánto y desde cuándo) | Alta |
| RF-O03 | El dueño genera y controla el cronograma de pensiones por período, nivel y tarifa | Alta |
| RF-O04 | El dueño monitorea el consumo de tokens de IA y su costo (USD) por función y usuario | Media |
| RF-O05 | El dueño visualiza KPIs académicos y gestión de vacantes por nivel | Media |

**Módulo Admin (RF-M)**

| ID | Requerimiento | Prioridad |
|---|---|---|
| RF-M01 | El admin crea y gestiona usuarios con roles (alumno, docente, padre, admin, owner) | Alta |
| RF-M02 | El admin configura la estructura académica: períodos, niveles, grados, cursos, matrículas e inscripciones | Alta |
| RF-M03 | El admin vincula padres con alumnos (relación tutor) | Alta |
| RF-M04 | El sistema registra auditoría de movimientos (audit logs) | Media |

#### 1.2 Requerimientos No Funcionales

| ID | Categoría | Requerimiento |
|---|---|---|
| RNF-01 | Seguridad | Toda tabla de datos tiene Row Level Security (RLS) activo; cada rol solo accede a sus datos |
| RNF-02 | Seguridad | Autenticación gestionada por Supabase Auth con protección de rutas vía middleware de Next.js |
| RNF-03 | Rendimiento | Renderizado con React Server Components y streaming; carga inicial < 3 s en conexión 4G |
| RNF-04 | Usabilidad | Interfaz 100 % en español, tono directo y alentador según manual de marca; PWA-friendly para padres |
| RNF-05 | Diseño | Cumplimiento estricto del sistema de diseño *Antigravity* y la paleta de marca (indigo #6366E6, ámbar solo gamificación) |
| RNF-06 | Escalabilidad | Arquitectura multi-institucional (SaaS): la estructura académica es configurable por período/nivel/grado |
| RNF-07 | Mantenibilidad | TypeScript estricto en todo el proyecto; componentes RSC por defecto, `"use client"` solo con interactividad |
| RNF-08 | Costos | El consumo de IA se registra por token y función (`ai_token_usage`) para asegurar rentabilidad |
| RNF-09 | Disponibilidad | Objetivo de disponibilidad 99.5 % mensual (ver línea de Infraestructura, SLA) |

#### 1.3 Reglas de Negocio

| ID | Regla |
|---|---|
| RN-01 | Un alumno se **matricula** en un nivel/grado dentro de un período; la matrícula habilita **inscripciones** a cursos específicos |
| RN-02 | El nivel Pre-universitaria no registra grados (grado_id nulo) |
| RN-03 | Las pensiones se generan por tarifa de nivel y período, con día de vencimiento configurable (1–28); estados: pendiente → pagado / vencido / anulado |
| RN-04 | Solo el docente asignado al curso puede registrar asistencia y notas de ese curso |
| RN-05 | Un padre solo ve la información de los alumnos con los que tiene relación activa (padre, madre, apoderado) |
| RN-06 | El XP y las monedas solo se otorgan por acciones de aprendizaje verificables (sesión completada, quiz aprobado, nodo de ruta superado) |
| RN-07 | La asistencia admite un único registro por alumno, curso y fecha |

#### 1.4 Restricciones del Sistema

- Presupuesto de operación limitado: servicios gestionados de capa gratuita/baja (Supabase, Gemini Flash) y una sola instancia EC2.
- El contenido educativo lo proveen los docentes; la IA no genera contenido sin fuentes.
- Normativa peruana de protección de datos personales (Ley N.° 29733), crítica por tratarse de datos de menores.

#### 1.5 Historias de Usuario (muestra representativa)

> **HU-01 — Chat con materiales (Alumno)**
> *Como* alumno de secundaria, *quiero* hacerle preguntas a mis PDFs de física, *para* entender los temas sin releer todo el libro.
> **Criterios de aceptación:** dado un cuaderno con al menos una fuente en estado `ready`, cuando pregunto algo, la IA responde citando el contenido de la fuente; si no hay fuentes, el chat me pide agregar una.

> **HU-02 — Sesión con un clic (Docente)**
> *Como* docente, *quiero* generar la estructura de mi clase de hoy con IA, *para* dedicar mi tiempo a enseñar y no a llenar formatos.
> **Criterios de aceptación:** dada una sesión de un curso, cuando pido generarla, obtengo los 5 pasos (Propósito, Motivación, Explica, Aplica, Crea) editables antes de publicar.

> **HU-03 — Estado de cuenta (Padre)**
> *Como* apoderado, *quiero* ver qué pensiones debo y cuáles pagué, *para* mantenerme al día sin llamar a la academia.
> **Criterios de aceptación:** veo el cronograma del período activo con estado y fecha de vencimiento por cuota, y el detalle del método de pago cuando ya pagué.

> **HU-04 — Morosidad (Dueño)**
> *Como* dueño de la academia, *quiero* un reporte automático de morosidad, *para* tomar decisiones de cobranza sin revisar cuadernos.
> **Criterios de aceptación:** el reporte lista alumnos con cuotas vencidas, monto acumulado y antigüedad de la deuda, filtrable por nivel.

### Sección 2: Prototipo Navegable

El prototipo de Yana se rige por dos fuentes de verdad visual:

1. **Sistema de diseño Antigravity** (`antigravity/` en el repositorio): pantallas de referencia por módulo (Alumno, Docente, Padre, Admin, Dueño). Regla de oro: ningún componente inventa patrones visuales propios.
2. **Manual de marca Yana**: paleta indigo (#6366E6) para marca/acciones/IA, ámbar (#F5A623) reservado exclusivamente a gamificación, neutros pizarra para el ~90 % de cada pantalla; tipografías Plus Jakarta Sans (títulos) e Inter (cuerpo).

**Flujo de navegación implementado** (el prototipo evolucionó a producto funcional):

![Flujo de navegación implementado (el prototipo evolucionó a producto funcional)](../img/flujo-navegacion-implementado.png)

```mermaid
flowchart TD
  L[/login/] -->|rol alumno| A[/alumno/dashboard/]
  L -->|rol docente| D[/docente/dashboard/]
  L -->|rol padre| P[/padre/dashboard/]
  L -->|rol owner| O[/owner/financials/]
  L -->|rol admin| M[/admin/dashboard/]

  A --> A1[ai-study<br/>Centro de estudio IA]
  A --> A2[learning-paths<br/>Rutas gamificadas]
  A --> A3[exams · library · achievements · cursos]

  D --> D1[class-planning<br/>Copiloto de planificación]
  D --> D2[cursos · students · calendar]

  P --> P1[rendimiento · pagos · comunicaciones · alertas]
  O --> O1[financials · morosidad · pensiones · ai-costs · kpis · growth]
  M --> M1[academic-config · users · audit-logs · settings]
```

> 📎 Pendiente: insertar capturas de las pantallas principales por módulo (`![Pantalla](../assets/...png)`) y el acta de validación con la dirección de la Academia SERUNA.

### Sección 3: Diseño Arquitectónico

#### 3.1 Vista de contenedores

```mermaid
flowchart TB
  subgraph Cliente["Navegador (alumno, docente, padre, dueño, admin)"]
    UI[React 19 · RSC + islas 'use client'<br/>Tailwind CSS v4 · sistema Yana]
  end

  subgraph Servidor["AWS EC2 — Next.js 16 (App Router)"]
    MW[Middleware<br/>protección de rutas por rol]
    RSC[Server Components<br/>fetch de datos]
    SA[Server Actions<br/>auth · course · asistencia · pensiones · gamification]
    API[API Routes<br/>/api/ai-study · /api/owner]
  end

  subgraph Gestionados["Servicios gestionados"]
    SB[(Supabase<br/>PostgreSQL + RLS · Auth · Storage)]
    GM[Google Gemini<br/>chat RAG · generación de contenido]
  end

  UI --> MW --> RSC
  UI --> SA
  UI --> API
  RSC --> SB
  SA --> SB
  API --> SB
  API --> GM
  SA --> GM
```

#### 3.2 Diagrama de despliegue

![Diagrama de despliegue](../img/diagrama-despliegue.png)

```mermaid
flowchart LR
  subgraph AWS["AWS us-east-1 · VPC 10.0.0.0/16"]
    subgraph EC2["EC2 (subred pública)"]
      NG[Nginx :443<br/>reverse proxy + TLS] --> ND[Node.js<br/>next start :3000]
    end
  end
  Internet((Internet)) --> NG
  ND --> SB[(Supabase Cloud)]
  ND --> GM[Gemini API]
```

El detalle de red, seguridad y centro de datos se desarrolla en la línea [CE03 Infraestructura](../Infraestructura/entregable1.md).

#### 3.3 Registro de decisiones arquitectónicas (ADR)

| # | Decisión | Alternativas | Justificación |
|---|---|---|---|
| ADR-01 | Next.js 16 App Router con RSC | SPA React + API separada | Un solo despliegue, streaming, menos JS al cliente, Server Actions eliminan una capa de API propia |
| ADR-02 | Supabase como BaaS | PostgreSQL autogestionado + Auth propia | Auth, RLS, Storage y Realtime listos; RLS lleva la autorización al dato, no solo a la ruta |
| ADR-03 | Google Gemini para IA | OpenAI, Anthropic | File API para RAG sobre PDFs, costo bajo (Flash), integración con el flujo NotebookLM |
| ADR-04 | Server Actions para mutaciones | API REST propia | Tipado extremo a extremo, revalidación integrada con el App Router |
| ADR-05 | Registro de tokens IA en BD (`ai_token_usage`) | Confiar en el billing del proveedor | El dueño necesita costo por función/usuario para asegurar rentabilidad (RF-O04) |

### Sección 4: Diseño Detallado

#### 4.1 Diagrama de secuencia — Chat RAG del Centro de Estudio IA

```mermaid
sequenceDiagram
  actor Al as Alumno
  participant UI as ai-study (client)
  participant API as /api/ai-study/notebooks
  participant SB as Supabase
  participant GM as Gemini

  Al->>UI: Sube PDF al cuaderno
  UI->>API: POST fuente
  API->>GM: Upload File API
  GM-->>API: gemini_file_uri
  API->>SB: insert ai_notebook_sources (status: ready)
  Al->>UI: Pregunta sobre el material
  UI->>API: POST mensaje
  API->>SB: select fuentes del cuaderno (RLS: user_id)
  API->>GM: generateContent(pregunta + file_uris)
  GM-->>API: respuesta fundamentada
  API->>SB: insert ai_token_usage (tokens, costo)
  API-->>UI: respuesta en streaming
```

#### 4.2 Diagrama de secuencia — Generación de sesión de clase (Docente)

```mermaid
sequenceDiagram
  actor Do as Docente
  participant CP as class-planning (client)
  participant SA as Server Action
  participant GM as Gemini
  participant SB as Supabase

  Do->>CP: "Generar sesión de hoy"
  CP->>SA: generarSesion(sesion_id)
  SA->>SB: contexto del curso/unidad/sesión
  SA->>GM: prompt pedagógico (5 pasos)
  GM-->>SA: Propósito · Motivación · Explica · Aplica · Crea
  SA->>SB: upsert material_sesion_pasos
  SA-->>CP: revalidatePath → sesión lista para editar
```

#### 4.3 Diagrama de estados — Pensión (`pagos_pension.estado`)

```mermaid
stateDiagram-v2
  [*] --> pendiente : cronograma generado
  pendiente --> pagado : registro de pago
  pendiente --> vencido : pasa fecha_vencimiento
  vencido --> pagado : pago tardío
  pendiente --> anulado : corrección administrativa
  vencido --> anulado : corrección administrativa
  pagado --> [*]
```

#### 4.4 Modelo de dominio (clases principales)

```mermaid
classDiagram
  class Profile { +role: alumno|docente|padre|admin|owner +xp +streak_days +coins }
  class Periodo { +nombre +tipo +activo }
  class Nivel { +slug: primaria|secundaria|pre-universitaria }
  class CursoAcademico { +nombre +horas_semanales }
  class Matricula { +estado }
  class Inscripcion { +estado +nota_final }
  class SesionCurso { +titulo +estado_desarrollo }
  class PagoPension { +concepto +monto +estado }
  class AiNotebook { +title +source_count }

  Profile "1" --> "*" Matricula : alumno
  Matricula "1" --> "*" Inscripcion
  Inscripcion "*" --> "1" CursoAcademico
  CursoAcademico "*" --> "1" Nivel
  CursoAcademico "*" --> "1" Periodo
  CursoAcademico "1" --> "*" SesionCurso : unidades
  Profile "1" --> "*" PagoPension : alumno
  Profile "1" --> "*" AiNotebook : user
  Profile "1" --> "*" Profile : relacion_padre_alumno
```

El modelo de datos físico completo (33 tablas) se documenta en el [Entregable 2](entregable2.md).

### Anexos

- **Matriz de trazabilidad de requerimientos** (extracto):

| Requerimiento | Prototipo (ruta) | Componente de diseño | Tabla(s) |
|---|---|---|---|
| RF-A01/A02 | `/alumno/ai-study` | Secuencia 4.1 | `ai_notebooks`, `ai_notebook_sources`, `ai_notebook_cards` |
| RF-A03/A05 | `/alumno/learning-paths`, `/alumno/achievements` | Modelo de dominio | `learning_paths`, `path_nodes`, `challenges`, `badges`, `profiles` |
| RF-D02 | `/docente/class-planning` | Secuencia 4.2 | `sesiones_curso`, `material_sesion_pasos` |
| RF-D04 | `/docente/students` | RN-07 | `asistencias` |
| RF-P02 / RF-O02/O03 | `/padre/pagos`, `/owner/morosidad`, `/owner/pensiones` | Estados 4.3 | `pagos_pension`, `tarifas_pension` |
| RF-O04 | `/owner/ai-costs` | ADR-05 | `ai_token_usage` |
| RF-M02 | `/admin/academic-config` | RN-01/RN-02 | `periodos`, `niveles`, `grados`, `cursos_academicos`, `matriculas`, `inscripciones` |

> 📎 Pendiente: acta de validación de requerimientos firmada por los stakeholders de la Academia SERUNA (dirección, un docente, un padre de familia).

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia en este documento |
|---|---|
| Completitud y claridad de requerimientos (SRS: RF, RNF, reglas, restricciones) | Sección 1 (1.1–1.4) |
| Coherencia entre requerimientos, prototipos y diseño | Matriz de trazabilidad (Anexos) + Sección 2 |
| Definición de arquitectura del sistema | Sección 3 (contenedores, despliegue, ADR) |
| Modelado del sistema (UML) | Sección 4 (secuencia, estados, clases) |
| Trazabilidad de requerimientos | Anexos — matriz RF → ruta → diseño → tablas |
| Validación con stakeholders | Historias de usuario con criterios de aceptación + acta pendiente en Anexos |
