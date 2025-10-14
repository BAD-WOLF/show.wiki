# Automação e CI/CD

## Objetivo
Descrever, em detalhes práticos e prontamente copiáveis, a **camada de automação CI/CD** e orquestração para construir, testar, publicar e implantar aplicações na plataforma Coolify PaaS/SaaS. Inclui IaC, pipelines de build, segurança (scans/signing), replicação multi-região de imagens, triggers para o Coolify (deploys), estratégias de rollout (canary / blue-green), rollback automatizado, autoscaling, autosserviço e integração com observability.

---

## Princípios arquiteturais
- **Imagens imutáveis**: builds via CI geram imagens com tags semânticas (evitar `latest` em produção).  
- **Separation of concerns**: pipeline de build → pipeline de release → pipeline de infra.  
- **Single source of truth**: versões e releases vinculadas a tags Git.  
- **Promotion flow**: imagens promovidas entre registries/mirrors (dev → staging → prod).  
- **Security in pipeline**: image scanning (Trivy/GRYPE), signing (cosign), SCA e secrets scanning.  
- **Observability**: pipelines emitem métricas e logs integrados a Prometheus/Grafana e alertas.  
- **Automatize ao máximo**: provisionamento (Terraform), configuração (Ansible), deploys (CI → Coolify API), e recuperação.

---

## Componentes do fluxo CI/CD
- **Repos**: GitHub / GitLab (mono-repo ou multi-repo).  
- **Runners**: GitHub Actions / GitLab CI / self-hosted runners (para builds privados).  
- **Registry**: registry central + mirrors regionais (docker-distribution, ECR, GCR).  
- **Artifact store**: object storage (S3-compatible) para releases, SBOM, e backups.  
- **Scanner & signer**: Trivy / GRYPE / Clair; cosign para assinatura; SBOM (CycloneDX/SPDX).  
- **Orquestrador de deploy**: Coolify API (control-plane) para disparar implantações nos nós regionais.  
- **IaC pipelines**: Terraform (+ Atlantis/CICD) para infra; Ansible para bootstrap/config.  
- **Secret manager**: HashiCorp Vault / AWS Secrets Manager / GitHub Secrets.  
- **Observability**: Prometheus, Grafana, Loki para monitorar pipelines e deploys.  
- **Fila/Workers**: Redis / RabbitMQ para processamento assíncrono (builds longos, replicação).

---

## Convenções de versão e tags
- Tags semânticas: `vMAJOR.MINOR.PATCH` (ex.: `v1.2.3`).  
- Build metadata: `v1.2.3+build.20251014-abcdef`.  
- Canais: `dev` (branch), `staging` (tag `stg`/branch), `prod` (tag `v*`).

---

## Modelo de pipelines (alto nível)
1. **On push / PR**: lint, unit tests, SAST/SCA (shift-left).  
2. **On merge to main / tag**: build multi-arch, scan, sign, push para registry central.  
3. **Promotion job**: replicar imagem para mirrors regionais (skopeo ou registry replication).  
4. **Trigger deploy**: chamar Coolify API para criar job de deploy em região(s)/tenants.  
5. **Post-deploy validation**: smoke tests, healthchecks, métricas SLI/SLO.  
6. **Rollout**: canary / blue-green; monitorar; promover ou rollback automático.  
7. **Housekeeping**: limpar artefatos antigos, retenção, backups.

---

## Exemplo completo: GitHub Actions (build → replicate → deploy → promote)
```yaml
name: CI/CD - Build & Deploy

on:
  push:
    tags:
      - 'v*.*.*'
    branches:
      - main
  pull_request:
    branches: [ main ]

env:
  REGISTRY: myregistry.example.com
  IMAGE_NAME: ${{ env.REGISTRY }}/myorg/tenant-app

jobs:
  unit_tests:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Run unit tests
        run: npm ci && npm test

  build_and_scan:
    needs: unit_tests
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Set up QEMU
        uses: docker/setup-qemu-action@v2
      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2
      - name: Login to registry
        run: echo "${{ secrets.REGISTRY_PASS }}" | docker login ${{ env.REGISTRY }} -u "${{ secrets.REGISTRY_USER }}" --password-stdin
      - name: Build multi-arch image
        run: |
          docker buildx build --platform linux/amd64,linux/arm64 \
            --tag $IMAGE_NAME:${{ github.ref_name }} \
            --tag $IMAGE_NAME:sha-${{ github.sha }} \
            --push .
      - name: Scan image with Trivy
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: $IMAGE_NAME:sha-${{ github.sha }}
      - name: Sign image with cosign
        env:
          COSIGN_PASSWORD: ${{ secrets.COSIGN_PASS }}
        run: |
          COSIGN_EXPERIMENTAL=1 cosign sign --key ${{ secrets.COSIGN_KEY }} $IMAGE_NAME:sha-${{ github.sha }}
      - name: Create release metadata
        run: |
          echo "{\"image\":\"$IMAGE_NAME:sha-${{ github.sha }}\",\"tag\":\"${{ github.ref_name }}\"}" > release.json
      - name: Upload release artifact
        uses: actions/upload-artifact@v4
        with:
          name: release-metadata
          path: release.json

  replicate_to_region_mirrors:
    needs: build_and_scan
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Download release metadata
        uses: actions/download-artifact@v4
        with:
          name: release-metadata
      - name: Replicate image to regional mirrors
        env:
          SRC_IMAGE: $IMAGE_NAME:sha-${{ github.sha }}
          MIRRORS: "mirror.sa-east-1.example.com mirror.us-east-1.example.com"
        run: |
          for M in $MIRRORS; do
            skopeo copy --dest-tls-verify=true docker://$SRC_IMAGE docker://$M/myorg/tenant-app:sha-${{ github.sha }}
          done

  trigger_coolify_deploy:
    needs: replicate_to_region_mirrors
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Trigger deploy on Coolify (regional)
        env:
          COOLIFY_TOKEN: ${{ secrets.COOLIFY_TOKEN }}
        run: |
          curl -s -X POST "https://coolify.example.com/api/v1/deploy" \
            -H "Authorization: Bearer $COOLIFY_TOKEN" \
            -H "Content-Type: application/json" \
            -d "{\"project\":\"tenant-app\",\"image\":\"$IMAGE_NAME:sha-${{ github.sha }}\",\"env\":\"staging\",\"strategy\":\"canary\"}" | jq .
      - name: Wait for post-deploy validation
        run: |
          ./scripts/wait_for_health.sh https://tenant-stg.example.com/health 60

  promote_prod:
    needs: trigger_coolify_deploy
    if: github.ref_type == 'tag'
    runs-on: ubuntu-latest
    steps:
      - name: Trigger prod deploy (coolify)
        env:
          COOLIFY_TOKEN: ${{ secrets.COOLIFY_TOKEN }}
        run: |
          curl -s -X POST "https://coolify.example.com/api/v1/deploy" \
            -H "Authorization: Bearer $COOLIFY_TOKEN" \
            -H "Content-Type: application/json" \
            -d "{\"project\":\"tenant-app\",\"image\":\"$IMAGE_NAME:sha-${{ github.sha }}\",\"env\":\"prod\",\"strategy\":\"blue-green\"}" | jq .
````

---

## Exemplo: GitLab CI (build + scan snippet)

```yaml
stages:
  - test
  - build
  - scan
  - replicate
  - deploy

build:
  stage: build
  image: docker:24
  services:
    - docker:dind
  script:
    - docker build -t $REGISTRY/$CI_PROJECT_PATH:$CI_COMMIT_SHORT_SHA .
    - docker push $REGISTRY/$CI_PROJECT_PATH:$CI_COMMIT_SHORT_SHA
  only:
    - main
    - tags

scan:
  stage: scan
  image: aquasec/trivy:latest
  script:
    - trivy image --exit-code 1 --severity CRITICAL $REGISTRY/$CI_PROJECT_PATH:$CI_COMMIT_SHORT_SHA
  allow_failure: false
```

---

## Replicação multi-região de imagens

* **Skopeo**: copiar imagens entre registries sem puxar localmente.
* **Registry mirroring**: configurar mirrors regionais que recebem imagens via CI.
* **Push pattern**: push para registry central seguido por job que espelha para mirrors regionais.
* **Pull-through cache**: usar registry mirror com pull-through para reduzir egress.

Exemplo `skopeo`:

```bash
skopeo copy docker://myregistry.example.com/myorg/app:sha-abcdef \
  docker://mirror.sa-east-1.example.com/myorg/app:sha-abcdef
```

---

## Segurança no pipeline

* **Secrets**: usar secret managers; não hardcodear secrets; runners com escopos mínimos.
* **Scanning**: Trivy/GRYPE no build; Snyk para SCA.
* **Image signing**: cosign para garantir provenance; verificar assinatura antes do deploy.
* **SBOM**: gerar SBOM (CycloneDX / SPDX) por build e salvar com release.
* **Least privilege**: tokens rotativos, OIDC para runners, políticas RBAC no registry.
* **Gate**: bloquear promoção se CVE crítico detectado.

---

## Triggers para Coolify (deploys programáticos)

Deploy API payload exemplo:

```json
{
  "project": "tenant-app",
  "image": "myregistry.example.com/myorg/tenant-app:sha-abcdef",
  "env": "prod",
  "strategy": "canary",
  "metadata": {
    "git_ref": "v1.2.3",
    "build_id": "20251014-abcdef"
  }
}
```

* Pipeline deve poll/subscribe ao status retornado (job id) e executar validações/rollback conforme resultado.

---

## Estratégias de rollout e rollback

### Canary

1. Deploy canary em 5% dos réplicas (ou 1 container).
2. Rodar smoke tests / métricas (error rate, latency).
3. Se OK → aumentar gradualmente (25% → 50% → 100%).
4. Se NOK → rollback automático para imagem anterior.

### Blue-Green

1. Criar nova stack (verde) ao lado da atual (azul).
2. Validar verde.
3. Trocar tráfego no LB para verde.
4. Se NOK → rollback swap para azul.

### Rollback automático (pseudo)

```bash
curl -X POST "https://coolify.example.com/api/v1/rollback" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"project":"tenant-app","to_image":"myregistry/...:sha-prev"}'
```

---

## Testes automatizados na pipeline

* **Unit + Integration** (pré-build).
* **Image smoke tests**: `docker run` + healthcheck.
* **Contract / e2e**: testes em staging antes de promoção.
* **Chaos / resilience**: simular falhas e validar rollback.
* **Performance baseline**: usar SLI comparators para detectar regressões.

---

## Integração com IaC e Orquestração

* **Terraform** para infra: VMs, redes, LBs, DNS.
* **Ansible** para bootstrap: instalar Docker, agentes do Coolify, exporters.
* **GitOps** (ArgoCD/Flux) para workloads declarativos (se migrar para K8s).
* **Outputs Terraform** consumidos pelas pipelines (IPs, endpoints, tokens temporários).

Exemplo Terraform (snippet):

```hcl
resource "aws_instance" "coolify_node" {
  ami           = "ami-12345"
  instance_type = "t3.xlarge"
  tags = {
    Role = "CoolifyNode"
    Region = "us-east"
  }
}
```

Exemplo Ansible (bootstrap):

```yaml
- hosts: coolify_nodes
  become: yes
  tasks:
    - name: Install docker
      apt: { name: docker.io, state: present }
    - name: Start Coolify agent
      shell: docker run -d --name coolify-agent coollabsio/coolify:latest
```

---

## Automação, Autoscaling e Operações

### Autoescalonamento horizontal (nós)

* Monitorar CPU/RAM via Prometheus.
* Política: quando média sobre 80% → criar novo node via IaC (Terraform) + Ansible bootstrap.
* Novo node registra-se no Coolify master (Multiple Servers) automaticamente.

Pseudo-script:

```bash
if [ $(curl -s 'http://prometheus/api/v1/query?query=avg(node_cpu_seconds_total)' | jq '.data.result[0].value[1]' ) -gt 80 ]; then
  terraform apply -auto-approve
fi
```

### Autoescalonamento vertical (tenants)

* Ajustar limites Docker via `docker update` ou via Coolify API (se suportado).
* Aplicar throttling/graceful degradation antes de suspensão.

### Workers e filas

* Filas (Redis/RabbitMQ) para builds e replicação.
* Autoescalar workers baseado em `queue_length`.

---

## Rotina de manutenção e automações operacionais

* Backups diários (DB dumps + snapshots volumes) com verificação de integridade.
* Limpeza automática de images antigas e volumes órfãos.
* Renovação automática de certificados (Traefik ACME / Certbot).
* Atualizações controladas do core (canary update do control-plane + rollback).

---

## Observability e feedback do pipeline

* Emitir métricas de pipeline (build duration, failure rate) para Prometheus.
* Centralizar logs de pipeline (Vector / ELK / Loki).
* Alertas para falhas críticas (scans críticos, deploy fail).
* Dashboards em Grafana com drilldown por pipeline/tenant.

---

## Policies e governance

* **Branch protection**: exigir revisão, CI verde e scans.
* **Signed commits/tags**: exigir assinatura para releases.
* **RBAC no registry**: controlar push/pull por equipes.
* **Retention**: políticas de expiração para artifacts (ex.: 90 dias dev, 365 prod).
* **Policy-as-code**: Checkov / terraform-compliance para IaC gates.

---

## Scripts e helpers úteis

`wait_for_health.sh`

```bash
#!/usr/bin/env bash
URL=$1
TIMEOUT=${2:-120}
for i in $(seq 1 $TIMEOUT); do
  if curl -sf $URL >/dev/null; then
    echo "healthy"
    exit 0
  fi
  sleep 1
done
echo "timeout waiting for $URL"
exit 2
```

`promote-to-mirror.sh` (skopeo)

```bash
#!/usr/bin/env bash
SRC=$1
DST=$2
skopeo copy --dest-tls-verify=true docker://$SRC docker://$DST
```

---

## Checklist operacional (CI/CD + Escala)

* [ ] Pipelines de build rodando em PRs e tags.
* [ ] Scans (Trivy/GRYPE) falham build em caso de CVE crítico.
* [ ] Images assinadas e verificação antes do deploy.
* [ ] Replicação para mirrors regionais automatizada e testada.
* [ ] Deploy triggers via Coolify API com polling/webhooks.
* [ ] Rollback automático testado (canary + blue/green).
* [ ] IaC pipelines integrados e outputs consumíveis.
* [ ] Observability (pipeline metrics) integrado a dashboards.
* [ ] Política de retenção e limpeza de artifacts implementada.
* [ ] Autoescalonamento de nós e workers testado.
* [ ] Playbooks de incident response e rollback documentados.

---

## Mecanismo de self-service (tenant-facing)

* Portal que consome a API do Coolify para: criar projetos, domínios, templates e disparar deploys.
* Webhooks pós-deploy para notificações (Slack/Email).
* Templates de app (Node/Python/Go) com CI padrão.
* Painel de métricas por tenant (Grafana com RBAC).

---

## Recomendações finais

* Comece simples: build → push → deploy staging → promoção manual. Evolua para canary automatizado.
* Shift-left: integrar segurança e SBOM desde PRs.
* Automatize infra e bootstrap: criar nova região deve ser `terraform apply` + `ansible-playbook`.
* Documente runbooks e teste restores/rollbacks regularmente.
* Controle custos e retenção: políticas automáticas para artifacts e mirrors.

---

## Conclusão

Com a consolidação das práticas de IaC, pipelines seguros, replicação multi-região, e automações de escala e recuperação, a camada de Automação e CI/CD evolui o Coolify fork para operar como um PaaS empresarial: seguro, auditável, escalável e pronto para operação comercial com SLAs.
