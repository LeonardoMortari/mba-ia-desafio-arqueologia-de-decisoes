# ADR-009: Armazenamento de anexos no Amazon S3 com URLs pré-assinadas

- **Status:** Accepted
- **Date:** 2021-08-10
- **Depends on:** [ADR-008](./ADR-008-migracao-infraestrutura-vps-para-aws.md)
- **Relates to:** [ADR-010](./ADR-010-sessoes-http-no-redis.md)

## Contexto

Desde junho de 2019, exames e documentos anexados aos agendamentos eram gravados no disco local do servidor (`storage/app/anexos`). Em 09/08/2021, após a migração para a AWS ([ADR-008](./ADR-008-migracao-infraestrutura-vps-para-aws.md)), Thiago Fonseca subiu uma segunda instância da aplicação atrás do balanceador de carga. Na manhã de 10/08/2021, a Clínica Movimento reportou que anexos enviados pela recepção retornavam erro 404 intermitente ("uma vez sim, uma vez não"), porque o upload caía em uma instância e o download na outra. A segunda instância precisou ser removida temporariamente até que o armazenamento fosse externalizado.

## Opções Consideradas

* **Amazon S3 privado com URLs pré-assinadas (`temporaryUrl`):** bucket S3 com bloqueio de acesso público e criptografia habilitada, acesso restrito via IAM role (`put`/`get`) e entrega ao navegador por URL temporária expirável (10 minutos em `ArmazenamentoAnexos`).
* **Needs Input:** As fontes não registram outras alternativas avaliadas para compartilhamento de arquivos entre instâncias (como Amazon EFS/NFS compartilhado ou proxy de download autenticado diretamente pela aplicação).

## Decisão

Migrar o armazenamento de anexos do disco local para **Amazon S3** (via `league/flysystem-aws-s3-v3`, disco `s3` em `config/filesystems.php`), encapsulado em `App\Anexos\ArmazenamentoAnexos`:

* o bucket permanece privado, com criptografia e permissão restrita à role da aplicação;
* o download em `GET /anexos/{id}` valida autenticação e escopo da clínica antes de redirecionar para uma **URL pré-assinada (`temporaryUrl`) com validade de 10 minutos**;
* os cerca de 41 mil arquivos existentes em disco local foram migrados por comando dedicado (`anexos:migrar-para-s3`, posteriormente removido após conclusão) e apagados do servidor após conferência.

## Consequências

### Positivas

* Desacoplou o armazenamento de arquivos do disco local das instâncias, viabilizando o retorno seguro de múltiplas instâncias atrás do balanceador de carga em 18/08/2021.
* Evitou exposição pública de documentos e exames de saúde, garantindo acesso apenas por URLs temporárias geradas após validação de sessão e clínica.
* Retirou o tráfego de download de arquivos binários do PHP-FPM, transferindo-o diretamente para o S3.

### Negativas

* Adicionou dependência de serviço externo de object storage (S3 em produção e emulador compatível com S3 no `docker-compose.yml` em desenvolvimento).
* Exigiu migração única de ~41 mil arquivos existentes e manutenção da separação entre endpoint interno e endpoint público (`AWS_PUBLIC_ENDPOINT`) no ambiente de desenvolvimento.

## Evidências

* **Commits:**
  * `72295a3` (2021-08-10 — `feat: disco s3 e serviço s3 local no compose`)
  * `1eec607` (2021-08-11 — `feat: anexos no s3 com url temporária`)
  * `220dd2e` (2021-08-12 — `chore: comando para migrar anexos locais para o s3`)
  * `6ac7756` (2021-08-24 — `fix: content-type dos anexos`)
  * `d7a7363` (2022-08-09 — `chore: remove comandos de migração já executados`)
* **Arquivos:**
  * `app/Anexos/ArmazenamentoAnexos.php`
  * `app/Http/Controllers/AnexoController.php`
  * `config/filesystems.php`
  * `docker-compose.yml`
  * `composer.json`
* **Rastros:**
  * `contexto/slack/arquitetura.md` (mensagens de 2021-08-10 a 2021-08-19)
  * `docs/ARQUITETURA.md` (seção "Anexos", registrando o modelo anterior em disco local)
