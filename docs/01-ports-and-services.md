# 01 - Ports and services

rAthena is several separate programs. Each one listens on its own TCP port.

## Default ports

| Program | Default port | Set in | Who connects to it |
|---------|--------------|--------|--------------------|
| login-server | 6900/tcp | `conf/login_athena.conf` (`login_port`) | Players, and your char-server |
| char-server | 6121/tcp | `conf/char_athena.conf` (`char_port`) | Players, and your map-server(s) |
| map-server | 5121/tcp | `conf/map_athena.conf` (`map_port`) | Players |
| web-server | 8888/tcp | `conf/web_athena.conf` (`web_port`) | Players' clients, only for some features (see below) |
| MariaDB / MySQL | 3306/tcp | MariaDB config | Only the rAthena programs. **Never the internet.** |

rAthena listens on IPv4 only. Players connect over IPv4 even if your VPS has
an IPv6 address.

### What must be public

- **6900, 6121, 5121**: yes. The client connects to the login server first,
  then to the char server, then to the map server. All three must be
  reachable from the internet.
- **8888 (web-server)**: only if your client needs it. The rAthena web-server
  answers HTTP requests for these features: user and character config
  (`/userconfig`, `/charconfig`), guild emblems (`/emblem`), party booking
  (`/party`) and merchant store (`/MerchantStore`). It is only enabled for
  clients newer than early 2020 (`WEB_SERVER_ENABLE` is `PACKETVER > 20200300`
  in `src/config/packets.hpp`). If your client does not use these features,
  do not run the web-server and keep 8888 closed. Remember that the 2025 SQL
  injection advisory (CVE-2025-58448) was in this web-server.
- **3306 (database)**: no. Never. See [06 - Database](06-database.md).
- **Admin panels** (phpMyAdmin, Adminer, control panel admin pages): do not
  leave them open to the whole internet. Restrict them by IP or put them
  behind SSH tunnels.

## The IP settings in the conf files

There are four IP settings. Two of them have confusing names, so read this
section slowly.

| Setting | File | What it means |
|---------|------|---------------|
| `bind_ip` | `login_athena.conf`, `char_athena.conf`, `map_athena.conf`, `web_athena.conf` | The local address this program **listens on**. Commented out by default, which means "listen on all addresses". |
| `login_ip` | `char_athena.conf` | The address the char-server uses to **connect to the login-server**. |
| `char_ip` | `char_athena.conf` | The **public** address of the char-server that is **sent to players**. Set this to your public IP. |
| `char_ip` | `map_athena.conf` | Different meaning! The address the map-server uses to **connect to the char-server**. |
| `map_ip` | `map_athena.conf` | The **public** address of the map-server that is **sent to players**. Set this to your public IP. |

The comments in the conf files say the same thing. For example,
`char_athena.conf` says for `char_ip`: "The IP address which clients will use
to connect. Set this to what your server's public IP address is."

### Put your changes in conf/import

Do not edit the main conf files directly. rAthena reads override files from
`conf/import/` (for example `conf/import/char_conf.txt`,
`conf/import/map_conf.txt`, `conf/import/login_conf.txt`,
`conf/import/packet_conf.txt`). These are created from `conf/import-tmpl/`
and are not overwritten when you update with `git pull`.

## Setup A: everything on one VPS

This is the most common setup and the easiest to secure.

`conf/import/char_conf.txt`:

```
// The char-server talks to the login-server over loopback.
login_ip: 127.0.0.1
// Sent to players. REPLACE with your VPS public IPv4 address.
char_ip: 203.0.113.50
```

`conf/import/map_conf.txt`:

```
// The map-server talks to the char-server over loopback.
char_ip: 127.0.0.1
// Sent to players. REPLACE with your VPS public IPv4 address.
map_ip: 203.0.113.50
```

Leave `bind_ip` commented out. The programs then listen on all addresses,
which is what you want: players reach them on the public IP, and the
programs reach each other on 127.0.0.1.

Common mistake: if you set `bind_ip` to your public IP, the programs no
longer listen on 127.0.0.1, so `login_ip: 127.0.0.1` and `char_ip: 127.0.0.1`
stop working. Either leave `bind_ip` unset, or point `login_ip` / `char_ip`
at the same address you bound to.

`203.0.113.50` is a documentation address. Replace it with your real public
IPv4 address.

## Setup B: login, char and map on different machines

When you split the programs across machines, the server-to-server traffic
uses the **same ports** as players: the char-server connects to the
login-server on 6900, and the map-server connects to the char-server on 6121.
A firewall cannot tell "my char-server" from "a player" by port alone.

What to do:

1. **Use a private network between your machines** if your provider offers
   one (often called a private network, VLAN or vSwitch). Give each machine a
   private address, for example in `10.0.0.0/24`.
2. **Point the inter-server settings at the private addresses.** For example,
   on the char-server machine set `login_ip` to the login machine's private
   address. On the map-server machine set `char_ip` (in `map_conf.txt`) to the
   char machine's private address.
3. **Keep the public settings public.** `char_ip` in `char_conf.txt` and
   `map_ip` in `map_conf.txt` must still be the public addresses, because
   those are sent to players.
4. **Add your private range as an `allow` rule** in
   `conf/import/packet_conf.txt` so rAthena's ddos check never blocks your own
   servers (see [02 - rAthena config](02-rathena-config.md)).
5. **Allow the private range in the firewall** (the `peers4` set in
   [`rathena.nft`](../configs/nftables/rathena.nft)).
6. **Change the default `s1` / `p1` server account.** This matters most here,
   because the login and char ports are public and they are also where server
   logins happen. See [02 - rAthena config](02-rathena-config.md#change-the-default-server-account-s1--p1).

If the database is on another machine, it must listen only on the private
address, and the firewall on the database machine must allow 3306 only from
your rAthena machines' private addresses. See [06 - Database](06-database.md).

## Check what is listening

Run this on the server:

```
sudo ss -tlnp
```

You want to see rAthena on 6900, 6121, 5121 (and 8888 only if you use it),
SSH on its port, and MariaDB on `127.0.0.1:3306` only. If you see
`0.0.0.0:3306` or `*:3306`, fix it now (see [06 - Database](06-database.md)).

From a different computer (not the server), you can check which ports are
reachable with `nmap`:

```
nmap -Pn -p 22,3306,5121,6121,6900,8888 203.0.113.50
```

Replace the address with your server's public IP. 3306 must show as
`filtered` or `closed`.

## Hercules note

Hercules uses the same default ports. The settings have the same names but
live in libconfig files: `conf/login/login-server.conf` (`bind_ip`,
`login_port`), `conf/char/char-server.conf` (`login_ip`, `bind_ip`,
`char_ip`, `char_port`) and `conf/map/map-server.conf` (`char_ip`,
`bind_ip`, `map_ip`, `map_port`). Values are quoted strings, for example
`char_ip: "203.0.113.50"`. Put overrides in the matching files under
`conf/import/`.
