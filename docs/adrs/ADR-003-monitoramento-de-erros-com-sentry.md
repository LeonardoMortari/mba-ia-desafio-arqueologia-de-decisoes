# ADR-003: Monitoramento de erros em produção com Sentry

- **Status:** Accepted
- **Date:** 2019-09-10

## Contexto

Pouco mais de dois meses após o lançamento do MVP em produção (julho de 2019), a aplicação passou a reportar exceções não tratadas para o serviço externo **Sentry** por meio do pacote `sentry/sentry-laravel`, integrado ao manipulador global de exceções (`app/Exceptions/Handler.php`).

**Needs Input:** As fontes disponíveis (código, histórico do Git e arquivos em `contexto/`) não registram o incidente ou motivação específica que levou à adoção do Sentry em setembro de 2019, nem os critérios de seleção utilizados por Rafael Lima.

## Opções Consideradas

* **Sentry (`sentry/sentry-laravel`):** adotado e integrado ao `Handler` global de exceções do Laravel.
* **Needs Input:** As fontes não registram quais outras alternativas de monitoramento de erros ou observabilidade (como Rollbar, Bugsnag, agregação própria de logs ou ferramentas da nuvem) foram avaliadas antes da escolha do Sentry.

## Decisão

Integrar o **Sentry** via `sentry/sentry-laravel` como ferramenta externa de rastreamento e agrupamento de exceções em produção, configurado por `config/sentry.php` e variável de ambiente `SENTRY_LARAVEL_DSN`.

## Consequências

### Positivas

* Proporcionou detecção rápida e agrupamento de exceções em produção — no incidente de 12/04/2022, o Sentry detectou o erro `Undefined column: convenio` em dois minutos e permitiu identificar rapidamente a causa do problema.
* Permitiu posteriormente configurar alertas por volume de erros (ação do postmortem de 2022) e permaneceu estável ao longo da evolução do sistema (atualizado para `sentry/sentry-laravel` v4 em 2024).

### Negativas

* Introduz dependência de um serviço SaaS externo de observabilidade na arquitetura da aplicação.
* **Needs Input:** As fontes não registram eventuais impactos de custo, limites de cota de eventos ou considerações sobre envio de dados sensíveis (LGPD) nos payloads de erro enviados ao Sentry.

## Evidências

* **Commits:**
  * `2bc64ae` (2019-09-10 — `sentry`)
  * `4e03756` (2024-09-24 — `chore(deps): sentry-laravel 4`)
* **Arquivos:**
  * `config/sentry.php`
  * `app/Exceptions/Handler.php`
  * `composer.json`
  * `.env.example`
* **Rastros:**
  * `docs/postmortems/2022-04-12-deploy-travado.md` (menciona o papel do Sentry na detecção do incidente e a ação de alerta por volume)
  * *Needs Input:* nenhum rastro em `contexto/` registra a discussão original da escolha em setembro de 2019.
