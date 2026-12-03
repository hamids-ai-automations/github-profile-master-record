# dineflow-ai-restaurant-pos

**Overview:** Offline-first restaurant POS, kitchen display and AI copilot on .NET 8 - WPF till, live KDS, inventory, reports, JWT API, SQLite or PostgreSQL

| Attribute | Value |
| --- | --- |
| Repository | [hamids-ai-automations/dineflow-ai-restaurant-pos](https://github.com/hamids-ai-automations/dineflow-ai-restaurant-pos) |
| Live website | not deployed / not declared |
| Visibility | public |
| Status | active |
| Creation date | 2026-12-02 |
| Last update | 2026-12-02 |
| Last push | 2026-12-02 |
| Default branch | main |
| License | NOASSERTION |
| Primary language | C# |
| Stars / Forks / Watchers | 0 / 0 / 0 |
| Issues (open / closed) | 0 / 0 |
| Pull requests (open / merged) | 0 / 0 |
| Releases | 1 |
| Contributors | 1 |
| Size | 1091 KB |
| Topics | ai, copilot, csharp, dotnet, dotnet8, ef-core, inventory-management, jwt, kds, kitchen-display, minimal-api, mvvm, offline-first, openai, point-of-sale, pos, postgresql, restaurant, sqlite, wpf |

## Objectives

# DineFlow AI — Intelligent Restaurant POS & Management System

## Features

| Area | Capability |
| --- | --- |
| **Point of sale** | Category/menu browse, ticket building, line modifiers, per-line notes, discounts (with large-discount approval), void with reason, cash / card / wallet payment, change calculation, receipt preview and print |
| **Kitchen display** | Station-filtered board (Fryer, Grill, Cold, Bar), per-dish state machine `Queued → Preparing → Ready → Served`, late-ticket escalation by elapsed time, bump / recall |
| **Floor & tables** | 12-table floor plan across zones, table status (Available / Occupied / Reserved / Dirty), party size, table-to-ticket linkage |
| **Inventory** | 16 ingredients with par levels, stock movements ledger, purchase orders and receiving, low-stock alerts, recipe-driven automatic deduction on settlement |
| **Reports** | Revenue, order count, average bill, gross margin, category mix, hourly trading curve, discount and void tracking |
| **AI copilot** | Natural-language Q&A over live trading data, shift briefing, menu-engineering (stars / plough-horses / puzzles / dogs), sales forecasting, anomaly detection, invoice parsing, marketing copy generation |
| **Platform** | Tenant / branch / zone model, employees and roles, shifts, cash sessions, audit log, offline sync queue, system alerts |

The POS never depends on the AI layer to take an order. If no API key is configured, the copilot falls back to a deterministic offline model and the till keeps trading.

## Technical architecture

- **Top-level directories:** .github, docs, src, tests
- **Total files (tracked in default branch):** 121
- **CI workflows:** .github/workflows/build.yml
- **Test files detected:** 6

## Languages and technologies

| Language | Bytes |
| --- | --- |
| C# | 348739 |

**Frameworks / libraries detected:** none detected from dependency files

**Dependencies:** none detected

## Important source files

- none of the well-known entry/config files detected

## Installation and setup

Prerequisites: **.NET 8 SDK** (Windows 10/11 for the two WPF hosts).

```powershell
git clone https://github.com/hamids-ai-automations/dineflow-ai-restaurant-pos.git
cd dineflow-ai-restaurant-pos
dotnet build DineFlow.sln -c Debug
dotnet test  DineFlow.sln -c Debug
```

Run the point of sale:

```powershell
dotnet run --project src\DineFlow.Desktop
```

Run the kitchen display (second screen / second terminal):

## Deployment

No deployment configuration detected.

## Documentation links

- http://localhost:5080
- http://localhost:5080`

## Development status

Active — last push 2026-12-02

## Associated contributions

- Open issues: 0
- Merged pull requests: 0
- Releases: 1

## Related projects

- none identified

## Known issues and limitations

No limitations documented in the README.

## Future development opportunities

v1.0.0 ships the full till-to-kitchen loop, receipts, inventory, reports and copilot. Next up, in risk order: crash-safe ticket recovery, physical ESC/POS printing, the offline sync queue, cash close-out reporting, then multi-terminal locking and station routing. Full detail in [docs/08-roadmap.md](https://github.com/hamids-ai-automations/dineflow-ai-restaurant-pos/blob/main/docs/08-roadmap.md).

## README source

Full README: https://github.com/hamids-ai-automations/dineflow-ai-restaurant-pos/blob/main/README.md

```markdown
# DineFlow AI — Intelligent Restaurant POS & Management System

A complete, offline-first restaurant platform for .NET 8: a touch POS for the counter, a live kitchen display for the line, a manager console for inventory / reports / floor, and an AI copilot that reads your own trading data and explains what to do next.

Built from scratch as an independent re-imagining of the classic **Rest POS v3.2.2** desktop product — same operational coverage, none of the proprietary code, brand assets or licensing of the original.

<p align="center">
  <img src="docs/screenshots/02-pos-ticket.png" alt="DineFlow AI point of sale" width="900">
</p>

---

## Table of contents

- [What it does](#what-it-does)
- [Screens](#screens)
- [Architecture](#architecture)
- [Quick start](#quick-start)
- [Default credentials](#default-credentials)
- [Where data lives](#where-data-lives)
- [Project layout](#project-layout)
- [HTTP API](#http-api)
- [Permissions](#permissions)
- [Testing](#testing)
- [Documentation](#documentation)
- [Roadmap](#roadmap)
- [License & attribution](#license--attribution)

---

## What it does

| Area | Capability |
| --- | --- |
| **Point of sale** | Category/menu browse, ticket building, line modifiers, per-line notes, discounts (with large-discount approval), void with reason, cash / card / wallet payment, change calculation, receipt preview and print |
| **Kitchen display** | Station-filtered board (Fryer, Grill, Cold, Bar), per-dish state machine `Queued → Preparing → Ready → Served`, late-ticket escalation by elapsed time, bump / recall |
| **Floor & tables** | 12-table floor plan across zones, table status (Available / Occupied / Reserved / Dirty), party size, table-to-ticket linkage |
| **Inventory** | 16 ingredients with par levels, stock movements ledger, purchase orders and receiving, low-stock alerts, recipe-driven automatic deduction on settlement |
| **Reports** | Revenue, order count, average bill, gross margin, category mix, hourly trading curve, discount and void tracking |
| **AI copilot** | Natural-language Q&A over live trading data, shift briefing, menu-engineering (stars / plough-horses / puzzles / dogs), sales forecasting, anomaly detection, invoice parsing, marketing copy generation |
| **Platform** | Tenant / branch / zone model, employees and roles, shifts, cash sessions, audit log, offline sync queue, system alerts |

The POS never depends on the AI layer to take an order. If no API key is configured, the copilot falls back to a deterministic offline model and the till keeps trading.

## Screens

| POS ticket | Payment |
| --- | --- |
| ![POS](https://raw.githubusercontent.com/hamids-ai-automations/dineflow-ai-restaurant-pos/main/docs/screenshots/02-pos-ticket.png) | ![Payment](https://raw.githubusercontent.com/hamids-ai-automations/dineflow-ai-restaurant-pos/main/docs/screenshots/03-pos-payment.png) |

| Kitchen display | Receipt |
| --- | --- |
| ![KDS](https://raw.githubusercontent.com/hamids-ai-automations/dineflow-ai-restaurant-pos/main/docs/screenshots/05-kitchen-display.png) | ![Receipt](https://raw.githubusercontent.com/hamids-ai-automations/dineflow-ai-restaurant-pos/main/docs/screenshots/04-pos-receipt.png) |

| Inventory | Reports |
| --- | --- |
| ![Inventory](https://raw.githubusercontent.com/hamids-ai-automations/dineflow-ai-restaurant-pos/main/docs/screenshots/06-inventory.png) | ![Reports](https://raw.githubusercontent.com/hamids-ai-automations/dineflow-ai-restaurant-pos/main/docs/screenshots/07-reports.png) |

| AI copilot | Floor & tables |
| --- | --- |
| ![Copilot](https://raw.githubusercontent.com/hamids-ai-automations/dineflow-ai-restaurant-pos/main/docs/screenshots/08-ai-copilot.png) | ![Floor](https://raw.githubusercontent.com/hamids-ai-automations/dineflow-ai-restaurant-pos/main/docs/screenshots/09-floor-tables.png) |

All screenshots were captured from a live run of the build in this repository, trading against a real SQLite database — not mock-ups.

## Architecture

```
┌────────────────────┐  ┌────────────────────┐  ┌────────────────────┐
│  DineFlow.Desktop  │  │   DineFlow.Api     │  │ DineFlow.Kitchen   │
│  WPF / MVVM POS    │  │  Minimal APIs+JWT  │  │ Display (WPF)      │
└─────────┬──────────┘  └─────────┬──────────┘  └─────────┬──────────┘
          │                       │                       │
          └───────────────┬───────┴───────────┬───────────┘
                          ▼                   ▼
              ┌────────────────────┐  ┌────────────────────┐
              │ DineFlow.Application│ │   DineFlow.AI      │
              │ services, receipts, │ │ copilot, forecast, │
              │ permissions, pricing│ │ menu engineering   │
              └─────────┬──────────┘ └─────────┬──────────┘
                        ▼                      ▼
              ┌────────────────────┐  ┌────────────────────┐
              │ DineFlow.Domain    │  │ DineFlow.Infra     │
              │ entities + rules   │  │ EF Core / storage  │
              └────────────────────┘  └────────────────────┘
```

- **Domain** — pure entities, enums and invariants. No framework references.
- **Application** — use-case services (`OrderService`, `PaymentService`, `InventoryService`, `AnalyticsService`, `ReceiptService`), permission constants, business validators.
- **Infrastructure** — `DineFlowDbContext`, EF Core mappings, repositories / unit of work, JWT auth, seeding, offline sync queue.
- **AI** — provider abstraction (OpenAI-compatible) with a deterministic offline implementation used when no key is present.
- **Desktop / KitchenDisplay / Api** — three presentation hosts over the *same* service layer, so the till and the API can never disagree about a total.

Deep dive: [docs/02-architecture.md](https://github.com/hamids-ai-automations/dineflow-ai-restaurant-pos/blob/main/docs/02-architecture.md)

## Quick start

Prerequisites: **.NET 8 SDK** (Windows 10/11 for the two WPF hosts).

```powershell
git clone https://github.com/hamids-ai-automations/dineflow-ai-restaurant-pos.git
cd dineflow-ai-restaurant-pos
dotnet build DineFlow.sln -c Debug
dotnet test  DineFlow.sln -c Debug
```

Run the point of sale:

```powershell
dotnet run --project src\DineFlow.Desktop
```

Run the kitchen display (second screen / second terminal):

```powershell
dotnet run --project src\DineFlow.KitchenDisplay
```

Run the headless API (for integrations and the smoke suite):

```powershell
$env:ASPNETCORE_URLS="http://localhost:5080"
dotnet run --project src\DineFlow.Api
```

## Default credentials

Seeded on first launch of a fresh database:

| Field | Value |
| --- | --- |
| Username | `admin` |
| Password | `DineFlow@2026!` |
| Role | Administrator (all permissions) |

Change this immediately in any environment that is not a demo. The seeded branch is `LHR-01`.

## Where data lives

| Host | Database | Path |
| --- | --- | --- |
| Desktop | SQLite | `%LOCALAPPDATA%\DineFlow\dineflow.db` |
| Kitchen display | SQLite | same file as the desktop host |
| API | SQLite or PostgreSQL | `ConnectionStrings:Default` in `appsettings.json` |

Keeping the database under `%LOCALAPPDATA%` means an application upgrade or a re-publish never overwrites live trading data. Switch to PostgreSQL by setting `"Database": { "Provider": "Postgres" }` plus a connection string.

## Project layout

```
DineFlow.sln
Directory.Build.props            shared version, nullable, implicit usings
src/
  DineFlow.Domain/               entities, enums, value objects
  DineFlow.Application/          services, permissions, receipts
  DineFlow.Infrastructure/       EF Core, repositories, auth, seeding
  DineFlow.AI/                   copilot, forecasting, menu engineering
  DineFlow.Desktop/              WPF POS + manager console
  DineFlow.KitchenDisplay/       WPF kitchen board
  DineFlow.Api/                  minimal API host
tests/
  DineFlow.Tests/                xUnit suite (27 tests)
docs/                            reference analysis, architecture, runbooks
old
```
