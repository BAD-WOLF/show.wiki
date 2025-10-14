# Segurança e Boas Práticas

## Objetivo
Definir controles, processos e configurações concretas para proteger a plataforma Coolify PaaS/SaaS (control plane, nós, network, registro de imagens, tenants e dados). Incluir hardening, gerenciamento de segredos, RBAC/SSO, rede segura, detecção/response a incidentes e conformidade.

---

## Princípios de segurança
- **Princípio do menor privilégio:** tudo roda com permissões mínimas; segredos e credenciais rotacionados.  
- **Defesa em profundidade:** múltiplas camadas (network, host, container, aplicação).  
- **Segurança automatizada e testável:** scans automáticos, política IaC seguras, pipelines com segurança shift-left.  
- **Isolamento por design:** rede separada por tenant, volumes isolados, políticas de cotas.  
- **Auditoria e observabilidade:** logs imutáveis e audit trails para toda ação sensível.

---

## Hardening de hosts (nós e LB)

### Sistema operacional
- Distribuição suportada e atualizada (ex.: Ubuntu LTS / Rocky/Alma).  
- Autoupdate crítico opcional; updates planejados via CI/IaC (teste → staging → prod).  
- Desabilitar serviços não necessários (`systemctl disable` / `mask`).  
- Habilitar auditd para registro de eventos sensíveis (`auditctl` rules).

### Kernel e segurança
- Atualizar kernel e aplicar mitigations (CVE patches).  
- Habilitar `sysctl` recomendados:
```bash
# /etc/sysctl.d/99-hardening.conf
net.ipv4.ip_forward=0
net.ipv4.conf.all.rp_filter=1
net.ipv4.conf.default.rp_filter=1
net.ipv4.tcp_syncookies=1
vm.swappiness=10
fs.protected_regular=1
fs.protected_fifos=1
````

* Habilitar SELinux (preferido) ou AppArmor com perfis rigorosos.

### Acesso e autenticação

* SSH com chave pública apenas; desabilitar root login; usar `AllowUsers`/`AllowGroups`.
* MFA para consoles e acesso crítico.
* Uso de bastion host com jumpbox e session recording para acessos humanos.

---

## Hardening de Docker / runtime container

* Executar Docker com `userns-remap` quando aplicável e evitar `--privileged`.
* Bloquear `--cap-add`/`--device` desnecessários; usar `--cap-drop ALL`.
* `no-new-privileges=true` e `seccomp` profile restritivo (padrão Docker + custom rules).
* Evitar `--network host`.
* Usar imagens base minimalistas e assinadas (cosign).
* Ativar Docker Content Trust e validação de assinatura antes do deploy.

**Exemplo de run seguro:**

```bash
docker run -d \
  --user 1000:1000 \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  --security-opt seccomp=/etc/docker/seccomp.json \
  --memory=1g --cpus=0.5 \
  --read-only \
  -v tenant_data:/app/data:ro \
  myregistry/tenant-app:sha-abcdef
```

---

## Network security (infra e tenant isolation)

* Segregação de rede: subnets/overlay por região + network namespace por tenant (Destinations).
* Ingress control: edge WAF (Cloud or self-hosted ModSecurity) + rate-limiting.
* Egress control: políticas para bloquear tráfego desnecessário (DNS, NTP permitidos).
* Firewall host-level (ufw/iptables/nftables): regras deny-by-default e apenas portas necessárias abertas.
* TLS everywhere: TLS 1.2/1.3, HSTS, certificados ACME automáticos para domínios tenants (ou via Traefik/Let’s Encrypt).
* Mutual TLS (mTLS) entre serviços críticos (opcional para control-plane ↔ nodes).

**Exemplo nftables minimal:**

```bash
table inet filter {
  chain input {
    type filter hook input priority 0;
    ct state established,related accept
    iif "lo" accept
    tcp dport 22 ct state new accept
    tcp dport 80 ct state new accept
    tcp dport 443 ct state new accept
    reject with icmpx type admin-prohibited
  }
}
```

---

## Gerenciamento de segredos e credenciais

* Usar um Secret Manager (HashiCorp Vault, AWS Secrets Manager, or Vault OSS).
* Nunca armazenar segredos em Git; CI usa secrets managers ou secret store (GitHub Secrets + OIDC).
* Rotacionar credenciais regularmente; usar short-lived tokens (OIDC, AWS STS).
* Criptografia em repouso (KMS-backed) para discos e backups.

**Exemplo Vault flow (conceitual):**

1. CI assume role bond (OIDC) → obtém token temporário do Vault.
2. Vault retorna secret para runtime do deploy (injetado como env ou mounted file).
3. Após deploy, token expira e credencial não persiste no CI logs.

---

## Autenticação, autorização e RBAC

* Integrar SSO/Identity Provider (IdP): OIDC (Auth0, Keycloak, Okta) ou SAML para planos enterprise.
* Implementar RBAC no Coolify: roles (admin, ops, developer, viewer) e escopos por equipe.
* Provisionamento de usuários via SCIM para clientes enterprise (automação).
* Auditoria de ações críticas (who/what/when) gravada no audit log imutável.

**Boas práticas:**

* Tokens de API com expiry e escopo mínimo.
* Sessões curtas e revoke imediato em demissões/rotinas.

---

## Segurança da cadeia de build e imagens

* Pipeline: SAST, SCA (dependency scanning), container image scanning (Trivy/GRYPE).
* Gerar SBOM (CycloneDX/SPDX) para cada release e armazenar junto à imagem.
* Assinar imagens com cosign e validar assinatura no momento do deploy.
* Imagem imutável (tag sha) nos deploys; evitar `latest`.

**CI snippet (verificação antes do deploy):**

```bash
trivy image $IMAGE && cosign verify --key cosign.pub $IMAGE
```

---

## Registro e monitoramento de segurança

* Centralizar logs de segurança (auditd, Docker daemon, kernel logs, auth logs) em sistema agregador com retenção e capacidades de tamper-evidence (Loki/ELK com WORM).
* IDS/IPS leve: Falco para deteção de comportamento anômalo em containers.
* EDR/Host detection: sensores que reportem para SIEM (ex.: Wazuh, OSSEC, commercial).
* Alerting de incidentes de segurança: rota definida, on-call SRE/SecOps.

---

## Proteção do control plane (Coolify)

* Control plane em rede privada com acesso apenas via LB ou VPN.
* Autenticação forte (SSO + MFA) para painel e APIs.
* Rate limiting e brute-force protections nas APIs.
* Monitorar e limitar ações que podem afetar múltiplos tenants (deploy massivo, delete all).

---

## Políticas de segurança para tenants

* Contrato e acceptable-use policy (AUP) que proíbe atividades abusivas.
* Quotas técnicas e bloqueios automáticos para comportamento suspeito (scanning, DDoS).
* Visibilidade limitada: tenants acessam apenas seus dados/dashboards; ops tem acesso controlado por auditoria.

---

## Segurança de dados e conformidade

* Criptografia em trânsito (TLS) e em repouso (disk-level KMS).
* Classificação de dados e políticas de retenção/eliminação (GDPR/LPD etc).
* Export controls & data residency: deploy regional para atender requisitos de residência de dados.
* Preparação para auditorias: manter evidências de controles, configs IaC versionadas e runbooks.

---

## Gestão de vulnerabilidades e Patching

* Processo de patching regular com janelas de manutenção; atualização de imagens base.
* Vulnerability scanner (Argos/Trivy/Clair) com pipeline que impede deploy quando CVE crítico presente.
* Inventário de ativos (CMDB) ligado ao processo de triagem de CVEs.

---

## Testes de segurança (práticos)

* **SAST/SCA** em cada PR (Snyk/Dependabot/Trivy).
* **DAST** (varredura de aplicações web) em staging antes de promoção.
* **Pentest** anual (3rd-party) e pentests de releases críticos.
* **Red Team / Chaos Security**: simular ataques controlados (elevated permissions, lateral movement).
* **Bug-bounty** program (opcional) para planos enterprise.

---

## Incident Response (IR) e Playbooks

* Preparar runbooks padronizados (incidentes comuns: RCE, data leak, privilege escalation).
* Equipe on-call definida (SRE + SecOps).
* Comunicação: playbooks com templates de comunicação para clientes e canais de escalonamento.
* Forensics: preservar artifacts (logs, snapshots, memory if needed) com cadeia de custódia.

**Playbook básico (data leak):**

1. Isolar host/container afetado (network isolate).
2. Recolher logs e snapshot do volume (forensics).
3. Rotacionar credenciais expostas via Vault/KMS.
4. Notificar stakeholders e clientes afetados conforme contrato/regulatório.
5. Post-mortem e medidas corretivas.

---

## Segurança operacional (procedimentos)

* Least-privilege para CI runners e service accounts.
* Rotina de revisão de ACLs/roles trimestral.
* Hardening e revisão de IaC (policy as code) com ferramentas como Checkov/Terraform-compliance.
* Backup key management: KMS with hardware-backed keys where possible.

---

## Checklist de segurança (prático)

* [ ] Hosts com updates automáticos planejados e kernel atual.
* [ ] SSH só com chaves, bastion host e MFA.
* [ ] Docker runtime configurado com seccomp, no-new-privileges e userns enabled.
* [ ] Segregação de rede e firewall deny-by-default.
* [ ] Secrets manager integrado (Vault/Secrets Manager).
* [ ] Imagens assinadas (cosign) e verificadas antes do deploy.
* [ ] SSO + RBAC configurado e SCIM onde aplicável.
* [ ] IDS/EDR/Runtime detection (Falco, Wazuh) habilitados.
* [ ] Scans automáticos SAST/SCA/DAST nas pipelines.
* [ ] Logs de auditoria centralizados com retenção e WORM proteção.
* [ ] Playbooks IR documentados e testados (tabletop exercises).
* [ ] Política de backup e DR testada.
* [ ] Processo de patching e gestão de vulnerabilidades ativo.
* [ ] Revisões de conformidade e documentação para auditoria.

---

## Notas finais

* Segurança é um processo contínuo; priorizar ações que reduzem risco rapidamente (segit).
* Automatizar controles sempre que possível (policy-as-code, IaC scans, pipeline gates).
* Documentar claramente os níveis de responsabilidade (provider vs platform vs tenant) no contrato/ToS.

