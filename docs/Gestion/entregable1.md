# CE0111-CE0115 - Entregable 1: Diagnóstico Organizacional y Alineamiento Estratégico

## 1. Descripción

Este entregable diagnostica la situación de la **Academia SERUNA** antes de Yana: su contexto organizacional y competitivo, el análisis estratégico (FODA, factores críticos de éxito), el diagnóstico de madurez digital/TI y la definición estructurada del problema con sus causas raíz. Sobre esa base se evidencia el alineamiento estratégico del proyecto Yana (CE0112), se anticipa el caso de negocio (CE0113, desarrollado en el [Entregable 2](entregable2.md)), se traza el roadmap de tecnología (CE0114) y se construye la matriz de riesgos estratégicos (CE0115).

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE01: Gestión de Tecnologías de Información
* **Entregable:** Entregable 1: Diagnóstico Organizacional y Alineamiento Estratégico
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-I
* **Fecha:** Mayo 2026

### Resumen Ejecutivo

La Academia SERUNA es una institución educativa privada peruana (~200 alumnos en primaria, secundaria y preparación pre-universitaria, ~15 docentes) que compite en un mercado donde las grandes academias ya ofrecen plataformas digitales. Su operación es esencialmente manual: registros en cuadernos y Excel, comunicación por WhatsApp, cobranza de pensiones sin seguimiento sistemático.

El diagnóstico identifica tres brechas estratégicas: (1) los docentes dedican una parte sustancial de su jornada a tareas administrativas repetibles, en detrimento de la calidad pedagógica que diferencia a la academia; (2) las familias no tienen visibilidad del rendimiento ni de sus pagos, debilitando la retención; y (3) la dirección decide sin datos (morosidad, deserción, rentabilidad). El proyecto Yana se alinea directamente con los tres objetivos estratégicos de la academia — calidad educativa diferenciada, retención de familias y sostenibilidad financiera — y el roadmap propone una adopción en dos semestres con riesgos estratégicos identificados y tratados.

### Sección 1: Contexto Organizacional (CE0111)

#### 1.1 Sector y entorno competitivo

- **Sector:** educación básica y preparación preuniversitaria privada en Perú; alta sensibilidad al precio y a los resultados de ingreso a universidades.
- **Competencia:** academias grandes con plataformas propias y economías de escala; colegios con LMS comerciales; el diferencial de SERUNA es la atención cercana y los docentes.
- **Cliente:** familias de clase media; el decisor de pago es el padre/apoderado, el usuario intensivo es el alumno.

#### 1.2 Estructura organizacional

![estructura-organizacional](../img/estructura-organizacional.png)

```mermaid
flowchart TD
  D[Dirección / Dueño] --> CA[Coordinación Académica]
  D --> AD[Administración<br/>matrículas · pensiones]
  CA --> DOC[Docentes ~15]
  DOC --> AL[Alumnos ~200<br/>primaria · secundaria · pre-U]
  AD --> PF[Padres de familia]
```

#### 1.3 Cadena de valor (actividades primarias)

Captación/matrícula → Programación académica → Enseñanza y evaluación → Comunicación a familias → Cobranza de pensiones → Resultados (ingreso a universidades / logro escolar). Las actividades de apoyo (administración, TI, infraestructura) hoy son manuales y no diferenciadoras.

#### 1.4 Mapa de stakeholders

| Stakeholder | Interés | Poder | Estrategia |
|---|---|---|---|
| Dueño/Dirección | Rentabilidad, crecimiento, reputación | Alto | Sponsor del proyecto — gestionar de cerca |
| Docentes | Menos carga administrativa, herramientas útiles | Medio | Involucrar como co-diseñadores (adopción) |
| Padres/apoderados | Visibilidad, comunicación, facilidad de pago | Medio | Comunicar beneficios, PWA simple |
| Alumnos | Aprender, aprobar, experiencia atractiva | Bajo (influencia alta) | Gamificación y estudio con IA |
| Administración | Menos trabajo repetitivo de cobranza | Medio | Capacitar primero |

### Sección 2: Análisis Estratégico (CE0112)

#### 2.1 Misión, visión y objetivos estratégicos

- **Misión:** formar estudiantes con base académica sólida y acompañamiento cercano.
- **Visión:** ser la academia referente de su zona por resultados de ingreso y calidad de servicio a las familias.
- **Objetivos estratégicos:** OE1 — elevar la calidad y consistencia pedagógica; OE2 — retener y crecer la matrícula (200 → 260 alumnos en 2 años); OE3 — asegurar sostenibilidad financiera (morosidad < 10 %).

#### 2.2 FODA

| | Positivo | Negativo |
|---|---|---|
| **Interno** | **F:** docentes comprometidos; cercanía con familias; dirección dispuesta a innovar; costos operativos bajos | **D:** procesos 100 % manuales; sin datos para decidir; carga administrativa docente alta; dependencia de personas clave |
| **Externo** | **O:** diferenciación tecnológica accesible (cloud/IA de bajo costo); expectativa creciente de padres por información digital; posibilidad de licenciar Yana a otras academias (SaaS) | **A:** academias grandes con plataformas maduras; sensibilidad de datos de menores (riesgo reputacional/legal); rotación docente |

#### 2.3 Factores críticos de éxito

1. Adopción real por los docentes (el copiloto debe *ahorrarles* tiempo desde la primera semana).
2. Confianza de las familias en el manejo de datos y pagos.
3. Costo de operación tecnológica proporcional al tamaño de la academia.
4. Resultados visibles (simulacros, asistencia, morosidad) en el primer semestre.

### Sección 3: Diagnóstico Digital / TI (CE0111)

| Dimensión | Situación actual (AS-IS) | Nivel de madurez |
|---|---|---|
| Sistemas de información | Excel de matrículas y pensiones; cuadernos de notas/asistencia; WhatsApp para comunicados | **Inicial (1/5)** |
| Infraestructura | PCs de oficina + internet doméstico; sin servidores | Inicial (1/5) |
| Datos | Dispersos, sin respaldo sistemático, sin reportes | Inicial (1/5) |
| Seguridad | Sin políticas; datos de menores en archivos personales | **Crítico** |
| Cultura digital | Docentes usan herramientas personales (YouTube, Drive) sin integración | En desarrollo (2/5) |

**Brechas tecnológicas:** ausencia total de un sistema integrado; el conocimiento operativo vive en personas, no en sistemas; ningún control de acceso sobre datos sensibles.

### Sección 4: Identificación del Problema (CE0111)

**Problema central:** *la operación manual de la academia consume el tiempo pedagógico de los docentes, oculta la información a las familias y a la dirección, y pone en riesgo datos sensibles — limitando la calidad, la retención y la sostenibilidad.*

**Árbol de causas raíz:**

![arbol-causa-raiz](../img/arbol-causa-raiz.png)  

```mermaid
flowchart TD
  P[Operación manual e<br/>información invisible] --> C1[Sin sistema integrado<br/>de gestión académica]
  P --> C2[Registro y planificación<br/>docente en papel]
  P --> C3[Cobranza sin seguimiento<br/>sistemático]
  C1 --> E1[Dirección decide sin datos<br/>morosidad y deserción tardías]
  C2 --> E2[Docentes pierden horas en<br/>tareas repetibles → menos calidad]
  C3 --> E3[Morosidad alta y<br/>flujo de caja impredecible]
  P --> C4[Comunicación informal<br/>por WhatsApp] --> E4[Padres sin visibilidad →<br/>menor retención]
```

**Impacto estratégico:** cada efecto (E1–E4) golpea directamente un objetivo estratégico (OE3, OE1, OE3, OE2 respectivamente). **Justificación de intervención:** una solución TIC integral ataca las cuatro causas a la vez; la alternativa de contratar más personal administrativo solo mitiga E3 con costo recurrente mayor (ver Business Case).

### Sección 5: Roadmap de Tecnología (CE0114)

| Fase | Período | Hito tecnológico | Objetivo que habilita |
|---|---|---|---|
| 0. Fundaciones | 2026-I (mar–abr) | Requerimientos, diseño, modelo de datos, marca Yana | — |
| 1. Núcleo académico | 2026-I (may–jul) | Módulos Admin + Docente (config académica, sesiones, asistencia, notas) | OE1 |
| 2. Familias y finanzas | 2026-II (ago–set) | Módulos Padre + Dueño (rendimiento, pensiones, morosidad) | OE2, OE3 |
| 3. Diferenciación IA | 2026-II (oct–nov) | Centro de estudio IA + gamificación + copiloto docente completo | OE1, OE2 |
| 4. Operación | 2026-II (nov) | Despliegue AWS, SLA, monitoreo (línea CE03) | Todos |
| 5. Evolución | 2027+ | PWA/pagos en línea, Realtime, multi-tenant SaaS | Crecimiento |

### Sección 6: Matriz de Riesgos Estratégicos (CE0115)

| ID | Riesgo estratégico | Impacto | Prob. | Nivel | Respuesta |
|---|---|---|---|---|---|
| RE1 | Docentes no adoptan la plataforma | Alto | Media | **Alto** | Co-diseño, capacitación, el copiloto ahorra tiempo desde el día 1 |
| RE2 | Incidente con datos de menores daña la reputación | Muy alto | Baja | **Alto** | Controles CE0321/CE0322; comunicación transparente a familias |
| RE3 | Costos de IA/nube superan el presupuesto | Medio | Media | Medio | Medición por token (`ai_token_usage`), alertas de presupuesto |
| RE4 | Dependencia de una sola persona técnica | Alto | Media | **Alto** | Documentación (runbooks, esta documentación), IaC reproducible |
| RE5 | Competencia lanza oferta digital agresiva | Medio | Media | Medio | Acelerar diferenciadores (IA + cercanía); roadmap fase 3 |
| RE6 | Cambio regulatorio en datos personales | Medio | Baja | Bajo | Diseño ya alineado a Ley 29733; monitoreo normativo |

### Anexos

- Análisis PESTEL resumido: político (regulación educativa), económico (sensibilidad de pensiones al ciclo), social (expectativa digital post-pandemia), tecnológico (IA accesible), ecológico (cloud eficiente), legal (Ley 29733).

> 📎 Pendiente: entrevistas/encuestas de validación con dirección, 3 docentes y 5 padres (instrumento y resultados).

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Análisis del contexto organizacional | Secciones 1 y 2 (entorno, estructura, cadena de valor, FODA, stakeholders) |
| Identificación de brechas estratégicas | Secciones 3 y 4 (madurez TI + árbol de causas con impacto en OE) |
| Alineamiento estratégico del proyecto | Sección 4 (problema→OE) + Sección 5 (roadmap fase→objetivo) + Sección 6 |
