# Uzima architecture

Uzima is a JavaFX desktop app with an embedded H2 database (or MySQL 8). The code is split into layers with one-way dependencies; `ArchitectureTest` fails the build if the domain or pricing code imports an outer layer, or if money code uses floating point.

## Layers

```mermaid
flowchart TB
    subgraph UI["ui: JavaFX views and view models"]
        Flow[AppFlow: first run, sign-in, shell]
        Shell[shell: AppShell, Navigator, Destination]
        Screens[clients, quote, auth, component]
    end
    subgraph App["app: Launcher, UzimaApp, CompositionRoot, AppConfig"]
    end
    subgraph Service["service: AuthService, ClientService, JobService, PaymentService, CatalogService, AuditLog"]
    end
    subgraph Core["domain and pricing: pure Java, BigDecimal money"]
    end
    subgraph Persistence["persistence: JDBC repositories, Flyway migrations V1 and V2"]
    end
    App --> UI
    App --> Service
    App --> Persistence
    UI --> Service
    Service --> Core
    Persistence --> Service
    Persistence --> Core
```

- `CompositionRoot` opens the database, runs migrations and builds the services. It is the only place that knows the concrete repositories.
- `Backend` runs service calls off the JavaFX thread and hands results back on it.
- Pages never refer to each other directly. They call the `Pages` interface ("open client 12", "new quote for client 12"), and the shell's `Navigator` opens sidebar pages or pushes detail pages.

## Sign-in and permissions

```mermaid
sequenceDiagram
    participant U as User
    participant F as AppFlow
    participant A as AuthService
    F->>A: needsAdministrator()
    alt first run
        F->>U: FirstRunView (create administrator)
    else
        F->>U: LoginView
        U->>F: username, password
        F->>A: login (bcrypt, lockout after repeated failures)
        A-->>F: LoginResult.Success(user)
    end
    F->>U: AppShell with the destinations the user's role may see
```

Service methods that change data check the signed-in user's `Permission` (for example `EDIT_CLIENTS`, `CREATE_JOBS`, `RECORD_PAYMENTS`), so a hidden button is never the only control. Changes are written to the audit log.

## What the launcher wires today

`UzimaApp.start` builds `AppFlow` with an **empty destination list**, so after sign-in the shell has no pages in its sidebar. The client register, client detail and quote editor exist and are exercised against real services by the TestFX suite, which supplies its own `Pages` implementations (`ClientsTestPages`, `RecordingPages`).

Wiring them into the launcher needs three things:

1. An `AppPages` class implementing `Pages`: `clients()` opens the `clients` destination, `client(id)` calls `ClientDetailPage.show`, `newJob` and `editJob` push a `JobEditorPage`.
2. A `Destination` list in `UzimaApp`: at least `clients`, with the permission that should gate it.
3. Jobs and payments pages, because `Pages.jobs()` and `Pages.job(id)` are called from the client detail page and the quote editor after a save. Without them, those links would do nothing.

Step 3 is real feature work and the permission for each destination is a product decision, so this has been left for the Phase 3 integration work rather than wired partially.

## Testing

| Layer | How it is tested |
|---|---|
| domain, pricing | Plain JUnit, including VAT and depth-band pricing |
| service | JUnit against fakes and H2 |
| persistence | JDBC repositories against H2 and MySQL (Testcontainers in CI) |
| ui | TestFX, including a keyboard-only navigation regression gate and a stress workflow |
| architecture | `ArchitectureTest` (dependency direction, no floating-point money) |
