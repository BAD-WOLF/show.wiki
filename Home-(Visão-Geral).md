# Visão Geral

## Objetivo deste documento
De forma prática e acionável, a **visão geral** para transformar um fork self-hosted do **Coolify** em uma **plataforma PaaS/SaaS global, automatizada e escalável**, voltada ao mercado (comercial), multi-tenant, com **isolamento completo** (rede, recursos e ambiente) mesmo quando rodando em máquinas Linux compartilhadas.

Este é o *ponto de partida*: define escopo, objetivos mensuráveis, premissas, stakeholders e requisitos de alto nível. Os detalhes técnicos (arquitetura, provisionamento, automação, segurança, billing etc.) serão entregues nas páginas subsequentes.

---

## Sumário rápido (links para a série)
- [Home (Visão Geral)](Home-(Visão-Geral).md)
- [1) Arquitetura Global](1%29-Arquitetura-Global.md)
- [2) Provisionamento Regional](2%29-Provisionamento-Regional.md)
- [3) Multi Tenancy e Isolamento](3%29-Multi‐Tenancy-e-Isolamento.md)
- [4) Gerenciamento de Recursos](4%29-Gerenciamento-de-Recursos.md)
- [5) Automação e CI/CD](5%29-Automação-e-CI-CD.md)
- [6) Monitoramento e Alta Disponibilidade](6%29-Monitoramento-e-Alta-Disponibilidade.md)
- [7) Segurança e Boas Práticas](7%29-Segurança-e-Boas-Práticas.md)
- [8) Observability, Monitoring, Billing, Métricas e Dashboards](8%29-Observability,-Monitoring,-Billing,-Métricas-e-Dashboards.md)
- [9) Limitações do Coolify & Contornos](9%29-Limitações-do-Coolify-&-Contornos.md)

---

## Escopo do projeto
- Transformar um **fork do Coolify** (instância self-hosted base) em produto comercial PaaS/SaaS.  
- Suportar **multi-tenancy** com isolamento total por tenant.  
- Alvo inicial: **~100 tenants por região** (escala horizontal por região).  
- Implantação: servidores Linux (self-hosted / VMs cloud), sem depender de Kubernetes no estágio inicial (possível evolução para Kubernetes).  
- Fornecer automação de build/deploy, monitoramento, billing básico, e políticas de segurança e backup.

---

## Metas e critérios de sucesso (métricas observáveis)
- **Disponibilidade regional:** ≥ 99.9% por região (SLA a definir).  
- **Isolamento:** falha/consumo extremo de 1 tenant **não** degrada serviços de outros tenants (validado por testes de carga).  
- **Escalabilidade:** possibilidade de adicionar nós regionais e crescer 100 → 200 → N tenants mantendo latência e estabilidade.  
- **Automação:** deploys e rollback automáticos a partir de pipelines CI (ex.: GitHub Actions) sem intervenção manual.  
- **Onboarding:** criar um novo tenant (team, network destination, quotas, domínio) com um único playbook automatizado (Ansible/Terraform) em meta inicial: **≤ 15 minutos** (inclui criação DNS/SSL quando aplicável).  
- **Observabilidade:** métricas por tenant (CPU, memória, I/O, tráfego) visíveis em dashboard (Grafana) e audit logs centralizados.

---

## Premissas iniciais
- Você tem (ou criará) um fork do Coolify em um repositório e poderá modificar o core conforme necessário.  
- Deploy inicial será feito em VMs Linux (cloud/metal), sem Kubernetes. Evolução para K8s será considerada quando necessário.  
- Cada tenant receberá quota de recursos controlada por cgroups/Docker; opção premium usará LXD/LXC ou VMs para isolamento mais forte.  
- Haverá registry Docker (privado ou público) para distribuir imagens entre nós regionais.  
- Integração com serviço de billing (Stripe/PayPal ou sistema próprio) será necessária.

---

## Restrições e decisões de projeto (decisões iniciais recomendadas)
- **Iniciar sem Kubernetes**: usar Docker + recurso “Multiple Servers” do Coolify para replicação; migrar a K8s quando auto-scaling e isolamento por namespace/pod tornarem-se requisitos críticos.  
- **Isolamento por padrão em containers**: usar Docker + Destinations (redes) do Coolify + cgroups para quotas. Oferecer LXD/VM por cliente caso precise de isolamento absoluto.  
- **DNS/Edge**: usar DNS geográfico (ex.: AWS Route 53 / Cloudflare Geo / Anycast) ou Global Accelerator para roteamento regional.  
- **TLS:** HTTPS obrigatório; TLS automático via Coolify/Traefik/Certbot.  
- **RBAC:** equipes (teams) e permissões por projeto no Coolify como controle de acesso básico; estender com SSO corporativo (SAML/OIDC) para planos enterprise.

---

## Público-alvo e modelos de oferta
- **Plano Básico**  
  - Container isolado por tenant com quotas de CPU/RAM.  
  - SSL gerenciado, logs básicos, deploys limitados.  
- **Plano Profissional**  
  - Mais recursos (CPU/mem), volumes persistentes, export de logs, backups programáveis.  
- **Plano Enterprise**  
  - Isolamento por LXD/VM, rede dedicada, SSO (SAML/OIDC), SLA customizado, integração com SIEM/monitoring do cliente.

---

## Stakeholders e papéis
- **Product Owner:** define SLAs, preços e roadmap.  
- **DevOps / Infra:** provisiona infraestrutura, automação e day-2 ops.  
- **Eng. Backend (Coolify fork):** customiza core (RBAC, hooks de billing, quotas automáticas).  
- **SRE / SecOps:** políticas de segurança, incident response, hardening.  
- **Support / Onboarding:** processos de criação de conta, suporte técnico e faturamento.

---

## Requisitos iniciais (checklist técnico mínimo)
- [ ] Fork do Coolify em repositório acessível (branch `platform` para customizações).  
- [ ] Repositório de infra (Terraform/Ansible) por região.  
- [ ] Registry Docker (privado) acessível por todos os nós regionais.  
- [ ] DNS global configurável (ex.: Route 53 / Cloudflare) e automação TLS (ACME).  
- [ ] Sistema CI (GitHub Actions/GitLab CI) integrado ao fluxo de build/deploy.  
- [ ] Monitoramento central (Prometheus + Grafana) com métricas por tenant.  
- [ ] Sistema de billing integrado (ex.: Stripe) com webhooks para cortes/usuários.  
- [ ] Playbook de backup e restore (volumes + bancos de dados).

---

## Planejamento de capacidade — estimativa prática

**Premissa por tenant (exemplo conservador):**  
- CPU: 0.5 vCPU garantida  
- Memória: 1.5 GB RAM  
- Storage persistente: 10–20 GB

**Para 100 tenants:**  
- CPU total = 0.5 × 100 = **50 vCPU**  
- RAM total = 1.5 × 100 = **150 GB RAM**  
- Storage total (mínimo) = 10 × 100 = **1 TB**

**Recomendação de nós por região (exemplos):**  
- **Opção A (2 nós grandes):** 2 × (32 vCPU, 192 GB RAM, 2 TB NVMe) → headroom confortável.  
- **Opção B (3 nós médios):** 3 × (24 vCPU, 128 GB RAM, 1.5 TB NVMe).  
- Incluir um **nó de controle** separado para serviços da plataforma (Coolify core, registry cache, monitoring, backups).

> Cálculo verificado passo a passo: 0.5 * 100 = 50 vCPU; 1.5 * 100 = 150 GB RAM. Recomenda-se adicionar 25–50% de headroom para overhead e picos.

---

## Riscos iniciais e mitigação
- **Risco:** tenant com spikes de I/O afeta disco compartilhado.  
  **Mitigação:** usar NVMe com IOPS garantido, separar volumes por tenant, aplicar quotas de I/O (blkio) se suportado.  
- **Risco:** escape de container/permissões indevidas.  
  **Mitigação:** hardening de Docker, kernel/hypervisor atualizados, oferecer LXD/VM como opção isolada para clientes críticos.  
- **Risco:** complexidade operacional ao replicar muitos nós regionais.  
  **Mitigação:** automatizar com Terraform/Ansible, usar imagens base padronizadas, pipelines de infra como código.  
- **Risco:** sincronização de imagens entre regiões.  
  **Mitigação:** registry geo-replicado ou mirror cache por região.
