# CE0141-CE0145 - Entregable 5: Propuesta de Solución TIC Integrada

## 1. Descripción

Este entregable presenta el diseño conceptual y técnico de **Yana como solución TIC integrada al ecosistema de sistemas de información** de la Academia SERUNA: el mapa del ecosistema (CE0141), la arquitectura conceptual de la solución (CE0142), el modelo de integración y flujos de información (CE0143), el plan de implementación y gestión del sistema (CE0144) y los indicadores de uso, valor y mejora (CE0145), incluyendo seguridad, gobernanza, escalabilidad y sostenibilidad.

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE01: Gestión de Tecnologías de Información
* **Entregable:** Entregable 5: Propuesta de Solución TIC Integrada al Ecosistema de Sistemas de Información
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-II
* **Fecha:** Noviembre 2026

### Resumen Ejecutivo

En el AS-IS, el "ecosistema de sistemas" de la academia eran islas: Excel de administración, cuadernos docentes, WhatsApp. Yana no es un sistema más en esa colección: **es el ecosistema integrador** — una única plataforma donde la información académica, financiera y de comunicación fluye entre los cinco roles, con una sola fuente de verdad (PostgreSQL con RLS) y servicios especializados integrados (Gemini para IA, Storage para archivos, AWS para operación).

La propuesta define la arquitectura conceptual por capas, los flujos de información entre módulos y hacia servicios externos, la gobernanza de datos (roles, RLS, Ley 29733), y la senda de escalabilidad hacia el modelo SaaS multi-institucional previsto en la marca ("la institución conserva su marca; Yana es la tecnología que la potencia"). El plan de implementación conecta con el despliegue real ya documentado en las líneas de Software e Infraestructura, y los indicadores de uso y valor cierran el ciclo de mejora continua.

### Sección 1: Ecosistema de Sistemas de Información (CE0141)

#### 1.1 Mapa del ecosistema (TO-BE)

![Mapa del ecosistema TO-BE](../img/mapa-del-ecosistema-to-be.png)

```mermaid
flowchart TB
  subgraph ECO["Ecosistema de SI — Academia SERUNA"]
    subgraph YANA["Yana (sistema integrador)"]
      MA[Módulo Alumno]
      MD[Módulo Docente]
      MP[Módulo Padre]
      MO[Módulo Dueño]
      MM[Módulo Admin]
    end
    BD[(Fuente única de verdad<br/>Supabase PostgreSQL + RLS)]
    MA & MD & MP & MO & MM --> BD
  end

  GM[Google Gemini<br/>IA RAG] <--> YANA
  ST[(Supabase Storage<br/>materiales · comprobantes)] <--> YANA
  AUTH[Supabase Auth<br/>identidad] --> YANA
  BAN[Bancos / billeteras<br/>Yape · transferencia] -. referencia y comprobante .-> MP
  CAL[Calendario académico] --> MM
  FUT[Futuro: pasarela de pagos<br/>SIAGIE/reportes oficiales · ERP contable] -.API.-> YANA
```

#### 1.2 Inventario del ecosistema

| Sistema | Rol en el ecosistema | Estado |
|---|---|---|
| Yana (5 módulos) | Núcleo operativo: académico, financiero, comunicación | En producción |
| Supabase (BD/Auth/Storage) | Persistencia, identidad y archivos del ecosistema | En producción |
| Google Gemini | Servicio cognitivo (RAG, generación pedagógica) | En producción |
| Pagos externos (Yape/banco) | Origen del dinero; Yana registra referencia y comprobante | Integración manual |
| Pasarela de pagos (Culqi/Niubiz) | Cobro en línea dentro de la PWA | Roadmap 2027 |
| Contabilidad / reportes oficiales | Consumo de exportes de Yana | Roadmap |

### Sección 2: Arquitectura Conceptual de la Solución (CE0142)

```mermaid
flowchart TB
  subgraph CAP1["Capa de experiencia"]
    W[Web responsive / PWA — 5 experiencias por rol<br/>marca Yana · sistema Antigravity]
  end
  subgraph CAP2["Capa de aplicación (Next.js 16 en AWS EC2)"]
    RSC[Lectura: Server Components]
    ACT[Escritura: Server Actions]
    APIR[Servicios: API Routes de IA y reportes]
    MID[Transversal: middleware de autorización por rol]
  end
  subgraph CAP3["Capa de datos y servicios"]
    PG[(PostgreSQL + RLS<br/>33 tablas · 9 dominios)]
    STO[(Storage)]
    AU[Auth]
    IA[Gemini]
  end
  CAP1 --> CAP2 --> CAP3
```

**Componentes principales:** los 9 dominios de datos ([Software E2](../Software/entregable2.md)) + los 5 módulos funcionales + 3 servicios transversales (identidad, IA, archivos). **Integraciones:** internas por la fuente única de verdad; externas por API TLS (Gemini) y por registro documentado (pagos).

### Sección 3: Modelo de Integración y Flujos de Información (CE0143)

**Flujo 1 — El dato académico se vuelve información para la familia:** el docente registra asistencia/nota (una vez) → el padre la ve en su panel → si hay patrón negativo, `alertas_rendimiento` notifica → la dirección ve el agregado en KPIs. *Un registro, cuatro consumidores.*

**Flujo 2 — El dinero se vuelve visibilidad financiera:** cronograma de cuotas por tarifas → el padre consulta su estado → el pago se registra con evidencia → morosidad y flujo de caja en tiempo real para el dueño.

**Flujo 3 — El material educativo se vuelve conocimiento activo:** el docente sube el material → Gemini lo indexa (File API) → el alumno chatea/genera quizzes → el consumo queda medido (`ai_token_usage`) → el dueño controla el costo.

**Interoperabilidad:** interna garantizada por esquema único con claves foráneas; externa por estándares (HTTPS/JSON, OAuth-JWT de Supabase); los datos son exportables (SQL/CSV) evitando lock-in del ecosistema.

### Sección 4: Seguridad y Gobernanza

| Ámbito | Diseño |
|---|---|
| Gestión de accesos | 5 roles con navegación propia; middleware + RLS al 100 % de tablas (autorización llega a la fila) |
| Protección de datos | Minimización, cifrado en tránsito/reposo, datos de menores nunca en el cliente sin autorización de rol; detalles en [CE0321](../Infraestructura/entregable2.md)/[CE0322](../Infraestructura/entregable2-imp.md) |
| Cumplimiento normativo | Ley N.° 29733 (consentimiento en matrícula, derechos ARCO); Código ACM |
| Gobernanza del dato | Dueños por dominio: académico (coordinación), financiero (dirección), personal (administración); cambios de esquema solo por migraciones versionadas |
| Continuidad | SLA 99.5 %, backups en dos planos, runbooks ([CE0332-0333](../Infraestructura/entregable3-imp.md)) |

### Sección 5: Escalabilidad y Sostenibilidad

**Capacidad de crecimiento (técnica):** el modelo de datos ya es paramétrico (período/nivel/grado); senda: escala vertical → multi-AZ con balanceador → multi-tenant SaaS ([CE0331](../Infraestructura/entregable3.md), Sección 3).

**Sostenibilidad económica:**

| Escenario | Costo operativo | Sustento |
|---|---|---|
| Academia SERUNA (actual) | ~60–75 USD/mes | Cubierto por el beneficio de morosidad recuperada (Business Case) |
| SaaS 3–5 academias | ~150–250 USD/mes | Licencia por academia (~100 USD/mes c/u) → margen positivo |

**Evolución tecnológica:** stack moderno con comunidad activa (Next.js, Supabase, Gemini); el cliente de IA está centralizado (`lib/gemini`) para poder cambiar de proveedor; deuda técnica gestionada ([Software E4](../Software/entregable4.md)).

### Sección 6: Plan de Implementación y Gestión (CE0144)

| Fase | Contenido | Estado / referencia |
|---|---|---|
| 1. Construcción | Desarrollo por fases del cronograma | Ejecutado ([Gestión E3](entregable3.md)) |
| 2. Despliegue | AWS EC2 + seguridad + SLA | Ejecutado (línea CE03) |
| 3. Migración de datos | Carga inicial: usuarios, matrículas, tarifas desde los Excel de la academia | Piloto |
| 4. Capacitación | Talleres por rol (docentes, administración, padres — video corto) | Piloto |
| 5. Piloto controlado | 1 nivel (secundaria) durante 1 mes con soporte directo | Piloto |
| 6. Despliegue total | 3 niveles + medición de indicadores | 2027-I |
| 7. Operación y mejora | Runbooks, monitoreo, backlog de evolución | Continuo |

**Gestión del sistema:** administrador de plataforma (rol técnico) + dueños de dominio (gobernanza) + revisión mensual de indicadores con la dirección.

### Sección 7: Indicadores de Uso, Valor y Mejora (CE0145)

| Tipo | Indicador | Meta | Fuente |
|---|---|---|---|
| Uso | Padres activos/mes | ≥ 70 % | Supabase Auth |
| Uso | Docentes que generan sesiones con IA | ≥ 80 % semanal | `material_sesion_pasos` |
| Uso | Alumnos con actividad semanal (chat IA o rutas) | ≥ 60 % | `ai_notebooks`, `progreso_sesiones` |
| Valor | Tiempo de preparación de sesión | ≤ 30 min | Encuesta docente ([E4](entregable4.md)) |
| Valor | Morosidad crónica | < 10 % | `pagos_pension` |
| Valor | Retención de matrícula interanual | ≥ 95 % | `matriculas` |
| Costo | Gasto IA por alumno activo | ≤ 0.10 USD/mes | `ai_token_usage` |
| Mejora | Hallazgos de seguridad críticos abiertos | 0 | Advisors/auditoría |
| Mejora | Satisfacción de padres y docentes (NPS) | > 40 | Encuesta semestral |

Estos indicadores se revisan mensualmente con la dirección y alimentan el backlog de evolución — cerrando el ciclo estrategia → proyecto → proceso → sistema → valor que articula los cinco entregables de esta línea.

### Anexos

> 📎 Pendiente: acta de aceptación de la propuesta por la dirección; primer reporte mensual de indicadores del piloto.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Diseño de arquitectura | Sección 2 (arquitectura conceptual por capas alineada al ecosistema) |
| Integración con sistemas existentes | Secciones 1 y 3 (mapa del ecosistema, flujos, interoperabilidad y seguridad) |
| Sustento técnico y escalabilidad | Secciones 4–5 (gobernanza, Ley 29733, senda de crecimiento, sostenibilidad económica) |
