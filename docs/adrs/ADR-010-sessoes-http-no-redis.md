# ADR-010: Armazenamento de sessões HTTP do painel no Redis

- **Status:** Accepted
- **Date:** 2021-08-10
- **Depends on:** [ADR-004](./ADR-004-filas-assincronas-com-redis-e-worker-dedicado.md)
- **Depends on:** [ADR-008](./ADR-008-migracao-infraestrutura-vps-para-aws.md)
- **Relates to:** [ADR-009](./ADR-009-armazenamento-anexos-s3-com-url-pre-assinada.md)

## Contexto

Desde o MVP de 2019, as sessões de autenticação do painel web eram armazenadas em arquivos no disco local (`storage/framework/sessions`). No mesmo episódio de 10/08/2021 em que a entrada de uma segunda instância atrás do balanceador de carga causou erro 404 nos anexos ([ADR-009](./ADR-009-armazenamento-anexos-s3-com-url-pre-assinada.md)), usuários do painel passaram a ser deslogados aleatoriamente sempre que uma requisição era roteada para a outra instância.

## Opções Consideradas

* **Driver `redis` (`SESSION_DRIVER=redis`):** aproveita a instância de Redis gerenciada já existente na AWS (ElastiCache, adotada inicialmente para filas na [ADR-004](./ADR-004-filas-assincronas-com-redis-e-worker-dedicado.md) e migrada na [ADR-008](./ADR-008-migracao-infraestrutura-vps-para-aws.md)), exigindo apenas alteração de configuração.
* **Needs Input:** As fontes não registram se outras alternativas de compartilhamento ou afinidade de sessão (como sticky sessions no balanceador de carga, driver `database` ou cookies criptografados) foram avaliadas antes da decisão.

## Decisão

Alterar o armazenamento de sessões HTTP do painel web de arquivos locais para **Redis** (`SESSION_DRIVER=redis` em `config/session.php` e `.env.example`), compartilhando o estado de sessão entre todas as instâncias da aplicação por meio do ElastiCache já em operação.

## Consequências

### Positivas

* Eliminou os deslogamentos inesperados ao alternar entre instâncias da aplicação atrás do balanceador de carga, completando — junto à [ADR-009](./ADR-009-armazenamento-anexos-s3-com-url-pre-assinada.md) — a remoção de estado local das instâncias web.
* Implementação de baixíssimo custo de engenharia e sem novos serviços de infraestrutura, reutilizando o Redis existente.

### Negativas

* Aumentou a criticidade do Redis na arquitetura: uma indisponibilidade ou reinício sem persistência do Redis passa a afetar simultaneamente filas de lembretes, cache/locks e sessões ativas do painel web.

## Evidências

* **Commits:**
  * `4e96d46` (2021-08-17 — `feat: sessões no redis`)
* **Arquivos:**
  * `config/session.php`
  * `config/cache.php`
  * `.env.example`
* **Rastros:**
  * `contexto/slack/arquitetura.md` (mensagens de 2021-08-10 e 2021-08-18)
  * `docs/ARQUITETURA.md` (seção "Autenticação", registrando o modelo anterior em arquivo)
  * `docs/postmortems/2022-04-12-deploy-travado.md` (confirma ElastiCache Redis usado para fila e sessões)
