<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg" />
  <img src="assets/hero-light.svg" alt="Irfan Naufal, software engineer and product builder. I turn messy business workflows into software people can actually use." width="100%" />
</picture>

<p align="center">
  <a href="#featured-orderkilat">Featured work</a> ·
  <a href="#what-i-work-on">What I work on</a> ·
  <a href="#toolbox">Toolbox</a>
</p>

Hi, I'm Irfan 👋 I'm a software engineer in Bandung, Indonesia, and I'm building **Temindo**, a home for practical software for growing businesses. I work across the whole product: understanding the workflow, designing the data model, writing the API, and building the screens people use every day.

## Featured: OrderKilat

**An operations platform for cafés and restaurants, in active development.** Guests scan a QR code at their table to order, the kitchen sees it live, and the owner manages every branch from one dashboard.

```mermaid
flowchart LR
  guest["Guest<br/>QR ordering"] --> api["NestJS API"]
  staff["Staff and owners<br/>POS and dashboard"] --> api
  api --> db[("PostgreSQL")]
  api --> queue["Redis + BullMQ<br/>background jobs"]
  api -. "live order status" .-> staff
  api -. "live order status" .-> guest
```

- **Ordering and POS:** table QR ordering, cashier flow, and kitchen updates over Socket.IO.
- **Multi-company, multi-branch:** one platform, with each company's data kept separate.
- **Back office:** menu, inventory, reports, and billing in the same system.
- **Background jobs:** payment and order webhooks run in queue workers, outside the request path.

<sub>The source is private while the product is in development.</sub>

## What I work on

| Area | Problems I like solving |
|:--|:--|
| **POS and commerce** | Ordering flows, payments, cashier operations, sales reports |
| **ERP and operations** | Inventory, purchasing, warehouses, multi-branch reporting |
| **Backend and integrations** | APIs, authentication, messaging platforms, webhooks |

## Toolbox

| Layer | What I use |
|:--|:--|
| **Frontend** | <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" /> <img alt="React" src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" /> <img alt="Next.js" src="https://img.shields.io/badge/Next.js-111111?style=flat-square&logo=nextdotjs&logoColor=white" /> <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind%20CSS-0B7285?style=flat-square&logo=tailwindcss&logoColor=white" /> |
| **Backend** | <img alt="Node.js" src="https://img.shields.io/badge/Node.js-2F7D32?style=flat-square&logo=nodedotjs&logoColor=white" /> <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" /> <img alt="Socket.IO" src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white" /> <img alt="BullMQ" src="https://img.shields.io/badge/BullMQ-B3261E?style=flat-square" /> |
| **Data** | <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" /> <img alt="SQLite" src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" /> <img alt="Redis" src="https://img.shields.io/badge/Redis-C6302B?style=flat-square&logo=redis&logoColor=white" /> <img alt="Prisma" src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white" /> <img alt="Drizzle" src="https://img.shields.io/badge/Drizzle-1B1B1B?style=flat-square&logo=drizzle&logoColor=C5F74F" /> |
| **Tooling** | <img alt="Docker" src="https://img.shields.io/badge/Docker-1D74C4?style=flat-square&logo=docker&logoColor=white" /> <img alt="Linux" src="https://img.shields.io/badge/Linux-333333?style=flat-square&logo=linux&logoColor=white" /> <img alt="Git" src="https://img.shields.io/badge/Git-D9432A?style=flat-square&logo=git&logoColor=white" /> |

## Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/IrfanUlala/IrfanUlala/output/github-contribution-grid-snake-dark.svg" />
  <img src="https://raw.githubusercontent.com/IrfanUlala/IrfanUlala/output/github-contribution-grid-snake.svg" alt="Animated snake moving across my GitHub contribution graph" width="100%" />
</picture>
