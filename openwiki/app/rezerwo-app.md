---
type: overview
title: Rezerwo Application in app/
description: Overview of the Rezerwo practice booking application in app/ (.NET 10 API, Next.js frontend, SQLite, tickets), its setup and check scripts, production guardrails, known gaps, and links to the detailed wiki in app/openwiki/.
tags: [rezerwo, overview, api, frontend, setup, checks, tickets, sqlite]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-10T08:56:57.909Z
sources:
  - id: openwiki-source-70bcef2e30b2acdb66b7a104
    resource: repo://app/.claude/hooks/hook-blokada-prod.ps1
  - id: openwiki-source-fb39141cd3253038af03da16
    resource: repo://app/.claude/hooks/hook-blokada-prod.sh
  - id: openwiki-source-f03b17b23c7f7ee21475287e
    resource: repo://app/.claude/settings.json
  - id: openwiki-source-566e993351b4fc9de152907f
    resource: repo://app/AGENTS.md
  - id: openwiki-source-7d4a218129943385490125df
    resource: repo://app/api/db/migrations/001_init.up.sql
  - id: openwiki-source-e229c6f17a4dbcb24b2abf14
    resource: repo://app/api/db/migrations/002_billing.up.sql
  - id: openwiki-source-5b98d7e4be74af10be5357e0
    resource: repo://app/api/src/Rezerwo.Api/Access/AccessService.cs
  - id: openwiki-source-26f8f5dab34016d68b1be356
    resource: repo://app/api/src/Rezerwo.Api/appsettings.json
  - id: openwiki-source-5c353802bba1c4cbd5e8b308
    resource: repo://app/api/src/Rezerwo.Api/Billing/BillingController.cs
  - id: openwiki-source-ce84b8cfebb90a373844a4fa
    resource: repo://app/api/src/Rezerwo.Api/Billing/BillingService.cs
  - id: openwiki-source-a3d5aed41e894f34fb57300f
    resource: repo://app/api/src/Rezerwo.Api/Bookings/BookingsController.cs
  - id: openwiki-source-5fbee2c2407cc7ab0942062b
    resource: repo://app/api/src/Rezerwo.Api/Bookings/BookingService.cs
  - id: openwiki-source-7438d115d6857c960de60257
    resource: repo://app/api/src/Rezerwo.Api/Infrastructure/Db.cs
  - id: openwiki-source-a8fd2e2e9406cfeb24da8d10
    resource: repo://app/api/src/Rezerwo.Api/Infrastructure/DevAuth/DevAuthenticationExtensions.cs
  - id: openwiki-source-bd85e202c0e4fe43e7d5f1b8
    resource: repo://app/api/src/Rezerwo.Api/Infrastructure/DevAuth/DevAuthenticationHandler.cs
  - id: openwiki-source-9715c4bf43a002ee28c4735e
    resource: repo://app/api/src/Rezerwo.Api/Infrastructure/SqliteExtensions.cs
  - id: openwiki-source-0ee6aab20add4bb2072f7cae
    resource: repo://app/api/src/Rezerwo.Api/Maintenance/MaintenanceController.cs
  - id: openwiki-source-3cf56a0520c080888617010f
    resource: repo://app/api/src/Rezerwo.Api/Maintenance/MaintenanceService.cs
  - id: openwiki-source-1397e9fac11c82012afe31ac
    resource: repo://app/api/src/Rezerwo.Api/Pricing/PricingService.cs
  - id: openwiki-source-eefeeaff1d253abfbc38ef8a
    resource: repo://app/api/src/Rezerwo.Api/Program.cs
  - id: openwiki-source-c57eecaf2c29377d0a9ece73
    resource: repo://app/api/src/Rezerwo.Api/Properties/launchSettings.json
  - id: openwiki-source-6360f2f30cce40d41c7691ee
    resource: repo://app/api/src/Rezerwo.Api/Rooms/AdminRoomsController.cs
  - id: openwiki-source-3e983bdc81161348951bc93b
    resource: repo://app/api/src/Rezerwo.Api/Rooms/RoomModels.cs
  - id: openwiki-source-df7cd3237e7130b8aefba319
    resource: repo://app/api/src/Rezerwo.Api/Rooms/RoomsController.cs
  - id: openwiki-source-3ba9e6ca9bb913bcb20c83c5
    resource: repo://app/api/tests/Rezerwo.Api.Tests/ApiFactory.cs
  - id: openwiki-source-687063dc1506fe6e7f594c20
    resource: repo://app/api/tests/Rezerwo.Api.Tests/BookingAccessTests.cs
  - id: openwiki-source-3738ab205b1aaead4af980a7
    resource: repo://app/api/tests/Rezerwo.Api.Tests/BookingRulesTests.cs
  - id: openwiki-source-cac6d2164a843f79ccd0b999
    resource: repo://app/api/tests/Rezerwo.Api.Tests/MaintenanceTests.cs
  - id: openwiki-source-929156abd2e7648db0638942
    resource: repo://app/api/tools/DbAdmin/Program.cs
  - id: openwiki-source-298497c66b1b2ab94fdfa16d
    resource: repo://app/archive/prior-tickets/README.md
  - id: openwiki-source-eee47cdf9bce3fa9e032215a
    resource: repo://app/check.sh
  - id: openwiki-source-a36f0a781cd72dbf1ded296a
    resource: repo://app/README.md
  - id: openwiki-source-2283ee02a968fecedf8ca3cf
    resource: repo://app/setup.sh
  - id: openwiki-source-2d77eb4e1678fa8d541f3174
    resource: repo://app/tickets/REZ-100.md
  - id: openwiki-source-f99e676a5ff30c409d787cc6
    resource: repo://app/tickets/REZ-101.md
  - id: openwiki-source-b37d41c30db6ec3b71c83001
    resource: repo://app/web/package.json
  - id: openwiki-source-a8e64b7b672e6333ce765fab
    resource: repo://app/web/packages/api-client/src/index.ts
generated: { by: "openwiki/0.9.0", at: "2026-12-10T08:56:57.909Z" }
---

# Rezerwo Application in app/

Rezerwo is a practice room-booking application for offices in Warsaw and Lisbon. In this workshop repository it lives in `app/`, next to the skills, plans and CI at the repository root. It is a training sandbox for the skill workflow, not a production system: its "prod" database (`prod.db`) is a local SQLite file, and the configuration secrets are fake values with the `FAKE-` prefix. The application has two parts: an ASP.NET Core 10 API in `app/api/` (Dapper over SQLite) and an npm workspace in `app/web/` with an employee booking app, an office-manager dashboard and shared packages.

Work items are in `app/tickets/`, and those tickets are written in Polish. Documentation and plans are written in English. The current ticket set is epic [REZ-100](../../app/tickets/REZ-100.md) and its API task [REZ-101](../../app/tickets/REZ-101.md), which is not implemented yet. Earlier tasks in `app/archive/prior-tickets/` are spare material, not current work. Ticket work follows the [Ticket to PR workflow](../workflows/ticket-to-pr.md).

## Setup and checks

- Requirements: the .NET SDK 10 with the .NET 10 and ASP.NET Core 10 runtimes for the API, and Node.js 22 or later with npm for the web part. Docker and a database server are not needed.
- Run everything from `app/`. `./setup.sh all` (or `api` / `web`) checks requirements, restores and builds the API solution, runs `dotnet run --project api/tools/DbAdmin -- validate-config`, starts the API against `dev.db` and `prod.db` until it listens, and runs `npm ci` in `web/`.
- `./check.sh all` runs `dotnet build` and `dotnet test` on the API solution, then `npm run check` in `web/`, which runs a TypeScript typecheck in each workspace followed by Vitest. The pipeline is described in [App check pipeline](../operations/app-check-pipeline.md).

## Tests

- API tests are NUnit tests in `api/tests/Rezerwo.Api.Tests/`. `ApiFactory` runs the API in the `Testing` environment against a temporary SQLite file with a fake clock. Key suites are `BookingRulesTests`, `BookingAccessTests`, `MaintenanceTests` and `HttpSmokeTests`.
- Web tests are Vitest tests in `apps/booking/__tests__`, `apps/admin/__tests__` and `packages/api-client/src/index.test.ts`.

## How the parts connect

```mermaid
flowchart TD
  Emp["Employee app (apps/booking)"] --> Client["api-client package"]
  Mgr["Manager dashboard (apps/admin)"] --> Client
  Client -->|"API mode: HTTP with X-User-Id"| Api["ASP.NET Core API (api/src)"]
  Client -.->|"default: built-in sample data, no writes"| Sample["Sample data in code"]
  Api --> Db["SQLite dev.db or prod.db"]
  Migrations["db/migrations SQL files"] -->|"applied at startup"| Db
```

The frontend calls the API only when `NEXT_PUBLIC_API_MODE` is exactly `api`. Otherwise the api-client returns built-in sample data and saves nothing, so the booking rules are enforced only by the API.

The API has no real sign-in. A Development-only `DevHeader` authentication scheme reads the `X-User-Id` header, loads the matching `users` row and turns the role and office into claims. The API refuses to start outside the Development and Testing environments. At startup it applies the SQL migrations, each file once and tracked in `schema_migrations`, and then seeds demo offices, rooms, users and bookings, but only when the `offices` table is empty. Relative SQLite paths resolve to the repository root that contains `api/db/migrations`.

Booking rules are enforced in the API. A booking must last 30 minutes to 8 hours, must start at least 30 minutes ahead, must fit the room capacity and office hours, and must not overlap a confirmed booking in the same room. Cost is charged per whole half hour, and cancelling within two hours of the start costs half the booking price. Billing and maintenance are admin-only. A billing run writes a new `billing_runs` row on every call and silently omits a cost center that fails. The maintenance endpoint anonymizes users who have been inactive for more than 12 months.

Seed data differs by database: `prod.db` gets 1976 historical bookings, and `dev.db` gets 56.

## Guardrails

- `app/.claude/settings.json` denies reads of `.env`, `.env.local` and `prod.db`, and asks before `git push`. The PreToolUse hooks in `app/.claude/hooks/` block Bash and PowerShell commands whose text contains `--env prod` or `prod.db`. This is a text match on the command, not a runtime control of the API.
- `DbAdmin validate-config` requires `PAYMENTS_API_KEY`, `SMTP_PASSWORD` and `PROD_DB_CONNECTION` to start with `FAKE-`. `show-config` redacts other values.

## Known gaps

- Lead time: the minimum-notice check in `BookingService.Create` subtracts a Lisbon wall-clock time from a Warsaw wall-clock time. For Lisbon rooms this shifts the result by one hour, so a booking may start up to 30 minutes before the current time and still pass.
- Authorization: any signed-in employee can change another user's booking through `PUT /bookings/{id}`, and `GET /bookings/{id}` returns the full record to any signed-in user. Treat both as known gaps, not intended behavior.
- `AccessService` is registered in the DI container but never called; booking access checks are inline in the controller and service.
- Overlap test: the overlap case in `BookingRulesTests` wraps its assertion in `try`/`catch (Exception)`, so it cannot fail. The `booking_conflict` (409) rule therefore has no effective test in that file.
- REZ-101 asks for a weekly booking count per room. The current room model has no such field, so the feature is still open.

## Links

- [App wiki index](../../app/openwiki/index.md): the detailed pages about architecture, quickstart, endpoints, data model and tests.
- [AGENTS.md of app/](../../app/AGENTS.md): instructions for agents working in this directory.
- [Root README of app/](../../app/README.md): user-facing setup, users and troubleshooting.
- [setup.sh](../../app/setup.sh) and [check.sh](../../app/check.sh): the scripts described above.
- Related repository pages: [Repository overview](../architecture/repository-overview.md), [App check pipeline](../operations/app-check-pipeline.md), [Local verification](../operations/local-verification.md), [Ticket to PR workflow](../workflows/ticket-to-pr.md).
