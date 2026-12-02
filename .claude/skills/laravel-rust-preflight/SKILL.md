---
name: laravel-rust-preflight
description: Verify the toolchain, scaffold the Laravel Rust destination, and locate the version-matched framework docs and agent skills before a PHP-to-Rust conversion. Use before laravel-rust-analysis.
---

# Laravel Rust Conversion Preflight

Prove the environment can build a Laravel Rust application and locate the documentation that matches the installed framework version. Produce `.laravel-rust-converter/preflight.md`. Do not touch the PHP source.

## 1. Confirm roots

- Source PHP Laravel root: supplied by the user or the current repository root.
- Destination Rust Laravel root: by default a sibling directory named `<php-project>-rust`.
- If the destination already exists and is not empty, stop and ask.

## 2. Check the toolchain

Read the installation guide once from the web (`https://laravel.com/rust/docs/installation`): it is the only page needed before the bundled docs exist. Take version requirements from it, not from memory.

Check and record each item. Report failures instead of working around them silently.

| Check | How | Typical failure |
|---|---|---|
| Rust version | `rustc --version`, `cargo --version` against the documented minimum | Toolchain too old: suggest `rustup update` |
| Rust host and linker | `rustup show` | On Windows, a `*-pc-windows-gnu` toolchain without a linker, or MSVC without the C++ build tools |
| Node.js and npm | `node --version`, `npm --version`, both resolvable from the shell the CLI runs in | npm not on `PATH` for the CLI process |
| Git | `git --version` | Missing |
| Laravel CLI | Which `laravel` binary resolves first, and whether it can create Rust applications (see the installation guide's PATH conflict section) | Herd or Composer installer shadowing the Laravel CLI |
| Docker | `docker version` | Not installed or daemon not running; only needed as a fallback |
| Database | Server for the source's database type is reachable, or can run in Docker | No local server for tests |

Detect the source database type from `.env.example` and `config/database.php` only (never read `.env`).

## 3. Scaffold and build

1. Create the destination with the Laravel CLI, following the installation guide. Choose the database matching the source.
2. Run `cargo build` on the untouched scaffold. A clean scaffold that fails to build is an environment problem, not a conversion problem.
3. If the native build fails and the fix is a machine change (install build tools, switch toolchain, fix `PATH`), stop and tell the user what to change.
4. Fallback: build in a Rust Docker container instead.
   - Pin the image to a version satisfying the documented minimum (never `latest`).
   - Mount the destination and a named volume for the Cargo registry and target cache.
   - Record the exact `docker run` command; later phases use it for every build and test.

Do not continue to analysis until the scaffold builds by one of these routes.

## 4. Locate version-matched docs and agent skills

The scaffold ships its own agent guidance, and the `laravel-rust` crate bundles the Markdown docs for the exact version in `Cargo.lock`.

1. Find the docs directory:
   - preferred: run `.agents/skills/writing-laravel-rust-apps/scripts/docs-path.sh` from the destination root. It is a POSIX `sh` script that pipes `cargo metadata` into `python3`, so it needs both (on Windows: Git Bash plus a `python3` on `PATH`);
   - fallback when the script cannot run: do what it does by hand. Run `cargo metadata --format-version 1 --offline` (drop `--offline` if it fails) in the destination, find the package named `laravel-rust`, and use the `docs/` directory next to its `manifest_path`. In the Docker build route, run it inside the container and map the path back to the cache volume.
2. Read `<docs>/documentation.md` (the index) and record the `laravel-rust` version from `Cargo.lock`.
3. Read the destination's `AGENTS.md` (`CLAUDE.md` only imports it) and every `.agents/skills/*/SKILL.md`. Note the conventions they set (layout, handler style, testing) and copy the `## Commands` section of `AGENTS.md` (test, clippy, fmt, frontend check and build) into the preflight artifact; later phases use those commands as their verification gates.
4. The shipped guidance assumes the default Inertia + React frontend. Where the source uses another frontend, the plan's frontend decision overrides the `inertia-frontend` skill.

## 5. Documentation precedence

Every later phase uses this order:

1. Bundled docs at `<docs>/<slug>.md` for Laravel Rust APIs.
2. Destination `AGENTS.md` and `.agents/skills/` for project conventions and verification commands.
3. `https://laravel.com/rust/docs` only when a topic is missing from the bundled docs. If the web and bundled docs disagree, the bundled docs win: they match the installed code.
4. `https://laravel.com/php/docs/13.x/<slug>.md` for the PHP side (match the source's major version when it differs).

## 6. Produce the preflight artifact

Write `.laravel-rust-converter/preflight.md`:

```markdown
# Preflight

## Roots
## Toolchain
| Tool | Version / result | Status |
## Build route
Native or Docker, with the exact build command and the verification commands from AGENTS.md.
## Framework version and docs path
## Agent guidance found
AGENTS.md summary and list of .agents/skills.
## Database for tests
## Blockers
```

Never write secrets or `.env` values into the artifact.
