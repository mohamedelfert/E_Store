# E-Store (Electronic Store)

An electronic-store management application built on a **hand-written PHP MVC framework** (the same custom framework as the `mymvc` project, extended with authentication, privileges, and file uploads).

## What's included

- **Authentication** — login/logout with session management and an access-denied page for unauthorized areas.
- **Users & groups** — user management, user profiles, user groups, and a privileges system mapping groups to permissions.
- **Clients** management.
- **Suppliers** management.
- **Product catalog** — product categories and product list, with image/file uploads to `public/uploads`.
- **Framework features** — front controller, custom autoloader, template engine, multi-language support, input filtering/validation, flash messenger, and a database layer under `app/lib`.
- **Database design** — MySQL Workbench model (`electronic_store.mwb`), schema diagram (`electronic_store.png`), and SQL dump (`electronic_store.sql`) are included.

## Project structure

```
app/
  config/       configuration and template config
  controllers/  auth, users, groups, privileges, clients, suppliers,
                product categories, product list, language, not-found
  languages/    translation files
  lib/          front controller, authentication, session, template,
                validation, upload, database layer
  models/       users, profiles, groups, privileges, clients,
                suppliers, product categories, product list
  template/     layout templates
  views/        per-module views
public/         entry point (index.php), assets, uploads
```

## Tech stack

| Layer | Technology |
|---|---|
| Backend | Plain PHP (custom MVC framework) |
| Frontend | HTML, CSS, JavaScript |
| Database | MySQL (`electronic_store.sql` dump included) |

## Getting started

### Requirements

- PHP with a web server (Apache with `mod_rewrite`, or PHP's built-in server)
- MySQL

### Installation

```bash
git clone https://github.com/mohamedelfert/E_Store.git
cd E_Store
```

1. Create a MySQL database and import `electronic_store.sql`.
2. Set your database settings in `app/config/config.php`.
3. Point your web server's document root at `public/`, or run:

```bash
php -S localhost:8000 -t public
```

Then open `http://localhost:8000` and log in with an account from the imported database.
