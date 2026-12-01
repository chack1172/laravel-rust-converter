---
name: laravel-rust-analysis
description: Analyze a Laravel PHP application and Laravel Rust documentation for a safe PHP-to-Rust conversion. Use before planning or modifying code.
---

# Laravel Rust Conversion Analysis

Perform a read-only inventory of the source application and the required documentation. Produce `.laravel-rust-converter/analysis.md`.

## 1. Confirm the source

Inspect:

- `composer.json`, lockfile, framework version, PHP version
- `artisan`, `bootstrap/app.php`, `routes/`, `app/`
- `config/`, `database/`, `resources/`, `tests/`
- `.env.example`, package manifests, public assets
- frontend framework and build configuration
- custom service providers, middleware, policies, guards, commands
- third-party packages and Composer plugins

Classify every result as supported, adapted, blocked, or needs research.

## 2. Read official documentation

Start with these Rust/PHP pairs:

| Rust feature | Rust doc | PHP doc |
|---|---|---|
| Installation/scaffold | `/rust/docs/0.x/installation.md` | `/php/docs/13.x/installation.md` |
| Structure | `/rust/docs/0.x/structure.md` | `/php/docs/13.x/structure.md` |
| Configuration | `/rust/docs/0.x/configuration.md` | `/php/docs/13.x/configuration.md` |
| Routing | `/rust/docs/0.x/routing.md` | `/php/docs/13.x/routing.md` |
| Handlers and requests | `/rust/docs/0.x/handlers.md`, `requests.md` | `/php/docs/13.x/controllers.md`, `requests.md` |
| Responses | `/rust/docs/0.x/responses.md` | `/php/docs/13.x/responses.md` |
| Middleware | `/rust/docs/0.x/middleware.md` | `/php/docs/13.x/middleware.md` |
| Validation | `/rust/docs/0.x/validation.md` | `/php/docs/13.x/validation.md` |
| Database and migrations | `/rust/docs/0.x/database.md`, `migrations.md` | `/php/docs/13.x/database.md`, `migrations.md` |
| Models and relationships | `/rust/docs/0.x/models.md`, `model-relationships.md` | `/php/docs/13.x/eloquent.md`, `eloquent-relationships.md` |
| Auth and authorization | `/rust/docs/0.x/authentication.md`, `authorization.md` | `/php/docs/13.x/authentication.md`, `authorization.md` |
| Queues | `/rust/docs/0.x/queues.md` | `/php/docs/13.x/queues.md` |
| Console | `/rust/docs/0.x/console.md` | `/php/docs/13.x/artisan.md` |
| Testing | `/rust/docs/0.x/testing.md` | `/php/docs/13.x/testing.md` |

Add every additional Rust/PHP pair found in the Rust documentation index that the source uses.

## 3. Build inventories

Document:

- route and endpoint inventory
- controller and action inventory
- request/response and validation inventory
- middleware stack and custom middleware
- Eloquent model and relationship inventory
- migration inventory
- seeders and factories
- jobs and scheduled tasks
- events and listeners
- policies, gates, guards, and authentication flows
- mail, notifications, broadcasts, queues, cache, filesystem
- Blade/Inertia/Vue/React views and component boundaries
- environment variables and configuration sections
- package dependencies and PHP-specific behavior
- test suites and fixtures
- deployment and process assumptions

## 4. Produce the analysis artifact

Write `.laravel-rust-converter/analysis.md` with:

```markdown
# Laravel PHP to Rust Analysis

## Source summary
## Target summary
## Rust/PHP documentation reviewed
## Feature inventory
## Rust mapping matrix
| PHP feature | PHP behavior | Rust equivalent | Confidence | Notes |

## Package assessment
## Data and migration assessment
## Auth assessment
## Frontend assessment
## Test baseline
## Unknowns and blockers
## Red lines
```

The mapping matrix must link Laravel Rust and Laravel PHP documentation for each mapped feature.

## 5. Baseline evidence

Capture, without modifying source:

- PHP and Composer versions
- test commands and baseline results
- route list if available
- migration status if a database is available
- build status
- exact source commit or snapshot identifier if in a Git repository

Do not run destructive database or deployment commands.
