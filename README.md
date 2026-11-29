# Performance Management System

This repository contains the Laravel source for a performance planning and evaluation application. Organization branding, screenshots, account records, password hashes, and saved session data have been removed from this public copy.

## Local setup

Requirements: PHP 8.2+, Composer, Node.js, and MySQL.

1. Copy `.env.example` to `.env` and set local database credentials.
2. Create an empty `performance_management` database.
3. Run `composer install` and `npm install`.
4. Run `php artisan key:generate`.
5. Import `performance_management_schema.sql` into the database.
6. Run `npm run build`, then `php artisan serve`.

The SQL file contains table definitions only; it has no demo accounts or business records. The application pages use MySQL for their data. Use fictional local data only.

## Stack

- Laravel 12 and PHP 8.2
- Blade, Bootstrap, and Livewire
- MySQL
- Laravel Excel and Dompdf

The session-only static portfolio demo lives in a separate repository: [ghifaripg/pmm-demo](https://github.com/ghifaripg/pmm-demo).
