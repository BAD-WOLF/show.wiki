# Gerenciamento de Recursos

## Objetivo
Definir políticas, limites e mecanismos técnicos para gerenciar CPU, memória, I/O e armazenamento por tenant de modo que **nenhum tenant possa degradar a plataforma ou os outros tenants**. Incluirá exemplos práticos (Docker, cgroups, LXC/LXD), estratégias de quota, monitoramento e procedimentos de escalonamento e mitigação.

---

## Princípios básicos
- **Quota por tenant:** cada tenant tem uma cotas mínimas garantidas e um teto (burst) controlado.  
- **Enforce no host:** aplicar limites no nível do kernel (cgroups) para garantir isolamento de recursos.  
- **Observability:** métricas em tempo real de uso por tenant (CPU, memória, I/O, network).  
- **Política de cobrança:** traduzir consumo (CPU hours, GB armazenado, IOPS) para billing.  
- **Graceful throttling:** quando limite excedido, aplicar throttling ao invés de matar processos abruptamente quando possível.

---

## CPU — garantia e limites

### Docker (cgroups v1/v2)
- `--cpus` define quota de CPU (ex.: `--cpus="0.5"`).
- Alternativa: `--cpu-period` e `--cpu-quota` para controle fino.

**Exemplo:**
```bash
docker run -d --name tenant-app \
  --cpus="0.5" \
  myregistry/tenant-app:latest
```

### cgroups v2 (systemd slice)
- Criar slice por tenant (`/etc/systemd/system/tenant@.slice`) e colocar processos/containers nesse slice.
- Ajustar `CPUWeight` para prioridades relativas.

**Exemplo systemd:**
```ini
# /etc/systemd/system/tenant@.slice
[Slice]
CPUWeight=100
MemoryMax=1G
```

---

## Memória — limites e OOM handling
- `--memory` e `--memory-swap` no Docker para limitar uso.
- Habilitar `no-new-privileges` e evitar `--privileged`.
- Configurar OOM score e políticas de swap.

**Exemplo Docker:**
```bash
docker run -d --name tenant-app \
  --memory="1g" --memory-swap="1g" \
  --oom-kill-disable=false \
  myregistry/tenant-app:latest
```

**Recomendações:**
- Defina `--memory-swap` igual a `--memory` para evitar swap (se desejado).
- Para workloads sensíveis, prefira `MemoryReservation` + `MemoryLimit` via Compose.

---

## I/O (disk) — throttling e quotas
- Use **blkio** cgroup settings para IOPS/throughput limit (se o kernel e storage suportarem).
- Quando usar storage local, particione volumes ou use LVM thin pools para quotas.
- Para arquivos em `/var/lib/docker/volumes`, aplique `XFS project quotas` ou `ext4` + LVM quotas.

**Docker blkio exemplo (limits):**
```bash
docker run -d --name tenant-app \
  --device-read-bps /dev/nvme0n1:10mb \
  --device-write-bps /dev/nvme0n1:20mb \
  myregistry/tenant-app:latest
```

**XFS project quota (exemplo resumido):**
```bash
# criar projectid para volume tenant
xfs_quota -x -c 'project -s tenant123' /mnt/data
xfs_quota -x -c 'limit -p bhard=20G tenant123' /mnt/data
```

---

## Storage — quotas e estratégias
- **Volumes por tenant**: cada tenant tem volume nominal com quota definida (LVM, ZFS, XFS project quotas).
- **Tiered storage:** pequenos volumes locais NVMe para dados quentes + S3/objects para persistência e arquivamento.
- **Snapshots/Backups:** definir RPO/RTO por plano e automatizar snapshots incrementais.

**Exemplo LVM thin for tenant:**
```bash
lvcreate -V 50G -T vg0/thinpool -n tenant123_lv
mkfs.xfs /dev/vg0/tenant123_lv
mount /dev/vg0/tenant123_lv /var/lib/docker/volumes/tenant123
```

---

## Network — limitações por tenant
- Usar TC (`tc qdisc`) para controlar banda e latência por network namespace (por tenant network).
- Limitar conexões com `conntrack`/firewall rules e quotas para evitar DoS interno.

**tc example (egress limit 10mbit):**
```bash
# attach to veth interface used by tenant network
tc qdisc add dev veth-tenant123 root tbf rate 10mbit burst 32kbit latency 400ms
```

---

## Swap e oom policies
- Evitar swap para production; preferir `MemoryReservation` e limites ajustados.
- Ajustar `oom_score_adj` para proteger processos essenciais; permitir OOM killer direcionado ao container que excede.

---

## Isolamento avançado (opções para casos críticos)
- **LXD/LXC:** contas isoladas de system containers com cgroups dedicados; bom para isolamento de recursos e rede.  
- **MicroVMs (Firecracker):** microVMs para tenants que exigem isolamento quase-VM com overhead menor que VMs tradicionais.  
- **gVisor / Kata Containers:** sandboxing adicional para workloads não confiáveis.

---

## Políticas de quota e billing mapping
- CPU: cobrar por *vCPU-hours* (ex.: 0.5 vCPU × horas).  
- Memória: cobrar por GB-mês.  
- Storage: cobrar por GB armazenado + IOPS/throughput quando aplicável.  
- Network: cobrar tráfego de saída (egress) por GB.  
- Fornecer alertas e thresholds antes do corte; políticas de corte automático (suspensão soft) devem ser configuráveis via plano.

---

## Monitoramento e alertas por tenant
- Exporters por nó: `node_exporter`, `cAdvisor` (metrics per container).  
- Prometheus com labels `tenant_id` e regras de alerta por tenant.  
- SLI/SLO por tenant: disponibilidade, latência e recursos consumidos.

**Prometheus example scrape (per container labeling):**
```yaml
- job_name: 'docker_containers'
  metrics_path: /metrics
  static_configs:
    - targets: ['127.0.0.1:9323']
  relabel_configs:
    - source_labels: ['__meta_docker_container_label_tenant']
      target_label: 'tenant'
```

---

## Enforcement workflow (automação)
1. Onboard tenant com quotas default.  
2. CI/CD deploya containers com flags de recurso aplicadas.  
3. Monitor coleta métricas; alertas acionam se > 80% quota.  
4. Automação aplica políticas: throttling → notificação → suspensão temporária (soft cutoff) → escalonamento humano.  
5. Billing ligado a thresholds e ações automatizadas (ex.: bloquear deploy se fatura vencida).

---

## Exemplo: política automatizada (pseudocódigo)
```bash
if tenant_cpu_usage > tenant_cpu_quota * 1.2 for 5m:
  throttle tenant (reduce cpushares)
  send alert to tenant owner
  if persists 30m:
    scale down non-critical services in tenant project
    notify ops
```

---

## Testes e validação
- **Stress test CPU:** gerar CPU burn para um tenant e validar que outros tenants mantêm performance.  
- **Stress test I/O:** fio em volume do tenant; validar limites de IOPS/throughput.  
- **Failover de storage:** simular perda de nó e validar restore de snapshot.  
- **Quota exhaustion:** testar comportamento quando storage/IO/CPU alcançam limites (throttling vs kill).

---

## Checklist de implementação
- [ ] Templates de deploy aplicam flags de CPU/mem/blkio por tenant.  
- [ ] Volumes criados via LVM/XFS/ZFS com quotas por tenant.  
- [ ] tc ou mecanismo equivalente aplicada nas interfaces de tenant.  
- [ ] Prometheus/Grafana configurados com métricas por tenant.  
- [ ] Alertas automatizados e playbooks de remediação.  
- [ ] Políticas de billing ligadas a métricas e thresholds.  
- [ ] Planos de escalonamento (vertical/horizontal) documentados e testados.

---

## Notas finais
- Comece com limites conservadores e ajustáveis por plano.  
- Monitorar uso real e ajustar headroom; revise políticas trimestralmente.  
- Para clientes com requisitos de isolamento extremo, oferecer opção LXD/VM ou microVM (premium).
