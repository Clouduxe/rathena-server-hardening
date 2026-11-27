# 04 - Linux firewall

The ruleset is in [`configs/nftables/rathena.nft`](../configs/nftables/rathena.nft).
It uses nftables, the standard firewall on current Debian and Ubuntu.

What it does, in short: drop everything coming in, except loopback, replies
to your own connections, needed ICMP, SSH from your admin IPs, and the three
game ports with per-IP limits. MariaDB (3306) is never opened.

Remember the limit from the [README](../README.md#what-a-host-firewall-can-and-cannot-do):
this firewall runs on your server, after traffic has already crossed your
network link. It cannot stop an attack that fills the link.

## Before you start

1. **Pick one firewall tool.** If `ufw` or `firewalld` is active, every
   active ruleset gets a vote: a packet dropped by any of them is dropped. An
   `accept` in this file does not override a `drop` somewhere else. Either
   use this ruleset and disable the other tool, or translate these rules into
   the tool you already use.

   ```
   sudo ufw status            # Ubuntu
   sudo systemctl status firewalld
   ```

2. **Docker users:** ports published by Docker (`-p` or `ports:` in compose)
   are handled by Docker's own NAT rules and do not pass through this
   `input` chain. This ruleset does not protect them. Bind published ports
   to `127.0.0.1` unless they really must be public. rAthena's
   `tools/docker/docker-compose.yml` publishes `3306:3306` for development;
   do not use it as-is on a public server.

3. **Have a way back in.** Open your provider's web console (VNC / serial
   console) in another tab before loading firewall rules.

## Install

```
sudo apt install nftables
sudo mkdir -p /etc/nftables.d
sudo cp configs/nftables/rathena.nft /etc/nftables.d/rathena.nft
sudo nano /etc/nftables.d/rathena.nft      # replace the admin IPs (see below)
sudo nft -c -f /etc/nftables.d/rathena.nft # syntax check only, loads nothing
```

Load it with a safety net. This schedules automatic removal of the table in
5 minutes, in case you lock yourself out:

```
sudo systemd-run --on-active=5min /usr/sbin/nft delete table inet rathena
sudo nft -f /etc/nftables.d/rathena.nft
```

Now open a **new** SSH session. If it works, cancel the rollback timer
(`systemd-run` printed its name, something like `run-r1234abcd.timer`):

```
sudo systemctl list-timers 'run-*'
sudo systemctl stop run-r1234abcd.timer    # use the name you see
```

Make it load at boot. On Debian and Ubuntu, `nftables.service` loads
`/etc/nftables.conf`. Add this line to the end of that file:

```
include "/etc/nftables.d/rathena.nft"
```

Then:

```
sudo nft -c -f /etc/nftables.conf
sudo systemctl enable --now nftables
```

Open `/etc/nftables.conf` and look at the top. On Debian and Ubuntu it
usually starts with a `flush ruleset` line, which deletes **all** tables
every time the service starts or restarts, including rules added by
fail2ban or Docker. If anything else on the server manages firewall rules,
delete the `flush ruleset` line. Your table does not need it, because
`rathena.nft` already replaces itself safely.

## The ruleset, block by block

### Safe reload header

```
table inet rathena
delete table inet rathena

table inet rathena {
```

The ruleset lives in its own table called `rathena`, in the `inet` family
(IPv4 and IPv6 together). It does **not** use `flush ruleset`, so it leaves
other tables alone. The first two lines create the table if it does not
exist and then delete it, so the full definition that follows always starts
clean. `nft -f` applies the whole file as one transaction, so there is no
moment with half-loaded rules.

### admin4 / admin6: who can use SSH

```
set admin4 {
    type ipv4_addr
    flags interval
    elements = { 203.0.113.10 }
}
```

`203.0.113.10` and `2001:db8::/64` are documentation addresses. **Replace
them** with your own IP or range. `flags interval` means you can use ranges
like `203.0.113.0/24`. Separate several entries with commas.

If your home IP changes often (common with residential ISPs), options are:
add your ISP's range, use a small VPN or jump server with a fixed IP, or use
your provider's web console when your IP changes. To add an address without
reloading:

```
sudo nft add element inet rathena admin4 { 198.51.100.20 }
```

(Also add it to the file, or it is lost on the next reload.)

If you do not have IPv6 at home, leave `admin6` as it is; nothing will match
it.

Whatever you choose, use SSH keys and set `PasswordAuthentication no` in
`/etc/ssh/sshd_config`.

### peers4: your other servers

Only for multi-machine setups (see
[01 - Ports and services](01-ports-and-services.md#setup-b-login-char-and-map-on-different-machines)).
Put your private network range here. Traffic from these addresses to the
game ports is accepted without rate limits. On a single VPS leave it empty.

### block4 / block6: manual blocklist

Empty by default. During an attack you can block an address for a set time:

```
sudo nft add element inet rathena block4 { 198.51.100.7 timeout 1h }
sudo nft list set inet rathena block4
```

Entries expire on their own. They are not saved to the file, so a reload
clears them.

### game4 / game6 and conn4 / conn6: filled automatically

These sets have `flags dynamic`, which means rules add entries to them as
traffic arrives. You never edit them by hand.

- `game4` / `game6` hold one rate limiter per (source address, destination
  port). `timeout 2m` removes idle entries.
- `conn4` / `conn6` count open connections per source address. They have no
  timeout on purpose; connection tracking removes entries when connections
  close.

### The input chain

```
type filter hook input priority 0; policy drop;
```

Applies to traffic coming **to** this server. `policy drop` means anything
not accepted by a rule below is dropped. Outgoing traffic is not filtered.

```
iif "lo" accept
```

Loopback. rAthena's programs talk to each other and to MariaDB over
`127.0.0.1`. Without this line, a single-VPS setup breaks.

```
ip saddr @block4 drop
ip6 saddr @block6 drop
```

The manual blocklist, checked early so it also cuts existing connections.

```
ct state invalid drop
tcp flags & (fin|syn|rst|ack) != syn ct state new drop
ct state established,related accept
```

- `invalid`: packets that do not belong to any valid connection. Drop.
- The second line drops TCP packets that try to start a new connection
  without being a plain SYN. Real clients always start with a SYN.
- `established,related`: replies and packets of connections that are
  already open. Accepting these early keeps the rest of the rules cheap,
  because only new connections reach them.

```
icmp type { destination-unreachable, time-exceeded, parameter-problem } accept
icmp type echo-request limit rate 5/second burst 10 packets accept
```

ICMP errors are needed for path MTU discovery and normal error handling.
Ping is allowed but rate-limited, so you and your players can still test
latency.

```
icmpv6 type { destination-unreachable, packet-too-big, time-exceeded,
  parameter-problem, nd-router-solicit, nd-router-advert,
  nd-neighbor-solicit, nd-neighbor-advert, mld-listener-query } accept
```

IPv6 does not work without neighbor discovery (`nd-*`). `packet-too-big` is
required for path MTU. `mld-listener-query` lets the router manage multicast
listeners; some providers' networks expect hosts to answer it. Dropping these
can make IPv6 fail in ways that are hard to debug.

```
tcp dport 22 ip saddr @admin4 accept
tcp dport 22 ip6 saddr @admin6 accept
```

SSH only from your admin addresses. Change `22` if your SSH runs on another
port. Everyone else is dropped by the policy, so SSH password-guessing bots
never reach `sshd`.

```
ip saddr @peers4 tcp dport { 6900, 6121, 5121 } accept
```

Your own servers on the private network skip the limits below.

```
meta nfproto ipv4 tcp dport { 6900, 6121, 5121 } ct state new
    add @conn4 { ip saddr ct count over 60 } counter drop
```

**Open-connection cap.** If one IP already has more than 60 open connections
to the game ports, new ones are dropped. A normal player needs only a few.
This protects rAthena's limited socket slots (see
[02 - rAthena config](02-rathena-config.md#connection-limits-maxconn)).
`60` is set high on purpose for shared IPs (cafes, CGNAT). Lower it if you
know your players do not share IPs.

```
meta nfproto ipv4 tcp dport { 6900, 6121, 5121 } ct state new
    update @game4 { ip saddr . tcp dport limit rate 20/minute burst 30 packets } accept
```

**New-connection rate limit.** Each source address may open up to 30 new
connections to each game port at once (the burst), then 20 per minute after
that. Connections within the limit are accepted. Connections over the limit
do not match this rule and fall to the next one:

```
tcp dport { 6900, 6121, 5121 } counter drop
```

which drops them and counts them. The IPv6 lines do the same for IPv6. rAthena
itself listens on IPv4 only, so the IPv6 game rules only matter if you later
run something that listens on IPv6.

Tuning: one player logging in normally opens one connection to each of
6900, 6121 and 5121. Reconnects after a disconnect add a few more. The
values here leave room for an internet cafe of about 20-30 players behind one
IP all logging in at once. If real players get blocked (they will see
"cannot connect to server" while others play fine), raise the burst. If
attackers from a few IPs get through, lower it.

```
# meta nfproto ipv4 tcp dport 8888 ct state new update @web4 { ... } accept
# tcp dport 8888 counter drop
```

**Web-server, off by default.** Uncomment both lines (and the `web4` set
near the top of the file) only if your client uses the rAthena web-server (see
[01 - Ports and services](01-ports-and-services.md#what-must-be-public)). The
client makes several HTTP requests in a row, so the limit is higher.

**3306 is never opened.** There is no rule for it, so the policy drops it.
If your database is on another machine, that machine needs its own firewall
that allows 3306 only from your rAthena machines' private addresses.

```
# limit rate 5/minute log prefix "rathena-drop: "
```

Optional. Logs up to 5 dropped packets per minute to the kernel log
(`sudo journalctl -k | grep rathena-drop`). Useful when debugging; leave it
off during attacks.

## Check that it works

```
sudo nft list table inet rathena        # rules and counters
sudo nft list set inet rathena game4    # current per-IP limiters
sudo nft list set inet rathena conn4    # current per-IP connection counts
```

The `counter` lines show how many packets each drop rule has caught. Test a
login from a normal client, and check from another computer that 3306 is not
reachable (see [01 - Ports and services](01-ports-and-services.md#check-what-is-listening)).

## Requirements

- A recent nftables and a kernel with `ct count` support (Linux 4.18 or
  newer).
- Run `sudo nft -c -f` on your own system before loading. Older nftables
  versions may reject some syntax; the error message shows the line.

## Hercules note

Nothing changes. Hercules uses the same default ports.
