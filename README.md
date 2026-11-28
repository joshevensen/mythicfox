# Mythic Fox

[![CI](https://github.com/joshevensen/mythicfox/actions/workflows/ci.yml/badge.svg)](https://github.com/joshevensen/mythicfox/actions/workflows/ci.yml)

Mythic Fox Games is my trading card game (TCG) business, and this app serves two roles:

1. **Business website** — the public-facing site for Mythic Fox Games (homepage, sell-to-us, privacy, and terms pages).
2. **TCG trading operations tool** — a private, single-operator admin I use to run the business day to day: importing TCGPlayer orders from CSV/PDF exports, managing the card catalog, inventory, and pricing, and rendering packing slips.

See [docs/saas-design.md](docs/saas-design.md) for the full design.

## Local development

Requirements:

- PHP 8.3 + Composer
- Node 20+
- PostgreSQL 15+ (recommended: [DBngin](https://dbngin.com/) on macOS)

Setup:

```sh
composer install
npm ci
cp .env.example .env
php artisan key:generate
```

Create the dev and test databases (defaults to `postgres` user, no password):

```sh
createdb -h 127.0.0.1 -U postgres mythicfox
createdb -h 127.0.0.1 -U postgres mythicfox_test
php artisan migrate
```

Run the dev stack (server + queue + logs + Vite):

```sh
composer dev
```

## Tests

```sh
composer test
```

Pest runs against the `mythicfox_test` database (configured in [phpunit.xml](phpunit.xml)).
