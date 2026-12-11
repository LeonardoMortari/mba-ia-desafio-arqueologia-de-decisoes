# ADR-004: Processamento assíncrono de lembretes com filas em Redis e worker dedicado

- **Status:** Accepted
- **Date:** 2020-02-12

## Contexto

No MVP de 2019, os lembretes de consulta eram enviados de forma síncrona pelo comando `php artisan lembretes:enviar`, agendado no cron a cada 10 minutos, abrindo uma conexão SMTP por e-mail. Com o crescimento da base de clínicas (inicialmente eram apenas 3), em fevereiro de 2020 o comando passou a levar cerca de 14 minutos nos horários de pico com lentidão no SMTP da VPS. Como o cron disparava a execução seguinte antes de a anterior terminar, duas execuções selecionavam os mesmos agendamentos e enviavam lembretes duplicados (duas ou três vezes ao mesmo paciente), gerando reclamações de clínicas como a Clínica Movimento.

Apenas adicionar `withoutOverlapping()` no agendador evitaria a sobreposição, mas faria execuções serem puladas e atrasaria os lembretes sem resolver o gargalo do envio síncrono.

## Opções Consideradas

* **Driver `database` (tabela `jobs` no PostgreSQL):** opção mais simples por não exigir novo serviço, mas descartada porque o polling e os locks contínuos do worker sobrecarregariam o PostgreSQL — que já ficava apertado na VPS à tarde — além da indefinição sobre em qual schema a tabela ficaria no modelo multi-schema então vigente.
* **AWS SQS:** cogitada pela robustez, mas descartada porque a Horalis ainda rodava em uma VPS única fora da AWS e o time decidiu não abrir conta na AWS apenas para ter filas naquele momento.
* **Redis + worker dedicado:** escolhida por ser leve para subir em contêiner próprio na VPS, nativa do ecossistema de filas do Laravel e capaz de desacoplar a seleção do envio.

## Decisão

Migrar o disparo de lembretes para processamento assíncrono usando **filas no Redis** (`QUEUE_CONNECTION=redis`) e um **contêiner/processo `worker` dedicado**:

* o comando agendado passa a ser `lembretes:enfileirar` (com `withoutOverlapping()`), responsável apenas por selecionar agendamentos elegíveis e despachar jobs;
* cada lembrete é processado pelo job `EnviarLembreteAgendamento` na fila dedicada `notificacoes` (separada da `default`);
* um lock no cache por agendamento impede reenfileiramento duplicado caso o worker atrase;
* a tabela `failed_jobs` registra falhas definitivas para inspeção e reprocessamento (`queue:retry`).

## Consequências

### Positivas

* O tempo de execução do comando agendado caiu de cerca de 14 minutos para aproximadamente 3 segundos, eliminando a duplicação por sobreposição.
* Isolou o envio de notificações externas do fluxo síncrono e do banco PostgreSQL, viabilizando reprocessamento de falhas (como ocorreu após o incidente de 12/04/2022).
* Introduziu o Redis na infraestrutura, posteriormente reaproveitado para cache/locks e sessões HTTP.

### Negativas

* Adicionou dois novos componentes operacionais para gerenciar e monitorar: o servidor Redis e o processo de worker dedicado (inicialmente sob Supervisor na VPS e depois em contêiner próprio).
* Exigiu cuidados adicionais de idempotência (lock de cache) e alinhamento posterior de timeouts/retries entre job, worker e `retry_after` do Redis.

## Evidências

* **Commits:**
  * `e4cf1d5` (2020-02-12 — `redis e worker no docker-compose`)
  * `2fb26b9` (2020-02-13 — `job de envio do lembrete`)
  * `d79772d` (2020-02-17 — `lembretes:enviar vira lembretes:enfileirar`)
  * `6252025` (2020-02-19 — `tabela de failed jobs`)
  * `8142e75` (2020-02-27 — `evita lembrete duplicado na fila`)
* **Arquivos:**
  * `app/Console/Commands/EnfileirarLembretes.php`
  * `app/Jobs/EnviarLembreteAgendamento.php`
  * `app/Console/Kernel.php`
  * `config/queue.php`
  * `docker-compose.yml`
* **Rastros:**
  * `contexto/slack/arquitetura.md` (mensagens de 2020-02-11 a 2020-02-18)
  * `docs/postmortems/2022-04-12-deploy-travado.md` (confirma fila `notificacoes` no Redis e uso de `queue:retry`)
