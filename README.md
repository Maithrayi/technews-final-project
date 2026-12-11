# TechNews — Final Project

A classroom news website built with **CodeIgniter 4**, **PHP**, **MariaDB/MySQL**, and **XAMPP**. TechNews presents technology and science stories in an editorial newspaper-style layout.

## Student

- **Name:** Maithrayi M S
- **Registration number:** 24UG00360
- **Project:** TechNews news application (final project)

## Features

- Front page with a cover story and latest articles
- Six sections: Artificial Intelligence, Cybersecurity, Gadgets, Health Tech, Science, and Technology
- Article pages with images, author names, and image descriptions
- Search across articles
- Editor sign-in and an article management workspace
- Article creation/editing and image upload validation
- Reader comments with validation and moderation before publication
- SQL scripts for fresh installation and existing database updates
- Responsive editorial theme

## Project files

The project source, SQL scripts, and article artwork are in **[technews-source.zip](technews-source.zip)**. Download the archive and extract its contents into `C:\xampp\htdocs\NewsAppCI`. It contains the project folders directly (`app/`, `database/`, `public/`, and `tests/`).

## Requirements

- XAMPP with Apache, MySQL/MariaDB, and PHP 8.2 or later
- Composer
- A modern web browser

## Install locally with XAMPP

1. Download and extract `technews-source.zip` into `C:\xampp\htdocs\NewsAppCI`.
2. Start **Apache** and **MySQL** in the XAMPP Control Panel.
3. In PowerShell, from the project folder, install dependencies and create the local environment file:

   ```powershell
   cd C:\xampp\htdocs\NewsAppCI
   composer install
   Copy-Item .env.example .env
   ```

4. Open phpMyAdmin at `http://localhost/phpmyadmin`, create/select the `technews` database, then import `database/technews.sql`.
5. If your MySQL root account has a password, update `database.default.password` in `.env`. The default XAMPP example uses `root` with a blank password.
6. Open the website at [http://localhost/NewsAppCI/public/index.php](http://localhost/NewsAppCI/public/index.php).

The real `.env` file, Composer dependencies, and runtime logs are not included. The sample article images are included in the source archive.

## Local editor demo account

- **Email:** `admin@technews.local`
- **Password:** `TechNews@123`

This is a classroom-only local demo account. Change or remove it before deploying the app to any public server.

## Main routes

- `/` — front page
- `/category/{section}` — section page
- `/article/{id}` — article detail
- `/search` — article search
- `/login` — editor login
- `/admin/articles` — editor article list (login required)
- `/admin/comments` — comment moderation (login required)

With the XAMPP setup above, routes include `/NewsAppCI/public/index.php` as the application base path.

## Database scripts

- `database/technews.sql` — fresh database schema and starter content
- `database/migrate_editor_comments.sql` — update an existing database for article metadata and comment moderation
- `database/update_categories.sql` — update the section list

## Hosting note

GitHub stores and displays this source code; GitHub Pages does not run this PHP/MySQL application. To make the interactive site publicly accessible, deploy it to a PHP hosting service with a MySQL database and configure its environment there.
