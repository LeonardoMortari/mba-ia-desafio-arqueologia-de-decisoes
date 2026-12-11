# ADR-013: Eventos internos de domínio para mudança de status de agendamento (`AgendamentoStatusAlterado`)

- **Status:** Accepted
- **Date:** 2022-10-04

## Contexto

Em outubro de 2022, a alteração de status de um agendamento — acionada tanto pelo painel web (`AgendamentoController`) quanto pela API do app (`Api\V1\AgendamentoController`) — foi centralizada no método `Agendamento::alterarStatus()`, que passou a disparar o evento interno `App\Events\AgendamentoStatusAlterado`. Dois dias depois, foi conectado o primeiro listener (`RegistrarMudancaDeStatus`, gravando log estruturado da transição) e, em novembro de 2023, um segundo listener (`AvisarListaEspera`) passou a reagir ao mesmo evento quando um agendamento é cancelado.

**Needs Input:** Não há nenhum rastro em `contexto/` (atas, e-mails ou Slack) explicando o motivo que levou Marcos Teixeira a introduzir o padrão de eventos de domínio na mudança de status em outubro de 2022 nem se já havia requisitos futuros planejados (como auditoria formal ou lista de espera) quando o evento foi criado.

## Opções Consideradas

* **Evento interno síncrono do Laravel (`AgendamentoStatusAlterado`) + listeners registrados em `EventServiceProvider`:** centraliza a emissão em `Agendamento::alterarStatus()` e desacopla efeitos colaterais em classes listener dedicadas.
* **Needs Input:** As fontes não registram outras alternativas avaliadas (como chamadas diretas em um serviço de aplicação, Eloquent Model Observers ou listeners assíncronos executados em fila via `ShouldQueue`).

## Decisão

Padronizar transições de status no model `Agendamento` por meio do método `alterarStatus(string $status)`, disparando o evento interno síncrono `App\Events\AgendamentoStatusAlterado` (carregando o agendamento e o status anterior) para desacoplar reações em listeners registrados no `EventServiceProvider` (`RegistrarMudancaDeStatus` e, posteriormente, `AvisarListaEspera`).

## Consequências

### Positivas

* Unificou o disparo de efeitos colaterais de mudança de status entre o painel web e a API `/api/v1`, evitando duplicação de lógica nos controladores.
* Permitiu acoplar novas reações sem alterar o código de cancelamento/atualização — como demonstrado em novembro de 2023 ao adicionar `AvisarListaEspera` ao mesmo evento.

### Negativas

* Como os listeners não implementam `ShouldQueue`, todos executam de forma síncrona dentro da requisição HTTP que altera o status (e dentro da transação de banco no caso do reagendamento via API).
* **Needs Input:** As fontes não registram por que o listener `AvisarListaEspera` apenas marca `avisado_em` e grava log em vez de disparar uma notificação externa via `CanalLembrete`.

## Evidências

* **Commits:**
  * `8aad4ed` (2022-10-04 — `feat: evento de mudança de status do agendamento`)
  * `9c5c3ab` (2022-10-06 — `feat: listener registra mudanças de status no log`)
  * `3f24942` (2023-11-14 — `feat: avisa a lista de espera quando um agendamento é cancelado`)
* **Arquivos:**
  * `app/Events/AgendamentoStatusAlterado.php`
  * `app/Models/Agendamento.php`
  * `app/Listeners/RegistrarMudancaDeStatus.php`
  * `app/Listeners/AvisarListaEspera.php`
  * `app/Providers/EventServiceProvider.php`
* **Rastros:**
  * *Needs Input:* nenhum arquivo em `contexto/` ou `docs/` registra a discussão original desta decisão.
