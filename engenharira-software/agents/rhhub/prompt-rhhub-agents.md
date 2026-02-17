## Prompt para o agente

Você está em um repositório que contém **dois projetos** que compõem a plataforma **RHhub**:

- **Frontend**
- **Backend**

Sua tarefa é **analisar os dois projetos**, explicar **como se integram**, e produzir um documento de referência chamado **`rhhub.md`** que sirva como “fonte de verdade” para engenheiros e para outros agentes de IA ao desenvolver funcionalidades ou corrigir bugs.

### Regras de execução

1. **Não assuma** nomes, fluxos ou arquitetura: tudo o que você afirmar deve ser baseado no que existe no código/configuração.
2. Sempre que possível, **aponte evidências**: arquivos e caminhos (ex.: `backend/src/...`, `frontend/package.json`, `docker-compose.yml`, `README.md`, etc.).
3. Se algo importante estiver ausente (ex.: não há README, não há diagrama, não há instruções de ambiente), registre como **lacuna** e sugira como preencher.
4. Priorize clareza e utilidade prática: este documento deve acelerar onboarding e reduzir erros de implementação.

---

## Saída obrigatória: `rhhub.md`

Gere o arquivo `rhhub.md` com **estrutura fixa** abaixo (mantenha os títulos, você pode adicionar subtópicos):

### 1) Visão geral da plataforma

- O que é o RHhub (em 5–10 linhas, objetivo do produto).
- Quais problemas resolve e quais módulos existem (se inferível pelo código).
- Principais responsabilidades do frontend vs backend.

### 2) Mapa do repositório

- Árvore resumida dos diretórios relevantes (apenas o essencial).
- Para cada projeto: onde ficam código-fonte, configs, testes, scripts, infra.

### 3) Stack e tecnologias

Para cada lado (frontend e backend):

- Linguagem, framework, libs principais.
- Ferramentas de build/test/lint.
- Padrões e convenções detectados (ex.: naming, estrutura de pastas, etc.).

### 4) Arquitetura e organização do código

- Como o backend está estruturado (camadas, módulos, bounded contexts, etc.).
- Como o frontend está estruturado (roteamento, estado, componentes, pages, etc.).
- Onde ficam as regras de negócio e como são expostas.
- Padrões relevantes (Clean Architecture, DDD, Hexagonal, etc.) **apenas se** estiverem claramente presentes.

### 5) Integração Frontend ↔ Backend

- Como o frontend chama o backend (REST, GraphQL, WebSocket, etc.).
- Contratos principais: base URLs, autenticação, headers, paginação, erros.
- Como ambientes são configurados (dev/stage/prod): onde estão as variáveis.
- Exemplos concretos (com referência a arquivos) de:
  - Uma chamada típica do frontend
  - O endpoint correspondente no backend

### 6) Execução local (developer experience)

- Pré-requisitos.
- Como rodar frontend e backend localmente.
- Como rodar testes.
- Como rodar via Docker/compose (se existir).
- Problemas comuns detectados (ports, dependências, seeds/migrations).

### 7) Observabilidade, logs e rastreabilidade

- Logging e correlação (trace/id_trilha, request id, etc. se existir).
- Monitoramento (New Relic, OpenTelemetry, etc. se existir).
- Onde ajustar níveis de log/config.

### 8) Persistência e integrações externas

- Bancos e como são acessados.
- Migrações / seeds / ORM / query builder.
- Integrações externas (AWS, ServiceNow, etc.), e onde ficam os adaptadores/config.

### 9) Segurança

- Autenticação e autorização (JWT, IAM, RBAC, etc. se existir).
- Onde ficam políticas/regras.
- Riscos evidentes (ex.: segredo no repo, configs expostas, CORS aberto).
- Boas práticas recomendadas específicas ao que você encontrou.

### 10) Como desenvolver com segurança neste código

Uma seção _prática_ para orientar mudanças:

- Onde colocar uma feature nova (frontend e backend).
- Fluxo recomendado: do request ao banco e de volta (caminho feliz).
- Onde adicionar testes e quais tipos existem.
- Checklist de PR (build, lint, testes, migrações, contratos).

### 11) “Playbook” de debugging

- Passos para investigar bugs comuns.
- Onde olhar logs.
- Como reproduzir local.
- Como validar contrato FE/BE.

### 12) Lacunas e melhorias recomendadas

- Documentação faltante.
- Dívidas técnicas evidentes.
- Melhorias que aumentam produtividade e reduzem bugs (priorize alto impacto).

---

## Critérios de qualidade (auto-checagem)

Antes de finalizar `rhhub.md`, valide:

- O documento permite que alguém rode o projeto localmente com pouca fricção.
- Explica a integração FE/BE com evidências no código.
- Tem instruções acionáveis para criar features e corrigir bugs.
- Lista lacunas e riscos reais, não genéricos.

---

### Restrições de estilo do documento

- Escreva em **português**.
- Use bullets e trechos curtos.
- Use caminhos de arquivos para apoiar afirmações.
- Evite “marketing”; seja técnico e objetivo.
