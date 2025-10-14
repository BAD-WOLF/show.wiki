# Billing, Métricas e Dashboards

## Objetivo
Definir um subsistema de **billing** (medição, agregação, faturamento, cobrança e aplicação de políticas) integrado com a camada de **métricas** (observability) e **dashboards** (visibilidade para clientes e operações). O objetivo é transformar métricas de consumo em cobranças corretas, auditable e acionáveis (alerts, suspensões, upgrades), com integrações comerciais (Stripe/PayPal) e relatórios por tenant.

---

## Visão geral do fluxo
1. **Medição**: coleta granular de uso (CPU-hours, RAM-hours, GB storage, IOPS, egress bytes, requests, minutos de build).  
2. **Enriquecimento**: adicionar metadados (tenant_id, projeto, plano, região).  
3. **Agregação**: calcular consumo por período (hora/dia/mês) e por métrica.  
4. **Precificação**: aplicar tabela de preços por plano + descontos/quota.  
5. **Faturamento**: gerar faturas e notificações (PDF/JSON), integrar gateway (Stripe/PayPal).  
6. **Aplicação**: ações automáticas (overage alerts, throttle, suspend).  
7. **Relatórios & Dashboards**: painéis operacionais e self-service para clientes.

---

## Métricas a medir (essenciais)
- **CPU**: vCPU-hours por container/tenant (soma dos tempos ponderados).  
- **Memória**: GB-hours (memória reservada/uso médio).  
- **Storage**: GB-month por volume (snapshot & delta).  
- **IOPS / Throughput**: IOPS e MB/s usados por tenant (quando aplicável).  
- **Network**: egress bytes (por região) e ingress se quiser faturar entrada.  
- **API Calls / Requests**: número de requests  (para serviços gerenciados).  
- **Build minutes / CI**: minutos de build, artefatos armazenados.  
- **Feature-based**: número de envs, domínios custom, certificados SSL, backups/restores usados.  
- **Events operacionais**: snapshot restores, migrations (podem ter custo adicional).

---

## Arquitetura técnica recomendada (metering pipeline)

1. **Collect / Exporters**  
   - Prometheus node_exporter / cAdvisor para métricas infra/container.  
   - Exporters custom (per-tenant counters) expostos via `/metrics` ou push via Pushgateway.  

2. **Streaming & Buffering**  
   - Prometheus remote_write → Kafka/ClickHouse/Timescale / Cortex/Thanos / InfluxDB para retenção longa.  
   - Alternativa: Telegraf → InfluxDB/Timescale; ou Prometheus → Thanos + PromQL for billing.  

3. **Aggregation & Storage of Usage Records (metering DB)**  
   - Banco de uso (time-series optimized ou OLAP): ClickHouse ou TimescaleDB; esquema de **usage_events** (tenant_id, metric, timestamp, value, region, project).  
   - Granularidade: minima (1s/10s) → agregação por minuto/hora para custo.

4. **Pricing Engine**  
   - Serviço que consome usage_events e aplica regras de precificação (plans, quotas, tiered pricing, discounts).  
   - Jobs diários para cálculo de período e jobs on-demand para relatórios.

5. **Billing & Invoicing**  
   - Gerar invoice objects (JSON + PDF) e enviar via email/webhook.  
   - Integrar gateway: Stripe (subscriptions + invoices) ou provider local (Boleto/PIX no Brasil).  
   - Reconciliar pagamentos (webhook handlers para success, failed, dispute).

6. **Enforcement**  
   - Soft actions: alerts, limit warning, promo offers.  
   - Hard actions: throttle (rate-limit), suspend deploys, block builds, disable new domains.  
   - APIs do Coolify para aplicar políticas por tenant (via control-plane).

7. **Dashboards & Reports**  
   - Grafana para métricas tempo-real e dashboards por tenant.  
   - Portal Billing (React/Nuxt) para invoices, usage self-service e downloads CSV/PDF.

---

## Esquema de dados (exemplo simplificado)
```sql
-- usage_events: raw metering events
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

-- aggregated_usage: hourly rollups
CREATE TABLE aggregated_usage_hourly (
  tenant_id TEXT,
  project_id TEXT,
  metric TEXT,
  period_start TIMESTAMP WITH TIME ZONE,
  period_end TIMESTAMP WITH TIME ZONE,
  value_double DOUBLE PRECISION,
  PRIMARY KEY (tenant_id, metric, period_start)
);

-- invoices
CREATE TABLE invoices (
  invoice_id UUID PRIMARY KEY,
  tenant_id TEXT,
  period_start DATE,
  period_end DATE,
  amount_cents BIGINT,
  currency TEXT,
  status TEXT, -- draft, sent, paid, failed
  created_at TIMESTAMP,
  metadata JSONB
);
````

---

## Exemplo de PromQL úteis para billing (Prometheus)

* **CPU core-seconds por tenant (se labels existirem):**

```
sum(rate(container_cpu_usage_seconds_total{tenant="tenant123"}[5m])) by (tenant)
```

* **Memória média em GB por tenant:**

```
avg_over_time(container_memory_usage_bytes{tenant="tenant123"}[1h]) / 1024 / 1024 / 1024
```

* **Egress bytes por tenant (5m):**

```
sum(rate(container_network_transmit_bytes_total{tenant="tenant123"}[5m])) by (tenant)
```

Essas queries alimentam jobs que escrevem eventos à tabela `usage_events` via um exporter ou service que converte Prometheus → usage_events.

---

## Política de precificação (padrão exemplo)

* **Plano Free:** 0.5 vCPU grátis, 1 GB RAM grátis, 5 GB storage, 1 GB egress free; throttling após limite.
* **Plano Pro:** base fee mensal + custo por vCPU-hour extra e GB-month storage.
* **Enterprise:** contrato custom, preços por Nível (volume discounts), SLA.

**Modelo de cobrança:** `base_fee + Σ(metric_price * usage_consumed)`

* Ex.: `base 2000 BRL/mês + 0.12 BRL/vCPU-hour + 0.10 BRL/GB-month storage + 0.05 BRL/GB egress`

---

## Faturamento e integração com gateways

* **Recomendações de gateway:** Stripe (globally supported), MercadoPago / Pagar.me / Gerencianet (Brasil) para boletos/PIX.
* **Fluxo:** gerar invoice → criar/attach Stripe Invoice → enviar email automático (Stripe + webhook) → on-payment webhook atualiza `invoices.status`.
* **Retry & Dunning:** política de retries (ex.: 3 tentativas) → enviar notificações → aplicar soft-suspension se unpaid > X dias.
* **Taxas & IVA:** calcular impostos por jurisdição no momento da geração (store tax metadata per tenant).

---

## Webhooks e endpoints (exemplos)

* **Endpoint para meter** (recebe push de collectors/Prometheus): `POST /api/v1/meters` → payload `[{tenant_id, metric, value, timestamp, metadata}]`
* **Endpoint para trigger invoice generation:** `POST /api/v1/billing/invoices/generate?period=2025-10`
* **Webhook handler Stripe:** `/api/v1/billing/webhooks/stripe` → processa `invoice.paid`, `invoice.payment_failed`, `charge.refunded`

**Exemplo de payload invoice (JSON):**

```json
{
  "invoice_id":"uuid-1234",
  "tenant_id":"tenant123",
  "period_start":"2025-09-01",
  "period_end":"2025-09-30",
  "items":[
    {"description":"Base plan Pro","qty":1,"unit_price_cents":200000},
    {"description":"CPU extra (vCPU-hours)","qty":120,"unit_price_cents":12}
  ],
  "subtotal_cents":201440,
  "tax_cents":0,
  "total_cents":201440,
  "status":"sent"
}
```

---

## Relatórios e Dashboards (self-service)

* **Tenant Dashboard:** uso atual (24h), previsão de fatura (est. monthly), alertas de limite, invoices list.
* **Ops Dashboard:** top consumers (last 30 days), unpaid invoices, reconciliation mismatch, chargeback/disputes.
* **Relatórios:** churn, ARPU (Avg Revenue Per User), MRR/ARR, LTV estimates, overage trends por região.

---

## Alertas e políticas de quota

* **Alertas (exemplos):**

  * 80% quota warning (email + in-app).
  * 100% quota → soft-throttle (limitar novos containers / builds).
  * Unpaid invoice > 7d → suspend new deploys.
  * Unpaid invoice > 30d → suspend services (hard-suspend) até regularização.
* **Notificações:** email, webhook, Slack (ops), in-app.

---

## Enforcement patterns

1. **Grace window**: notificar → 24–72h grace → soft throttle → 7–30d suspend.
2. **Throttling**: aplicar rate-limits nos endpoints públicos (Traefik plugin / API gateway).
3. **Soft-suspend**: impedir criação de novos recursos; manter leitura e backup.
4. **Hard-suspend**: parada de containers (último recurso, avisar e exportar backups).

---

## Auditoria e reconciliação

* **Log imutável** de metering events (write-once) para auditoria.
* **Job de reconciliação diário**: compara usage_events → aggregated_usage → invoices → gateway payments.
* **Dispute handling**: endpoint para criar dispute case e gerar relatório de suporte automático (usage trace, timestamps, logs).

---

## Considerações de performance & custos

* Agregação pesada: evite recalcular a partir de raw events para cada invoice; use rollups (hourly/day).
* Armazenar raw events por período curto (30–90d) e rollups long-term (24mo).
* Use OLAP (ClickHouse) para queries de billing com grandes volumes.

---

## Testes e validação (obrigatórios antes do go-live)

* **Smoke**: meter → aggregation → invoice generation → gateway simulate payment.
* **Load**: gerar picos de eventos para simular 100+ tenants; validar latência de agregação.
* **Reconciliation**: compare totals (usage → invoice) para 3 meses de dados.
* **Edge cases**: refunds, disputes, retroactive plan change (proration), timezone handling.

---

## Checklist mínimo de rollout

* [ ] Exporters/collectors implantados e validados.
* [ ] Pipeline de ingestion (remote_write → events DB) funcionando.
* [ ] Engine de pricing rodando com rulesets testados.
* [ ] Integração com Stripe + webhooks implementada.
* [ ] Portal tenant com visualização de uso antecipado e invoices.
* [ ] Alertas 80%/100% e políticas de enforcement automatizadas.
* [ ] Reconciliation job automatizado e logs de auditoria.
* [ ] Documentação pública de planos, quotas e TOS para clientes.
* [ ] Testes de carga e reconciliação completos.

---

## Boas práticas e recomendações rápidas

* Cobrar **egress** por região (evita arbitragem entre regiões).
* Fornecer **preview de fatura** (est. monthly) para evitar surpresas.
* Evitar billing com base em métricas imprecisas (agregar e validar primeiro).
* Implementar **proration** para mudanças de plano (upgrades/downgrades).
* Manter transparência: histórico de usage_events disponível para o cliente via API.

---

## Referências e ferramentas úteis

* Stripe Billing (subscriptions, invoices, webhooks)
* ClickHouse / TimescaleDB para agregação OLAP/TS
* Prometheus remote_write / Thanos / Cortex para retenção e querying
* Grafana para dashboards e alertas
* Kafka para ingest resiliente e pipelines de eventos
