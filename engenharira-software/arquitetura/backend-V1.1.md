# Arquitetura Padrão — Plataforma de Gestão Empresarial

**Versão 1.1**

## 1. Propósito

Define a arquitetura e stack obrigatórias para todos os novos projetos, garantindo:

- Evolução sem reescrita
- Time pequeno
- Desenvolvimento AI-friendly (baixo implícito, contratos formais, padrões repetíveis)
- Consistência entre projetos

Este documento é padrão obrigatório.

---

## 2. Princípios Fundamentais

### 2.1 Monólito modular com contratos + eventos + modelo de leitura

O sistema é um monólito modular com:

- contratos internos formais e versionados (commands/queries/events)
- publicação de eventos de domínio
- modelo de leitura separado para relatórios (projeções)

Microserviços não são permitidos no início.

### 2.2 Fronteiras reais (não só “pastas”)

- Um módulo não acessa dados de outro módulo diretamente
- Escrita ≠ leitura
- Domínio ≠ infra
- Contratos ≠ implementação

### 2.3 PostgreSQL é fonte de verdade transacional

PostgreSQL é o OLTP oficial.

### 2.4 Contratos são artefatos versionados

- JSON Schema para commands, queries e eventos
- OpenAPI 3.1 para API externa (se existir)
- Nada existe sem schema e versão

---

## 3. Stack Tecnológica Oficial

### 3.1 Linguagem e plataforma

- **Java 21**
- **Lombok** sempre que possível (para reduzir ruído e aumentar previsibilidade)
- **Records** para DTOs e Value Objects (VOs) sempre que cabível
- **UUIDv7** como padrão de identificadores

### 3.2 Build e organização (obrigatório)

- **Maven** (multi-módulo)
- A separação de camadas é garantida por **módulos Maven**, não por convenções informais.

### 3.3 Framework base

- **Spring Boot 3.x**
- Spring Web (quando houver API)
- Spring Security
- Spring Validation

### 3.4 Persistência

- **jOOQ** + **codegen**
- **Código gerado pelo jOOQ é versionado no repositório**
- Não é permitido depender de banco “rodando” durante o build padrão

### 3.5 Migrações

- **Flyway**
- Estratégia expand/contract

### 3.6 Testes

- JUnit 5
- Testcontainers (para testes de integração e migrações)

### 3.7 Observabilidade

- Logs estruturados (JSON)
- Correlation ID obrigatório
- Micrometer (pronto para Prometheus)
- OpenTelemetry preparado desde o início

---

## 4. Organização Maven (a regra que impede o “espaguete”)

### 4.1 Estrutura raiz (exemplo)

```
root
  pom.xml
  contracts/
  modules/
    sales/
      pom.xml
      sales-domain/
      sales-application/
      sales-infra/
      sales-api/
    inventory/
    masterdata/
    iam/
    org/
    reporting/
  platform/
    platform-common/
    platform-testkit/
    platform-architecture-rules/
  db/
    migrations/
  generated/
    jooq/
```

> Nota: `generated/jooq` pode ser por módulo (recomendado) para isolar schema e reduzir blast radius.

### 4.2 Separação de camadas por módulos Maven

Cada módulo de negócio (ex.: `sales`) é um agregador Maven que contém **submódulos**:

- `*-domain` (domínio puro)
- `*-application` (casos de uso)
- `*-infra` (persistência, integrações técnicas, outbox)
- `*-api` (controllers/adapters)

**Dependências permitidas (DAG obrigatório):**

- `domain` não depende de nada (exceto libs utilitárias puras)
- `application` → depende de `domain`
- `infra` → depende de `application` e `domain`
- `api` → depende de `application` (e `domain` se estritamente necessário para tipos)

**Proibido:**

- `domain` depender de `application/infra/api`
- `application` depender de `infra/api`
- qualquer camada depender do `api`
- acesso cross-module (ex.: `sales-*` importando classes internas de `inventory-*`) sem contrato

### 4.3 Enforcers obrigatórios

O build deve impor regras com:

- **Maven Enforcer Plugin** (convergência de dependências, versões, banir libs)
- **ArchUnit** (ou equivalente) em `platform-architecture-rules` para:
  - proibir imports entre camadas indevidas
  - proibir acesso a pacotes “internos” de outro módulo
  - exigir que repos/queries estejam em `infra`
  - exigir que controllers estejam em `api`

Sem isso, “camadas por Maven” vira placebo.

---

## 5. Padrões de Domínio (Java + Lombok + records)

### 5.1 Value Objects (VOs)

- VOs devem ser **records** quando representarem valor imutável.
- Validações e invariantes devem estar no construtor canônico/factory.

Ex.: `record Email(String value)` com validação.

**Quando não usar record:** quando precisar de herança/estado mutável (evitar).

### 5.2 DTOs

- DTOs são **records** (imutáveis).
- Para payloads complexos, usar builder:
  - `@Builder` do Lombok em **classe** (não em record) quando necessário.

> Observação: Lombok `@Builder` em record existe em cenários específicos, mas costuma trazer fricção. Regra prática:

- **DTO simples:** record puro.
- **DTO com muitos campos opcionais:** classe imutável com `@Value @Builder`.

### 5.3 Entidades e agregados

- Entidades não são records (possuem identidade e ciclo de vida).
- Estados são enums explícitos.
- Transições são métodos nomeados (sem “update genérico”).

---

## 6. Identificadores (UUIDv7)

- Todos os IDs são **UUIDv7**
- IDs são gerados na aplicação (não no banco)
- IDs entram em eventos, auditoria e correlação

Motivo: ordenação temporal aproximada + unicidade global + boa indexação comparada a UUIDv4.

---

## 7. Persistência (jOOQ com codegen versionado)

### 7.1 Regra central

**Toda referência a tabela/coluna deve usar exclusivamente as classes geradas pelo jOOQ.**
Proibido:

- strings com nome de tabela/coluna em SQL
- DSL com campos “na mão” quando existe classe gerada

### 7.2 Código gerado versionado (build sem banco)

- O diretório de código gerado (`generated/jooq/...`) é comitado.
- O build padrão usa apenas o código gerado versionado.

### 7.3 Regeneração controlada (evitar drift)

Como o schema evolui via Flyway, a regeneração do jOOQ deve ocorrer em um fluxo explícito:

- Um comando/goal Maven dedicado (ex.: `-Pcodegen`)
- Ambiente controlado (ex.: Testcontainers ou DB de CI) **apenas nesse perfil**
- PR deve incluir:
  - migração Flyway
  - atualização do jOOQ gerado correspondente
  - testes de migração/integração

### 7.4 Gate obrigatório de consistência

CI deve validar que:

- Migrações aplicam em banco limpo (Testcontainers)
- Projeto compila usando o jOOQ versionado
- (Opcional, recomendado) Job separado roda codegen e falha se houver diff não commitado

Isso impede “migração mudou mas jOOQ não”.

---

## 8. Contratos Internos (JSON Schema) + OpenAPI 3.1

### 8.1 Tipos de contrato (obrigatórios)

- Commands: escrita
- Queries: leitura
- Events: fatos do domínio

Cada contrato:

- possui versão (`v1`, `v2`, …)
- possui exemplos (fixtures) usados em testes

### 8.2 OpenAPI

- API externa (se existir) é derivada de contracts e documentada via OpenAPI 3.1
- Clients no frontend devem ser gerados a partir do OpenAPI

---

## 9. Eventos e Outbox

### 9.1 Eventos são “fatos passados”

- Publicar evento após alteração validada
- Evento não é RPC
- Evento é versionado

### 9.2 Outbox obrigatório desde o início

Mesmo no monólito:

- persiste evento em outbox no mesmo commit da transação
- dispatcher publica (in-process inicialmente)

---

## 10. Modelo de Leitura (Reporting)

- `reporting` é módulo próprio com:
  - projeções denormalizadas
  - materialized views quando fizer sentido
  - rebuild/replay idempotente

Regras:

- Reporting nunca usa entidades de domínio do OLTP
- Reporting consome eventos ou consultas internas formais

---

## 11. Auditoria

Dois níveis:

1. **Audit técnico**

- actor, requestId/correlationId, módulo, ação, outcome, latência
- sanitização obrigatória (sem JWT/segredos/payload sensível)

2. **Audit de negócio** (append-only)

- entidade, evento, antes/depois (campos relevantes), motivo, actor, timestamp

Proibido:

- deletar/alterar audit log

---

## 12. Segurança e Permissões

- Spring Security + JWT
- Policy engine por módulo (funções `canX(...)` testáveis)
- Proibido espalhar autorização em `if` por controllers

Testes de policy são gates de CI.

---

## 13. Migrações (Flyway)

- Expand/contract como regra
- Migrações testadas via Testcontainers no CI
- Proibido breaking change direto em schema usado por outros módulos sem plano de compatibilidade

---

## 14. Workflow humano + agentes (PRs seguros)

### Sequência padrão de mudança (golden path)

1. Atualiza JSON Schema + exemplos
2. Implementa domínio + testes unitários
3. Migração Flyway
4. Atualiza jOOQ gerado (no mesmo PR)
5. Atualiza projeções (se aplicável)
6. Observabilidade + auditoria
7. Testes integração + gates

### Gates obrigatórios

- format/lint
- typecheck/compilação
- unit tests
- contract tests
- migration tests (DB clean + upgrade)
- integration tests
- dependency/security scan
- architecture rules (ArchUnit)

---

## 15. Anti-patterns proibidos (reforçados por regras)

- CRUD genérico
- “Service” com regras espalhadas sem casos de uso
- Cross-schema JOIN
- SQL com strings de nomes de colunas/tabelas
- Eventos usados como comando
- Drift entre migração e jOOQ gerado

---

## 16. Critérios de saída / extração futura

Quando um módulo precisar virar serviço:

- contratos e eventos já existem
- outbox já existe
- schema isolado já existe
- extração é substituição de transporte, não reescrita de lógica

---

# Apêndice A — Padrões obrigatórios de nomenclatura

- Módulos: `sales`, `inventory`, `masterdata`, etc.
- Submódulos Maven: `{module}-{layer}`
- Schemas PostgreSQL: `{module}`
- IDs: `{Entity}Id` (VO/record), baseado em UUIDv7
- Eventos: `{Module}.{EventName}.v{n}`

---

# Apêndice B — Decisões (ADR-0001)

- Arquitetura: monólito modular com contracts/events/reporting
- Build: Maven multi-módulo impondo camadas
- Persistência: jOOQ com codegen versionado
- IDs: UUIDv7
- DTO/VO: records; builder apenas quando necessário (Lombok)

---

## Observação dura (mas necessária)

Os dois pontos que mais quebram esse padrão na prática são:

1. **“só um joinzinho cross-schema”** (vira vício e destrói modularidade)
2. **migração sem atualizar jOOQ versionado** (vira drift silencioso)

Por isso, ambos precisam de **gates automáticos** e revisão humana obrigatória.
