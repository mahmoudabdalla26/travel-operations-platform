# Travel Agency Operations Platform

**An Arabic-first operations platform for Season Glory Travel, an Egyptian travel agency. In production.**

![Status](https://img.shields.io/badge/status-in%20production-2ea44f)
![Type](https://img.shields.io/badge/type-client%20project-0a2540)
![Source](https://img.shields.io/badge/source-private-lightgrey)
![UI](https://img.shields.io/badge/UI-Arabic%20%7C%20RTL-5cb85c)

> This is a case study. The source code belongs to the client and stays private. Every name and number in the screenshots is generated demo data.

![Dashboard: customers by department and status, follow-ups due, new customers per month](assets/dashboard.png)

## The problem

A travel agency sells very different products: Umrah trips, Hajj programmes, flights, hotels and tours. Each one has its own pricing, documents and deadlines, but the customer is the same person. With separate files per department, it is hard to know who follows up with whom, what is still owed, and whether a trip makes money.

## What I built

One system that takes a customer from the first enquiry to a paid booking.

| Area | What it covers |
| --- | --- |
| **Customers** | One profile per customer across departments, an owner for each, follow-ups, notes, private documents and duplicate detection |
| **Umrah & Hajj** | Trips and programmes, pilgrims, rooming, movements, printed documents and seat control |
| **Flights, hotels & tours** | One booking file with travellers, items, suppliers and payments, from quote to confirmation |
| **Money** | Costs and selling prices, instalments, discounts, commissions, refunds and profit per booking |
| **Management** | Dashboards, reports, Excel import and export, staff permissions and an audit log |
| **Website** | Offers published from the system to the company's WordPress site, and website requests sent back as follow-ups |

**My role:** design and development, from requirements with the client to deployment.

## Architecture

```mermaid
flowchart LR
    Staff["Staff<br/>desktop and phone"] --> UI["Web app<br/>React 19, Arabic RTL"]
    UI --> API["Server functions<br/>session, role and input checks"]
    API --> Rules["Business rules<br/>pure, unit-tested TypeScript"]
    API --> DB[("PostgreSQL")]
    API --> Files[("Private file storage")]
    WP["Company website<br/>WordPress plugin"] <-->|"signed requests"| API
    CI["GitHub Actions<br/>checks, deploy, backup"] -.-> API
```

## Engineering decisions

- **The server is the only authority.** The interface hides what a role cannot do, but every rule is checked again on the server, next to the data.
- **Business rules live apart from the screens.** Prices, balances and dates are pure functions with their own tests, so the same calculation runs everywhere.
- **Calculated values are not typed in.** Profit, balances and trip dates come from the inputs, which keeps numbers from drifting apart.
- **Bookings are safe under concurrency.** Seats, rooms and offers are checked inside a locked transaction, so two employees cannot sell the same last seat.
- **Changes leave a trace.** Sensitive actions are written to the audit log in the same transaction as the change itself.
- **The website does not depend on the platform being up.** It keeps its own copy of the offers and retries requests that were not delivered.

## Screens

| Reports | Mobile, dark mode |
| --- | --- |
| ![Reports with filters, Excel export and print](assets/reports.png) | <img src="assets/mobile-dark.png" alt="Dashboard on a phone in dark mode" width="240"> |

## Tech stack

| Layer | Tools |
| --- | --- |
| Front end | React 19, TypeScript, TanStack Start, Router and Query, Tailwind CSS 4, shadcn/ui |
| Back end | TanStack Start server functions, Zod, Better Auth |
| Data | PostgreSQL (Neon), Drizzle ORM, Cloudflare R2 |
| Integration | WordPress plugin (PHP) |
| Delivery | Cloudflare Workers, GitHub Actions |
| Quality | Vitest, database integration checks, Playwright (desktop, phone and dark mode) |

## About this repository

Published with the client's approval, without source code, customer data or internal details. I'm happy to walk through the design decisions in a conversation.

**Mahmoud Abdelhamid Abdalla**, AI & Power Platform Engineer · [Portfolio](https://mahmoudabdalla-ai.lovable.app) · [GitHub](https://github.com/mahmoudabdalla26)
