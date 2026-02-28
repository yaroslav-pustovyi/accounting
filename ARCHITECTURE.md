# Accounting Application

## Overview

A web-based accounting application built with **Symfony 6.3** (PHP 8.1+). The project is in its early stage — framework infrastructure is fully configured but no domain-specific business logic has been implemented yet.

## Tech Stack

- **Framework**: Symfony 6.3
- **Admin Panel**: EasyAdmin Bundle 4.8
- **ORM**: Doctrine 2.17 (attribute-based mapping)
- **Database**: PostgreSQL 15 (via Docker)
- **Templates**: Twig 3.0
- **Testing**: PHPUnit 9.5
- **Async Messaging**: Symfony Messenger (Doctrine transport)
- **Email/Notifications**: Symfony Mailer & Notifier

## Project Structure

```
├── bin/                    # CLI scripts (console, phpunit)
├── config/                 # Symfony configuration (YAML)
│   ├── packages/           # Bundle configs (doctrine, security, cache, etc.)
│   ├── routes/             # Route definitions
│   ├── bundles.php         # Registered bundles
│   └── services.yaml       # Service container (auto-wiring)
├── public/                 # Web root
│   └── index.php           # Front controller
├── src/
│   ├── Controller/
│   │   └── Admin/
│   │       └── DashboardController.php  # EasyAdmin dashboard (/admin)
│   ├── Entity/             # Doctrine ORM entities (empty)
│   ├── Repository/         # Doctrine repositories (empty)
│   └── Kernel.php          # Symfony kernel
├── templates/              # Twig templates
├── migrations/             # Doctrine migrations (empty)
├── translations/           # i18n files
├── tests/                  # PHPUnit tests
├── compose.yaml            # Docker Compose (PostgreSQL)
├── composer.json           # PHP dependencies
└── .env                    # Environment variables
```

## Request Flow

```
HTTP Request → public/index.php → Kernel.php → Router → Controller → Twig Response
```

## What's Configured

- **Admin dashboard** at `/admin` (EasyAdmin, no entity CRUDs registered yet)
- **Doctrine ORM** ready for entity creation with attribute mapping
- **Security** framework with in-memory user provider (development placeholder)
- **Logging** via Monolog (stream-based, per-environment)
- **Caching** via filesystem adapter
- **Messenger** for async job processing (Doctrine transport)
- **Mailer & Notifier** for email and chat/SMS notifications
- **Docker** environment with PostgreSQL 15

## What Needs to Be Built

- Entity models (accounts, transactions, invoices, etc.)
- Database migrations
- CRUD controllers or EasyAdmin entity cruds
- Business logic and accounting workflows
- User authentication and authorization
- User-facing routes and templates

## Development

### Prerequisites

- PHP 8.1+
- Composer
- Docker (for PostgreSQL)

### Setup

```bash
composer install
docker compose up -d       # Start PostgreSQL
bin/console doctrine:migrations:migrate
```

### Running

```bash
symfony server:start       # or php -S localhost:8000 -t public/
```

### Testing

```bash
bin/phpunit
```
