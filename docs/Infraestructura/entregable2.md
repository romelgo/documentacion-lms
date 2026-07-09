# CE0321 - Entregable 2: Planificación de Seguridad

## 1. Descripción

Este entregable planifica la seguridad de la información de **Yana**: identifica y clasifica los activos críticos de la plataforma y de la Academia SERUNA, realiza el análisis de riesgos según ISO/IEC 27005 y NIST SP 800-30, define las políticas de seguridad aplicables (con énfasis en datos personales de menores, Ley N.° 29733) y establece roles y responsabilidades mediante una matriz RACI.

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE03: Infraestructura Tecnológica
* **Entregable:** Entregable 2: Planificación de Seguridad
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-I
* **Fecha:** Junio 2026

### Resumen Ejecutivo

El activo más sensible de Yana son los **datos personales y académicos de menores de edad**: identidad (nombre, DNI, fecha de nacimiento), rendimiento (notas, asistencia, alertas) y la situación económica de sus familias (pensiones, morosidad). Un incidente no solo interrumpiría la operación: dañaría la confianza de las familias y expondría a la academia a responsabilidad legal.

La planificación adopta un enfoque de riesgo (ISO 27005/NIST): se inventarían y clasifican 10 activos críticos, se evalúan las amenazas por impacto × probabilidad y se priorizan los riesgos que guían los controles del semestre 2 (CE0322): mínimo privilegio en IAM y base de datos (RLS), cifrado en tránsito y reposo, gestión de parches, respaldos verificados y monitoreo. Se definen 6 políticas de seguridad y una matriz RACI que asigna responsabilidades entre el administrador de la plataforma, la dirección de la academia y los proveedores gestionados (AWS, Supabase, Google).

### Sección 1: Identificación de Activos Críticos

| # | Activo | Tipo | Clasificación | Custodio |
|---|---|---|---|---|
| A1 | Datos personales de alumnos (nombre, DNI, nacimiento) | Información | **Crítico / Personal** | Supabase (BD `profiles`) |
| A2 | Notas, asistencia y alertas de rendimiento | Información | **Crítico / Personal** | Supabase |
| A3 | Datos financieros (pensiones, pagos, morosidad, gastos) | Información | **Crítico / Confidencial** | Supabase |
| A4 | Credenciales y sesiones (Supabase Auth, JWT) | Información | Crítico | Supabase Auth |
| A5 | Claves de API y secretos (service_role, Gemini, SSH) | Información | Crítico | EC2 `.env.local` / GitHub Secrets |
| A6 | Instancia EC2 (app en producción) | Infraestructura | Alto | AWS / administrador |
| A7 | Materiales educativos de docentes (PDFs, recursos) | Información | Medio | Supabase Storage / Gemini File API |
| A8 | Código fuente del sistema | Software | Alto | GitHub |
| A9 | Cuenta AWS (root/IAM) | Servicio | Crítico | Administrador |
| A10 | Dominio y certificado TLS | Servicio | Alto | Registrador / Let's Encrypt |

### Sección 2: Análisis de Riesgos (ISO 27005 / NIST)

Escalas: Impacto y Probabilidad 1–5. Riesgo = I × P (crítico ≥ 15, alto 10–14, medio 5–9, bajo < 5).

| ID | Amenaza | Vulnerabilidad explotable | Activo | I | P | Riesgo | Tratamiento |
|---|---|---|---|---|---|---|---|
| R1 | Fuga de datos de menores | Política RLS mal escrita o clave service_role expuesta | A1–A3 | 5 | 3 | **15 Crítico** | Mitigar: RLS auditada por tabla, secretos fuera del repo, Advisors |
| R2 | Compromiso de la cuenta AWS | Root sin MFA, credenciales filtradas | A9 | 5 | 2 | 10 Alto | Mitigar: MFA, usuario IAM con mínimo privilegio, sin claves root |
| R3 | Acceso SSH no autorizado a EC2 | Puerto 22 abierto al mundo, claves débiles | A6 | 4 | 3 | 12 Alto | Mitigar: SG restringido a IP admin, solo clave pública, fail2ban |
| R4 | Secuestro de sesión / suplantación | XSS o robo de JWT | A4 | 4 | 2 | 8 Medio | Mitigar: cookies httpOnly de @supabase/ssr, CSP, HTTPS estricto |
| R5 | Ransomware / pérdida del servidor | Parches desactualizados en Ubuntu | A6 | 4 | 2 | 8 Medio | Mitigar: unattended-upgrades, snapshots diarios, AMI dorada |
| R6 | Interrupción del proveedor (Supabase/Gemini) | Dependencia SaaS | A1–A3, A7 | 3 | 2 | 6 Medio | Aceptar/Transferir: SLA del proveedor, backups exportados |
| R7 | Abuso de la IA (prompt injection en fuentes) | Contenido malicioso en PDFs subidos | A7 | 2 | 3 | 6 Medio | Mitigar: RAG restringido, sin acciones automáticas desde respuestas |
| R8 | Costos descontrolados de IA (denegación económica) | Sin límites de uso | A5 | 3 | 3 | 9 Medio | Mitigar: registro `ai_token_usage`, alertas de presupuesto |
| R9 | Pérdida de disponibilidad por pico de tráfico | Instancia única | A6 | 2 | 3 | 6 Medio | Aceptar: SLA 99.5 %; plan de escala vertical/multi-AZ documentado |
| R10 | Error humano administrativo (borrado de datos) | Acceso directo a BD sin control de cambios | A1–A3 | 4 | 2 | 8 Medio | Mitigar: migraciones versionadas, backups, auditoría |

**Matriz de calor (resumen):**

| P \ I | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|
| **5** | | | | | |
| **4** | | | | | |
| **3** | | R7 | R8, R9 | R3 | **R1** |
| **2** | | | R6 | R4, R5, R10 | R2 |
| **1** | | | | | |

### Sección 3: Políticas de Seguridad

| # | Política | Contenido esencial |
|---|---|---|
| P1 | **Control de acceso** | Mínimo privilegio en tres capas: rol de aplicación (middleware) → RLS por fila → IAM/SSH en infraestructura. Nadie usa la cuenta root de AWS para operar. |
| P2 | **Protección de datos personales (Ley 29733)** | Se recolecta el mínimo necesario; los datos de menores nunca salen de Supabase/AWS salvo fuentes educativas hacia Gemini; derecho de acceso/rectificación gestionado por el admin. |
| P3 | **Gestión de secretos** | Claves solo en `.env.local` (servidor) y GitHub Secrets; rotación semestral o ante sospecha; prohibido en el repositorio. |
| P4 | **Cifrado** | TLS 1.2+ en todo tránsito; cifrado en reposo en EBS (AES-256) y en Supabase; sin protocolos legados. |
| P5 | **Respaldo y recuperación** | Snapshots EBS diarios (retención 7), backups Supabase diarios + export semanal `pg_dump`; prueba de restauración cada trimestre. |
| P6 | **Gestión de cambios y parches** | Actualizaciones de seguridad automáticas (unattended-upgrades); cambios de app solo vía pipeline CI/CD; migraciones de BD versionadas. |

### Sección 4: Roles y Responsabilidades (RACI)

| Actividad | Admin plataforma (Romel) | Dirección academia | AWS | Supabase | |
|---|---|---|---|---|---|
| Gestión IAM/SSH y parches EC2 | **R/A** | I | C | — | |
| Políticas RLS y auditoría de BD | **R/A** | I | — | C | |
| Seguridad física y del hipervisor | I | — | **R/A** | — | |
| Disponibilidad y backup de la BD gestionada | C | I | — | **R/A** | |
| Clasificación de datos y autorización de usuarios | C | **R/A** | — | — | |
| Respuesta a incidentes (detección/contención) | **R** | **A** (comunicación a familias) | C | C | |
| Verificación de restauraciones | **R/A** | I | — | — | |

*(R: responsable, A: aprobador, C: consultado, I: informado. El modelo de responsabilidad compartida del cloud asigna a AWS/Supabase la seguridad "de la nube" y al proyecto la seguridad "en la nube".)*

### Anexos

- Matriz de riesgos completa (Sección 2) — vivirá como registro actualizable cada semestre.
- Referencias: ISO/IEC 27001:2022 (Anexo A), ISO/IEC 27005, NIST SP 800-30/53, Ley N.° 29733 y su reglamento, Código de Ética ACM.

> 📎 Pendiente: acta de aprobación de las políticas por la dirección de la Academia SERUNA.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Identificación de Activos Críticos | Sección 1 (10 activos clasificados con custodio) |
| Análisis de Riesgos (ISO 27005/NIST) | Sección 2 (matriz I×P con tratamiento + mapa de calor) |
| Definición de Políticas de Seguridad | Sección 3 (6 políticas aplicables y verificables) |
| Establecimiento de Roles y Responsabilidades | Sección 4 (RACI con responsabilidad compartida cloud) |
| Calidad Documental y Ética | Estructura completa + Ley 29733 y ACM integradas |
