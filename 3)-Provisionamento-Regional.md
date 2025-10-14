# Provisionamento Regional

## Objetivo
Descrever passo-a-passo o provisionamento de infraestrutura por região para a plataforma Coolify PaaS/SaaS: templates de VMs, rede, registro de nós no control-plane, registry mirrors, balanceadores regionais, backup e playbooks de failover. Esta página foca em procedimentos automatizáveis (IaC + Ansible), validações e checklist operacional para deixar cada região pronta para receber tenants.

---

## Visão geral do modelo regional
- **Região**: agrupamento lógico/geográfico (ex.: `sa-east-1`, `us-east-1`).  
- **Zona/Availability domain**: (opcional) subdivisão da região para resiliência.  
- **Nó de Controle**: executa serviços da plataforma (registry cache, monitoring, backups, proxy do Coolify).  
- **Nós de Execução**: onde rodam containers dos tenants (mínimo 2 por região para HA).  
- **Load Balancer regional**: TLS termination, health checks e roteamento para nós.  
- **Registry Mirror**: cache local das imagens Docker para reduzir latência e tráfego inter-regional.  
- **Storage local + object storage**: volumes locais de alta performance + replicação para object storage (S3/MinIO).

---

## Requisitos mínimos por região (exemplo inicial para ~100 tenants)
- 2 nós de execução: 24–32 vCPU, 128–192GB RAM, NVMe 1–2TB (para containers e volumes).  
- 1 nó de controle: 8–16 vCPU, 32–64GB RAM, 1TB NVMe (monitoring, registry, backup coordinator).  
- 1 load balancer (managed ou VM em HA pair).  
- Rede privada (VPC/VNet), subnets públicas para LB e privadas para nós.  
- Storage replicado para backups (object storage regional, min. 1 TB).

---

## Padrão de provisionamento (IaC + config management)
- **Terraform**: provisiona VMs, redes, IPs públicos, security groups, block storage, e registros DNS básicos.  
- **Ansible**: configura sistema operacional, instala Docker, configura cgroups, instala agente Coolify e ferramentas (prometheus node exporter, cadvisor).  
- **Scripts CI**: pipeline que injeta tokens/secrets temporários (via Vault/GitHub Secrets) para conectar nós ao Coolify master.

---

## Estrutura de repositórios recomendada
- `infra/terraform/regions/sa-east-1/` → templates regionais.  
- `infra/ansible/playbooks/bootstrap-nodes.yml` → instala Docker, dependências e registra o node no Coolify.  
- `infra/ansible/roles/coolify-agent/` → role para instalar e configurar o agent.  
- `docs/region-onboarding.md` → playbooks e runbooks operacionais.

---

## Exemplo Terraform (snippet simplificado)
```hcl
provider "aws" {
  region = "sa-east-1"
}

resource "aws_instance" "coolify_node" {
  count         = 2
  ami           = var.ami_id
  instance_type = var.node_type
  tags = {
    Name   = "coolify-node-${count.index + 1}"
    Region = "sa-east-1"
  }
  root_block_device {
    volume_size = 200
    volume_type = "gp3"
  }
}
````

---

## Exemplo Ansible — bootstrap do node

```yaml
- name: Bootstrap Coolify Node
  hosts: coolify_nodes
  become: yes
  tasks:
    - name: Update apt and install deps
      apt:
        name:
          - apt-transport-https
          - ca-certificates
          - curl
          - gnupg
        state: latest
        update_cache: yes

    - name: Install Docker
      apt:
        name: docker.io
        state: present

    - name: Install docker-compose
      apt:
        name: docker-compose
        state: present

    - name: Copy coolify agent install script
      copy:
        src: files/install-coolify-agent.sh
        dest: /tmp/install-coolify-agent.sh
        mode: '0755'

    - name: Run coolify agent installer
      shell: /tmp/install-coolify-agent.sh --token "{{ coolify_agent_token }}" --master "{{ coolify_master_url }}"
```

---

## Registrar nós no Coolify (Multiple Servers)

1. Gerar token de registro no Coolify master (control-plane).
2. No playbook Ansible, injetar `COOLIFY_AGENT_TOKEN` e `COOLIFY_MASTER_URL`.
3. Executar o instalador/agent que se conecta ao master e registra o node.
4. Verificar no painel Coolify → Settings → Multiple Servers que o node consta como *online*.

**Validação:** `curl -k https://coolify-master.local/api/v1/servers` ou via UI.

---

## Registry regional / mirror

* **Motivação:** reduzir latência e custo de egress quando nós puxam imagens.
* **Opções:** Docker Distribution (registry:2) com TLS + autenticação; ECR/GCR com replicação; MinIO gateway + registry mirror.
* **Estratégia:** CI → push central → job de replicação (skopeo) para mirrors regionais ou pull-through cache.

**Exemplo skopeo para replicar imagens:**

```bash
skopeo copy docker://central-registry/myorg/app:sha-abcdef docker://mirror.sa-east-1/myorg/app:sha-abcdef
```

---

## Load Balancer regional e DNS

* **LB responsibilities:** TLS termination (opcional), health checks, rate-limiting, WAF.
* **Configuração:** healthchecks apontando para `/health` dos containers ou endpoint `/coolify/health`.
* **DNS:** Route53/Cloudflare georouting para apontar `app.example.com` ao LB regional por latência/geografia.

---

## Rede e segurança

* Subnets privadas para nós; regras de firewall para permitir somente:

  * tráfego do LB (HTTP/HTTPS) para nodes,
  * tráfego de controle do Coolify master para agents,
  * acesso a registry mirror na porta 5000/443.
* VPN / WireGuard entre regiões para tráfego de controle se necessário.

---

## Storage e backup regional

* **Volumes locais** (NVMe) para dados de container; snapshots diários para object storage.
* **Backup DB** do control-plane: dump diário + WAL shipping para storage central.
* **Estratégia cross-region**: replicar backups críticos para outra região (RPO/RTO definidos por plano).

---

## Observability e serviço de plataforma

* Deployar stack mínima por região:

  * Prometheus node_exporter + cAdvisor,
  * Promtail + Loki (logs),
  * Grafana (dashboards regionais / federados).
* Registrar todos os endpoints do region control-plane no monitoring central.

---

## Procedimento de Onboarding de uma nova região (resumido)

1. Criar infraestrutura (Terraform) — VMs, subnets, LB, volumes.
2. Executar Ansible bootstrap para instalar Docker e dependências.
3. Provisionar registry mirror e configurar autenticação.
4. Registrar nós no Coolify master (Multiple Servers).
5. Criar Destinations (Docker networks) pré-configuradas para tenants.
6. Configurar Prometheus / Grafana / Loki regionais.
7. Atualizar DNS global (Route53/Cloudflare) com pool da nova região.
8. Testes de validação e failover.

---

## Testes de validação (essenciais)

* **Smoke deploy**: deploy de app de teste para cada node; verificar pull do registry regional e healthcheck.
* **Failover LB**: simular desligamento de um node e validar que LB remove o node.
* **Sync images**: push no central → validar replicação para mirror.
* **Backup & restore**: criar e restaurar snapshot de volume e DB.
* **Security tests**: scanning de portas e regras de firewall; validar VPN tunel.

---

## Playbooks de emergência / failover

* **Node failure**: automatizar criação de novo node via Terraform + Ansible; registrar no Coolify e reattach volumes via snapshot.
* **Region down**: DNS failover para região secundária (automatizado via Route53 health checks).
* **Registry outage**: fallback para central registry ou pull-through cache.

---

## Automação recomendada

* GitOps para infra (Terraform) e config (Ansible) com PRs revisados.
* Pipelines CI para replicação de imagens regionais.
* Jobs cron (ou Kubernetes CronJob) para snapshots, testes de integridade e saúde dos nodes.

---

## Checklist final de Provisionamento Regional

* [ ] Template Terraform para região criado e versionado.
* [ ] Playbook Ansible de bootstrap e instalação testado.
* [ ] Registry regional (mirror) rodando com TLS e autenticação.
* [ ] Coolify Master configurado e tokens para registros gerados.
* [ ] Nodes registrados (Multiple Servers) e `online`.
* [ ] LB configurado com healthchecks e TLS.
* [ ] DNS global atualizado com entrada da nova região.
* [ ] Monitoring (Prometheus/Grafana/Loki) ativo na região.
* [ ] Backups automáticos e testes de restore executados.
* [ ] Runbooks de failover e criação de nodes documentados.

---

## Notas e recomendações

* Comece com uma região piloto (teste) antes de replicar para múltiplas regiões.
* Automatize tudo: o objetivo é que criar uma nova região seja um `terraform apply` + `ansible-playbook` e validação automática.
* Documente o runbook de rollback e teste-o periodicamente.
