# 08 - During an attack

Attacks on opening day are common. Competing servers, banned players and
people who just want attention all know when you launch. Read this page
before launch, not during the attack.

## Before launch

- [ ] rAthena updated past all known advisories ([03](03-patch-known-exploits.md)).
- [ ] Default `s1` / `p1` and `ragnarok` passwords changed ([02](02-rathena-config.md#change-the-default-server-account-s1--p1)).
- [ ] Firewall loaded and tested from outside ([04](04-linux-firewall.md)).
- [ ] Database backed up, and a restore tested ([06](06-database.md#backups)).
- [ ] You can reach your provider's web console (VNC / serial) without SSH.
- [ ] You know how to contact your provider's support quickly, and what they
      do when your server is attacked (some providers switch off or "null
      route" an attacked IP to protect their network).
- [ ] Your website, forum and patch server are **not** on the same IP as the
      game server, so an attack on one does not take down the other.
- [ ] A place to talk to players that does not depend on your server (for
      example Discord or a Facebook page).

## Step 1: stay calm and get a shell

Do not restart everything over and over. Restarts drop every player and
make the database work harder, and the attack is usually still there when
the server comes back.

If SSH does not respond, use the provider's web console.

## Step 2: find out what kind of problem it is

Run these and write down the numbers:

```
uptime                                   # load average
free -m                                  # memory
ip -s link                               # packets and errors per interface
sudo ss -s                               # socket summary
sudo ss -tn state syn-recv | wc -l       # half-open connections
sudo ss -tn state established '( sport = :6900 or sport = :6121 or sport = :5121 )' | wc -l
cat /proc/sys/net/netfilter/nf_conntrack_count
sudo nft list table inet rathena         # look at the counter values on the drop rules
```

And check the rAthena consoles (or their logs) for:

- `connect_check: DDoS Attack detected from` (rAthena's own ddos check)
- `Increase the value of MAXCONN` (socket slots full)
- repeated failed logins from the same IPs

Now match what you see:

| What you see | Likely type | Can the server fix it? |
|--------------|-------------|------------------------|
| Everything is slow or unreachable, including SSH and ping. Packet counters in `ip -s link` climb very fast. CPU may be fine. | **Volumetric** (the network link is full) | **No.** Go to step 3B. |
| Many `syn-recv` sockets, game ports stop accepting players, SSH still works. | **SYN flood** | Partly. SYN cookies and the firewall help. Step 3A. |
| Many established connections from a few IPs, `MAXCONN` errors, `DDoS Attack detected` lines. | **Connection flood** | Mostly yes. Step 3A. |
| Server is reachable but login fails for everyone, failed-login lines, ipban entries growing. | **Login / application abuse** | Mostly yes. Step 3A. |
| A server program crashed (segmentation fault) right after a strange connection. | **Exploit of a server bug** | Yes, by updating. Step 3C. |

## Step 3A: things you can do on the server

Find the top source IPs on the game ports:

```
sudo ss -tn '( sport = :6900 or sport = :6121 or sport = :5121 )' \
  | awk 'NR>1 {split($5,a,":"); print a[1]}' | sort | uniq -c | sort -rn | head -20
```

Block the worst ones for an hour (the `block4` set is in
[`rathena.nft`](../configs/nftables/rathena.nft)):

```
sudo nft add element inet rathena block4 { 198.51.100.7 timeout 1h, 198.51.100.8 timeout 1h }
```

Be careful with IPs that have many connections but could be real players
behind a cafe or mobile network. Check the game: are these accounts playing
normally?

If many different IPs are each opening a few connections, temporarily
tighten the rate limit: edit the `limit rate 20/minute burst 30 packets`
values in `/etc/nftables.d/rathena.nft` (for example to `10/minute burst 10
packets`) and reload with `sudo nft -f /etc/nftables.d/rathena.nft`. Put the
values back when it is over, or cafe players will have trouble logging in.

If one server program is stuck (for example the login server does not
accept anything any more), restart **only that one**.

## Step 3B: volumetric attack

If the network link is full, nothing you do on the server helps, because
the traffic fills the link before your firewall sees it. Do not spend the
night tuning sysctl values.

1. Contact your provider. Tell them the time it started, the target IP, and
   what you see (for example "inbound traffic at link limit, all ports").
2. Ask whether your IP was null-routed. If it was, your server is cut off
   until the provider lifts it.
3. Tell your players what is happening and that their accounts and items are
   safe (they are; a DDoS does not touch your database).
4. Afterwards, decide whether you need hosting with network-level DDoS
   filtering in front of your server.

## Step 3C: crash from a server bug

1. Save the console output and any core dump.
2. Check you are past all fixes in [03 - Patch known exploits](03-patch-known-exploits.md).
3. Update, rebuild and restart. A crash that repeats on an updated server
   may be a new bug: report it privately to the rAthena team (start from the
   repository's [security page](https://github.com/rathena/rathena/security)),
   not in a public forum.

## Step 4: talk to your players

Short and honest is best:

> We are under a network attack. Accounts and items are safe. We are working
> with our host and will post updates here every 30 minutes.

Do not post technical details about your setup, and do not post your
server's IP in public channels if players connect through a domain name.

## Step 5: after it ends

- Write down when it started and ended, what you saw, and what helped.
- Put any temporary firewall changes back.
- Check that the database is consistent (log in a few accounts, check
  storage) and that the night's backup ran.
- Look at the `counter` values on the firewall drop rules and the rAthena
  logs to see whether your limits need adjusting.
- If attacks repeat and fill your link, a host firewall is not the answer;
  network-level filtering is.
