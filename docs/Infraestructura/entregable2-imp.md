# CE0322-CE0324 - Entregable 2: Implementación, Monitoreo y Ética de Seguridad

## 1. Descripción

Este entregable implementa los controles planificados en [CE0321](entregable2.md) sobre la infraestructura de **Yana**: controles técnicos (IAM, cifrado, firewall, backups) con principio de mínimo privilegio, gestión de parches y plan de continuidad (CE0322); KPIs de seguridad, registro/auditoría y evaluación de vulnerabilidades con mejora continua (CE0323); y el análisis ético según el Código de Ética de la ACM, con énfasis en la protección de datos de menores (CE0324).

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE03: Infraestructura Tecnológica
* **Entregable:** Entregable 2 (implementación): Implementación, Monitoreo y Ética de Seguridad
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-II
* **Fecha:** Octubre 2026

### Resumen Ejecutivo

Los controles se implementaron priorizando los riesgos críticos y altos de la matriz ISO 27005 (R1 fuga de datos, R2 cuenta AWS, R3 acceso SSH): MFA y usuario IAM de mínimo privilegio para operar AWS; SSH endurecido (solo clave pública, IP restringida, fail2ban); TLS 1.2+ con renovación automática de certificados; cifrado en reposo en EBS y Supabase; RLS auditada en el 100 % de las tablas; parches de seguridad automáticos; y respaldos diarios en dos planos (snapshot de la instancia y backup/export de la base de datos) con prueba de restauración.

El monitoreo se consolidó en KPIs medibles revisados mensualmente, y la evaluación de vulnerabilidades combina escaneo externo (nmap), Advisors de Supabase y npm audit. El análisis ético ACM concluye que el tratamiento de datos de menores es proporcional, minimizado y transparente para las familias.

### Sección 1: Implementación de Controles Técnicos

#### 1.1 IAM y mínimo privilegio (mitiga R2)

- Cuenta root de AWS: MFA activado, sin access keys, solo para facturación.
- Usuario IAM `yana-admin` con política restringida a EC2/VPC/CloudWatch del proyecto; MFA obligatorio.
- La instancia EC2 usa un **IAM Role** (no credenciales embebidas) para escribir métricas/logs en CloudWatch.
- En la aplicación: la clave `service_role` de Supabase solo existe en el servidor; el navegador opera con clave `anon` sujeta a RLS (mínimo privilegio hasta la fila).

#### 1.2 Endurecimiento del servidor (mitiga R3, R5)

```bash
# SSH: solo clave pública, sin root, IP restringida (SG) + fail2ban
sudo sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo sed -i 's/#PermitRootLogin prohibit-password/PermitRootLogin no/' /etc/ssh/sshd_config
sudo apt install -y fail2ban ufw

# UFW como firewall de host (redundante al Security Group: defensa en profundidad)
sudo ufw default deny incoming && sudo ufw allow 22,80,443/tcp && sudo ufw enable
```

#### 1.3 Cifrado (mitiga R1, R4)

| Ámbito | Control implementado |
|---|---|
| Tránsito usuarios↔app | TLS 1.2+ (Let's Encrypt + certbot con renovación automática); HSTS en Nginx |
| Tránsito app↔SaaS | TLS hacia Supabase y Gemini (verificación de certificados por defecto) |
| Reposo (cómputo) | Volumen EBS cifrado AES-256 (KMS) |
| Reposo (datos) | Cifrado at-rest gestionado por Supabase |
| Sesiones | Cookies httpOnly/secure gestionadas por `@supabase/ssr` |

#### 1.4 Backups (mitiga R5, R10)

- Snapshots EBS diarios vía Data Lifecycle Manager (retención 7 días) + AMI dorada semanal.
- Backups automáticos de Supabase + export lógico semanal (`pg_dump`) copiado a S3.
- **Prueba de restauración trimestral documentada** (restaurar snapshot en instancia temporal y levantar la app).

### Sección 2: Gestión de Parches y Planes de Continuidad

**Parches:**

```bash
sudo apt install -y unattended-upgrades
sudo dpkg-reconfigure -plow unattended-upgrades   # seguridad: automático diario
```

- SO: actualizaciones de seguridad automáticas; ventana mensual para el resto.
- Aplicación: dependencias revisadas con `npm audit` en cada build del pipeline CI/CD.
- Servicios gestionados: parchado por el proveedor (responsabilidad compartida).

**Plan de continuidad (BCP/DRP):**

| Escenario | RTO | RPO | Procedimiento |
|---|---|---|---|
| Caída del proceso Node | < 5 min | 0 | systemd reinicia automáticamente; alerta CloudWatch |
| Falla de la instancia EC2 | < 30 min | 0 datos (BD externa) | Lanzar AMI dorada, re-asociar IP elástica |
| Corrupción del volumen | < 1 h | 24 h (config) / 0 (datos de negocio) | Restaurar último snapshot |
| Incidente en Supabase | según proveedor | 24 h (export propio) | Activar comunicación a usuarios; restaurar export si es catastrófico |
| Compromiso de seguridad | contención < 2 h | — | Aislar (SG deny-all), rotar secretos, análisis forense con Flow Logs/CloudTrail, notificar a dirección |

### Sección 3: Monitoreo y Mejora (CE0323)

**KPIs de seguridad (revisión mensual):**

| KPI | Meta | Fuente |
|---|---|---|
| Disponibilidad mensual del servicio | ≥ 99.5 % | UptimeRobot |
| Parches de seguridad pendientes (SO) | 0 críticos > 7 días | unattended-upgrades / apt |
| Intentos SSH bloqueados | Registrado y en tendencia | fail2ban / auth.log |
| Hallazgos críticos de Advisors (BD) | 0 | Supabase Advisors |
| Vulnerabilidades altas en dependencias | 0 en producción | `npm audit` en CI |
| Backups exitosos | 30/30 días | DLM + Supabase |
| Prueba de restauración | 1/trimestre exitosa | Bitácora |
| Incidentes con datos personales | 0 | Registro de incidentes |

**Registro y auditoría:** CloudTrail (acciones en la cuenta AWS), VPC Flow Logs (tráfico), auth.log/fail2ban (accesos al host), logs de Supabase (Auth y Postgres), `ai_token_usage` (uso de IA). Retención mínima 90 días.

**Evaluación de vulnerabilidades:** escaneo externo `nmap` mensual (solo 80/443 visibles), Advisors de Supabase por iteración, `npm audit` por build. Cada hallazgo entra al registro con severidad, responsable y fecha de cierre — el ciclo de mejora continua (Plan-Do-Check-Act) queda evidenciado en la bitácora.

### Sección 4: Ética ACM (CE0324)

Análisis según el Código de Ética y Conducta Profesional de la ACM:

| Principio ACM | Aplicación en Yana |
|---|---|
| 1.2 Evitar el daño | Los datos de rendimiento de menores solo son visibles para su docente, su tutor legal y la dirección; las alertas de rendimiento buscan intervención temprana, no estigmatización |
| 1.6 Respetar la privacidad | Minimización de datos (solo lo necesario para operar); RLS al 100 %; sin venta ni cesión de datos; los materiales enviados a Gemini son contenido educativo, no datos personales de alumnos |
| 1.7 Respetar la confidencialidad | Secretos gestionados (Sección 1.1); acceso administrativo restringido y auditado |
| 2.5 Evaluación exhaustiva de riesgos | Matriz ISO 27005 (CE0321) mantenida por semestre |
| 2.9 Sistemas robustos y seguros | Defensa en profundidad: SG + NACL + UFW + TLS + RLS + backups probados |
| 3.1 El bien público como prioridad | La plataforma reduce brechas: los padres sin tiempo de acercarse a la academia acceden a la misma información |

**Cumplimiento normativo (Perú):** Ley N.° 29733 de Protección de Datos Personales — la academia actúa como titular del banco de datos; consentimiento informado en la matrícula; derechos ARCO canalizados por el administrador. **Impacto social y legal:** el análisis concluye que el mayor riesgo ético es la exposición indebida de datos de menores; todos los controles críticos (R1) se orientan a ese riesgo.

### Anexos

> 📎 Pendiente: capturas de MFA/IAM, configuración fail2ban/UFW, certificado TLS (SSL Labs A), política DLM, reporte nmap, bitácora con un ciclo completo de mejora, y formato de consentimiento informado usado en la matrícula.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Implementación de Controles Técnicos (IAM, Cifrado) | Sección 1 (IAM/MFA, TLS, EBS/at-rest, backups) |
| Aplicación de Mínimo Privilegio | Sección 1.1 (root→IAM→role→RLS, en todas las capas) |
| Gestión de Parches y Actualizaciones | Sección 2 (unattended-upgrades + npm audit en CI) |
| Implementación de Planes de Continuidad | Sección 2 (tabla RTO/RPO por escenario) |
| Definición de KPIs de Seguridad | Sección 3 (8 KPIs cuantitativos con meta y fuente) |
| Implementación de Registro y Auditoría | Sección 3 (CloudTrail, Flow Logs, auth.log, Supabase) |
| Evaluación de Vulnerabilidades y Mejoras | Sección 3 (nmap + Advisors + npm audit, ciclo PDCA) |
| Integración Ética ACM | Sección 4 (principios ACM + Ley 29733 + impacto social) |
