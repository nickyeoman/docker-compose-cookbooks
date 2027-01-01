# Open SQLite Databases in Adminer

A SQLite database is a file, not a server, so Adminer needs two extra things:

- **The file**, mounted into the container.
- **A password**, because SQLite doesn't have one and Adminer won't sign in without it.

## 1. Set a password

Create a hash of the password you want. This asks you to type it:

```bash
docker run --rm -it adminer:latest php -r 'echo "Password: "; echo password_hash(trim(fgets(STDIN)), PASSWORD_DEFAULT), PHP_EOL;'
```

Save it in a file, with your own hash in place of `YOUR_HASH`. Keep the single quotes.

```bash
mkdir -p /data/adminer
cat > /data/adminer/sqlite.php <<'EOF'
<?php
return new \Adminer\Password('YOUR_HASH');
EOF
```

Create this file before you start the container. If it's missing, Docker makes a folder with that name instead.

## 2. Mount the files

Add this to the `adminer` service in `compose.yaml`, with the folder that holds your database:

```yaml
    volumes:
      - ${VOL_PATH:-/data}/adminer/sqlite.php:/var/www/html/plugins-enabled/sqlite.php:ro
      - /data/myapp:/db/myapp
    user: "1000:1000"
```

- **Mount the folder, not just the file.** SQLite creates extra files next to the database while it works.
- **Set `user` to whoever owns the database**, so Adminer can read and change it. Find out with `stat -c '%u:%g' /data/myapp/app.db`.
- **Only want to look?** Add `:ro` to the end of the folder's line. Some databases won't open this way; see [Troubleshooting](#troubleshooting).

Mount only the folders you need, then run `docker compose up -d`.

## 3. Sign in

| Field | Value |
|---|---|
| **System** | SQLite |
| **Server** | ignored, leave it as it is |
| **Username** | leave blank |
| **Password** | the password from step 1 |
| **Database** | the full path in the container, such as `/db/myapp/app.db` |

Your MySQL, MariaDB and PostgreSQL sign-ins work as before.

## Before you edit

- **Stop the app that uses the database.** Changing it while the app is running can cause errors or lost changes.
- **Make a backup.** With the app stopped, copy the database file and any files next to it ending in `-wal` or `-shm`.
- **Keep Adminer private.** Anyone with the password can open every database you mounted. Put it behind an NPM Access List or Tinyauth, and block port `8087` in your firewall.

## Troubleshooting

- **`Invalid credentials`:** the password is wrong, or the hash in `sqlite.php` is incomplete.
- **`attempt to write a readonly database`:** `user` doesn't match the owner, or the folder is mounted with `:ro`. Databases in WAL mode, which many apps use, can show this even when you only open them. Open a copy in a folder mounted without `:ro` instead.
- **`Not found`:** the path is wrong, or Adminer isn't allowed to read the file. Use the path inside the container (`/db/...`), not the one on the server.
- **Creating a new database:** the name has to end in `.db`, `.sdb` or `.sqlite`. Existing files can have other endings, such as `.sqlite3`.
