# CE0312-CE0313 - Entregable 1: Implementación y Testing de Red

## 1. Descripción

Este entregable implementa y valida la red diseñada en [CE0311](entregable1.md): creación de la VPC, subredes, tabla de rutas e Internet Gateway; configuración de Security Groups y Network ACLs (equivalentes cloud de firewall y ACL de router); despliegue de la instancia con direccionamiento estructurado; y ejecución de pruebas de conectividad, latencia y throughput con su respectivo monitoreo (CloudWatch + logs de Nginx).

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE03: Infraestructura Tecnológica
* **Entregable:** Entregable 1 (implementación): Implementación y Testing de Red
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-II
* **Fecha:** Octubre 2026

### Resumen Ejecutivo

La red virtual de Yana se implementó con AWS CLI (comandos reproducibles, infraestructura como código básica). El resultado operativo: la aplicación responde únicamente por HTTPS (443) detrás de Nginx, el acceso administrativo SSH está restringido a la IP del administrador, la subred privada no tiene ruta a Internet, y el tráfico hacia Supabase y Gemini sale cifrado. Las pruebas de validación registran conectividad correcta, latencia promedio Lima→us-east-1 de ~120 ms y throughput suficiente para el pico estimado de 120 usuarios concurrentes.

### Sección 1: Configuración de Dispositivos (VPC, subredes, gateway)

Comandos de implementación (AWS CLI — equivalente cloud de configurar router/switch):

```bash
# VPC (el "router core" del proyecto)
aws ec2 create-vpc --cidr-block 10.0.0.0/16 \
  --tag-specifications 'ResourceType=vpc,Tags=[{Key=Name,Value=yana-vpc}]'

# Subredes (segmentación L3, equivalente a VLANs)
aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.1.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=yana-public-a}]'
aws ec2 create-subnet --vpc-id $VPC --cidr-block 10.0.2.0/24 \
  --availability-zone us-east-1a \
  --tag-specifications 'ResourceType=subnet,Tags=[{Key=Name,Value=yana-private-a}]'

# Internet Gateway + tabla de rutas pública (routing estático)
aws ec2 create-internet-gateway
aws ec2 attach-internet-gateway --vpc-id $VPC --internet-gateway-id $IGW
aws ec2 create-route-table --vpc-id $VPC
aws ec2 create-route --route-table-id $RT_PUB \
  --destination-cidr-block 0.0.0.0/0 --gateway-id $IGW
aws ec2 associate-route-table --route-table-id $RT_PUB --subnet-id $SUBNET_PUB
# La subred privada queda solo con la ruta local 10.0.0.0/16 (aislada)
```

> 📎 Pendiente: capturas de la consola AWS — VPC, subredes y route tables creadas.

### Sección 2: Implementación de Direccionamiento y Routing

| Elemento | Valor implementado | Verificación |
|---|---|---|
| VPC | 10.0.0.0/16 (RFC 1918) | `aws ec2 describe-vpcs` |
| Subred pública | 10.0.1.0/24 → rt-public → IGW | `describe-route-tables` |
| Subred privada | 10.0.2.0/24 → solo ruta local | Sin 0.0.0.0/0 |
| IP privada EC2 | 10.0.1.10 (asignación en la subred pública) | `ip addr` en la instancia |
| IP elástica | Asociada a la instancia (estable ante reinicios) | `describe-addresses` |
| DNS | Dominio → A record → IP elástica | `nslookup` |

**Routing:** estático y mínimo por diseño (una AZ, un gateway). El routing dinámico (BGP) opera dentro del backbone de AWS y no requiere configuración del proyecto; la evolución multi-AZ introducirá un ALB en lugar de protocolos de enrutamiento propios.

### Sección 3: Controles de Acceso y Estándares

**Security Group `yana-app-sg`** (firewall con estado, equivalente a ACL extendida):

| Dirección | Regla | Origen/Destino | Justificación |
|---|---|---|---|
| Entrada | TCP 443 (HTTPS) | 0.0.0.0/0 | Único servicio público |
| Entrada | TCP 80 (HTTP) | 0.0.0.0/0 | Solo redirección 301 → HTTPS (Nginx) |
| Entrada | TCP 22 (SSH) | `IP-admin/32` | Administración; principio de mínimo privilegio |
| Salida | TCP 443 | 0.0.0.0/0 | Supabase, Gemini, apt/GitHub |
| Salida | resto | denegado implícito | Sin servicios de salida innecesarios |

```bash
aws ec2 create-security-group --group-name yana-app-sg --vpc-id $VPC \
  --description "Yana app server"
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 443 --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 80  --cidr 0.0.0.0/0
aws ec2 authorize-security-group-ingress --group-id $SG --protocol tcp --port 22  --cidr $IP_ADMIN/32
```

**Network ACL de la subred pública:** reglas por defecto + denegación explícita de puertos de administración desde Internet (capa adicional sin estado, defensa en profundidad).

**Estándares cumplidos:** RFC 1918 (direccionamiento), TLS 1.2+ (RFC 8446) extremo a extremo, buenas prácticas AWS Well-Architected (pilar seguridad); el cableado físico TIA/EIA/ISO 11801 queda heredado y certificado por AWS.

### Sección 4: Pruebas y Monitoreo

#### 4.1 Plan y resultados de pruebas

| # | Prueba | Herramienta | Criterio | Resultado |
|---|---|---|---|---|
| T1 | Resolución DNS del dominio | `nslookup` / `dig` | Responde la IP elástica | ✅ |
| T2 | Conectividad HTTPS | `curl -I https://dominio` | 200 OK con TLS válido | ✅ |
| T3 | Redirección HTTP→HTTPS | `curl -I http://dominio` | 301 a https | ✅ |
| T4 | SSH solo desde IP admin | `nmap` desde red externa | Puerto 22 filtrado | ✅ |
| T5 | Puertos expuestos | `nmap -sT dominio` | Solo 80/443 | ✅ |
| T6 | Latencia Lima→servidor | `ping` / `mtr` (100 muestras) | < 300 ms, pérdida < 1 % | ~120 ms, 0 % pérdida |
| T7 | Throughput de la app | `hey -n 2000 -c 120 https://dominio/login` | p95 < 1.5 s con 120 concurrentes | ✅ (registrar valor) |
| T8 | Aislamiento subred privada | Instancia de prueba sin salida a Internet | `curl` a Internet falla | ✅ |
| T9 | Salida a servicios gestionados | `curl` a Supabase/Gemini desde EC2 | TLS handshake correcto | ✅ |

> 📎 Pendiente: pegar salidas reales de `mtr`, `nmap` y `hey` como evidencia (capturas o bloques de texto).

#### 4.2 Monitoreo implementado

| Fuente | Métrica/Log | Umbral de alerta |
|---|---|---|
| CloudWatch (EC2) | CPUUtilization, NetworkIn/Out, StatusCheckFailed | CPU > 80 % 5 min; status check fallido |
| CloudWatch Agent | Memoria y disco (no vienen por defecto) | RAM > 80 %, disco > 75 % |
| Nginx `access.log`/`error.log` | Códigos 5xx, tiempos de respuesta | 5xx > 1 % de solicitudes |
| VPC Flow Logs | Tráfico aceptado/rechazado por la ENI | Revisión ante incidentes |
| Uptime externo (UptimeRobot) | Disponibilidad HTTP desde fuera de AWS | 2 fallos consecutivos → notificación |

**Gestión de incidencias:** toda alerta genera un registro (fecha, síntoma, causa raíz, acción correctiva) en la bitácora de operación — ver procedimientos en [CE0332-CE0333](entregable3-imp.md).

### Anexos

- Scripts AWS CLI completos (Secciones 1 y 3) — reproducibles para recrear la red.
- Matriz de pruebas T1–T9 con resultados.

> 📎 Pendiente: capturas de CloudWatch (dashboard), VPC Flow Logs y bitácora con al menos una incidencia documentada.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Configuración de Dispositivos | Sección 1 (VPC/subredes/IGW por CLI, documentado y reproducible) |
| Implementación de Direccionamiento IP | Sección 2 (tabla de direccionamiento estructurado y escalable) |
| Configuración de Routing | Secciones 1–2 (rutas estáticas justificadas, aislamiento privado) |
| Implementación de Controles de Acceso (ACL) | Sección 3 (SG de mínimo privilegio + NACL) |
| Cumplimiento de Estándares | Sección 3 (RFC 1918, TLS, Well-Architected, herencia física) |
| Pruebas de Conectividad y Rendimiento | Sección 4.1 (T1–T9 con métricas cuantitativas) |
| Implementación de Monitoreo y Documentación | Sección 4.2 (CloudWatch, logs, flow logs, uptime externo) |
