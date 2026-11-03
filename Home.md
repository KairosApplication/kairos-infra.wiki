# Kairos Infra

Deploy centralizado das APIs Kairos na AWS. O ponto de entrada é **Actions → Deploy APIs to EKS → Run workflow → main**.

O mesmo workflow instala ou atualiza os recursos gerenciados e as aplicações. Não é necessário executar os workflows internos separadamente. Esta wiki descreve o código da `main`; não comprova que uma execução de produção terminou com sucesso.

## O que é publicado

| Serviço | Código de origem | Acesso | Dados |
| --- | --- | --- | --- |
| `mobile-api` — API principal | [kairos-springboot](https://github.com/KairosApplication/kairos-springboot) | URL HTTPS própria do CloudFront | PostgreSQL externo e Redis gerenciado |
| `agent-api` — API consumida pelo agente de IA | [kairos-api-ia](https://github.com/KairosApplication/kairos-api-ia) | Outra URL HTTPS CloudFront; Bearer em `/api/v1/**` | MongoDB externo |
| `redis-api` — API interna de dados/cache | [kairos-data/redis](https://github.com/KairosApplication/kairos-data/tree/main/redis) | Somente dentro do EKS, com chave interna | Redis gerenciado |

**`mobile-api` é o backend do aplicativo. Este repositório não publica o aplicativo Android/iOS, APK, lojas ou frontend web.** Não existe descoberta automática de todos os repos da organização: somente os serviços habilitados no [services.json](https://github.com/KairosApplication/kairos-infra/blob/main/services.json) entram no fluxo.

## Como executar

1. Conferir a [configuração inicial](Bot-Doc-646f63732f66756c6c2d6465706c6f792e6d64): Variables, Secrets, ambientes, App do runner e acesso OIDC à AWS.
2. Abrir [Deploy APIs to EKS](https://github.com/KairosApplication/kairos-infra/actions/workflows/deploy-apis.yml).
3. Clicar em **Run workflow**, selecionar **main** e executar.
4. Acompanhar os jobs, liberar aprovações de ambiente quando solicitadas e conferir o resumo final.
5. As URLs HTTPS de `mobile-api` e `agent-api` aparecem no resumo da etapa **edge**. Validar também login/sessões e chamadas reais dos clientes.

No modo escolhido, `entrypoint: cloudfront`, a AWS fornece domínio `*.cloudfront.net` e certificado. Não precisa comprar domínio, configurar DNS ou solicitar ACM manualmente.

## Etapas do fluxo completo

1. Validação de configuração sem alterar a AWS.
2. Validação do repositório, Terraform/Helm/scripts/API Redis e secret scan em paralelo.
3. Bootstrap do bucket de estado e roles AWS.
4. Plano Terraform salvo, verificado e aplicado: VPC, EKS Auto Mode, ECR, IAM, Redis gerenciado e máquina privada do runner.
5. Sincronização de segredos e registro automático do runner via GitHub App e SSM.
6. Plataforma Kubernetes: namespaces, RBAC, IngressClass e CSI/Pod Identity.
7. Resolução da `main` de cada API, testes/build de imagens ausentes, publicação ECR e releases Helm por digest.
8. Verificação privada da API Redis, autenticação e conexão Redis.
9. Criação/atualização das origens VPC e distribuições CloudFront, seguida de `/health` público por HTTPS para as duas APIs.
10. Resumo das etapas; falhas ou etapas obrigatórias puladas impedem conclusão com sucesso.

## Arquitetura

```mermaid
flowchart LR
  Mobile[Mobile e web] --> CF1[CloudFront HTTPS principal]
  Agent[Agente externo] --> CF2[CloudFront HTTPS IA]
  CF1 --> ALB1[ALB privado principal]
  CF2 --> ALB2[ALB privado IA]
  ALB1 --> Main[mobile-api no EKS]
  ALB2 --> IA[agent-api no EKS]
  Main --> PG[(PostgreSQL externo)]
  Main --> Data[redis-api privada no EKS]
  Main --> Redis[(Redis gerenciado TLS)]
  Data --> Redis
  IA --> Mongo[(MongoDB externo)]
```

CloudFront usa cache desabilitado e encaminha autenticação, cookies, query strings e métodos HTTP. O cliente acessa HTTPS; CloudFront chega ao ALB por conexão privada VPC. PostgreSQL e MongoDB devem existir e estar acessíveis a partir da AWS; o fluxo não cria nem migra esses bancos.

## Qual workflow usar

| Workflow | Uso |
| --- | --- |
| **Deploy APIs to EKS** (`deploy-apis.yml`) | Recomendado: valida e executa o fluxo completo na main. |
| Complete EKS deployment (`full-deploy.yml`) | Implementação reutilizada pelo orquestrador; também possui disparo manual. |
| Plan and provision AWS infrastructure (`provision.yml`) | Operação avançada de infraestrutura; execução avulsa depende de flags e roles configuradas. |
| Deploy connected services (`reconcile.yml`) | Operação avançada de releases; pode consultar a main das APIs nos minutos 7 e 37, se habilitada. Não cria a distribuição CloudFront. |
| Reusable release (`reusable-release.yml`) | Workflow interno chamado pelo reconcile para cada serviço. |
| Repository validation, Validate infrastructure e Secret scan | Verificações de código/configuração; não comprovam deploy real. |

O caminho completo não exige ativar `KAIROS_INFRA_ENABLED`, `KAIROS_PLATFORM_ENABLED` ou `KAIROS_RECONCILE_ENABLED`. As flags controlam as operações avulsas. Push em uma API não dispara diretamente o deploy do infra. Apenas abrir/mergear uma PR não executa o orquestrador manual; workflows avançados podem atuar se suas flags estiverem habilitadas.

## Atualizações e disponibilidade

Terraform atualiza recursos sob seu estado; recursos criados fora dele exigem importação. Não adota qualquer aplicação da conta por nome. Planos com exclusão/substituição destrutiva são bloqueados. O estado CloudFront é separado em `production/cloudfront.tfstate` no mesmo bucket.

Helm usa `upgrade --install --atomic --wait`, readiness e rolling update com `maxUnavailable=0`/`maxSurge=1`. Isso reduz interrupções, mas depende de capacidade e dependências saudáveis. A API principal e a API de IA têm uma réplica; a API Redis tem duas. Não há garantia de indisponibilidade zero. Rollback de uma release não reverte banco, infraestrutura ou outra API.

O código Java principal usa o perfil `postgres-tests`; a API de IA executa Maven sem esse perfil. A IA gerencia dados para o agente, não executa inferência. Escritas MongoDB permanecem desabilitadas nos values atuais.

## Guias

- [Executar e repetir o deploy](Bot-Doc-646f63732f6465706c6f792d617069732e6d64)
- [Variables, Secrets, OIDC e runner](Bot-Doc-646f63732f66756c6c2d6465706c6f792e6d64)
- [API de IA: MongoDB e Bearer](Bot-Doc-646f63732f6167656e742d6170692e6d64)
- [Operação e diagnóstico](Bot-Doc-646f63732f6f7065726174696f6e732e6d64)
- [Workflows avançados](Bot-Doc-646f63732f6175746f6d6174696f6e2e6d64)
- [Instalação](Bot-Doc-646f63732f73657475702e6d64)

O provisionamento real cria recursos cobrados na AWS, incluindo EKS, EC2, NAT, Redis, ALB, CloudFront, armazenamento e segredos. Consulte os planos e resultados de cada execução; documentação não é evidência de infraestrutura ativa.

Revisão documental: main [c3f3451](https://github.com/KairosApplication/kairos-infra/commit/c3f34516126efe60e103d41d5d7274abbc6e3e05), em 02/11/2026.

<!-- docs-bot:start -->
## Documentação sincronizada

Origem: `KairosApplication/kairos-infra` — branch `main`. Apenas conteúdo já integrado.

- [Kairos Infra](Bot-README)
- [API de dados para o agente de IA](Bot-Doc-646f63732f6167656e742d6170692e6d64)
- [Automacao AWS e deploy das APIs](Bot-Doc-646f63732f6175746f6d6174696f6e2e6d64)
- [Publicar ou atualizar as APIs no EKS](Bot-Doc-646f63732f6465706c6f792d617069732e6d64)
- [Revisão do fluxo de deploy — 02/11/2026](Bot-Doc-646f63732f6465706c6f796d656e742d7265766965772e6d64)
- [Fluxo completo com um unico botao](Bot-Doc-646f63732f66756c6c2d6465706c6f792e6d64)
- [Operacao](Bot-Doc-646f63732f6f7065726174696f6e732e6d64)
- [Instalacao](Bot-Doc-646f63732f73657475702e6d64)
<!-- docs-bot:end -->
