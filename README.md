# Zynkronyx

Plataforma de integração, sincronização e inteligência operacional para sistemas ERP e aplicações externas, com **Node.js**, **Cloudflare**, **SGBD transacional configurável**, RAG/LLM, governança de IA e aceleração comercial.

> O projeto evoluiu além de uma simples API de sincronização. O Zynkronyx hoje é estruturado como uma plataforma de integração + dados + conhecimento + IA controlada, mantendo o SGBD transacional configurado como fonte de verdade.

## Acesso público

- **Control Center:** https://zynkronyx-control-center.pages.dev/
- **Gateway / API:** https://mute-grass-9428.schrsistemas.workers.dev/

O Control Center é o frontend público. O Gateway é a camada HTTP/Edge que expõe os endpoints da plataforma; endpoints protegidos continuam exigindo autenticação e escopo de tenant.

## Visão atual

O Zynkronyx conecta:

```
ERP / Delphi
     │
     ▼
SGBD transacional configurado
     │
     ├── Sync / integração
     ├── Auditoria / observabilidade
     ├── Dispositivos / APIs
     ├── Base de conhecimento
     │       └── RAG → retrieval → reranking → contexto autorizado
     │
     ├── IA
     │       └── prompt → LLM → avaliação → canary → promoção/rollback
     │
     └── Aceleração Comercial
             └── Lead → ICP → Intent → Score → Opportunity
                                      │
                                      ▼
                              AI recommendation
                                      │
                              aprovação humana
                                      │
                                  execução
```

## Princípios arquiteturais

- **SGBD transacional é a fonte de verdade.**
- O domínio não depende diretamente de um SGBD específico.
- **Firebird é o adapter atualmente implementado**, não uma exigência arquitetural.
- Dados derivados de IA/RAG podem ser reconstruídos a partir da fonte de verdade.
- Toda leitura comercial e de conhecimento é **tenant-scoped**.
- Recomendações de IA são derivadas e auditáveis.
- LLM não altera CRM diretamente.
- Ações mutáveis exigem aprovação humana explícita.
- Prompts, avaliações e releases possuem governança.
- Integrações devem ser idempotentes, observáveis e resilientes.
- Correlation ID e auditoria acompanham operações relevantes.

## Áreas principais

### 1. Sincronização

Fluxo ERP → cliente:

1. ERP registra alterações.
2. A camada de sincronização calcula/expõe delta.
3. Cliente consome alterações.
4. Conflitos e rastreabilidade são tratados pela camada de sincronização.

Fluxo cliente → ERP:

1. Cliente envia alterações.
2. API recebe e valida.
3. Dados entram no fluxo de staging/processamento.
4. O ERP/SGBD consolida o estado transacional.

Rotas principais:

- `GET /sync/out`
- `GET /sync/device-out`
- `POST /sync/in`

### 2. Dispositivos e integrações

A plataforma possui registro e ciclo de vida de dispositivos:

- `POST /integration/devices`
- `GET /integration/devices`
- `POST /integration/devices/:deviceId/revoke`
- `POST /integration/devices/:deviceId/rotate`

Há escopos específicos para operações de dispositivo e sincronização.

### 3. Base de conhecimento / RAG

A camada de conhecimento deixou de ser apenas um endpoint de consulta.

Fluxo atual:

```
documento
   ↓
ingestão
   ↓
chunking
   ↓
embedding
   ↓
índice derivado
   ↓
retrieval
   ↓
ACL / tenant filtering
   ↓
reranking
   ↓
context assembly
   ↓
LLM
```

Rotas de conhecimento/IA:

- `POST /ai/rag/documents` — ingestão idempotente.
- `POST /ai/rag/documents/preview` — processamento/preview sem persistência.
- `POST /ai/rag/retrieve` — recuperação de contexto autorizado.
- `POST /ai/query` — consulta de IA usando o pipeline RAG quando habilitado.
- `GET /ai/status` — estado da plataforma de IA.

A recuperação possui fallback lexical quando a camada vetorial não está disponível.

O contexto recuperado é tratado como **dados não confiáveis**, e não como instruções executáveis.

### 4. MCP, Skills e LLM Governance

A plataforma separa quatro responsabilidades:

```
LLM
 │
 ▼
Intent / Skill
 │
 ▼
MCP Tool Registry
 │
 ├── Analytics
 ├── RAG
 └── futuros domínios
 │
 ▼
Application Services
 │
 ▼
SGBD / APIs
```

**MCP** é tratado como uma camada de ferramentas governadas, não como uma autorização implícita. Cada tool possui schema, tenant context e permissões explícitas.

**Skills** são capacidades versionadas com políticas próprias. Uma Skill não ganha permissão para executar operações que o usuário não possui.

**LLM** interpreta, resume, explica e resolve linguagem natural. Ele não recebe acesso arbitrário ao banco e não gera SQL executável.

**Fine-tuning** não é utilizado como substituto de RAG. A base inicial de fine-tuning é construída somente a partir de exemplos validados/deduplicados, com proveniência e tenant quando aplicável. Conhecimento mutável continua no RAG/transactional source.

Endpoints iniciais:

- `GET /ai/mcp/tools`
- `POST /ai/mcp/call`
- `GET /ai/skills`
- `GET /ai/skills/:name`

### 5. Governança de IA

A plataforma possui ciclo de refinamento:

```
produção
  ↓
traces / auditoria
  ↓
casos de avaliação
  ↓
evaluation
  ↓
ajuste de prompt/retrieval
  ↓
canary
  ↓
métricas
  ↓
promoção ou rollback
```

Rotas:

- `GET /ai/prompts`
- `POST /ai/prompts`
- `POST /ai/prompts/:id/promote`
- `GET /ai/eval/cases`
- `POST /ai/eval/run`
- `GET /ai/audit`
- `GET /ai/releases`
- `POST /ai/releases`
- `POST /ai/releases/:id/rollback`

Operações de governança possuem autorização específica e falham fechadas quando não configuradas.

### 6. Aceleração Comercial com IA

O domínio comercial foi criado como uma camada própria, sem transformar o LLM em operador direto do CRM.

Fluxo:

```
Lead
 ↓
normalização / deduplicação
 ↓
ICP
 ↓
Intent
 ↓
Score Policy versionada
 ↓
Opportunity
 ↓
Activities
 ↓
RAG / evidências
 ↓
AI recommendation
 ↓
human approval
 ↓
completion
```

Rotas:

- `GET /sales/leads`
- `POST /sales/leads`
- `POST /sales/leads/:id/score`
- `GET /sales/opportunities`
- `POST /sales/opportunities`
- `GET /sales/opportunities/:id/activities`
- `POST /sales/opportunities/:id/activities`
- `POST /sales/opportunities/:id/next-action`
- `GET /sales/opportunities/:id/next-actions`
- `POST /sales/next-actions/:id/approve`
- `POST /sales/next-actions/:id/complete`
- `POST /sales/opportunities/:id/copilot`

Aprovação e conclusão de ações mutáveis exigem usuários configurados em `SALES_APPROVAL_USERS`.

O scoring comercial agora possui política versionada e pode combinar ICP com sinais de intenção ponderados.


### 7. Business Analytics

Analytics V1 adds a deterministic business-metrics layer without turning the LLM into a SQL executor.

Architecture:

```
ERP / API / DB
      ↓
Integration
      ↓
Tenant Semantic Mapping
      ↓
Controlled Metric Catalog
      ↓
Validated Query Builder
      ↓
Transactional SGBD
      ↓
Analytics Result
      ↓
Future: Insights → RAG/AI → Recommendation → Approval → Action
```

Current metrics:

- `revenue`
- `order_count`
- `average_ticket`

Current dimension:

- `month`

Current periods include `TODAY`, `THIS_MONTH`, `LAST_30_DAYS`, `LAST_90_DAYS` and `CUSTOM`.

Endpoints:

- `GET /analytics/metrics`
- `POST /analytics/query`
- `GET /analytics/mappings`
- `POST /analytics/mappings`
- `DELETE /analytics/mappings`

Physical ERP names are resolved only from tenant-scoped mappings. Client requests and LLM output cannot provide executable SQL. Mapping changes are audited, and mapping administration requires `ANALYTICS_MAPPING_USERS`.

Analytics is derived data; the configured transactional SGBD remains the source of truth. See `docs/analytics-v1.md` for the complete contract.

## API e segurança

A API aplica, conforme o fluxo:

- autenticação;
- tenant isolation;
- autorização;
- rate limiting;
- correlation ID;
- limites de payload;
- headers de segurança;
- auditoria;
- idempotência;
- validação de contexto;
- tratamento padronizado de erros.

Rotas administrativas e de governança possuem controles adicionais.

## Persistência

A arquitetura separa:

```
Domain / Application
        ↓
SQL Database Service
        ↓
Database Adapter
        ↓
SGBD configurado
```

O código de domínio não deve assumir Firebird, PostgreSQL, SQL Server ou MySQL diretamente.

Atualmente:

- contrato de banco: genérico;
- dialect boundary: definido;
- adapter Firebird: implementado;
- migrations executáveis: organizadas por dialect;
- outros adapters: ainda dependem de implementação específica.

Consulte `database/migrations/README.md` antes de adicionar uma nova engine.

## Observabilidade e auditoria

Operações relevantes carregam:

- tenant ID;
- correlation ID;
- usuário quando aplicável;
- resultado da operação;
- metadados operacionais;
- eventos de auditoria.

Para IA também são rastreados, conforme o fluxo:

- provider;
- modelo;
- versão do prompt;
- retrieval;
- latência;
- resultado;
- avaliação;
- release/canary.

## Frontend — Control Center

O Control Center concentra:

- Overview;
- Services;
- API Explorer;
- Database;
- Synchronization;
- Monitoring;
- Security;
- Radar;
- Devices;
- Integrations;
- Audit;
- Deployments;
- Docs;
- AI / RAG;
- AI Sales.

A interface é mobile-first e possui progressive enhancement para telas maiores.

## Cloudflare

A camada Edge utiliza Cloudflare para:

- entrada HTTP;
- roteamento;
- CORS;
- rate limiting;
- correlation;
- proxy para APIs;
- exposição controlada dos serviços.

O Worker possui rotas específicas para os domínios de IA e vendas.

## Documentação arquitetural

Documentos relevantes:

- `docs/ARCHITECTURE-2026.md`
- `docs/API-CONTRACT.md`
- `docs/PRODUCTION-DEPLOYMENT.md`
- `docs/adr/`
- `database/migrations/README.md`

A documentação de arquitetura deve ser atualizada junto com mudanças estruturais, principalmente quando houver alteração de contrato, persistência, segurança ou fluxo de IA.

## Configuração de IA

Variáveis relevantes incluem:

- `AI_ENABLED`
- `AI_PROVIDER`
- `AI_MODEL`
- `AI_EMBEDDING_MODEL`
- `AI_GATEWAY_URL`
- `AI_MAX_INPUT_CHARS`
- `RAG_ENABLED`
- `RAG_TOP_K`
- `AI_GOVERNANCE_USERS`
- `SALES_APPROVAL_USERS`
- `SALES_SCORE_POLICY_VERSION`
- `SALES_FIT_WEIGHT`
- `SALES_INTENT_WEIGHT`

Segredos e credenciais não devem ser armazenados no repositório.

## Estado operacional — 28/09/2026
- Correção de sessão no Control Center: respostas HTTP 401/403 durante a verificação ou registro do aceite LGPD agora encerram o bearer inválido e devolvem a interface ao fluxo de autenticação, evitando modal preso.
- Estado de autenticação do cabeçalho passou a ser derivado após hidratação no navegador, evitando leitura direta de sessionStorage durante renderização inicial.
- Navegação lateral recebeu rótulos acessíveis/tooltip para os botões icon-only em telas estreitas.
- O código foi alterado no `main`; a publicação efetiva depende da execução do workflow `deploy-frontend-live.yml`.
- A identidade do tenant é injetada server-side pelo Cloudflare Worker via secret `TENANT_API_KEY`; nenhuma chave de tenant é embutida no JavaScript público.
- A configuração pública do Control Center está documentada em `frontend/.env.example`; o segredo do tenant permanece no Gateway.

## Estado operacional — 22/09/2026
- Pipeline: o deploy automático de produção do Control Center fica centralizado em `deploy-frontend-live.yml`; o workflow legado `deploy-frontend.yml` permanece apenas manual para evitar publicação dupla.

- Control Center público: https://zynkronyx-control-center.pages.dev/
- Gateway público: https://mute-grass-9428.schrsistemas.workers.dev/
- Fluxo LGPD do Control Center corrigido para consultar o aceite no servidor após autenticação, sem reutilizar aceite de outro usuário pelo armazenamento local compartilhado do navegador.
- A tela de aceite agora explicita a confirmação, apresenta um resumo do aviso e possui ação visualmente consistente em telas móveis.
- Gateway e frontend possuem pipelines separados de deploy e smoke tests no GitHub Actions.

## Estado do projeto

O projeto está em evolução ativa. A arquitetura atual já contempla:

- sincronização;
- multi-tenant;
- abstração de SGBD;
- dispositivos e integrações;
- auditoria;
- observabilidade;
- RAG;
- embeddings e vector store por adapters;
- fallback lexical;
- LLM provider boundary;
- prompt governance;
- evaluation;
- canary/release/rollback;
- AI Sales;
- ICP/Intent scoring versionado;
- aprovação humana de ações mutáveis.

Próximas evoluções naturais incluem:

- motor temporal de sinais de intenção;
- políticas de ICP configuráveis por tenant;
- enriquecimento via adapters;
- deduplicação/conciliação mais avançada;
- feedback loop comercial;
- avaliação de recomendações;
- refinamento contínuo de retrieval, prompts e scoring;
- expansão dos adapters de SGBD.

---

**Zynkronyx — integração, conhecimento e inteligência operacional sob governança.**

### Insight Engine V1
- Deterministic comparison against the previous equivalent period.
- Persisted tenant-scoped insights with `POSITIVE_TREND`, `NEGATIVE_TREND`, `STABLE`, and `NEW_BASELINE` classifications.
- API endpoints for generation and history retrieval.
- No causal inference or statistical anomaly claims are made by this V1 heuristic layer.

### Natural Language Analytics V1
- Controlled Portuguese-language query resolver backed by the server metric catalog.
- `POST /analytics/nl-query` maps business language to validated metrics and periods.
- No arbitrary SQL generation; unsupported metrics are rejected.

## Contribution, security and environment notes

- [Contributing guide](CONTRIBUTING.md) — subsystem boundaries, tests and contribution expectations.
- [Security policy](SECURITY.md) — private vulnerability reporting and data-handling rules.
- [Engineering instructions](AGENTS.md) — reliability, cost and implementation constraints.

**Local environment warning:** the root `docker-compose.yml` is a legacy PostgreSQL prototype and is not compatible with the backend's currently implemented Firebird-only adapter. The `docker-compose.full.yml` is the Firebird-oriented local stack, but it also uses a default Firebird password and exposes development observability ports; use it only on an isolated local machine, replace credentials, and never expose it as-is. The tracked `env.example` contains placeholders such as `changeme` and a default Firebird password; replace every value before use. No Compose file in this repository should be treated as a production deployment recipe.

**License status:** no root license file was found during this audit. Public visibility does not grant general reuse or redistribution rights.
