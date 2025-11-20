# 🏗️ Práctica de Computación en la Nube: Arquitecturas Acopladas vs Desacopladas

## 📊 Análisis Comparativo Completo de Costos y Arquitecturas

### 💰 RESUMEN EJECUTIVO DE COSTOS - VISIÓN COMPLETA

| Escenario | Arquitectura Desacoplada | Arquitectura Acoplada | Ahorro |
|-----------|--------------------------|----------------------|--------|
| **BAJO** (100K req/mes) | **$16/año** ($1.33/mes) | **$315/año** ($26.23/mes) | 🟢 **95%** |
| **MEDIO** (1M req/mes) | **$51/año** ($4.25/mes) | **$436/año** ($36.36/mes) | 🟢 **88%** |
| **ALTO** (10M req/mes) | **$401/año** ($33.42/mes) | **$822/año** ($68.51/mes) | 🟢 **51%** |

---

## 🔍 DESGLOSE DETALLADO DE PRECIOS POR RECURSO

### 🚀 **ARQUITECTURA DESACOPLADA - DETALLE DE COSTOS**

#### **🔹 Precios Unitarios Base (us-east-1)**
```bash
SERVICIO                 PRECIO UNITARIO
Lambda Invocations       $0.20 por 1M requests
Lambda Duration          $0.0000166667 por GB-segundo
API Gateway (REST)       $1.00 por 1M requests
DynamoDB Read (RCU)      $0.125 por 1M reads
DynamoDB Write (WCU)     $0.625 por 1M writes
DynamoDB Storage         $0.25 por GB-mes
ECR Storage              $0.10 por GB-mes
```

#### **🔹 Escenario Bajo - 100,000 req/mes**
```bash
COMPONENTE               CÁLCULO MENSUAL                      MENSUAL    ANUAL
Lambda Invocations       100K × ($0.20/1M)                    $0.02      $0.24
Lambda Duration          100K × 0.2s × 0.5GB × $0.0000166667  $0.17      $2.04
API Gateway              100K × ($1.00/1M)                    $0.10      $1.20
DynamoDB Reads           50K × ($0.125/1M)                    $0.006     $0.07
DynamoDB Writes          50K × ($0.625/1M)                    $0.031     $0.37
DynamoDB Storage         1GB × $0.25                          $0.25      $3.00
ECR Storage              10GB × $0.10                         $1.00      $12.00
TOTAL                                                         $1.58      $18.92
```

#### **🔹 Escenario Medio - 1,000,000 req/mes**
```bash
COMPONENTE               CÁLCULO MENSUAL                      MENSUAL    ANUAL
Lambda Invocations       1M × ($0.20/1M)                      $0.20      $2.40
Lambda Duration          1M × 0.2s × 0.5GB × $0.0000166667    $1.67      $20.04
API Gateway              1M × ($1.00/1M)                      $1.00      $12.00
DynamoDB Reads           500K × ($0.125/1M)                   $0.063     $0.75
DynamoDB Writes          500K × ($0.625/1M)                   $0.313     $3.75
DynamoDB Storage         1GB × $0.25                          $0.25      $3.00
ECR Storage              10GB × $0.10                         $1.00      $12.00
TOTAL                                                         $4.50      $53.94
```

#### **🔹 Escenario Alto - 10,000,000 req/mes**
```bash
COMPONENTE               CÁLCULO MENSUAL                      MENSUAL    ANUAL
Lambda Invocations       10M × ($0.20/1M)                     $2.00      $24.00
Lambda Duration          10M × 0.2s × 0.5GB × $0.0000166667   $16.67     $200.04
API Gateway              10M × ($1.00/1M)                     $10.00     $120.00
DynamoDB Reads           5M × ($0.125/1M)                     $0.625     $7.50
DynamoDB Writes          5M × ($0.625/1M)                     $3.125     $37.50
DynamoDB Storage         1GB × $0.25                          $0.25      $3.00
ECR Storage              10GB × $0.10                         $1.00      $12.00
TOTAL                                                         $33.67     $404.04
```

---

### 🐳 **ARQUITECTURA ACOPLADA - DETALLE DE COSTOS**

#### **🔹 Precios Unitarios Base (us-east-1)**
```bash
SERVICIO                 PRECIO UNITARIO
ECS vCPU Fargate         $0.04048 por vCPU-hora
ECS Memory Fargate       $0.004445 por GB-hora
Network Load Balancer    $0.0225 por hora
NLB Processing           $0.006 por GB procesado
API Gateway (REST)       $1.00 por 1M requests
DynamoDB Read (RCU)      $0.125 por 1M reads
DynamoDB Write (WCU)     $0.625 por 1M writes
DynamoDB Storage         $0.25 por GB-mes
ECR Storage              $0.10 por GB-mes
Data Transfer            $0.01 por GB (estimado)
```

#### **🔹 Escenario Bajo - 100,000 req/mes (1 task)**
```bash
COMPONENTE               CÁLCULO MENSUAL                      MENSUAL    ANUAL
ECS vCPU                 1 × 0.25 × $0.04048 × 720h           $7.29      $87.48
ECS Memory               1 × 0.5 × $0.004445 × 720h           $1.60      $19.20
Network Load Balancer    1 × $0.0225 × 720h                   $16.20     $194.40
NLB Processing           1GB × $0.006                         $0.06      $0.72
API Gateway              100K × ($1.00/1M)                    $0.10      $1.20
DynamoDB Reads           50K × ($0.125/1M)                    $0.006     $0.07
DynamoDB Writes          50K × ($0.625/1M)                    $0.031     $0.37
DynamoDB Storage         1GB × $0.25                          $0.25      $3.00
ECR Storage              10GB × $0.10                         $1.00      $12.00
Data Transfer            0.5GB × $0.01                        $0.005     $0.06
TOTAL                                                         $26.54     $318.50
```

#### **🔹 Escenario Medio - 1,000,000 req/mes (2 tasks)**
```bash
COMPONENTE               CÁLCULO MENSUAL                      MENSUAL    ANUAL
ECS vCPU                 2 × 0.25 × $0.04048 × 720h           $14.58     $174.96
ECS Memory               2 × 0.5 × $0.004445 × 720h           $3.20      $38.40
Network Load Balancer    1 × $0.0225 × 720h                   $16.20     $194.40
NLB Processing           2GB × $0.006                         $0.12      $1.44
API Gateway              1M × ($1.00/1M)                      $1.00      $12.00
DynamoDB Reads           500K × ($0.125/1M)                   $0.063     $0.75
DynamoDB Writes          500K × ($0.625/1M)                   $0.313     $3.75
DynamoDB Storage         1GB × $0.25                          $0.25      $3.00
ECR Storage              10GB × $0.10                         $1.00      $12.00
Data Transfer            1GB × $0.01                          $0.01      $0.12
TOTAL                                                         $36.75     $440.82
```

#### **🔹 Escenario Alto - 10,000,000 req/mes (4 tasks)**
```bash
COMPONENTE               CÁLCULO MENSUAL                      MENSUAL    ANUAL
ECS vCPU                 4 × 0.25 × $0.04048 × 720h           $29.16     $349.92
ECS Memory               4 × 0.5 × $0.004445 × 720h           $6.40      $76.80
Network Load Balancer    1 × $0.0225 × 720h                   $16.20     $194.40
NLB Processing           5GB × $0.006                         $0.03      $0.36
API Gateway              10M × ($1.00/1M)                     $10.00     $120.00
DynamoDB Reads           5M × ($0.125/1M)                     $0.625     $7.50
DynamoDB Writes          5M × ($0.625/1M)                     $3.125     $37.50
DynamoDB Storage         1GB × $0.25                          $0.25      $3.00
ECR Storage              10GB × $0.10                         $1.00      $12.00
Data Transfer            5GB × $0.01                          $0.05      $0.60
TOTAL                                                         $66.84     $802.08
```

---

## 📊 RESUMEN FINAL DE COSTOS CON DESGLOSE

### 🚀 **Arquitectura Desacoplada - Resumen Final**
```bash
ESCENARIO     LAMBDA   API GW   DYNAMODB   ECR    TOTAL MENSUAL   TOTAL ANUAL
BAJO          $0.19    $0.10    $0.29     $1.00     $1.58          $18.92
MEDIO         $1.87    $1.00    $0.63     $1.00     $4.50          $53.94
ALTO         $18.67   $10.00    $4.00     $1.00    $33.67         $404.04
```

### 🐳 **Arquitectura Acoplada - Resumen Final**
```bash
ESCENARIO     ECS      NLB      API GW   DYNAMODB   ECR    TOTAL MENSUAL   TOTAL ANUAL
BAJO         $8.89   $16.26    $0.10     $0.29     $1.00     $26.54         $318.50
MEDIO       $17.78   $16.32    $1.00     $0.63     $1.00     $36.73         $440.76
ALTO        $35.56   $16.23   $10.00     $4.00     $1.00     $66.79         $801.48
```

---

## 🔍 SUPUESTOS Y CONSIDERACIONES

### 📝 **Supuestos Técnicos Aplicados**

#### **Para Lambda (Desacoplada):**
- Memoria configurada: 512MB por función
- Duración promedio: 200ms por invocación
- 5 funciones Lambda especializadas
- Mezcla de operaciones: 50% reads / 50% writes

#### **Para ECS (Acoplada):**
- Tamaño de task: 0.25 vCPU + 0.5GB RAM
- Uso 24/7 (720 horas/mes)
- Auto-scaling según carga
- Network Load Balancer para tráfico interno

#### **Para DynamoDB (Ambas):**
- Modo On-Demand
- Tamaño de tabla: 1GB
- Operaciones: 50% reads / 50% writes
- Item size promedio: 1KB

#### **Para ECR (Ambas):**
- Storage: 10GB total
- 2 repositorios (uno por arquitectura)
- Imágenes Docker optimizadas

---

## 💡 FACTORES DE OPTIMIZACIÓN NO INCLUIDOS

### 🔧 **Costos Adicionales Potenciales**
```bash
SERVICIO                  COSTO ESTIMADO MENSUAL
CloudWatch Logs           $2-10 (depende del volumen)
X-Ray Tracing             $5-20 (para debugging)
VPC Endpoints             $7.20 (si se requieren)
WAF (Web Application Firewall) $5-30
CloudFront (CDN)          $10-50 (para cache)
```

### 🎯 **Estrategias de Reducción de Costos**
```bash
ARQUITECTURA    ESTRATEGIA                   AHORRO ESTIMADO
Desacoplada    HTTP API vs REST API          70% reducción API Gateway
Desacoplada    Lambda Memory Optimization    20-30% reducción cómputo
Desacoplada    Provisioned Concurrency       Elimina cold starts (+$)
Acoplada       Fargate Spot                  Hasta 70% reducción ECS
Acoplada       Auto-scaling agresivo         Reduce tasks inactivas
Ambas          DynamoDB DAX                  Mejora rendimiento reads
```

---

## 📋 CONCLUSIÓN FINAL CON CIFRAS ACTUALIZADAS

### 💰 **Costos Finales Corregidos**

| Escenario | Desacoplada | Acoplada | Ahorro Anual |
|-----------|-------------|----------|-------------|
| **BAJO** | **$19/año** | **$319/año** | **$300 (94%)** |
| **MEDIO** | **$54/año** | **$441/año** | **$387 (88%)** |
| **ALTO** | **$404/año** | **$801/año** | **$397 (50%)** |

### 🎯 **Recomendación Basada en Costos**

**Para tráfico < 7M requests/mes:** 🟢 **Arquitectura Desacoplada**
- Ahorro promedio: **$300-400 anuales**
- Ideal para startups y aplicaciones variables

**Para tráfico > 7M requests/mes:** 🔵 **Arquitectura Acoplada**  
- Mejor relación costo-rendimiento en alta escala
- Rendimiento predecible y consistente

**Nota:** Los costos pueden variar ±15% según configuraciones específicas y patrones de uso reales.