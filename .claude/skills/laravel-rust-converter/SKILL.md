---
name: laravel-rust-converter
description: Convert an existing Laravel PHP application to Laravel for Rust. Use for an end-to-end PHP-to-Rust migration, including discovery, a documented plan, implementation, and verification.
---

# Laravel PHP to Laravel Rust Converter

Use this skill for the complete conversion workflow. It orchestrates the three specialized skills in order:

1. `laravel-rust-analysis`
2. `laravel-rust-plan`
3. `laravel-rust-conversion`

Run each phase before editing or moving to the next phase. Do not invent Laravel Rust APIs. Laravel Rust is beta and APIs can differ from Laravel PHP, so live Laravel documentation is authoritative.

## Required inputs

Determine the source and destination:

- Source PHP Laravel root: supplied by the user or the current repository root.
- Destination Rust Laravel root: by default a sibling directory named `<php-project>-rust`.
- If no destination is supplied and conversion would modify the source, ask before proceeding.

Create the destination from the Laravel Rust scaffold only after the analysis skill has found the source framework version and database type.

## Documentation sources

Before any implementation decision, fetch and read the relevant live documentation pair:

- PHP index: `https://laravel.com/php/docs`
- Rust index: `https://laravel.com/rust/docs`
- Rust page Markdown: `https://laravel.com/rust/docs/0.x/<slug>.md`
- PHP 13.x page Markdown: `https://laravel.com/php/docs/13.x/<slug>.md`

The Rust documentation index is the canonical inventory of Rust topics. For every source feature found during analysis, read both the PHP feature page and the corresponding Rust feature page. At minimum, start with installation, structure, configuration, lifecycle, routing, handlers, requests, responses, middleware, validation, database, migrations, models, relationships, auth, authorization, queues, events, console, mail, cache, filesystem, and testing.

Do not translate PHP docs literally. PHP and Rust have different types, lifecycles, dependency injection, and concurrency models. Record behavioral and API differences in the analysis and plan.

## Execution

1. Invoke the `laravel-rust-analysis` skill.
2. Require `.laravel-rust-converter/analysis.md` to exist and contain no unresolved red lines.
3. Invoke the `laravel-rust-plan` skill.
4. Present or preserve the plan and require `.laravel-rust-converter/plan.md` to describe implementation batches and acceptance criteria.
5. Invoke the `laravel-rust-conversion` skill.
6. Return a migration report listing completed work, exclusions, risks, and exact verification commands.

## Stop conditions

Stop and report rather than guessing when:

- The source PHP app is not identifiable.
- The source has package/platform behavior unsupported or undocumented in Laravel Rust.
- A database schema or migration cannot be translated without semantic loss.
- Authentication depends on a PHP-only guard or package.
- Existing tests depend on unavailable Laravel Rust features.
- Documentation changes between discovery and implementation make the mapping stale.

## Safety

- Never expose `.env` values or secrets in artifacts or responses.
- Preserve PHP source unchanged unless the user explicitly requests a source-and-destination migration in place.
- Keep source assets and configuration separate from Rust source names.
- Do not delete or overwrite files without a targeted, explicit backup.
- Prefer incremental compiled batches over an all-at-once rewrite.
