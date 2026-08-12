# Skills

Coleção de skills para uso com agentes de IA (Copilot CLI, Claude Code, Gemini CLI). Cada skill define convenções, padrões e guias de implementação para contextos específicos de desenvolvimento.

---

## O que são Skills?

Skills são arquivos `SKILL.md` que ensinam ao agente como agir em determinado contexto — arquitetura, stack, padrões de código, ferramentas e fluxos de trabalho. Quando uma skill é ativada, o agente a segue como um guia técnico preciso.

---

## Skills disponíveis

### [`mvvm-archtecture`](./mvvm-archtecture/SKILL.md)

Arquitetura MVVM adaptada para projetos web com React. Define a separação de responsabilidades em:

- **`model.ts`** — interfaces e tipagens
- **`view.model.ts`** — hook com toda a lógica da tela (ViewModel)
- **`view.tsx`** — componente visual puro (sem lógica)

**Stack padrão:** React + Vite · TanStack Router · Zustand · TanStack Query · Zod · react-hook-form · Tailwind · shadcn/ui · Vitest

**Quando usar:** ao criar projetos web, telas, componentes ou features seguindo o padrão da equipe WithGu.

---

### [`simple-api`](./simple-api/SKILL.md)

Template base para criar APIs RESTful do zero com autenticação, ORM e documentação automática.

**Stack:** Fastify v5 · Better Auth v1.6 · Prisma + PostgreSQL · Zod · @scalar/fastify-api-reference · TypeScript

**O que inclui:**
- Estrutura de pastas pronta
- Configuração de variáveis de ambiente com `@t3-oss/env-nextjs`
- Schema Prisma com modelos do Better Auth (User, Session, Account, Organization…)
- Handler global de erros e middleware de autenticação
- Exemplo de rota protegida

**Quando usar:** ao iniciar uma nova API com autenticação e banco de dados.

---

### [`withgu-debug`](./withgu-debug/SKILL.md)

Integração do `@withgus/debug` — um Debug Drawer flutuante que permite interceptar e trocar cenários de mock para qualquer endpoint HTTP durante o desenvolvimento, usando MSW (Mock Service Worker).

**Funcionalidades:**
- FAB flutuante com indicador de status por cor (ok / warn / error)
- Troca de cenários por endpoint (success, error, loading, not_found…)
- Presets globais (all success / all loading / all error)
- Integração com Zustand e Vaul

**Quando usar:** ao adicionar painel de debug/mock a um projeto frontend em desenvolvimento.

---

## Estrutura do repositório

```
skills/
├── mvvm-archtecture/
│   └── SKILL.md
├── simple-api/
│   └── SKILL.md
└── withgu-debug/
    └── SKILL.md
```

---

## Como usar uma skill

**Copilot CLI**

```bash
# A skill é carregada automaticamente via plugin quando relevante ao contexto
gh copilot suggest "crie uma nova tela de listagem de usuários"
```

**Claude Code / Gemini CLI**

Mencione a skill ou descreva o contexto — o agente identifica e ativa a skill correspondente automaticamente.

---

## Como contribuir com uma nova skill

1. Crie uma pasta com o nome da skill: `skills/minha-skill/`
2. Adicione o arquivo `SKILL.md` com:
   - Frontmatter com `name` e `description`
   - Stack e convenções
   - Exemplos de código
   - Checklist de implementação
3. Atualize este `README.md` com a descrição da nova skill
