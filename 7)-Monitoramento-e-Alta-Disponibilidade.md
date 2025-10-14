# Monitoramento e Alta Disponibilidade

## Objetivo
Descrever a implantação completa de observabilidade (logs, métricas, traces), healthchecks e práticas de alta disponibilidade (HA) para a plataforma Coolify PaaS/SaaS: detectar falhas rapidamente, automatizar respostas básicas e garantir continuidade do serviço regional e globalmente.

---

## Visão geral da solução
- **Métricas**: Prometheus (regional) → armazenamento central ou federation.  
- **Dashboards**: Grafana (central + dashboards regionais por tenant/projeto).  
- **Logs**: Vector / Fluent Bit → Loki/Elasticsearch (agregação por tenant).  
- **Tracing**: OpenTelemetry → Jaeger / Tempo (opcional para SRE/enterprise).  
- **Alerting**: Alertmanager (Prometheus) → canais (PagerDuty, Slack, Email).  
- **Synthetic checks / Uptime**: healthchecks sazonais via external probe (UptimeRobot, Blackbox exporter, Cloud LB health checks).  
- **Autoscaling / remediation**: runbooks acionáveis e automações (restart, scale up, circuit breaker).  
- **Backup/DR**: snapshots regulares + playbooks de recuperação testados.

ASCII-diagrama simplificado:
```
Apps/Containers --> node_exporter / cAdvisor / otel-collector
                 --> Prometheus (regional) --> Alertmanager --> Ops
                 --> Vector/Fluent Bit --> Loki/ES --> Grafana
                 --> OpenTelemetry --> Jaeger/Tempo
External probes --> Blackbox exporter --> Prometheus
```

---

## Métricas essenciais (por nível)

### Infra (nó)
- CPU usage (utilização / load average)  
- Memory usage / swap  
- Disk I/O (read/write B/s, IOPS)  
- Disk free / inodes  
- Network throughput / errors  
- Docker daemon health (number of running containers, restarts)

### Containers / Tenants
- CPU / memory por container (cAdvisor)  
- Restarts / exit codes  
- Request rate (RPS), error rate (5xx)  
- Latency percentis (p50/p95/p99)  
- Disk usage por volume  
- I/O/IOPS por tenant

### Plataforma (Coolify / control plane)
- API latency and error rate  
- Queue lengths (deploy jobs pending)  
- DB connection pool usage  
- Replication status to nodes (Multiple Servers status)  
- Background job error counts (backups, syncs)

### Business / SLO
- Tenant availability (uptime by tenant)  
- Mean time to deploy (MTTD)  
- Billing-related metrics (quota usage, overage events)

---

## Instrumentação recomendada

### Prometheus (regional)
- Node exporters (node_exporter) em cada nó.  
- cAdvisor / container exporter para métricas de containers.  
- Blackbox exporter para checks HTTP/HTTPS/TCP.  
- Relabeling para adicionar `region`, `node`, `tenant` labels.  
- Retention: regional short-term (15–30d); central long-term via Thanos/Prometheus Remote Write.

**Prometheus scrape exemplo (simplificado):**
```yaml
scrape_configs:
- job_name: 'node'
  static_configs:
    - targets: ['10.0.1.10:9100','10.0.1.11:9100']
  relabel_configs:
    - target_label: region
      replacement: sa-east-1
```

### Grafana
- Dashboards por nível: infra, node, tenant, platform.  
- Templates: dashboard por `tenant_id` usando variables.  
- Alert visualization + runbook links nos painéis.

### Logging (Vector / Fluent Bit -> Loki/Elastic)
- Logs enriquecidos com labels: `region`, `node`, `tenant`, `project`, `container`.  
- Estruture índices/streams por `tenant` para retenção/segurança diferenciada.  
- Retention policy: logs críticos 90–365 dias; debug 7–30 dias (por plano).

### Tracing (OpenTelemetry → Jaeger/Tempo)
- Instrumentar serviços críticos (control-plane, API).  
- Amostrar traces de erro/latência alta.  
- Correlacionar trace_id com logs/metrics (context propagation).

---

## Alertas e SLOs

### Tipos de alertas
- **P0 (Urgente):** Control-plane down, DB inacessível, LB down, major outage.  
- **P1 (Alta):** Replica failing, queue de deploy aumentando > X, disk full > 90%.  
- **P2 (Médio):** Latência aumentou 2x p95, error rate > 1% por 5m.  
- **P3 (Baixo):** Warnings não críticos (cert próximo do vencimento).

### Exemplo de regras Prometheus (simplificado)
```yaml
groups:
- name: platform.rules
  rules:
  - alert: NodeDiskAlmostFull
    expr: (node_filesystem_avail_bytes{mountpoint="/"} / node_filesystem_size_bytes{mountpoint="/"}) < 0.1
    for: 5m
    labels:
      severity: critical
    annotations:
      summary: "Disk almost full on {{ $labels.instance }}"
      runbook: "https://wiki/runbooks/disk-full"
```

### SLOs e SLIs por tenant
- **Availability SLO**: 99.9% monthly (plano padrão).  
- **Latency SLO**: p95 < X ms for API requests.  
- **Error rate SLO**: < 0.5% 5xx errors.

Política: quando SLOs violados, ativar incident handling e credits conforme contrato.

---

## Healthchecks e Synthetic monitoring
- **Internal**: cada app expõe `/health` com checks de dependências (DB, cache).  
- **External**: Blackbox exporter / third-party probes (e.g., Cloudflare or UptimeRobot) checando endpoints públicos a intervalos (1m–5m).  
- **LB health checks**: configurar health endpoints no LB (NGINX/HAProxy/Cloud LB).

**Healthcheck simples (app):**
- `/health` retorna 200 com JSON contendo component statuses `{ "db": "ok", "cache": "ok" }`.

---

## Alta disponibilidade (HA) da plataforma

### Control Plane (Coolify)
- Deploy em configuração **active/active** ou **active/passive** com banco replicado.  
- Redundância: instância de control-plane em pelo menos 2 zonas/hosts; usar floating IP/ALB para alcançar o master.  
- DB: PostgreSQL com replica (Patroni/PGAutoFailover) ou managed RDS com multi-AZ.  
- Job queues: redis ou broker com persistence e replica.

### Nó de execução (workers / nodes)
- Mínimo 2 nós por região (active/active).  
- Load Balancer configura health checks e remove nós com falhas.  
- Deploys replicados via Multiple Servers; cada nó puxa imagens do registry regional.

### Load Balancer e DNS
- LB regional em HA (pair active/standby ou managed).  
- DNS global com failover (Route53 latency/geolocation + health checks ou Cloudflare load balancer + pools).

### Storage e volumes
- Evite single point of failure em volumes locais. Para dados críticos, prefira storage replicado (distributed filesystem, S3-compatible) ou replicação cross-node.

---

## Backup, snapshots e Disaster Recovery (DR)

### Backup policy
- **DB**: daily full dump + frequent WAL shipping; retention 30–90 dias conforme plano.  
- **Volumes**: snapshot incremental (hourly/daily dependendo do plano).  
- **Config & Secrets**: export periodic encrypted backups (Vault snapshot).

### Restore playbook (exemplo resumido)
1. Provisionar nova VM/nós na região target.  
2. Restore DB (WAL replay) para ponto de recuperação desejado.  
3. Mount volumes / restore snapshots para paths esperados.  
4. Start Coolify control-plane pointing to restored DB.  
5. Re-attach nodes e re-schedule deploys.

### DR testing
- Testar restore trimestralmente: executar full-restore em ambiente staging e validar integridade.

---

## Auto-remediação e runbooks automatizados

### Automação simples (exemplos)
- **Restart container**: se healthcheck falhar 3 vezes consecutivas → restart container.  
- **Scale up**: se CPU médio > 80% por 5m → aumentar réplicas via Coolify API.  
- **Circuit breaker**: se error-rate > threshold → reduzir tráfego (LB rate limit) e canary rollback.

### Runbook template (exemplo)
- **Alerta:** `APIHighErrorRate`  
- **Impacto:** API 5xx > 1% por 10m  
- **Ações imediatas:** 1) Checar logs no Loki; 2) Rodar `kubectl/docker ps` nos nós; 3) Reverter release (curl rollback); 4) Escalar instância se necessário; 5) Notificar stakeholders.  
- **Owner:** SRE on-call, escalation: Team Lead.

---

## Multi-região: observability e federation

### Estratégias
- **Prometheus federation:** cada região exporta métricas agregadas para central; prometheus remote_write para long-term storage (Thanos/Cortex).  
- **Grafana**: dashboards multi-região com variáveis `region`.  
- **Central alerting**: Alertmanager federado ou regras regionais com escalonamento central.

---

## Segurança e isolamento dos dados de observability
- Labels por tenant e RBAC no Grafana/Loki: tenants só visualizam seus próprios dashboards/logs.  
- Encriptar dados em trânsito (TLS) e em repouso (disk encryption).  
- Controlar retenção e acesso conforme plano/contract.

---

## Testes essenciais de observabilidade
1. Gerar um erro intencional e verificar alerta/rota até on-call.  
2. Simular nodo down e validar failover LB + alert.  
3. Simular aumento de latência (chaos) e validar detecção p95/p99 e runbook.  
4. Testar restore de backup DB e validação pós-restore.  
5. Validar isolamento: logs/metrics de tenant A não visíveis por tenant B.

---

## Checklist operacional (monitoramento & HA)
- [ ] node_exporter / cAdvisor instalados em todos os nós.  
- [ ] Prometheus configurado por região + remoto/central.  
- [ ] Grafana com dashboards regionais e templates por tenant.  
- [ ] Loki/ES (logs) com ingest e rotulagem por tenant.  
- [ ] Tracing implementado nos serviços críticos.  
- [ ] Alertmanager com rotas e integrations (PagerDuty/Slack).  
- [ ] Synthetic checks externos configurados (Uptime/Blackbox).  
- [ ] Playbooks de incident response e runbooks documentados.  
- [ ] DR playbook e testes de restore agendados.  
- [ ] RBAC aplicado em dashboards/logs (tenant isolation).  
- [ ] Backups automáticos configurados e verificados.

---

## Observações finais
- Comece com coverage crítica (control-plane, DB, LB, nodes) e expanda para métricas por tenant.  
- Priorize alertas actionáveis (evitar alert fatigue).  
- Automatize respostas simples e deixe humanos para incidentes complexos.  
- Revise SLOs trimestralmente e ajuste thresholds conforme comportamento real.
