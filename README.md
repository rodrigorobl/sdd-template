# SDD Monorepo Template

Este é o template base para novos projetos seguindo a arquitetura **SDD (Spec-Driven Development)**. Ele fornece uma estrutura de monorepo robusta, modular e pronta para escala.

## 🚀 Como Iniciar

1.  **Instale as dependências:**
    ```bash
    npm install
    ```

2.  **Configure as variáveis de ambiente:**
    Copie o arquivo `.env.example` para `.env` em `apps/backend` e `apps/frontend`.

3.  **Suba a infraestrutura (Docker):**
    ```bash
    docker-compose up -d
    ```

4.  **Rode as migrações do banco:**
    ```bash
    cd apps/backend
    npx prisma migrate dev
    ```

5.  **Inicie o ambiente de desenvolvimento:**
    ```bash
    npm run dev
    ```

## 🏗️ Estrutura do Projeto

-   `apps/`: Aplicações principais (Next.js frontend, NestJS backend).
-   `modules/`: Lógica de domínio pura, independente de framework.
-   `packages/`: Pacotes compartilhados (UI, configurações, utilitários, shared-logic).
-   `spec/`: Memória do projeto, documentação arquitetural e especificações de mudança.
-   `.claude/skills/`: Habilidades customizadas para desenvolvimento assistido por IA.

## 🛠️ Tecnologias

-   **Turborepo**: Orquestração de monorepo.
-   **NestJS**: Framework backend.
-   **Next.js**: Framework frontend.
-   **Prisma**: ORM para PostgreSQL.
-   **Zod/Rules**: Validação de dados compartilhada.

## 📖 Documentação Importante

-   [Arquitetura e Decisões](./spec/memory/decisoes-arquiteturais.md)
-   [Contexto Técnico](./spec/memory/contexto-tecnico.md)
-   [Guia de Habilidades IA](./.claude/skills/SKILLS_GUIDE.md)
