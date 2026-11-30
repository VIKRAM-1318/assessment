# BuzzBazaar — Classifieds & Services Marketplace

> **Stack:** PHP 8.3+, Laravel 11, SQLite/MySQL, Tailwind CSS, PHPUnit  
> **Coverage:** Pan-India — all 36 States & Union Territories, 300+ cities

---

## Overview

BuzzBazaar is a production-grade online classifieds and services marketplace built on Laravel 11 MVC. Users can post and browse listings across physical products (vehicles, electronics, real estate, furniture) and professional services (web development, tutoring, marketing) with city-level and category-level filtering throughout India.

---

## Architecture

```mermaid
flowchart LR
    Browser["Browser / Mobile"]
    subgraph Laravel["Laravel 11 Application"]
        Router["routes/web.php"]
        Auth["AuthController"]
        Listings["ListingController"]
        Models["Eloquent Models\n(User, Listing, Category, Subcategory)"]
        Views["Blade Views\n+ Tailwind CSS"]
    end
    DB[(SQLite / MySQL)]
    Browser --> Router
    Router --> Auth
    Router --> Listings
    Auth --> Models
    Listings --> Models
    Models --> DB
    Listings --> Views
    Auth --> Views
    Views --> Browser
```

---

## Data Model

```mermaid
erDiagram
    USERS {
        int id PK
        string name
        string email
        string password
        timestamp email_verified_at
        string remember_token
    }
    LISTINGS {
        int id PK
        int user_id FK
        string listing_type
        string name
        text detail
        decimal price
        int category_id FK
        int subcategory_id FK
        string country
        string state
        string city
        string area
        timestamp created_at
    }
    CATEGORIES {
        int id PK
        string name
        string slug
    }
    SUBCATEGORIES {
        int id PK
        int category_id FK
        string name
        string slug
    }
    USERS ||--o{ LISTINGS : "posts"
    CATEGORIES ||--o{ LISTINGS : "classifies"
    CATEGORIES ||--o{ SUBCATEGORIES : "contains"
    SUBCATEGORIES ||--o{ LISTINGS : "refines"
```

---

## UI Layout

```
╔════════════════════════════════════════════════════════════╗
║  🔶 BuzzBazaar          [Search...     🔍]  [Login] [Post] ║
╠════════════════════════════════════════════════════════════╣
║  Categories:  Vehicles  Electronics  Real Estate  Jobs ... ║
╠════════════════════════════════════════════════════════════╣
║                                                            ║
║   📦 Fresh Listings          [Products] ● [Services]       ║
║   ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐    ║
║   │  Hero    │ │  Card    │ │  Card    │ │  Card    │    ║
║   │  Banner  │ │ Title    │ │ Title    │ │ Title    │    ║
║   │          │ │ ₹price   │ │ ₹price   │ │ ₹price   │    ║
║   │          │ │ 📍 City  │ │ 📍 City  │ │ 📍 City  │    ║
║   └──────────┘ └──────────┘ └──────────┘ └──────────┘    ║
║                                                            ║
║   Cities: Bangalore  Mumbai  Delhi  Chennai  Hyderabad ... ║
╚════════════════════════════════════════════════════════════╝
```

---

## Request Lifecycle

```mermaid
sequenceDiagram
    participant User
    participant Router as routes/web.php
    participant MW as Middleware
    participant Ctrl as ListingController
    participant Model as Eloquent ORM
    participant DB

    User->>Router: GET /listings/create
    Router->>MW: auth check
    MW-->>User: redirect /login (if unauthenticated)
    MW->>Ctrl: store()
    User->>Router: POST /listings
    Router->>Ctrl: validateRequest()
    Ctrl->>Model: Listing::create($data)
    Model->>DB: INSERT INTO listings
    DB-->>Model: id=42
    Ctrl-->>User: redirect /listings/42
```

---

## Routes

| Method | URI | Handler | Auth |
|--------|-----|---------|------|
| GET | `/` | `ListingController@index` | — |
| GET | `/register` | `AuthController@registerForm` | guest |
| POST | `/register` | `AuthController@register` | guest |
| GET | `/login` | `AuthController@loginForm` | guest |
| POST | `/login` | `AuthController@login` | guest |
| POST | `/logout` | `AuthController@logout` | auth |
| GET | `/listings/create` | `ListingController@create` | auth |
| POST | `/listings` | `ListingController@store` | auth |
| GET | `/category/{slug}` | `ListingController@category` | — |
| GET | `/city/{city}` | `ListingController@city` | — |
| GET | `/city/{city}/category/{slug}` | `ListingController@cityCategory` | — |

---

## Setup

```bash
# 1. Install PHP dependencies
cd Application
composer install

# 2. Copy env and generate key
cp .env.example .env
php artisan key:generate

# 3. Run migrations and seed
php artisan migrate --seed

# 4. Serve locally
php artisan serve
# → http://localhost:8000
```

> **Database:** Defaults to SQLite (`database/database.sqlite`). Set `DB_CONNECTION=mysql` and fill MySQL vars in `.env` for production.

---

## Running Tests

```bash
cd Application
php artisan test
# or
./vendor/bin/phpunit
```

Test suites cover:
- `AuthTest` — registration, login, logout, duplicate-email guard
- `ListingTest` — CRUD, validation, ownership check, category filter
- `ExampleTest` — baseline smoke tests

---

## Security Checklist

- [x] CSRF tokens on all POST/PUT/DELETE forms (`@csrf`)
- [x] Passwords hashed with bcrypt (`BCRYPT_ROUNDS=12`)
- [x] Session regenerated on login (fixation prevention)
- [x] `APP_KEY` required — never committed (`.env` in `.gitignore`)
- [x] Mass-assignment protection via `$fillable` on all models
- [x] Route-level `auth` middleware on write endpoints
- [x] Input validated via `FormRequest` rules before persistence

---

## Directory Structure

```
assessment/
├── Application/
│   ├── app/
│   │   ├── Http/Controllers/   # AuthController, ListingController
│   │   └── Models/             # User, Listing, Category, Subcategory
│   ├── config/
│   │   └── india_locations.php # 36 States, 300+ cities — no external API
│   ├── database/
│   │   ├── migrations/
│   │   └── seeders/
│   ├── resources/views/        # Blade templates + Tailwind
│   ├── routes/web.php
│   └── tests/
│       ├── Feature/            # AuthTest, ListingTest
│       └── Unit/
└── Presentation/               # Screenshots, submission docs
```

---

## Listing Form — Field Validation

| Field | Rule |
|-------|------|
| Listing Type | required, in:product,service |
| Name | required, max:255 |
| Detail | required, min:20 |
| Category | required, exists:categories,id |
| Subcategory | required, exists:subcategories,id |
| State | required, string |
| City | required, string |
| Area | nullable, string |
| Price | required, numeric, min:0 |
