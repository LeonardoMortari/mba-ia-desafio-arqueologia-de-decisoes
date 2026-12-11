# ADR-006: API REST versionada na URL (`/api/v1`) dentro do monólito

- **Status:** Accepted
- **Date:** 2021-02-17
- **Depends on:** [ADR-001](./ADR-001-monolito-laravel-com-blade.md)

## Contexto

Em fevereiro de 2021, a Horalis definiu o escopo da primeira versão do aplicativo mobile do paciente (consultar horários livres, marcar consulta, visualizar agendamentos e cancelar). Até então, todo o sistema atendia apenas o painel web em Blade.

Como aplicativos distribuídos nas lojas (App Store / Google Play) não permitem forçar atualização imediata — havendo pacientes usando versões antigas por meses —, a API precisava oferecer garantias de estabilidade de contrato e suporte a evolução sem quebra.

*(Nota sobre o documento de 2019: `docs/ARQUITETURA.md` listava em "Próximos passos" uma API GraphQL para o app mobile e a separação da agenda em microsserviço em 2020. Nenhuma dessas duas ideias foi adotada na prática; em fevereiro de 2021, o time decidiu expor uma API REST no mesmo monólito.)*

## Opções Consideradas

* **API REST no monólito com versionamento na URL (`/api/v1/...`):** fácil de visualizar em logs, simples de rotear no Laravel (`routes/api.php`) e trivial de configurar como base URL no aplicativo mobile.
* **Versionamento via header HTTP:** levantada por Marcos Teixeira como potencialmente mais "correta" sob convenções REST, mas descartada em favor da simplicidade operacional e legibilidade nos logs e rotas da URL.
* **API GraphQL ou microsserviço separado:** constavam como "Próximos passos" em `docs/ARQUITETURA.md` (julho/2019), mas **Needs Input**: as fontes não registram se GraphQL ou a extração de microsserviço chegaram a ser reavaliados formalmente em fevereiro de 2021 nem os motivos exatos do abandono dessa intenção de 2019.

## Decisão

Construir a API do aplicativo do paciente como uma **API REST dentro do mesmo monólito Laravel** (`routes/api.php`), utilizando **versionamento explícito na URL** sob o prefixo `/api/v1`, preservando retrocompatibilidade da `v1` caso uma `v2` seja necessária no futuro.

## Consequências

### Positivas

* Reaproveitou toda a infraestrutura, models, regras de negócio e pipeline de deploy do monólito existente, permitindo colocar a `/api/v1` em produção em cerca de um mês (março de 2021).
* Facilitou depuração e observabilidade de tráfego por versão diretamente nos logs HTTP e nas rotas.
* A estabilidade de contrato da `v1` suportou a evolução do app até a versão 3.0 (agosto de 2023) sem necessidade de criar uma `/api/v2`.

### Negativas

* Mantém o tráfego do painel web e do app mobile acoplados no mesmo artefato de deploy e pool de instâncias da aplicação.
* Quando surgirem mudanças incompatíveis de contrato, exigirá manter rotas e controladores de múltiplas versões convivendo no mesmo repositório.

## Evidências

* **Commits:**
  * `4381c6b` (2021-03-02 — `feat(api): instala sanctum`)
  * `c1f87bc` (2021-03-09 — `feat(api): horários livres do profissional`)
  * `5d1b376` (2021-03-11 — `feat(api): agendamentos do paciente`)
  * `b267361` (2021-03-17 — `feat(api): cancelamento pelo app`)
  * `4f09b9c` (2021-03-23 — `test(api): endpoints da v1`)
* **Arquivos:**
  * `routes/api.php`
  * `app/Http/Controllers/Api/V1/AgendamentoController.php`
  * `app/Http/Controllers/Api/V1/HorarioController.php`
  * `app/Http/Resources/AgendamentoResource.php`
* **Rastros:**
  * `contexto/slack/arquitetura.md` (mensagens de 2021-02-17, 2021-03-24 e 2023-08-01)
  * `docs/ARQUITETURA.md` (seção "Próximos passos", registrando o plano anterior não concretizado)
