# ADR-015: WhatsApp via Cloud API direta da Meta como canal principal de lembretes com fallback para SMS

- **Status:** Accepted
- **Date:** 2023-09-12
- **Amends:** [ADR-005](./ADR-005-abstracao-canal-lembrete-e-sms-twilio.md)

## Contexto

Embora a adoção de SMS via Twilio ([ADR-005](./ADR-005-abstracao-canal-lembrete-e-sms-twilio.md)) tenha melhorado o cenário frente ao e-mail de 2019, o SMS continuava caro por mensagem e apresentava taxa de faltas de 18% nas clínicas, pois os pacientes leem SMS muito menos do que WhatsApp — canal solicitado pelas clínicas desde 2020.

Entre julho e agosto de 2023, a Horalis conduziu um piloto com WhatsApp em 40 clínicas, no qual a taxa de faltas caiu de **18% para 11%**. Diante do resultado, em 12/09/2023 o time promoveu o WhatsApp a canal principal para todas as clínicas, mantendo o SMS como fallback.

## Opções Consideradas

* **Manter apenas SMS (Twilio):** descartada pelo custo por mensagem e pela menor taxa de leitura, refletida nos 18% de faltas do piloto contra 11% com WhatsApp.
* **Integrar WhatsApp por meio de um BSP (Business Solution Provider) intermediário:** avaliados dois BSPs e descartados por dois motivos: cobram taxa adicional por mensagem em cima da tarifa da Meta e acrescentam mais um intermediário armazenando dados de pacientes.
* **Integração direta com a Cloud API da Meta + fallback em cadeia para SMS (Twilio):** escolhida pela simplicidade técnica (template aprovado no gerenciador da Meta + uma chamada HTTP direta), menor custo unitário, menos intermediários com dados de saúde/pacientes e reaproveitamento da interface `CanalLembrete`.

## Decisão

Emendar a estratégia de canais da [ADR-005](./ADR-005-abstracao-canal-lembrete-e-sms-twilio.md) mantendo a interface `CanalLembrete` e a implementação `SmsTwilio`, mas passando a compor os canais em cadeia por meio de `CanalComFallback` e `FabricaDeCanais` (`config('lembretes.canais') = ['whatsapp', 'sms']`):

* **WhatsApp (`WhatsAppCloud`)** via chamada HTTP direta à **Cloud API da Meta** (`graph.facebook.com`) torna-se o canal principal para pacientes com opt-in `aceita_whatsapp` marcado no cadastro e telefone preenchido;
* **SMS (`SmsTwilio`)** atua como fallback automático caso o paciente não tenha opt-in de WhatsApp ou ocorra falha no envio pela Cloud API.

*(Desdobramento posterior: com WhatsApp e SMS consolidados, o antigo canal de e-mail `EmailCanal.php` foi removido em dezembro de 2023 no commit `5b4aca3` e o serviço Mailhog foi removido do `docker-compose.yml` em junho de 2024 no commit `9ca4b39`.)*

## Consequências

### Positivas

* Reduziu significativamente o absenteísmo (faltas caíram de 18% para 11% no piloto de 40 clínicas) e reduziu o custo unitário frente ao uso exclusivo de SMS.
* Evitou compartilhar dados de pacientes com um BSP intermediário adicional e eliminou taxas extras de intermediação.
* Confirmou o valor da abstração `CanalLembrete` criada em 2020: a cadeia de fallback foi introduzida praticamente sem alterar o job `EnviarLembreteAgendamento`.

### Negativas

* Introduziu dependência da aprovação prévia de templates de mensagem no gerenciador da Meta (`WHATSAPP_TEMPLATE`) e da gestão de opt-in (`aceita_whatsapp`) no cadastro do paciente.
* Passou a manter dois provedores externos de mensageria ativos em paralelo (Meta Cloud API e Twilio) e suas respectivas credenciais/monitoramentos.

## Evidências

* **Commits:**
  * `174d1ba` (2023-09-05 — `feat: canal de whatsapp pela cloud api`)
  * `e1dc55f` (2023-09-06 — `feat: opt-in de whatsapp no cadastro do paciente`)
  * `16d93d2` (2023-09-12 — `feat: whatsapp como canal principal com fallback para sms`)
  * `0e38e8f` (2023-09-19 — `test: fallback dos canais de lembrete`)
  * `5b4aca3` (2023-12-05 — `chore: remove canal de e-mail dos lembretes`)
  * `9ca4b39` (2024-06-11 — `chore: remove mailhog do compose`)
* **Arquivos:**
  * `app/Lembretes/Canais/WhatsAppCloud.php`
  * `app/Lembretes/CanalComFallback.php`
  * `app/Lembretes/FabricaDeCanais.php`
  * `app/Lembretes/CanalLembrete.php`
  * `config/lembretes.php`
  * `database/migrations/2023_09_06_104000_add_aceita_whatsapp_to_pacientes_table.php`
* **Rastros:**
  * `contexto/slack/geral.md` (mensagens de 2023-09-12)
