# RHhub — AI Context & Operational Guide

> Este documento descreve **invariantes, estruturas reais e regras de trabalho** da plataforma RHhub.
> Ele é destinado a **agentes de IA** que irão analisar, planejar ou especificar mudanças no código.

---

## 1. O que é o RHhub (definição curta)

RHhub é uma plataforma corporativa de RH composta por:

- **Frontend Web (`rhhub-web`)** — Vue 3 + TypeScript
- **Backend (`rhhub-toth`)** — Spring Boot 3 / Java 17, monolito modular

A separação FE/BE é **estrutural e obrigatória**.
Mudanças devem respeitar contratos explícitos.

---

## 2. Projetos e responsabilidades (invariantes)

### Frontend — `rhhub-web`

Responsável por:

- UI, navegação e experiência do usuário
- Estado de tela e sessão
- Consumo das APIs do backend
- Validações de UX (não regras de negócio)

**Nunca** contém regras centrais de negócio.

### Backend — `rhhub-toth`

Responsável por:

- Regras de negócio
- Autorização e segurança
- Persistência e integridade dos dados
- Integrações externas
- Observabilidade

**Sempre** é a fonte de verdade.

---

## 3. Organização real do backend (âncora)

Padrão estrutural **obrigatório**:

- `bff/**`
  Controllers HTTP (Backend for Frontend)

- `core/usecase/**`
  Regras de negócio e fluxos

- `core/model/**`
  Entidades e Value Objects

- `core/repository/**`
  Contratos de persistência

- `jooq/**`
  Implementações SQL

- `flyway/**`
  Migrações de banco

**Regra:**
Controllers **não** contêm regra de negócio.
Repositórios **não** contêm lógica de decisão.

---

## 4. Organização real do frontend (âncora)

Estrutura típica:

- `views/maat/**` — módulo MAAT (cliente)
- `views/horus/**` — módulo HORUS (admin)
- `services/**` — chamadas HTTP (via `BaseService`)
- `router/**` — rotas e guards
- `store/` / `state/` — estado
- `composables/**` — lógica reutilizável

Chamadas HTTP **sempre** passam por services.

---

## 5. Integração FE ↔ BE (regras fixas)

- Estilo: REST / JSON
- Autenticação: token em `Authorization`
- Headers relevantes:
  - `Authorization`
  - `X-UDI` (quando aplicável)

**Contrato é soberano**.
Frontend se adapta ao backend, não o contrário.

Mudanças de contrato exigem:

- versão
- coordenação
- validação explícita

---

## 6. Módulos funcionais (domínio)

- **MAAT**
  Fluxos voltados ao cliente final (benefícios, pedidos, consultas)

- **HORUS**
  Fluxos administrativos e operacionais

Toda feature pertence **explicitamente** a um módulo.

---

## 7. Persistência e dados (regras)

- Acesso a dados via `repository`
- Queries complexas via jOOQ
- Alterações estruturais exigem Flyway
- Nenhum segredo hardcoded
- Dados sensíveis exigem cuidado em logs

---

## 8. Segurança e autorização

- Autenticação centralizada no backend
- Autorização por perfil/contexto
- Frontend **não decide acesso**, apenas reflete

Mudanças com impacto em acesso **sempre** exigem revisão explícita.

---

## 9. Como evoluir o sistema (meta-regra)

Qualquer mudança deve responder claramente:

1. Qual caso de uso é afetado?
2. Qual módulo (maat/horus)?
3. O contrato muda?
4. Há impacto em dados?
5. Há impacto em segurança?
6. O que precisa ser validado após deploy?

Se alguma resposta estiver indefinida → **não avance**.

---

## 10. Glossário essencial (âncoras semânticas)

- **BFF** — camada HTTP que expõe casos de uso ao frontend
- **Caso de uso** — fluxo de negócio completo
- **MAAT** — módulo cliente
- **HORUS** — módulo administrativo
- **Ocorrência** — evento relevante de negócio
- **Chamado** — solicitação registrada
- **Benefício** — item/serviço gerenciado
- **Contrato** — acordo FE/BE (endpoint + payload)

---

## 11. Relação com outros documentos

- `AGENTS.md` → **mapa estrutural do repositório**
- `rhhub.md` (este arquivo) → **invariantes e regras do sistema**
- Documento de implementação → **plano executável de mudança**

Esses três documentos se complementam.
Nenhum deles substitui os outros.

---

## 12. Princípio final

> Se algo não está claro neste documento ou no `AGENTS.md`,
> **o agente deve perguntar antes de planejar ou implementar**.

Confiar em suposição é considerado erro.
