<div align="center">

# 💼 AutonomoPro

**Esteira de pagamentos a autônomos (RPA) multi-tenant: cadastro de prestadores, cálculo de INSS e IRRF com faixas configuráveis, fluxo de aprovação e recibo em PDF.**

![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-11-E0234E?logo=nestjs&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-23-4D4D4D?logo=keycloak&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![Puppeteer](https://img.shields.io/badge/Puppeteer-PDF-40B5A4?logo=puppeteer&logoColor=white)
![Jest](https://img.shields.io/badge/Jest-30-C21325?logo=jest&logoColor=white)
![Docker](https://img.shields.io/badge/Docker%20Compose-2496ED?logo=docker&logoColor=white)
![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

</div>

---

## 📋 Visão geral

Pagar autônomos em universidades, fundações e áreas corporativas envolve calcular retenções (INSS e IRRF), passar por aprovação e emitir o recibo (RPA), muitas vezes em planilhas separadas por unidade. O **AutonomoPro** centraliza isso em um sistema **multi-tenant** (uma "unidade gestora" por tenant), com regras fiscais parametrizáveis para acompanhar mudanças de legislação sem alterar código.

## ✨ Funcionalidades

| Área | Backend (NestJS) | Frontend (Next.js) |
|---|---|---|
| 🏢 **Tenants** | CRUD de unidades gestoras e resumo consolidado (`/tenants/:id/summary`) | Página de tenants com indicadores |
| 👤 **Autônomos** | Cadastro, listagem paginada com filtros e ativação/inativação; log de auditoria | `/autonomos`: cadastrar, editar, inativar, buscar |
| 💸 **Pagamentos (RPA)** | Máquina de estados `DRAFT → PENDING_APPROVAL → PAID / REJECTED` com validação de transição e motivo obrigatório na rejeição | `/pagamentos` com filtros por etapa e detalhe com aprovar/rejeitar |
| 🧮 **Motor tributário** | INSS com alíquota e teto configuráveis; base de IRRF descontando INSS e dependentes; **faixas progressivas de IRRF em JSON** | `/configuracoes`: edição da tabela de faixas |
| 🧾 **Recibo em PDF** | `GET /payments/:id/receipt` renderiza HTML → PDF com **Puppeteer** | Download do espelho do recibo |
| 📊 **Dashboard** | Indicadores por tenant | Autônomos ativos, bruto repassado, impostos retidos, alertas |
| 🔐 **Auth e acesso** | JWT validado via **JWKS do Keycloak**, `TenantGuard` por unidade, papéis `CORP_ADMIN`, `UNIT_OPERATOR`, `AUDITOR` | Tela de login |

## 🏗️ Arquitetura

```mermaid
flowchart LR
    U([Operador / Auditor]) --> FE["frontend<br/>Next.js 16 · React 19"]
    FE -- "login OIDC" --> KC["Keycloak 23<br/>realm autonomo-pro"]
    FE -- "REST + Bearer JWT" --> API

    subgraph API["backend · NestJS 11"]
        G["JwtStrategy (JWKS)<br/>+ TenantGuard"]
        M["Módulos<br/>tenants · professionals · payment<br/>tax · dashboard · users · pdf"]
        G --> M
    end

    G -. "chaves públicas" .-> KC
    M -- "Prisma 7 + adapter-pg" --> DB[("PostgreSQL 15<br/>Tenant · Professional · Payment<br/>TaxConfig · AuditLogs")]
    M -- "Puppeteer" --> PDF[["Recibo PDF"]]
```

### Ciclo de vida de um pagamento

```mermaid
stateDiagram-v2
    [*] --> DRAFT: createPayment (código único)
    DRAFT --> PENDING_APPROVAL: submit
    PENDING_APPROVAL --> PAID: approve
    PENDING_APPROVAL --> REJECTED: reject (motivo obrigatório)
    PAID --> [*]: recibo em PDF
    REJECTED --> [*]
```

### Cálculo das retenções

```mermaid
flowchart LR
    B["Valor bruto"] --> I["INSS = bruto × alíquota<br/>(limitado ao teto)"]
    B --> BASE
    I --> BASE["Base IRRF = bruto − INSS<br/>− dependentes × dedução"]
    BASE --> IR["IRRF = Σ faixas progressivas<br/>(TaxConfig.irrfBrackets)"]
    B --> L["Líquido = bruto − INSS − IRRF"]
    I --> L
    IR --> L
```

## 🧰 Stack técnica

| Camada | Tecnologia |
|---|---|
| Backend | NestJS 11, TypeScript, class-validator, Passport JWT + `jwks-rsa`, bcryptjs |
| Dados | Prisma 7 (`@prisma/adapter-pg`), PostgreSQL 15, 3 migrations, seed |
| Identidade | Keycloak 23 (script `scripts/setup-keycloak.sh` cria realm, client e usuário de teste) |
| PDF | Puppeteer |
| Frontend | Next.js 16 (App Router), React 19 |
| Testes | Jest 30 + Supertest: specs de services/controllers (pagamentos e transições, impostos, tenants, profissionais, dashboard, PDF) + e2e |
| Infra | Docker Compose (Postgres e Keycloak) |

## 📁 Estrutura

```
autonomo-pro/
├── backend/
│   ├── src/
│   │   ├── auth/            # JWT/JWKS, TenantGuard, login/register
│   │   ├── tenants/  professionals/  payment/  tax/
│   │   ├── dashboard/  users/  pdf/  prisma/  common/
│   │   └── main.ts
│   ├── prisma/              # schema (9 modelos), migrations, seed
│   └── test/                # e2e
├── frontend/src/
│   ├── app/                 # dashboard · autonomos · pagamentos · tenants · configuracoes · login
│   ├── components/
│   └── lib/                 # api, hooks, estado e mock-data
├── scripts/setup-keycloak.sh
└── docker-compose.yml
```

## 🚀 Como executar

```bash
git clone https://github.com/felipebandeira23/autonomo-pro.git
cd autonomo-pro
docker compose up -d                 # Postgres em 5433 · Keycloak em 8180
./scripts/setup-keycloak.sh          # cria realm/client (requer jq)
```

**Backend:**

```bash
cd backend
cp .env.example .env
npm install
npx prisma migrate dev
npm run start:dev                    # porta padrão 3001
npm test                             # testes unitários
npm run test:e2e
```

**Frontend:**

```bash
cd frontend
cp .env.local.example .env.local
npm install
npm run dev
```

### Variáveis de ambiente

| Arquivo | Variáveis |
|---|---|
| `backend/.env` | `DATABASE_URL` (`postgresql://<USER>:<SENHA>@localhost:5433/<DB>`), `PORT`, `CORS_ORIGIN`, `JWT_SECRET`, `BCRYPT_SALT_ROUNDS`, `KEYCLOAK_URL`, `KEYCLOAK_REALM`, `KEYCLOAK_CLIENT_ID` |
| `frontend/.env.local` | `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_KEYCLOAK_URL`, `NEXT_PUBLIC_KEYCLOAK_REALM`, `NEXT_PUBLIC_KEYCLOAK_CLIENT_ID` |

## 📌 Status

🟡 **Em desenvolvimento.** O backend implementa o domínio com testes; o **frontend ainda usa dados mockados** (`lib/mock-data.ts`) para simular o fluxo entre telas, e a integração completa com a API está em andamento. Ainda não há CI.

---

<div align="center"><sub>Desenvolvido por <a href="https://github.com/felipebandeira23">Felipe Bandeira</a></sub></div>
