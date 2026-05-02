# WordPress Docs Summary

## Installation Method

WordPress uses a traditional **PHP + web server** setup ("Famous 5-minute install"). There is no official Docker image in this repo, but community Docker images (e.g. `wordpress` on Docker Hub) are widely used.

**Native install steps:**
1. Upload/unzip WordPress files to a web-accessible directory.
2. Create a MySQL/MariaDB database and user.
3. Copy `wp-config-sample.php` to `wp-config.php` and fill in database credentials.
4. Navigate to `wp-admin/install.php` in a browser to complete setup.

## System Requirements

| Requirement | Minimum | Recommended |
|---|---|---|
| PHP | 7.4 | 8.3+ |
| MySQL | 5.5.5 | 8.0+ |
| MariaDB | — | 10.6+ |
| Apache mod_rewrite | optional | recommended |
| HTTPS | optional | recommended |

## Required Configuration (`wp-config.php`)

All configuration is via PHP `define()` constants in `wp-config.php` (not environment variables natively):

| Constant | Description | Default |
|---|---|---|
| `DB_NAME` | Database name | `database_name_here` |
| `DB_USER` | Database username | `username_here` |
| `DB_PASSWORD` | Database password | `password_here` |
| `DB_HOST` | Database host | `localhost` |
| `DB_CHARSET` | Database charset | `utf8mb4` |
| `DB_COLLATE` | Database collation | _(empty)_ |
| `AUTH_KEY` | Auth secret key | _(must be set)_ |
| `SECURE_AUTH_KEY` | Secure auth secret key | _(must be set)_ |
| `LOGGED_IN_KEY` | Logged-in secret key | _(must be set)_ |
| `NONCE_KEY` | Nonce secret key | _(must be set)_ |
| `AUTH_SALT` | Auth salt | _(must be set)_ |
| `SECURE_AUTH_SALT` | Secure auth salt | _(must be set)_ |
| `LOGGED_IN_SALT` | Logged-in salt | _(must be set)_ |
| `NONCE_SALT` | Nonce salt | _(must be set)_ |
| `$table_prefix` | DB table prefix | `wp_` |
| `WP_DEBUG` | Enable debug mode | `false` |

Secret keys/salts can be auto-generated at: https://api.wordpress.org/secret-key/1.1/salt/

## Default Ports

WordPress itself does not bind ports — it runs inside a web server:
- **HTTP**: 80 (Apache/Nginx)
- **HTTPS**: 443 (Apache/Nginx)
- **MySQL/MariaDB**: 3306

## Database Setup

1. Create a MySQL or MariaDB database.
2. Create a database user with full privileges on that database.
3. Set `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST` in `wp-config.php`.
4. WordPress creates its own tables automatically during the browser-based install (`wp-admin/install.php`).

## Notable Prerequisites

- A web server: Apache (with `mod_rewrite` for pretty permalinks) or Nginx.
- PHP with extensions: `mysqli` or `mysqlnd`, `curl`, `dom`, `exif`, `fileinfo`, `hash`, `imagick` or `gd`, `mbstring`, `openssl`, `pcre`, `xml`, `zip`.
- Write permissions on the WordPress directory for media uploads and plugin/theme installs.

## Docker (Community)

No `Dockerfile` or `docker-compose.yml` is included in this repo. For containerized deployment, use the official Docker Hub image `wordpress` with a linked `mysql` or `mariadb` container. Example env vars for Docker:

```
WORDPRESS_DB_HOST=db
WORDPRESS_DB_USER=wordpress
WORDPRESS_DB_PASSWORD=secret
WORDPRESS_DB_NAME=wordpress
```
