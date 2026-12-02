---
name: laravel-rust-conversion
description: Implement a Laravel PHP-to-Laravel-Rust conversion using an approved analysis and plan. Use for staged code conversion and verification.
---

# Laravel Rust Conversion Implementation

Convert the source application according to `.laravel-rust-converter/plan.md` and `.laravel-rust-converter/analysis.md`.

## Preconditions

Require `preflight.md`, `analysis.md` and `plan.md` in `.laravel-rust-converter/`. If any is missing or stale, run the matching skill instead of starting implementation. Treat the analysis and plan as stale when the `laravel-rust` version in `Cargo.lock` differs from the one they were made against.

Before editing:

- confirm source and destination roots
- verify source files are not being overwritten without a backup
- inspect the exact Rust API in the bundled docs (`<docs>/<slug>.md`), following the precedence in `laravel-rust-preflight`
- follow the destination's `AGENTS.md` and the `.agents/skills/` skill for the area being converted
- preserve existing frontend source unless the plan says otherwise

## Implementation workflow

Work in plan batches. After every batch:

1. format the Rust code
2. run the build or narrow test command recorded in the preflight artifact (native or Docker)
3. fix only failures caused by that batch
4. update `.laravel-rust-converter/progress.md`
5. add or update a migration checklist item
6. stop if a blocker is discovered

Use existing repository patterns and package versions. Do not add dependencies only to mirror PHP syntax.

## Conversion areas

### Scaffold and configuration

- create or repair the Rust Laravel application
- preserve environment variable names only when semantically appropriate
- derive configuration sections with the Rust framework
- enable only required Cargo features
- register providers explicitly

Read installation, structure, configuration, environment, lifecycle, prelude, and development docs.

### Routes and handlers

- recreate HTTP methods and route names
- preserve middleware, parameter constraints, groups, prefixes, and subdomain behavior
- translate controllers to handlers or modules according to Rust conventions
- preserve JSON/HTML redirects, status codes, headers, and cookies
- preserve route model binding behavior or document changes

Read routing, handlers, requests, responses, middleware, URLs, sessions, cookies, CSRF, and errors docs.

### Database and models

- port migrations without pretending a schema dump is authoritative
- preserve nullable fields, indexes, constraints, foreign keys, defaults, and enum semantics
- port relationships and query behavior
- preserve transaction and locking behavior
- replace N+1-prone Eloquent patterns only where a Rust-native equivalent changes no result
- port seeds and factories

Read database, queries, pagination, schema, migrations, seeding, Redis, models, relationships, factories, and search docs.

### Authentication and authorization

- inspect guards, providers, sessions, remember tokens, sanctum/passport/socialite behavior
- map only to documented Laravel Rust equivalents
- preserve role and policy semantics
- add focused auth tests
- never weaken authorization during conversion

Read authentication, authorization, verification, passwords, encryption, hashing, social login, sessions, and middleware docs.

### Jobs, events, schedules, and console

- preserve queue names, retries, backoff, uniqueness, and serialization decisions
- preserve event fan-out and listener failures
- preserve cron or tick semantics
- port Artisan commands and argument/option behavior

Read queues, events, scheduling, tasks, concurrency, console, broadcasting, and broadcasting-related PHP/Rust docs.

### Frontend

- retain Blade behavior by translating to Rust views/templates only when required
- for Inertia, preserve page names, props, shared props, and route behavior
- retain React/Vue/Svelte source where it already exists
- preserve asset paths and Vite integration
- check SSR separately if enabled

Read inertia, views, templates, head, and the matching PHP frontend/Vite/Blade docs.

### Communication and utilities

- port mail, notifications, filesystem, HTTP client, cache, files, dates, strings, and feature flags only from the bundled docs
- replace PHP package calls with Rust crates only after checking licensing and API compatibility
- preserve external side effects and idempotency

## Testing

Build a conversion test suite that verifies:

- route inventory and HTTP status parity
- authentication and authorization boundaries
- validation and error payload parity
- database migrations and representative model behavior
- queue and event behavior
- scheduled tasks or ticks
- frontend rendering or page props
- CLI commands
- `.env.example` variable coverage
- production build

Prefer Laravel Rust testing APIs and Rust test frameworks. Do not translate PHPUnit syntax mechanically if the Rust framework offers native helpers.

## Progress artifact

Maintain `.laravel-rust-converter/progress.md`:

```markdown
# Conversion progress

## Completed
## Modified files
## Tests run
## Deviations from plan
## Remaining blockers
## Verification summary
```

## Final report

Report:

- destination root
- number and category of source items converted
- `laravel-rust` version and documentation pages verified
- test/build commands run
- known differences
- unsupported features
- package substitutions
- remaining TODOs
- migration or deployment steps not executed
