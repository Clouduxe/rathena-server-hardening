# 07 - Client protection

Many server owners ask whether a client-side protection will "stop DDoS" or
"make the server safe". This page explains what these tools do and what they
cannot do. It does not recommend any product.

## The one thing to understand

**An attacker does not need your client.**

Your login, char and map servers are TCP ports on the internet. Anyone can
connect to them with their own program and send any bytes they want. A DDoS
tool does not run your patched client. The login server bug CVE-2025-58447
is triggered by one raw packet sent before login. Client-side protection
never sees any of this traffic.

So client-side protection is about **cheating by people who play through the
client**. It is not about attacks on your server.

## What is out there

| Kind | Examples | What it is |
|------|----------|------------|
| Official packet obfuscation | rAthena `PACKET_OBFUSCATION` (compile-time), Hercules `packet_obfuscation` (battle setting) | Scrambles packet IDs between client and map-server with three keys. Free, built in. See [02 - rAthena config](02-rathena-config.md#packet-obfuscation). |
| Client hash check | rAthena `client_hash_check` / `client_hash` in `login_athena.conf` | The login server rejects clients whose reported MD5 hash does not match. Free, built in. |
| Third-party anti-cheat | Commercial products; Gepard Shield is a well-known one in the RO community | A protected client plus matching server-side code. Products in this category typically add their own packet encryption, detection of known cheat and bot tools, and client or hardware identification for bans. Check each product's own documentation for what it actually does. |
| Your own launcher / patcher checks | Custom | File integrity checks before the client starts. |

## What these tools can do

- Make simple packet editing and replay tools stop working, until someone
  updates the tool.
- Detect or block known bot programs, speed hacks and memory editors.
- Make it harder to run a modified client (custom GRF edits, removed
  effects, see-through walls and similar).
- Give you more ban options than IP and account bans, depending on the
  product.

## What they cannot do

- **Stop a DDoS.** DDoS traffic does not come from your client. Not even
  partly.
- **Protect against server bugs.** Pre-auth bugs like CVE-2025-58447 are
  reached before any client check. Only updating rAthena fixes them.
- **Replace server-side checks.** Anything the client can do, a determined
  person can eventually do without the client. Rules that matter (item
  limits, trade checks, drop rates, script logic) must be enforced on the
  server.
- **Stay unbroken forever.** Keys and checks live on the player's computer.
  Built-in obfuscation keys for each client date are public in
  `src/map/clif_obfuscation.hpp`, and clients after 2018-03-07 do not use
  obfuscation by default at all. The client hash check trusts a value the
  client sends. Commercial products are updated more often, which is the main
  thing you pay for.

## How to decide

- First do the things that protect the server itself: update rAthena, change
  default credentials, close the database, set up the firewall. These are
  free and they block real attacks.
- Then decide on anti-cheat based on your server type. A low-rate server with
  a valuable economy attracts more botting than a high-rate PvP server, and
  the cost of a commercial product may or may not make sense.
- If you pay for a product, ask the vendor plainly what it does on the
  server side, what happens when its service is unreachable, and how fast it
  is updated after a new client or cheat appears.
- Whatever you use, keep server-side logs (`log_login`, rAthena's log
  database) so you can investigate cheaters after the fact.
