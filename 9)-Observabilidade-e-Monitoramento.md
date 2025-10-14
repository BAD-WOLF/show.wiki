# Observabilidade e Monitoramento

## Objetivo
Implementar uma stack de observabilidade completa para a plataforma Coolify PaaS/SaaS, cobrindo métricas, logs, traces, alertas e dashboards centralizados, garantindo visibilidade de toda a infraestrutura, tenants e control-plane.

---

## Componentes principais da stack

| Tipo | Ferramenta sugerida | Finalidade |
|------|---------------------|-------------|
| Métricas | **Prometheus + Node Exporter + cAdvisor** | Coletar métricas de hosts, containers e serviços |
| Dashboards | **Grafana** | Visualização central de métricas e SLIs |
| Logs | **Loki** ou **ELK Stack (Elasticsearch, Logstash, Kibana)** | Centralização de logs |
| Traces | **Tempo / Jaeger / OpenTelemetry** | Rastreamento de requisições distribuídas |
| Alertas | **Alertmanager + Grafana Alerts** | Notificações e automação de respostas |
| Uptime externo | **Blackbox Exporter / Statuspage / Better Uptime** | Monitoração sintética e SLA público |

---

## Estrutura de monitoramento por camada

### 1. Control Plane
- Métricas do Coolify, API e banco de dados.
- Tempo médio de deploy, falhas de pipeline, consumo de recursos.
- Logs de auditoria e falhas de autenticação.

### 2. Nodes de execução
- Node Exporter: CPU, RAM, IO, rede, load average, filesystem.
- cAdvisor: métricas por container (CPU quota, memória usada, IO).
- Log de Docker Daemon e eventos de sistema.

### 3. Tenants (aplicações)
- Métricas por destino e serviço (exposição via `/metrics` se app suporta).
- Logs de aplicação centralizados com tags `tenant_id`, `app_id`.
- Tracing distribuído com contexto (`trace_id`) propagado por headers.

### 4. Rede e DNS
- Ping e TCP checks regionais (ICMP, HTTP 200, TLS handshake).
- Exportadores: Blackbox Exporter, DNS Exporter, e métricas de TLS expirations.
- Logs de proxy reverso (Traefik/Nginx) enviados para Loki.

---

## Instalação base com Docker Compose

**docker-compose.monitoring.yml**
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

## Configuração básica do Prometheus

**prometheus.yml**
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
```

---

## Dashboards e SLIs/SLOs

**SLIs principais**

| Tipo | Métrica | Alvo SLO |
|------|---------|----------|
| Disponibilidade | Uptime de control-plane | 99.95% |
| Deploy | Sucesso de deploys | ≥ 99% |
| Latência API | < 300ms em 95% das requisições | ≥ 95% |
| Erros 5xx | Taxa de erro global | < 0.1% |
| Consumo | CPU e memória por tenant | ≤ 80% das cotas |

**Dashboards recomendados:**
- Infraestrutura: nodes, volumes, CPU/RAM.
- Coolify: jobs de deploy, filas, API latency.
- Rede: tráfego inbound/outbound e erros TLS.
- Logs filtráveis por tenant e app.
- Status global por região (widgets de SLA).

---

## Alertas e resposta automatizada

**Alertmanager (alertas de exemplo)**
```yaml
groups:
  - name: instance_down
    rules:
      - alert: NodeDown
        expr: up{job="nodes"} == 0
        for: 1m
        labels:
          severity: critical
        annotations:
          summary: "Node {{ $labels.instance }} down"
          description: "Node exportador não responde há 1m."
```

**Canal de alerta:**
- Slack / Discord / PagerDuty / Email.
- Integração via webhook com incident response automation.

**Autoheal scripts:**
- Reiniciar containers travados.
- Escalar CPU/memória automaticamente conforme métricas.
- Recriar tenants com falha em caso de crash loop.

---

## Centralização e contexto de logs

**promtail-config/promtail.yml**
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

## Tracing distribuído com OpenTelemetry

**Configuração**
- Instalar OpenTelemetry Collector em cada região.
- Exportar traces para Tempo ou Jaeger.
- Propagar cabeçalhos `traceparent` e `baggage` entre microserviços.
- Integrar traces com logs via `trace_id`.

**Benefício**
- Identificação rápida de gargalos em deploys, builds e chamadas API.
- Correlação automática entre erro e log de aplicação.

---

## Uptime e Status público
- Implementar **StatusPage** ou painel público (Grafana ou Better Uptime).
- Expor métricas SLA mensais e incidentes.
- Testes sintéticos contínuos (HTTP ping e deploys simulados).

---

## Segurança e retenção de observabilidade
- Acesso apenas via SSO / RBAC em Grafana e Kibana.
- Logs com retenção mínima de 30 dias e máxima de 180 (dependendo de plano).
- Dados sensíveis anonimizados (masking de emails, tokens).
- Monitoramento das ferramentas de monitoramento (self-monitoring Prometheus).

---

## Checklist de observabilidade

- [ ] Prometheus e Exporters implantados em todas as regiões.
- [ ] Loki + Promtail para logs de hosts e containers.
- [ ] Grafana com dashboards pré-configurados e SLIs/SLOs definidos.
- [ ] Alertmanager com integrações e testes de alerta.
- [ ] OpenTelemetry Collector + Tempo/Jaeger configurados.
- [ ] Uptime externo com monitoramento global e status público.
- [ ] Backups e retenção segura de logs e métricas.
- [ ] Acesso com SSO e roles adequadas.
- [ ] Scripts de auto-healing automatizados.
- [ ] Documentação de KPIs e thresholds de cada componente.

