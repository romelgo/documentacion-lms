# Yana — Copiloto de Aprendizaje y Enseñanza

**Documentación del Proyecto de Evaluación de Fin de Carrera 2026**

| Campo | Detalle |
|---|---|
| **Proyecto** | Yana — Plataforma de aprendizaje y enseñanza con IA |
| **Organización caso de estudio** | Academia SERUNA (≈200 alumnos: primaria, secundaria y pre-universitaria) |
| **Responsable** | Romel Gutierrez |
| **Universidad** | Universidad Peruana Unión (UPeU) — E.P. Ingeniería de Sistemas |
| **Evaluación** | Perfil de egreso — Líneas CE01 Gestión, CE02 Software y CE03 Infraestructura |

---

## ¿Qué es Yana?

Yana no es un LMS (Learning Management System) tradicional: es un **Copiloto de Aprendizaje y Enseñanza**. Su propósito es eliminar la fricción administrativa para el docente y convertir el estudio en un estado de flujo para el alumno.

El nombre nace del quechua: el *yana* es el compañero dedicado que acompaña y sirve. Esa es la promesa de la plataforma: un copiloto de IA que estudia junto al alumno y planifica junto al docente. Con un núcleo de Inteligencia Artificial RAG, los libros de texto "cobran vida": los alumnos chatean con su material de estudio, mientras los docentes reducen su carga administrativa gracias a la automatización inteligente.

### Módulos de la plataforma

| Módulo | Rol | Funcionalidad principal |
|---|---|---|
| **Alumno** | `alumno` | Centro de estudio IA (estilo NotebookLM), rutas de aprendizaje gamificadas, simulador de exámenes, XP/rachas/insignias |
| **Docente** | `docente` | Copiloto de planificación: generador de sílabo, diseñador de sesiones, evaluaciones asistidas por IA, asistencia y notas |
| **Padre** | `padre` | Panel de rendimiento en tiempo real, estado de cuenta y pagos de pensiones, comunicados y alertas |
| **Dueño** | `owner` | Dashboard financiero, reporte de morosidad, control de costos de IA, gestión de vacantes |
| **Admin** | `admin` | Configuración académica (períodos, niveles, grados, cursos), gestión de usuarios y roles |

### Stack tecnológico

- **Frontend/Backend:** Next.js 16 (App Router, RSC) + React 19 + TypeScript 5 + Tailwind CSS v4
- **Datos y autenticación:** Supabase (PostgreSQL con RLS, Auth, Storage)
- **Inteligencia Artificial:** Google Gemini (RAG sobre materiales del docente)
- **Infraestructura:** AWS (VPC + EC2 con Nginx y Node.js), Supabase y Gemini como servicios gestionados

![stack-tecnologico](img/stack-tecnologico.png)

```mermaid
flowchart LR
  U[Usuarios<br/>Alumno · Docente · Padre · Dueño · Admin] --> N[Next.js 16<br/>AWS EC2]
  N --> S[(Supabase<br/>PostgreSQL + Auth + Storage)]
  N --> G[Google Gemini<br/>IA RAG]
```

---

## Estructura de la documentación

Este sitio organiza las evidencias del proyecto según las **tres líneas de evaluación** del perfil de egreso. Usa el menú de navegación para explorar cada entregable.

### CE02: Ingeniería de Software

El desarrollo de Yana como sistema de software: requerimientos, arquitectura, plataforma de datos, sistema funcional, calidad y sustentación.

| Entregable | Competencia | Contenido |
|---|---|---|
| [Entregable 1](Software/entregable1.md) | CE021 | Requerimientos y Diseño del Sistema |
| [Entregable 2](Software/entregable2.md) | CE022 | Plataforma de Datos del Sistema |
| [Entregable 3](Software/entregable3.md) | CE023 | Sistema de Software Funcional Integrado |
| [Entregable 4](Software/entregable4.md) | CE024 | Calidad, Operación y Evolución del Sistema |
| [Entregable 5](Software/entregable5.md) | CE0217 | Presentación, Video pitch y Sustentación Final |

### CE03: Infraestructura Tecnológica

El despliegue de Yana sobre AWS: diseño e implementación de red, seguridad de la información y centro de datos.

| Entregable | Competencia | Contenido |
|---|---|---|
| [Entregable 1](Infraestructura/entregable1.md) | CE0311 | Diseño de Red |
| [Entregable 2](Infraestructura/entregable2.md) | CE0321 | Planificación de Seguridad |
| [Entregable 3](Infraestructura/entregable3.md) | CE0331 | Diseño de Centro de Datos |
| [Entregable 1 — Impl.](Infraestructura/entregable1-imp.md) | CE0312 · CE0313 | Implementación y Testing de Red |
| [Entregable 2 — Impl.](Infraestructura/entregable2-imp.md) | CE0322 · CE0323 · CE0324 | Implementación, Monitoreo y Ética de Seguridad |
| [Entregable 3 — Impl.](Infraestructura/entregable3-imp.md) | CE0332 · CE0333 | Implementación y Control de Centro de Datos |

### CE01: Gestión de Tecnologías de Información

Yana como iniciativa de transformación digital para la Academia SERUNA: diagnóstico, caso de negocio, gestión del proyecto, mejora de procesos y solución TIC integrada.

| Entregable | Competencia | Contenido |
|---|---|---|
| [Entregable 1](Gestion/entregable1.md) | CE0111–CE0115 | Diagnóstico Organizacional y Alineamiento Estratégico |
| [Entregable 2](Gestion/entregable2.md) | CE0113 | Business Case del Proyecto |
| [Entregable 3](Gestion/entregable3.md) | CE0121–CE0125 | Plan de Gestión del Proyecto |
| [Entregable 4](Gestion/entregable4.md) | CE0131–CE0135 | Modelado de Procesos AS-IS / TO-BE |
| [Entregable 5](Gestion/entregable5.md) | CE0141–CE0145 | Propuesta de Solución TIC Integrada |

---

## Presentaciones por línea

Cada línea cuenta con su presentación ejecutiva en PowerPoint (identidad de marca Yana, ~15–18 diapositivas, 3 por entregable):

| Línea | Presentación |
|---|---|
| CE02 Software | [Software/presentacion.pptx](Software/presentacion.pptx) |
| CE03 Infraestructura | [Infraestructura/presentacion.pptx](Infraestructura/presentacion.pptx) |
| CE01 Gestión | [Gestion/presentacion.pptx](Gestion/presentacion.pptx) |

---

!!! note "Sobre este sitio"
    Construido con [MkDocs](https://www.mkdocs.org/) y [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/). Los diagramas usan Mermaid. Las rúbricas oficiales de cada entregable provienen del documento *Proyecto Evaluación de fin de carrera 2026* de la UPeU.
