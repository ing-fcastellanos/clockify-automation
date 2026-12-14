# Pre-Flight Checklist — Validaciones previas a ejecución

**Cuenta:** 911167908209
**Documento principal:** [AWS_COST_OPTIMIZATION_PLAN.md](./AWS_COST_OPTIMIZATION_PLAN.md)

Este documento lista **todo lo que debe resolverse y verificarse ANTES de tocar cualquier recurso**. Cada item tiene:

- 🔴 **Bloqueante** — sin respuesta no se puede proceder
- 🟡 **Recomendado** — se puede proceder pero con menor confianza
- 🟢 **Informativo** — útil para tener contexto

---

## Tabla de contenidos

- [Validaciones globales (transversales)](#validaciones-globales-transversales)
- [TIER 1 — Pre-flight](#tier-1--pre-flight)
- [TIER 2 — Pre-flight](#tier-2--pre-flight)
- [TIER 3 — Pre-flight](#tier-3--pre-flight)
- [Stakeholders a involucrar](#stakeholders-a-involucrar)
- [Plan de comunicación](#plan-de-comunicación)
- [Criterios de éxito y rollback](#criterios-de-éxito-y-rollback)

---

## Validaciones globales (transversales)

Aplican a **TODAS** las acciones, independientemente del tier.

### G.1. 🔴 Estado de Infrastructure as Code

**Pregunta:** ¿Estos recursos están gestionados por IaC (Terraform / CloudFormation / CDK)?

**Por qué importa:** Si borras un recurso desde la consola/CLI pero está en IaC, el próximo `terraform apply` lo vuelve a crear → desperdicio + drift.

**Cómo verificar:**

```bash
# Buscar referencias a stacks CloudFormation en cada recurso clave
aws cloudformation list-stacks --region us-east-1 \
  --stack-status-filter CREATE_COMPLETE UPDATE_COMPLETE \
  --query "StackSummaries[].StackName"

# Para cada NAT GW, ALB, RDS, ECS service: revisar tags `aws:cloudformation:*`
# Ya confirmado:
#   - nat-0dfe68953978bf6d8 → stack SageMakerUnifiedStudio-VPC
```

**Buscar repos locales:**

```bash
# En el working directory y carpetas hermanas
ls C:/Users/Frank/source_code/
```

**Acción requerida:** Confirmar si existen repos de Terraform/CDK que describan estos recursos. Si existen, **toda acción debe hacerse modificando IaC primero**, no desde CLI.

---

### G.2. 🔴 Ventana de mantenimiento y horario de bajo tráfico

**Pregunta:** ¿Cuáles son los horarios de menor tráfico para cada aplicación?

**Por qué importa:**
- Tier 1 (delete de recursos huérfanos): impacto cero → cualquier horario
- Tier 2 (modificación de RDS, ALBs activos): puede causar downtime corto → ventana de mantenimiento
- Cambios en RDS con `--apply-immediately` pueden reiniciar la DB

**Para confirmar por app (production):**
| App | Ventana sugerida | Confirmado |
|---|---|:---:|
| krewe | | ☐ |
| locumforce | | ☐ |
| locum-saas | | ☐ |
| internndemand | | ☐ |
| maidndemand | | ☐ |
| economic-model | | ☐ |
| careforce (¿activo?) | | ☐ |

---

### G.3. 🔴 Permisos del rol SSO

**Pregunta:** El rol `AWSReservedSSO_HKConsulting-AdminAccess` ¿puede ejecutar `delete-*` en CloudFormation, EC2, RDS, ECS, ELB, CloudWatch?

**Verificar:**
```bash
aws sts get-caller-identity
# Debe regresar: AdminAccess role → asume sí, pero validar con dry-run

# Dry-run de delete (no destruye nada)
aws ec2 delete-nat-gateway --nat-gateway-id nat-0dfe68953978bf6d8 \
  --region us-east-1 --dry-run
```

---

### G.4. 🟡 Backup de configuración pre-cambio

**Pregunta:** ¿Cómo se reconstruye un recurso si el delete fue un error?

**Acción recomendada antes de TODO delete:**

```bash
# Snapshot de configuración a un bucket S3 o local
mkdir -p ./aws-backups/$(date +%Y%m%d)
cd ./aws-backups/$(date +%Y%m%d)

# Por cada recurso a tocar, capturar config como JSON
aws elbv2 describe-load-balancers --region us-east-1 > albs.json
aws elbv2 describe-target-groups --region us-east-1 > tgs.json
aws elbv2 describe-listeners --region us-east-1 \
  --load-balancer-arn <arn> > listeners-<lb>.json
aws ec2 describe-route-tables --region us-east-1 > route-tables.json
aws rds describe-db-instances --region us-east-1 > rds-use1.json
aws rds describe-db-instances --region us-west-2 > rds-usw2.json
aws ecs describe-clusters --include CONFIGURATIONS \
  --clusters $(aws ecs list-clusters --region us-east-1 --query "clusterArns" --output text) > clusters.json
aws cloudtrail describe-trails --region us-east-1 > trails.json
aws cloudtrail get-event-selectors --trail-name manage_events --region us-east-1 > trail-manage_events-selectors.json
aws cloudtrail get-event-selectors --trail-name management-events --region us-east-1 > trail-management-events-selectors.json
aws secretsmanager list-secrets --region us-east-1 > secrets-list.json
```

---

### G.5. 🟢 Comunicación previa al equipo

**Antes de Tier 1:** Notificar en Slack/canal "voy a hacer limpieza de recursos huérfanos en AWS, sin impacto operativo esperado".

**Antes de Tier 2:** PR + diseño aprobado antes de tocar producción.

**Antes de Tier 3 / consolidación ALBs:** RFC formal con plan de migración por dominio.

---

## TIER 1 — Pre-flight

### 1.1. NAT Gateway huérfano

**🔴 1.1.A — Confirmar que la SageMaker VPC no se está usando**

Pregunta para el equipo:
> "¿Alguien está usando SageMaker Unified Studio? Hay un stack CloudFormation `SageMakerUnifiedStudio-VPC` creado en enero 2025."

Verificar con comandos:
```bash
# ¿Hay dominios SageMaker activos?
aws sagemaker list-domains --region us-east-1
aws sagemaker list-user-profiles --region us-east-1

# ¿DataZone usándolo?
aws datazone list-domains --region us-east-1 2>&1

# Workspaces en la VPC
aws ec2 describe-instances --region us-east-1 \
  --filters "Name=vpc-id,Values=vpc-073a80da9b4b4770e" \
  --query "Reservations[].Instances[].InstanceId"
# (esperado: vacío)
```

**🔴 1.1.B — Confirmar que ningún workload activo tiene rutas hacia este NAT GW**

```bash
aws ec2 describe-route-tables --region us-east-1 \
  --filters "Name=route.nat-gateway-id,Values=nat-0dfe68953978bf6d8"
# (esperado: solo route tables dentro de la propia SageMaker VPC)
```

**🟡 1.1.C — Confirmar dependencias del stack CloudFormation**

```bash
aws cloudformation describe-stack-resources \
  --stack-name SageMakerUnifiedStudio-VPC --region us-east-1
```

Si el stack tiene exports referenciados por otros stacks, `delete-stack` fallará. Identificar dependencias antes.

**Checklist:**
- [ ] G.1 (IaC) verificado para esta acción
- [ ] G.4 (backup) ejecutado
- [ ] SageMaker no se usa (confirmado por equipo)
- [ ] Sin rutas externas al NAT GW
- [ ] Stack sin dependencias cross-stack

---

### 1.2. CloudTrail duplicado

**🔴 1.2.A — Comparar configuración de ambos trails**

```bash
aws cloudtrail get-trail --name manage_events --region us-east-1 > /tmp/t1.json
aws cloudtrail get-trail --name management-events --region us-east-1 > /tmp/t2.json
diff /tmp/t1.json /tmp/t2.json

aws cloudtrail get-event-selectors --trail-name manage_events --region us-east-1
aws cloudtrail get-event-selectors --trail-name management-events --region us-east-1

aws cloudtrail get-insight-selectors --trail-name manage_events --region us-east-1 2>&1
aws cloudtrail get-insight-selectors --trail-name management-events --region us-east-1 2>&1
```

**🔴 1.2.B — Identificar quién consume cada trail**

Preguntar:
- ¿Hay alguna lambda, Athena query, o pipeline de SIEM que lea de un bucket específico?
- ¿Algún tool de seguridad (Datadog, SecurityHub, etc.) configurado contra uno?

```bash
# Ver políticas de bucket por si hay accesos cross-account
aws s3api get-bucket-policy --bucket aws-cloudtrail-logs-911167908209-3c1c40ca 2>&1
aws s3api get-bucket-policy --bucket aws-cloudtrail-logs-911167908209-e6b343d6 2>&1

# Notificaciones S3 (Lambda triggers, SNS topics)
aws s3api get-bucket-notification-configuration --bucket aws-cloudtrail-logs-911167908209-3c1c40ca
aws s3api get-bucket-notification-configuration --bucket aws-cloudtrail-logs-911167908209-e6b343d6
```

**🟡 1.2.C — Investigar spike de `PaidEventsRecorded` $55 en abril vs $14 en mayo**

¿Hubo evento generador de management events anormal en abril (mass deployment, terraform apply gigante)? Si sí, el costo de abril es atípico y el ahorro real es ~$10–15/mes, no $30.

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-04-01,End=2026-05-18 \
  --granularity DAILY \
  --metrics UnblendedCost \
  --filter '{"Dimensions":{"Key":"SERVICE","Values":["AWS CloudTrail"]}}' \
  --region us-east-1
```

**Checklist:**
- [ ] Configuración comparada — identificado cuál es redundante
- [ ] Consumidores identificados (lambdas, SIEM, etc.)
- [ ] Bucket policies revisadas (no hay accesos cross-account)
- [ ] Decisión documentada: trail X queda, trail Y se borra
- [ ] Bucket S3 del trail eliminado: ¿retener X días o borrar también?

---

### 1.3. EIP idle

**🟢 1.3.A — Confirmar que el IP no es referenciado en algún DNS o whitelist externa**

```bash
# Buscar en Route 53
aws route53 list-hosted-zones --query "HostedZones[].Id" --output text | tr '\t' '\n' | while read z; do
  aws route53 list-resource-record-sets --hosted-zone-id $z \
    --query "ResourceRecordSets[?ResourceRecords[?Value=='100.55.107.102']]"
done
```

Si el IP aparece en un A record activo → mantenerlo asociado a algo, no liberar.

**Checklist:**
- [ ] IP no referenciado en Route 53
- [ ] IP no en whitelist de algún partner / payment processor

---

### 1.4. Secrets huérfanos

**🔴 1.4.A — Confirmar que ningún task definition activo referencia los secrets candidatos**

```bash
for secret in \
  "odyssey-locum-db-credentials" \
  "dept-commerce/prod/db-credentials" \
  "careforce-production-db-credentials" \
  "locum-production/dev/db" \
  "ocum-production/dev/openai-api-key"; do
  echo "=== $secret ==="
  aws ecs list-task-definitions --region us-east-1 --status ACTIVE \
    --query "taskDefinitionArns[]" --output text | tr '\t' '\n' | while read td; do
      aws ecs describe-task-definition --task-definition $td --region us-east-1 \
        --query "taskDefinition.containerDefinitions[].{name:name,secrets:secrets[?contains(valueFrom,\`$secret\`)]}" \
        --output text 2>/dev/null | grep -q "$secret" && echo "  USED IN: $td"
    done
done
```

**🔴 1.4.B — Confirmar el typo `ocum-production/dev/openai-api-key`**

Acceso del 2026-05-07 indica que **algo** lo está leyendo. Verificar:
```bash
aws secretsmanager describe-secret --secret-id "ocum-production/dev/openai-api-key" --region us-east-1
# Ver tags, descripción, y especialmente OperatedBy / lastAccess
```

Si efectivamente es typo y se está usando, primero renombrar (crear nuevo `locum-production/dev/openai-api-key`, actualizar código, después borrar el viejo).

**🟡 1.4.C — Lambdas y Secrets via SSM**

```bash
# Lambdas que referencien secrets
aws lambda list-functions --region us-east-1 \
  --query "Functions[].FunctionName" --output text | tr '\t' '\n' | while read fn; do
    aws lambda get-function-configuration --function-name $fn --region us-east-1 \
      --query "Environment.Variables" --output json 2>/dev/null | grep -qE "(secret|password|api.key)" && echo "CHECK: $fn"
  done
```

**Checklist por cada secret:**
- [ ] Sin referencias en task definitions activas
- [ ] Sin referencias en código de Lambdas
- [ ] Sin referencias en parámetros de CloudFormation/Terraform
- [ ] Confirmación del owner de cada app que la DB/servicio realmente fue decomisionada
- [ ] (Para typo) plan de renombrado documentado

---

### 1.5. Log groups de servicios decomisionados

**🔴 1.5.A — Confirmar requirement de retención por compliance**

Pregunta:
> "¿Tenemos algún requirement de auditoría (SOC2, HIPAA, etc.) que exija retener logs por X tiempo?"

Si la respuesta es sí, **antes de borrar**: exportar a S3 con storage class Glacier Deep Archive (~$0.001/GB/mes).

```bash
# Export ejemplo
aws logs create-export-task \
  --log-group-name "/aws/rds/instance/dept-commerce-db/audit" \
  --from $(date -d '1 year ago' +%s)000 \
  --to $(date +%s)000 \
  --destination s3-bucket-name \
  --destination-prefix "archive/dept-commerce-db/audit/" \
  --region us-east-1
```

**🟡 1.5.B — Confirmar que dept-commerce realmente está decomisionado**

```bash
# DB existe?
aws rds describe-db-instances --region us-east-1 \
  --query "DBInstances[?DBInstanceIdentifier=='dept-commerce-db']"

# Cluster ECS tiene servicios o tasks?
aws ecs describe-clusters --clusters dept-commerce-cluster --region us-east-1

# Tags fiscales/owners
aws ecr describe-repositories --repository-names dept-commerce/api dept-commerce/web --region us-east-1 \
  --query "repositories[].{Name:repositoryName,Tags:[]}"
```

**Checklist:**
- [ ] Sin requirements de compliance que exijan retener
- [ ] Si hay requirement: export a S3 ejecutado y verificado
- [ ] Confirmación del equipo: dept-commerce y odyssey-locum oficialmente retirados

---

### 1.6. Retention policies bulk

**🟡 1.6.A — Validar que retention propuesta no rompe debugging**

Pregunta:
> "Cuando hay un incidente en producción, ¿cuántos días de logs hacia atrás necesitan típicamente para diagnosticar?"

Si la respuesta es >30 días, ajustar retention para prod a 60 o 90.

**🟡 1.6.B — Identificar log groups con regulaciones específicas**

- VPC Flow Logs: a veces exigen 90 días por seguridad → mantener
- CloudTrail logs: ya están en S3, los CW Logs son redundantes
- Logs con datos sensibles (PII): pueden requerir cifrado + retención específica

**Checklist:**
- [ ] Ventana de retention validada con equipo
- [ ] Flow logs: decisión final (30 d ahorro vs 90 d compliance)
- [ ] Ningún log group con PII tiene retención inferior a lo regulado

---

### 1.7. Empty ECS clusters

Sin pre-flight requerido. Cero servicios = cero impacto.

**Checklist:**
- [ ] Confirmar nuevamente justo antes de delete que siguen vacíos
- [ ] Si los clusters tienen tags de cost-allocation (`Project=DeptCommerce`), capturarlos antes de borrar para futura tracking en CE

---

### 1.8. Careforce — el caso especial

**🔴 1.8.A — Confirmar estado oficial de careforce**

Pregunta del más alto nivel:
> "¿La aplicación careforce sigue en producción para algún cliente? Si sí, ¿en qué región (us-east-1 o us-west-2)?"

Evidencia:
- `careforce-production-db` en us-east-1: STOPPED
- `careforce-db` en us-west-2: ACTIVE Multi-AZ
- `careforce-production-backend-service`: ACTIVE pero desiredCount=0
- `careforce-production-alb`: ACTIVE
- `careforce-production-frontend` S3 bucket: existe

**Hipótesis posibles:**
| Hipótesis | Acción |
|---|---|
| H1: app migrada a us-west-2, us-east-1 son sobras | Borrar todo en us-east-1 ($30+/mo) |
| H2: app retirada totalmente | Borrar todo en ambas regiones ($60+/mo) |
| H3: app pausada esperando relanzamiento | Mantener DB y ALB |

**🔴 1.8.B — Verificar tráfico actual al ALB y bucket**

```bash
# Tráfico ALB últimos 7 días
aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name RequestCount \
  --dimensions Name=LoadBalancer,Value=app/careforce-production-alb/8106a3603a7791c3 \
  --start-time $(date -d '7 days ago' --iso-8601=seconds) \
  --end-time $(date --iso-8601=seconds) \
  --period 86400 \
  --statistics Sum \
  --region us-east-1

# Tráfico al frontend bucket
aws cloudwatch get-metric-statistics \
  --namespace AWS/S3 \
  --metric-name AllRequests \
  --dimensions Name=BucketName,Value=careforce-production-frontend Name=FilterId,Value=EntireBucket \
  --start-time $(date -d '30 days ago' --iso-8601=seconds) \
  --end-time $(date --iso-8601=seconds) \
  --period 86400 \
  --statistics Sum \
  --region us-east-1
```

**🔴 1.8.C — Verificar tráfico a DB de us-west-2**

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name DatabaseConnections \
  --dimensions Name=DBInstanceIdentifier,Value=careforce-db \
  --start-time $(date -d '7 days ago' --iso-8601=seconds) \
  --end-time $(date --iso-8601=seconds) \
  --period 86400 \
  --statistics Average,Maximum \
  --region us-west-2
```

**🟡 1.8.D — Buscar referencias a careforce en código fuente**

```bash
# En repos locales
grep -r "careforce" C:/Users/Frank/source_code/ --include="*.tf" --include="*.yml" --include="*.yaml" -l 2>/dev/null
```

**Checklist:**
- [ ] Stakeholder confirmó estado de careforce (H1/H2/H3)
- [ ] Tráfico ALB últimos 7d revisado
- [ ] Tráfico frontend bucket últimos 30d revisado
- [ ] Conexiones a DB us-west-2 últimos 7d revisadas
- [ ] Si decomisionado: snapshot final tomado (ya existe `careforce-db-final-20260424`)
- [ ] Plan de DNS comunicado (Route 53 records que apuntan al ALB)

---

## TIER 2 — Pre-flight

### 2.1. Consolidación de 9 ALBs

**🔴 2.1.A — Mapeo completo dominio → app → ALB**

Pregunta:
> "Para cada uno de los 9 ALBs: ¿qué dominios (Route 53 records) apuntan a él? ¿Hay certificados ACM dedicados?"

Generar mapping:
```bash
for lb_arn in $(aws elbv2 describe-load-balancers --region us-east-1 --query "LoadBalancers[].LoadBalancerArn" --output text); do
  lb_name=$(echo $lb_arn | sed 's|.*/||;s|/.*||')
  echo "=== $lb_name ==="
  aws elbv2 describe-listeners --load-balancer-arn $lb_arn --region us-east-1 \
    --query "Listeners[].{Port:Port,Protocol:Protocol,Certs:Certificates[].CertificateArn}"
  aws elbv2 describe-listeners --load-balancer-arn $lb_arn --region us-east-1 \
    --query "Listeners[].ListenerArn" --output text | tr '\t' '\n' | while read l; do
    aws elbv2 describe-rules --listener-arn $l --region us-east-1 \
      --query "Rules[?!IsDefault].{Pri:Priority,Conds:Conditions,Tgt:Actions[0].TargetGroupArn}"
  done
done

# Route 53 records apuntando a cualquier ALB
aws route53 list-hosted-zones --query "HostedZones[].Id" --output text | tr '\t' '\n' | while read z; do
  aws route53 list-resource-record-sets --hosted-zone-id $z \
    --query "ResourceRecordSets[?AliasTarget && contains(AliasTarget.DNSName,'elb.amazonaws.com')]"
done
```

**🔴 2.1.B — Identificar Security Groups, WAF y differences en cada ALB**

Cada ALB puede tener:
- SG distintas (puertos custom, source IPs whitelist)
- WAF ACL distinta (rules específicas por app)
- Logs S3 distintos
- Timeouts, sticky sessions, etc.

Consolidar requiere unificar todo eso o decidir qué se pierde.

```bash
for lb_arn in $(...); do
  aws elbv2 describe-load-balancer-attributes --load-balancer-arn $lb_arn --region us-east-1
  aws elbv2 describe-load-balancers --load-balancer-arns $lb_arn --region us-east-1 \
    --query "LoadBalancers[0].SecurityGroups"
  aws wafv2 list-resources-for-web-acl --web-acl-arn <each-waf> --region us-east-1
done
```

**🔴 2.1.C — Validar SLA y blast radius**

Pregunta crítica:
> "¿Es aceptable que una falla del ALB compartido afecte a TODAS las apps de producción a la vez?"

Si la respuesta es no, mantener al menos 2-3 ALBs prod separados por criticidad.

**🟡 2.1.D — Estrategia de cutover por app**

Para cada app:
1. Crear nueva target group en ALB compartido apuntando al mismo ECS service
2. Bajar TTL del DNS record a 60 segundos
3. Cambiar DNS alias al ALB compartido
4. Monitorear errores 24-48h
5. Borrar listener rule del ALB viejo
6. Una vez todas las apps migradas → borrar ALB viejo

**Checklist:**
- [ ] Inventario completo de hosts/certs/WAF/SG por ALB
- [ ] Stakeholder aprobó pérdida de aislamiento operativo
- [ ] Plan de cutover documentado por app
- [ ] DNS TTL ya bajado a 60s en records relevantes
- [ ] Plan de rollback rápido (DNS revert)
- [ ] Ventana de mantenimiento confirmada

---

### 2.2. Reset IOPS/throughput en RDS gp3

**🔴 2.2.A — Identificar las DBs específicas con IOPS/throughput custom**

```bash
aws rds describe-db-instances --region us-east-1 \
  --query "DBInstances[?StorageType=='gp3'].{Id:DBInstanceIdentifier,Storage:AllocatedStorage,IOPS:Iops,Throughput:StorageThroughput}"
```

Si IOPS = 3000 y Throughput = 125, ya están en default (sin cargo extra). Si son superiores, ahí está el cargo.

**🔴 2.2.B — Baseline de performance actual**

Capturar **antes** de modificar:
```bash
for db in <ids>; do
  aws cloudwatch get-metric-statistics --namespace AWS/RDS \
    --metric-name WriteIOPS --dimensions Name=DBInstanceIdentifier,Value=$db \
    --start-time $(date -d '7 days ago' --iso-8601=seconds) \
    --end-time $(date --iso-8601=seconds) \
    --period 3600 --statistics Average,Maximum \
    --region us-east-1
done
```

Si `Maximum > 3000` regularmente, **no resetear** — la app necesita los IOPS extra.

**🔴 2.2.C — Confirmar ventana de mantenimiento**

`modify-db-instance --apply-immediately` puede causar:
- Reinicio de storage backend (transparente, segundos)
- Picos de latencia temporal

Programar en ventana de bajo tráfico.

**Checklist por DB:**
- [ ] DB identificada con cargo extra IOPS/throughput
- [ ] Métricas de IOPS máximo últimos 7d < 3000
- [ ] Ventana de mantenimiento confirmada
- [ ] Alertas de CloudWatch puestas para latencia (rollback rápido si degrada)

---

### 2.3. Eliminar Interface VPC Endpoints

**🔴 2.3.A — Calcular punto de equilibrio data transfer**

Pricing:
- Endpoint hour: $0.01/hr × N ENIs (subnets) × 730hr
- Data via endpoint: $0.01/GB
- Data via IGW (egress a internet): $0.09/GB (primeros 10TB)
- Data via NAT GW: $0.045/GB + NAT hours

Cálculo para los 4 endpoints en active VPC (2 AZs cada uno):
- Cost hourly: 4 × 2 × $0.01 × 730 = **$58.40/mo**
- Punto de equilibrio en GB egress equivalente: $58.40 / ($0.09 - $0.01) = **730 GB/mes**

**Si los tasks descargan menos de 730 GB/mes desde ECR/Secrets/Logs → endpoints NO se pagan solos.**

**Estimación:**
```bash
# Tamaño promedio de imagen ECR × deploys/mes × tasks
# Ejemplo: 200 MB × 50 deploys × 5 tasks promedio = 50 GB/mes solo ECR pulls

# Métricas reales de endpoints
for vpce in vpce-0ddb910c09be69a8a vpce-09f1ff95c8a100c3c vpce-0aa576a255d3e6203 vpce-090b59f437c0fe29b; do
  echo "=== $vpce ==="
  aws cloudwatch get-metric-statistics \
    --namespace AWS/VPCEndpoint \
    --metric-name BytesProcessed \
    --dimensions Name=VPCEndpointId,Value=$vpce \
    --start-time $(date -d '30 days ago' --iso-8601=seconds) \
    --end-time $(date --iso-8601=seconds) \
    --period 86400 --statistics Sum \
    --region us-east-1
done
```

**🔴 2.3.B — Validar que los tasks pueden alcanzar ECR/Secrets/Logs por IGW**

Si ECS tasks corren con `assignPublicIp: ENABLED` → pueden ir por IGW.
Si corren sin IP pública en subnets privadas → **DEPENDEN del endpoint o de un NAT GW**.

```bash
# Verificar cada service activo
for cluster in $(aws ecs list-clusters --region us-east-1 --query "clusterArns[]" --output text); do
  for service in $(aws ecs list-services --cluster $cluster --region us-east-1 --query "serviceArns[]" --output text); do
    aws ecs describe-services --cluster $cluster --services $service --region us-east-1 \
      --query "services[].{Name:serviceName,PubIP:networkConfiguration.awsvpcConfiguration.assignPublicIp,Subnets:networkConfiguration.awsvpcConfiguration.subnets}"
  done
done
```

**Si CUALQUIER service tiene `assignPublicIp: DISABLED` → NO borrar endpoints sin antes crear NAT GW.**

**Checklist:**
- [ ] Estimación de data transfer mensual obtenida
- [ ] Punto de equilibrio calculado
- [ ] Todos los services usan `assignPublicIp: ENABLED`
- [ ] Si hay services privados, plan alternativo (mantener endpoint o crear NAT)
- [ ] Alertas de errores en push/pull configuradas

---

### 2.4. Reducir GuardDuty endpoint subnets

**🟡 2.4.A — Confirmar qué subnets están realmente sirviendo tráfico**

```bash
# Métricas por subnet del endpoint
aws cloudwatch get-metric-statistics \
  --namespace AWS/VPCEndpoint \
  --metric-name BytesProcessed \
  --dimensions Name=VPCEndpointId,Value=vpce-0bd4c2fe64f4c4984 \
  --start-time $(date -d '7 days ago' --iso-8601=seconds) \
  --end-time $(date --iso-8601=seconds) \
  --period 86400 --statistics Sum \
  --region us-east-1
```

**🟡 2.4.B — Default VPC: ¿se está usando para algo?**

```bash
aws ec2 describe-instances --region us-east-1 \
  --filters "Name=vpc-id,Values=vpc-0088df9a6da9f1221" \
  --query "Reservations[].Instances[].InstanceId"

aws ec2 describe-network-interfaces --region us-east-1 \
  --filters "Name=vpc-id,Values=vpc-0088df9a6da9f1221"
```

Si la default VPC está vacía o casi vacía, **valdría más eliminar todo el endpoint** y consolidar GuardDuty en otra VPC (o vivir sin endpoint privado para GD).

**Checklist:**
- [ ] Métricas por subnet revisadas
- [ ] Default VPC inventariado
- [ ] Decisión: reducir a 2 subnets vs eliminar endpoint completo

---

### 2.5. Multi-AZ en bases no críticas

**🔴 2.5.A — Confirmar SLA por aplicación**

Para `internndemand-production-db` y `careforce-db`:

| Pregunta | Respuesta |
|---|---|
| ¿Existe SLA contractual con cliente? | |
| ¿RTO permitido en caso de falla AZ? | |
| ¿RPO permitido (data loss aceptable)? | |
| ¿La app sobrevive a 5-10 min de downtime de DB? | |

**Si SLA permite RTO > 30 min y RPO de minutos → Multi-AZ es overkill.**

**🟡 2.5.B — Considerar Multi-AZ DB instance vs Multi-AZ DB cluster**

Para PostgreSQL Multi-AZ DB cluster (3 instancias) es más caro que single instance Multi-AZ (2). Verificar qué tipo se tiene:

```bash
aws rds describe-db-instances --db-instance-identifier internndemand-production-db --region us-east-1 \
  --query "DBInstances[0].{MultiAZ:MultiAZ,DeploymentType:DBClusterIdentifier}"
```

**Checklist:**
- [ ] SLA por app documentado
- [ ] Decisión Multi-AZ vs single-AZ por DB
- [ ] Plan de respaldo (automated backups + snapshot frequency) si se quita Multi-AZ
- [ ] Ventana de mantenimiento

---

### 2.6. Duplicación careforce — ya cubierto en 1.8

---

### 2.7. Right-size DBs con CPU credits

**🔴 2.7.A — Identificar las DBs con balance bajo de créditos**

Comando del plan ya provisto. Validar **antes de migrar a t4g** (Graviton/ARM):

**🔴 2.7.B — Compatibility check para t4g**

PostgreSQL en t4g (ARM) es 100% compatible. Pero:
- Extensions custom compiladas para x86 podrían no migrar (raro pero existe)
- Workloads con JIT compiler de Postgres pueden cambiar perf

```bash
# Versión actual del engine
aws rds describe-db-instances --region us-east-1 \
  --query "DBInstances[].{Id:DBInstanceIdentifier,Class:DBInstanceClass,Version:EngineVersion}"

# t4g.micro está disponible para postgres 15+ — todas las DBs califican
```

**🟡 2.7.C — Test en staging primero**

Hacer la migración en staging primero, monitorear 48-72h, replicar a prod.

**Checklist:**
- [ ] DBs con bajo CPU credit balance identificadas
- [ ] Versión Postgres compatible con t4g
- [ ] Extensions custom revisadas
- [ ] Migración probada en staging
- [ ] Ventana de mantenimiento prod

---

### 2.8. PostgreSQL Extended Support pg13

**🟡 2.8.A — Origen del cargo**

```bash
# Buscar cualquier DB en pg13 (incluyendo stopped)
aws rds describe-db-instances --region us-east-1 \
  --include-paginated --query "DBInstances[?starts_with(EngineVersion,'13')].DBInstanceIdentifier"

# Si careforce-production-db está en pg13, antes de borrarla revisar
```

Si el cargo desapareció en mayo (de $7.45 → $0), probablemente alguna DB ya fue eliminada o upgrade automático. Confirmar.

---

## TIER 3 — Pre-flight

### 3.1. ECR lifecycle policies

**🟡 3.1.A — Validar política con equipo de DevOps**

Pregunta:
> "¿Necesitan poder rollback a versiones >20 deploys atrás? ¿Cuántos deploys/día hacen?"

Si hacen 10 deploys/día y necesitan 1 semana de historia → 70 imágenes. Subir el threshold.

**🟡 3.1.B — Identificar tags inmutables (releases, hotfixes)**

Si tienen tags semánticos `v1.2.3` que no deben borrarse, ajustar la regla:

```json
{
  "rules": [
    {
      "rulePriority": 1,
      "description": "Mantener versions semánticas para siempre",
      "selection": {
        "tagStatus": "tagged",
        "tagPatternList": ["v*"],
        "countType": "imageCountMoreThan",
        "countNumber": 9999
      },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 2,
      "description": "Mantener últimas 20 imágenes con cualquier otro tag",
      "selection": {
        "tagStatus": "tagged",
        "tagPatternList": ["*"],
        "countType": "imageCountMoreThan",
        "countNumber": 20
      },
      "action": { "type": "expire" }
    },
    {
      "rulePriority": 3,
      "description": "Borrar untagged >7d",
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
```

**Checklist:**
- [ ] Política aprobada por equipo
- [ ] Tags inmutables protegidos
- [ ] Probada en 1 repo non-critical primero

---

### 3.2. RDS gp2 → gp3

**🟡 3.2.A — IOPS baseline**

Mismo análisis que 2.2.B — confirmar que IOPS máximo histórico < 3000.

**🟢 3.2.B — Ventana de mantenimiento (storage modification, no downtime real)**

La modificación a gp3 es online (sin downtime), pero genera I/O extra durante la conversión. Programar en horario de baja carga.

---

### 3.3. Snapshots RDS viejos

**🔴 3.3.A — Confirmar requirement legal de retención**

Pregunta:
> "Estos snapshots `*-final-20260424`: ¿forman parte del proceso de retiro contractual / compliance? ¿Cuánto tiempo deben retenerse?"

Sin respuesta clara → mantener al menos 1 año.

**🟢 3.3.B — Verificar uso del backup `locum-prod-backup-pre-pr-2025-12-22-125723`**

```bash
# ¿Cuándo fue creado? hace ~5 meses
# ¿La PR asociada ya fue mergeada hace tiempo? Si sí, ya no se necesita rollback
```

---

### 3.5. WAF — consolidar ACLs auto-creadas

**🟡 3.5.A — Verificar asociaciones**

Ya tenemos el comando. Las ACLs `CreatedByCloudFront-*` típicamente son default → si una CloudFront distribution lo necesita, está adjunta.

**🟡 3.5.B — Inventario de CloudFront distributions**

```bash
aws cloudfront list-distributions --query "DistributionList.Items[].{Id:Id,Domain:DomainName,WAF:WebACLId,Origins:Origins.Items[0].DomainName}"
```

Si alguna distribution tiene `WAF: <id de las CreatedByCloudFront>`, **no se puede borrar** la ACL sin antes desasociar.

---

## Stakeholders a involucrar

### Antes de Tier 1
| Persona / Rol | Para qué |
|---|---|
| Tech Lead / CTO | Aprobar plan general, confirmar decommissions (careforce, dept-commerce, odyssey) |
| DevOps / SRE | Confirmar que no hay automaciones leyendo logs/secrets candidatos |
| Seguridad / Compliance | Aprobar reducción de retention de logs, eliminar CloudTrail |

### Antes de Tier 2
Todos los anteriores +
| Persona / Rol | Para qué |
|---|---|
| Product Owner de cada app | Validar SLA (Multi-AZ), tolerancia a downtime, ventanas |
| Account Manager / Customer Success | Si hay clientes contractuales |

### Antes de Tier 3
| Persona / Rol | Para qué |
|---|---|
| Equipo de Frontend / DevOps | Validar política ECR (cadencia de deploys, rollbacks) |

---

## Plan de comunicación

### Mensaje pre-Tier 1 (cero impacto)
```
📢 [AWS Cost Optimization] — Esta semana voy a hacer limpieza de recursos huérfanos en AWS.
Sin impacto operativo esperado. Lista de cambios:
- Eliminar NAT Gateway sin uso (de SageMaker Studio)
- Consolidar CloudTrail duplicado
- Liberar 1 Elastic IP idle
- Borrar secrets/logs de servicios decomisionados (dept-commerce, odyssey)
- Aplicar políticas de retention en logs

Ahorro estimado: ~$80-110/mes.
Cualquier duda o si reconocen recursos en uso que parecen huérfanos, avisen antes de [fecha].
```

### Mensaje pre-Tier 2
```
📢 [AWS Cost Optimization — Tier 2] — Próximas dos semanas:
- Ajuste de IOPS/storage en RDS (ventana: [día/hora])
- Revisión de Multi-AZ en bases [lista]
- Migración a Graviton (t4g) en bases con uso bajo
- Decisiones sobre VPC endpoints

Esperado: 1-2 reinicios cortos de RDS en ventana de mantenimiento.
Ahorro adicional: ~$120-180/mes.
```

### Mensaje pre-consolidación ALBs
```
📢 [AWS Cost Optimization — Tier 3: ALB consolidation] — RFC adjunta.
Plan: migrar 9 ALBs a 2-3 ALBs compartidos.
Ventana: cutover progresivo por app durante [mes].
Riesgo: blast radius mayor en producción. Mitigación: rollback rápido vía DNS.
Ahorro: ~$130-180/mes.
```

---

## Criterios de éxito y rollback

### Por cada acción debe definirse antes de ejecutar

| Criterio | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|
| ✅ **Éxito**: recurso desaparece, sin errores en apps | Inmediato | 24-48h post-cambio | 7 días post-cutover |
| 🔍 **Métrica de validación** | Costo en CE baja sin error rate spike | RDS CPU/IOPS estables | ALB error rate sin cambio significativo |
| ⏱ **Ventana de rollback** | Inmediato (recrear) | 5 min (modify back) | 1 min (DNS revert) |
| 📊 **Quien monitorea post-cambio** | Tú | Tú + on-call | Tú + on-call + product owner |

### Plan de rollback genérico

1. **Tier 1 (delete actions):** los recursos eliminados con `--recovery-window` (secrets) o snapshots (RDS) son recuperables. CloudFormation stacks se re-deployan.
2. **Tier 2 (modify actions):** `modify-db-instance` reversible en una sola llamada. Multi-AZ reactivable con un solo cambio.
3. **Tier 3 (DNS cutover):** TTL bajo (60s) permite revert rápido. Mantener ALBs viejos hasta haber validado 72h.

---

## Tabla maestra de gates de aprobación

| Acción | Pre-flight items | Aprobación requerida | Listo para Tier? |
|---|---|---|:---:|
| 1.1 NAT GW huérfano | 1.1.A, 1.1.B, 1.1.C, G.1, G.4 | DevOps | ☐ |
| 1.2 CloudTrail dup | 1.2.A, 1.2.B, 1.2.C, G.1 | Seguridad | ☐ |
| 1.3 EIP idle | 1.3.A | — | ☐ |
| 1.4 Secrets | 1.4.A, 1.4.B, 1.4.C | Owner de cada app | ☐ |
| 1.5 Log groups | 1.5.A, 1.5.B | Compliance | ☐ |
| 1.6 Retention | 1.6.A, 1.6.B | DevOps | ☐ |
| 1.7 ECS clusters | — | — | ☐ |
| 1.8 Careforce | 1.8.A, 1.8.B, 1.8.C, 1.8.D | CTO + Product | ☐ |
| 2.1 ALB consolid. | 2.1.A, 2.1.B, 2.1.C, 2.1.D | CTO + Product | ☐ |
| 2.2 RDS IOPS | 2.2.A, 2.2.B, 2.2.C | DevOps | ☐ |
| 2.3 VPC endpoints | 2.3.A, 2.3.B | DevOps | ☐ |
| 2.4 GD subnets | 2.4.A, 2.4.B | DevOps | ☐ |
| 2.5 Multi-AZ | 2.5.A, 2.5.B | Product | ☐ |
| 2.7 t4g migration | 2.7.A, 2.7.B, 2.7.C | DevOps | ☐ |
| 2.8 pg13 source | 2.8.A | — | ☐ |
| 3.1 ECR lifecycle | 3.1.A, 3.1.B | DevOps | ☐ |
| 3.2 gp2→gp3 | 3.2.A | DevOps | ☐ |
| 3.3 Old snapshots | 3.3.A, 3.3.B | Compliance | ☐ |
| 3.5 WAF cleanup | 3.5.A, 3.5.B | Seguridad | ☐ |

---

**Última actualización:** 2026-05-18
**Próximo review:** Después de completar Tier 1
