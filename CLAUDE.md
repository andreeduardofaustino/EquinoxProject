# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Equinox is a .NET 9 reference application (DDD, CQRS, Event Sourcing) built around a single `Customer` aggregate. `docs/ARQUITETURA.md` (Portuguese) walks through it in detail. `AGENTS.md` covers SDK setup for restricted cloud environments.

## Commands

Run from the repository root.

```bash
dotnet build Equinox.sln
dotnet test Equinox.sln
dotnet test tests/Equinox.Tests.Architecture --filter "FullyQualifiedName~DomainTests.Domain_ShouldNotHave_ProjectDependencies"   # single test

dotnet run --project src/Equinox.UI.Web        # MVC app, https://localhost:61666
dotnet run --project src/Equinox.Services.Api  # REST API, https://localhost:5001/swagger
```

There is no separate lint step. CI (`.github/workflows/dotnet-core.yml`) runs restore, Release build and test on pushes and PRs to `master`.

## Architecture

Two hosts, `Equinox.UI.Web` (MVC, cookie auth) and `Equinox.Services.Api` (JWT), share the same core. Controllers call `ICustomerAppService` only.

- **Reads:** `CustomerAppService` → repository → view model. No mediator.
- **Writes:** `CustomerAppService` turns the view model into a command → `InMemoryBus` (`IMediatorHandler`, over `NetDevPack.SimpleMediator`) → `CustomerCommandHandler`, which validates with FluentValidation, attaches a domain event to the entity and commits through the repository's unit of work. Business errors come back in a `ValidationResult`, not as exceptions.
- **Events:** `EquinoxContext.Commit()` publishes the entities' domain events *before* `SaveChangesAsync`. `InMemoryBus.PublishEvent` writes each one to the event store (`EventStoreSqlContext`, saved immediately, no shared transaction) and then calls the notification handlers.
- **History:** `CustomerHistory` rebuilds the timeline from `StoredEvent` JSON. Its `HistoryData` is a static list, so simultaneous history requests can interfere with each other.

The project uses neither MediatR nor AutoMapper. Mapping is hand-written in `Equinox.Application/Extensions`.

### Adding a command or event

- Register every command handler and notification handler by hand in `NativeInjectorBootStrapper` (`Equinox.Infra.CrossCutting.IoC`). Nothing is scanned.
- A new event type also needs a case in the `MessageType` switch in `CustomerHistory`, otherwise it shows as `Unrecognized`.
- `SqlEventStore` writes events with Newtonsoft; `CustomerHistory` reads them back with System.Text.Json into `CustomerHistoryData`, whose properties are all strings. A new event field appears in history only if you add a same-named property there and handle it in the diff loop. A non-string JSON value (number, boolean) mapped to it will fail to deserialize.
- `EquinoxContext` disables change-tracking queries and `AutoDetectChanges`, so persist changes through explicit repository `Add`/`Update`/`Remove` calls.

### Layering

`tests/Equinox.Tests.Architecture` holds the only tests (NetArchTest rules, no behavioral tests):

- `Domain` and `Domain.Core` must not use types from the other layers (`Domain` must not use `Domain.Core` types either, despite the project reference).
- `UI.Web` must not depend on `Equinox.Infra.Data` outside the `Equinox.UI.Web.Configurations` namespace.
- Public classes named `*Repository` need a constructor with parameters; interfaces start with `I`; classes named `Base*` are abstract.

`Application` references `Infra.Data` and uses `IEventStoreRepository` from it directly. `Domain` has a project reference to `Infra.CrossCutting.Bus`, but the architecture test forbids using it.

### Authorization

`[CustomAuthorize("Customers", "Write")]` requires a `Customers` claim whose comma-separated value contains `Write`.

For API calls, get the JWT from `POST /account/enter`. `MapIdentityApi` also exposes `/login`, but its tokens are not JWTs and the default JWT scheme should reject them.

## Database

Provider selection differs per host and per context:

| Context | Web, `Development` | Web, other environments | API, `Development` | API, other environments |
|---|---|---|---|---|
| `EquinoxContext`, `EventStoreSqlContext` | SQLite | SQL Server | SQL Server | SQL Server |
| `EquinoxIdentityContext` | SQLite | SQL Server | SQLite | SQL Server |

- The API applies no migrations or seed. In `Development` its two provider types read the same `DefaultConnection` string, so check that setting before debugging API database errors.
- The web app migrates and seeds on startup in `Development` and `Docker` (user `teste@teste.com` with `Customers = Write,Remove`; see `DbMigrationHelpers`).
- The existing EF migrations were generated for SQLite (`Infra.Data/Migrations` and `Infra.CrossCutting.Identity/Migrations`). `UI.Web/Data/ApplicationDbContext` and its migrations are unused scaffolding.
- `src/Equinox.UI.Web/EquinoxProject.db` is tracked in git; check `git status` after running the web app.

`appsettings*.json` files are blocked from reading by `.claude/settings.json`. Ask the user for any configuration value you need.
