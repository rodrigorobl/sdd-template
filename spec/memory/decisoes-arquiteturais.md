# Decisões Arquiteturais (ADR)

Este documento registra as decisões técnicas fundamentais que guiam este projeto e seus derivados.

## 1. Monorepo com Turborepo
**Contexto:** Projetos modernos exigem compartilhamento de código entre frontend, backend e módulos.
**Decisão:** Utilizamos Turborepo para gerenciar o monorepo devido à sua velocidade de cache e facilidade de orquestração de tarefas.

## 2. Spec-Driven Development (SDD)
**Contexto:** Projetos complexos perdem o rastro de "por que isso foi feito".
**Decisão:** Toda mudança significativa deve ser precedida por uma "spec" em `spec/changes/`. Isso garante rastreabilidade e facilita a colaboração com IAs.

## 3. Arquitetura Modular (Clean Architecture Lite)
**Contexto:** Acoplamento forte com frameworks (Nest/Next) dificulta testes e evolução.
**Decisão:** A lógica de negócio reside em `modules/`, usando TypeScript puro. Os `apps/` são apenas entregadores (delivery mechanism) que consomem esses módulos.

## 4. Banco de Dados e ORM (Prisma + PostgreSQL)
**Contexto:** Necessidade de tipagem forte e migrações seguras.
**Decisão:** Prisma foi escolhido pela excelente integração com TypeScript e produtividade. PostgreSQL é o padrão para persistência relacional.

## 5. Validação Única (Shared Rules)
**Contexto:** Duplicar lógica de validação no front e back causa bugs.
**Decisão:** Criamos um motor de regras em `packages/shared` que é usado tanto no backend quanto no frontend para garantir consistência total dos dados.
