# ADR-014: Busca full-text de pacientes com Laravel Scout e Meilisearch

- **Status:** Rejected
- **Date:** 2023-06-06

## Contexto

Em maio de 2023, clínicas maiores relataram dificuldade na busca de pacientes no painel: quando a recepção digitava o nome com erro de grafia ou sem acento (por exemplo, "Joao Sauza" em vez de "João Souza"), o paciente não era encontrado pela consulta SQL existente.

Marcos Teixeira e Thiago Fonseca propuseram avaliar **Laravel Scout + Meilisearch** em uma prova de conceito de duas semanas, aprovada por Rafael Lima como experimento com prazo definido para coleta de dados reais antes de decisão definitiva. A PoC entrou no ar em 18/05/2023 com o Meilisearch rodando em um contêiner ao lado do worker. Durante o teste, em 24/05/2023, um reinício de madrugada do Meilisearch fez com que atualizações recentes fossem perdidas, deixando o índice da clínica Serra Azul desatualizado até reindexação manual.

## Opções Consideradas

* **Adotar Laravel Scout + Meilisearch em produção:** oferece busca tolerante a erros de digitação e acentos, mas adiciona um serviço de busca externo para operar, monitorar, fazer backup e reindexar em caso de falhas.
* **Manter a busca no PostgreSQL (rejeitando o Meilisearch):** evita introduzir um novo componente operacional na infraestrutura; para o volume atual (maior clínica com cerca de 30 mil pacientes), a busca no banco atende e pode ser refinada diretamente no filtro SQL se necessário.

## Decisão

**Rejeitar** a adoção de Laravel Scout e Meilisearch em produção após as duas semanas de experimento e **reverter completamente a PoC** (`a9de541`, `307e564`, `c99efbb`), desligando o contêiner do Meilisearch e mantendo a busca de pacientes diretamente no PostgreSQL.

## Consequências

### Positivas

* Evitou adicionar um novo serviço stateful na infraestrutura de produção (com custos recorrentes de monitoramento, backup, sincronização de índice e reindexação).
* Preservou a simplicidade arquitetural do monólito em um patamar de volume (~30 mil pacientes na maior clínica) onde o PostgreSQL ainda atende sem motor de busca dedicado.
* Deixou evidência prática documentada de por que um motor de busca separado não se justificava naquele porte.

### Negativas

* A recepção continuou sem tolerância automática a erros de digitação na busca por nome até eventual melhoria futura diretamente no PostgreSQL (por exemplo, extensões/normalização no banco).

## Evidências

* **Commits:**
  * `a08461f` (2023-05-16 — `feat: busca de pacientes com scout (poc)`)
  * `0494bd3` (2023-05-16 — `chore: meilisearch no compose`)
  * `8629f57` (2023-05-18 — `feat: indexa pacientes no meilisearch`)
  * `a9de541` (2023-06-06 — `Revert "feat: indexa pacientes no meilisearch"`)
  * `307e564` (2023-06-06 — `Revert "chore: meilisearch no compose"`)
  * `c99efbb` (2023-06-06 — `Revert "feat: busca de pacientes com scout (poc)"`)
* **Arquivos:**
  * `app/Http/Controllers/PacienteController.php`
  * `app/Models/Paciente.php`
  * `docker-compose.yml`
  * `composer.json`
  * `config/scout.php` (adicionado em `a08461f` e removido em `c99efbb`)
* **Rastros:**
  * `contexto/slack/geral.md` (mensagens de 2023-05-09, 2023-05-18, 2023-05-24, 2023-06-06 e 2023-06-07)
