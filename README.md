# Laravel PHP to Laravel Rust Converter

Claude skills for staged, documentation-grounded conversion of Laravel PHP applications to Laravel for Rust.

## Skills

- `laravel-rust-converter`: orchestrates the complete migration.
- `laravel-rust-analysis`: inventories the PHP app and compares it with Laravel Rust/PHP documentation.
- `laravel-rust-plan`: creates an implementation and verification plan.
- `laravel-rust-conversion`: executes the conversion batch-by-batch.

## Claude setup

Copy or link this repository's `.claude/skills/` directory into a Claude Code project, or place these skills in the target Laravel PHP application's `.claude/skills/` directory.

Invoke the converter with a prompt such as:

```text
Use the laravel-rust-converter skill.
Convert this Laravel application to Laravel for Rust.
Create the Rust application in ../my-app-rust.
Do not modify the PHP source.
```

## Generated artifacts

The workflow creates these files in the target project:

- `.laravel-rust-converter/analysis.md`
- `.laravel-rust-converter/plan.md`
- `.laravel-rust-converter/progress.md`

## Authoritative sources

- Rust documentation index: `https://laravel.com/rust/docs`
- Rust installation: `https://laravel.com/rust/docs/installation`
- PHP documentation index: `https://laravel.com/php/docs`
- PHP installation: `https://laravel.com/php/docs/installation`
