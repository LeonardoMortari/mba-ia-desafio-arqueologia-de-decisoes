# ADR-002: Multi-tenancy por schema separado por clínica no PostgreSQL

- **Status:** Superseded
- **Date:** 2019-04-02
- **Superseded by:** [ADR-012](./ADR-012-multi-tenancy-schema-unico-com-tenant-id.md)

## Contexto

Como a Horalis armazena dados de saúde de pacientes — classificados como dados pessoais sensíveis pela LGPD —, a CEO Helena Duarte levou ao kickoff técnico de 2019-04-02 a orientação do advogado da empresa (Dr. Otávio): os dados de cada clínica deveriam ficar isolados uns dos outros da forma mais forte que fosse viável, evitando que um erro de programação expusesse pacientes de uma clínica para outra.

## Opções Consideradas

* **Um schema por clínica no PostgreSQL (`clinica_<slug>`):** mantém no schema `public` apenas as tabelas compartilhadas (`tenants` e `users`) e cria um schema próprio por clínica com as tabelas operacionais (profissionais, serviços, disponibilidades, bloqueios, pacientes, agendamentos e anexos), alternando o `search_path` por requisição.
* **Banco único com coluna `clinica_id` em cada tabela:** descartada naquele momento pelo risco de vazamento de dados entre clínicas caso alguma consulta omitisse o filtro pela coluna de clínica.

## Decisão

Adotar o modelo de **um schema por clínica no PostgreSQL** (`clinica_<slug>`), com:

* middleware `DefinirSchemaTenant` ajustando o `search_path` da conexão para `clinica_<slug>, public` a partir do usuário autenticado;
* migrations das tabelas de clínica separadas em `database/migrations/tenant`, executadas iterativamente por um comando dedicado (`php artisan tenants:migrate`);
* provisionamento de novas clínicas pelo comando `php artisan tenants:criar`.

## Consequências

### Positivas

* Garantiu separação física por schema entre clínicas no mesmo banco PostgreSQL, mitigando o risco de vazamento cruzado por ausência de filtro `WHERE` em consultas.
* Atendeu à recomendação jurídica inicial para lançamento do MVP em conformidade com a LGPD.

### Negativas

* Introduziu sobrecarga operacional na criação de novas clínicas e na execução de migrations, que precisavam rodar sequencialmente em cada schema via `tenants:migrate`.
* O tempo total de migration passou a crescer linearmente com o número de clínicas. Em 12/04/2022, com 380 schemas ativos, uma migration em `agendamentos` levou aproximadamente 5h30 e manteve o sistema em estado misto (schemas migrados e não migrados convivendo com o código novo), gerando erros 500 em massa e motivando a substituição deste modelo na [ADR-012](./ADR-012-multi-tenancy-schema-unico-com-tenant-id.md).

## Evidências

* **Commits:**
  * `3b304c1` (2019-05-06 — `wip tenancy`)
  * `7a4da6a` (2019-05-08 — `schema por clinica: migrations da clinica separadas e search_path no middleware`)
  * `797ec44` (2019-05-10 — `comando tenants:migrate`)
  * `47031f4` (2019-05-17 — `comando pra criar clinica nova (tenants:criar)`)
  * `827b1b7` (2022-06-28 — `refactor: remove schema por clínica`)
* **Arquivos:**
  * `app/Http/Middleware/DefinirSchemaTenant.php` (removido em `827b1b7`)
  * `app/Tenancy/GerenciadorSchemas.php` (removido em `827b1b7`)
  * `database/migrations/2019_05_06_140000_create_tenants_table.php`
* **Rastros:**
  * `contexto/atas/2019-04-02-kickoff-tecnico.md` (seção 3)
  * `docs/ARQUITETURA.md` (seção "Banco de dados e clínicas")
  * `contexto/slack/arquitetura.md` (mensagens de 2019-05-14)
  * `docs/postmortems/2022-04-12-deploy-travado.md`
