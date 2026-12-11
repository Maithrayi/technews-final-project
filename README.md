<div align="center">

<sub>INDEPENDENT TECHNOLOGY &amp; SCIENCE REPORTING &nbsp;·&nbsp; DIGITAL EDITION &nbsp;·&nbsp; VOL. 01</sub>

# TECHNEWS

<sub>CURIOUS MINDS. CLEAR REPORTING. &nbsp; | &nbsp; IDEAS, EXPLAINED. STORIES, CONSIDERED.</sub>

### The journal of what comes next

<a href="https://readme-typing-svg.demolab.com"><img src="https://readme-typing-svg.demolab.com?font=Georgia&weight=500&size=20&pause=1300&color=A6382A&center=true&vCenter=true&width=700&lines=Curious+minds.+Clear+reporting.;Ideas%2C+explained.+Stories%2C+considered.;The+journal+of+what+comes+next." alt="Animated TechNews newspaper tagline" /></a>

---

**FRONT PAGE** &nbsp; · &nbsp; **ALL SECTIONS** &nbsp; · &nbsp; **SEARCH STORIES**

Artificial Intelligence &nbsp; · &nbsp; Cybersecurity &nbsp; · &nbsp; Gadgets &nbsp; · &nbsp; Health Tech &nbsp; · &nbsp; Science &nbsp; · &nbsp; Technology

**A CodeIgniter 4 student news project** &nbsp; · &nbsp; PHP &nbsp; · &nbsp; MySQL / MariaDB &nbsp; · &nbsp; XAMPP

[Explore the source](technews-source.zip) &nbsp; · &nbsp; [Run it locally](#run-it-locally) &nbsp; · &nbsp; [Browse this edition](#inside-this-edition)

</div>

---

## PROJECT DETAILS

| | |
|---|---|
| **Student** | Maithrayi M S |
| **Registration number** | `24UG00360` |
| **Project** | TechNews news application — Final Project |
| **Framework** | CodeIgniter 4 |
| **Database** | MySQL / MariaDB |
| **Local environment** | XAMPP |

## INSIDE THIS EDITION

- **Front page** with a featured cover story and latest developments
- **Six news desks:** Artificial Intelligence, Cybersecurity, Gadgets, Health Tech, Science, and Technology
- **Illustrated stories** with article images, authors, and image descriptions
- **Story search** across the news archive
- **Editor workspace** for creating, editing, and managing articles
- **Image upload validation** to keep editorial uploads controlled
- **Reader comments** with validation and editor moderation before publication
- **Responsive newspaper theme** for desktop and mobile screens
- **Database scripts** for a fresh installation or an existing database

## RUN IT LOCALLY

### What you need

- XAMPP with Apache, MySQL/MariaDB, and PHP 8.2 or later
- Composer
- A modern web browser

### Setup

1. Download [`technews-source.zip`](technews-source.zip) and extract it to `C:/xampp/htdocs/NewsAppCI`. The archive contains the project folders directly: `app/`, `database/`, `public/`, and `tests/`.
2. Start **Apache** and **MySQL** in the XAMPP Control Panel.
3. Open PowerShell and prepare dependencies and the local environment file:

   ```powershell
   cd C:/xampp/htdocs/NewsAppCI
   composer install
   Copy-Item .env.example .env
   ```

4. In [phpMyAdmin](http://localhost/phpmyadmin), create or select a database named `technews`, then import `database/technews.sql`.
5. If the MySQL `root` account has a password, set `database.default.password` in `.env`. A standard XAMPP setup uses `root` with a blank password.
6. Visit **[http://localhost/NewsAppCI/public/index.php](http://localhost/NewsAppCI/public/index.php)**.

The real `.env` file, Composer dependencies, and runtime logs are intentionally excluded. Sample article artwork is included in the archive.

## LOCAL EDITOR DEMO

| Field | Value |
|---|---|
| Email | `admin@technews.local` |
| Password | `TechNews@123` |

This account is for a local classroom demo. Change or remove it before deploying the app to a public server.

## MAIN ROUTES

| Route | Page |
|---|---|
| `/` | Front page |
| `/category/{section}` | News section |
| `/article/{id}` | Story details |
| `/search` | Search stories |
| `/login` | Editor sign-in |
| `/admin/articles` | Article workspace — sign-in required |
| `/admin/comments` | Comment moderation — sign-in required |

With the XAMPP URL above, add `/NewsAppCI/public/index.php` before these routes.

## DATABASE SCRIPTS

| File | Purpose |
|---|---|
| `database/technews.sql` | Fresh schema and starter content |
| `database/migrate_editor_comments.sql` | Add article metadata and comment moderation to an existing database |
| `database/update_categories.sql` | Update the news sections |

## PROJECT ARCHIVE

The GitHub repository includes the complete application in **[`technews-source.zip`](technews-source.zip)**. Download the ZIP and extract it to explore the CodeIgniter app, database scripts, article artwork, and tests. The public repository also includes this README and the top-level project files.

## HOSTING

GitHub is hosting the source code. **GitHub Pages cannot run a PHP/MySQL application.** To make the interactive website available on the public web, deploy it to a PHP hosting service with a MySQL database and configure the environment there.

---

<div align="center">

**TECHNEWS** · THE JOURNAL OF WHAT COMES NEXT.  
*A student final project by Maithrayi M S · 24UG00360*

</div>
