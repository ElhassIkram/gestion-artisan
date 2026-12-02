# Gestion Artisan

A Laravel 9 web application for managing a handicraft (artisan) business: artisans, clients, articles, families and sub-families, goods receipts (bons de réception), sales (ventes) and payments for both clients and artisans.

## Features
- Artisans, clients, articles, families / sub-families (CRUD + search)
- Goods receipts with line details
- Sales with line details
- Client payments and artisan payments, by payment mode
- Authentication (login, register, password reset) with the Argon dashboard theme

## Tech stack
PHP 8.0+, Laravel 9, MySQL, Blade, Bootstrap (Argon Dashboard), Vite

## Installation
```bash
git clone https://github.com/ElhassIkram/gestion-artisan.git
cd gestion-artisan
composer install
npm install && npm run build
cp .env.example .env
php artisan key:generate
# set DB_DATABASE / DB_USERNAME / DB_PASSWORD in .env
php artisan migrate --seed
php artisan serve
```

## Authors
- **Ikram El-Hassouni** ([@ElhassIkram](https://github.com/ElhassIkram))
- **Meriem Barakat** ([@Meriembarakatt](https://github.com/Meriembarakatt))

Originally developed together in [Meriembarakatt/artisan](https://github.com/Meriembarakatt/artisan); the full commit history from that repository is preserved here.
