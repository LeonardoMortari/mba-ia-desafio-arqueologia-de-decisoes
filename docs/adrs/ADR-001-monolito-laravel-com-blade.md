# ADR-001: Arquitetura monolítica em PHP/Laravel com renderização server-side em Blade

- **Status:** Accepted
- **Date:** 2019-04-01

## Contexto

No início do projeto em abril de 2019, a Horalis firmou compromisso com três clínicas parceiras (Clínica Movimento, Odonto Vila Mariana e Clínica Integrar) para colocar o MVP em produção no começo de julho, em um prazo inegociável de três meses, pois a primeira mensalidade passaria a contar a partir desse mês.

O escopo inicial compreendia agenda por profissional com bloqueio de horários, cadastro de pacientes, marcação/remarcação/cancelamento pela recepção, lembretes por e-mail e relatório simples de atendimentos — composto majoritariamente por formulários e listagens, sem necessidade de interface altamente dinâmica. A equipe técnica inicial tinha apenas duas pessoas (Rafael Lima e Juliana Prado), ambas experientes em PHP e Laravel.

## Opções Consideradas

* **Monólito em PHP com Laravel e telas renderizadas no servidor em Blade (sem front-end separado):** aproveita a experiência prévia do time, elimina a manutenção de dois projetos distintos (API + front-end) e atende telas baseadas em formulários e listagens dentro do prazo de três meses.
* **Back-end em Node.js com SPA em React:** descartada porque nenhum membro do time possuía experiência real com essa stack e o prazo de três meses não comportava a curva de aprendizado nem o custo de manter dois projetos separados.

## Decisão

Adotar um monólito em **PHP com Laravel** e renderização server-side em **Blade**, removendo o boilerplate de front-end JavaScript/Vue/Webpack do skeleton padrão do Laravel e utilizando CSS simples (`public/css/painel.css`).

## Consequências

### Positivas

* Permitiu entregar o MVP em produção para as três clínicas parceiras em julho de 2019, dentro do prazo de três meses.
* Eliminou a necessidade de pipeline de build JavaScript e reduziu a sobrecarga operacional de manter dois repositórios/projetos separados para um time enxuto.
* Aproveitou o domínio prévio da equipe em PHP e Laravel, acelerando o desenvolvimento inicial e a manutenção contínua (o sistema permanece sobre a mesma base arquitetural, atualizada até PHP 8.2 e Laravel 10).

### Negativas

* Interfaces ricas e interações mais dinâmicas no cliente ficam limitadas ao modelo de renderização no servidor.
* Conforme antecipado pelo CTO no kickoff, o surgimento posterior do app do paciente exigiu expor endpoints de API além das views Blade (o que viria a ser endereçado dentro do próprio monólito em 2021).

## Evidências

* **Commits:**
  * `c5c258b` (2019-04-01 — `projeto inicial (laravel 5.8)`)
  * `92b00f0` (2019-04-01 — `remove frontend do skeleton, vamos de blade puro`)
  * `5a498bb` (2019-04-04 — `layout base do painel`)
* **Arquivos:**
  * `composer.json`
  * `routes/web.php`
  * `public/css/painel.css`
  * `resources/views/layouts/painel.blade.php`
* **Rastros:**
  * `contexto/atas/2019-04-02-kickoff-tecnico.md` (seções 1 e 2)
  * `docs/ARQUITETURA.md` (seção "Visão geral")
