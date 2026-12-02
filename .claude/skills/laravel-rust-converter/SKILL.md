---
name: laravel-rust-converter
description: Convert an existing Laravel PHP application to Laravel for Rust. Use for an end-to-end PHP-to-Rust migration, including preflight, discovery, a documented plan, implementation, and verification.
---

# Laravel PHP to Laravel Rust Converter

Use this skill for the complete conversion workflow. It orchestrates the four specialized skills in order:

1. `laravel-rust-preflight`
2. `laravel-rust-analysis`
3. `laravel-rust-plan`
4. `laravel-rust-conversion`

Run each phase before editing or moving to the next phase. Do not invent Laravel Rust APIs. Laravel Rust is beta and APIs can differ from Laravel PHP, so the documentation bundled with the installed framework version is authoritative.

## Required inputs

Determine the source and destination:

- Source PHP Laravel root: supplied by the user or the current repository root.
- Destination Rust Laravel root: by default a sibling directory named `<php-project>-rust`.
- If no destination is supplied and conversion would modify the source, ask before proceeding.

The preflight skill creates the destination from the Laravel Rust scaffold and proves it builds.

## Documentation sources

Before any implementation decision, read the relevant documentation pair in the precedence order set by `laravel-rust-preflight`:

1. Bundled Rust docs for the installed version: `<docs>/<slug>.md`, index `<docs>/documentation.md`. `<docs>` is recorded in `.laravel-rust-converter/preflight.md`.
2. The destination's `AGENTS.md` and `.agents/skills/` for project conventions and verification commands.
3. Web Rust docs (`https://laravel.com/rust/docs/0.x/<slug>.md`) only for topics missing from the bundled docs; on conflict, the bundled docs win.
4. PHP docs: `https://laravel.com/php/docs/13.x/<slug>.md` (index `https://laravel.com/php/docs`).

The bundled `documentation.md` is the canonical inventory of Rust topics. For every source feature found during analysis, read both the PHP feature page and the corresponding Rust feature page. At minimum, start with installation, structure, configuration, lifecycle, routing, handlers, requests, responses, middleware, validation, database, migrations, models, relationships, auth, authorization, queues, events, console, mail, cache, filesystem, and testing.

Do not translate PHP docs literally. PHP and Rust have different types, lifecycles, dependency injection, and concurrency models. Record behavioral and API differences in the analysis and plan.

## Execution

1. Invoke the `laravel-rust-preflight` skill. Require `.laravel-rust-converter/preflight.md` to record a working build route and the docs path.
2. Invoke the `laravel-rust-analysis` skill.
3. Require `.laravel-rust-converter/analysis.md` to exist and contain no unresolved red lines.
4. Invoke the `laravel-rust-plan` skill.
5. Present or preserve the plan and require `.laravel-rust-converter/plan.md` to describe implementation batches and acceptance criteria.
6. Invoke the `laravel-rust-conversion` skill.
7. Return a migration report listing completed work, exclusions, risks, and exact verification commands.

## Stop conditions

Stop and report rather than guessing when:

- The source PHP app is not identifiable.
- The untouched scaffold does not build natively or in the Docker fallback.
- The source has package/platform behavior unsupported or undocumented in Laravel Rust.
- A database schema or migration cannot be translated without semantic loss.
- Authentication depends on a PHP-only guard or package.
- Existing tests depend on unavailable Laravel Rust features.
- The `laravel-rust` version in `Cargo.lock` changes between discovery and implementation, making the mapping stale.

## Safety

- Never expose `.env` values or secrets in artifacts or responses.
- Preserve PHP source unchanged unless the user explicitly requests a source-and-destination migration in place.
- Keep source assets and configuration separate from Rust source names.
- Do not delete or overwrite files without a targeted, explicit backup.
- Prefer incremental compiled batches over an all-at-once rewrite.
