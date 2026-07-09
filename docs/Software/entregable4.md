# CE024 - Entregable 4: Calidad, Operación y Evolución del Sistema

## 1. Descripción

Este entregable demuestra cómo se gestiona y asegura la calidad del producto **Yana** y de su proceso de desarrollo: estrategia y evidencias de pruebas, pipeline de integración y despliegue continuo, métricas y gestión de deuda técnica, auditoría técnica (rendimiento y seguridad) y plan de mejora continua.

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE02: Ingeniería de Software
* **Entregable:** Entregable 4: Calidad, Operación y Evolución del Sistema
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-II
* **Fecha:** Julio 2026

### Resumen Ejecutivo

La calidad de Yana se asegura en cuatro frentes: (1) **verificación estática permanente** — TypeScript estricto y ESLint bloquean errores de tipo y estilo antes de compilar; (2) **pruebas sobre los flujos críticos** — autenticación por rol, registro de asistencia, cronograma de pensiones y chat IA; (3) **automatización CI/CD** — pipeline de GitHub Actions que compila, verifica y despliega a la instancia EC2; y (4) **auditoría continua** — Advisors de Supabase para seguridad/rendimiento de la base de datos y registro de consumo de IA para el control de costos.

El proceso de desarrollo se gestiona con control de versiones Git con commits convencionales, revisión de código asistida y un registro explícito de deuda técnica priorizada, del cual se deriva el plan de evolución del producto.

### Sección 1: Pruebas

#### 1.1 Estrategia de pruebas

| Nivel | Herramienta | Alcance |
|---|---|---|
| Estático | `tsc --noEmit` + ESLint (`npm run lint`) | Todo el código en cada cambio |
| Unitario | Vitest | Utilidades (`cn()`, cálculo de morosidad, generación de cronograma de pensiones) |
| Integración | Vitest + Supabase local | Server Actions: asistencia (RN-07 un registro/día), pensiones (estados), gamificación (otorgar XP) |
| End-to-end | Playwright | Flujos críticos F1–F9 del [Entregable 3](entregable3.md): login por rol, chat IA, registro de asistencia, pago de pensión |
| Seguridad de datos | Pruebas de RLS | Verificar que un padre no accede a alumnos no vinculados; un docente no modifica cursos ajenos |

#### 1.2 Casos de prueba de flujos críticos (extracto)

| ID | Caso | Resultado esperado |
|---|---|---|
| TC-01 | Login con rol `padre` intenta abrir `/owner/financials` | Redirección/403 por middleware |
| TC-02 | Docente registra asistencia dos veces mismo alumno/curso/fecha | Segunda operación actualiza, no duplica (RN-07) |
| TC-03 | Generar cronograma de pensiones para nivel primaria | Una cuota por mes del período con tarifa y `dia_vencimiento` correctos |
| TC-04 | Chat en cuaderno sin fuentes `ready` | La UI solicita agregar fuentes; no se llama a Gemini |
| TC-05 | Llamada a Gemini completada | Registro insertado en `ai_token_usage` con tokens y costo |
| TC-06 | Padre consulta `/padre/pagos` | Solo cuotas de sus hijos vinculados (RLS) |

> 📎 Pendiente: reporte de ejecución de la suite (capturas de Vitest/Playwright) y reporte de cobertura sobre `app/actions/` y `lib/`.

### Sección 2: Integración y Despliegue Continuo

Pipeline CI/CD (GitHub Actions):

```mermaid
flowchart LR
  C[push / PR a main] --> L[Lint + tsc --noEmit]
  L --> T[Vitest]
  T --> B[next build]
  B --> E2E[Playwright smoke]
  E2E --> D{rama main?}
  D -- sí --> DEP[Deploy SSH a EC2<br/>pull + build + restart systemd]
  D -- no --> FIN[Reporte en el PR]
```

```yaml
# .github/workflows/ci.yml (esquema)
on: [push, pull_request]
jobs:
  quality:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm run lint
      - run: npx tsc --noEmit
      - run: npm run build
  deploy:
    needs: quality
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.EC2_HOST }}
          key: ${{ secrets.EC2_SSH_KEY }}
          script: cd /srv/yana && git pull && npm ci && npm run build && sudo systemctl restart yana
```

> 📎 Pendiente: captura del pipeline en verde y del historial de despliegues.

### Sección 3: Gestión Técnica y Métricas

**Registro de incidencias y revisiones:** issues y pull requests en GitHub; cada PR pasa por revisión de código (checklist: patrón RSC/client correcto, RLS respetada, textos en español, tokens de marca).

**Métricas de calidad seguidas:**

| Métrica | Fuente | Objetivo |
|---|---|---|
| Errores de tipo | `tsc --noEmit` | 0 |
| Advertencias de lint | ESLint | 0 en `main` |
| Cobertura de flujos críticos | Playwright | 9/9 flujos F1–F9 |
| Advisors de Supabase (seguridad) | MCP `get_advisors` | 0 hallazgos críticos |
| Costo de IA por alumno activo | `ai_token_usage` | Dentro del presupuesto del Business Case |
| Tiempo de despliegue | GitHub Actions | < 10 min |

**Control de deuda técnica (registro priorizado):**

| # | Deuda | Impacto | Plan |
|---|---|---|---|
| DT-01 | Suite de pruebas automatizadas incompleta | Alto | Implementar Vitest + Playwright según Sección 1 |
| DT-02 | Duplicación de SDKs de IA (`@google/genai` y `@google/generative-ai`) | Medio | Unificar en `@google/genai` |
| DT-03 | Auditoría (`audit-logs`) parcialmente implementada | Medio | Completar triggers de auditoría en tablas sensibles |
| DT-04 | Sin índices dedicados para reportes de morosidad a escala | Bajo | Crear índices tras medir con `explain analyze` |

### Sección 4: Auditoría y Evolución

**Auditoría técnica:**

- **Base de datos:** Advisors de Supabase (seguridad: políticas RLS faltantes/permisivas; rendimiento: índices y consultas lentas) ejecutados por iteración.
- **Aplicación:** `next build` reporta tamaño de bundles por ruta; Lighthouse sobre las páginas de mayor tráfico (dashboard alumno y padre) con objetivo ≥ 90 en rendimiento y accesibilidad.
- **Seguridad operativa:** revisión de secretos (ninguna clave en el repositorio; `.env.local` fuera de Git), rotación de claves Supabase/Gemini, y auditoría de infraestructura en la línea [CE03](../Infraestructura/entregable2-imp.md).

**Plan de mejora y evolución:**

| Horizonte | Mejora | Justificación |
|---|---|---|
| Corto plazo | Cerrar DT-01 y DT-02; completar evidencias E2E | Base de calidad medible |
| Mediano plazo | PWA con notificaciones push para padres; pasarela de pago (Culqi/Niubiz) | Valor directo al módulo Padres |
| Mediano plazo | Realtime para duelos de conocimiento (Supabase Realtime) | Gamificación de primaria |
| Largo plazo | Multi-tenancy completo (varias academias por instancia) | Modelo SaaS del manual de marca |

### Anexos

> 📎 Pendiente: reportes de pruebas, capturas del pipeline, evidencias de revisión técnica (PRs) y resultados de auditoría (Advisors/Lighthouse).

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia en este documento |
|---|---|
| Cobertura y calidad de pruebas | Sección 1 (estrategia por nivel + casos TC-01…TC-06) |
| Automatización (CI/CD) | Sección 2 (pipeline completo con despliegue a EC2) |
| Uso de métricas y evaluación | Sección 3 (tabla de métricas con objetivos) |
| Gestión técnica del desarrollo | Sección 3 (revisiones, registro de deuda técnica priorizada) |
| Auditoría técnica del sistema | Sección 4 (BD, aplicación, seguridad operativa) |
| Propuesta de mejora continua | Sección 4 (plan por horizontes basado en evidencia) |
