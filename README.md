# Advanced Web Technology: Laravel Coursework (2022)

Laravel projects built for the **Advanced Web Technology** course (2022). The repository holds two separate Laravel 8 applications.

## Projects

| Folder | Description |
|---|---|
| `laravelAppB` | Small portfolio website with a home page and an education page |
| `laravelPractice` | Practice app with login and register pages and a student section (list, create, and details pages), built with controllers and Blade views |

## What I practiced
- Routing and route names
- Controllers and Blade views
- Passing data in routes (for example `/student/details/{id}/{name}`)
- Handling a form submission (register page)

## Technologies
- PHP
- Laravel 8
- Blade templates
- HTML and CSS

## How to run
Requirements: PHP 7.3 or newer (Laravel 8 may not work on the very latest PHP versions) and Composer.

1. Go into one of the project folders:
   ```bash
   cd laravelPractice
   ```
2. Install dependencies:
   ```bash
   composer install
   ```
3. Create the environment file and app key:
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```
4. Start the development server:
   ```bash
   php artisan serve
   ```
5. Open `http://127.0.0.1:8000` in your browser.

Useful pages:
- `laravelAppB`: `/home` and `/education`
- `laravelPractice`: `/login`, `/register`, and `/student/list`

## Note
University coursework from 2022, kept here as a record of my learning.
