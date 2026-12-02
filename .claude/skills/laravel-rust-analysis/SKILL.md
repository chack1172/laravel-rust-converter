---
name: laravel-rust-analysis
description: Analyze a Laravel PHP application and Laravel Rust documentation for a safe PHP-to-Rust conversion. Use before planning or modifying code.
---

# Laravel Rust Conversion Analysis

Perform a read-only inventory of the source application and the required documentation. Produce `.laravel-rust-converter/analysis.md`.

Require `.laravel-rust-converter/preflight.md`. If it is missing or records no working build route, run `laravel-rust-preflight` first.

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

Follow the documentation precedence in `laravel-rust-preflight`. Rust pages below are in the bundled `<docs>` directory recorded in the preflight artifact; PHP pages are relative to `https://laravel.com`. Apply the conventions from the destination's `AGENTS.md` and `.agents/skills/` when choosing Rust equivalents.

Start with these Rust/PHP pairs:

| Rust feature | Rust doc | PHP doc |
|---|---|---|
| Installation/scaffold | `<docs>/installation.md` | `/php/docs/13.x/installation.md` |
| Structure | `<docs>/structure.md` | `/php/docs/13.x/structure.md` |
| Configuration | `<docs>/configuration.md` | `/php/docs/13.x/configuration.md` |
| Routing | `<docs>/routing.md` | `/php/docs/13.x/routing.md` |
| Handlers and requests | `<docs>/handlers.md`, `<docs>/requests.md` | `/php/docs/13.x/controllers.md`, `requests.md` |
| Responses | `<docs>/responses.md` | `/php/docs/13.x/responses.md` |
| Middleware | `<docs>/middleware.md` | `/php/docs/13.x/middleware.md` |
| Validation | `<docs>/validation.md` | `/php/docs/13.x/validation.md` |
| Database and migrations | `<docs>/database.md`, `<docs>/migrations.md` | `/php/docs/13.x/database.md`, `migrations.md` |
| Models and relationships | `<docs>/models.md`, `<docs>/model-relationships.md` | `/php/docs/13.x/eloquent.md`, `eloquent-relationships.md` |
| Auth and authorization | `<docs>/authentication.md`, `<docs>/authorization.md` | `/php/docs/13.x/authentication.md`, `authorization.md` |
| Queues | `<docs>/queues.md` | `/php/docs/13.x/queues.md` |
| Console | `<docs>/console.md` | `/php/docs/13.x/artisan.md` |
| Testing | `<docs>/testing.md` | `/php/docs/13.x/testing.md` |

Add every additional Rust/PHP pair found in `<docs>/documentation.md` that the source uses.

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

The mapping matrix must cite the bundled Laravel Rust page and the Laravel PHP page for each mapped feature. Record the `laravel-rust` version the analysis was made against.

## 5. Baseline evidence

Capture, without modifying source:

- PHP and Composer versions
- test commands and baseline results
- route list if available
- migration status if a database is available
- build status
- exact source commit or snapshot identifier if in a Git repository

Do not run destructive database or deployment commands.
