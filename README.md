# Budget Buddy 💰

API de controle de despesas pessoais em NestJS + Prisma: usuários, categorias de despesa e despesas, com SQLite como banco.

## Recursos da API

- **Usuários** (`/usuarios`): CRUD de usuários
- **Categorias de despesa** (`/categoria-despesa`): CRUD de categorias
- **Despesas** (`/despesa`): CRUD de despesas ligadas a um usuário e a uma categoria, com valor, data e descrição

## Stack

- **TypeScript + NestJS**
- **Prisma** como ORM, com **SQLite** (via `DATABASE_URL`)
- **Jest** para testes unitários e e2e

## Como rodar

```bash
git clone https://github.com/christoffer1009/budget-buddy.git
cd budget-buddy
npm install
# crie um .env com DATABASE_URL, por exemplo: DATABASE_URL="file:./dev.db"
npx prisma migrate dev
npm run start:dev
```

A API sobe em `http://localhost:3000`. Para rodar os testes: `npm test`.

## Status

Projeto de 2024, mantido como registro de portfólio. A ideia é revisar e completar esta API em vez de refazê-la do zero.
