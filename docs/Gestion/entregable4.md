# CE0131-CE0135 - Entregable 4: Modelado de Procesos AS-IS / TO-BE

## 1. Descripción

Este entregable modela los procesos organizacionales de la **Academia SERUNA** en su situación actual (AS-IS) y su rediseño con **Yana** (TO-BE): identificación y caracterización de procesos (CE0131), modelado AS-IS con indicadores y problemas (CE0132), modelado TO-BE (CE0133), propuesta de automatización mediante TIC (CE0134) y análisis comparativo con indicadores de desempeño e impacto (CE0135).

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE01: Gestión de Tecnologías de Información
* **Entregable:** Entregable 4: Modelado de Procesos AS-IS / TO-BE
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-I
* **Fecha:** Julio 2026

### Resumen Ejecutivo

Se caracterizaron los cinco procesos operativos clave de la academia: matrícula, planificación de clases, registro de asistencia y notas, cobranza de pensiones y comunicación con familias. El modelado AS-IS evidencia que todos comparten el mismo patrón de ineficiencia: registro manual duplicado, información que solo existe en papel o en la memoria de una persona, y cero trazabilidad.

El rediseño TO-BE con Yana automatiza los pasos de registro, cálculo y notificación, y deja a las personas los pasos de decisión y relación. Las mejoras estimadas más significativas: preparación de una sesión de clase de ~90 a ~25 minutos (−72 %), registro de asistencia de ~10 a ~2 minutos por clase (−80 %), detección de morosidad de semanas a tiempo real, y reporte a padres de "cuando se puede" a disponibilidad permanente en línea.

### Sección 1: Identificación y Caracterización de Procesos (CE0131)

| # | Proceso | Tipo | Dueño | Frecuencia | Sistemas AS-IS |
|---|---|---|---|---|---|
| PR1 | Matrícula e inscripción | Misional | Administración | Estacional (feb–mar) | Excel + archivador |
| PR2 | Planificación de clases (sílabo + sesión) | Misional | Docente | Semanal | Word/cuaderno personal |
| PR3 | Registro de asistencia y notas | Misional | Docente | Diaria | Cuaderno + Excel al cierre |
| PR4 | Cobranza de pensiones | Apoyo (crítico) | Administración | Mensual | Excel + recibos físicos |
| PR5 | Comunicación con familias | Apoyo | Coordinación | Continua | WhatsApp personal |

Los cinco procesos alimentan (o deberían alimentar) la misma información: la ficha del alumno. En AS-IS esa información está fragmentada en cuatro repositorios no conectados.

### Sección 2: Proceso Actual — AS-IS (CE0132)

#### 2.1 PR4 Cobranza de pensiones (proceso crítico para OE3)

```mermaid
flowchart LR
    %% Tramo Horizontal (3 elementos iniciales)
    A[Padre paga en ventanilla<br/>o transfiere] --> B[Administración anota<br/>en Excel y emite recibo]
    B --> C{¿Excel al día?}

    %% Bifurcación de la condición
    C -- no --> D[Pagos sin registrar<br/>estado desconocido]
    
    %% Tramo Vertical (Uno debajo del otro)
    C -- sí --> E
    
    subgraph Tramo_Vertical [" "]
        direction TB
        E[Fin de mes: revisión<br/>manual fila por fila] --> F[Lista de morosos<br/>incompleta y tardía]
        F --> G[Llamadas / WhatsApp<br/>uno por uno]
        G --> H[Sin registro del reclamo<br/>ni compromiso de pago]
    end

    %% Estilo para ocultar el borde del subgráfico y que se vea limpio
    style Tramo_Vertical fill:none,stroke:none
```



**Indicadores actuales:** identificación de morosos: 2–4 semanas de rezago · ~6 h/mes de revisión manual · sin estado de cuenta para el padre · disputas por pagos no registrados.

**Problemas:** información tardía (E1 del árbol de problemas), esfuerzo manual repetitivo, sin evidencia del pago para el padre, morosidad crónica invisible.

#### 2.2 PR2/PR3 Planificación y registro docente

```mermaid
flowchart LR
  A[Docente busca material<br/>libros · YouTube · Drive] --> B[Redacta sesión en Word<br/>~90 min por sesión]
  B --> C[Dicta la clase]
  C --> D[Asistencia en cuaderno<br/>~10 min por clase]
  D --> E[Notas en cuaderno]
  E --> F[Fin de bimestre: pasar todo<br/>a Excel para libretas]
  F --> G[Coordinación consolida<br/>manualmente]
```

**Indicadores actuales:** preparación de sesión ~90 min · asistencia ~10 min/clase · consolidación bimestral 2–3 días de coordinación · padres se enteran del rendimiento solo en la entrega de libretas.

### Sección 3: Proceso Propuesto — TO-BE (CE0133)

#### 3.1 PR4 TO-BE — Cobranza con Yana

![Cobranza con Yana](../img/cobranza-con-yana.png)


```mermaid
flowchart LR
  A[Dueño genera cronograma<br/>del período con un clic<br/>tarifas por nivel] --> B[Yana crea las cuotas<br/>pendientes por alumno]
  B --> C[Padre ve su estado de cuenta<br/>en /padre/pagos]
  C --> D[Pago registrado con<br/>método · referencia · comprobante]
  B --> E[Vencimiento sin pago →<br/>estado 'vencido' automático]
  E --> F[Reporte de morosidad<br/>en tiempo real /owner/morosidad]
  F --> G[Gestión de cobranza dirigida<br/>con historial por familia]
``` 

#### 3.2 PR2/PR3 TO-BE — Docente con copiloto

![Docente con copiloto](../img/docente-con-copiloto.png)
  
```mermaid
flowchart LR
  A[Docente sube libro guía] --> B[IA propone dosificación<br/>del sílabo por semanas]
  B --> C[IA genera la sesión: Propósito ·<br/>Motivación · Explica · Aplica · Crea<br/>~25 min con edición]
  C --> D[Asistencia en la plataforma<br/>~2 min por clase]
  D --> E[Notas y entregas en línea]
  E --> F[Padres ven rendimiento<br/>en tiempo real]
  E --> G[Alertas automáticas<br/>de bajo rendimiento]
```

**Nuevos indicadores TO-BE:** tiempo de sesión ≤ 30 min · asistencia ≤ 2 min · morosidad visible el mismo día del vencimiento · 0 consolidaciones manuales (los reportes se generan del dato vivo).

### Sección 4: Propuesta de Automatización mediante TIC (CE0134)

| Proceso | Paso automatizado por Yana | Componente del sistema |
|---|---|---|
| PR1 | Matrícula → inscripciones a cursos del nivel/grado | `matriculas`, `inscripciones`, módulo Admin |
| PR2 | Generación de sílabo y sesión con IA | `plantillas_silabo`, `material_sesion_pasos`, Gemini |
| PR3 | Registro digital + cálculo de % asistencia y promedios | `asistencias`, `entregas_tarea`, Server Actions |
| PR4 | Cronograma de cuotas, cambio de estado por vencimiento, morosidad | `tarifas_pension`, `pagos_pension`, módulo Owner |
| PR5 | Comunicados segmentados + alertas de rendimiento automáticas | `comunicados`, `alertas_rendimiento`, módulo Padre |

Lo que **no** se automatiza (decisión deliberada): la calificación final (el docente valida lo que sugiere la IA), la gestión de cobranza difícil (relación humana) y la comunicación sensible con familias (la IA redacta borradores, la persona envía).

### Sección 5: Análisis Comparativo e Indicadores (CE0135)

| Indicador | AS-IS | TO-BE | Mejora |
|---|---|---|---|
| Preparación de una sesión de clase | ~90 min | ~25 min | **−72 %** |
| Registro de asistencia por clase | ~10 min | ~2 min | **−80 %** |
| Consolidación de notas bimestral | 2–3 días | Automática | **−100 % de esfuerzo** |
| Detección de morosidad | 2–4 semanas | Tiempo real | **Semanas → día 0** |
| Esfuerzo mensual de revisión de pagos | ~6 h | ~1 h (gestión dirigida) | −83 % |
| Visibilidad del padre sobre rendimiento | Bimestral (libreta) | Permanente | Cambio cualitativo |
| Registro con evidencia (comprobantes, historial) | No existe | 100 % de operaciones | Trazabilidad total |

**Evaluación de impacto:** las horas docentes liberadas (≈4 h/semana por docente) se reorientan a preparación pedagógica y atención a alumnos (OE1); la visibilidad permanente sostiene la retención (OE2); la morosidad en tiempo real protege el flujo de caja (OE3). Los valores TO-BE se medirán en el piloto y alimentarán los indicadores de uso y valor del [Entregable 5](entregable5.md).

### Anexos

> 📎 Pendiente: mediciones reales del piloto (tiempos AS-IS tomados con 3 docentes; tiempos TO-BE al mes de uso) para validar las estimaciones.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Modelado AS-IS | Secciones 1–2 (caracterización + BPMN + indicadores + problemas) |
| Propuesta TO-BE | Secciones 3–4 (rediseño apoyado en TIC con límites deliberados de automatización) |
| Análisis comparativo | Sección 5 (tabla cuantificada tiempo/costo/calidad + impacto en OE) |
