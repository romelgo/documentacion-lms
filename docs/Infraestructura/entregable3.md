# CE0331 - Entregable 3: Diseño de Centro de Datos

## 1. Descripción

Este entregable diseña el "centro de datos" de **Yana** bajo un modelo cloud: se justifica la arquitectura sobre AWS (equivalencia con los niveles Tier del Uptime Institute), se define el layout lógico (región, zona de disponibilidad, VPC), se dimensiona la capacidad de cómputo, memoria y almacenamiento para ~200 alumnos, y se documenta el esquema híbrido que combina IaaS (EC2) con servicios SaaS gestionados (Supabase, Gemini).

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE03: Infraestructura Tecnológica
* **Entregable:** Entregable 3: Diseño de Centro de Datos
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-I
* **Fecha:** Junio 2026

### Resumen Ejecutivo

Construir un centro de datos físico para una academia de 200 alumnos es económicamente inviable (UPS, climatización, cableado certificado, personal). El diseño de Yana adopta el **centro de datos como servicio**: la plataforma se aloja en la región AWS `us-east-1`, cuyos data centers operan con redundancia de energía, refrigeración y red equivalente a **Tier III+** del Uptime Institute, certificados bajo ISO 27001, SOC 2 y PCI DSS.

Sobre esa base, el proyecto diseña su capa virtual: una instancia EC2 `t3.small` (2 vCPU, 2 GiB) dimensionada para ~120 usuarios concurrentes con Next.js RSC, almacenamiento EBS gp3 de 30 GiB cifrado, y un modelo **cloud híbrido de servicios**: el cómputo de la aplicación en IaaS (control total) y los datos, autenticación, archivos e IA en SaaS (Supabase, Gemini), que ya operan multi-AZ. El diseño incluye la senda de crecimiento: escala vertical (t3.medium), segunda AZ con balanceador y, a largo plazo, contenedores.

### Sección 1: Definición de Arquitectura (Tier I–IV)

**Análisis de necesidad:** el SLA objetivo de Yana es 99.5 % mensual (CE0333). Comparación de opciones:

| Opción | Tier equivalente | Disponibilidad | Costo estimado | Veredicto |
|---|---|---|---|---|
| Servidor local en la academia | Tier I (sin redundancia) | ~99 % con cortes de luz frecuentes | Alto (hardware + UPS + soporte) | ❌ Riesgo y costo |
| Colocation en data center local | Tier II–III | 99.7–99.98 % | Medio-alto (renta mensual + hardware) | ❌ Sobredimensionado |
| **AWS us-east-1 (elegida)** | **Tier III+ equivalente** | 99.99 % de la plataforma física; SLA EC2 99.5 % por instancia | Bajo y elástico (~35 USD/mes) | ✅ Proporcional al SLA |

La redundancia física (N+1 en energía y climatización, múltiples acometidas eléctricas y de fibra) queda **heredada del proveedor** y certificada en sus informes de conformidad; el proyecto concentra su esfuerzo de diseño en la capa lógica, donde sí tiene control.

### Sección 2: Diseño de Layout (lógico)

```mermaid
flowchart TB
  subgraph Region["Región AWS us-east-1"]
    subgraph AZa["Zona de disponibilidad us-east-1a"]
      subgraph VPC["VPC yana-vpc 10.0.0.0/16"]
        subgraph PUB["Subred pública 10.0.1.0/24"]
          EC2["EC2 t3.small — yana-app<br/>Ubuntu 24.04 LTS<br/>Nginx + Node.js 20 + Next.js"]
          EBS[("EBS gp3 30 GiB<br/>cifrado AES-256")]
          EC2 --- EBS
        end
        PRIV["Subred privada 10.0.2.0/24<br/>(reservada)"]
      end
    end
    AZb["us-east-1b — reservada para HA futura"]
    S3[("S3 — copias de exportes<br/>y artefactos de despliegue")]
  end

  SB[("Supabase Cloud (multi-AZ)<br/>PostgreSQL · Auth · Storage")]
  GM["Google Gemini API"]
  EC2 -->|TLS| SB
  EC2 -->|TLS| GM
```

El layout físico (racks, pasillos fríos/calientes, PDUs) es responsabilidad de AWS; el documento lo referencia como *layout heredado certificado* y concentra el detalle en el layout lógico mostrado, que es lo que el proyecto opera.

### Sección 3: Dimensionamiento de Capacidad

**Base de cálculo:** 200 alumnos + 150 padres + 15 docentes + 3 administrativos ≈ 370 cuentas; concurrencia pico estimada 30 % ≈ **120 usuarios**.

| Recurso | Cálculo | Diseño |
|---|---|---|
| CPU | Next.js RSC: ~40–60 req/s por vCPU en páginas típicas; pico estimado 15–25 req/s | 2 vCPU (t3.small, burstable: créditos absorben picos) |
| RAM | Node/Next ~600–900 MB + Nginx + SO ~400 MB | 2 GiB (t3.small); umbral de alerta al 80 % |
| Almacenamiento | SO+app+logs ~12 GiB; los archivos de usuarios van a Supabase Storage (no consumen EBS) | EBS gp3 30 GiB (3000 IOPS base) |
| Red | 10–20 Mbps sostenidos (RT-NET-02) | Hasta 5 Gbps burst de t3 — holgado |
| Base de datos | ~370 cuentas, 33 tablas, decenas de MB/año | Plan gestionado Supabase (escala independiente) |
| IA | Tokens medidos por `ai_token_usage`; modelo Flash de bajo costo | Cuota y alertas de presupuesto en Google AI Studio |

**Proyección de crecimiento:**

| Escenario | Usuarios | Acción |
|---|---|---|
| +1 academia (400 cuentas) | ~740 | Escala vertical a t3.medium (4 GiB) — cambio de tipo, sin re-arquitectura |
| 3–5 academias | ~1 500–2 500 | ALB + 2 instancias en 2 AZ (subredes ya reservadas) |
| SaaS regional | > 5 000 | Contenedores (ECS) + CDN CloudFront |

### Sección 4: Incorporación de Virtualización / Cloud Híbrido

- **Virtualización:** la instancia EC2 corre sobre el hipervisor AWS Nitro; la AMI dorada de Yana funciona como "plantilla de máquina virtual" reproducible (equivalente a un template de VMware).
- **Modelo híbrido de servicios (IaaS + SaaS):**

| Capa | Modelo | Proveedor | Beneficio | Riesgo gestionado |
|---|---|---|---|---|
| Aplicación web | IaaS (EC2) | AWS | Control total del runtime y costo fijo | Parches propios (P6) |
| Base de datos + Auth + Storage | SaaS | Supabase | Multi-AZ, backups, RLS, sin DBA dedicado | Dependencia (R6) mitigada con exportes |
| IA generativa | SaaS | Google Gemini | Sin GPUs propias; pago por token | Costos (R8) medidos en BD |
| CI/CD | SaaS | GitHub Actions | Automatización sin servidores propios | Secretos en GitHub Secrets |

Esta separación permite que la pérdida total del cómputo (EC2) **no comprometa los datos**, y que cada capa escale de forma independiente.

### Anexos

- Cálculos de dimensionamiento (Sección 3) y proyección de crecimiento.
- Diagramas: layout lógico (Sección 2), topología de red ([Entregable 1](entregable1.md)).
- Referencias: Uptime Institute Tier Standard, AWS Well-Architected Framework, informes de conformidad AWS (ISO 27001, SOC).

> 📎 Pendiente: captura de la calculadora de precios AWS con el costo mensual estimado del diseño.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Definición de Arquitectura (Tier I–IV) | Sección 1 (análisis comparativo justificado con Uptime Institute) |
| Diseño de Layout Físico | Sección 2 (layout lógico propio + layout físico heredado certificado) |
| Dimensionamiento de Capacidad | Sección 3 (cálculos CPU/RAM/almacenamiento + proyecciones) |
| Incorporación de Virtualización/Cloud Híbrido | Sección 4 (Nitro/AMI + matriz IaaS/SaaS con beneficios y riesgos) |
| Cumplimiento de Estándares | Secciones 1 y Anexos (Uptime, ISO 27001, Well-Architected) |
| Calidad Documental y Ética | Estructura completa; decisiones proporcionales al presupuesto de la academia |
