# TechNews

TechNews is a CodeIgniter 4 classroom news site built with PHP, MariaDB, and XAMPP. It has six sections, illustrated articles, search, an editor workspace, and reader comments that require approval before appearing publicly.

## Run with XAMPP

1. Start **Apache** and **MySQL** in the XAMPP Control Panel.
2. Copy `.env.example` to `.env` in the project folder. The example uses the standard local XAMPP root account with a blank password. If your MySQL account has a password, set it in `.env`.
3. In phpMyAdmin, import `database/technews.sql`. This creates the `technews` database, tables, six sections, a demo editor account, and six sample stories. The article illustrations are in `public/uploads`.
4. Open [http://localhost/NewsAppCI/public/index.php](http://localhost/NewsAppCI/public/index.php).

The `.env` base URL is set for the XAMPP Apache path above. Keep the trailing slash and change it if you use another local URL.

### Update an existing database

If the `technews` database already exists, preserve its articles and import `database/migrate_editor_comments.sql` once in phpMyAdmin with `technews` selected. This adds author and image-description fields and enables comment moderation. The statements tolerate columns that are already present, so the script can finish a partial upgrade safely.

## Demo editor account

- Email: `admin@technews.local`
- Password: `TechNews@123`

This account is for a local classroom demo. Change its password before making the app accessible to other people.

## Features

- Public home page, category pages, article details, and search
- Article author and image description fields, file validation, image preview, and live text preview
- JPG, PNG, GIF, and WEBP uploads up to 2 MB, stored under `public/uploads`
- Reader comments with length validation and a honeypot; new comments remain private until an editor approves them
- Editor comment queue for approving or rejecting comments
- Escaped article and comment output to prevent submitted markup from rendering as code
- Local setup SQL and an environment example; the real `.env` stays ignored by Git

The stories are evergreen classroom explainers. The Science, Health Tech, and Cybersecurity stories include source notes. Generated cover illustrations are editorial artwork, not documentary photographs.

## Project folders

- `app/` — CodeIgniter controllers, models, routes, and views
- `database/technews.sql` — fresh-install schema and starter stories
- `database/migrate_editor_comments.sql` — one-time upgrade for an existing database
- `public/css/` — site theme
- `public/uploads/` — article images
- `.env.example` — local configuration template; copy it to `.env`

