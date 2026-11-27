# 02 - rAthena config

These are the rAthena settings that matter for security and abuse. All of
them exist in the current rAthena `master` branch. Put your changes in the
matching file under `conf/import/` (see
[01 - Ports and services](01-ports-and-services.md#put-your-changes-in-confimport)),
then restart the affected server.

## packet_athena.conf: IP rules and ddos settings

File: `conf/packet_athena.conf`. Override in `conf/import/packet_conf.txt`.
These settings apply to every rAthena server program (login, char, map).

Defaults from the file:

```
stall_time: 60

enable_ip_rules: yes
order: deny,allow
// allow: 127.0.0.1
// deny: 127.0.0.1

ddos_interval: 3000
ddos_count: 5
ddos_autoreset: 600000
```

What each one does:

| Setting | Default | Meaning |
|---------|---------|---------|
| `stall_time` | `60` | Seconds a connection can stay silent before rAthena closes it. |
| `enable_ip_rules` | `yes` | Turns on the allow/deny rules. The conf file notes that this "also enables DDoS protection". If you set it to `no`, the ddos settings below do nothing. |
| `order` | `deny,allow` | How allow and deny rules combine. `deny,allow` and `allow,deny` allow by default when no rule matches. `mutual-failure` allows only IPs that match an allow rule. |
| `allow:` / `deny:` | none | IP or range (for example `10.0.0.0/24`). An `allow` match is accepted "even if flagged as DDoS". |
| `ddos_interval` | `3000` | Time window in milliseconds. |
| `ddos_count` | `5` | If one IP makes this many connection attempts within `ddos_interval`, rAthena flags it as an attack. |
| `ddos_autoreset` | `600000` | Milliseconds (10 minutes) after which a flagged IP is unblocked. |

### How the ddos check really works

From `src/common/socket.cpp` (`connect_check`):

- The check runs **after** the operating system has accepted the TCP
  connection. rAthena then looks at the IP and closes the socket if it is
  flagged. The connection was already made, the bandwidth was already used.
- It counts **connection attempts per IP**, separately in each program (the
  login, char and map servers each keep their own history).
- When an IP is flagged, the console prints
  `connect_check: DDoS Attack detected from <ip>!` and further connections from
  that IP are closed until `ddos_autoreset` passes.
- An IP that matches an `allow` rule is never blocked by this check.

So this is an **application-level** limit. It helps against one or a few
noisy IPs that reconnect over and over. It does nothing against a SYN flood
(those connections never finish, so rAthena never sees them), and it does
nothing against a volumetric attack that fills your network link.

### Recommended changes

`conf/import/packet_conf.txt`:

```
// Your own servers and private network are never ddos-blocked.
allow: 127.0.0.1
// REPLACE with your private network range if you have more than one machine.
// allow: 10.0.0.0/24

// Optional: block a known bad range permanently.
// deny: 198.51.100.0/24
```

**Watch out for shared IPs.** In the Philippines and much of Southeast Asia,
many players share one public IP: mobile data with carrier-grade NAT, home
ISPs that use CGNAT, and internet cafes / computer shops. On launch day, ten
players in the same shop can connect within three seconds and trip
`ddos_count: 5`, and then the whole shop is locked out for 10 minutes.

If you see `DDoS Attack detected` for IPs that turn out to be real players,
relax the numbers instead of turning the feature off. For example:

```
ddos_interval: 3000
ddos_count: 15
ddos_autoreset: 60000
```

These are example values, not official ones. Watch your console logs for the
first days after launch and adjust.

### Connection limits (MAXCONN)

Each rAthena program can only handle a fixed number of open sockets. By
default this is the system's `FD_SETSIZE`, which is usually 1024 on Linux. A
connection flood can fill those slots. When it happens, the console shows:

```
connect_client: New socket #... is greater than can we handle! Increase the value of MAXCONN ...
```

To raise it, rebuild with epoll and a higher limit, and raise the open files
limit (`ulimit -n`) for the user that runs rAthena:

```
./configure --enable-epoll --with-maxconn=8192
make clean && make server
```

`8192` is an example. The `configure` help says: "This will only be the
compile time limit, make sure you set the correct limit with ulimit on your
OS." Use `--enable-epoll` together with a higher `--with-maxconn`; the
default `select()` mode is built around `FD_SETSIZE`. The firewall's
per-source connection cap ([04 - Linux firewall](04-linux-firewall.md)) also
helps keep these slots free.

## login_athena.conf: registration, password guessing and ipban

File: `conf/login_athena.conf`. Override in `conf/import/login_conf.txt`.

### Registration flood

```
new_account: no
allowed_regs: 1
time_allowed: 10
```

- `new_account`: lets players create accounts from the client login screen
  with `_M` / `_F`. Default `no`. If you create accounts from a website
  instead, keep it `no`.
- `allowed_regs` / `time_allowed`: "the number of registrations allowed in
  time_allowed (in seconds)". Default: 1 per 10 seconds. Only matters if
  `new_account` is on.

If your website has a registration form, protect that form separately (for
example with a captcha). These settings do not cover it.

### Dynamic ipban after failed logins

```
ipban_enable: yes
ipban_dynamic_pass_failure_ban: yes
ipban_dynamic_pass_failure_ban_interval: 5
ipban_dynamic_pass_failure_ban_limit: 7
ipban_dynamic_pass_failure_ban_duration: 5
ipban_cleanup_interval: 60
log_login: yes
```

- After `ban_limit` (7) failed passwords within `ban_interval` (5 minutes),
  the IP is banned for `ban_duration` (5 minutes). Bans are stored in the
  `ipbanlist` table.
- `log_login` must stay `yes`. The conf file notes: "The login server needs
  the login logs to enable dynamic pass failure bans."
- Shared IPs apply here too: one person guessing passwords in a cafe can get
  the whole cafe banned for a few minutes. The defaults are a reasonable
  balance; do not make them much stricter.

### Other login settings worth knowing

| Setting | Default | Note |
|---------|---------|------|
| `use_dnsbl` / `dnsbl_servers` | `no` | Checks each new connection against DNS blacklists. Adds a DNS lookup per connection and can block real players on shared or dynamic IPs. Test before you rely on it. |
| `client_hash_check` / `client_hash` | `off` | Rejects clients whose MD5 hash does not match. The hash is reported by the client itself, so a modified client can send the expected value. Treat it as a filter for casual tampering, not as security. |
| `use_MD5_passwords` | `no` | Stores passwords as unsalted MD5 instead of plain text. Better than plain text, but weak by modern standards. It does not work with clients that use `<passwordencrypt>`. Whatever you choose, protect the database. |
| `group_id_to_connect` / `min_group_id_to_connect` | `-1` | Useful for a closed beta or maintenance: only accounts in a given group can log in. |

## Change the default server account s1 / p1

This is one of the most important changes, and many guides skip it.

How it works in rAthena:

- `sql-files/main.sql` creates account 1 with user `s1`, password `p1` and
  sex `S` (server).
- The char-server logs in to the login-server with the `userid` and `passwd`
  in `char_athena.conf` (defaults `s1` / `p1`).
- The map-server logs in to the char-server with the `userid` and `passwd` in
  `map_athena.conf`. The char-server compares them with its own `userid` and
  `passwd`.

The login and char ports are public. If you keep `s1` / `p1`, anyone can try
to register their own fake char-server or map-server with your servers.

Fix it in three places:

1. In the database (replace both values; keep each at most 23 characters,
   because rAthena reads them into 24-byte fields):

   ```sql
   UPDATE login
   SET userid = 'REPLACE_server_user', user_pass = 'REPLACE_long_random_password'
   WHERE account_id = 1 AND sex = 'S';
   ```

   If you turned on `use_MD5_passwords`, store the MD5 of the password
   instead: `user_pass = MD5('REPLACE_long_random_password')`.

2. `conf/import/char_conf.txt`:

   ```
   userid: REPLACE_server_user
   passwd: REPLACE_long_random_password
   ```

3. `conf/import/map_conf.txt` (same values):

   ```
   userid: REPLACE_server_user
   passwd: REPLACE_long_random_password
   ```

Restart login, char and map. Generate a random password with, for example,
`openssl rand -hex 11` (22 characters).

Also change the database password `ragnarok` used in `conf/inter_athena.conf`
(`login_server_pw`, `ipban_db_pw`, `char_server_pw`, `map_server_pw`,
`web_server_pw`, `log_db_pw`). Override them in `conf/import/inter_conf.txt`.
See [06 - Database](06-database.md).

## char_athena.conf and battle settings

| Setting | File | Default | Note |
|---------|------|---------|------|
| `max_connect_user` | `char_athena.conf` | `-1` (unlimited) | Maximum players online. `0` blocks normal players (maintenance). `gm_allow_group` sets which group can bypass it. |
| `pincode_enabled` | `char_athena.conf` | `yes` | PIN code at character select. Helps protect accounts with leaked passwords. Needs a client that supports it. |
| `min_chat_delay` | `conf/battle/client.conf` | `0` | Minimum milliseconds between chat messages. Messages faster than this are silently dropped. A small value (for example a few hundred ms) reduces chat spam. |

## Packet obfuscation

There is no `packet_obfuscation` setting in rAthena's conf files. In rAthena
it is a **compile-time** option in `src/config/packets.hpp`:

```
#if PACKETVER >= 20110817
	/// Comment to disable the official packet obfuscation support.
	/// This requires PACKETVER 2011-08-17 or newer.
	#ifndef PACKET_OBFUSCATION
		#define PACKET_OBFUSCATION
		// Define these inside src/custom/defines_pre.hpp or src/custom/defines_post.hpp
		//#define PACKET_OBFUSCATION_KEY1 <key1>
		...
```

What you need to know:

- It is the official Gravity scheme that scrambles the packet IDs the client
  sends to the map-server, using three keys.
- The default keys for each client date are listed in
  `src/map/clif_obfuscation.hpp`, which is public. Anyone can read them.
- For clients **after 2018-03-07** the default keys are all zero, because
  those clients do not obfuscate packets any more. rAthena's default
  `PACKETVER` is `20211103`, so on a default build it does nothing unless you
  set custom keys and patch your client to match.
- Custom keys go in `src/custom/defines_pre.hpp` (`PACKET_OBFUSCATION_KEY1`,
  `KEY2`, `KEY3`), and your client must be patched with the same keys.
  Then rebuild.

**Packet obfuscation is not a security boundary.** The keys are inside the
client program, so anyone with the client can recover them. It slows down
simple packet tools and some bots. It does not protect against DDoS, it does
not protect the login or char server, and it does not fix server bugs. See
[07 - Client protection](07-client-protection.md).

## Keep the server updated

rAthena does not publish numbered releases. "Updating" means pulling the
latest commits from the `master` branch and rebuilding. Fixes for security
bugs land as normal commits, so an old checkout stays vulnerable until you
update.

Basic update on Linux (from the rAthena wiki install guide):

```
cd ~/rAthena
git pull
./configure && make clean && make server
```

Use the same `./configure` options you used originally (for example
`--enable-epoll`). After updating, check `sql-files/upgrades/` for new
`upgrade_YYYYMMDD.sql` files and apply the ones newer than your last update
to your database. Back up the database first.

If you have local source changes, `git pull` may conflict. Keep your custom
changes in `src/custom/` and `conf/import/`, which are designed for that.

See [03 - Patch known exploits](03-patch-known-exploits.md) for the specific
security fixes you must have.

## Hercules note

- IP rules and ddos settings are in `conf/common/socket.conf`:
  `ip_rules: { enable: true; order: "deny,allow"; allow_list: (...); deny_list: (...) }`
  and `ddos: { interval: 3000; count: 5; autoreset: 600000 }`. The meaning is
  the same as in rAthena.
- Registration flood and ipban are in `conf/login/login-server.conf`:
  `allowed_regs`, `time_allowed`, and the `ipban` block with
  `dynamic_pass_failure { enabled, ban_interval, ban_limit, ban_duration }`.
- Packet obfuscation in Hercules **is** a runtime battle setting:
  `packet_obfuscation` in `conf/map/battle/client.conf`
  (0 = disabled, 1 = optional, 2 = enabled; default 2). The same limits apply:
  it is not a security boundary.
- Hercules publishes monthly tagged releases (for example `v2026.10`) on the
  `stable` branch. Stay on a recent one.
