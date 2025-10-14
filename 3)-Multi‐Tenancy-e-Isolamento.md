# Multi-Tenancy e Isolamento

## Objetivo
Projetar a camada de multi-tenancy da plataforma com foco em **isolamento total** entre usuários (tenants), mantendo todos os tenants em uma mesma máquina Linux por região. A arquitetura deve garantir separação de recursos, rede, armazenamento, variáveis de ambiente e logs.

---

## Conceitos fundamentais
- **Tenant:** cada cliente ou projeto independente da plataforma.  
- **Isolamento:** processos, rede e volumes separados para evitar interferência entre tenants.  
- **Destinations (Coolify):** recurso usado para definir onde e como containers de tenants são implantados.  
- **Multi-tenancy no Coolify:** implementada via múltiplos `Projects` e `Destinations` com agents dedicados.

---

## Estratégia de isolamento

### 1. Isolamento de recursos
- Utilizar **cgroups** via Docker para limitar CPU, memória e I/O de containers por tenant.
- Cada container roda em um namespace separado de kernel, garantindo isolamento de processos.
- Aplicar políticas de `ulimit` e quotas de disco se necessário.

**Exemplo:**
```bash
docker run -d \
  --cpus="1" \
  --memory="1g" \
  --pids-limit=256 \
  myregistry/tenant-app:latest
````

---

### 2. Isolamento de rede

* Criar **Docker network** exclusiva para cada tenant.
* Containers de tenants diferentes não compartilham tráfego interno.
* O proxy (Traefik/Nginx) regional conecta-se às redes dos tenants sem expor tráfego lateral.

**Exemplo:**

```bash
docker network create tenant123_network
docker run -d --network tenant123_network tenant123/app
```

**Boa prática:**
Mapear redes com prefixos únicos (ex: `10.10.x.0/24`) e associar regras `iptables` que bloqueiem tráfego entre redes.

---

### 3. Isolamento de volumes e storage

* Cada tenant possui volumes dedicados.
* Evitar compartilhar volumes entre containers de tenants diferentes.
* Backups e snapshots feitos por volume individual.

**Exemplo:**

```bash
docker volume create tenant123_data
docker run -d -v tenant123_data:/app/data tenant123/app
```

**Backup automático:**

```bash
tar czf /backups/tenant123_$(date +%F).tar.gz /var/lib/docker/volumes/tenant123_data
```

---

### 4. Isolamento de variáveis de ambiente e segredos

* Cada tenant armazena suas `envs` e secrets em contextos separados.
* Usar Coolify secrets management por Project.
* Proteger o armazenamento com criptografia em repouso (ex: AES ou disk-level encryption).

---

### 5. Isolamento de logs e métricas

* Logs segregados por tenant em diretórios separados.
* Stack recomendada: Vector/Fluent Bit → Loki → Grafana, com labels `tenant_id`.
* Métricas segregadas no Prometheus com `tenant` label.

**Exemplo Prometheus scrape config:**

```yaml
- job_name: 'tenant123'
  static_configs:
    - targets: ['10.10.1.2:9100']
      labels:
        tenant: 'tenant123'
```

---

### 6. Isolamento de processos e namespaces

* Cada container já possui seu próprio namespace (`PID`, `NET`, `MNT`).
* Garantir execução de containers sem privilégios (`--cap-drop ALL`).
* Proibir uso de `--privileged` e `--network host`.

**Exemplo:**

```bash
docker run -d \
  --cap-drop ALL \
  --security-opt no-new-privileges:true \
  tenant123/app
```

---

### 7. Isolamento de banco de dados

* Usar um banco separado por tenant ou um cluster com schemas isolados.
* Preferência por banco per-tenant em soluções menores (SQLite, PostgreSQL containers dedicados).
* Para escala, usar PostgreSQL multi-schema com política de RBAC.

---

### 8. Isolamento de rede externa

* Controlar saída de containers via `iptables`/`firewalld` ou Docker `--icc=false`.
* Permitir apenas tráfego necessário (API externas, CDN, etc.).
* Monitorar tráfego suspeito por tenant.

---

## Automação via Coolify

1. Criar um **Destination** por tenant.
2. Atribuir containers, volumes e secrets ao Destination.
3. Usar templates de deploy para aplicar recursos automaticamente.
4. Integrar políticas de cgroups e networks customizados no agente do fork.

---

## Checklist de isolamento

* [ ] Cada tenant possui sua rede Docker isolada.
* [ ] Containers com `--cap-drop ALL` e `--security-opt` habilitado.
* [ ] Volumes dedicados e backup individual configurado.
* [ ] Env vars e secrets separados por tenant.
* [ ] Métricas e logs com labels distintos.
* [ ] Limites de CPU, memória e I/O aplicados.
* [ ] Banco de dados segregado por schema ou instância.
* [ ] Teste de isolamento entre tenants validado (rede, disco e API).

---

## Testes recomendados

1. **Rede:** ping entre tenants deve falhar.
2. **Recursos:** tenant A não deve afetar uso de CPU/memória do tenant B.
3. **Logs:** verificar que logs de A não aparecem no diretório de B.
4. **Segredos:** tenant A não consegue ler secrets de tenant B.
5. **Storage:** desmontar volume de B e tentar acessar por A deve falhar.

---

## Futuras extensões

* Introduzir **microVMs (Firecracker)** para isolamento por micro-virtualização.
* Usar **Containerd + gVisor** para sandboxing adicional.
* Integrar políticas de **OPA (Open Policy Agent)** para enforce dinâmico.
