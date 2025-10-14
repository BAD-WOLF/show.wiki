# Automação e Orquestração

## Objetivo
Implementar automação completa de deploy, gestão de servidores, e integração contínua no fork do Coolify, garantindo que o ciclo de vida de aplicações (build, deploy, escala, rollback, monitoramento) ocorra sem intervenção manual.

---

## Visão geral
A automação se baseia em três camadas:
1. **Infraestrutura como Código (IaC):** provisionamento automático de servidores, redes e LBs.
2. **CI/CD Integrado:** pipelines que constroem imagens, atualizam containers e validam deploys.
3. **Coolify Automation Layer:** scripts e APIs que orquestram deploys e manutenção entre regiões.

---

## 1. Infraestrutura como Código (IaC)

### Ferramentas recomendadas
- **Terraform:** provisionamento de VMs, DNS, LB e storage.
- **Ansible:** configuração pós-provisionamento (instalação de Docker, Coolify, dependências).
- **Consul / etcd:** armazenamento de metadados e descoberta de serviços.

### Exemplo básico de Terraform (provisionamento regional)
```hcl
provider "aws" {
  region = "sa-east-1"
}

resource "aws_instance" "coolify_node" {
  ami           = "ami-ubuntu-22.04"
  instance_type = "t3.medium"
  tags = {
    Name = "coolify-node"
    Region = "sa-east-1"
  }
}
```

### Exemplo básico de playbook Ansible (instalação Docker + Coolify agent)
```yaml
- hosts: coolify_nodes
  become: yes
  tasks:
    - name: Install Docker
      apt:
        name: docker.io
        state: present

    - name: Install Coolify Agent
      shell: |
        curl -fsSL https://coolify.io/install.sh | bash
```

---

## 2. Pipeline CI/CD

### Estrutura do fluxo
1. **Build:** CI compila e gera imagem Docker.
2. **Push:** imagem enviada para o registry regional.
3. **Deploy trigger:** pipeline notifica o Coolify via API.
4. **Coolify deploy:** inicia atualização nos nós de destino.
5. **Healthcheck:** valida disponibilidade e reverte em caso de falha.

### Exemplo: GitHub Actions
```yaml
name: Deploy App

on:
  push:
    branches: [main]

jobs:
  build-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Build Docker Image
        run: docker build -t myregistry/tenant-app:latest .

      - name: Push to Registry
        run: |
          echo "${{ secrets.REGISTRY_PASS }}" | docker login myregistry --username user --password-stdin
          docker push myregistry/tenant-app:latest

      - name: Trigger Coolify Deploy
        run: |
          curl -X POST "https://coolify.example.com/api/v1/deploy" \
          -H "Authorization: Bearer ${{ secrets.COOLIFY_TOKEN }}" \
          -d '{"project":"tenant-app"}'
```

---

## 3. Coolify Automation Layer

### Uso da API do Coolify
O fork deve expor e consumir APIs REST para:
- Criar novos projects automaticamente.  
- Adicionar servers ao Multiple Servers.  
- Gerar e revogar tokens de deploy.  
- Executar scripts pós-deploy.  

**Exemplo de criação de projeto via API (simplificado):**
```bash
curl -X POST https://coolify.local/api/v1/projects \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"name": "tenant123", "destination_id": "dest_1"}'
```

---

## 4. Autoscaling e agendamento
- Implementar agente que monitora métricas (CPU, RAM, conexões) e aciona o autoscaling.
- Estratégias:
  - **Vertical scaling:** ajustar limites Docker dinamicamente.
  - **Horizontal scaling:** instanciar novo container via API Coolify.
- Usar **cronjobs automáticos** para limpeza, backup e rotação de logs.

**Exemplo: scale up**
```bash
curl -X POST https://coolify.local/api/v1/scale \
  -d '{"project":"tenant123", "replicas":2}'
```

---

## 5. Deploy progressivo e rollback
- Implementar **blue/green** ou **canary deploys**.
- Validação automática via healthchecks.
- Rollback em caso de falha no endpoint principal.

**Exemplo de verificação healthcheck:**
```bash
curl -f https://tenant123.example.com/health || \
  curl -X POST https://coolify.local/api/v1/rollback -d '{"project":"tenant123"}'
```

---

## 6. Automação de manutenção
- Backups agendados via cron + API Coolify.
- Atualizações automatizadas do core (pull + rebuild).
- Auto-remediação: restart automático de containers com status falho.

---

## 7. Integração de observabilidade automatizada
- Instalar exporters e registrá-los automaticamente no Prometheus via Ansible.
- Criar dashboards por tenant em Grafana via API.
- Alertas automáticos via Webhook ou e-mail integrados com CI/CD.

---

## 8. Workflow completo automatizado
1. Terraform provisiona região.
2. Ansible instala dependências e registra nós.
3. Coolify master registra novos nodes e cria Destinations.
4. CI/CD dispara builds e deploys automáticos.
5. Prometheus/Grafana monitoram tudo.
6. Autoscaler ajusta carga.
7. Backups e limpeza automatizados.

---

## Checklist
- [ ] Infraestrutura provisionada via Terraform.  
- [ ] Coolify master + agents configurados via Ansible.  
- [ ] Pipeline CI/CD funcional (build, push, deploy, healthcheck).  
- [ ] API do Coolify automatizada (projects, deploys, scale, rollback).  
- [ ] Autoscaling e agendamento operando.  
- [ ] Backups, monitoramento e alertas integrados.  
- [ ] Rollback automático testado e validado.  

---

## Boas práticas
- Usar tags Git como versões em deploys automáticos.  
- Manter histórico de deploys e eventos no banco central.  
- Adotar retries e circuit breakers em automações críticas.  
- Evitar credenciais fixas: tokens temporários ou OIDC.  