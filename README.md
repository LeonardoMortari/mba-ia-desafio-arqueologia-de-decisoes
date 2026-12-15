# Arqueologia de Decisões — Horalis

Documentação arquitetural reconstruída do sistema **Horalis** (2019–2025) e retrato da arquitetura vigente no `HEAD`, produzida para o desafio do módulo **Design Docs com IA** do MBA.

> O enunciado original deste desafio está disponível no repositório base: [devfullcycle/mba-ia-desafio-arqueologia-de-decisoes](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes).

---

## 1. Como navegar esta entrega

Para entender a Horalis sem misturar o que já foi descartado com o que está em produção hoje, recomenda-se a seguinte ordem de leitura:

1. **[Retrato do Estado Atual — `docs/HLD.md`](./docs/HLD.md):** visão consolidada da arquitetura no `HEAD` (objetivo técnico, containers, componentes, fluxos, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos), com links diretos para as ADRs vigentes.
2. **Diagramas C4 do Estado Atual (`docs/c4/`):**
   * **[C1 — Contexto (`docs/c4/horalis-c1.puml`)](./docs/c4/horalis-c1.puml):** pessoas e sistemas externos que interagem com a Horalis hoje.
   * **[C2 — Containers (`docs/c4/horalis-c2.puml`)](./docs/c4/horalis-c2.puml):** todos os containers ativos (`nginx`, `app`, `worker`, `scheduler`, `postgres`, `redis`, `s3`) com protocolos e tecnologias nas relações.
   * **[C3 — Componentes (`docs/c4/horalis-c3.puml`)](./docs/c4/horalis-c3.puml):** componentes internos do monólito Laravel (`app`).
3. **[Índice e Linha do Tempo das ADRs — `docs/adrs/README.md`](./docs/adrs/README.md):** tabela cronológica das 14 ADRs (`ADR-001` a `ADR-014`), grafo Mermaid das relações (`supersedes`, `amends`, `depends on`, `relates to`) e lista dos 9 candidatos avaliados e descartados pela regra dos 3 Es.
4. **ADRs individuais (`docs/adrs/ADR-001` a `ADR-014`):** registros em formato MADR com ciclo de vida, evidências (hashes de commit, caminhos de arquivo e rastros), marcações de `Needs Input` onde as fontes não respondem e divergências registradas quando as fontes discordam.

---

## 2. Ferramentas de IA usadas e o papel de cada uma

| Ferramenta / Agente | Papel no processo |
|---|---|
| **Antigravity (agente principal com acesso ao terminal e arquivos)** | Condução da investigação passo a passo em checkpoints, leitura completa do histórico Git (163 commits), inspeção direta do código-fonte no `HEAD`, redação das 14 ADRs em MADR, escrita do `docs/HLD.md`, geração dos diagramas C4 em PlantUML e execução de scripts automatizados de auditoria (`git cat-file`, `git log`, `git diff` e `plantuml.jar -checkonly`). |
| **Subagente de pesquisa (`research` — modelo rápido `flash`)** | Primeira passada exploratória sobre `docs/ARQUITETURA.md`, `docs/postmortems/`, `contexto/` e estrutura do código no `HEAD`, usada deliberadamente como rascunho inicial para contrastar com a auditoria completa no histórico Git e capturar preenchimentos plausíveis (alucinações) e falsos positivos de ADR. |
| **PlantUML CLI (`plantuml.jar`) + PowerShell** | Ferramentas determinísticas de verificação: compilação sintática real (`-checkonly`) dos diagramas C4 e checagem automatizada de 100% dos hashes, caminhos de arquivo, datas cronológicas, links relativos e restrições de escopo. |

---

## 3. Como o trabalho foi organizado

O trabalho foi estruturado em **quatro checkpoints incrementais** (cada etapa revisada e commitada separadamente sobre a `main`, mantendo intacto o commit base `683762f`):

1. **Inventário completo das fontes (ordem de investigação):**
   * Leitura inicial de `contexto/LEIA-ME.md` para calibrar o grau de confiabilidade dos rastros.
   * Leitura de `docs/ARQUITETURA.md` (tratado estritamente como marco histórico de julho/2019, nunca como verdade do `HEAD`) e do postmortem `docs/postmortems/2022-04-12-deploy-travado.md`.
   * Leitura cronológica das atas (`2019-04-02-kickoff-tecnico.md`, `2022-05-20-reuniao-tenancy.md`), e-mail da DPO (`2022-05-03-dpo-criptografia.md`) e canais do Slack (`arquitetura.md` e `geral.md`).
   * Extração e inspeção completa dos **163 commits** (`git log --reverse`) com `git show --stat` nos marcos estruturais para encontrar decisões sem rastro em `contexto/` (casos de `Needs Input`) e confirmar datas exatas.
   * Execução em paralelo do subagente de primeira passada e auditoria do rascunho dele contra os fatos do repositório.
2. **Triagem pela regra dos 3 Es e checkpoint do mapa de ADRs:**
   * Classificação de cada candidato segundo os critérios **Estrutural, Evidente e Estável**, separando **14 ADRs** (1 decisão por ADR, incluindo relações bidirecionais, 1 caso `Superseded`, 1 emenda `amends`, casos `Needs Input` e a divergência sobre multi-tenancy) de **9 candidatos descartados** (incluindo a PoC revertida de Laravel Scout + Meilisearch).
3. **Produção e auditoria das ADRs e do índice (`docs/adrs/`):**
   * Redação das 14 ADRs em MADR e do índice `docs/adrs/README.md` com grafo Mermaid 1-para-1 com os metadados, seguido de script automatizado conferindo todos os hashes (`git cat-file -e`), caminhos (`git log main --oneline -- <caminho>`), ordem cronológica e links.
4. **Produção do HLD e dos diagramas C4 do estado atual (`docs/HLD.md` e `docs/c4/`):**
   * Inspeção direta de `docker-compose.yml`, `docker/nginx/default.conf`, `composer.json`, `routes/`, `app/`, `config/` e todas as 26 migrations no `HEAD` para retratar fielmente o sistema atual, linkar as ADRs vigentes, registrar riscos reais encontrados no código e compilar os três arquivos PlantUML com `plantuml.jar -checkonly`.

---

## 4. Prompts escritos e adaptados

### Prompt 1 — Primeira passada exploratória (enviado ao subagente de pesquisa)

```text
Faça uma primeira passagem de levantamento arquitetural no repositório Horalis.
Leia docs/ARQUITETURA.md, docs/postmortems/, todos os arquivos em contexto/,
docker-compose.yml, composer.json e a estrutura de app/ e routes/.
Retorne:
1) uma lista inicial de candidatas a ADRs (com motivo e alternativas de cada decisão);
2) um resumo da arquitetura atual da Horalis (containers, stack, mensageria/filas,
   banco, autenticação, multi-tenancy).
Seja conciso e objetivo.
```

### Prompt 2 — Triagem rigorosa e auditoria anti-alucinação (critério aplicado na segunda passada)

```text
Audite cada candidata a ADR contra o histórico completo do Git (163 commits) e os
arquivos em contexto/ e docs/, aplicando estritamente as regras abaixo:
- 1 decisão arquitetural por ADR (nunca agrupar decisões distintas ou evoluções
  que se substituem/emendam no mesmo documento).
- Aplique a regra dos 3 Es (Estrutural, Evidente e Estável): mova bugfixes,
  formatadores de código, upgrades rotineiros de framework e ajustes operacionais
  de timeout/retry para a lista de candidatos descartados.
- Proibido inferir motivos ou alternativas "plausíveis": toda justificativa ou
  opção considerada precisa apontar explicitamente o arquivo/rastro ou commit.
  Onde as fontes não responderem, escreva literalmente "Needs Input" indicando o
  que falta saber.
- Quando duas fontes divergirem sobre o motivo de uma decisão, registre ambas,
  indique qual prevaleceu e justifique.
- Extraia apenas hashes e caminhos reais presentes no Git.
```

### Prompt 3 — Geração do HLD e C4 fiel ao `HEAD` (sem contaminação de 2019)

```text
Construa docs/HLD.md e os diagramas C4 (C1, C2 e C3) em docs/c4/ usando
exclusivamente o código-fonte, migrations, configs e docker-compose.yml no HEAD.
Trate docs/ARQUITETURA.md como registro histórico obsoleto de 2019: nenhum
mecanismo removido (schema por clínica, SMTP/Mailhog, anexos em disco local,
sessão em arquivo, Scout/Meilisearch) pode aparecer como ativo.
No HLD, cubra todas as 10 seções obrigatórias, linke as ADRs vigentes e registre
na seção de Riscos os problemas concretos encontrados na leitura do código.
No C2, explicite tecnologia/protocolo em todas as relações e valide os 3 arquivos
com plantuml.jar -checkonly.
```

---

## 5. Erros concretos da IA identificados e corrigidos

### Erro 1 — Invenção de alternativas não registradas nas fontes (anexos no S3 e sessões no Redis)
* **O que a IA afirmou:** Na primeira passada, o subagente listou para a migração de anexos para S3 e sessões para Redis: *"Alternativa implícita: Sticky sessions ou filesystem compartilhado/EFS"*.
* **Evidência que denunciou o erro:** A leitura linha a linha de `contexto/slack/arquitetura.md` (10/08/2021, linhas 113–126) mostra que, após os incidentes de 404 nos anexos e perda de sessão ao subir a segunda instância, Rafael Lima definiu diretamente S3 com URL pré-assinada e `SESSION_DRIVER=redis`, sem mencionar sticky sessions, EFS, NFS ou driver `database`.
* **Correção feita:** As alternativas inventadas foram removidas e substituídas por marcações explícitas de **`Needs Input`** na seção *Opções Consideradas* das [ADR-009](./docs/adrs/ADR-009-armazenamento-anexos-s3-com-url-pre-assinada.md) e [ADR-010](./docs/adrs/ADR-010-sessoes-http-no-redis.md).

### Erro 2 — Classificação de não-ADRs como candidatas a ADR (violação da regra dos 3 Es)
* **O que a IA afirmou:** O rascunho inicial sugeriu incluir como candidatas a ADR o *hotfix de fuso horário nos lembretes* (08/11/2022), o *upgrade para Laravel 10 + PHP 8.2* (05/07/2023) e misturou o *ajuste de timeout/tries/backoff* (12/03/2024) dentro da decisão de filas.
* **Evidência que denunciou o erro:** O commit `81c9949` (`fix: lembretes saindo 3h adiantados`) e `contexto/slack/geral.md` (2022-11-08) comprovam que se tratou de um hotfix emergencial de bug; em `contexto/slack/arquitetura.md` (2023-07-05), o próprio CTO afirma sobre o upgrade (`40d1dc9`): *"a api não mudou nada pra fora... nada, só dependência"*; e `83763e2` (2024-03-12) alterou apenas 5 linhas de tuning de parâmetros (`$timeout`, `$tries`, `$backoff`).
* **Correção feita:** Todos esses casos foram excluídos das ADRs e documentados na seção **"Candidatos Avaliados que Não Viraram ADR"** de [`docs/adrs/README.md`](./docs/adrs/README.md) com evidência e justificativa pela regra dos 3 Es.

### Erro 3 — Agrupamento indevido de decisões distintas e omissão de decisões sem rastro no Slack/atas
* **O que a IA afirmou:** O rascunho inicial consolidou multi-tenancy de 2019 e 2022 em um único item, agrupou todos os canais de lembrete (e-mail, SMS e WhatsApp) juntos, juntou API REST e Sanctum no mesmo bloco e não identificou decisões presentes no histórico do Git que não tiveram discussão registrada nos rastros (como a migração para AWS em `69b2887`/`cad4e26`/`d93c79b` e a adoção de eventos internos em `8aad4ed`/`9c5c3ab`).
* **Evidência que denunciou o erro:** A inspeção completa do `git log --reverse` e de `git show --stat` revelou commits estruturais distintos em datas diferentes (2019 vs. 2022, 2020 vs. 2023) e marcos arquiteturais sem discussão prévia em `contexto/`.
* **Correção feita:** As decisões foram separadas em **14 ADRs atômicas** com relações bidirecionais explícitas (`ADR-012` `supersedes` `ADR-002`; `ADR-014` `amends` `ADR-005`; `ADR-007` `depends on` `ADR-006`) e os casos sem registro de motivação ([ADR-003](./docs/adrs/ADR-003-monitoramento-de-erros-com-sentry.md), [ADR-008](./docs/adrs/ADR-008-migracao-infraestrutura-vps-para-aws.md) e [ADR-013](./docs/adrs/ADR-013-eventos-internos-mudanca-status-agendamento.md)) foram devidamente documentados com **`Needs Input`**.
