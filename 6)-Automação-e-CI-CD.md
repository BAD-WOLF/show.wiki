# Automação e CI/CD

## Objetivo
Descrever, em detalhes práticos e prontamente copiáveis, a **camada de automação CI/CD** para construir, testar, publicar e implantar aplicações na plataforma Coolify PaaS/SaaS. Inclui pipelines de build, segurança (scans/signing), replicação multi-região de imagens, triggers para o Coolify (deploys), estratégias de rollout (canary / blue-green), rollback automatizado e integração com IaC.

---

## Princípios arquiteturais
- **Imagens imutáveis**: builds via CI geram imagens com tags semânticas (sem `latest` em produção).  
- **Separation of concerns**: pipeline de build → pipeline de release → pipeline de infra.  
- **Single source of truth**: versões e releases vinculadas a tags Git.  
- **Promotion flow**: imagens promovidas entre registries/mirrors (dev → staging → prod).  
- **Security in pipeline**: image scanning (Trivy), signing (cosign), SCA e secrets scanning.  
- **Observability**: cada pipeline emite métricas e logs integrados a Prometheus/Grafana e alertas.  

---

## Componentes do fluxo CI/CD
- **Repos**: GitHub / GitLab (mono-repo ou multi-repo).  
- **CI runners**: GitHub Actions / GitLab CI / self-hosted runners (para builds privados).  
- **Registry**: registry central + mirrors regionais (docker-distribution, ECR, GCR).  
- **Artifact store**: object storage (S3-compatible) para releases e backups.  
- **Scanner & signer**: Trivy / Clair / GRYPE para scans; cosign para assinatura de imagens.  
- **Orquestrador de deploy**: Coolify API (control-plane) para disparar implantações nos nós regionais.  
- **IaC pipelines**: Terraform + Atlantis/CI para provisionamento de infra.  
- **Secret manager**: HashiCorp Vault / AWS Secrets Manager / GitHub Secrets.  

---

## Convenções de versão e tags
- Tags semânticas: `vMAJOR.MINOR.PATCH` (ex.: `v1.2.3`).  
- Build metadata: `v1.2.3+build.20251014-abcdef`.  
- Canal de promoção: `dev` (tag `:branch`), `staging` (tag `stg`), `prod` (tag `v*`).

---

## Modelo de pipelines (alto nível)
1. **On push / PR**: run lint, tests, security scans (SAST/SCA).  
2. **On merge to main / tag**: build multi-arch image, scan, sign, push to registry central.  
3. **Promotion job**: replicate image to mirrors regionais (orchestrated by CI).  
4. **Trigger deploy**: call Coolify API to create deploy job for specific region(s) / tenants.  
5. **Post-deploy validation**: smoke tests, healthchecks, metrics check.  
6. **Canary / rollout**: incrementally aumentar tráfego; monitorar; promover/rollback.  

---

## Exemplo: GitHub Actions (workflow completo — produção)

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
          # deploy to staging first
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

## Exemplo: GitLab CI (snippet de promoção e deploy)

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

* **Skopeo** para copiar imagens entre registries sem puxar localmente.
* **Registry mirroring**: configurar mirrors regionais que recebem imagens via CI.
* **Push pattern**: push da imagem para registry central + CI job que espelha para mirrors regionais (skopeo copy).
* **Cache / pull-through**: usar registry mirror com cache pull-through para reduzir tráfego.

Exemplo `skopeo`:

```bash
skopeo copy docker://myregistry.example.com/myorg/app:sha-abcdef \
  docker://mirror.sa-east-1.example.com/myorg/app:sha-abcdef
```

---

## Segurança no pipeline

* **Secrets**: não hardcodear secrets; usar GitHub Secrets, Vault ou AWS Secrets Manager.
* **Scanning**: Trivy/GRYPE no build; Snyk (opcional) para SCA.
* **Image signing**: cosign para garantir provenance; validar assinatura antes do deploy.
* **SBOM**: gerar SBOM (CycloneDX/ SPDX) no build e armazenar com o release.
* **Least privilege**: runners com credenciais limitadas; credenciais rotativas.

---

## Triggers para Coolify (deploys programáticos)

* **Deploy API payload (exemplo)**:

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

* **Webhook responses**: Coolify deve retornar job id e endpoint para status; o pipeline deve poll/subscribe ao status e executar validações ou rollback.

---

## Estratégias de rollout e rollback

### Canary

1. Deploy canary em 5% dos réplicas (ou 1 pod/container).
2. Rodar smoke tests / métricas (error rate, latency).
3. Se OK → aumentar gradualmente (25% → 50% → 100%).
4. Se NOK → rollback automático para imagem anterior.

### Blue-Green

1. Criar nova stack (verde) ao lado da atual (azul).
2. Executar validações na verde.
3. Trocar tráfego no LB (swap) para verde quando validar.
4. Se NOK → rollback swap para azul.

### Rollback automático (pseudo)

```bash
# recebido status "failed" do Coolify
curl -X POST "https://coolify.example.com/api/v1/rollback" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"project":"tenant-app","to_image":"myregistry/...:sha-prev"}'
```

---

## Testes automatizados na pipeline

* **Unit + Integration** (pré-build).
* **Image smoke tests**: container run + healthcheck.
* **Contract tests / e2e**: testes de ponta a ponta em staging.
* **Chaos / resilience tests**: desligar réplica e validar rollbacks.
* **Performance baseline**: comparadores de SLIs para detectar regressões.

---

## Integração com IaC

* **Separate pipeline** para infra (Terraform): `plan` → PR review → `apply` executado por runner com credenciais controladas (ou Atlantis).
* Criar outputs Terraform com IPs de LBs, registries e endpoints que pipelines CI consomem como variáveis.
* Exemplo: job de CI que atualiza DNS quando nova região é provisionada (ler outputs do Terraform).

---

## Observability e feedback do pipeline

* Emitir métricas (build duration, failure rate) para Prometheus.
* Logs centralizados (ELK/Vector) por job.
* Integrar alertas (Slack/email) para failures críticos (scans com vulnerabilidades críticas, deploy fail).

---

## Policies e governance

* **Branch protection**: require review, pass CI, SCA.
* **Signed commits / tags**: exigir tags GPG para releases (opcional).
* **RBAC no registry**: controlar push/pull por teams.
* **Retention policies**: artifacts e images antigos expirados automaticamente (ex.: 90 dias para dev, 365 para prod).

---

## Checklist operacional (CI/CD)

* [ ] Pipelines de build rodando em PRs e tags.
* [ ] Scans (Trivy/GRYPE) falham build em caso de CVE crítico.
* [ ] Images assinadas e verificação antes do deploy.
* [ ] Replicação para mirrors regionais automatizada e testada.
* [ ] Deploy triggers via Coolify API com polling/webhooks.
* [ ] Rollback automático testado (canary + blue/green).
* [ ] IaC pipelines integrados e outputs consumíveis.
* [ ] Observability (pipeline metrics) integrado a dashboards.
* [ ] Política de retenção e limpeza de artifacts implementada.

---

## Scripts e helpers úteis (exemplos)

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

## Recomendações finais

* Automatize o máximo: builds, scans, sign, replicate, deploy, rollback.
* Comece com um fluxo simples (build → push → deploy staging → manual promote) e evolua para promoção automática com canary.
* Integre segurança cedo (shift-left): SCA, SAST, SBOM, image scanning e signing.
* Use artefatos e logs como fonte de verdade para auditoria (retention policy).
* Documente playbooks de incident response (o pipeline deve poder reverter sem intervenção manual em < 5 min).
