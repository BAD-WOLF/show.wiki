# **Wiki – Home: Visão Geral**

## Objetivo

Transformar o Coolify em uma **plataforma global, automatizada e escalável (PaaS/SaaS)**, self-hosted, destinada a **uso comercial**.
A solução deverá suportar múltiplos tenants (até 100 por região), garantindo **isolamento total de recursos, rede e ambiente**, mesmo em uma única máquina Linux.

## Funcionalidades Principais

1. **Multi-tenancy seguro**: Cada cliente terá seu próprio ambiente isolado (aplicações, bancos de dados, rede).
2. **Implantação automatizada**: Build e deploy de aplicações totalmente automatizados com CI/CD.
3. **Escalabilidade regional/global**: Suporte a múltiplas regiões, com balanceamento global de tráfego.
4. **Monitoramento e métricas por tenant**: Cada cliente tem logs, dashboards e métricas independentes.
5. **Gestão de recursos**: Limites de CPU, memória e armazenamento aplicados por tenant.
6. **Segurança reforçada**: TLS/SSL obrigatório, isolamento de rede e práticas de firewall.
7. **Preparado para billing**: Permite integração com sistemas de cobrança internos ou externos.

## Estrutura da Plataforma

```
Usuário final
    │
    ▼
Balanceador Global (DNS ou Global Accelerator)
    │
    ▼
Cluster Regional Coolify
    ├─ Nó Mestre
    ├─ Nós Secundários (replicação)
    │
    └─ Containers por Tenant (isolados)
          ├─ Rede própria
          ├─ Recursos limitados
          └─ Ambientes Dev/Prod separados
```

## Benefícios Esperados

* Alta disponibilidade com failover regional.
* Controle total de recursos e ambiente por tenant.
* Escalabilidade sem interrupções e gerenciamento centralizado.
* Segurança reforçada para aplicações e dados de clientes.
* Base pronta para integração futura com Kubernetes, caso a demanda aumente.
