# ADR-012: Multi-tenancy em schema único com coluna `tenant_id` e escopo global na aplicação

- **Status:** Accepted
- **Date:** 2022-05-20
- **Supersedes:** [ADR-002](./ADR-002-multi-tenancy-schema-por-clinica.md)
- **Depends on:** [ADR-011](./ADR-011-criptografia-cpf-notas-clinicas-e-hash-hmac.md)

## Contexto

Em 12/04/2022, o deploy da release 2.14 (adição da coluna `convenio` e índice em `agendamentos`) travou no comando `php artisan tenants:migrate`, que percorria sequencialmente os 380 schemas de clínicas criados sob o modelo da [ADR-002](./ADR-002-multi-tenancy-schema-por-clinica.md). A execução levou aproximadamente 5h30 (das 10h12 às 15h44), mantendo código novo convivendo com schemas não migrados, causando erro 500 em todas as clínicas em algum momento, 112 chamados de suporte e cerca de 1.900 lembretes atrasados / 300 não entregues.

Com projeção comercial de ultrapassar 600 clínicas até o fim de 2023, o postmortem determinou a reavaliação do modelo de multi-tenancy visando eliminar: (1) o crescimento linear do tempo de migration com o número de clínicas; e (2) o estado misto durante deploys. A pré-condição de LGPD definida pela DPO — criptografia de CPF e notas clínicas + `cpf_hash` ([ADR-011](./ADR-011-criptografia-cpf-notas-clinicas-e-hash-hmac.md)) — já estava em produção desde 17/05/2022.

### Divergência registrada entre as fontes sobre o motivo

* **O que diz `contexto/slack/geral.md` (2023-10-17):** Ao montar uma apresentação para o conselho mais de um ano depois, a CEO Helena Duarte afirmou *"a unificação do banco foi pra economizar no RDS"*, e Thiago Fonseca apenas confirmou que a conta caiu bastante depois disso.
* **O que dizem `contexto/atas/2022-05-20-reuniao-tenancy.md` e `docs/postmortems/2022-04-12-deploy-travado.md`:** Registram que o motivo técnico foi resolver o tempo linear de migrations e o estado misto em deploy. A ata registra explicitamente que a redução de conexões/metadados e potencial uso de RDS menor foi um **efeito colateral bem-vindo** citado por Thiago — *"Não foi motivo da escolha; Rafael pediu para não vender a mudança internamente como economia, porque o motivo é o deploy."*
* **Fonte adotada e justificativa:** Adotamos a **ata da reunião de 20/05/2022** e o **postmortem de 14/04/2022**, por serem registros contemporâneos e diretos da decisão técnica, enquanto a fala de 17/10/2023 no `#geral` é uma recapitulação retrospectiva de memória voltada a um slide executivo.

## Opções Consideradas

* **(a) Manter um schema por clínica com migrations em paralelo:** protótipo de Juliana reduziu o tempo estimado de 5h30 para ~50 min com 8 processos, mas descartada porque não elimina o crescimento linear com o número de clínicas, mantém o estado misto no deploy e pode degradar o banco ao criar índices em paralelo em tabelas grandes.
* **(b) Um banco de dados por clínica:** descartada por agravar ainda mais o problema de migrations (380 bancos separados) e multiplicar conexões e custos no RDS, cujo limite de conexões já preocupava.
* **(c) Schema único com Row Level Security (RLS) do PostgreSQL:** descartada por dois motivos: risco de vazamento com pool de conexões reaproveitadas caso a variável de sessão de tenant não seja limpa corretamente entre requisições ou jobs, e falta de domínio do time para operar e testar políticas RLS com segurança em produção.
* **(d) Schema único com coluna `tenant_id` e escopo global na aplicação:** escolhida por rodar migrations uma única vez independentemente do número de clínicas e eliminar o estado misto em deploys.

## Decisão

Substituir o modelo de schema por clínica ([ADR-002](./ADR-002-multi-tenancy-schema-por-clinica.md)) por **schema único (`public`) com coluna discriminadora `tenant_id`** em todas as tabelas da clínica e isolamento lógico centralizado na aplicação:

* trait `App\Tenancy\BelongsToTenant` aplicada aos models de clínica, registrando o global scope `TenantScope` (filtra automaticamente por `tenant_id`) e preenchendo `tenant_id` na criação;
* `App\Tenancy\TenantContext` (singleton por requisição) preenchido pelo middleware `App\Http\Middleware\IdentificarTenant` a partir do usuário/paciente autenticado (`$request->user()->tenant_id`);
* consolidação de todas as migrations em `database/migrations/` com execução padrão `php artisan migrate`, removendo `tenants:migrate`, `DefinirSchemaTenant`, `GerenciadorSchemas` e a coluna `schema` de `tenants`;
* mitigação obrigatória por testes automatizados de isolamento entre clínicas e revisão de usos de `withoutGlobalScopes` / `DB::table`.

## Consequências

### Positivas

* Migrations passaram a executar uma única vez para todas as clínicas, eliminando o crescimento linear do tempo de deploy e o estado misto entre schemas.
* Simplificou a gestão de migrations, onboarding de novas clínicas e testes, além de dispensar o cabeçalho `X-Clinica` nas rotas autenticadas da API (tenant passou a vir diretamente do dono do token em `9356b12`).
* Como efeito colateral positivo, reduziu conexões e metadados no PostgreSQL, permitindo redução posterior de custo no RDS.

### Negativas

* Eliminou a barreira física por schema: qualquer consulta que contorne o Eloquent (`DB::table`, SQL cru ou `withoutGlobalScopes`) passa a depender de disciplina de revisão e testes automatizados para não vazar dados entre clínicas.
* Exigiu janela de migração dos dados existentes de 380 schemas para o schema único (concluída em junho de 2022) e a implementação prévia de criptografia de campos sensíveis ([ADR-011](./ADR-011-criptografia-cpf-notas-clinicas-e-hash-hmac.md)).

## Evidências

* **Commits:**
  * `396964c` (2022-06-07 — `feat: escopo global de tenant nos models`)
  * `e75b0d0` (2022-06-08 — `feat: middleware IdentificarTenant`)
  * `08fab1a` (2022-06-09 — `feat: tabelas da clínica no schema public com tenant_id`)
  * `f60eb60` (2022-06-14 — `chore: comando para copiar os dados dos schemas`)
  * `f61f605` (2022-06-21 — `test: isolamento entre clínicas`)
  * `827b1b7` (2022-06-28 — `refactor: remove schema por clínica`)
  * `9356b12` (2022-07-12 — `fix(api): tenant identificado pelo dono do token`)
* **Arquivos:**
  * `app/Tenancy/BelongsToTenant.php`
  * `app/Tenancy/TenantScope.php`
  * `app/Tenancy/TenantContext.php`
  * `app/Http/Middleware/IdentificarTenant.php`
  * `database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php`
  * `database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php`
  * `tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`
* **Rastros:**
  * `docs/postmortems/2022-04-12-deploy-travado.md`
  * `contexto/atas/2022-05-20-reuniao-tenancy.md`
  * `contexto/slack/arquitetura.md` (mensagens de 2022-05-20 e 2022-06-27)
  * `contexto/slack/geral.md` (mensagens de 2023-10-17 — fonte divergente analisada acima)
