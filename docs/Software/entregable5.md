# CE0217 - Entregable 5: Presentación, Video pitch y Sustentación Final

## 1. Descripción

Este entregable prepara la **defensa técnica y ejecutiva de Yana** ante el jurado: la presentación de la solución, el guion de la demostración en vivo, el sustento de las decisiones técnicas (incluyendo trade-offs y limitaciones) y los materiales de apoyo (video pitch de 1–3 minutos, repositorio y despliegue).

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE02: Ingeniería de Software
* **Entregable:** Entregable 5: Presentación, Video pitch y Sustentación Final
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-II
* **Fecha:** Noviembre 2026

### Resumen Ejecutivo

- **Problema:** la Academia SERUNA opera de forma manual: docentes saturados de tareas administrativas, padres sin visibilidad del rendimiento ni de sus pagos, y dirección sin control de morosidad ni de costos.
- **Solución construida:** Yana, plataforma web multi-rol con núcleo de IA RAG — el alumno chatea con sus materiales y aprende jugando; el docente planifica con un copiloto; el padre monitorea y paga; el dueño decide con datos.
- **Impacto esperado:** reducción de ~80 % del tiempo administrativo docente, control de morosidad en tiempo real y una experiencia de estudio que retiene a los ~200 alumnos.

### Sección 1: Presentación de la Solución

Guion de la presentación ejecutiva (10–12 diapositivas):

1. **El problema** — un día en la academia sin Yana (docente, padre, dueño).
2. **La visión** — "no es un LMS, es un copiloto": el *yana* quechua como compañero dedicado.
3. **Usuarios y stakeholders** — 5 roles, ~200 alumnos en 3 niveles.
4. **Alcance del sistema** — mapa de módulos y funcionalidades principales.
5. **Diferenciador: IA RAG** — chatear con el material real del curso, no con un chatbot genérico.
6. **Gamificación con propósito** — XP, rachas, rutas tipo mapa; ámbar solo para logros.
7. **Arquitectura en una lámina** — Next.js 16 en AWS EC2 + Supabase + Gemini.
8. **Seguridad de datos de menores** — RLS al 100 %, roles, Ley N.° 29733.
9. **Números** — costos de operación, costo de IA por alumno, modelo de sostenibilidad SaaS.
10. **Demo** (Sección 2) y **cierre** — aporte y evolución.

### Sección 2: Demostración del Sistema

Guion de la demo funcional (8–10 minutos):

| Paso | Rol | Qué se muestra | Evidencia de |
|---|---|---|---|
| 1 | Alumno | Login → dashboard → cuaderno IA: subir PDF y preguntarle; generar quiz/flashcards | IA RAG, datos, integración Gemini |
| 2 | Alumno | Ruta de aprendizaje: completar un reto, ganar XP y ver racha | Gamificación |
| 3 | Docente | Class-planning: generar sesión (5 pasos) con IA y editarla | Copiloto docente |
| 4 | Docente | Registrar asistencia del día y una nota | Operación académica |
| 5 | Padre | Ver rendimiento del hijo y estado de cuenta de pensiones | Visibilidad del tutor |
| 6 | Dueño | Morosidad automática + costos de IA del mes | Business intelligence |
| 7 | Admin | Configuración académica (período/nivel/curso) | Control total |

Cada paso enlaza los criterios de calidad ya evidenciados: datos reales (E2), integración entre capas (E3) y pipeline de despliegue (E4).

### Sección 3: Sustento Técnico

**Justificación de decisiones (síntesis de los ADR del [Entregable 1](entregable1.md)):**

- **Next.js 16 App Router** — un solo despliegue full-stack, RSC reduce el JavaScript enviado a dispositivos modestos de los alumnos, Server Actions eliminan una capa de API redundante.
- **Supabase** — Auth + PostgreSQL + RLS + Storage gestionados: la seguridad por fila protege datos de menores incluso ante errores de la capa web; costo inicial cercano a cero.
- **Google Gemini** — File API para RAG directo sobre PDFs y costo por token bajo (modelo Flash), medido en `ai_token_usage` para garantizar rentabilidad.
- **AWS EC2 + Nginx** — control total del despliegue con costo fijo predecible (línea CE03).

**Limitaciones y trade-offs reconocidos:**

| Trade-off | Decisión tomada | Costo aceptado |
|---|---|---|
| BaaS vs. control total de BD | Supabase gestionado | Dependencia del proveedor; mitigada con migraciones SQL versionadas |
| Monolito modular vs. microservicios | Monolito Next.js | Escala vertical primero; suficiente para 200–2000 usuarios |
| Una instancia EC2 vs. multi-AZ | Instancia única + snapshots | Disponibilidad 99.5 % (no 99.99 %); coherente con presupuesto |
| IA generativa en aula | Solo sobre fuentes del docente (RAG) | Menor "creatividad", mayor confiabilidad pedagógica |

**Plan de evolución:** pruebas E2E completas → PWA/pagos en línea para padres → Realtime para duelos → multi-tenancy SaaS (detallado en [Entregable 4](entregable4.md), Sección 4).

### Sección 4: Defensa ante Jurado

Preparación para preguntas probables:

| Pregunta esperada | Línea de respuesta |
|---|---|
| ¿Por qué no usar Moodle/Chamilo? | Comparativa del Business Case ([Gestión E2](../Gestion/entregable2.md)): el diferenciador es el copiloto IA y la gamificación nativa; un LMS genérico no reduce la carga administrativa docente |
| ¿Cómo protegen los datos de menores? | RLS al 100 % de tablas + roles + middleware; datos personales mínimos; Ley 29733 (ver CE0321/CE0324) |
| ¿Qué pasa si Gemini falla o sube de precio? | Cliente de IA centralizado en `lib/gemini` (proveedor intercambiable); consumo medido por función para decidir con datos |
| ¿Cómo escala a más academias? | Modelo de datos ya parametrizado por período/nivel; evolución multi-tenant en el roadmap |
| ¿La IA puede dar respuestas incorrectas a un alumno? | RAG restringido a las fuentes del docente + explicaciones con referencia al material; el docente valida los quizzes generados |

### Anexos

> 📎 Pendiente:
>
> - Enlace al video pitch (1–3 min).
> - Enlace al repositorio.
> - Enlace a la demo desplegada (EC2).
> - Diapositivas de la presentación ejecutiva.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Dominio técnico | Sección 3 (decisiones, arquitectura) + entregables E1–E4 |
| Claridad de presentación | Sección 1 (guion estructurado problema → solución → números) |
| Sustento de decisiones | Sección 3 (ADR + trade-offs con costo aceptado) |
| Demostración del sistema | Sección 2 (guion de demo con 7 pasos por rol) |
| Comunicación y síntesis | Resumen ejecutivo + video pitch (anexo) |
| Respuesta a preguntas | Sección 4 (banco de preguntas y líneas de respuesta) |
