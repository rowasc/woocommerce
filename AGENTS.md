# AGENTS.md

## Overview

WooCommerce is an open-source WordPress e-commerce plugin. This monorepo contains the core plugin, JS packages, and development tooling.

## Tech Stack

- **Backend**: PHP 7.4+ (WordPress plugin, PSR-4 in `src/`, legacy in `includes/`)
- **Frontend**: React 18, TypeScript 5.7, Webpack 5
- **Testing**: PHPUnit 9.6 (Docker/wp-env), Jest 29.5, Playwright (E2E)
- **Package manager**: pnpm 9.15 (monorepo workspaces)
- **Static analysis**: PHPStan 2.x, ESLint 8.x, Stylelint 14.x
- **CI**: GitHub Actions

## Commands

All commands run from `plugins/woocommerce/` unless noted otherwise.

| Command | Description |
|---------|-------------|
| `pnpm test:php:env -- --filter TestClassName` | Run specific PHP test class (Docker required) |
| `pnpm run test:js -- file.test.tsx` | Run specific JS test |
| `pnpm lint:php:changes` | Lint changed PHP files |
| `pnpm lint:php:fix -- path/to/file.php` | Auto-fix PHP lint issues |
| `npx eslint --fix path/to/file.tsx` | Auto-fix JS/TS lint (specific files only) |
| `pnpm run ts:check` | TypeScript type checking |
| `composer exec -- phpstan analyse path/to/File.php --memory-limit=2G` | PHPStan on specific file |
| `pnpm run build` | Production build (all deps) |
| `pnpm env:dev` | Start WordPress dev environment (Docker) |
| `pnpm --filter=@woocommerce/plugin-woocommerce changelog add` | Add changelog entry |

Root-level (from repo root):

| Command | Description |
|---------|-------------|
| `pnpm install` | Install all dependencies |
| `pnpm -r build` | Build all packages |
| `pnpm -r test` | Run all tests |

## Setup

```bash
pnpm install                    # Install JS + PHP dependencies
cd plugins/woocommerce
pnpm env:dev                    # Start Docker WordPress environment
pnpm test:php:env -- --filter SomeTest  # Verify tests work
```

Requires: Node.js ^20.11.1, pnpm 9.x, Docker (for PHP tests and wp-env).

## Entry Points

- `plugins/woocommerce/woocommerce.php` — main plugin bootstrap
- `plugins/woocommerce/includes/class-woocommerce.php` — core plugin class, version number
- `plugins/woocommerce/src/Internal/` — modern PHP code (DI container, PSR-4)
- `plugins/woocommerce/client/admin/` — React admin app
- `packages/js/` — shared JS packages (data stores, components)

## Architecture

WordPress plugin using two PHP code styles:

- `src/` — modern PHP: PSR-4 autoloading, dependency injection via `init()`, namespace `Automattic\WooCommerce\Internal\*`
- `includes/` — legacy WordPress patterns, global state. Minimize changes here.

Frontend is a React/TypeScript SPA in `client/admin/`, bundled with Webpack. Data layer lives in `packages/js/data/` (WordPress data stores).

Monorepo managed by pnpm workspaces. Multiple packages under `packages/js/` and `packages/php/`.

## Constraints

- PHP 7.4+ compatibility required
- Node.js ^20.11.1
- New backend code goes in `src/Internal/` (never standalone functions, always class methods)
- `includes/` changes should be minimal
- Tests require Docker environment (wp-env)
- Every PR needs changelog entries per affected package (`pnpm --filter=<pkg> changelog add`)
- Lint only changed files, never the entire codebase

## Gotchas

- **Two PHP styles**: `src/` (modern, DI) vs `includes/` (legacy, globals) is intentional. Don't try to unify them.
- **Interactivity API stores are private**: `lock: true` means removing/changing store state is NOT a breaking change.
- **ESLint pnpm scripts lint everything**: Use `npx eslint --fix path/to/file` directly for per-file linting. The pnpm wrapper ignores file arguments.
- **PHPStan baseline**: If your fix resolves a baselined error, remove the entry from `phpstan-baseline.neon`.
- **Changelog is mandatory**: CI blocks PRs without changelog entries. Run `pnpm --filter=<pkg> changelog add` before creating PRs.
- **Unused closure params**: PHPCS requires `unset($param)` for unused but required parameters in callbacks.

## Skills

The `.ai/skills/` directory contains procedural HOW-TO guides for common tasks:

- **`woocommerce-backend-dev`** — Backend PHP conventions and unit tests. **Read before writing any PHP tests.**
- **`woocommerce-dev-cycle`** — Testing and linting workflows (PHP, JS, markdown)
- **`woocommerce-code-review`** — Code review standards and critical violations
- **`woocommerce-copy-guidelines`** — UI text standards (sentence case rules)
- **`woocommerce-markdown`** — Markdown writing and editing guidelines
- **`woocommerce-git`** — Git and GitHub operations
- **`woocommerce-email-editor`** — Email editor development setup and Mailpit configuration

## Development Workflow

1. Make code changes
2. Run relevant tests (see `woocommerce-dev-cycle` skill)
3. Run linting (see `woocommerce-dev-cycle` skill)
4. Run PHPStan for PHP changes
5. Commit only after tests pass and all checks are clean
6. Create changelog entries for each affected package
7. Create PR only after changelog entries exist

### Pre-commit Checks

Before committing PHP changes:

```sh
# Lint changed PHP files
pnpm --filter=@woocommerce/plugin-woocommerce lint:php:changes

# Run PHPStan on modified files (from plugins/woocommerce directory)
composer exec -- phpstan analyse path/to/modified/File.php --memory-limit=2G
```

### Pull Request Template

Always use the template from `.github/PULL_REQUEST_TEMPLATE.md`. Every PR needs changelog entries per affected package. For bug fixes, reference the introducing PR: `Bug introduced in PR #XXXXX.`

## Ignore

```
node_modules/
vendor/
build/
dist/
assets/client/
.wireit/
coverage/
.env*
```
