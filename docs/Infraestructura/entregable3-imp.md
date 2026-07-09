# CE0332-CE0333 - Entregable 3: Implementación y Control de Centro de Datos

## 1. Descripción

Este entregable implementa y opera el centro de datos lógico diseñado en [CE0331](entregable3.md): configuración del servidor EC2 (Ubuntu + Node.js + Nginx + systemd), servicios implementados (aplicación web, DNS, base de datos gestionada, almacenamiento de archivos), políticas de respaldo, definición de SLA, monitoreo de infraestructura, procedimientos operativos documentados y evaluación de eficiencia (CE0332 y CE0333).

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE03: Infraestructura Tecnológica
* **Entregable:** Entregable 3 (implementación): Implementación y Control de Centro de Datos
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-II
* **Fecha:** Noviembre 2026

### Resumen Ejecutivo

El "centro de datos" operativo de Yana consta de una instancia EC2 `t3.small` con Ubuntu 24.04 LTS que ejecuta la aplicación Next.js detrás de Nginx como reverse proxy TLS, gestionada por systemd para reinicio automático; los servicios de datos (PostgreSQL, Auth, Storage) operan en Supabase y el DNS en el registrador del dominio apuntando a la IP elástica. Los respaldos corren en dos planos (snapshots EBS diarios y backups/exports de la BD), el SLA interno se fijó en 99.5 % mensual con métricas de CloudWatch y verificación externa, y la operación queda documentada en runbooks reproducibles (despliegue, respaldo, restauración, incidentes). La evaluación de eficiencia sustenta que la instancia burstable ajusta el consumo (y el costo/energía) a la carga real de la academia.

### Sección 1: Configuración de Servidores y Servicios

#### 1.1 Aprovisionamiento del servidor

```bash
# Instancia
aws ec2 run-instances --image-id ami-ubuntu-24.04 --instance-type t3.small \
  --subnet-id $SUBNET_PUB --security-group-ids $SG --key-name yana-admin \
  --block-device-mappings 'DeviceName=/dev/sda1,Ebs={VolumeSize=30,VolumeType=gp3,Encrypted=true}' \
  --iam-instance-profile Name=yana-cloudwatch-role

# Software base
sudo apt update && sudo apt install -y nginx nodejs npm certbot python3-certbot-nginx
sudo npm i -g n && sudo n 20   # Node.js 20 LTS
```

#### 1.2 Aplicación como servicio (systemd)

```ini
# /etc/systemd/system/yana.service
[Unit]
Description=Yana Next.js
After=network.target

[Service]
WorkingDirectory=/srv/yana
ExecStart=/usr/local/bin/npm run start
Restart=always
RestartSec=5
EnvironmentFile=/srv/yana/.env.local
User=yana

[Install]
WantedBy=multi-user.target
```

#### 1.3 Nginx como reverse proxy TLS

```nginx
server {
  listen 443 ssl http2;
  server_name yana.example.pe;
  ssl_certificate     /etc/letsencrypt/live/yana.example.pe/fullchain.pem;
  ssl_certificate_key /etc/letsencrypt/live/yana.example.pe/privkey.pem;
  add_header Strict-Transport-Security "max-age=31536000" always;
  location / {
    proxy_pass http://127.0.0.1:3000;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-Proto https;
  }
}
```

#### 1.4 Servicios implementados

| Servicio | Implementación | Equivalente tradicional |
|---|---|---|
| Web (app) | Nginx + Next.js en EC2 | Servidor web + app server |
| DNS | Zona del dominio → A record a IP elástica | Servidor DNS |
| Base de datos | Supabase PostgreSQL (gestionado) | Servidor de BD |
| Directorio/identidad | Supabase Auth (roles en `profiles`) | Active Directory |
| Archivos | Supabase Storage | File server / NAS |
| Certificados | Let's Encrypt + certbot (renovación automática) | PKI interna |

### Sección 2: Implementación de Almacenamiento y Respaldos

| Plano | Tecnología | Redundancia | Política de respaldo |
|---|---|---|---|
| Volumen del servidor | EBS gp3 30 GiB cifrado | Replicación intra-AZ propia de EBS (equivalente funcional a RAID gestionado) | Snapshot diario (DLM), retención 7 días; AMI semanal |
| Datos de negocio | Supabase PostgreSQL | Infraestructura multi-AZ del proveedor | Backup diario del proveedor + `pg_dump` semanal a S3 |
| Archivos de usuarios | Supabase Storage (respaldado sobre almacenamiento de objetos redundante) | Durabilidad del object storage | Incluido en la estrategia del proveedor |
| Exportes y artefactos | S3 (bucket `yana-backups`) | Durabilidad 11 nueves de S3 | Versionado + ciclo de vida 90 días |

La restauración se prueba trimestralmente (runbook RB-03) y quedó validada en la prueba inicial: snapshot → volumen → instancia temporal → app funcional.

### Sección 3: Definición de SLA y Monitoreo

**SLA interno acordado con la Academia SERUNA:**

| Indicador | Compromiso | Medición |
|---|---|---|
| Disponibilidad mensual | ≥ 99.5 % (≤ 3.6 h caídas/mes) | UptimeRobot (verificación externa cada 5 min) |
| Tiempo de respuesta p95 (páginas clave) | < 1.5 s | CloudWatch + logs Nginx |
| RTO (falla de instancia) | < 30 min | Simulacro semestral |
| RPO (datos de negocio) | 0 (BD gestionada) / 24 h (export propio) | Verificación de backups |
| Ventana de mantenimiento | Domingos 22:00–24:00, avisada 48 h antes | Comunicados |
| Soporte | Incidente crítico: respuesta < 1 h en horario académico | Bitácora |

**Monitoreo de infraestructura:**

```mermaid
flowchart LR
  EC2[EC2 yana-app] -->|métricas + logs| CW[CloudWatch<br/>dashboard + alarmas]
  EXT[UptimeRobot<br/>chequeo externo] -->|caída| NOTIF[Email/Telegram admin]
  CW -->|CPU>80% · disco>75% · status check| NOTIF
  SB[Supabase logs/advisors] --> REV[Revisión semanal]
  NG[Nginx access/error log] --> REV
```

### Sección 4: Procedimientos Operativos y Eficiencia

**Runbooks documentados (bitácora de operación):**

| ID | Procedimiento | Contenido |
|---|---|---|
| RB-01 | Despliegue de versión | Vía pipeline CI/CD; rollback = redeploy del commit anterior |
| RB-02 | Respaldo manual pre-cambio | Snapshot bajo demanda + `pg_dump` antes de migraciones |
| RB-03 | Restauración | Snapshot→volumen→instancia; export→BD; verificación funcional |
| RB-04 | Gestión de incidentes | Detectar (alerta) → contener → resolver → registrar causa raíz |
| RB-05 | Renovación de secretos/certificados | Rotación semestral; certbot automático verificado mensualmente |
| RB-06 | Escalamiento vertical | Detener → cambiar tipo de instancia → iniciar (ventana de mantenimiento) |

**Eficiencia energética y de costos:**

- La instancia **burstable t3** consume créditos de CPU proporcionales a la carga real: en horas valle (madrugada) la máquina opera al mínimo — el equivalente cloud de la eficiencia energética de un data center (el PUE de AWS ~1.15 frente a >1.6 de un data center pequeño on-premise).
- Costo mensual estimado: EC2 (~17 USD) + EBS/snapshots (~5 USD) + IP elástica/tráfico (~8 USD) ≈ **30–35 USD/mes**, frente a millones de un Tier III propio — decisión sustentada en el [Business Case](../Gestion/entregable2.md).
- **Disponibilidad medida:** objetivo ≥ 99.5 % verificado con reporte mensual de UptimeRobot.

### Anexos

> 📎 Pendiente: capturas de la instancia en la consola AWS, `systemctl status yana`, dashboard CloudWatch, reporte de disponibilidad UptimeRobot, snapshot/DLM configurado y bitácora con los runbooks ejecutados.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Configuración de Servidores Físicos/Virtuales | Sección 1.1–1.3 (EC2 + systemd + Nginx, reproducible) |
| Implementación de Servicios (AD, DNS, etc.) | Sección 1.4 (web, DNS, BD, identidad, archivos, PKI) |
| Configuración de Almacenamiento (RAID, SAN) | Sección 2 (EBS/objetos con redundancia gestionada + S3) |
| Implementación de Políticas de Respaldo | Sección 2 (dos planos, automatizadas y probadas — RB-03) |
| Definición de SLA | Sección 3 (6 indicadores medibles con compromisos) |
| Implementación de Monitoreo | Sección 3 (CloudWatch + verificación externa + revisión de logs) |
| Documentación de Procedimientos y Eficiencia | Sección 4 (runbooks RB-01…06 + análisis energético/costos) |
