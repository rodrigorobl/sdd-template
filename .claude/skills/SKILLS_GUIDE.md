# Guia de Habilidades (IA Skills)

Este projeto possui um conjunto de "Skills" localizadas em `.claude/skills/` que ensinam a IA como manter os padrões arquiteturais do projeto.

## Como usar com o Claude/Gemini CLI

Sempre que solicitar uma nova funcionalidade, peça à IA para verificar a skill correspondente.

### Principais Skills:

1.  **`config-new-module`**: Use para criar a estrutura base de um novo módulo em `modules/`.
2.  **`module-aggregate`**: Guia para criar agregados seguindo DDD.
3.  **`backend-prisma-repository`**: Padrão de implementação de repositórios usando Prisma.
4.  **`shared-validation-rule`**: Como criar novas regras de validação no pacote `shared`.
5.  **`frontend-next-config`**: Padrões de componentes e páginas Next.js.

## Mantendo as Skills

Se você descobrir um padrão melhor durante o desenvolvimento, atualize o arquivo `SKILL.md` na pasta correspondente para que a IA aprenda a nova forma de trabalhar.
