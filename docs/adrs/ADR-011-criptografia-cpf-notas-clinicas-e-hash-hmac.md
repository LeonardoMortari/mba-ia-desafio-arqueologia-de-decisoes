# ADR-011: Criptografia em nível de aplicação para CPF e notas clínicas com busca por HMAC-SHA256

- **Status:** Accepted
- **Date:** 2022-05-04

## Contexto

Após o incidente de 12/04/2022 com o `tenants:migrate`, a liderança técnica consultou a Encarregada de Dados externa (DPO Paula Mendes, Privacidade Consultoria) sobre a possibilidade de abandonar a separação por schema ([ADR-002](./ADR-002-multi-tenancy-schema-por-clinica.md)) e unificar os dados de todas as clínicas em uma base única sob a ótica da LGPD.

Em e-mail de 03/05/2022, a DPO esclareceu que a LGPD não proíbe unificar a base, mas alertou que a perda da separação física reduz a proteção implícita contra consultas mal escritas ou acesso direto ao banco. Por isso, impôs como **pré-requisito obrigatório anterior à unificação** a criptografia campo a campo, pela aplicação, dos dados mais sensíveis (`cpf` e `notas_clinicas`), preservando a capacidade de a recepção pesquisar pacientes por CPF.

## Opções Consideradas

* **Confiar apenas na criptografia em repouso (disco) do banco gerenciado (AWS RDS):** descartada explicitamente pela DPO porque protege apenas contra roubo de disco ou backup, mas deixa os dados legíveis em texto claro para qualquer consulta SQL ou acesso direto ao banco.
* **Criptografia em nível de aplicação (campo a campo) + blind index com hash com chave (`HMAC-SHA256`):** recomendada pela DPO e adotada pelo time, garantindo que o banco armazene texto cifrado em `cpf` e `notas_clinicas` e permitindo busca exata por CPF por meio de uma coluna auxiliar `cpf_hash` calculada com chave secreta separada do banco.

## Decisão

Implementar criptografia em nível de aplicação para dados sensíveis de pacientes e consultas **antes** de iniciar qualquer unificação de schemas:

* aplicar o cast `encrypted` do Laravel nos atributos `Paciente.cpf` (alterando a coluna para `TEXT`) e `Agendamento.notas_clinicas`;
* criar a coluna indexada `cpf_hash` na tabela `pacientes`, preenchida automaticamente no evento `saving` do model via `App\Criptografia\HashCpf` utilizando **HMAC-SHA256** sobre os dígitos do CPF com a chave `CPF_HASH_KEY` (`config('app.cpf_hash_key')`), mantida separada do banco de dados;
* converter todos os registros legados em produção por meio do comando `App\Console\Commands\CriptografarDadosPacientes`.

## Consequências

### Positivas

* Reduz o impacto de exposição em caso de acesso direto ao banco ou falha de isolamento lógico entre clínicas, mantendo CPF e notas clínicas ilegíveis sem a chave da aplicação (`APP_KEY`).
* Preservou a busca rápida e exata de pacientes por CPF na recepção sem expor o CPF em texto claro ou em hash simples sem segredo.
* Viabilizou o atendimento à condição da DPO para a unificação posterior dos schemas na [ADR-012](./ADR-012-multi-tenancy-schema-unico-com-tenant-id.md).

### Negativas

* Impossibilita buscas parciais (`LIKE`) ou ordenação no banco diretamente sobre os campos `cpf` e `notas_clinicas`.
* Aumenta o tamanho armazenado na coluna `cpf` (convertida para `TEXT`) e introduz duas chaves críticas (`APP_KEY` e `CPF_HASH_KEY`) cuja perda ou rotação descoordenada impede leitura ou busca dos registros existentes.
* Exigiu execução prévia de rotina de conversão em todos os schemas existentes antes da migração de multi-tenancy.

## Evidências

* **Commits:**
  * `1be1d22` (2022-05-10 — `feat: criptografia de cpf e notas clínicas`)
  * `98ff77d` (2022-05-12 — `feat: busca de paciente por cpf com hash`)
  * `1896d92` (2022-05-17 — `chore: comando para criptografar dados existentes`)
  * `0b019de` (2022-05-24 — `test: criptografia de campos e busca por cpf`)
* **Arquivos:**
  * `app/Criptografia/HashCpf.php`
  * `app/Models/Paciente.php`
  * `app/Models/Agendamento.php`
  * `app/Console/Commands/CriptografarDadosPacientes.php`
  * `database/migrations/2022_05_10_142000_altera_cpf_para_text_em_pacientes.php`
  * `database/migrations/2022_05_12_110000_add_cpf_hash_to_pacientes_table.php`
* **Rastros:**
  * `contexto/emails/2022-05-03-dpo-criptografia.md` (orientação da DPO em 2022-05-03 e aceite do CTO em 2022-05-04)
  * `contexto/atas/2022-05-20-reuniao-tenancy.md` (seção "Condição para a migração")
