# Observability, Monitoring, Billing, Métricas e Dashboards

## Objetivo
Unificar a **observabilidade** (métricas, logs, tracing, alertas) com o **sub-sistema de billing** (metering, agregação, faturamento e enforcement) de forma que métricas e eventos coletados sirvam simultaneamente para operações (SRE/ops), visibilidade do cliente (dashboards self-service) e geração de faturas auditáveis. O objetivo é ter uma **pipeline única de telemetria** que alimente both observability e billing com segurança, precisão e escalabilidade.

---

## Visão geral do fluxo consolidado
1. **Instrumentação**: exporters (node_exporter, cAdvisor), instrumented apps (`/metrics`) e agentes de logs (promtail).  
2. **Coleta**: Prometheus (scrape) + Pushgateway para casos push. Logs → Promtail → Loki. Traces → OpenTelemetry Collector.  
3. **Streaming/Buffering**: Prometheus `remote_write` → Kafka/ClickHouse/Timescale/Thanos para retenção e ingest resiliente.  
4. **Metering DB**: armazenar `usage_events` raw e rollups hourly/daily (ClickHouse/Timescale).  
5. **Pricing Engine**: consumir rollups, aplicar regras de preço, gerar `invoice` objects.  
6. **Billing & Enforcement**: Stripe / gateway local + políticas automáticas (alerts, throttle, suspend).  
7. **Dashboards**: Grafana para métricas operacionais; portal billing para faturas e previsões por tenant.  
8. **Auditoria**: armazenamento write-once de raw events e reconciliação diária.

---

## Componentes principais da stack

| Tipo | Ferramenta sugerida | Finalidade |
|------|---------------------|-------------|
| Métricas | Prometheus + Node Exporter + cAdvisor | Coleta infra e container |
| Retenção/OLAP | Thanos / Cortex / ClickHouse / TimescaleDB | Retenção longa e queries OLAP para billing |
| Dashboards | Grafana | Visualização e alertas |
| Logs | Loki / ELK | Centralização de logs por tenant |
| Tracing | OpenTelemetry Collector + Tempo/Jaeger | Tracing distribuído |
| Ingest & Buffer | Kafka / PubSub | Resiliência na pipeline de eventos |
| Billing DB | ClickHouse / TimescaleDB | storage de usage_events e rollups |
| Billing gateway | Stripe / MercadoPago / Pagar.me | Cobrança e webhooks |
| Alerting | Alertmanager + Grafana Alerts | Notificações e automações |
| Synthetic | Blackbox Exporter / Better Uptime | Health checks externos |

---

## Arquitetura técnica detalhada

### Instrumentação & coleta
- **Prometheus scrapes**: node_exporter, cAdvisor, app `/metrics`.  
- **Push**: Pushgateway quando o scrape não é possível (batch jobs, CI).  
- **Logs**: promtail coleta logs locais e envia para Loki com labels `tenant_id`, `project_id`, `region`.  
- **Traces**: apps exportam spans para OpenTelemetry Collector; collector faz sampling e exporta para Tempo/Jaeger e para correlacionar com logs.

### Pipeline de metering (metering pipeline)
1. Prometheus → `remote_write` → Kafka / ingestion topic.  
2. Consumer jobs → transformam Prometheus metrics em `usage_events` (ex.: converter `container_cpu_usage_seconds_total` → `cpu_seconds` por tenant/intervalo).  
3. `usage_events` armazenados em ClickHouse/Timescale (`usage_events` table).  
4. Rollups hourly/daily gravados em `aggregated_usage_hourly`.  
5. Pricing engine consome rollups e gera `invoice` objects.

---

## Instalação base (exemplo Docker Compose consolidado)
```yaml
version: '3.8'
services:
  prometheus:
    image: prom/prometheus:latest
    volumes:
      - ./prometheus:/etc/prometheus
      - prometheus-data:/prometheus
    ports:
      - "9090:9090"

  node-exporter:
    image: prom/node-exporter:latest
    pid: host
    network_mode: host
    volumes:
      - /:/host:ro,rslave

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    ports:
      - "8080:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run/docker.sock:/var/run/docker.sock:ro

  loki:
    image: grafana/loki:latest
    ports:
      - "3100:3100"
    volumes:
      - ./loki-config:/etc/loki
      - loki-data:/loki

  promtail:
    image: grafana/promtail:latest
    volumes:
      - /var/log:/var/log
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - ./promtail-config:/etc/promtail
    command: -config.file=/etc/promtail/promtail.yml

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=changeme
    volumes:
      - grafana-data:/var/lib/grafana

volumes:
  prometheus-data:
  loki-data:
  grafana-data:
```

---

## Configuração mínima Prometheus (`prometheus.yml`)
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'nodes'
    static_configs:
      - targets: ['node1:9100', 'node2:9100']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['node1:8080', 'node2:8080']

  - job_name: 'coolify'
    static_configs:
      - targets: ['coolify.local:9000']

remote_write:
  - url: "http://kafka-connector:9200/write" # exemplo: connector que publica em Kafka/ClickHouse
```

---

## Esquema de dados para billing (exemplos SQL)
```sql
CREATE TABLE usage_events (
  id UUID PRIMARY KEY,
  tenant_id TEXT,
  project_id TEXT,
  metric TEXT,        -- e.g., "cpu_seconds", "memory_bytes", "egress_bytes"
  value DOUBLE PRECISION,
  timestamp TIMESTAMP WITH TIME ZONE,
  region TEXT,
  metadata JSONB
);

CREATE TABLE aggregated_usage_hourly (
  tenant_id TEXT,
  project_id TEXT,
  metric TEXT,
  period_start TIMESTAMP WITH TIME ZONE,
  period_end TIMESTAMP WITH TIME ZONE,
  value_double DOUBLE PRECISION,
  PRIMARY KEY (tenant_id, metric, period_start)
);

CREATE TABLE invoices (
  invoice_id UUID PRIMARY KEY,
  tenant_id TEXT,
  period_start DATE,
  period_end DATE,
  amount_cents BIGINT,
  currency TEXT,
  status TEXT,
  created_at TIMESTAMP,
  metadata JSONB
);
```

---

## PromQL importantes para meter → usage_events

**CPU core-seconds por tenant (5m rate)**:
```promql
sum(rate(container_cpu_usage_seconds_total{tenant="tenant123"}[5m])) by (tenant)
```

**Memória média em GB por tenant (1h avg)**:
```promql
avg_over_time(container_memory_usage_bytes{tenant="tenant123"}[1h]) / 1024 / 1024 / 1024
```

**Egress bytes por tenant (5m)**:
```promql
sum(rate(container_network_transmit_bytes_total{tenant="tenant123"}[5m])) by (tenant)
```

Essas consultas alimentam jobs transformadores que escrevem `usage_events` no metering DB.

---

## Engine de Pricing & Billing

- **Pricing Engine** consome `aggregated_usage_*` e aplica rulesets:
  - planos (free/pro/enterprise), quotas, overage rates e discounts.

- **Job diário**: calculo de fatura preliminar; **job mensal**: geração de invoice + PDF/JSON.

- **Reconciliation**: daily job compara `usage_events` → `aggregated_usage` → `invoices` → gateway payments.

---

## Integração com gateways e webhooks

- **Fluxo**: criar invoice → attach to Stripe invoice → enviar e-mail → webhook `invoice.paid` atualiza status.

- **Handler de webhooks**: `/api/v1/billing/webhooks/stripe` processa `invoice.paid`, `invoice.payment_failed`, `charge.refunded`.

---

## Dashboards e SLIs/SLOs (consolidados)

**SLIs principais**

| Tipo | Métrica | Alvo SLO |
|------|---------|----------|
| Disponibilidade | Uptime do control-plane | 99.95% |
| Deploy | Sucesso de deploys | ≥ 99% |
| Latência API | p95 < 300ms | ≥ 95% |
| Erros 5xx | Taxa de erro global | < 0.1% |
| Consumo | CPU/mem por tenant | ≤ 80% das cotas |
| Billing accuracy | Reconciliação daily mismatch | < 0.1% |

**Dashboards recomendados**
- Infra: nodes, volumes, CPU/RAM, disk I/O.
- Coolify: filas de deploy, tempo médio de deploy, erros.
- Billing: consumo por tenant (24h), previsão de fatura, top consumers, unpaid invoices.
- Tenants: dashboards self-service com uso atual, estimativa de fatura, invoices list.

---

## Alertas e resposta automatizada (observability + billing)

**Alert example (Prometheus)**:
```yaml
groups:
  - name: billing.rules
    rules:
    - alert: TenantHighEgress
      expr: sum(rate(container_network_transmit_bytes_total{tenant=~".+"}[5m])) by (tenant) > 100000000
      for: 10m
      labels:
        severity: warning
      annotations:
        summary: "High egress for tenant {{ $labels.tenant }}"
```

**Billing alerts & enforcement**
- 80% quota → email + in-app.
- 100% quota → soft-throttle (limit new container creation / builds).
- Unpaid invoice > 7d → suspend new deploys.
- Unpaid invoice > 30d → hard suspend (stop containers after notification and backup).

**Autoheal scripts (observability)**:
- Restart container on repeated healthcheck failure.
- Scale up resources automatically if node saturation detected (trigger Terraform/Provisioning).
- Canary rollback via Coolify API if deploy healthcheck fails.

---

## Logs e correlação

- **Promtail** enriquece logs com `tenant_id`, `container_id`, `trace_id`.

- **Loki** estreama logs indexados por labels; Grafana correlaciona logs ↔ metrics ↔ traces.

- **Retention**: raw logs 30–90 dias (por plano), indexes/metadata long-term conforme compliance.

**promtail sample config** (reapresentado)
```yaml
server:
  http_listen_port: 9080
positions:
  filename: /tmp/positions.yaml
clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
  - job_name: 'docker'
    docker_sd_configs:
      - host: unix:///var/run/docker.sock
    relabel_configs:
      - source_labels: ['__meta_docker_container_label_com_docker_compose_service']
        target_label: 'service'
      - source_labels: ['__meta_docker_container_label_tenant_id']
        target_label: 'tenant_id'
```

---

## Tracing distribuído

- **OpenTelemetry Collector** por região: sampleamento, enriquecimento e export para Tempo/Jaeger.

- Correlacionar `trace_id` com logs (Loki) e com eventos de billing (ex.: deploy long-running que gerou charges).

---

## Enforcement patterns (técnicas)

1. **Soft**: alerts, email, in-app warnings, preview invoice.
2. **Throttling**: apply rate-limits via Traefik / API Gateway.
3. **Soft-suspend**: block creation of new resources (deploys, domains).
4. **Hard-suspend**: stop containers after backup/export.

---

## Auditoria e Reconciliação

- **Write-once** storage (object store + immutability flag) para raw `usage_events`.

- **Daily reconciliation job**: summary mismatch tolerance < 0.1%.

- **Dispute flow**: generate usage trace, logs and invoice audit pack for customer support.

---

## Testes obrigatórios antes do go-live

- Smoke: meter → aggregate → invoice → simulate payment.
- Load: gerar eventos para 100+ tenants e validar latência da pipeline.
- Reconciliation: comparar totals por 3 meses.
- Edge cases: proration, retroactive plan change, refunds, timezone corner cases.
- Security: ensure tenants cannot read each other's metrics/logs.

---

## Performance & retenção recomendadas

- **Raw events retention**: 30–90 dias (hot), rollups 24+ months (cold).

- **OLAP**: ClickHouse/Timescale para queries billing-heavy.

- **Batch vs stream**: stream para near-real-time alerts; batch (nightly) para billing final.

---

## Checklist consolidado (observability + billing)

- [ ] Prometheus + node_exporter + cAdvisor implantados em todas as regiões.
- [ ] Remote_write configurado para ingestion resiliente (Kafka/ClickHouse).
- [ ] Loki + Promtail para logs com labels `tenant_id`.
- [ ] OpenTelemetry Collector + Tempo/Jaeger configurados.
- [ ] Metering DB (ClickHouse/Timescale) com `usage_events` e rollups.
- [ ] Pricing engine implementado e testado (rulesets, proration).
- [ ] Integrations Stripe / local gateway + webhook handlers.
- [ ] Grafana dashboards e variáveis por tenant; portal billing para invoices.
- [ ] Alertmanager routes + on-call integrations (PagerDuty/Slack).
- [ ] Enforcement automation (throttle/suspend) via Coolify API.
- [ ] Reconciliation jobs e immutable logs for audit.
- [ ] Load & reconciliation tests aprovados.
- [ ] Documentation pública de planos, quotas, TOS e runbooks de incident.

---

## Boas práticas rápidas

- Cobrar **egress por região** para evitar arbitragem.
- Fornecer **preview de fatura** e alertas de 80%/100% para reduzir disputes.
- Usar SBOM/Security scans em pipeline para evitar custos inesperados por deploy de imagens vulneráveis.
- Expor APIs para customers consultarem `usage_events` e invoices (transparência).
- Automatizar testes de reconciliação antes de cada ciclo de billing.

---

## Referências & ferramentas úteis

- Prometheus / Thanos / Cortex
- Grafana / Loki / Tempo (Grafana stack)
- ClickHouse / TimescaleDB (metering OLAP)
- Kafka (ingest resilience)
- Stripe / MercadoPago / Pagar.me (gateway)
- OpenTelemetry / Jaeger