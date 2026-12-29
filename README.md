# MerchantHub API

A Laravel REST API that lets merchants manage their online stores, product catalogs, customers, and orders.

## Features

- **Merchant authentication:** registration, login, and logout, with Laravel Sanctum tokens issued on registration and login.
- **Catalog management:** create, read, update, and delete products, categories, and brands.
- **Sales:** manage customers, orders, and coupons.
- **Store settings:** update store details, social links, countries, and shipping methods, and define store pages.
- **Reference data:** public endpoints for countries, cities, currencies, languages, statuses, subscription plans, and store themes.
- **Media:** file attachments through Spatie Media Library.

## Tech stack

PHP 8.1+, Laravel 10, Laravel Sanctum, Spatie Media Library, MySQL.

## Getting started

**Prerequisites:** Git, PHP 8.1 or later, Composer, and MySQL.

```bash
git clone https://github.com/munthir100/MerchantHub-api.git
cd MerchantHub-api
composer install
cp .env.example .env
php artisan key:generate
```

Create a MySQL database and set `DB_DATABASE`, `DB_USERNAME`, and `DB_PASSWORD` in `.env`.

```bash
php artisan migrate --seed
php artisan serve
```

Open [http://localhost:8000](http://localhost:8000).

## API overview

Log in with `POST /api/merchant/auth/login` or register with `POST /api/merchant/auth/register`. Send the returned token as `Authorization: Bearer <token>` for authenticated requests.

| Method | Endpoint | Description |
| --- | --- | --- |
| GET | `/api/subscriptionPlans` | List subscription plans |
| GET | `/api/storeThemes` | List store themes |
| GET | `/api/countries`, `/api/cities`, `/api/currencies` | List reference data |
| Resource | `/api/merchant/products` | Manage products |
| Resource | `/api/merchant/categories`, `/api/merchant/brands` | Manage categories and brands |
| Resource | `/api/merchant/customers`, `/api/merchant/orders`, `/api/merchant/coupons` | Manage customers, orders, and coupons |
| GET / PUT | `/api/merchant/settings/store`, `/api/merchant/settings/store/update` | View and update the store |
| Resource | `/api/merchant/settings/shippingMethods` | Manage shipping methods |

The full route list is available after setup with `php artisan route:list`.

## Project structure

```text
.
├── app/
│   ├── Http/Controllers/   # Reference data and merchant controllers
│   ├── Models/             # Merchants, stores, products, orders, and related data
│   └── Providers/          # Includes registration of merchant API routes
├── database/
│   ├── migrations/
│   └── seeders/            # Reference data and sample merchants
├── routes/
│   ├── api.php             # /api
│   ├── merchant.php        # /api/merchant
│   └── web.php
├── stubs/                  # Code generation stubs
└── tests/
```

## Author

[Monzer Omer](https://github.com/munthir100)
