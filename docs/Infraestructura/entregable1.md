# CE0311 - Entregable 1: Diseño de Red

## 1. Descripción

Este entregable diseña la red que soporta a **Yana** en la nube de AWS: levantamiento de requerimientos técnicos y de negocio de la Academia SERUNA, diseño de la topología lógica y física (VPC, subredes pública y privada, gateway de Internet), segmentación mediante subredes y Security Groups (equivalentes cloud de VLAN/DMZ/ACL), incorporación de redundancia y cumplimiento de estándares internacionales de conectividad.

## 2. Plantilla del Producto

### Portada

* **Título del Proyecto:** Yana — Copiloto de Aprendizaje y Enseñanza
* **Línea de Evaluación:** CE03: Infraestructura Tecnológica
* **Entregable:** Entregable 1: Diseño de Red
* **Responsable:** Romel Gutierrez
* **Semestre:** 2026-I
* **Fecha:** Junio 2026

### Resumen Ejecutivo

Yana atiende a ~200 alumnos, sus padres, ~15 docentes y el personal administrativo de la Academia SERUNA a través de Internet. En lugar de una red física on-premise, se diseñó una **red virtual en AWS (VPC)** que aplica los mismos principios de ingeniería de redes: direccionamiento IP estructurado, segmentación por zonas de confianza, control de tráfico por listas de reglas, redundancia y monitoreo.

El diseño define una VPC `10.0.0.0/16` en la región `us-east-1` con una **subred pública** (DMZ) que aloja la instancia EC2 con Nginx/Next.js expuesta solo por HTTPS, y una **subred privada** reservada para servicios internos futuros (base de datos autogestionada, workers). Los servicios de datos e IA (Supabase, Gemini) se consumen como SaaS externos cifrados con TLS. La segmentación se implementa con Security Groups de mínimo privilegio y Network ACLs, cumpliendo el modelo de defensa en profundidad.

### Sección 1: Levantamiento de Requerimientos

#### 1.1 Requerimientos de negocio

| ID | Requerimiento | Origen |
|---|---|---|
| RN-NET-01 | Acceso web 24/7 para padres y alumnos desde cualquier red (casa, móvil) | Dirección de la academia |
| RN-NET-02 | Presupuesto de operación bajo y predecible (una academia pequeña) | Dueño |
| RN-NET-03 | Protección de datos de menores de edad (Ley N.° 29733) | Legal / ética ACM |
| RN-NET-04 | Disponibilidad objetivo 99.5 % mensual (≈3.6 h de indisponibilidad tolerada) | SLA interno (CE0333) |
| RN-NET-05 | Capacidad de crecer a más sedes/academias sin rediseño (SaaS) | Visión Yana |

#### 1.2 Requerimientos técnicos

| ID | Requerimiento | Dimensionamiento |
|---|---|---|
| RT-NET-01 | Usuarios concurrentes pico | ~120 (tarde/noche: alumnos + padres tras clases) |
| RT-NET-02 | Ancho de banda estimado | Páginas RSC ~200 KB + archivos por Supabase Storage (no pasan por EC2) → 10–20 Mbps sostenidos en el servidor |
| RT-NET-03 | Latencia aceptable | < 300 ms desde Perú a `us-east-1` (típico: 90–150 ms) |
| RT-NET-04 | Protocolos | HTTPS (443) exclusivo para usuarios; SSH (22) restringido a IP de administración |
| RT-NET-05 | Salidas externas | Supabase (TLS 443), Gemini API (TLS 443), repositorios apt/GitHub |

### Sección 2: Diseño de Topología

#### 2.1 Topología lógica

![topologia-logica](../img/topologia-logica.png)

```mermaid
flowchart TB
  U[Usuarios: alumnos · padres · docentes · admin<br/>navegador / PWA] -->|HTTPS 443| IGW

  subgraph AWS["AWS us-east-1 — VPC yana-vpc 10.0.0.0/16"]
    IGW[Internet Gateway]
    subgraph PUB["Subred pública 10.0.1.0/24 — DMZ"]
      EC2[EC2 yana-app<br/>Nginx 443 → Next.js 3000<br/>IP elástica]
    end
    subgraph PRIV["Subred privada 10.0.2.0/24 — interna (reservada)"]
      FUT[Futuro: BD autogestionada / workers / caché]
    end
    IGW --> EC2
    EC2 -.tráfico interno .-> FUT
  end

  EC2 -->|TLS 443| SB[(Supabase Cloud<br/>PostgreSQL · Auth · Storage)]
  EC2 -->|TLS 443| GM[Google Gemini API]
  ADM[Administrador<br/>IP fija autorizada] -->|SSH 22| EC2
```

#### 2.2 Plan de direccionamiento (subnetting)

| Red | CIDR | Hosts útiles | Propósito |
|---|---|---|---|
| VPC `yana-vpc` | 10.0.0.0/16 | 65 534 | Espacio total del proyecto |
| Subred pública `yana-public-a` | 10.0.1.0/24 | 251 | DMZ: EC2 con IP elástica (AZ us-east-1a) |
| Subred privada `yana-private-a` | 10.0.2.0/24 | 251 | Servicios internos sin ruta a Internet (AZ us-east-1a) |
| Reservas de crecimiento | 10.0.3.0/24 – 10.0.10.0/24 | — | Segunda AZ, más academias (multi-tenant), entornos de prueba |

**Equivalencias con redes tradicionales:** las subredes cumplen el rol de **VLANs** (dominios de segmentación L3), la subred pública actúa como **DMZ**, los **Security Groups** son firewalls con estado por instancia y las **Network ACLs** son listas de control sin estado por subred.

![plan-de-direccionamiento](../img/plan-de-direccionamiento.png)

#### 2.3 Tabla de rutas

| Tabla | Asociada a | Destino | Objetivo |
|---|---|---|---|
| rt-public | yana-public-a | 10.0.0.0/16 → local · 0.0.0.0/0 → IGW | Salida/entrada a Internet |
| rt-private | yana-private-a | 10.0.0.0/16 → local | Sin ruta a Internet (aislamiento) |

![tabla-de-rutas](../img/tabla-de-rutas.png)

### Sección 3: Incorporación de Redundancia

| Mecanismo | Diseño | Análisis de fallo |
|---|---|---|
| IP elástica | La IP pública sobrevive a reinicios/reemplazo de instancia | Falla la instancia → se re-asocia la EIP a una nueva en minutos |
| Snapshots EBS diarios | Respaldo del volumen raíz automatizado (Data Lifecycle Manager) | Corrupción de disco → restauración a último snapshot (RPO 24 h) |
| AMI dorada | Imagen de la instancia configurada (Nginx + Node + app) | Recreación completa en otra AZ en < 30 min (RTO) |
| Datos desacoplados | La BD y archivos viven en Supabase (respaldo propio, multi-AZ del proveedor) | La pérdida de la EC2 **no pierde datos** de negocio |
| Diseño multi-AZ preparado | Subredes reservadas en `us-east-1b` + ALB documentado como evolución | Crecimiento → HA activa sin re-arquitectura |

Este nivel de redundancia es deliberadamente proporcional al SLA objetivo (99.5 %) y al presupuesto de la academia (ver trade-offs en [Software E5](../Software/entregable5.md)).

### Sección 4: Cumplimiento de Estándares

| Estándar | Aplicación en el diseño |
|---|---|
| IEEE 802.3 / 802.11 | Capa de acceso de los usuarios (redes domésticas/móviles) y del lado AWS (infraestructura física del proveedor certificada) |
| TIA/EIA-568 · ISO/IEC 11801 | Cableado estructurado del centro de datos: heredado del cumplimiento certificado de AWS (informes de conformidad del Uptime Institute/ISO del proveedor) |
| RFC 1918 | Direccionamiento privado 10.0.0.0/16 |
| TLS 1.2+ (RFC 8446) | Todo el tráfico usuario↔EC2 y EC2↔SaaS |
| AWS Well-Architected (pilar de fiabilidad y seguridad) | Subredes por zona de confianza, mínimo privilegio, IaC reproducible |
| Código de ética ACM | El diseño minimiza exposición de datos de menores: un solo punto de entrada HTTPS, sin servicios innecesarios expuestos |

### Anexos

- Diagrama detallado de topología (Sección 2.1) y plan de direccionamiento (2.2).
- Lista completa de requerimientos (Sección 1).
- Diseño de reglas de firewall: ver [Entregable 1 — Implementación](entregable1-imp.md).

> 📎 Pendiente: exportar el diagrama también en Draw.io para la carpeta de anexos de la sustentación.

## 3. Rúbrica de Evaluación

| Criterio oficial | Dónde se evidencia |
|---|---|
| Levantamiento de Requerimientos | Sección 1 (negocio + técnicos con dimensionamiento) |
| Diseño de Topología Lógica y Física | Sección 2 (diagrama, subnetting, tablas de rutas) |
| Aplicación de Segmentación (VLAN, DMZ, Subnetting) | Sección 2.2 (subred pública=DMZ, privada=interna, equivalencias) |
| Incorporación de Redundancia y Alta Disponibilidad | Sección 3 (tabla mecanismo/fallo con RPO/RTO) |
| Cumplimiento de Estándares Internacionales | Sección 4 |
| Calidad Documental y Ética | Documento estructurado + consideración ACM en Sección 4 |
