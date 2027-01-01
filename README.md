# Insider Divers: Trip Management System

A web app that lets a dive company keep its clients, trips, flights and trip leaders in one place. I built it as the only developer during my internship at HMP Consulting Co. in March and April 2024.

**Status:** the core was built, and development stopped when my internship ended. It is not in active use or development.

## What it does

- User registration, login and profile pages (Laravel Breeze)
- Management screens for clients, trips, flights and trip leaders
- Searchable tables with export tools
- A MySQL database that links clients to their trips, flights, hotels and bookings

## Built with

- PHP 8.1 and Laravel 10
- Livewire 3 and Livewire PowerGrid
- MySQL
- Tailwind CSS and Vite

## What is unfinished

- The Edit buttons in the tables are placeholders
- Hotels have a database table but no screen yet
- The management screens do not require login yet

## Run it locally

You need PHP 8.1 or later, Composer, Node.js and MySQL.

1. Run `composer install` and `npm install`
2. Copy `.env.example` to `.env`, then run `php artisan key:generate`
3. Create a MySQL database named `insider_divers`
4. Run `php artisan migrate`
5. Optional sample clients: `php artisan db:seed --class=ClientSeeder`
6. Run `npm run dev` in one terminal and `php artisan serve` in another

## Author

Challen Jerome Uykieng: [challen-uykieng.web.app](https://challen-uykieng.web.app)
