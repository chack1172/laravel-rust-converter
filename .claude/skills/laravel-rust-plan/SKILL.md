---
name: laravel-rust-plan
description: Design the implementation plan for converting a Laravel PHP application to Laravel for Rust. Use after laravel-rust-analysis.
---

# Laravel Rust Conversion Plan

Create `.laravel-rust-converter/plan.md` from the completed analysis. This is an implementation plan, not an exploratory report.

## Planning rules

- Prefer parity at observable behavior and API boundaries, not one-to-one PHP syntax.
- Choose Rust ownership and async patterns idiomatically; do not use PHP-style mutable state.
- Preserve database semantics and migration order.
- Preserve the frontend build unless a frontend rewrite is explicitly required.
- Separate framework conversion from feature redesign.
- Create compileable and testable batches.
- Put risky packages and authentication first behind design records, or isolate them as blockers.

## Plan structure

```markdown
# Laravel PHP to Rust Conversion Plan

## Conversion strategy
## Destination layout
## Mapping decisions
## Implementation batches
### Batch 1: scaffold and configuration
### Batch 2: database
### Batch 3: models and relationships
### Batch 4: routing and handlers
### Batch 5: auth and authorization
### Batch 6: jobs, events, scheduling
### Batch 7: frontend integration
### Batch 8: tests and verification

## Per-file migration table
| Source PHP | Target Rust/type | Behavior to preserve | Rust docs | Test |

## Dependencies
## Secret and environment migration
## Package replacements
## Deferred work
## Acceptance criteria
## Rollback and review
```

## Batch requirements

Each batch must include:

- exact files or modules to add or replace
- source files and Laravel docs reviewed
- implementation steps
- test or compile command
- observable acceptance criteria
- stop condition if the batch reveals a mismatch

## Rust scaffold

The plan must account for the Rust Laravel application layout and startup flow:

- Cargo workspace and package name
- `laravel-rust` features
- `src/app.rs` application configuration
- routes and handlers
- configuration sections and environment variables
- database feature and migrations
- queue worker and scheduled tasks
- frontend assets and Inertia or views
- console commands

Read the bundled `<docs>/installation.md`, `<docs>/development.md`, `<docs>/structure.md`, and `<docs>/configuration.md`, plus the destination's `AGENTS.md` and `.agents/skills/`, before finalizing the scaffold decisions. Use the build and test commands recorded in `.laravel-rust-converter/preflight.md` (native or Docker) for every verification gate.

## Verification gates

For each batch, define at least:

- a build or type-check gate
- a focused test
- an integration or HTTP behavior check
- route/config parity evidence

Do not schedule a batch that cannot be verified independently.
