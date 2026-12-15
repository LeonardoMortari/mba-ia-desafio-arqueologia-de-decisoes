# ADR-005: Abstração de canais de lembrete (`CanalLembrete`) e adoção de SMS via Twilio

- **Status:** Accepted
- **Date:** 2020-03-10
- **Depends on:** [ADR-004](./ADR-004-filas-assincronas-com-redis-e-worker-dedicado.md)
- **Amended by:** [ADR-014](./ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md)

## Contexto

Em março de 2020, seis clínicas relataram que os pacientes não liam os lembretes enviados por e-mail; na Odonto Vila Mariana, a taxa de faltas subiu para 22% em fevereiro. As clínicas passaram a pedir envio por SMS e também demonstravam interesse futuro em WhatsApp.

Ao mesmo tempo, o time precisava introduzir o novo canal sem acoplar diretamente o job de lembretes (`EnviarLembreteAgendamento`) a um provedor específico, deixando o código preparado para suportar novos canais no futuro.

## Opções Consideradas

* **Manter apenas e-mail, melhorando texto e enviando em dois horários (24h e 2h antes):** descartada porque o problema principal era os pacientes não abrirem e-mail, independentemente do horário.
* **Integrar diretamente WhatsApp oficial em 2020:** descartada naquele momento porque a integração oficial do WhatsApp era considerada burocrática frente à urgência de reduzir as faltas.
* **SMS via provedor externo (Twilio) atrás de uma interface `CanalLembrete`:** escolhida pela rapidez de integração, API simples com número brasileiro e por isolar o provedor por trás de um contrato comum (`enviar($paciente, $mensagem)`).

## Decisão

Criar a interface `App\Lembretes\CanalLembrete` para desacoplar o job `EnviarLembreteAgendamento` do mecanismo de entrega e adotar **SMS via Twilio** (`SmsTwilio`) como provedor externo de lembretes, mantendo a seleção inicial de canal única para toda a aplicação via configuração em `.env` (`config/lembretes.php`). O canal de e-mail passou a ser uma implementação alternativa da mesma interface.

*(Nota de evolução: esta decisão foi posteriormente emendada pela [ADR-014](./ADR-014-whatsapp-cloud-api-principal-com-fallback-sms.md), que introduziu WhatsApp Cloud API como canal principal mantendo `CanalLembrete` e `SmsTwilio` como fallback.)*

## Consequências

### Positivas

* Permitiu colocar lembretes por SMS em produção rapidamente (piloto nas 3 clínicas parceiras em poucos dias) sem desenvolver infraestrutura própria de mensageria.
* O desacoplamento pela interface `CanalLembrete` pagou-se em 2023, quando a entrada do WhatsApp exigiu apenas novas implementações e composição em cadeia sem grandes alterações no job.

### Negativas

* Introduziu custo variável por mensagem enviada e dependência de um provedor externo (Twilio), sujeito a instabilidades e timeouts de rede.
* A escolha inicial de um canal global via `.env` não permitia configuração individualizada por clínica naquele momento.
* **Needs Input:** As fontes não registram se outros provedores de SMS além do Twilio (como Zenvia, AWS SNS ou TotalVoice) foram comparados formalmente antes da escolha.

## Evidências

* **Commits:**
  * `850b301` (2020-03-10 — `interface de canal pros lembretes`)
  * `8aad430` (2020-03-12 — `canal de sms (twilio)`)
  * `ecca671` (2020-03-16 — `config dos lembretes no env`)
  * `4c4d6a8` (2020-05-06 — `testes dos canais de lembrete`)
  * `8e6ba6a` (2020-07-08 — `canal log pros lembretes em dev`)
* **Arquivos:**
  * `app/Lembretes/CanalLembrete.php`
  * `app/Lembretes/Canais/SmsTwilio.php`
  * `app/Jobs/EnviarLembreteAgendamento.php`
  * `config/lembretes.php`
* **Rastros:**
  * `contexto/slack/arquitetura.md` (mensagens de 2020-03-10 a 2020-03-16)
