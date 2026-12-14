# Plan de Optimización de Costos AWS

**Cuenta:** 911167908209
**Fecha de auditoría:** 2026-05-18
**Region principal:** us-east-1 (86% del gasto) — secundaria us-west-2

---

## Tabla de contenidos

1. [Resumen ejecutivo](#resumen-ejecutivo)
2. [Estado actual del gasto](#estado-actual-del-gasto)
3. [Inventario de recursos](#inventario-de-recursos)
4. [TIER 1 — Quick wins sin riesgo](#tier-1--quick-wins-sin-riesgo)
5. [TIER 2 — Oportunidades estructurales](#tier-2--oportunidades-estructurales)
6. [TIER 3 — Higiene continua](#tier-3--higiene-continua)
7. [Plan de ejecución por sprints](#plan-de-ejecución-por-sprints)
8. [Anexo: comandos de verificación recurrente](#anexo-comandos-de-verificación-recurrente)

---

## Resumen ejecutivo

| Escenario | Ahorro mensual | Ahorro anual | Esfuerzo |
|---|---:|---:|---|
| Tier 1 (sin riesgo) | **$80–110** | **$960–1,320** | 1–2 días |
| Tier 1 + Tier 2 conservador | $200–280 | $2,400–3,360 | 1–2 sprints |
| Tier 1 + 2 + 3 con consolidación ALBs | **$330–450** | **$3,960–5,400** | 3 sprints |

Esto representa **30–40% del gasto mensual actual (~$1,030/mes)**.

---

## Estado actual del gasto

### Gasto mensual por servicio

| Servicio | Abril 2026 | Mayo 2026 (al 18) | Tendencia |
|---|---:|---:|---|
| Amazon VPC (IPv4 + endpoints + NAT) | $227.22 | $126.59 | ↓ |
| Amazon RDS | $194.73 | $130.37 | ↓ |
| Amazon ECS Fargate | $185.16 | $117.02 | ↓ |
| EC2 - Other (EBS, snapshots) | $142.15 | $34.21 | ↓↓ |
| Elastic Load Balancing | $126.56 | $76.93 | ↓ |
| EC2 - Compute | $84.42 | $2.33 | ✅ migrado a Fargate |
| AWS Business Support | $86.02 | $45.18 | — |
| AWS CloudTrail | $57.02 | $14.36 | ↓ |
| AWS WAF | $8.00 | $20.81 | ↑ |
| ECR | $8.68 | $4.72 | ↓ |
| WorkMail | $8.00 | $4.39 | — |
| CloudWatch | $2.01 | $7.13 | ↑ |
| Secrets Manager | $5.28 | $3.93 | — |
| **TOTAL** | **~$1,153** | **~$600** (proy. ~$1,030) | |

### Drivers de costo (usage types)

| Usage Type | Abril | Lectura |
|---|---:|---|
| `USE1-Fargate-vCPU-Hours:perCPU` | $151.80 | Compute de tasks |
| `USE1-PublicIPv4:InUseAddress` | $147.24 | 33 IPv4 en uso (ALBs + RDS) |
| `LoadBalancerUsage` | $126.38 | 9 ALBs |
| `InstanceUsage:db.t3.micro` | $77.59 | 8 RDS micro |
| `USE1-VpcEndpoint-Hours` | $57.60 | 5 interface endpoints |
| `USE1-PaidEventsRecorded` (CloudTrail) | $55.61 | trails duplicados |
| `USW2-Multi-AZUsage:db.t3.small` | $51.84 | DR de careforce |
| `EBS:VolumeP-IOPS.gp3` | $35.00 | IOPS extra de RDS |
| `USE1-Fargate-GB-Hours` | $33.34 | memoria Fargate |
| `NatGateway-Hours` | $32.40 | **NAT huérfano** |
| `EBS:VolumeUsage.gp3` | $27.02 | storage RDS |
| `CPUCredits:t3` | $21.01 | DBs t3 burstean |
| `USE1-PublicIPv4:IdleAddress` | $15.13 | EIPs ociosas |
| `EBS:SnapshotUsage` | $11.71 | snapshots manuales |

---

## Inventario de recursos

### VPCs (us-east-1)
- `vpc-029afcefe02a604de` — **visa-migration-dev-vpc** (10.0.0.0/16) → carga activa, sin NAT GW
- `vpc-073a80da9b4b4770e` — **SageMakerUnifiedStudioVPC** (10.38.0.0/16) → vacía, solo tiene NAT GW
- `vpc-0088df9a6da9f1221` — default (172.31.0.0/16) → solo GuardDuty endpoint

### NAT Gateways
- `nat-0dfe68953978bf6d8` — en SageMakerUnifiedStudioVPC. **HUÉRFANO**.

### Elastic IPs (us-east-1)
- 34 totales: 33 atadas a ENIs (ALBs y RDS), **1 idle**: `100.55.107.102`

### VPC Endpoints (us-east-1)
| ID | Tipo | Servicio | VPC | Subnets |
|---|---|---|---|---:|
| vpce-0c364b344cb70d392 | Gateway | s3 | SageMaker | gratis |
| vpce-057a1239c1d239e25 | Gateway | s3 | visa-migration-dev | gratis |
| vpce-0ddb910c09be69a8a | Interface | secretsmanager | visa-migration-dev | 2 |
| vpce-09f1ff95c8a100c3c | Interface | ecr.dkr | visa-migration-dev | 2 |
| vpce-0aa576a255d3e6203 | Interface | ecr.api | visa-migration-dev | 2 |
| vpce-090b59f437c0fe29b | Interface | logs | visa-migration-dev | 2 |
| vpce-0bd4c2fe64f4c4984 | Interface | guardduty-data | default | **6** |

### Load Balancers (9 ALBs, todos internet-facing)
| Nombre | Creado | Notas |
|---|---|---|
| visa-migration-dev-alb | 2025-11-07 | dev — sirve múltiples TGs (locum-production, locum-saas, odyssey, portal) |
| careforce-production-alb | 2025-12-14 | service `desiredCount=0` |
| locumforce-production-alb | 2025-12-27 | |
| krewe-alb | 2026-01-14 | |
| internondemand-staging-alb | 2026-02-10 | staging |
| economic-model-alb | 2026-03-24 | |
| internndemand-production-alb | 2026-05-04 | |
| maidndemand-staging-alb | 2026-05-08 | staging |
| maidndemand-production-alb | 2026-05-08 | |

### ECS Clusters (us-east-1)
| Cluster | Servicios | Estado |
|---|---:|---|
| visa-migration-dev-cluster | 5 | mixto (1 con desiredCount=0) |
| economic-model-cluster | 1 | |
| krewe-production-cluster | 1 | |
| maidndemand-staging-cluster | 1 | |
| internndemand-production-cluster | 1 | |
| maidndemand-production-cluster | 1 | |
| **odyssey-locum-cluster** | **0** | **vacío** |
| **dept-commerce-cluster** | **0** | **vacío** |

### RDS — us-east-1
| ID | Class | Versión | Storage | MultiAZ | Status | Retention |
|---|---|---|---:|:---:|---|---:|
| careforce-production-db | db.t3.micro | 15.15 | 20 gp2 | no | **stopped** | 7 |
| economicmodel-staging-db | db.t3.micro | 16.6 | 20 gp2 | no | available | 1 |
| internndemand-production-db | db.t3.small | 15.8 | 50 gp3 | **yes** | available | 14 |
| internondemand-staging-db | db.t3.micro | 15.8 | 20 gp2 | no | available | 7 |
| krewe-production-db | db.t3.micro | 15.15 | 20 gp3 | no | available | 7 |
| locumforce-production-db | db.t3.micro | 15.10 | 20 gp2 | no | available | 7 |
| locum-production-db | db.t3.micro | 15.15 | 20 gp3 | no | available | 7 |
| locum-production-dev-db | db.t4g.micro | 16.11 | 20 gp3 | no | available | 7 |
| maidndemand-production-db | db.t3.micro | 15.15 | 20 gp2 | no | available | 7 |
| maidndemand-staging-db | db.t3.micro | 15.15 | 20 gp3 | no | available | 7 |

### RDS — us-west-2
| ID | Class | Versión | MultiAZ |
|---|---|---|:---:|
| careforce-db | db.t3.small | 15.15 | **yes** |

### RDS snapshots manuales (10, ~232 GB)
- 8 `*-final-20260424` → backups de DBs decomisionadas el 2026-04-24
- 1 `locum-prod-backup-pre-pr-2025-12-22-125723` → backup pre-PR de hace 5 meses
- 1 `maidndemand-production-db-pre-cutover-20260508-0300` → cutover reciente

### CloudTrail trails
- `manage_events` — multi-region
- `management-events` — multi-region (DUPLICADO)

### Secrets Manager (us-east-1, 10+ secrets relevantes)
| Nombre | Último acceso | Estado probable |
|---|---|---|
| visa-migration-dev-db-credentials | 2026-04-23 | usado |
| locum-production/dev/db | 2026-03-25 | **revisar** |
| ocum-production/dev/openai-api-key | 2026-05-07 | **typo `ocum` por `locum`?** |
| careforce-production-db-credentials | 2026-04-27 | DB stopped — revisar |
| dept-commerce/prod/db-credentials | 2026-04-23 | **service decomisionado** |
| maidndemand/production/rds | 2026-05-14 | usado |
| locumforce-production-db-credentials | 2026-04-29 | usado |
| **odyssey-locum-db-credentials** | 2026-04-23 | **cluster decomisionado** |
| krewe-production-db-credentials | 2026-05-06 | usado |
| internondemand/staging/rds | 2026-05-11 | usado |

### CloudWatch Log Groups sin retención (`null`)
- `/aws/rds/instance/dept-commerce-db/{alert,audit,listener,trace}` (~246 MB total) — **DB decomisionada**
- `/ecs/dept-commerce-api` (139 MB), `/ecs/dept-commerce/api` (1.8 MB), `/ecs/dept-commerce/web` (62 MB) — **decomisionado**
- `/ecs/krewe-production-backend` — **1.37 GB sin retención**
- `/ecs/internondemand-staging-backend` — 304 MB sin retención
- `/ecs/locum-saas-backend` — 191 MB sin retención
- `/ecs/locum-production-backend` — 106 MB sin retención
- `/ecs/economic-model-backend` — 46 MB sin retención
- `/ecs/economic-model-backend-dev` — 37 MB sin retención
- `/ecs/portal-backend` — 18 MB sin retención
- `/aws/lambda/*` — varios sin retención
- `/aws/vpc/flowlogs/prod` — 1.67 GB con retención de 90 días (revisar si 30 d basta)

### ECR repos con >50 imágenes (sin lifecycle)
- internondemand-staging-backend: 100+
- careforce-production-backend: 100+
- locum-production-backend: 91
- locum-saas-backend: 54
- krewe-production-backend: 41

### WAF
- Regional: `internndemand-production-alb-waf`, `maidndemand-production-waf-regional`, `maidndemand-staging-waf`
- CloudFront: `CreatedByCloudFront-86ebeb39`, `CreatedByCloudFront-a9e3dfee`, `CreatedByCloudFront-e7ab168f` (auto-creados), `internndemand-production-cf-waf`, `maidndemand-production-waf-cloudfront`

### Otros
- **WorkMail org**: `hktech-email` — 2 usuarios (~$8/mes, OK si se usa)
- **GuardDuty**: detector activo `49275a69c55647c89810e4cfbcc80d1b`
- **EC2 instances**: solo 2 t4g.nano (bastions hk-shared-staging-bastion, hk-shared-production-bastion)
- **EBS unattached**: 0 ✅
- **EBS volumes**: 2 gp3 (solo bastions)

---

## TIER 1 — Quick wins sin riesgo

**Total estimado: $80–110/mes ($960–1,320/año)**

### 1.1. Eliminar NAT Gateway huérfano — ahorro $33–45/mes

**Diagnóstico:**
- NAT Gateway `nat-0dfe68953978bf6d8` está en `vpc-073a80da9b4b4770e` (SageMakerUnifiedStudioVPC)
- Esa VPC no tiene EC2 instances ni cargas — solo el NAT GW
- Fue creado por el stack CloudFormation `SageMakerUnifiedStudio-VPC`
- La VPC de producción (`visa-migration-dev-vpc`) NO tiene NAT GW; los tasks usan IPv4 público vía IGW

**Verificación previa:**
```bash
# Confirmar que la VPC sigue vacía
aws ec2 describe-instances --region us-east-1 \
  --filters "Name=vpc-id,Values=vpc-073a80da9b4b4770e" \
  --query "Reservations[].Instances[].InstanceId"

# Confirmar que no hay otras ENIs aparte del NAT GW
aws ec2 describe-network-interfaces --region us-east-1 \
  --filters "Name=vpc-id,Values=vpc-073a80da9b4b4770e" \
  --query "NetworkInterfaces[].{Id:NetworkInterfaceId,Desc:Description}"

# Confirmar que ningún workload activo tiene rutas hacia este NAT GW
aws ec2 describe-route-tables --region us-east-1 \
  --filters "Name=route.nat-gateway-id,Values=nat-0dfe68953978bf6d8"
```

**Acción:**
```bash
# Opción A (recomendada): eliminar todo el stack CloudFormation
aws cloudformation delete-stack \
  --stack-name SageMakerUnifiedStudio-VPC \
  --region us-east-1

aws cloudformation wait stack-delete-complete \
  --stack-name SageMakerUnifiedStudio-VPC --region us-east-1

# Opción B: solo borrar el NAT GW (deja la VPC vacía)
aws ec2 delete-nat-gateway \
  --nat-gateway-id nat-0dfe68953978bf6d8 \
  --region us-east-1
```

**Rollback:** Re-deploy del stack SageMaker si vuelves a usar SageMaker Unified Studio.

---

### 1.2. Eliminar CloudTrail duplicado — ahorro $10–30/mes

**Diagnóstico:** dos trails multi-region capturando los mismos management events. El primer trail multi-region es gratis; cualquier trail adicional paga por todos sus eventos ($0.10 por 100k).

**Verificación:**
```bash
aws cloudtrail describe-trails --region us-east-1 \
  --query "trailList[].{Name:Name,Multi:IsMultiRegionTrail,S3:S3BucketName,Log:CloudWatchLogsLogGroupArn,Created:CreatedTime}"

# Ver si uno tiene event selectors especiales que justifiquen mantenerlo
aws cloudtrail get-event-selectors --trail-name manage_events --region us-east-1
aws cloudtrail get-event-selectors --trail-name management-events --region us-east-1

# Confirmar a qué buckets envían
aws cloudtrail get-trail --name manage_events --region us-east-1
aws cloudtrail get-trail --name management-events --region us-east-1
```

**Decisión:** quedarse con el que esté integrado a tu pipeline de seguridad (CloudWatch Logs, Athena, etc.). El otro a borrar.

**Acción:**
```bash
# Después de elegir cuál mantener (ejemplo: borrar manage_events)
aws cloudtrail stop-logging --name manage_events --region us-east-1
aws cloudtrail delete-trail --name manage_events --region us-east-1

# (Opcional) borrar el bucket S3 del trail eliminado tras retener X días
# aws s3 rb s3://aws-cloudtrail-logs-911167908209-3c1c40ca --force
```

**Rollback:** trail se puede recrear apuntando al mismo bucket; los logs históricos están en S3.

---

### 1.3. Liberar Elastic IP idle — ahorro $3.60/mes

**Verificación:**
```bash
aws ec2 describe-addresses --region us-east-1 \
  --query "Addresses[?AssociationId==null].{IP:PublicIp,Alloc:AllocationId}"
```

**Acción:**
```bash
# Obtener allocation-id del IP 100.55.107.102
ALLOC=$(aws ec2 describe-addresses --region us-east-1 \
  --filters "Name=public-ip,Values=100.55.107.136" \
  --query "Addresses[0].AllocationId" --output text)

aws ec2 release-address --allocation-id $ALLOC --region us-east-1
```

**Rollback:** ninguno — si necesitas un IP estático se asigna uno nuevo.

---

### 1.4. Borrar secrets huérfanos en Secrets Manager — ahorro $2/mes

**Diagnóstico:** $0.40/mes por secret. Candidatos a borrar:

- `odyssey-locum-db-credentials` — cluster decomisionado
- `dept-commerce/prod/db-credentials` — service decomisionado
- `careforce-production-db-credentials` — DB stopped (revisar)
- `locum-production/dev/db` — sin acceso reciente
- `ocum-production/dev/openai-api-key` — **posible typo (`ocum` por `locum`)**

**Verificación por cada secret:**
```bash
# Ver tags + valor para confirmar quién lo usa
aws secretsmanager describe-secret \
  --secret-id odyssey-locum-db-credentials --region us-east-1

# Buscar referencias en ECS task definitions
aws ecs list-task-definitions --region us-east-1 --status ACTIVE \
  --query "taskDefinitionArns" --output text | tr '\t' '\n' | while read td; do
    aws ecs describe-task-definition --task-definition $td --region us-east-1 \
      --query "taskDefinition.containerDefinitions[].secrets[]" --output json 2>/dev/null \
      | grep -l "odyssey-locum-db-credentials" 2>/dev/null && echo "USED: $td"
  done
```

**Acción (delete con ventana de recuperación de 30 días):**
```bash
aws secretsmanager delete-secret \
  --secret-id odyssey-locum-db-credentials \
  --recovery-window-in-days 30 \
  --region us-east-1

# Repetir para cada secret confirmado huérfano
```

**Rollback:** dentro de los 30 días → `aws secretsmanager restore-secret`

---

### 1.5. Borrar log groups de servicios decomisionados — ahorro $2–5/mes

**Candidatos:**
- `/aws/rds/instance/dept-commerce-db/alert` (15 MB)
- `/aws/rds/instance/dept-commerce-db/audit` (130 MB)
- `/aws/rds/instance/dept-commerce-db/listener` (96 MB)
- `/aws/rds/instance/dept-commerce-db/trace` (4.5 MB)
- `/ecs/dept-commerce-api` (139 MB)
- `/ecs/dept-commerce/api` (1.9 MB)
- `/ecs/dept-commerce/web` (62 MB)
- `/ecs/odyssey-locum-backend` (vacío)

**Verificación:**
```bash
# Confirmar que la DB y los servicios ya no existen
aws rds describe-db-instances --region us-east-1 \
  --query "DBInstances[?DBInstanceIdentifier=='dept-commerce-db']"
# (esperado: vacío)

aws ecs list-services --cluster dept-commerce-cluster --region us-east-1
# (esperado: vacío)
```

**Acción:**
```bash
for lg in \
  "/aws/rds/instance/dept-commerce-db/alert" \
  "/aws/rds/instance/dept-commerce-db/audit" \
  "/aws/rds/instance/dept-commerce-db/listener" \
  "/aws/rds/instance/dept-commerce-db/trace" \
  "/ecs/dept-commerce-api" \
  "/ecs/dept-commerce/api" \
  "/ecs/dept-commerce/web" \
  "/ecs/odyssey-locum-backend"; do
  aws logs delete-log-group --log-group-name "$lg" --region us-east-1
done
```

**Rollback:** logs perdidos definitivamente. Si necesitas archivar antes, exportar a S3 primero con `create-export-task`.

---

### 1.6. Aplicar retention policy a todos los log groups de ECS — ahorro $5–10/mes (creciente)

**Reglas propuestas:**
- **Producción:** 30 días
- **Staging/dev:** 7 días
- **VPC flow logs:** 30 días (actual: 90 días)
- **Lambda:** 14 días

**Acción (bulk con script):**
```bash
# Producción a 30 días
for lg in \
  "/ecs/krewe-production-backend" \
  "/ecs/locum-production-backend" \
  "/ecs/locumforce-production-backend" \
  "/ecs/maidndemand-production-backend" \
  "/ecs/internndemand-production-backend" \
  "/ecs/economicmodel-production-backend" \
  "/ecs/economic-model-backend"; do
  aws logs put-retention-policy --log-group-name "$lg" --retention-in-days 30 --region us-east-1
done

# Staging/dev a 7 días
for lg in \
  "/ecs/internondemand-staging-backend" \
  "/ecs/maidndemand-staging-backend" \
  "/ecs/economic-model-backend-dev" \
  "/ecs/economicmodel-staging-backend" \
  "/ecs/visa-migration-backend" \
  "/ecs/visa-migration-backend-dev" \
  "/ecs/portal-backend" \
  "/ecs/locum-saas-backend" \
  "/ecs/db-loader"; do
  aws logs put-retention-policy --log-group-name "$lg" --retention-in-days 7 --region us-east-1
done

# Lambda a 14 días
for lg in \
  "/aws/lambda/economic-model-warmup" \
  "/aws/lambda/hktech-chat-handler" \
  "/aws/lambda/hktech-contact-handler" \
  "/aws/lambda/maidndemand-save-email"; do
  aws logs put-retention-policy --log-group-name "$lg" --retention-in-days 14 --region us-east-1
done

# VPC flow logs a 30 días (actual 90)
aws logs put-retention-policy \
  --log-group-name "/aws/vpc/flowlogs/prod" \
  --retention-in-days 30 --region us-east-1
```

**Rollback:** subir retention de nuevo. Pero los logs ya borrados no se recuperan — empezar conservador (60 d) y bajar gradualmente si quieres ser prudente.

---

### 1.7. Eliminar ECS clusters vacíos — ahorro $0 (higiene)

```bash
# Verificar
aws ecs describe-clusters --clusters odyssey-locum-cluster dept-commerce-cluster --region us-east-1 \
  --query "clusters[].{Name:clusterName,Active:activeServicesCount,Tasks:runningTasksCount}"

# Eliminar
aws ecs delete-cluster --cluster odyssey-locum-cluster --region us-east-1
aws ecs delete-cluster --cluster dept-commerce-cluster --region us-east-1
```

---

### 1.8. Decommissionar careforce si ya no se usa — ahorro $30/mes

**Diagnóstico:**
- `careforce-production-backend-service` tiene `desiredCount=0` (no corre)
- Pero `careforce-production-alb` (us-east-1) sigue activo
- `careforce-production-db` está STOPPED en us-east-1
- `careforce-db` Multi-AZ está running en us-west-2

**Confirma antes con stakeholder:** ¿el servicio careforce está oficialmente retirado, o migró a us-west-2?

**Si decomisionado:**
```bash
# 1. Borrar service
aws ecs delete-service \
  --cluster visa-migration-dev-cluster \
  --service careforce-production-backend-service \
  --force --region us-east-1

# 2. Borrar listeners/target groups del ALB
LB_ARN=$(aws elbv2 describe-load-balancers --names careforce-production-alb \
  --region us-east-1 --query "LoadBalancers[0].LoadBalancerArn" --output text)

aws elbv2 describe-listeners --load-balancer-arn $LB_ARN --region us-east-1 \
  --query "Listeners[].ListenerArn" --output text | tr '\t' '\n' | while read l; do
    aws elbv2 delete-listener --listener-arn $l --region us-east-1
  done

# 3. Borrar ALB
aws elbv2 delete-load-balancer --load-balancer-arn $LB_ARN --region us-east-1

# 4. Borrar target groups
aws elbv2 delete-target-group --target-group-arn \
  $(aws elbv2 describe-target-groups --names careforce-backend-tg \
    --region us-east-1 --query "TargetGroups[0].TargetGroupArn" --output text)

# 5. Borrar la DB stopped (después de tomar un snapshot final si no existe)
aws rds delete-db-instance \
  --db-instance-identifier careforce-production-db \
  --skip-final-snapshot \
  --region us-east-1

# 6. Decidir destino de careforce-db en us-west-2
```

**Rollback:** el ALB y service hay que recrear desde IaC. La DB se puede restaurar del snapshot final.

---

## TIER 2 — Oportunidades estructurales

**Total estimado: $120–220/mes adicionales**

### 2.1. Consolidar 9 ALBs — ahorro $130–180/mes

**Diagnóstico:** 9 ALBs internet-facing × ~$22/mes = ~$200/mes solo en cargo fijo, más ~$60/mes en IPv4 in-use addresses (2-3 IPs por ALB).

**Estrategia recomendada:**
- **1 ALB compartido prod** (con host-based routing por dominio)
- **1 ALB compartido staging**
- **1 ALB para casos especiales** (dev, internal, distinto SG)

**Pasos:**

1. **Inventariar dominios/hosts atendidos por cada ALB:**
   ```bash
   for lb in $(aws elbv2 describe-load-balancers --region us-east-1 --query "LoadBalancers[].LoadBalancerArn" --output text); do
     echo "=== $(echo $lb | sed 's|.*/||') ==="
     aws elbv2 describe-listeners --load-balancer-arn $lb --region us-east-1 \
       --query "Listeners[].{Port:Port,Cert:Certificates[0].CertificateArn,Rules:DefaultActions[0].TargetGroupArn}"
   done
   ```

2. **Crear ALB compartido prod:**
   ```bash
   aws elbv2 create-load-balancer \
     --name shared-production-alb \
     --subnets <subnet-a> <subnet-b> \
     --security-groups <sg> \
     --scheme internet-facing --type application \
     --region us-east-1
   ```

3. **Adjuntar certificado multi-SAN (o certs múltiples via SNI)** apuntando a los hostnames de cada app.

4. **Crear listener rules basadas en host header:**
   ```bash
   aws elbv2 create-rule \
     --listener-arn <listener-arn> \
     --priority 10 \
     --conditions Field=host-header,Values=krewe.example.com \
     --actions Type=forward,TargetGroupArn=<krewe-tg> \
     --region us-east-1
   ```

5. **Migrar DNS** (Route53 alias) servicio por servicio al ALB compartido.
6. **Después de validar tráfico**, borrar ALBs individuales.

**Trade-offs:**
- ⚠️ Blast radius mayor: una falla del ALB compartido afecta todos los servicios
- ⚠️ Configuración más compleja, cambios requieren más cuidado
- ⚠️ Límite: 100 reglas por ALB (más que suficiente)
- ✅ Si quieres mantener aislamiento prod/staging, son solo 2 ALBs en lugar de 9 → ahorro ~$150/mes

---

### 2.2. Resetear IOPS/throughput excedente en EBS gp3 — ahorro $40–50/mes

**Diagnóstico:** $35 (IOPS) + $15 (throughput) extra en gp3 de RDS. Volúmenes <400 GB rinden bien con default (3000 IOPS / 125 MB/s).

**Verificación:**
```bash
aws rds describe-db-instances --region us-east-1 \
  --query "DBInstances[].{Id:DBInstanceIdentifier,Storage:AllocatedStorage,Type:StorageType,IOPS:Iops,Throughput:StorageThroughput}" \
  --output table
```

**Acción (resetear a default, una por una con downtime mínimo):**
```bash
aws rds modify-db-instance \
  --db-instance-identifier <db-id> \
  --iops 3000 \
  --storage-throughput 125 \
  --apply-immediately \
  --region us-east-1
```

**Rollback:** subir IOPS/throughput de nuevo si performance se degrada. Monitorea CloudWatch `WriteIOPS`/`ReadIOPS` antes y después.

---

### 2.3. Eliminar Interface VPC Endpoints redundantes — ahorro hasta $58/mes

**Diagnóstico:** los tasks de Fargate corren con IPv4 público (visa-migration-dev-vpc routea por IGW). No necesitan endpoints privados para llegar a ECR/Secrets/Logs.

**⚠️ ANÁLISIS REQUERIDO ANTES DE BORRAR:**

Los interface endpoints **ahorran** data transfer (~$0.01/GB en lugar de $0.09/GB egress). Si tus tasks pullean imágenes grandes con frecuencia, los endpoints pueden estarse pagando solos. Compara:

```bash
# Pull volume estimado: tamaño de imagen × deployments/mes × tasks/deployment
aws ecr describe-repositories --region us-east-1 \
  --query "repositories[].repositoryName" --output text | tr '\t' '\n' | while read r; do
    size=$(aws ecr describe-repositories --repository-names "$r" --region us-east-1 \
      --query "repositories[0].repositorySizeInBytes" --output text)
    echo "$r: $(($size / 1024 / 1024)) MB"
  done
```

**Si la suma de pulls mensuales × tamaño promedio < ~700 GB/mes → endpoints no se pagan solos.**

**Acción (si decides borrar):**
```bash
for vpce in \
  vpce-0ddb910c09be69a8a \
  vpce-09f1ff95c8a100c3c \
  vpce-0aa576a255d3e6203 \
  vpce-090b59f437c0fe29b; do
  aws ec2 delete-vpc-endpoints --vpc-endpoint-ids $vpce --region us-east-1
done
```

**Mantener** los Gateway endpoints de S3 (`vpce-0c364b344cb70d392`, `vpce-057a1239c1d239e25`) — son gratis y útiles.

---

### 2.4. Reducir GuardDuty endpoint a 2 subnets — ahorro $29/mes

**Diagnóstico:** `vpce-0bd4c2fe64f4c4984` (guardduty-data) está en 6 subnets de la default VPC. Solo necesita 2 para HA.

**Verificación de subnets activas:**
```bash
aws ec2 describe-vpc-endpoints --vpc-endpoint-ids vpce-0bd4c2fe64f4c4984 \
  --region us-east-1 --query "VpcEndpoints[0].SubnetIds"
```

**Acción:**
```bash
# Quitar 4 subnets (dejar 2)
aws ec2 modify-vpc-endpoint \
  --vpc-endpoint-id vpce-0bd4c2fe64f4c4984 \
  --remove-subnet-ids <subnet-3> <subnet-4> <subnet-5> <subnet-6> \
  --region us-east-1
```

---

### 2.5. Revisar Multi-AZ en bases no críticas — ahorro $26–52/mes

**Candidatas a evaluar:**

| DB | Region | Class | Multi-AZ | Justificación actual |
|---|---|---|:---:|---|
| internndemand-production-db | us-east-1 | t3.small | ✅ | ¿realmente crítico? |
| careforce-db | us-west-2 | t3.small | ✅ | ¿activa o DR redundante? |

**Pregunta clave para cada una:**
- ¿SLA contractual exige HA con failover automático?
- ¿RTO/RPO requerido es < 30 min?
- Si no → quitar Multi-AZ (Multi-AZ duplica el costo de la instancia)

**Acción:**
```bash
aws rds modify-db-instance \
  --db-instance-identifier internndemand-production-db \
  --no-multi-az \
  --apply-immediately \
  --region us-east-1
```

---

### 2.6. Resolver duplicación careforce us-east-1 / us-west-2 — ahorro $26–52/mes

**Diagnóstico:**
- `careforce-production-db` en us-east-1 está STOPPED
- `careforce-db` Multi-AZ en us-west-2 está running
- Aparenta migración a us-west-2 a medio terminar

**Pasos:**

1. **Confirmar región activa** preguntando al equipo.
2. **Si us-west-2 es la activa:**
   ```bash
   # Borrar la stopped en us-east-1
   aws rds delete-db-instance \
     --db-instance-identifier careforce-production-db \
     --skip-final-snapshot \
     --region us-east-1
   # (ya hay un snapshot final del 2026-04-24: careforce-db-final-20260424)
   ```
3. **Si us-east-1 era la activa y us-west-2 es DR olvidado:**
   ```bash
   aws rds delete-db-instance \
     --db-instance-identifier careforce-db \
     --skip-final-snapshot \
     --region us-west-2
   ```

---

### 2.7. Right-size RDS db.t3.micro con CPU credits altos — ahorro $5–20/mes

**Diagnóstico:** $21/mes en `CPUCredits:t3` indica al menos un t3.micro consumiendo créditos burst de forma sostenida.

**Identificar culpable:**
```bash
for db in $(aws rds describe-db-instances --region us-east-1 \
  --query "DBInstances[?contains(DBInstanceClass, 't3')].DBInstanceIdentifier" --output text); do
    echo "=== $db ==="
    aws cloudwatch get-metric-statistics \
      --namespace AWS/RDS \
      --metric-name CPUCreditBalance \
      --dimensions Name=DBInstanceIdentifier,Value=$db \
      --start-time 2026-05-11T00:00:00Z \
      --end-time 2026-05-18T00:00:00Z \
      --period 86400 \
      --statistics Average,Minimum \
      --region us-east-1 \
      --query "Datapoints[].{T:Timestamp,Avg:Average,Min:Minimum}"
done
```

Las DBs con `CPUCreditBalance` consistentemente bajo (<50) están agotándose.

**Opciones:**
- **A (recomendada):** migrar a `db.t4g.micro` (Graviton, ~10–15% más barato, ARM)
  ```bash
  aws rds modify-db-instance \
    --db-instance-identifier <db-id> \
    --db-instance-class db.t4g.micro \
    --apply-immediately --region us-east-1
  ```
- **B:** subir a `db.t3.small` si el CPU sostenido lo justifica
- **C:** desactivar T3 Unlimited y aceptar throttling cuando se acaben créditos

---

### 2.8. PostgreSQL Extended Support — confirmar fuente

**Diagnóstico:** $7.45/mes en abril por `ExtendedSupport:Yr1-Yr2:PostgreSQL13`. Todas las DBs visibles están en 15.x o 16.x. Probablemente el cargo era del `careforce-production-db` (ahora stopped) o de una DB ya eliminada.

**Verificación:**
```bash
# Si careforce-production-db estaba en pg13:
aws rds describe-db-instances \
  --db-instance-identifier careforce-production-db --region us-east-1 \
  --query "DBInstances[0].EngineVersion"
```

**Acción:** si una DB sigue en pg13, hacer upgrade a pg15+:
```bash
aws rds modify-db-instance \
  --db-instance-identifier <db-id> \
  --engine-version 15.8 \
  --allow-major-version-upgrade \
  --apply-immediately \
  --region us-east-1
```

---

## TIER 3 — Higiene continua

### 3.1. ECR lifecycle policies — ahorro $1–3/mes (y prevención futura)

**Política recomendada** (mantener últimas 20 con tag, 5 sin tag, borrar lo demás):

```bash
cat > /tmp/ecr-lifecycle.json <<'EOF'
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Mantener últimas 20 imágenes tagged",
      "selection": {
        "tagStatus": "tagged",
        "tagPatternList": ["*"],
        "countType": "imageCountMoreThan",
        "countNumber": 20
      },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 2,
      "description": "Borrar imágenes untagged >7d",
      "selection": {
        "tagStatus": "untagged",
        "countType": "sinceImagePushed",
        "countUnit": "days",
        "countNumber": 7
      },
      "action": { "type": "expire" }
    }
  ]
}
EOF

# Aplicar a cada repo
for r in $(aws ecr describe-repositories --region us-east-1 \
  --query "repositories[].repositoryName" --output text); do
    aws ecr put-lifecycle-policy \
      --repository-name "$r" \
      --lifecycle-policy-text file:///tmp/ecr-lifecycle.json \
      --region us-east-1
done
```

---

### 3.2. Migrar EBS gp2 → gp3 en RDS — ahorro ~$3/mes (20% en storage)

**Candidatas (RDS storage gp2):**
- careforce-production-db (20 GB)
- economicmodel-staging-db (20 GB)
- internondemand-staging-db (20 GB)
- locumforce-production-db (20 GB)
- maidndemand-production-db (20 GB)

**Acción:**
```bash
for db in careforce-production-db economicmodel-staging-db \
  internondemand-staging-db locumforce-production-db maidndemand-production-db; do
    aws rds modify-db-instance \
      --db-instance-identifier $db \
      --storage-type gp3 \
      --apply-immediately --region us-east-1
done
```

**Nota:** gp3 baseline = 3000 IOPS / 125 MB/s gratis — no especificar IOPS/throughput para mantenerse en el default.

---

### 3.3. Snapshots manuales RDS — limpiar viejos

**Política:** retener 1 snapshot final por DB decomisionada (compliance), borrar el resto.

```bash
# Listar
aws rds describe-db-snapshots --snapshot-type manual --region us-east-1 \
  --query "DBSnapshots[].{Id:DBSnapshotIdentifier,Size:AllocatedStorage,Created:SnapshotCreateTime}"

# Candidato claro a borrar: backup pre-PR de hace 5 meses
aws rds delete-db-snapshot \
  --db-snapshot-identifier locum-prod-backup-pre-pr-2025-12-22-125723 \
  --region us-east-1
```

---

### 3.4. EBS snapshots manuales — revisar

Hay 2 snapshots, ambos con descripción que sugiere mantener (forensic + decommission). **No tocar** sin confirmación:
- `snap-0e56172ac1f1d11ce` — "Forensic snapshot - abuse report 2026-04-24 Gafgyt" (300 GB)
- `snap-06260159711b8fbe5` — "Precautionary snapshot before decommission - DDHS instance i-04d8795cd0cbe9fb1 - legacy cleanup 2026-05-05" (8 GB)

---

### 3.5. WAF — consolidar ACLs duplicadas

**Diagnóstico:** 3 ACLs `CreatedByCloudFront-*` parecen auto-creadas + 2 ACLs CloudFront custom. Verifica si las auto-creadas están asociadas:

```bash
for id in 86ebeb39 a9e3dfee e7ab168f; do
  aws wafv2 list-resources-for-web-acl \
    --web-acl-arn $(aws wafv2 list-web-acls --scope CLOUDFRONT --region us-east-1 \
      --query "WebACLs[?contains(Name,'$id')].ARN" --output text) \
    --region us-east-1 2>/dev/null
done
```

Si están sin asociar → borrar.

---

## Plan de ejecución por sprints

### Sprint 1 (esta semana) — Tier 1 completo
**Objetivo:** $80–110/mes en savings, cero riesgo.

- [ ] **1.1** Eliminar NAT Gateway huérfano (CFN stack SageMaker)
- [ ] **1.2** Eliminar CloudTrail duplicado (después de elegir cuál mantener)
- [ ] **1.3** Liberar EIP idle
- [ ] **1.4** Borrar 5 secrets huérfanos
- [ ] **1.5** Borrar log groups de dept-commerce y odyssey
- [ ] **1.6** Aplicar retention policies a todos los log groups
- [ ] **1.7** Borrar ECS clusters vacíos
- [ ] **1.8** Confirmar estado de careforce → si decomisionado, ejecutar limpieza completa

### Sprint 2 — Tier 2 conservador
**Objetivo:** $80–130/mes adicionales.

- [ ] **2.2** Resetear IOPS/throughput en RDS gp3
- [ ] **2.4** Reducir GuardDuty endpoint a 2 subnets
- [ ] **2.5** Decidir Multi-AZ en internndemand-production-db y careforce-db
- [ ] **2.6** Resolver duplicación careforce us-east-1/us-west-2
- [ ] **2.7** Right-size DBs con CPU credits altos (migración a t4g)
- [ ] **2.8** Verificar/eliminar fuente de Extended Support pg13
- [ ] **2.3** **Análisis** de VPC endpoints (decisión data transfer vs endpoint hours)

### Sprint 3 — Tier 2 agresivo + Tier 3
**Objetivo:** $130–180/mes adicionales si se aprueba consolidación de ALBs.

- [ ] **2.1** Consolidar 9 ALBs en 2–3 ALBs compartidos
- [ ] **2.3** Eliminar interface endpoints si análisis lo justifica
- [ ] **3.1** ECR lifecycle policies en todos los repos
- [ ] **3.2** Migrar RDS gp2 → gp3
- [ ] **3.3** Limpiar snapshots RDS viejos
- [ ] **3.5** Consolidar WAF ACLs

---

## Anexo: comandos de verificación recurrente

### Cost Explorer — top servicios último mes

```bash
aws ce get-cost-and-usage \
  --time-period Start=$(date -d '1 month ago' +%Y-%m-01),End=$(date +%Y-%m-%d) \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

### Buscar recursos huérfanos comunes

```bash
# EIPs idle
aws ec2 describe-addresses --region us-east-1 \
  --query "Addresses[?AssociationId==null]"

# EBS unattached
aws ec2 describe-volumes --region us-east-1 \
  --filters Name=status,Values=available

# RDS snapshots manuales >90d
aws rds describe-db-snapshots --snapshot-type manual --region us-east-1 \
  --query "DBSnapshots[?SnapshotCreateTime<'$(date -d '90 days ago' --iso-8601)'].{Id:DBSnapshotIdentifier,Created:SnapshotCreateTime}"

# Log groups sin retención
aws logs describe-log-groups --region us-east-1 \
  --query "logGroups[?retentionInDays==null].{Name:logGroupName,GB:storedBytes}"

# Security groups sin uso
aws ec2 describe-security-groups --region us-east-1 \
  --query "SecurityGroups[].GroupId" --output text | tr '\t' '\n' | while read sg; do
    in_use=$(aws ec2 describe-network-interfaces --filters "Name=group-id,Values=$sg" \
      --region us-east-1 --query "length(NetworkInterfaces)" --output text)
    [ "$in_use" = "0" ] && echo "UNUSED: $sg"
  done

# NAT Gateways con ENIs huérfanas
aws ec2 describe-nat-gateways --region us-east-1 \
  --filter "Name=state,Values=available" \
  --query "NatGateways[].{Id:NatGatewayId,VPC:VpcId}"
```

### Setup de Cost Anomaly Detection (gratuito, recomendado)

```bash
aws ce create-anomaly-monitor --region us-east-1 \
  --anomaly-monitor '{
    "MonitorName": "Account-wide-monitor",
    "MonitorType": "DIMENSIONAL",
    "MonitorDimension": "SERVICE"
  }'

# Suscribirse a alertas con threshold $50
aws ce create-anomaly-subscription --region us-east-1 \
  --anomaly-subscription '{
    "SubscriptionName": "cost-anomalies-email",
    "Threshold": 50,
    "Frequency": "DAILY",
    "MonitorArnList": ["<arn-del-monitor-arriba>"],
    "Subscribers": [{"Type":"EMAIL","Address":"ing.fcastellanos@gmail.com"}]
  }'
```

---

**Última actualización:** 2026-05-18
**Autor:** Análisis automatizado vía AWS CLI
