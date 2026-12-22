# Astra Tech Task

A Laravel 11 admin tool that lists user records and moves them in and out of Excel.

## Features

- Table of all records (full name, phone number, email) at `/adminTool`
- Import users from an `.xlsx` file, validated with a Form Request
- Export all records to `users_export.xlsx` with PhpSpreadsheet

## Project layout

The Laravel app lives in [`Astra-Tech/`](Astra-Tech). A database dump is in [`astra_tech.sql`](astra_tech.sql).

## Run locally

```bash
cd Astra-Tech
composer install
cp .env.example .env
php artisan key:generate
mysql -u root -p astra_tech < ../astra_tech.sql
php artisan serve
```

## Stack

PHP 8.2 · Laravel 11 · PhpSpreadsheet · MySQL
