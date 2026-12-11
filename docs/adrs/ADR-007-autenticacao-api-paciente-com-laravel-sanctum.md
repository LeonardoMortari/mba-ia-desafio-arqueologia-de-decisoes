# ADR-007: Autenticação da API do paciente com tokens opacos via Laravel Sanctum

- **Status:** Accepted
- **Date:** 2021-02-17
- **Depends on:** [ADR-006](./ADR-006-api-rest-versionada-na-url-no-monolito.md)

## Contexto

Com a criação da API `/api/v1` para o aplicativo mobile do paciente, era necessário definir um mecanismo de autenticação independente das sessões baseadas em cookie usadas no painel web da equipe da clínica. Um requisito crítico levantado durante a discussão foi a capacidade de revogar acesso imediatamente caso o paciente perdesse o celular ou fosse bloqueado pela clínica.

## Opções Consideradas

* **JWT stateless (`tymon/jwt-auth`):** proposta inicialmente por Beatriz Nogueira com base em experiência prévia. Descartada porque tokens stateless são difíceis de revogar imediatamente — exigiriam manter uma blacklist em cache ou tokens de vida curta com refresh token, o que na avaliação do CTO equivaleria a reinventar sessão sobre JWT, além de adicionar dependência mantida por terceiros.
* **Laravel Sanctum (tokens opacos persistidos em banco):** escolhida por ser pacote oficial do Laravel, suportar um token por dispositivo e tornar a revogação trivial (basta apagar o registro em `personal_access_tokens`).

## Decisão

Adotar o **Laravel Sanctum** (`laravel/sanctum`) para autenticação da API do paciente com **tokens opacos armazenados na tabela `personal_access_tokens`**, emitidos por dispositivo no endpoint `POST /api/v1/auth/token` e validados pelo guard `auth:sanctum` nas rotas protegidas.

*(Nota de evolução: inicialmente, durante o modelo multi-schema, `personal_access_tokens` ficava em cada schema de clínica e o app enviava o cabeçalho `X-Clinica`; após a unificação do banco na [ADR-012](./ADR-012-multi-tenancy-schema-unico-com-tenant-id.md) e o ajuste do commit `9356b12`, o tenant nas rotas autenticadas passou a ser resolvido diretamente pelo dono do token.)*

## Consequências

### Positivas

* Revogação instantânea de tokens por dispositivo ou por paciente diretamente no banco de dados.
* Redução de risco de manutenção por utilizar pacote oficial do ecossistema Laravel, sem dependências de terceiros para autenticação.
* Integração direta com o model `Paciente` (`HasApiTokens`) e com o middleware padrão de autenticação do framework.

### Negativas

* Cada requisição autenticada à API realiza consulta à tabela `personal_access_tokens` no banco de dados (diferente de uma validação puramente criptográfica stateless).
* Exigiu adicionar credencial própria de senha (`senha`) na tabela `pacientes` e gestão de acesso do app no painel da clínica.

## Evidências

* **Commits:**
  * `4381c6b` (2021-03-02 — `feat(api): instala sanctum`)
  * `e75f608` (2021-03-04 — `feat(api): login do paciente por token`)
  * `7e10085` (2021-04-20 — `feat: senha do app na ficha do paciente`)
  * `9356b12` (2022-07-12 — `fix(api): tenant identificado pelo dono do token`)
* **Arquivos:**
  * `composer.json`
  * `config/sanctum.php`
  * `app/Http/Controllers/Api/V1/AuthController.php`
  * `app/Models/Paciente.php`
  * `database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php`
* **Rastros:**
  * `contexto/slack/arquitetura.md` (mensagens de 2021-02-17 e 2021-02-18)
