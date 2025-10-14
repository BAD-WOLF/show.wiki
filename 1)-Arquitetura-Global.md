# Arquitetura Global

## Objetivo
Definir a arquitetura global e regional necessária para transformar um fork self-hosted do Coolify em uma plataforma PaaS/SaaS multi-região. Este documento descreve topologia, componentes, fluxos de deploy e tráfego, exemplos práticos de configuração (templates), checklist de implantação e testes de validação. A proposta parte do princípio de **não usar Kubernetes inicialmente**, usando instâncias Linux + Docker + Coolify (Multiple Servers), com caminho de migração para K8s quando necessário.

---

## Visão geral da arquitetura
- **Edge / DNS Global:** roteamento geográfico/latency/anycast (Route 53, Cloudflare, Global Accelerator) que direciona usuários ao endpoint regional mais próximo.
- **Região (cada região):**
  - Load Balancer regional (terminação TLS, WAF leve).
  - Cluster de nós Coolify (mínimo 2 nós por região) executando Docker e agentes do Coolify.
  - Registry Docker regional (mirror/cache).
  - Serviços de infraestrutura regionais: Prometheus, Grafana, logging (Vector/Fluentd), backups.
- **Control Plane:** instância(s) Coolify master que gerenciam Teams/Projects e orquestram deploys para nós regionais (Multiple Servers).
- **Storage:** volumes persistentes por tenant, com snapshot/backup automatizados.
- **Networking opcional:** malha/VPN entre nós (WireGuard/Tailscale) para tráfego de controle seguro.

ASCII-diagrama:
```

Usuário -> DNS Global -> Load Balancer Regional -> [Coolify Node A, Coolify Node B, ...] -> Registry Regional -> Monitoring / Logging / Backups

````

---

## Componentes e responsabilidades

### Edge / DNS Global
- **Responsabilidade:** rotear ao endpoint regional ideal (latency/geolocation/failover).
- **Opções:** AWS Route 53 (latency/geolocation), Cloudflare Load Balancing (geo steering + health checks), AWS Global Accelerator.
- **Configuração prática:** criar records e políticas de roteamento para IPs dos LBs regionais.

### Load Balancer Regional
- **Responsabilidade:** TLS termination (ou passthrough), WAF leve, health checks, distribuição para nós Coolify.
- **Opções:** Managed (ALB, Cloud LB) ou self-hosted (Nginx, HAProxy, Traefik em HA).
- **Requisitos:** health checks configuráveis, regras para encaminhar para containers dos tenants, evitar sticky sessions quando possível (apps devem ser stateless).

### Cluster de nós Coolify (por região)
- **Responsabilidade:** hospedar containers dos tenants; executar o agente/serviço de Multiple Servers para replicação e deploy.
- **Recomendações:** mínimo 2 nós (active/active); nó de controle separado para serviços da plataforma; Docker configurado com cgroups habilitados.

### Registry Docker (geo-replicado ou mirror)
- **Responsabilidade:** armazenar imagens Docker e reduzir latência de pulls.
- **Opções:** registry privado (docker-distribution) com espelhamento; registries gerenciados (ECR/GCR) com replicação.
- **Boas práticas:** cache por região, autenticação token integrada ao Coolify, TLS obrigatório.

### Observability e Telemetria
- **Stack sugerida:** node_exporter, cAdvisor, Prometheus (regional + central), Grafana, Alertmanager.
- **Métricas importantes:** por tenant (CPU, memória, I/O, tráfego), latências, health checks, logs de auditoria.

### Backup e Persistência
- **Abordagem:** volumes por tenant com snapshot periódico; dumps de bancos (cron + armazenamento central); políticas de retenção definidas por plano.
- **Recomendação:** armazenar backups em storage replicado (S3/compatible) por região e replicar metadados para control-plane central.

---

## Fluxo de deploy e tráfego (exemplo)
1. Desenvolvedor faz push → CI constrói imagem e publica no registry central/mirror regional.
2. Control Plane (Coolify master) cria job de deploy para o projeto/tenant.
3. Master notifica nós regionais (Multiple Servers): cada nó puxa a imagem do registry regional e cria containers na Destination (rede isolada do tenant).
4. Load Balancer regional recebe tráfego TLS e encaminha para container do tenant em um nó saudável.
5. Observability coleta métricas; Alertmanager envia alertas se thresholds violados.

---

## Exemplo prático: preparar 1 região (2 nós + LB + registry mirror)

### Passo A — Provisionar VMs
- VM LB: Ubuntu 22.04, Nginx/Traefik, portas 80/443.
- VM Node A e Node B: Ubuntu 22.04, Docker 24+, Coolify agent.
- Recomendações de segurança: SSH com chave, UFW/iptables mínimo, time sync (chrony), usuários e logs centralizados.

### Passo B — Registry regional (opcional)
```bash
docker run -d --restart=always --name registry \
  -v /opt/registry/data:/var/lib/registry \
  -e REGISTRY_STORAGE_FILESYSTEM_ROOTDIRECTORY=/var/lib/registry \
  -p 5000:5000 registry:2
# Proteja com TLS/htpasswd via Nginx/Traefik
````

### Passo C — Instalar Coolify master e adicionar nós

* Instalar Coolify (seguir docs do fork).
* No UI/CLI do Coolify master → Multiple Servers → Add Server (IP, token/credentials).
* Nos nodes, executar agent/installer conforme instruções do fork para conectar ao master.

### Passo D — Configurar Destination (rede isolada) por tenant

* Criar Docker network por tenant (via Coolify Destinations) para isolar tráfego interno.
* Garantir que cada tenant tenha volumes e variáveis de ambiente isoladas.

### Passo E — Configurar Load Balancer (exemplo Nginx terminando TLS)

```nginx
upstream coolify_region {
    server 10.0.1.10:443;
    server 10.0.1.11:443;
}

server {
    listen 443 ssl;
    server_name app.example.com;

    ssl_certificate /etc/ssl/certs/fullchain.pem;
    ssl_certificate_key /etc/ssl/private/privkey.pem;

    location / {
        proxy_pass https://coolify_region;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### Passo F — Configurar DNS Global

* Route 53: criar records A/AAAA para cada LB regional com routing policy (latency/geolocation).
* Cloudflare: configurar Load Balancer com pools regionais e health checks.

---

## Templates e snippets úteis

### docker-compose (exemplo simplificado para Coolify)

```yaml
version: '3.8'
services:
  coolify:
    image: myfork/coolify:latest
    restart: always
    environment:
      NODE_ENV: production
      # outras envs específicas do fork
    ports:
      - "3000:3000"
    volumes:
      - coolify_data:/data
volumes:
  coolify_data:
```

### Healthcheck simples (script)

```bash
#!/bin/bash
curl -fS --max-time 5 https://app.example.com/health || exit 1
```

### Docker run com limites (exemplo para limitar container do tenant)

```bash
docker run -d --name tenant-app \
  --memory="512m" --cpus="0.5" \
  --network tenant_network \
  -v tenant_volume:/data \
  myregistry/tenant-app:latest
```

---

## Checklist de implantação regional

* [ ] VMs provisionadas e atualizadas.
* [ ] Docker instalado e configurado (cgroups, limites habilitados).
* [ ] Registry regional configurado (fim a fim testado).
* [ ] Coolify master instalado e acessível.
* [ ] Nós regionais adicionados ao master (Multiple Servers) e conectados.
* [ ] Destinations (redes isoladas) criadas para tenants de teste.
* [ ] Load Balancer configurado com TLS e health checks.
* [ ] DNS global configurado apontando para LBs regionais.
* [ ] Deploy de teste: container puxa imagem, inicia, app acessível via LB.
* [ ] Métricas básicas visíveis em Prometheus/Grafana.
* [ ] Backups automáticos configurados (volumes + DB dumps).

---

## Testes de validação (mínimos recomendados)

1. **Smoke test:** deploy simples → verificar logs e endpoint de health.
2. **Failover regional:** derrubar um nó e validar que LB continua roteando para nó saudável.
3. **Geo-routing:** testar resolução DNS a partir de diferentes regiões (ou `curl --resolve`) para validar direcionamento.
4. **Image sync:** push de nova imagem → verificar pull em todos os nós regionais.
5. **Isolamento de rede:** deploy em tenant A tentando acessar recurso de tenant B — deve falhar.
6. **Resource limit test:** gerar consumo excessivo em um tenant e verificar que outros tenants não são impactados (cgroups aplicados).

---

## Gotchas e limitações (contornos)

* **Multiple Servers é experimental:** comportamento pode variar entre versões do Coolify; testar intensamente no fork.
* **Stateful apps e balanceamento:** se apps mantêm estado local, usar sticky sessions ou externalizar state (Redis, S3). Preferir apps stateless.
* **Sincronização de imagens:** usar mirrors regionais ou pipeline CI que publique em todos os mirrors.
* **Cotas de recursos:** configurar limites de Docker; sem limites, tenants podem esgotar recursos do host.
* **Volumes locais e failover:** volumes locais dificultam failover transparente; considerar soluções de storage replicado ou restore/documented failover.
* **TLS termination:** decidir entre Edge TLS (global) e LB regional; preferência por TLS regional para criptografar tráfego intra-região.

---

## Referências usadas na investigação

* Recursos do Coolify (Multiple Servers, Destinations, Teams/Projects).
* Docker docs (resource constraints, networking, volumes).
* DNS global / roteamento geográfico (AWS Route 53, Cloudflare, Global Accelerator).
* Padrões de observability (Prometheus, Grafana) e práticas de backup em ambientes containerizados.

---

## Próximas ações técnicas recomendadas

1. Implementar registry mirror regional e validar performance de pulls.
2. Criar IaC (Terraform) para provisionamento de VMs, LBs e registros DNS regionais.
3. Criar playbooks Ansible para bootstrap de nós (instalação Docker, agent do Coolify, configuração mínima).
4. Implementar pipeline CI que publique imagens em registry central e mirrors regionais.
5. Elaborar testes automatizados (smoke, failover, isolamento) e integrar ao pipeline de validação.
