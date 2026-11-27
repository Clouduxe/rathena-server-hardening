# 06 - Database

Your database holds every account, password and item. If it is exposed, an
attacker does not need any game exploit. These three steps cover most of the
risk.

## Bind MariaDB to localhost

On a single VPS, rAthena connects to MariaDB over `127.0.0.1` (the default
`*_ip` values in `conf/inter_athena.conf`). Nothing outside the server needs
port 3306.

On Debian and Ubuntu the setting is in
`/etc/mysql/mariadb.conf.d/50-server.cnf`:

```
[mysqld]
bind-address = 127.0.0.1
```

This is the default on those distributions, but check it, because some
install guides tell you to change it to `0.0.0.0`. Restart and verify:

```
sudo systemctl restart mariadb
sudo ss -tlnp | grep 3306
```

You want `127.0.0.1:3306`. If you see `0.0.0.0:3306` or `*:3306`, it is
listening on every address.

If the database is on a separate machine, bind it to that machine's
**private** address only, and allow 3306 in that machine's firewall only from
your rAthena machines' private addresses.

**Docker:** if you run MariaDB in Docker with `ports: "3306:3306"`, it is
published on every address and Docker's NAT rules bypass the host firewall's
input chain. Use `"127.0.0.1:3306:3306"` or no published port at all. The
compose file in rAthena's `tools/docker/` publishes `3306:3306` for local
development; change that before using it on a public server.

**Admin tools:** do not leave phpMyAdmin or Adminer open to the internet.
Use an SSH tunnel instead:

```
ssh -L 3306:127.0.0.1:3306 youruser@203.0.113.50
```

Then point your desktop database tool at `127.0.0.1:3306` on your own
computer. Replace the user and address with yours.

## A separate database user with least privilege

rAthena's `conf/inter_athena.conf` and many install guides use user
`ragnarok` with password `ragnarok`. Change both, and do not run rAthena as
the MariaDB `root` user.

At runtime rAthena only reads and writes rows: its source uses `SELECT`,
`INSERT`, `UPDATE`, `DELETE` and `REPLACE` (which needs `INSERT` and
`DELETE`). It does not create or alter tables while running. So:

```sql
-- Run as the MariaDB root user. REPLACE the password.
CREATE USER 'rathena'@'localhost' IDENTIFIED BY 'REPLACE_long_random_password';
CREATE USER 'rathena'@'127.0.0.1' IDENTIFIED BY 'REPLACE_long_random_password';
GRANT SELECT, INSERT, UPDATE, DELETE ON ragnarok.* TO 'rathena'@'localhost';
GRANT SELECT, INSERT, UPDATE, DELETE ON ragnarok.* TO 'rathena'@'127.0.0.1';
FLUSH PRIVILEGES;
```

Why two users: rAthena connects to `127.0.0.1` over TCP. Depending on your
MariaDB settings (for example `skip-name-resolve`), that connection is
matched as `'rathena'@'127.0.0.1'`, not `'rathena'@'localhost'`. Creating
both avoids an `Access denied for user 'rathena'@'127.0.0.1'` error.

If you use a separate log database, grant the same on it
(`ragnarok_log.*` or whatever you named it).

Then set the user and password in `conf/import/inter_conf.txt`, overriding
the values from `conf/inter_athena.conf`:

```
login_server_id: rathena
login_server_pw: REPLACE_long_random_password
ipban_db_id: rathena
ipban_db_pw: REPLACE_long_random_password
char_server_id: rathena
char_server_pw: REPLACE_long_random_password
map_server_id: rathena
map_server_pw: REPLACE_long_random_password
web_server_id: rathena
web_server_pw: REPLACE_long_random_password
log_db_id: rathena
log_db_pw: REPLACE_long_random_password
```

Notes:

- **Schema changes need a different user.** Importing `sql-files/main.sql`
  or applying `sql-files/upgrades/*.sql` creates and alters tables. Run those
  as an admin user (for example MariaDB `root` from the command line), not as
  the `rathena` user.
- **Test after the change.** Start all servers, log in, move an item, log
  out and back in. If a server prints an SQL permission error, it names the
  statement; add only that privilege.
- **Your website or control panel** should use its own database user, with
  only the privileges it needs. Then a bug in the website does not give full
  control of the game database. Keep the control panel software updated.
- Also change the default `s1` / `p1` server account in the `login` table.
  See [02 - rAthena config](02-rathena-config.md#change-the-default-server-account-s1--p1).

## Backups

A backup that you have never restored is not a backup. Opening-day attacks
and bad updates both end with "restore from last night".

Daily dump with `mariadb-dump` (called `mysqldump` on older systems). Create
a backup user first:

```sql
CREATE USER 'backup'@'localhost' IDENTIFIED BY 'REPLACE_backup_password';
GRANT SELECT, LOCK TABLES, SHOW VIEW, TRIGGER, EVENT ON *.* TO 'backup'@'localhost';
FLUSH PRIVILEGES;
```

Store its password in a file only root can read, `/root/.my.cnf`:

```
[mysqldump]
user=backup
password=REPLACE_backup_password
```

The `[mysqldump]` group is read only by `mariadb-dump` / `mysqldump`, so
the normal `mariadb` command as root still logs in as root (needed for the
restore test below).

```
sudo chmod 600 /root/.my.cnf
```

A simple backup script, `/usr/local/sbin/rathena-backup.sh`:

```bash
#!/bin/bash
# pipefail makes the script fail if mariadb-dump fails, not only if gzip fails.
set -euo pipefail
DEST=/var/backups/rathena
mkdir -p "$DEST"
STAMP=$(date +%Y%m%d-%H%M)
# Most rAthena tables are MyISAM, so the default table locking is what keeps the copy consistent.
# Write to a temporary name first, so a failed run never looks like a good backup.
mariadb-dump ragnarok | gzip > "$DEST/ragnarok-$STAMP.sql.gz.part"
mv "$DEST/ragnarok-$STAMP.sql.gz.part" "$DEST/ragnarok-$STAMP.sql.gz"
# Keep 14 days.
find "$DEST" -name 'ragnarok-*.sql.gz' -mtime +14 -delete
```

```
sudo chmod 700 /usr/local/sbin/rathena-backup.sh
sudo crontab -e
# add:
30 4 * * * /usr/local/sbin/rathena-backup.sh
```

Most tables created by rAthena's `sql-files/main.sql` use the MyISAM engine.
For MyISAM, `mariadb-dump` locks the tables while it copies them (this is the
default), so writes from the game wait for a few seconds. That is why the
backup runs at a quiet hour. The `--single-transaction` option you may see in
other guides only gives a consistent copy for InnoDB tables.

Add your log database to the script if you want to keep logs.

Rules for backups:

- **Copy them off the server.** A backup on the same VPS is lost if the VPS
  is lost or compromised. Copy to another machine or to object storage, for
  example with `rsync` or `rclone` from a second machine that pulls the files.
- **Test a restore** on another machine or a test database at least once a
  month:

  ```
  mariadb -e 'CREATE DATABASE ragnarok_restore_test'
  gunzip -c /var/backups/rathena/ragnarok-YYYYMMDD-HHMM.sql.gz | mariadb ragnarok_restore_test
  ```

- **Back up before every update**, not only on schedule.
- Also keep a copy of your `conf/import/`, `db/import/`, `src/custom/` and
  `npc/custom/` folders. They hold your server's custom setup.

## Hercules note

Same advice. Hercules' SQL connection settings are in
`conf/global/sql_connection.conf`, which the other conf files include.
