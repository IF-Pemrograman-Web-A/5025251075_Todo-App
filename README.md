# Deployment

## Live Application

- **Live URL:** naufals-todo-app.infinityfreeapp.com
- **Hosting Type:** Shared Hosting
- **Backend:** PHP Native
- **Database:** MySQL / MariaDB
- **Web Server:** Apache
- **HTTPS:** Enabled

## Deployment Steps

1. Prepared the application for production and created a `.env.example` file.
2. Uploaded the application source code and required Composer dependencies to the hosting server.
3. Configured the web root to serve the `public/` directory.
4. Created a production MySQL database and dedicated database user.
5. Exported the local `todo_app` database and imported the SQL dump into the hosting database.
6. Created `config/.env` on the server with production database credentials and a new JWT secret.
7. Configured Apache rewrite rules and file permissions.
8. Enabled HTTPS using the hosting provider's SSL service.
9. Tested authentication, Todo CRUD, shared/personal visibility, image uploads, and PWA functionality.

## Environment Configuration

Production credentials are stored in `config/.env` and are not committed to the Git repository. The repository only contains `config/.env.example`

> Notes: The application requires an active internet connection to access the REST API and database. The Service Worker caches the application shell and static assets for offline access.

### Nama : Muhammad Naufal Syahputra

### NRP : 5025251075
