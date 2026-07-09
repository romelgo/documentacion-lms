# CE022 - Entregable 2: Plataforma de Datos del Sistema

## 1. Descripción

Este entregable documenta la plataforma de datos que sostiene a **Yana**: el modelo relacional implementado en PostgreSQL (Supabase), su diccionario de datos, los scripts DDL de las migraciones, la lógica programada en base de datos (funciones, triggers y políticas RLS) y la estrategia de seguridad, respaldo y administración. La base de datos en producción contiene **33 tablas** en el esquema `public`, todas con Row Level Security habilitado.

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE02: Ingeniería de Software
* **Entregable:** Entregable 2: Plataforma de Datos del Sistema
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-I
* **Fecha:** Julio 2026

### Resumen Ejecutivo

Los datos son el activo central de Yana: sostienen la operación académica (matrículas, cursos, sesiones, asistencia, notas), la economía de la academia (pensiones, tarifas, gastos, morosidad), la capa de IA (cuadernos, fuentes, artefactos generados, consumo de tokens) y la gamificación (XP, rutas, insignias).

El modelo se implementó en PostgreSQL gestionado por Supabase, con integridad referencial completa (claves foráneas hacia `profiles` y `auth.users`), restricciones `CHECK` que codifican las reglas de negocio (estados de matrícula, pensión y asistencia; tipos de fuente IA) y **RLS activo en el 100 % de las tablas**, de modo que la autorización vive en el dato y no depende solo de la aplicación. Las migraciones se versionan como scripts SQL en el repositorio y se aplican vía el MCP de Supabase.

### Sección 1: Modelo de Datos

#### 1.1 Dominios del modelo

| Dominio | Tablas |
|---|---|
| Identidad y roles | `profiles` (rol enum: alumno/docente/padre/admin/owner), `relacion_padre_alumno` |
| Configuración académica | `periodos`, `niveles`, `grados`, `cursos_academicos`, `vacantes_nivel` |
| Matrícula | `matriculas`, `inscripciones` |
| Contenido del curso | `unidades_curso`, `sesiones_curso`, `material_sesion_pasos`, `recursos_sesion`, `plantillas_silabo` |
| Evaluación y seguimiento | `tareas_sesion`, `entregas_tarea`, `evaluaciones_sesion`, `progreso_sesiones`, `asistencias`, `alertas_rendimiento` |
| Centro de estudio IA | `ai_notebooks`, `ai_notebook_sources`, `ai_notebook_cards`, `ai_token_usage` |
| Gamificación | `badges`, `learning_paths`, `path_nodes`, `challenges` |
| Finanzas | `tarifas_pension`, `pagos_pension`, `gastos_academia` |
| Comunicación | `comunicados`, `docente_calendar_events` |

#### 1.2 Diagrama entidad-relación — núcleo académico

```mermaid
erDiagram
  PROFILES ||--o{ MATRICULAS : "alumno"
  PROFILES ||--o{ CURSOS_ACADEMICOS : "docente"
  PROFILES ||--o{ RELACION_PADRE_ALUMNO : "padre / alumno"
  PERIODOS ||--o{ MATRICULAS : ""
  PERIODOS ||--o{ CURSOS_ACADEMICOS : ""
  NIVELES ||--o{ GRADOS : ""
  NIVELES ||--o{ CURSOS_ACADEMICOS : ""
  GRADOS ||--o{ MATRICULAS : ""
  MATRICULAS ||--o{ INSCRIPCIONES : ""
  CURSOS_ACADEMICOS ||--o{ INSCRIPCIONES : ""
  CURSOS_ACADEMICOS ||--o{ UNIDADES_CURSO : ""
  UNIDADES_CURSO ||--o{ SESIONES_CURSO : ""
  SESIONES_CURSO ||--o{ MATERIAL_SESION_PASOS : ""
  SESIONES_CURSO ||--o{ RECURSOS_SESION : ""
  SESIONES_CURSO ||--o{ TAREAS_SESION : ""
  SESIONES_CURSO ||--o{ EVALUACIONES_SESION : ""
  INSCRIPCIONES ||--o{ PROGRESO_SESIONES : ""
  INSCRIPCIONES ||--o{ ASISTENCIAS : ""
  INSCRIPCIONES ||--o{ ENTREGAS_TAREA : ""
  TAREAS_SESION ||--o{ ENTREGAS_TAREA : ""

  MATRICULAS {
    uuid id PK
    uuid alumno_id FK
    text estado "pendiente|activa|retirada|completada"
  }
  INSCRIPCIONES {
    uuid id PK
    text estado "inscrito|aprobado|desaprobado|retirado"
    numeric nota_final
  }
  ASISTENCIAS {
    uuid id PK
    date fecha
    text estado "presente|tardanza|falta|justificada"
  }
```

#### 1.3 Diagrama entidad-relación — finanzas e IA

```mermaid
erDiagram
  PROFILES ||--o{ PAGOS_PENSION : "alumno"
  PERIODOS ||--o{ PAGOS_PENSION : ""
  PERIODOS ||--o{ TARIFAS_PENSION : ""
  NIVELES ||--o{ TARIFAS_PENSION : ""
  PERIODOS ||--o{ GASTOS_ACADEMIA : ""
  PROFILES ||--o{ AI_TOKEN_USAGE : "usuario"
  AI_NOTEBOOKS ||--o{ AI_NOTEBOOK_SOURCES : ""
  AI_NOTEBOOKS ||--o{ AI_NOTEBOOK_CARDS : ""
  LEARNING_PATHS ||--o{ PATH_NODES : ""
  PATH_NODES ||--o{ CHALLENGES : ""

  PAGOS_PENSION {
    uuid id PK
    text concepto
    numeric monto
    date fecha_vencimiento
    text estado "pendiente|pagado|vencido|anulado"
  }
  TARIFAS_PENSION {
    numeric monto "CHECK mayor a 0"
    int dia_vencimiento "CHECK 1..28"
  }
  AI_TOKEN_USAGE {
    text modelo
    text funcion
    int tokens_entrada
    int tokens_salida
    numeric costo_usd
  }
  AI_NOTEBOOK_SOURCES {
    text type "file|text|web|youtube"
    text status "uploading|ready|error"
    text gemini_file_uri
  }
```

#### 1.4 Diccionario de datos (tablas núcleo — extracto)

**`profiles`** — extiende `auth.users` con el perfil de la plataforma.

| Columna | Tipo | Restricción | Descripción |
|---|---|---|---|
| id | uuid | PK, FK → auth.users | Identidad Supabase Auth |
| role | user_role | enum, default 'alumno' | alumno · docente · padre · admin · owner |
| full_name, dni, birth_date, phone | text/date | | Datos personales (DNI documentado) |
| username | text | UNIQUE | Alias generado `nombre.apellido` |
| xp, coins, streak_days, level | int/text | defaults 0 / 'Novato' | Capa de gamificación |
| is_active | bool | default true | Baja lógica |

**`pagos_pension`** — cuota de pensión de un alumno.

| Columna | Tipo | Restricción | Descripción |
|---|---|---|---|
| alumno_id / periodo_id | uuid | FK profiles / periodos | A quién y en qué período |
| concepto, mes | text, date | | Ej. "Pensión Marzo 2026" |
| monto | numeric | | Importe de la cuota |
| estado | text | CHECK pendiente/pagado/vencido/anulado | Ciclo de vida de la cuota |
| metodo_pago, referencia_pago, comprobante_url | text | nullable | Evidencia del pago |

**`ai_token_usage`** — control de costos de IA (RF-O04).

| Columna | Tipo | Descripción |
|---|---|---|
| fecha, modelo, funcion | date, text, text | Qué función de IA consumió (chat, sílabo, quiz…) |
| tokens_entrada / tokens_salida | int | Medición por llamada |
| costo_usd | numeric | Costo calculado |
| usuario_id | uuid FK | Atribución por usuario |

> El diccionario completo de las 33 tablas puede regenerarse desde la base con `supabase gen types` o consultando `information_schema`; este documento prioriza las tablas núcleo de cada dominio.

### Sección 2: Implementación de Base de Datos

- **Motor:** PostgreSQL 15+ gestionado por Supabase (proyecto cloud).
- **Migraciones versionadas** en el repositorio y aplicadas vía MCP `apply_migration`:
    - `supabase_migration_asistencias.sql` — tabla `asistencias` con CHECK de estados, unicidad por inscripción/fecha y políticas RLS para docente/alumno/padre.
    - `supabase_migration_pensiones.sql` — `tarifas_pension`, `pagos_pension`, `gastos_academia`, `vacantes_nivel` con sus CHECK y RLS.
- **Integridad referencial:** todas las relaciones usan claves foráneas explícitas (ver diagramas ER); las tablas de IA referencian `auth.users` directamente para heredar el ciclo de vida de la cuenta.
- **Reglas de negocio en el esquema:** `CHECK` de estados (matrículas, inscripciones, pensiones, asistencias, fuentes IA), `CHECK` de rangos (`dia_vencimiento BETWEEN 1 AND 28`, `monto > 0`, `vacantes_totales > 0`) y `UNIQUE` (username, nombre de nivel).

Ejemplo representativo del DDL (extracto de `supabase_migration_pensiones.sql`):

```sql
create table if not exists public.pagos_pension (
  id uuid primary key default gen_random_uuid(),
  alumno_id uuid not null references public.profiles(id),
  periodo_id uuid not null references public.periodos(id),
  concepto text not null,
  monto numeric not null,
  fecha_vencimiento date,
  estado text not null default 'pendiente'
    check (estado in ('pendiente','pagado','vencido','anulado')),
  fecha_pago timestamptz,
  metodo_pago text,
  referencia_pago text,
  comprobante_url text,
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);
alter table public.pagos_pension enable row level security;
```

### Sección 3: Consultas y Programación en Base de Datos

Consultas representativas del negocio:

**Reporte de morosidad (Dueño):**

```sql
select p.full_name,
       count(*)                  as cuotas_vencidas,
       sum(pp.monto)             as deuda_total,
       min(pp.fecha_vencimiento) as deuda_mas_antigua
from public.pagos_pension pp
join public.profiles p on p.id = pp.alumno_id
where pp.estado = 'vencido'
group by p.id, p.full_name
order by deuda_total desc;
```

**Ingresos vs. gastos del período (Dashboard financiero):**

```sql
select
  (select coalesce(sum(monto),0) from public.pagos_pension
    where estado = 'pagado' and periodo_id = :periodo)  as ingresos,
  (select coalesce(sum(monto),0) from public.gastos_academia
    where periodo_id = :periodo)                        as gastos;
```

**Porcentaje de asistencia por alumno y curso (Panel del padre):**

```sql
select i.id as inscripcion,
       round(100.0 * count(*) filter (where a.estado = 'presente')
             / nullif(count(*),0), 1) as pct_asistencia
from public.asistencias a
join public.inscripciones i on i.id = a.inscripcion_id
group by i.id;
```

**Lógica en base de datos:**

- Trigger `on_auth_user_created` → función `handle_new_user()` que crea el registro en `profiles` al registrarse un usuario en Supabase Auth (patrón estándar Supabase).
- Triggers `set_updated_at` sobre las tablas transaccionales (`matriculas`, `pagos_pension`, `asistencias`, …).
- Las **políticas RLS** son la principal lógica programada: cada tabla define quién lee/escribe según `auth.uid()` y el rol en `profiles` (ver Sección 4).

> 📎 Pendiente: capturas de planes de ejecución (`explain analyze`) de las consultas de morosidad y asistencia, e índices agregados si el volumen lo requiere.

### Sección 4: Seguridad y Administración

**Modelo de autorización por capas:**

1. **Supabase Auth** emite el JWT; el middleware de Next.js protege las rutas por rol.
2. **RLS en el 100 % de las tablas** — patrones aplicados:

| Patrón | Ejemplo |
|---|---|
| El dueño del dato lo ve | `ai_notebooks`: `user_id = auth.uid()` |
| El alumno ve lo suyo | `asistencias` vía su `inscripcion → matricula → alumno_id` |
| El padre ve a sus hijos | join contra `relacion_padre_alumno` con `activo = true` |
| El docente gestiona su curso | `cursos_academicos.docente_id = auth.uid()` en cascada a sesiones/asistencias |
| Solo owner/admin | tablas financieras (`gastos_academia`, `tarifas_pension`) y configuración académica |

3. **Clave `service_role` solo en el servidor** (`SUPABASE_SERVICE_ROLE_KEY` en `.env.local`, nunca expuesta al cliente); el cliente usa la clave `anon` sujeta a RLS.

**Respaldo y recuperación:**

- Backups automáticos diarios de Supabase (retención según plan) + exportes lógicos (`pg_dump`) antes de cada migración mayor.
- Los scripts de migración en el repositorio permiten reconstruir el esquema desde cero (infraestructura como código de datos).

**Monitoreo y auditoría:**

- Logs y Advisors de Supabase (seguridad y rendimiento) revisados en cada iteración.
- `ai_token_usage` audita el consumo de IA; el módulo Admin contempla `audit-logs` para trazabilidad de movimientos.

### Anexos

- Scripts completos: `supabase_migration_asistencias.sql`, `supabase_migration_pensiones.sql` (raíz del repositorio).
- Esquema vivo consultable vía MCP de Supabase (`list_tables`) o Supabase Studio.

> 📎 Pendiente: capturas de Supabase Studio (tablas, políticas RLS, backups) y resultado de `get_advisors` sin hallazgos críticos.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia en este documento |
|---|---|
| Modelado de datos | Sección 1 (dominios, ER, diccionario) |
| Integridad y consistencia de datos | Sección 2 (FK, CHECK, UNIQUE, triggers updated_at) |
| Implementación y consultas SQL | Sección 2 (DDL) y Sección 3 (consultas de negocio) |
| Programación de base de datos | Sección 3 (triggers, funciones, RLS como lógica) |
| Seguridad y administración | Sección 4 (RLS por rol, claves, backups, monitoreo) |
| Rendimiento y optimización | Sección 3 (planes de ejecución — anexo pendiente) |
