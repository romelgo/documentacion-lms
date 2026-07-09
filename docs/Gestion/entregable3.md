# CE0121-CE0125 - Entregable 3: Plan de Gestión del Proyecto

## 1. Descripción

Este entregable define cómo se planifica, ejecuta, monitorea y controla el proyecto **Yana**, con enfoque **híbrido**: disciplina predictiva alineada al PMBOK para el acta, alcance, cronograma, costos y riesgos (CE0121–CE0125), y ejecución ágil por sprints con backlog priorizado por módulos, adecuada a un proyecto de software con un solo desarrollador y feedback continuo de la academia.

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE01: Gestión de Tecnologías de Información
* **Entregable:** Entregable 3: Plan de Gestión del Proyecto (PMBOK / Agile)
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-I
* **Fecha:** Junio 2026

### Resumen Ejecutivo

El proyecto se organiza en dos semestres académicos 2026 con seis fases (fundaciones, núcleo académico, familias y finanzas, diferenciación IA, infraestructura/operación, cierre y sustentación). El alcance se estructura en una EDT de 7 paquetes de trabajo; el cronograma fija hitos mensuales verificables; el presupuesto operativo se controla contra la línea base del Business Case (~60–75 USD/mes de operación); y los riesgos del proyecto se gestionan con matriz probabilidad × impacto y planes de respuesta. La ejecución diaria es ágil: backlog por módulos, sprints de 2 semanas y demos quincenales con la dirección de la academia como *product owner* de negocio.

### Sección 1: Acta de Constitución (CE0121)

| Campo | Contenido |
|---|---|
| **Proyecto** | Yana — Copiloto de Aprendizaje y Enseñanza para la Academia SERUNA |
| **Sponsor** | Dirección/Dueño de la Academia SERUNA |
| **Project Manager / Desarrollador** | Romel Gutierrez |
| **Justificación** | Business Case aprobado ([Entregable 2](entregable2.md)): atacar la operación manual que limita calidad, retención y sostenibilidad |
| **Objetivos** | O1–O5 SMART del Business Case (reducción de carga docente, visibilidad de familias, control de morosidad, digitalización, presupuesto) |
| **Alcance preliminar** | Plataforma web con 5 módulos (Alumno, Docente, Padre, Dueño, Admin) + IA RAG + gamificación + despliegue en AWS |
| **Fuera de alcance** | App móvil nativa, pasarela de pagos en línea (fase de evolución), multi-tenancy completo |
| **Hitos mayores** | H1 Diseño validado (jun 2026) · H2 Núcleo académico (jul 2026) · H3 Familias+finanzas (set 2026) · H4 IA+gamificación (nov 2026) · H5 Producción en AWS + sustentación (nov–dic 2026) |
| **Supuestos** | Disponibilidad de la dirección para validaciones quincenales; servicios cloud estables; datos históricos de la academia accesibles |
| **Restricciones** | Un solo desarrollador; calendario académico universitario; presupuesto operativo ≤ 100 USD/mes |
| **Criterios de éxito** | Los 9 flujos funcionales (F1–F9) operativos en producción; aceptación de la dirección; O4 cumplido |
| **Stakeholders** | Ver mapa del [Entregable 1](entregable1.md), Sección 1.4 |

### Sección 2: Gestión del Alcance (CE0122)

**EDT / WBS:**

![gestion-alcance](../img/gestion-alcance.png)

```mermaid
flowchart TD
  Y[Yana 1.0] --> P1[1. Gestión del proyecto<br/>plan · seguimiento · demos]
  Y --> P2[2. Análisis y diseño<br/>SRS · prototipo · arquitectura · marca]
  Y --> P3[3. Plataforma de datos<br/>modelo · migraciones · RLS]
  Y --> P4[4. Módulos núcleo<br/>4.1 Admin · 4.2 Docente]
  Y --> P5[5. Módulos de valor<br/>5.1 Padre · 5.2 Dueño]
  Y --> P6[6. Diferenciación<br/>6.1 IA RAG alumno · 6.2 Copiloto IA docente · 6.3 Gamificación]
  Y --> P7[7. Infraestructura y operación<br/>AWS · seguridad · SLA · CI/CD]
```

**Diccionario de entregables (extracto):**

| Paquete | Entregable verificable | Criterio de aceptación |
|---|---|---|
| 2 | SRS + prototipo + ADR ([Software E1](../Software/entregable1.md)) | Validado con stakeholders |
| 3 | 33 tablas con RLS + migraciones ([Software E2](../Software/entregable2.md)) | Advisors sin hallazgos críticos |
| 4.2 | Planificación de clases, asistencia, notas | Docente completa el flujo sin ayuda |
| 5.2 | Pensiones, morosidad, costos IA | Dueño obtiene el reporte del mes |
| 6.1 | Cuadernos IA con chat y artefactos | Alumno chatea con un PDF real |
| 7 | Producción en EC2 con SLA y monitoreo ([Infra E3-imp](../Infraestructura/entregable3-imp.md)) | 99.5 % medido 1 mes |

**Control de cambios:** cambios de alcance se registran en el backlog con etiqueta `change-request`; los que afecten hitos H1–H5 requieren aprobación del sponsor.

### Sección 3: Gestión del Cronograma (CE0123)

```mermaid
gantt
  dateFormat  YYYY-MM-DD
  title Cronograma Yana 2026 (dos semestres)
  section S1: Diseño y núcleo
  Fundaciones (SRS, marca, arquitectura)   :a1, 2026-03-09, 45d
  Plataforma de datos (modelo + RLS)       :a2, after a1, 30d
  Módulo Admin (config académica)          :a3, 2026-05-11, 35d
  Módulo Docente (sesiones, asistencia)    :a4, after a3, 40d
  Hito H2 Núcleo académico                 :milestone, h2, 2026-07-24, 0d
  section S2: Valor y operación
  Módulo Padre (rendimiento, pagos)        :b1, 2026-08-03, 30d
  Módulo Dueño (finanzas, morosidad)       :b2, after b1, 30d
  Hito H3 Familias y finanzas              :milestone, h3, 2026-09-30, 0d
  IA RAG alumno + copiloto docente         :b3, 2026-10-01, 35d
  Gamificación (rutas, XP, insignias)      :b4, 2026-10-15, 25d
  Infraestructura AWS + seguridad + SLA    :b5, 2026-10-20, 30d
  Hito H4-H5 Producción y sustentación     :milestone, h5, 2026-11-27, 0d
```

Las dependencias críticas: datos → módulos; núcleo académico → módulos de valor (los reportes del dueño consumen asistencia/pensiones); IA y gamificación pueden solaparse (paquetes independientes).

### Sección 4: Gestión de Costos (CE0124)

**Línea base (horizonte 12 meses):**

| Categoría | Detalle | Monto |
|---|---|---|
| Desarrollo (valorizado) | ~800 h × S/ 30 | S/ 24 000 (no desembolsado — proyecto de tesis) |
| Puesta en marcha | Dominio, AWS inicial, capacitación | S/ 1 300 |
| Operación anual | 60–75 USD/mes ≈ S/ 270/mes | S/ 3 240 |
| Contingencia (10 % de desembolsables) | | S/ 455 |
| **Total desembolsable año 1** | | **≈ S/ 5 000** |

**Control presupuestal:** revisión mensual del costo real AWS (Cost Explorer) + Supabase + `ai_token_usage` contra la línea base; desviación > 20 % dispara análisis y decisión del sponsor. **Análisis de viabilidad:** frente a beneficios cuantificados de ≈ S/ 150 000/año ([E2 Sección 3](entregable2.md)), el proyecto es viable incluso en escenarios pesimistas (adopción parcial: 30 % de beneficios ≈ S/ 45 000 ≫ S/ 5 000).

### Sección 5: Gestión de Riesgos (CE0125)

Escalas 1–5; nivel = P × I. Los riesgos estratégicos (RE) y de negocio (RB) de E1/E2 se detallan aquí a nivel de proyecto:

| ID | Riesgo | P | I | Nivel | Respuesta | Disparador | Dueño |
|---|---|---|---|---|---|---|---|
| RP1 | Retraso por subestimación de esfuerzo (un desarrollador) | 4 | 4 | **16** | Mitigar: fases con valor independiente; recortar alcance de fase antes que hitos | Sprint con < 70 % completado | PM |
| RP2 | Baja adopción docente en piloto | 3 | 4 | **12** | Mitigar: demos quincenales, capacitación, co-diseño | < 50 % docentes activos al mes 1 | Sponsor |
| RP3 | Cambios de alcance del sponsor | 3 | 3 | 9 | Controlar: proceso de change-request | 2 cambios en un sprint | PM |
| RP4 | Costo IA fuera de presupuesto | 2 | 3 | 6 | Mitigar: cuotas, modelo Flash, medición | > 20 USD/mes IA | PM |
| RP5 | Incidente de seguridad en piloto | 2 | 5 | **10** | Mitigar: controles CE03 antes de datos reales | Hallazgo crítico Advisors | PM |
| RP6 | Indisponibilidad del desarrollador (salud/estudios) | 2 | 4 | 8 | Mitigar: documentación continua, código estándar | — | PM |

Seguimiento quincenal en la retrospectiva del sprint; la matriz es un documento vivo.

### Sección 6: Gestión Ágil

- **Marco:** Scrum adaptado a equipo unipersonal — sprints de 2 semanas, demo quincenal con la dirección (validación de negocio), retrospectiva breve.
- **Product backlog:** épicas = paquetes EDT 4–7; historias con criterios de aceptación (ver [Software E1](../Software/entregable1.md), HU-01…HU-04); priorización por valor/riesgo (núcleo académico primero).
- **Definición de terminado (DoD):** código tipado sin errores (`tsc`), lint limpio, flujo verificado manualmente, RLS respetada, texto en español, patrón Antigravity.
- **Métricas ágiles:** velocidad por sprint, burndown por fase, hitos H1–H5 como límites de release.

### Anexos

> 📎 Pendiente: acta de constitución firmada por el sponsor; capturas del backlog (GitHub Projects) y de un burndown de sprint.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Acta de Constitución | Sección 1 (objetivos SMART, stakeholders, criterios de éxito) |
| Gestión del Alcance | Sección 2 (EDT, diccionario, control de cambios) |
| Gestión del Cronograma | Sección 3 (Gantt con dependencias e hitos) |
| Gestión de Costos | Sección 4 (línea base, control mensual, viabilidad) |
| Gestión de Riesgos | Sección 5 (matriz P×I con respuesta, disparador y dueño) |
| Gestión Ágil | Sección 6 (backlog, sprints, DoD, métricas) |
