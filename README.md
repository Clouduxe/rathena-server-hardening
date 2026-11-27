# rAthena server hardening guide

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

A practical guide to protecting a Ragnarok Online private server that runs
[rAthena](https://github.com/rathena/rathena) on a Linux VPS. It covers
ports, rAthena settings, known security bugs, an nftables firewall, kernel
settings, the database, client-side protection and what to do during an
attack. Notes for [Hercules](https://github.com/HerculesWS/Hercules) are
included where the settings differ.

rAthena settings are named as they appear in the rAthena source and conf
files, with the file they live in, so you can check them yourself.

## Who this is for

- You run (or are about to open) an RO private server on rAthena or Hercules.
- Your server is on a Linux VPS or dedicated server (Debian or Ubuntu in the
  examples).
- You are comfortable with SSH and editing text files, but you are not a
  network engineer.

## Quick start

Do these in order. Each step links to the full explanation.

1. **Update rAthena** to a build that includes the 2025 security fixes. The
   login server bug CVE-2025-58447 can crash your server with one packet,
   before anyone logs in. See [03 - Patch known exploits](docs/03-patch-known-exploits.md).
2. **Change the default server account `s1` / `p1`** and the default database
   password `ragnarok`. Anyone who knows the defaults can try to connect a fake
   char or map server. See [02 - rAthena config](docs/02-rathena-config.md#change-the-default-server-account-s1--p1).
3. **Keep MariaDB on localhost.** Port 3306 must never be reachable from the
   internet. See [06 - Database](docs/06-database.md).
4. **Open only the ports players need:** 6900, 6121 and 5121 (and 8888 only if
   your client uses the web server). See [01 - Ports and services](docs/01-ports-and-services.md).
5. **Load the nftables ruleset** in [`configs/nftables/rathena.nft`](configs/nftables/rathena.nft)
   after you replace the admin IP placeholders. See [04 - Linux firewall](docs/04-linux-firewall.md).
6. **Install the sysctl file** [`configs/sysctl/99-rathena-hardening.conf`](configs/sysctl/99-rathena-hardening.conf).
   See [05 - Kernel tuning](docs/05-kernel-tuning.md).
7. **Review `packet_athena.conf`** (ddos settings and allow rules). See
   [02 - rAthena config](docs/02-rathena-config.md#packet_athenaconf-ip-rules-and-ddos-settings).
8. **Set up daily database backups** and test a restore. See
   [06 - Database](docs/06-database.md#backups).
9. **Read the attack checklist before opening day.** See
   [08 - During an attack](docs/08-during-an-attack.md).

## Table of contents

| Doc | What it covers |
|-----|----------------|
| [01 - Ports and services](docs/01-ports-and-services.md) | Which ports rAthena uses, what must be public, `bind_ip` and the IP settings, private networks between servers |
| [02 - rAthena config](docs/02-rathena-config.md) | `packet_athena.conf` ddos settings, login flood and ipban settings, default credentials, packet obfuscation, connection limits, staying updated |
| [03 - Patch known exploits](docs/03-patch-known-exploits.md) | CVE-2025-58447 and the other 2025 rAthena advisories, how to check and update |
| [04 - Linux firewall](docs/04-linux-firewall.md) | The nftables ruleset, block by block |
| [05 - Kernel tuning](docs/05-kernel-tuning.md) | Safe TCP sysctl values and why |
| [06 - Database](docs/06-database.md) | MariaDB on localhost, least-privilege user, backups |
| [07 - Client protection](docs/07-client-protection.md) | What client-side protection can and cannot do |
| [08 - During an attack](docs/08-during-an-attack.md) | A calm checklist |
| [09 - FAQ](docs/09-faq.md) | Short answers to common questions |

Config files:

- [`configs/nftables/rathena.nft`](configs/nftables/rathena.nft) - host firewall ruleset
- [`configs/sysctl/99-rathena-hardening.conf`](configs/sysctl/99-rathena-hardening.conf) - kernel network settings

## What a host firewall can and cannot do

Be clear about this before you start, so you spend your time on the right
things.

**A firewall on your VPS can:**

- Close every port except the game ports and SSH, so MariaDB, admin panels
  and other services are not exposed.
- Limit how fast one IP address can open new connections, which slows down
  connection floods and login spam.
- Drop broken or invalid packets before they reach rAthena.
- Block specific IP addresses quickly during an incident.

**A firewall on your VPS cannot:**

- **Stop a volumetric DDoS.** If an attacker sends more traffic than your
  server's network link can carry, the link is full before any packet reaches
  your firewall. Dropping packets on the server does not make the link less
  full. Players will lag or disconnect no matter what rules you write.
- Tell a real player from an attacker who sends normal-looking game
  connections from many IP addresses.
- Fix bugs in rAthena. Only updating does that.

rAthena's own `ddos_*` settings are even more limited: they run inside the
server program, after the TCP connection is already open. They help against a
few noisy IPs, not against a real DDoS. See
[02 - rAthena config](docs/02-rathena-config.md#how-the-ddos-check-really-works).

Stopping volumetric attacks has to happen upstream of your server, on the
network in front of it. That is a question for your hosting provider.

## Notes for Hercules

Hercules uses the same default ports (6900, 6121, 5121) and has the same kinds
of settings, but the file layout and syntax are different (libconfig style).
Each doc has a Hercules note where it matters. The firewall, kernel, database
and attack checklist apply to both.

## Need network-level protection?

If your server is being hit by attacks that fill the network link, a host
firewall will not be enough. You need a provider that filters traffic before
it reaches your server. More information:
https://clouduxe.com/ddos-protection/game-servers

## Contributing

Corrections are welcome, especially with a link to the rAthena or Hercules
source that proves the point. See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE). rAthena and Hercules are separate projects under the GPL;
this guide only quotes setting names and small config excerpts.

---

Maintained by Clouduxe
