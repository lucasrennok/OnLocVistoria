# On.loc — Frontend

Sistema de **vistoria de equipamentos** da On.loc (empréstimo de equipamentos com número de patrimônio).

## Projeto relacionado

Este é o **front-end** (Angular). A API fica em outro repositório:
**[apiCppOnLocVistoria](https://github.com/lucasrennok/apiCppOnLocVistoria)** — C++ (Drogon) + MySQL.
Para usar o sistema completo, suba a API e aponte este front para ela (veja
[Configuração](#configuração-env)).

## Stack

- **Angular 20** (standalone components + signals)
- **PrimeNG** (tema Aura) + PrimeIcons — UI em **pt-BR**
- **MSW** (Mock Service Worker) — API simulada, opcional, para rodar o front sem o backend
- **Jest** (testes unitários) · **Playwright** (testes E2E)

## Estrutura

```
src/app/
├── core/          # auth, guards, interceptors, api, models, mocks, i18n
├── shared/        # componentes, directives, pipes, validators, utils
├── layout/        # shell, sidebar, topbar
├── features/      # auth, dashboard, clients, assets, loans, inspections, approvals, ...
├── app.routes.ts
└── app.config.ts
```

## Como rodar

```bash
npm install
cp .env.example .env # veja "Configuração (.env)"
npm start            # http://localhost:4200
```

## Testes

```bash
npm test             # unitários (Jest)
npm run test:coverage
npm run e2e          # end-to-end (Playwright) — requer `npx playwright install chromium`
```

## Build

```bash
npm run build        # gera dist/
```

## Configuração (.env)

As variáveis ficam no `.env` da raiz. Antes de `npm start`, `npm run build` e
dos testes, o script `scripts/generate-env.mjs` gera
`src/environments/environment.ts` a partir delas.

| Variável           | Descrição                                                        | Padrão  |
| ------------------ | ---------------------------------------------------------------- | ------- |
| `API_BASE`         | URL base da API                                                  | `/api`  |
| `ENABLE_API_MOCKS` | `true` usa a API simulada (MSW) em vez da API real               | `false` |

**Com a API real rodando localmente** ([apiCppOnLocVistoria](https://github.com/lucasrennok/apiCppOnLocVistoria), porta 8080):

```bash
API_BASE=http://localhost:8080/api
ENABLE_API_MOCKS=false
```

A API já libera o CORS para `http://localhost:4200` por padrão.

**Sem backend (API simulada):**

```bash
ENABLE_API_MOCKS=true
```

Os endpoints simulados ficam em `src/app/core/mocks/handlers.ts`. Usuários de
exemplo (aceitam qualquer senha): `analista@onloc.com.br` e
`gestor@onloc.com.br`.

## Documentação

- [`docs/PLANO-FRONTEND.md`](docs/PLANO-FRONTEND.md) — planejamento (telas, arquitetura, fases, riscos).
- [`docs/IMPLEMENTACAO.md`](docs/IMPLEMENTACAO.md) — o que foi implementado, fase a fase.
