# CE0113 - Entregable 2: Business Case del Proyecto

## 1. Descripción

Este entregable justifica formalmente la viabilidad y conveniencia del proyecto **Yana** para la Academia SERUNA: el problema que resuelve y sus objetivos SMART, el análisis comparativo de alternativas tecnológicas (LMS comercial, Moodle autogestionado, desarrollo propio), la evaluación de beneficios tangibles e intangibles, la estimación de inversión y costos operativos, y los riesgos iniciales de la iniciativa.

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE01: Gestión de Tecnologías de Información
* **Entregable:** Entregable 2: Business Case del Proyecto
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-I
* **Fecha:** Mayo 2026

### Resumen Ejecutivo

La operación manual le cuesta a la academia en tres monedas: horas docentes (≈6 h/semana por docente en tareas administrativas), morosidad no gestionada (estimada en 15–20 % de cuotas con atraso) y deserción evitable por falta de comunicación con las familias. El Business Case evalúa tres alternativas y selecciona el **desarrollo de Yana** sobre un stack de servicios gestionados de bajo costo (Supabase, Gemini, AWS): es la única alternativa que ataca la causa principal (carga administrativa docente) mediante el copiloto de IA, con un costo operativo mensual estimado de **~60–75 USD** (nube + IA) frente a licencias de LMS comerciales que superan esa cifra sin incluir el diferenciador de IA ni el módulo financiero a medida. La inversión principal es el tiempo de desarrollo (proyecto de fin de carrera), lo que hace el retorno esperado altamente favorable para la academia y abre la opción estratégica de licenciar Yana como SaaS a otras academias.

### Sección 1: Justificación del Proyecto

#### 1.1 Problema que se resuelve

El definido en el [Entregable 1](entregable1.md): operación manual que consume tiempo pedagógico, oculta información a familias y dirección, y expone datos sensibles.

#### 1.2 Objetivos del proyecto (SMART)

| ID | Objetivo | Meta | Plazo |
|---|---|---|---|
| O1 | Reducir el tiempo administrativo docente (planificación, registro, reportes) | −60 % primer semestre, −80 % al año | Nov 2026 / Jul 2027 |
| O2 | Dar visibilidad a las familias | ≥ 70 % de padres activos en la plataforma al mes 3 del despliegue | Feb 2027 |
| O3 | Controlar la morosidad | 100 % de cuotas con estado visible; morosidad < 10 % | Jul 2027 |
| O4 | Digitalizar la operación académica | 100 % de matrículas, asistencia y notas en el sistema | Dic 2026 |
| O5 | Operar dentro del presupuesto tecnológico | Costo nube+IA ≤ 100 USD/mes con 200 alumnos | Permanente |

#### 1.3 Beneficios esperados

Directos: horas docentes recuperadas, cobranza oportuna, decisiones con datos. Indirectos: retención de familias, imagen innovadora, activo tecnológico propio (opción SaaS).

### Sección 2: Análisis de Alternativas

**Criterios de evaluación** (peso): ajuste al problema (30 %), costo total 3 años (25 %), diferenciación IA (20 %), control y evolución (15 %), riesgo de implementación (10 %). Escala 1–5.

| Criterio (peso) | A. LMS comercial (p. ej. suite educativa por alumno) | B. Moodle autogestionado | C. **Yana (desarrollo propio)** |
|---|---|---|---|
| Ajuste al problema (30 %) | 3 — cubre académico, no copiloto IA ni pensiones a medida | 2 — foco en cursos; módulo financiero/padres débil | **5** — diseñado sobre las 4 causas raíz |
| Costo 3 años (25 %) | 2 — licencia por alumno ≈ 1–3 USD/mes → 2 400–7 200 USD/año | 3 — sin licencia, pero hosting + administración técnica permanente | **4** — ~900 USD/año de operación; desarrollo como proyecto de tesis |
| Diferenciación IA (20 %) | 2 — funciones IA genéricas o de pago extra | 1 — plugins limitados | **5** — RAG nativo, copiloto docente, gamificación |
| Control y evolución (15 %) | 2 — dependencia del proveedor | 4 — open source, pero PHP/monolito ajeno | **5** — código propio, stack moderno |
| Riesgo de implementación (10 %) | 4 — producto maduro | 3 — requiere administración experta | 2 — riesgo de desarrollo (mitigado con alcance por fases) |
| **Total ponderado** | **2.55** | **2.45** | **✅ 4.45** |

**Decisión:** desarrollar Yana. El riesgo de implementación (única debilidad) se mitiga con el roadmap por fases del Entregable 1 y la gestión del [Entregable 3](entregable3.md).

### Sección 3: Evaluación de Beneficios

#### 3.1 Beneficios cuantificables (estimación anual, escenario conservador)

| Beneficio | Cálculo | Valor anual estimado |
|---|---|---|
| Horas docentes recuperadas | 15 docentes × 4 h/sem recuperadas × 36 sem × 25 S//h | S/ 54 000 de capacidad pedagógica reorientada |
| Reducción de morosidad | 200 alumnos × pensión prom. S/ 350 × 12 × (18 %→10 % de atraso crónico) | ≈ S/ 67 000 de flujo recuperado/adelantado |
| Retención de familias | 5 familias/año que no desertan × S/ 3 500/año | S/ 17 500 |
| Ahorro de personal administrativo adicional | 0.5 puesto no contratado | S/ 12 000 |

#### 3.2 Beneficios cualitativos

Confianza y tranquilidad de las familias; datos para decidir (morosidad, deserción, costos de IA); cumplimiento en protección de datos (hoy inexistente); activo estratégico con opción SaaS multi-academia.

#### 3.3 Indicadores de valor

Los KPIs O1–O5 (Sección 1.2) + indicadores de proceso del [Entregable 4](entregable4.md) (tiempos de matrícula, registro de asistencia, generación de reportes).

### Sección 4: Estimación de Costos

#### 4.1 Inversión inicial (CAPEX)

| Concepto | Estimación |
|---|---|
| Desarrollo (2 semestres, proyecto de fin de carrera) | Valorizado: ≈ 800 h × S/ 30/h = S/ 24 000 (costo de oportunidad; no desembolsado) |
| Diseño de marca y sistema de diseño (Antigravity + manual Yana) | Incluido en desarrollo |
| Dominio + configuración inicial AWS | ≈ S/ 300 |
| Capacitación a docentes y administración (talleres) | ≈ S/ 1 000 |

#### 4.2 Costos operativos (OPEX mensual)

| Concepto | Estimación mensual |
|---|---|
| AWS (EC2 t3.small + EBS + IP + tráfico) | ~35 USD |
| Supabase (plan Pro al crecer) | 0–25 USD |
| Gemini (modelo Flash, ~200 alumnos con uso medido) | 10–15 USD |
| Dominio/varios | ~2 USD |
| **Total** | **~60–75 USD/mes (≈ S/ 230–290)** — dentro de O5 |

#### 4.3 Costos de mantenimiento

Actualizaciones y soporte: bolsa de 8–12 h/mes valorizada; documentación y runbooks reducen dependencia (mitiga RE4).

### Sección 5: Riesgos Iniciales

| ID | Riesgo del negocio | Impacto | Estrategia preliminar |
|---|---|---|---|
| RB1 | Sobrecosto/retraso del desarrollo | Alcance por fases; el núcleo académico (fase 1) ya entrega valor solo | Mitigar |
| RB2 | Baja adopción de docentes o padres | Co-diseño, capacitación, indicadores de adopción (O2) | Mitigar |
| RB3 | Costos de IA crecen con el uso | Medición por token, alertas, modelo Flash | Mitigar |
| RB4 | Incidente de datos personales | Controles de la línea CE03; seguro reputacional = transparencia | Mitigar/Transferir |
| RB5 | El desarrollador único no disponible | Documentación completa (esta docs), código estándar | Mitigar |

*(El plan de gestión de riesgos completo, con probabilidad × impacto y respuestas detalladas, se desarrolla en el [Entregable 3](entregable3.md).)*

### Anexos

> 📎 Pendiente: sustento de los datos base (encuesta de horas docentes, registro histórico de morosidad de la academia) y carta de aceptación del Business Case por la dirección.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Análisis de alternativas | Sección 2 (matriz ponderada con 5 criterios y decisión justificada) |
| Evaluación económica | Secciones 3.1 y 4 (beneficios cuantificados, CAPEX/OPEX detallados) |
| Identificación de riesgos | Sección 5 (riesgos con impacto y estrategia) + enlace al plan completo |
