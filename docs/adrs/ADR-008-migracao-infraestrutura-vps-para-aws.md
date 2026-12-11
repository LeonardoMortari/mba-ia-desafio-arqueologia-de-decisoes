# ADR-008: Migração da infraestrutura de VPS única para AWS com serviços gerenciados e contêineres dedicados

- **Status:** Accepted
- **Date:** 2021-06-07

## Contexto

Desde 2019, a Horalis rodava integralmente em uma única VPS (Nginx, PHP-FPM, PostgreSQL, Redis, Supervisor e cron no mesmo servidor), com deploy manual/scriptado via `scripts/deploy.sh`. Em maio e junho de 2021, a aplicação foi adaptada para operar atrás de um balanceador de carga (`TrustProxies`), teve os scripts de VPS removidos, passou a contar com endpoint de `/health` e separou o agendador em contêiner próprio (`scheduler` executando `php artisan schedule:work`). Em 07/06/2021, Rafael Lima registrou no canal `#arquitetura` que a migração da VPS para a AWS havia sido concluída na sexta-feira anterior, passando a rodar sobre RDS (PostgreSQL), ElastiCache (Redis) e instâncias separadas de aplicação e worker.

**Needs Input:** As fontes disponíveis só registram a migração após a sua conclusão. Não há registro em atas, e-mails ou Slack sobre qual gatilho operacional ou comercial motivou a saída da VPS naquele momento nem por que a AWS foi escolhida em detrimento de outros provedores.

## Opções Consideradas

* **AWS com serviços gerenciados (RDS, ElastiCache), balanceador de carga e contêineres separados (aplicação, worker e scheduler):** opção implementada e em operação desde junho de 2021.
* **Needs Input:** As fontes não registram outras alternativas avaliadas (como escalar verticalmente a VPS, migrar para outro provedor de nuvem como GCP, Azure ou DigitalOcean, ou manter PostgreSQL/Redis autogerenciados em instâncias dedicadas).

## Decisão

Migrar a infraestrutura de produção da VPS única para a **AWS**, separando os componentes em serviços gerenciados (**RDS** para PostgreSQL e **ElastiCache** para Redis) e processos/contêineres dedicados para a aplicação web atrás de balanceador de carga, o **worker** de filas e o **scheduler** (`php artisan schedule:work`), encerrando o uso dos scripts locais da VPS (`scripts/deploy.sh`, `scripts/crontab`, `scripts/supervisor/horalis-worker.conf`).

## Consequências

### Positivas

* Removeu o ponto único de concentração de todos os serviços numa mesma VPS e delegou operação básica de banco de dados e cache para serviços gerenciados (RDS e ElastiCache).
* Preparou a aplicação para escalonamento horizontal atrás de balanceador de carga (com `TrustProxies` e `/health`) e evitou duplicação do cron em múltiplas instâncias ao isolar o `scheduler` em contêiner próprio.
* Viabilizou posteriormente o uso de serviços complementares da própria AWS, como Amazon S3 para anexos ([ADR-009](./ADR-009-armazenamento-anexos-s3-com-url-pre-assinada.md)).

### Negativas

* Aumentou a complexidade de infraestrutura e de custos de nuvem (exigindo inclusive a contratação de Thiago Fonseca para cuidar de infraestrutura em junho de 2021).
* Ao subir múltiplas instâncias da aplicação atrás do balanceador em agosto de 2021, expôs acoplamentos anteriores ao disco local (anexos e sessões em arquivo), demandando as decisões [ADR-009](./ADR-009-armazenamento-anexos-s3-com-url-pre-assinada.md) e [ADR-010](./ADR-010-sessoes-http-no-redis.md).

## Evidências

* **Commits:**
  * `69b2887` (2021-05-11 — `chore: configuração para rodar atrás do load balancer`)
  * `cad4e26` (2021-06-08 — `chore: remove script de deploy da vps`)
  * `d93c79b` (2021-06-15 — `feat(infra): scheduler em contêiner próprio`)
  * `3f8c39d` (2021-06-22 — `feat: rota de health check`)
* **Arquivos:**
  * `app/Http/Middleware/TrustProxies.php`
  * `docker-compose.yml`
  * `routes/web.php`
  * `scripts/deploy.sh` (removido em `cad4e26`)
  * `scripts/crontab` (removido em `cad4e26`)
* **Rastros:**
  * `contexto/slack/arquitetura.md` (mensagem de 2021-06-07)
  * `docs/postmortems/2022-04-12-deploy-travado.md` (seção "Contexto da infraestrutura")
  * *Needs Input:* ausência de discussão prévia sobre motivação e alternativas da escolha pela AWS.
