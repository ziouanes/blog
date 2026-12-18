# Travel Tours Website

A Laravel 7 website for a travel and tours agency. It serves a themed landing page with featured destinations, tour packages and key figures, a tour grid page, and the groundwork for a travel catalogue (database schema and an admin listing) with English and French localization.

## Features

- Landing page (`/`) built on a travel template: banner, facts counters, top destinations, activities, tour packages with prices and a newsletter block
- Tour grid page (`/tours`)
- Localization scaffolding for English and French: the locale is taken from the first URL segment, and translations live in `resources/lang` (`fr.json`)
- `travels` table for tours with French and English name and description, price, date, places, type and number of members, plus tables for photos, amenities, travel amenities and days
- Admin view that lists the travels (`admin/showtravels`) and a controller action that adds a travel through an AJAX request (routes currently commented out)
- Laravel UI authentication views (login, register, password reset, email verification)
- Heroku deployment configuration (`Procfile` using `heroku-php-apache2`)

## Tech Stack

- PHP ^7.2.5
- Laravel 7, laravel/ui 2.4
- MySQL or any database supported by Laravel
- Blade templates, Bootstrap 4, jQuery
- Laravel Mix (webpack) for front-end assets

## Project Structure

```
app/
  Http/Controllers/     tours, contact, adminconroller, HomeController
  Http/Middleware/      SetLocale, SetLanguage
  travels.php, photo.php, Ameneties.php, TravelAmeneties.php, Days.php   Eloquent models
database/migrations/    Users, travels, photos, amenities, travel amenities, days
resources/views/
  layouts/site.blade.php       Landing page
  layouts/tourGrid.blade.php   Tour grid page
  admin/showtravels.blade.php  Travels list for the admin area
  front/includes/              Header and footer partials
resources/lang/         English and French translations
routes/web.php          Web routes
public/assets/          Template CSS, JS and images
```

## Getting Started

### Prerequisites

- PHP 7.2.5 or newer and Composer
- Node.js and npm (only to rebuild front-end assets)
- A MySQL database

### Installation

```bash
composer install
cp .env.example .env
php artisan key:generate
```

Set your database connection in `.env`, then run the migrations and start the development server:

```bash
php artisan migrate
php artisan serve
```

To rebuild the front-end assets:

```bash
npm install
npm run dev
```

### Deploying to Heroku

The `Procfile` serves the `public/` folder with Apache:

```
web: vendor/bin/heroku-php-apache2 public/
```

## Usage

- `/` - landing page
- `/tours` - tour grid page
