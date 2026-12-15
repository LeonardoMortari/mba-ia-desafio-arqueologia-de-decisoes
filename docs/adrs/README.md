# Índice de Decisões Arquiteturais (ADRs) — Horalis

Este índice reúne as decisões arquiteturais reconstruídas da Horalis entre **abril de 2019 e novembro de 2025**, a partir do código-fonte, do histórico completo do Git e dos rastros preservados em `docs/ARQUITETURA.md`, `docs/postmortems/` e `contexto/`.

Decisões cujos motivos ou alternativas não constam nas fontes estão explicitamente marcadas com **`Needs Input`**, e divergências entre fontes são registradas com a justificativa da fonte adotada.

---

## Linha do Tempo das ADRs

| ADR | Título | Status | Data |
|-----|--------|--------|------|
| [ADR-001](./ADR-001-monolito-laravel-com-blade.md) | Arquitetura monolítica em PHP/Laravel com renderização server-side em Blade | `Accepted` | 2019-04-01 |
| [ADR-002](./ADR-002-multi-tenancy-schema-por-clinica.md) | Multi-tenancy por schema separado por clínica no PostgreSQL | `Superseded` | 2019-04-02 |
| [ADR-003](./ADR-003-monitoramento-de-erros-com-sentry.md) | Monitoramento de erros em produção com Sentry | `Accepted` | 2019-09-10 |
| [ADR-004](./ADR-004-filas-assincronas-com-redis-e-worker-dedicado.md) | Processamento assíncrono de lembretes com filas em Redis e worker dedicado | `Accepted` | 2020-02-12 |
| [ADR-005](./ADR-005-abstracao-canal-lembrete-e-sms-twilio.md) | Abstração de canais de lembrete (`CanalLembrete`) e adoção de SMS via Twilio | `Accepted` | 2020-03-10 |
| [ADR-006](./ADR-006-api-rest-versionada-na-url-no-monolito.md) | API REST versionada na URL (`/api/v1`) dentro do monólito | `Accepted` | 2021-02-17 |
| [ADR-007](./ADR-007-autenticacao-api-paciente-com-laravel-sanctum.md) | Autenticação da API do paciente com tokens opacos via Laravel Sanctum | `Accepted` | 2021-02-17 |
| [ADR-008](./ADR-008-migracao-infraestrutura-vps-para-aws.md) | Migração da infraestrutura de VPS única para AWS com serviços gerenciados e contêineres dedicados | `Accepted` | 2021-06-07 |
| [ADR-009](./ADR-009-armazenamento-anexos-s3-com-url-pre-assinada.md) | Armazenamento de anexos no Amazon S3 com URLs pré-assinadas | `Accepted` | 2021-08-10 |
| [ADR-010](./ADR-010-sessoes-http-no-redis.md) | Armazenamento de sessões HTTP do painel no Redis | `Accepted` | 2021-08-10 |
| [ADR-011](./ADR-011-criptografia-cpf-notas-clinicas-e-hash-hmac.md) | Criptografia em nível de aplicação para CPF e notas clínicas com busca por HMAC-SHA256 | `Accepted` | 2022-05-04 |
| [ADR-012](./ADR-012-multi-tenancy-schema-unico-com-tenant-id.md) | Multi-tenancy em schema único com coluna `tenant_id` e escopo global na aplicação | `Accepted` | 2022-05-20 |
| [ADR-013](./ADR-013-eventos-internos-mudanca-status-agendamento.md) | Eventos internos de domínio para mudança de status de agendamento (`AgendamentoStatusAlterado`) | `Accepted` | 2022-10-04 |
| [ADR-014](./ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md) | WhatsApp via Cloud API direta da Meta como canal principal de lembretes com fallback para SMS | `Accepted` | 2023-09-12 |

---

## Grafo de Relações entre ADRs

O diagrama abaixo reflete estritamente as relações declaradas nos metadados das ADRs (`supersedes`, `amends`, `depends on` e `relates to`).

```mermaid
flowchart TD
    ADR001["ADR-001: Monólito Laravel + Blade"]
    ADR002["ADR-002: Schema por clínica (Superseded)"]
    ADR003["ADR-003: Monitoramento com Sentry"]
    ADR004["ADR-004: Filas Redis + Worker"]
    ADR005["ADR-005: CanalLembrete + SMS Twilio"]
    ADR006["ADR-006: API REST /api/v1 no monólito"]
    ADR007["ADR-007: Autenticação API com Sanctum"]
    ADR008["ADR-008: Migração VPS para AWS"]
    ADR009["ADR-009: Anexos no S3 (URL pré-assinada)"]
    ADR010["ADR-010: Sessões HTTP no Redis"]
    ADR011["ADR-011: Criptografia CPF/notas + HMAC"]
    ADR012["ADR-012: Schema único com tenant_id"]
    ADR013["ADR-013: Evento AgendamentoStatusAlterado"]
    ADR014["ADR-014: WhatsApp Cloud API + fallback SMS"]

    ADR006 -->|depends on| ADR001
    ADR007 -->|depends on| ADR006
    ADR005 -->|depends on| ADR004
    ADR014 -->|amends| ADR005
    ADR009 -->|depends on| ADR008
    ADR010 -->|depends on| ADR004
    ADR010 -->|depends on| ADR008
    ADR009 <-->|relates to| ADR010
    ADR012 -->|supersedes| ADR002
    ADR012 -->|depends on| ADR011
```

---

## Candidatos Avaliados que Não Viraram ADR

Cada candidato abaixo foi encontrado no histórico do Git ou nos rastros, mas descartado com base na **regra dos 3 Es** — uma ADR só se justifica quando a decisão é simultaneamente **Estrutural** (impacta topologia, contratos, dados ou acoplamento central), **Evidente** (visível e relevante na arquitetura do sistema) e **Estável** (difícil/cara de reverter).

| Candidato avaliado | Evidência (commit / rastro) | Por que ficou fora (Regra dos 3 Es) |
|---|---|---|
| **Prova de conceito (PoC) de busca de pacientes com Laravel Scout e Meilisearch** | Commits da PoC `a08461f`, `0494bd3`, `8629f57` (2023-05-16 a 2023-05-18) e commits de reversão `a9de541`, `307e564`, `c99efbb` (2023-06-06); `contexto/slack/geral.md` (2023-05-09 a 2023-06-07) | **Falha em Estável:** foi explicitamente aprovada como experimento temporário de duas semanas para coleta de dados, sem compromisso arquitetural definitivo, e foi integralmente revertida em três commits sem alterar a arquitetura vigente (a busca permaneceu no PostgreSQL). |
| **Troca do `php-cs-fixer` pelo Laravel Pint** | Commits `d179407`, `97ab0bf` (2023-01-10); `contexto/slack/geral.md` (2023-01-10) | **Falha em Estrutural e Estável:** é apenas uma ferramenta de estilo e formatação de código (`pint.json`). Não altera arquitetura, comportamento em produção nem contratos, e pode ser trocada novamente com custo mínimo. |
| **Upgrades periódicos de versão do Laravel e PHP (5.8 → 6/7.4 → 8/8.0 → 9/8.1 → 10/8.2)** | Commits `5f57d55`, `2069974`, `9cae2ef`, `40d1dc9`; `contexto/slack/arquitetura.md` (2023-07-05: *"a api não mudou nada pra fora... só dependência"*) | **Falha em Estrutural:** trata-se de manutenção evolutiva de rotina da mesma stack já escolhida na ADR-001, sem alteração de topologia, componentes ou interfaces externas. |
| **Hotfix de fuso horário nos lembretes (UTC vs. fuso da clínica)** | Commit `81c9949` (2022-11-08); `contexto/slack/geral.md` (2022-11-08) | **Falha em Estrutural e Estável:** correção emergencial de um bug de regressão introduzido na unificação de schemas (comparação com `now()` em UTC do Postgres em vez do fuso local). Correções de defeito não constituem decisões arquiteturais. |
| **Ajuste de timeout, tentativas e backoff dos jobs de lembrete** | Commit `83763e2` (2024-03-12); `contexto/slack/arquitetura.md` (2024-03-12) | **Falha em Estrutural e Estável:** tuning operacional de parâmetros (`$timeout = 30`, `$tries = 3`, `$backoff = [30, 120, 300]` e `--timeout=60` no worker) sobre a arquitetura de filas já decidida na ADR-004. Reversível alterando poucas linhas de configuração. |
| **Extração do serviço `Disponibilidade` para cálculo de horários livres** | Commits `e3b2252` (2025-01-21), `a09664a` (2025-01-23), `8cd4f7d` (2025-02-18) | **Falha em Estrutural e Estável:** refatoração interna de organização de código (DRY) para eliminar duplicação entre controladores do painel web e da API `/api/v1`, sem mudança de contratos, topologia ou integrações. |
| **Ativação de compressão Gzip no Nginx** | Commit `239b90b` (2024-11-12) | **Falha em Estrutural e Estável:** otimização pontual de configuração do servidor web em `docker/nginx/default.conf`, trivialmente reversível e sem impacto estrutural. |
| **Evoluções funcionais de domínio (link de teleconsulta, convênio, lista de espera e relatório de faltas)** | Commits `e28ebbc` (2020-03-24), `bc6e413` (2022-04-11), `7af58ab` (2023-08-08), `da7e7f6` (2024-02-06) | **Falha em Estrutural:** representam entregas de funcionalidades de negócio dentro dos padrões arquiteturais já estabelecidos, sem introduzir nova escolha tecnológica ou estrutural. |
| **Convenção informal de nomes de branch (`feat/` e `fix/`)** | `contexto/slack/arquitetura.md` (2021-07-14) | **Falha em Estrutural, Evidente e Estável:** regra leve de fluxo de trabalho Git (que o próprio time admitiu quase ninguém seguir) — pertence a diretrizes de engenharia, não a uma ADR. |
