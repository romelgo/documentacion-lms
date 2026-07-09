# CE023 - Entregable 3: Sistema de Software Funcional Integrado

## 1. Descripción

Este entregable presenta **Yana como sistema funcional completo**: una aplicación web full-stack (Next.js 16 + React 19 + TypeScript) integrada con base de datos PostgreSQL (Supabase), autenticación multi-rol y servicios de IA (Google Gemini). Se documenta la arquitectura e integración entre capas, los flujos funcionales por módulo, la estructura del repositorio, los patrones y buenas prácticas aplicados, y el procedimiento de instalación y despliegue.

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE02: Ingeniería de Software
* **Entregable:** Entregable 3: Sistema de Software Funcional Integrado
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-II
* **Fecha:** Julio 2026
* **Repositorio:** `lms-seruna` (monorepo Next.js)

### Resumen Ejecutivo

Yana resuelve la fricción administrativa y la falta de visibilidad de la Academia SERUNA con una única aplicación web que atiende a cinco roles. El sistema está **implementado y operativo**: los alumnos estudian con IA sobre sus materiales y avanzan por rutas gamificadas; los docentes planifican clases con el copiloto, registran asistencia y notas; los padres consultan rendimiento y pensiones; el dueño controla finanzas, morosidad y costos de IA; y el administrador configura períodos, niveles, grados, cursos y usuarios.

La aplicación se construyó como un monolito modular sobre el App Router de Next.js: cada rol vive en su *route group* con layout y navegación propios, las mutaciones se realizan con Server Actions tipadas, la lectura de datos ocurre en React Server Components directamente contra Supabase (sujeta a RLS) y las funciones de IA se exponen como API Routes que orquestan la File API y la generación de contenido de Gemini.

### Sección 1: Arquitectura e Integración

#### 1.1 Capas del sistema

| Capa | Tecnología | Responsabilidad |
|---|---|---|
| Presentación | React 19 (RSC + islas `"use client"`), Tailwind CSS v4, sistema de diseño Antigravity | UI por rol, en español, marca Yana |
| Enrutamiento y control de acceso | App Router + middleware de Next.js | Route groups por rol; sesión Supabase SSR |
| Lógica de servidor | Server Actions (`app/actions/`) y API Routes (`app/api/`) | Mutaciones tipadas, orquestación de IA |
| Servicios | `lib/supabase` (clientes server/browser), `lib/gemini` (cliente + medición de uso), `lib/notebooklm`, `lib/owner` | Integración con servicios gestionados |
| Datos | Supabase PostgreSQL + RLS, Auth, Storage | Persistencia, autorización a nivel de fila, archivos |

#### 1.2 Integración entre componentes

```mermaid
flowchart TB
  subgraph App["app/ (App Router)"]
    AU["(auth)/login"]
    AL["(alumno)/* dashboard · ai-study · learning-paths · exams · library · achievements · cursos"]
    DO["(docente)/* dashboard · class-planning · cursos · students · calendar"]
    PA["(padre)/* dashboard · rendimiento · pagos · comunicaciones · alertas"]
    OW["(owner)/* financials · morosidad · pensiones · ai-costs · kpis · growth"]
    AD["(admin)/* dashboard · academic-config · users · audit-logs · settings"]
    ACT["actions/ auth · course · asistencia · pensiones · gamification"]
    API["api/ ai-study/* · owner/* · auth/signout"]
  end
  LIB["lib/ supabase · gemini · notebooklm · owner · utils"]
  SB[(Supabase)]
  GM[Gemini]

  AL & DO & PA & OW & AD --> ACT
  AL & OW --> API
  ACT --> LIB
  API --> LIB
  LIB --> SB
  LIB --> GM
```

- **Integración con base de datos:** `lib/supabase/server.ts` crea el cliente SSR con cookies (`@supabase/ssr`); los RSC leen datos directamente y las Server Actions escriben, siempre bajo RLS.
- **Integración con IA:** `lib/gemini/client.ts` centraliza el acceso a Gemini; `lib/gemini/usage.ts` registra tokens y costo en `ai_token_usage` en cada llamada (integración con el dashboard del dueño vía `/api/owner/ai-costs`).
- **Integración con servicios externos:** carga de fuentes a la File API de Gemini, sugerencias y búsqueda web del centro de estudio (`/api/ai-study/*`).

### Sección 2: Funcionalidad del Sistema

Flujos principales implementados y verificables:

| # | Flujo | Módulo | Evidencia |
|---|---|---|---|
| F1 | Login por rol y redirección a su dashboard | Auth | `/login` → middleware → route group del rol |
| F2 | Crear cuaderno IA, subir fuente, chatear y generar artefactos (resumen, quiz, flashcards) | Alumno | `/alumno/ai-study` + `api/ai-study/notebooks` |
| F3 | Recorrer ruta de aprendizaje, superar retos y ganar XP/monedas | Alumno | `/alumno/learning-paths`, `actions/gamification.ts` |
| F4 | Generar sesión de clase con IA (5 pasos) y publicar material | Docente | `/docente/class-planning`, `material_sesion_pasos` |
| F5 | Registrar asistencia y notas por curso | Docente | `/docente/students`, `actions/asistencia.ts` |
| F6 | Consultar rendimiento y estado de cuenta de pensiones de los hijos | Padre | `/padre/rendimiento`, `/padre/pagos` |
| F7 | Generar cronograma de pensiones, registrar pagos y ver morosidad | Dueño | `/owner/pensiones`, `/owner/morosidad`, `actions/pensiones.ts` |
| F8 | Monitorear costos de IA por función y usuario | Dueño | `/owner/ai-costs`, `api/owner/track-usage` |
| F9 | Configurar estructura académica y usuarios | Admin | `/admin/academic-config`, `/admin/users` |

**Gestión de usuarios, permisos y roles:** cinco roles con navegación, layout y permisos distintos; el middleware valida la sesión y el rol, y RLS garantiza el acceso a datos incluso si la capa web fallara.

> 📎 Pendiente: capturas de cada flujo (F1–F9) para la carpeta de evidencias.

### Sección 3: Código y Diseño Técnico

#### 3.1 Estructura del repositorio

```
lms-seruna/
├── app/                    # App Router
│   ├── (auth)/ (alumno)/ (docente)/ (padre)/ (owner)/ (admin)/
│   ├── actions/            # Server Actions (auth, course, asistencia, pensiones, gamification)
│   └── api/                # ai-study/*, owner/*, auth/signout
├── components/             # ui/ · alumno/ · docente/ · padre/ · owner/ · admin/ · course/ · academic-config/
├── lib/                    # supabase/ · gemini/ · notebooklm/ · owner/ · utils/
├── antigravity/            # Sistema de diseño (fuente de verdad visual)
├── supabase_migration_*.sql
└── perfilEgreso/           # Esta documentación (MkDocs)
```

#### 3.2 Patrones y buenas prácticas aplicadas

| Práctica | Aplicación en Yana |
|---|---|
| Server Components por defecto | Páginas y listados se renderizan en el servidor; `"use client"` solo en componentes interactivos (formularios, chat, tabs) |
| Separación lectura/escritura | Lectura en RSC; escritura en Server Actions con `revalidatePath` |
| Módulos por dominio | Componentes agrupados por rol (`components/owner/`, `components/docente/`, …) espejo de los route groups |
| Clases condicionales | Utilidad `cn()` (clsx + tailwind-merge) en `lib/utils` |
| Tipado estricto | TypeScript 5 en todo el proyecto; contratos de datos derivados del esquema |
| Sistema de diseño único | Ningún componente inventa patrones visuales: Antigravity + tokens de marca (indigo, ámbar solo gamificación) |
| Manejo de errores y validación | Validación en Server Actions antes de mutar; estados de error/carga en las islas cliente; CHECK y RLS como última línea |
| Medición de IA | Toda llamada a Gemini pasa por `lib/gemini/usage.ts` y queda registrada con costo |

### Sección 4: Despliegue o Instalación

**Requisitos:** Node.js 20+, cuenta Supabase, clave de API de Gemini.

```bash
# 1. Clonar e instalar
git clone <repo> && cd lms-seruna
npm install

# 2. Configurar entorno (.env.local)
NEXT_PUBLIC_SUPABASE_URL=<url>
NEXT_PUBLIC_SUPABASE_ANON_KEY=<key>
SUPABASE_SERVICE_ROLE_KEY=<key>
GEMINI_API_KEY=<key>
GEMINI_MODEL=gemini-3.1-flash-lite

# 3. Aplicar migraciones (Supabase MCP / SQL editor)
#    supabase_migration_asistencias.sql · supabase_migration_pensiones.sql

# 4. Desarrollo / Producción
npm run dev      # http://localhost:3000
npm run build && npm run start
```

**Despliegue en producción (AWS):** instancia EC2 con Nginx como reverse proxy TLS hacia `next start` gestionado por systemd/PM2. El procedimiento completo, la topología de red y los controles de seguridad se documentan en la línea [CE03 Infraestructura](../Infraestructura/entregable3-imp.md).

### Anexos

- Repositorio fuente: `lms-seruna` (estructura en Sección 3).
- Manual técnico breve: pasos de instalación (Sección 4) + variables de entorno.
- Diagramas de arquitectura: Sección 1 y [Entregable 1](entregable1.md).

> 📎 Pendiente: URL pública del despliegue en EC2, capturas de funcionamiento por módulo y video de demo.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia en este documento |
|---|---|
| Arquitectura e integración del sistema | Sección 1 (capas, diagrama de integración, Supabase/Gemini) |
| Funcionalidad del sistema | Sección 2 (flujos F1–F9 implementados) |
| Integración entre capas y servicios | Sección 1.2 (RSC ↔ Actions ↔ lib ↔ servicios gestionados) |
| Calidad del código | Sección 3.2 (patrones, tipado estricto, sistema de diseño) |
| Desempeño y comportamiento | RSC + streaming (RNF-03), medición de IA; pruebas en [Entregable 4](entregable4.md) |
| Escalabilidad y diseño técnico | Monolito modular por route groups, modelo multi-período/nivel (SaaS-ready) |
