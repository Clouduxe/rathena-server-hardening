# 05 - Kernel tuning

The file [`configs/sysctl/99-rathena-hardening.conf`](../configs/sysctl/99-rathena-hardening.conf)
sets a small number of safe Linux network values. Most modern distributions
already use some of them by default; setting them explicitly makes sure they
stay that way.

Kernel settings help your server survive small floods and stop a few old
tricks. They do not add bandwidth, and they cannot stop an attack that fills
your network link.

## Install

```
sudo cp configs/sysctl/99-rathena-hardening.conf /etc/sysctl.d/
sudo sysctl --system
```

Check a value:

```
sysctl net.ipv4.tcp_syncookies
```

> **Test first.** Apply the file on a test server or during a quiet hour.
> Then log in with a real game client and check that SSH, login, char and map
> all work. If something breaks, delete the file from `/etc/sysctl.d/` and
> reboot.

sysctl files do not support comments at the end of a line, so every reason
is on its own line above the setting.

## The values and why

| Setting | Value | Why |
|---------|-------|-----|
| `net.ipv4.tcp_syncookies` | `1` | When the queue of half-open connections is full, the kernel answers with SYN cookies instead of dropping new connections. This is the most important setting against SYN floods. |
| `net.ipv4.tcp_max_syn_backlog` | `4096` | A larger half-open queue for services that ask for one (SSH, nginx). See the note below about rAthena. |
| `net.ipv4.tcp_synack_retries` | `2` | Default is 5. Half-open connections from spoofed addresses are given up sooner. Real clients answer on the first try. |
| `net.ipv4.tcp_fin_timeout` | `15` | Default is 60. Orphaned connections in FIN-WAIT-2 are freed sooner. |
| `net.core.netdev_max_backlog` | `4096` | More room to queue incoming packets during short bursts. |
| `accept_redirects = 0` (v4, v6) | `0` | Ignore ICMP redirects, which could be used to change your routes. |
| `send_redirects = 0` | `0` | A server is not a router. |
| `accept_source_route = 0` (v4, v6) | `0` | Refuse packets where the sender chooses the route. |
| `net.ipv4.icmp_echo_ignore_broadcasts` | `1` | Do not answer pings to broadcast addresses. |
| `net.ipv4.icmp_ignore_bogus_error_responses` | `1` | Do not fill the log with bogus ICMP errors. |

### Why rAthena gets SYN cookies quickly

rAthena opens its listening sockets with `listen(fd, 5)`
(`src/common/socket.cpp`). The backlog of 5 is set by rAthena itself, so
raising `net.core.somaxconn` or `tcp_max_syn_backlog` does **not** give
rAthena a bigger queue. That is why `somaxconn` is not in this file.

What this means in practice: under even a small SYN flood, rAthena's queue
fills right away, and from then on the kernel relies on SYN cookies to keep
accepting real players. So `tcp_syncookies = 1` matters a lot for rAthena,
and it is on by default in most distributions. Keep it on.

## Optional settings

These are commented out in the file. Read this before enabling.

### nf_conntrack_max

```
net.netfilter.nf_conntrack_max = 262144
```

The firewall tracks every connection. If a flood fills the tracking table,
the kernel logs `nf_conntrack: table full, dropping packet` and new
connections fail, including real players. Raising the limit helps.

- The setting only exists when the `nf_conntrack` module is loaded. It is
  loaded once the nftables ruleset is active. If you enable this line and the
  module is not loaded yet at boot, `sysctl --system` prints an error for
  that line (the other lines still apply).
- Each entry uses a few hundred bytes of memory, but only while it is in
  use. 262144 entries is fine for a VPS with 2 GB of RAM or more. Use a
  lower number on smaller machines.
- Check usage with `cat /proc/sys/net/netfilter/nf_conntrack_count`.

### rp_filter

```
net.ipv4.conf.all.rp_filter = 1
net.ipv4.conf.default.rp_filter = 1
```

Strict reverse path filtering drops packets that arrive on an interface the
reply would not leave from. On a VPS with one network interface it has
little effect. With a public interface and a private network interface it
can break inter-server traffic if routing is not symmetric. Enable it only
if you understand your routing.

## Settings you should not copy from old guides

- `net.ipv4.tcp_tw_recycle`: removed from Linux in version 4.12. It used to
  break players behind NAT. Old guides still include it; `sysctl` will report
  it as unknown.
- Very large buffer sizes (`rmem_max`, `wmem_max` in the hundreds of MB):
  they do not help an RO server and use memory.
- Disabling ICMP completely: it breaks path MTU discovery and makes problems
  harder to debug.

## Hercules note

Hercules also calls `listen(fd, 5)` (`src/common/socket.cpp`), so the same
logic applies: SYN cookies matter more than queue sizes.
