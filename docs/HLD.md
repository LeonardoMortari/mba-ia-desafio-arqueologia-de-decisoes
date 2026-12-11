# High Level Design (HLD) — Horalis (Estado Atual)

> **Escopo:** Este documento retrata a arquitetura da Horalis **como ela existe hoje no `HEAD` do repositório**, conferida diretamente no código-fonte, nas migrations, nas configurações e no `docker-compose.yml`. Ele substitui o retrato histórico de 2019 presente em [`docs/ARQUITETURA.md`](./ARQUITETURA.md), que permanece preservado apenas como fonte histórica.
>
> **Diagramas C4 correspondentes:** [C1 — Contexto](./c4/horalis-c1.puml) | [C2 — Containers](./c4/horalis-c2.puml) | [C3 — Componentes](./c4/horalis-c3.puml)  
> **Decisões arquiteturais:** [Índice de ADRs](./adrs/README.md)

---

## 1. Objetivo Técnico

A **Horalis** é uma plataforma SaaS multi-tenant de agendamento para clínicas médicas e odontológicas que atende centenas de clínicas (mais de 900 ativas em 2025) a partir de uma única base de código. Tecnicamente, o sistema tem como objetivos:

* disponibilizar um **painel web server-side** para a equipe das clínicas (administração, recepção e profissionais) gerenciar agenda, pacientes, bloqueios, anexos de exames e lista de espera;
* expor uma **API REST versionada (`/api/v1`)** para consumo pelo aplicativo mobile do paciente (consulta de horários livres, criação/reagendamento/cancelamento e listagem de agendamentos);
* operar o **disparo assíncrono e confiável de lembretes de consulta** com 24 horas de antecedência via WhatsApp (com fallback automático para SMS);
* garantir **isolamento lógico entre clínicas** e **proteção de dados sensíveis sob a LGPD** (CPF e notas clínicas criptografados em nível de aplicação e anexos privados em object storage).

---

## 2. Arquitetura Geral

A Horalis segue o estilo de **monólito modular stateless em PHP 8.2 com Laravel 10** ([ADR-001](./adrs/ADR-001-monolito-laravel-com-blade.md)), executando a partir de uma única imagem de aplicação (`horalis-app`) desdobrada em três papéis de processo distintos — servidor web (`app`), consumidor de filas (`worker`) e agendador de tarefas (`scheduler`) — apoiados por serviços gerenciados na AWS em produção ([ADR-008](./adrs/ADR-008-migracao-infraestrutura-vps-para-aws.md)).

### Topologia de containers (estado atual)

| Container / Serviço | Tecnologia (HEAD / Produção) | Responsabilidade | ADR vigente |
|---|---|---|---|
| **Proxy Reverso (`nginx`)** | `nginx:1.27.5-alpine` | Terminação HTTP local (porta `8080:80`), compressão `gzip`, limite de upload (`20M`), arquivos estáticos em `public/` e encaminhamento FastCGI para `app:9000` | [ADR-001](./adrs/ADR-001-monolito-laravel-com-blade.md) |
| **Aplicação (`app`)** | PHP 8.2 / Laravel 10 (PHP-FPM) | Serve o painel Blade (`routes/web.php`) e a API REST `/api/v1` (`routes/api.php`); stateless para escalar horizontalmente atrás do load balancer | [ADR-001](./adrs/ADR-001-monolito-laravel-com-blade.md), [ADR-006](./adrs/ADR-006-api-rest-versionada-na-url-no-monolito.md), [ADR-008](./adrs/ADR-008-migracao-infraestrutura-vps-para-aws.md) |
| **Worker (`worker`)** | PHP 8.2 / Laravel 10 (`queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`) | Processa jobs assíncronos da fila Redis, principalmente envio de lembretes (`EnviarLembreteAgendamento`) | [ADR-004](./adrs/ADR-004-filas-assincronas-com-redis-e-worker-dedicado.md) |
| **Scheduler (`scheduler`)** | PHP 8.2 / Laravel 10 (`schedule:work`) | Executa tarefas agendadas (`lembretes:enfileirar` a cada 10 min com `withoutOverlapping()`) em processo isolado | [ADR-008](./adrs/ADR-008-migracao-infraestrutura-vps-para-aws.md) |
| **Banco de Dados (`postgres`)** | PostgreSQL 16 (`postgres:16.15-alpine` / AWS RDS) | Persistência relacional em **schema único (`public`)** com coluna `tenant_id`, tokens Sanctum e `failed_jobs` | [ADR-012](./adrs/ADR-012-multi-tenancy-schema-unico-com-tenant-id.md) |
| **Cache, Sessões e Filas (`redis`)** | Redis 7 (`redis:7.2.16-alpine` / AWS ElastiCache) | Filas de jobs (`QUEUE_CONNECTION=redis`), sessões do painel (`SESSION_DRIVER=redis`) e locks de idempotência (`CACHE_DRIVER=redis`) | [ADR-004](./adrs/ADR-004-filas-assincronas-com-redis-e-worker-dedicado.md), [ADR-010](./adrs/ADR-010-sessoes-http-no-redis.md) |
| **Object Storage (`s3`)** | Amazon S3 (`adobe/s3mock:4.7.0` em dev, bucket `horalis-anexos`) | Armazenamento privado de anexos/exames de agendamentos servidos por URLs pré-assinadas (10 min) | [ADR-009](./adrs/ADR-009-armazenamento-anexos-s3-com-url-pre-assinada.md) |

### Integrações externas ativas

* **App Mobile do Paciente** *(cliente externo)*: consome `/api/v1` via HTTPS/JSON com Bearer token Sanctum.
* **Meta WhatsApp Cloud API** (`https://graph.facebook.com/{versao}/{phone_number_id}/messages`): canal principal de lembretes via template aprovado (`pt_BR`) para pacientes com `aceita_whatsapp = true` ([ADR-015](./adrs/ADR-015-whatsapp-cloud-api-principal-com-fallback-sms.md)).
* **Twilio SMS API** (`https://api.twilio.com/2010-04-01/Accounts/{sid}/Messages.json`): canal de fallback automático quando o paciente não tem opt-in de WhatsApp ou o envio pela Meta falha ([ADR-005](./adrs/ADR-005-abstracao-canal-lembrete-e-sms-twilio.md), [ADR-015](./adrs/ADR-015-whatsapp-cloud-api-principal-com-fallback-sms.md)).
* **Sentry** (`sentry/sentry-laravel` v4): rastreamento e agrupamento externo de exceções não tratadas ([ADR-003](./adrs/ADR-003-monitoramento-de-erros-com-sentry.md)).

*(Nota: o envio de lembretes por e-mail/SMTP e o contêiner Mailhog foram removidos em 2023–2024; o experimento com Laravel Scout/Meilisearch foi revertido em 2023 conforme [ADR-014](./adrs/ADR-014-busca-pacientes-laravel-scout-meilisearch.md).)*

---

## 3. Componentes

Dentro do monólito Laravel (`app/`), a aplicação organiza-se nos seguintes componentes lógicos:

* **Multi-tenancy (`app/Tenancy/`, `app/Http/Middleware/IdentificarTenant.php`):** `IdentificarTenant` resolve o `Tenant` a partir de `$request->user()->tenant_id` e popula o singleton `TenantContext`. A trait `BelongsToTenant` aplica o global scope `TenantScope` (filtrando `where tenant_id = ...`) e preenche `tenant_id` na criação de registros ([ADR-012](./adrs/ADR-012-multi-tenancy-schema-unico-com-tenant-id.md)).
* **Painel Web (`app/Http/Controllers/`, `resources/views/`):** controladores `LoginController`, `AgendaController`, `AgendamentoController`, `PacienteController`, `AnexoController`, `ProfissionalController` e `ListaEsperaController` renderizam views Blade estilizadas por `public/css/painel.css` ([ADR-001](./adrs/ADR-001-monolito-laravel-com-blade.md)).
* **API Mobile v1 (`app/Http/Controllers/Api/V1/`, `app/Http/Resources/AgendamentoResource.php`):** controladores `AuthController`, `HorarioController` e `AgendamentoController` expõem a interface REST `/api/v1` protegida por Sanctum ([ADR-006](./adrs/ADR-006-api-rest-versionada-na-url-no-monolito.md), [ADR-007](./adrs/ADR-007-autenticacao-api-paciente-com-laravel-sanctum.md)).
* **Serviço de Disponibilidade (`app/Agenda/Disponibilidade.php`):** encapsula cálculo de horários livres, checagem de conflitos e validação de bloqueios/feriados (`config/feriados.php`), compartilhado entre painel web e API v1.
* **Criptografia de Dados Sensíveis (`app/Criptografia/HashCpf.php` + casts nos models):** aplica cast `encrypted` em `Paciente.cpf` e `Agendamento.notas_clinicas` e calcula `cpf_hash` (HMAC-SHA256) no hook `saving` de `Paciente` ([ADR-011](./adrs/ADR-011-criptografia-cpf-notas-clinicas-e-hash-hmac.md)).
* **Armazenamento de Anexos (`app/Anexos/ArmazenamentoAnexos.php`):** realiza upload de arquivos para o disco `s3` sob o prefixo `tenants/{tenant_id}/agendamentos/{id}/{uuid}.{ext}` e gera URLs pré-assinadas válidas por 10 minutos ([ADR-009](./adrs/ADR-009-armazenamento-anexos-s3-com-url-pre-assinada.md)).
* **Eventos e Listeners de Domínio (`app/Events/`, `app/Listeners/`, `app/Providers/EventServiceProvider.php`):** `Agendamento::alterarStatus()` dispara `AgendamentoStatusAlterado`, consumido sincronamente por `RegistrarMudancaDeStatus` (log estruturado) e `AvisarListaEspera` (marcação de `avisado_em` e log em cancelamentos) ([ADR-013](./adrs/ADR-013-eventos-internos-mudanca-status-agendamento.md)).
* **Motor de Lembretes (`app/Console/Commands/EnfileirarLembretes.php`, `app/Jobs/EnviarLembreteAgendamento.php`, `app/Lembretes/`):** o comando agendado seleciona consultas das próximas 24h por fuso do tenant, aplica trava de cache (`Cache::add`) e despacha jobs na fila `notificacoes`; o worker executa `FabricaDeCanais` → `CanalComFallback` (`WhatsAppCloud` → `SmsTwilio`, com `LogCanal` em ambiente local) ([ADR-004](./adrs/ADR-004-filas-assincronas-com-redis-e-worker-dedicado.md), [ADR-005](./adrs/ADR-005-abstracao-canal-lembrete-e-sms-twilio.md), [ADR-015](./adrs/ADR-015-whatsapp-cloud-api-principal-com-fallback-sms.md)).
* **Comandos Operacionais (`app/Console/Commands/`):** além de `lembretes:enfileirar`, disponibiliza `relatorios:faltas` (taxa de faltas por profissional/mês) e `pacientes:criptografar-dados`.
* **Observabilidade e Exceções (`app/Exceptions/Handler.php`, `config/sentry.php`):** captura exceções não tratadas e encaminha ao Sentry ([ADR-003](./adrs/ADR-003-monitoramento-de-erros-com-sentry.md)).

---

## 4. Fluxo de Requisição

### 4.1. Painel Web (Recepção / Equipe da Clínica)

1. O navegador envia requisição HTTP(S) ao **Nginx**, que encaminha requisições PHP via FastCGI ao container **`app`** (PHP-FPM).
2. A stack `web` de middlewares executa descriptografia de cookies, carregamento de sessão no **Redis** (`StartSession`), validação CSRF (`VerifyCsrfToken`), autenticação (`auth`) e identificação da clínica (`IdentificarTenant`, populando `TenantContext`).
3. O controlador executa consultas Eloquent automaticamente filtradas por `tenant_id` (`TenantScope`) no **PostgreSQL** e renderiza a view Blade.
4. No download de anexos (`GET /anexos/{id}`), `AnexoController` valida a existência do anexo dentro do tenant e responde com redirect `302` para a **URL pré-assinada do S3** (expiração de 10 minutos).
5. Em alterações de status (`PATCH /agendamentos/{id}/status`), `Agendamento::alterarStatus()` salva a alteração e dispara sincronamente `AgendamentoStatusAlterado` (`RegistrarMudancaDeStatus` e `AvisarListaEspera`).

### 4.2. API Mobile (`/api/v1`)

1. O **App Mobile** envia requisição JSON ao **Nginx** → **`app`**, passando pelo grupo `api` (`ThrottleRequests:api`).
2. Para autenticação (`POST /api/v1/auth/token`), `AuthController` recebe `email`, `senha`, `clinica` (slug) e `dispositivo`, define o `TenantContext` pelo slug, valida o hash da senha do `Paciente` e emite um token opaco Sanctum gravado em `personal_access_tokens` (HTTP `201`).
3. Nas demais rotas (`GET /horarios`, `GET/POST/DELETE /agendamentos`), `auth:sanctum` valida o Bearer token em `personal_access_tokens` e `IdentificarTenant` define o `TenantContext` diretamente pelo `tenant_id` do paciente dono do token.
4. Na marcação ou reagendamento (`POST /api/v1/agendamentos`), `Api\V1\AgendamentoController::store` abre transação (`DB::transaction`) com `Profissional::lockForUpdate()`, valida conflito e janela via `Disponibilidade`, cria o novo agendamento, cancela o anterior (se `reagendar_de` informado, disparando `AgendamentoStatusAlterado`) e devolve `AgendamentoResource` (HTTP `201`, ou `409` em caso de horário ocupado).

### 4.3. Fluxo Assíncrono de Lembretes

1. A cada 10 minutos, o container **`scheduler`** (`php artisan schedule:work`) dispara `php artisan lembretes:enfileirar` com `withoutOverlapping()`.
2. `EnfileirarLembretes` itera sobre todos os `Tenant`, calcula o horário atual no fuso da clínica (`$tenant->agora()`) e busca agendamentos `agendado`/`confirmado` nas próximas 24 horas sem `lembrete_enviado_em`.
3. Para cada agendamento, tenta adquirir trava de idempotência no **Redis** (`Cache::add("lembretes:enfileirado:{$id}", true, 1h)`) e despacha `EnviarLembreteAgendamento` na fila `notificacoes`.
4. O container **`worker`** consome o job (`$tries = 3`, `$timeout = 30s`, `$backoff = [30, 120, 300]s`), carrega o agendamento e aciona `CanalComFallback`: tenta **WhatsApp Cloud API** (se `aceita_whatsapp = true` e há telefone); em caso de ausência de opt-in ou falha HTTP (timeout 10s), registra warning em log e faz fallback para **Twilio SMS** (timeout 10s).
5. Ao concluir o envio, grava `lembrete_enviado_em`. Se todos os canais falharem nas 3 tentativas, o job é persistido em `failed_jobs` no PostgreSQL e a exceção é reportada ao **Sentry**.

---

## 5. Modelo de Dados

O sistema utiliza uma única base **PostgreSQL 16** no schema `public` ([ADR-012](./adrs/ADR-012-multi-tenancy-schema-unico-com-tenant-id.md)), composta por 12 tabelas efetivas (migrations em `database/migrations/`):

### Tabelas globais / infraestrutura

* **`tenants`:** `id`, `nome`, `slug` (único), `timezone` (default `America/Sao_Paulo`), timestamps *(coluna legada `schema` removida em `2022_06_28`)*.
* **`users`:** equipe da clínica — `id`, `tenant_id` (index), `name`, `email` (único global), `password` (hash), `papel` (`admin`, `recepcao`, `profissional`), `remember_token`, timestamps.
* **`personal_access_tokens`:** tokens Sanctum polimórficos (`tokenable_type`/`tokenable_id`, `name`, `token` único, `abilities`, `last_used_at`, `expires_at`).
* **`failed_jobs`:** registro de jobs falhos (`uuid` único, `connection`, `queue`, `payload`, `exception`, `failed_at`).
* **`password_resets`:** tabela padrão do skeleton Laravel (`email`, `token`, `created_at`).

### Tabelas multi-tenant da clínica (todas com `tenant_id` FK → `tenants` e `BelongsToTenant`)

* **`profissionais`:** `id`, `tenant_id`, `nome`, `especialidade`, `registro`, `email`, `ativo`.
* **`servicos`:** `id`, `tenant_id`, `nome`, `duracao_minutos` (default 30).
* **`disponibilidades`:** `id`, `tenant_id`, `profissional_id` (FK cascade), `dia_semana` (0–6), `hora_inicio`, `hora_fim`.
* **`bloqueios`:** `id`, `tenant_id`, `profissional_id` (nullable FK cascade; `null` bloqueia a clínica inteira), `data`, `data_fim` (nullable, suporte a faixas), `motivo`.
* **`pacientes`:** `id`, `tenant_id`, `nome`, `cpf` (`TEXT`, **cifrado pela aplicação**), `cpf_hash` (`VARCHAR(64)`, index, HMAC-SHA256 — [ADR-011](./adrs/ADR-011-criptografia-cpf-notas-clinicas-e-hash-hmac.md)), `telefone`, `email` (único por `(tenant_id, email)`), `data_nascimento`, `senha` (hash para o app), `aceita_whatsapp` (boolean default `false`).
* **`agendamentos`:** `id`, `tenant_id`, `paciente_id`, `profissional_id`, `servico_id`, `inicio`, `fim` (index `(profissional_id, inicio)`), `status` (`agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`), `notas_clinicas` (`TEXT`, **cifrado pela aplicação** — [ADR-011](./adrs/ADR-011-criptografia-cpf-notas-clinicas-e-hash-hmac.md)), `lembrete_enviado_em`, `link_teleconsulta`, `convenio` (index).
* **`anexos`:** `id`, `tenant_id`, `agendamento_id` (FK cascade), `caminho` (chave no S3), `nome_original`, `tipo` (MIME), `tamanho`.
* **`lista_espera`:** `id`, `tenant_id`, `paciente_id`, `profissional_id` (nullable), `servico_id` (nullable), `data_desejada`, `observacao`, `avisado_em` (index `(tenant_id, data_desejada)`).

---

## 6. Interfaces Públicas

### 6.1. Painel Web (`routes/web.php`)

| Método e Rota | Autenticação / Middleware | Função |
|---|---|---|
| `GET /health` | Público | Health check HTTP (`{"status": "ok"}`) |
| `GET /login`, `POST /login` | `guest` | Autenticação da equipe da clínica (sessão Redis) |
| `POST /logout` | `auth` | Encerramento de sessão |
| `GET /` → redirect `/agenda`, `GET /agenda` | `auth`, `tenant` | Agenda diária com filtro por data/profissional e resumo por status |
| `GET /agendamentos/novo`, `POST /agendamentos` | `auth`, `tenant` | Criação de agendamento pela recepção |
| `PATCH /agendamentos/{id}/status` | `auth`, `tenant` | Mudança de status (dispara `AgendamentoStatusAlterado`) |
| `POST /agendamentos/{id}/anexos` | `auth`, `tenant` | Upload de anexo para S3 (até 10 MB; `pdf`, `jpg`, `jpeg`, `png`, `txt`) |
| `GET /anexos/{id}` | `auth`, `tenant` | Redirect `302` para URL pré-assinada no S3 (validade 10 min) |
| `GET /pacientes`, `POST /pacientes`, `GET /pacientes/{id}` | `auth`, `tenant` | Listagem/busca por nome (`ilike`), cadastro e ficha com histórico |
| `GET /pacientes/busca` | `auth`, `tenant` | Busca exata de paciente por CPF via `cpf_hash` (HMAC-SHA256) |
| `GET /profissionais`, `GET /lista-espera` | `auth`, `tenant` | Listagem de profissionais e lista de espera |

### 6.2. API REST do App do Paciente (`routes/api.php` — prefixo `/api/v1`, [ADR-006](./adrs/ADR-006-api-rest-versionada-na-url-no-monolito.md))

| Método e Endpoint | Autenticação | Função / Contrato |
|---|---|---|
| `POST /api/v1/auth/token` | Público (`throttle:api`) | Autentica paciente (`email`, `senha`, `clinica`, `dispositivo?`) e retorna `token` Bearer Sanctum (`201` / `422`) |
| `GET /api/v1/horarios` | `auth:sanctum`, `tenant` | Lista horários livres (`profissional_id`, `servico_id`, `data >= hoje` no fuso da clínica) |
| `GET /api/v1/agendamentos` | `auth:sanctum`, `tenant` | Lista agendamentos paginados (20/página) do paciente autenticado com profissional e serviço |
| `POST /api/v1/agendamentos` | `auth:sanctum`, `tenant` | Cria agendamento ou reagenda atomicamente via `reagendar_de` (`201`, `409` conflito, `422` fora da agenda) |
| `DELETE /api/v1/agendamentos/{id}` | `auth:sanctum`, `tenant` | Cancela agendamento do próprio paciente (`204`, ou `404` se de outro paciente) |

---

## 7. Escalabilidade

* **Aplicação web/API stateless:** a externalização de anexos para o S3 ([ADR-009](./adrs/ADR-009-armazenamento-anexos-s3-com-url-pre-assinada.md)) e sessões para o Redis ([ADR-010](./adrs/ADR-010-sessoes-http-no-redis.md)) permite escalar o container `app` horizontalmente atrás do balanceador de carga na AWS sem afinidade de sessão ou disco compartilhado.
* **Processamento assíncrono desacoplado:** o envio de lembretes escala independentemente das requisições HTTP por meio de workers dedicados consumindo a fila `notificacoes` no Redis ([ADR-004](./adrs/ADR-004-filas-assincronas-com-redis-e-worker-dedicado.md)). O `scheduler` roda em réplica única isolada (`withoutOverlapping()`) para evitar enfileiramento concorrente ([ADR-008](./adrs/ADR-008-migracao-infraestrutura-vps-para-aws.md)).
* **Migrations em tempo constante por clínica:** a unificação no schema único com `tenant_id` ([ADR-012](./adrs/ADR-012-multi-tenancy-schema-unico-com-tenant-id.md)) eliminou o gargalo `O(N)` de migrations por clínica que limitava o crescimento da base.
* **Gargalos atuais de escala:**
  * o comando `lembretes:enfileirar` percorre todos os `Tenant` sequencialmente em um único comando a cada 10 minutos;
  * a busca por nome de paciente utiliza `WHERE nome ILIKE '%q%'` no PostgreSQL (após rejeição do Meilisearch na [ADR-014](./adrs/ADR-014-busca-pacientes-laravel-scout-meilisearch.md)), que tende a varredura sequencial sem índice trigram;
  * há uma única instância relacional PostgreSQL (RDS) compartilhada entre todas as clínicas.

---

## 8. Segurança

* **Isolamento multi-tenant lógico:** aplicado automaticamente em consultas Eloquent via `IdentificarTenant` + `TenantContext` + `TenantScope` (`BelongsToTenant`), coberto por suíte de testes de isolamento (`tests/Feature/Tenancy/IsolamentoEntreClinicasTest.php`) ([ADR-012](./adrs/ADR-012-multi-tenancy-schema-unico-com-tenant-id.md)).
* **Criptografia de dados sensíveis (LGPD):** `Paciente.cpf` e `Agendamento.notas_clinicas` são criptografados em nível de aplicação com o cast `encrypted` do Laravel (`APP_KEY`); buscas por CPF usam `cpf_hash` (HMAC-SHA256 com `CPF_HASH_KEY` fora do banco). `Paciente::$hidden` oculta `cpf`, `cpf_hash` e `senha` na serialização ([ADR-011](./adrs/ADR-011-criptografia-cpf-notas-clinicas-e-hash-hmac.md)).
* **Autenticação:**
  * Painel web: sessão no Redis com cookies `http_only = true`, `same_site = lax`, criptografia de cookies e proteção CSRF (`VerifyCsrfToken`), senhas com hash (`bcrypt`/`hashed` cast) ([ADR-010](./adrs/ADR-010-sessoes-http-no-redis.md)).
  * API mobile: tokens opacos revogáveis por dispositivo via Laravel Sanctum (`auth:sanctum`), com rate limiting padrão do grupo `api` (`ThrottleRequests:api`) e autorização de propriedade nos agendamentos (`$request->user()->agendamentos()`) ([ADR-007](./adrs/ADR-007-autenticacao-api-paciente-com-laravel-sanctum.md)).
* **Anexos privados:** bucket S3 com acesso público bloqueado, permissão mínima por IAM role, validação de MIME/tamanho (10 MB) e entrega exclusivamente via URL pré-assinada válida por 10 minutos ([ADR-009](./adrs/ADR-009-armazenamento-anexos-s3-com-url-pre-assinada.md)).
* **Privacidade em observabilidade:** `config/sentry.php` mantém `send_default_pii = false` e `sql_bindings = false` por padrão.

---

## 9. Observabilidade

* **Rastreamento de erros:** `sentry/sentry-laravel` v4 integrado em `app/Exceptions/Handler.php` captura exceções não tratadas da aplicação web, da API e dos workers, com breadcrumbs de logs, queries SQL (sem bindings), cache, filas e requisições HTTP ([ADR-003](./adrs/ADR-003-monitoramento-de-erros-com-sentry.md)).
* **Logs estruturados:** `LOG_CHANNEL=stderr` configurado para coleta por infraestrutura de contêineres; o sistema registra eventos relevantes de negócio e operação, incluindo:
  * transições de status de agendamento (`RegistrarMudancaDeStatus`, com `agendamento_id`, `tenant_id`, `de`, `para`, `usuario_id`);
  * avisos da lista de espera (`AvisarListaEspera`);
  * falhas de envio por canal no `CanalComFallback` (`Log::warning`);
  * uso de `LogCanal` em ambientes de desenvolvimento/teste.
* **Saúde e fila de falhas:** endpoint `GET /health` para checagem básica de disponibilidade HTTP pelo balanceador de carga e tabela `failed_jobs` para auditoria e reprocessamento de falhas definitivas de lembretes.
* **Lacunas atuais:** `SENTRY_TRACES_SAMPLE_RATE=0` por padrão no `.env.example` (tracing distribuído/APM desabilitado) e inexistência de exportador dedicado de métricas de negócio/infraestrutura (como taxa de entrega WhatsApp vs. fallback SMS ou tamanho de fila).

---

## 10. Riscos

Os riscos e dívidas técnicas abaixo foram identificados na leitura do código atual (`HEAD`) e não constituem novas decisões arquiteturais:

1. **Condição de corrida em agendamentos pelo painel web:** enquanto `Api\V1\AgendamentoController::store` usa `DB::transaction` + `Profissional::lockForUpdate()`, `App\Http\Controllers\AgendamentoController::store` verifica `conflita()` e executa `Agendamento::create()` sem transação nem lock pessimista, permitindo *double-booking* em marcações concorrentes.
2. **Ausência de autorização por papel (RBAC) no painel:** `User` define papéis (`admin`, `recepcao`, `profissional`) e `ehAdmin()`, mas `routes/web.php` aplica apenas `['auth', 'tenant']` sem Policies, Gates ou middleware por papel — qualquer usuário da clínica pode acessar todas as rotas, inclusive visualizar/criar `notas_clinicas`.
3. **Dependência crítica do escopo lógico de multi-tenancy e coluna `tenant_id` anulável:** a migration `2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php` criou `tenant_id` como `nullable`, e o isolamento depende integralmente do `TenantScope` no Eloquent; consultas diretas via `DB::table`, SQL cru ou `withoutGlobalScopes` representam risco de vazamento cruzado entre clínicas.
4. **Ponto único de impacto no Redis:** o Redis sustenta simultaneamente sessões web, filas de lembretes e locks de idempotência (`lembretes:enfileirado:{id}`). Uma falha ou reinício sem persistência desloga todos os usuários do painel, interrompe lembretes e remove travas anti-duplicação.
5. **Gestão sensível de `APP_KEY` e `CPF_HASH_KEY`:** não há mecanismo de rotação gradual de chaves implementado; perda ou alteração de `APP_KEY` inviabiliza a descriptografia de `cpf` e `notas_clinicas`, e alteração de `CPF_HASH_KEY` quebra a busca por CPF até reprocessamento completo.
6. **Tokens Sanctum sem expiração nem endpoint de logout na API:** `config/sanctum.php` define `'expiration' => null` e `routes/api.php` não expõe rota para revogação de token pelo próprio aplicativo, exigindo intervenção direta no banco em caso de perda de dispositivo.
7. **`TrustProxies::$proxies` não definido no código:** `app/Http/Middleware/TrustProxies.php` configura os cabeçalhos `X-Forwarded-*` e `AWS_ELB`, mas mantém `protected $proxies;` como `null`, podendo impedir o reconhecimento correto de IP cliente e esquema HTTPS atrás de load balancers caso não seja sobrescrito ou ajustado no deploy.
8. **Listener `AvisarListaEspera` síncrono e sem envio real de notificação:** executa dentro da requisição HTTP de cancelamento (e dentro da transação de reagendamento na API), mas apenas atualiza `avisado_em` e escreve `Log::info`, sem notificar de fato o paciente ou a recepção.
9. **Health check superficial e ausência de métricas operacionais:** `GET /health` não valida conectividade com PostgreSQL, Redis ou S3, podendo manter uma instância degradada recebendo tráfego no balanceador; além disso, falhas silenciosas de fallback (WhatsApp caindo repetidamente para SMS) só aparecem em logs de warning.
10. **Escalabilidade da busca de pacientes por nome (`ILIKE '%q%'`):** sem índice trigram (`pg_trgm`) ou normalização de acentos no PostgreSQL, buscas em clínicas com dezenas de milhares de pacientes podem degradar latência e CPU do banco.
