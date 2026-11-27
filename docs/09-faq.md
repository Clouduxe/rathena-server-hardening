# 09 - FAQ

## How do I protect my Ragnarok private server from DDoS?

In layers, starting with what is free:

1. Update rAthena so one packet cannot crash it ([03](03-patch-known-exploits.md)).
2. Close everything except the game ports and SSH, and rate-limit new
   connections per IP ([04](04-linux-firewall.md)).
3. Turn on SYN cookies and the other kernel settings ([05](05-kernel-tuning.md)).
4. Tune rAthena's `ddos_*` settings and allow rules ([02](02-rathena-config.md)).
5. Keep your website and patcher on a different IP from the game server.

These handle small floods and abuse. Large attacks that fill your network
link can only be stopped by filtering on the network in front of your
server, which is something your hosting provider has to do.

## What ports does rAthena use?

| Port | Program |
|------|---------|
| 6900/tcp | login-server |
| 6121/tcp | char-server |
| 5121/tcp | map-server |
| 8888/tcp | web-server (optional, only for newer clients that use it) |
| 3306/tcp | MariaDB/MySQL (must **not** be public) |

Players need 6900, 6121 and 5121. Details in
[01 - Ports and services](01-ports-and-services.md). Hercules uses the same
defaults.

## Is my rAthena server vulnerable?

If your rAthena checkout is from before 12 October 2025, it is missing at
least one security fix. Four security advisories were published in 2025,
including CVE-2025-58447, a critical login server bug that can be triggered
before login (fixed 6 September 2025). Check with:

```
git merge-base --is-ancestor 2f5248b HEAD && echo fixed || echo VULNERABLE
```

Run it inside your rAthena folder. The full check for all four fixes is in
[03 - Patch known exploits](03-patch-known-exploits.md#am-i-vulnerable). If
you use a downloaded "pack" or ZIP, assume it is vulnerable and move to a
fresh `git clone`.

## Can a firewall stop a DDoS?

A firewall on your own server can stop **some** attacks: floods from a
small number of IPs, connection floods, login spam and scans. It cannot stop
a **volumetric** attack, where the amount of traffic is larger than your
network link. That traffic fills the link before it reaches your firewall,
so dropping it on the server changes nothing. See
[What a host firewall can and cannot do](../README.md#what-a-host-firewall-can-and-cannot-do).

## What are the rAthena VPS requirements?

From the rAthena README:

| Hardware | Minimum | Recommended |
|----------|---------|-------------|
| CPU | 1 core | 2 cores |
| RAM | 1 GB | 2 GB |
| Disk space | 300 MB | 500 MB |

Plus Linux with gcc 6 or newer and make, and MySQL 5 or newer or MariaDB 5
or newer. These numbers are for rAthena itself. MariaDB, a website or
control panel, backups and logs all need extra RAM and disk, so plan above
the minimum for a public server.

## Does rAthena's ddos_count setting protect me from DDoS?

Only a little. It runs inside rAthena after the connection is already open,
and it blocks single IPs that reconnect too fast. It does not stop SYN
floods or volumetric attacks. Set it too strict and it blocks players who
share an IP (internet cafes, mobile data). See
[02 - rAthena config](02-rathena-config.md#how-the-ddos-check-really-works).

## Will Gepard or packet obfuscation stop DDoS?

No. Client-side protection works against cheating through the client.
Attack traffic does not come from your client. See
[07 - Client protection](07-client-protection.md).

## Should I change port 6900 to something else?

It hides you from scanners that only check default ports, but the port is
written in every player's client config, so anyone who plays can find it.
It does not help against a targeted attack. It is not harmful either; if you
change it, change it in the conf files, the firewall rules and the client.

## Players from the same internet cafe cannot log in. Why?

Probably a per-IP limit: rAthena's `ddos_count`, the dynamic ipban after
failed logins, or the firewall's per-source rate limit. Many players share
one public IP in cafes and on mobile networks. Raise the limits a little
and watch the logs. See [02](02-rathena-config.md#recommended-changes) and
[04](04-linux-firewall.md).

## Does this guide work for Hercules?

Yes. Ports, firewall, kernel, database and the attack checklist are the
same. Setting names and file locations differ; each doc has a Hercules note.
