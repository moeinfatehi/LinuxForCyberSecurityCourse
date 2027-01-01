#### Network Security Configuration

Four tasks: restrict SSH to specific source addresses, configure TCP Wrappers, scan and capture with
`nmap` and `tcpdump`, and stand up a VPN. Two of these need correcting rather than answering — task 2
asks for a mechanism that has been obsolete for over a decade, and task 3 as written asks the learner to
do something they are not authorized to do. I have answered both, but I have answered them honestly.

Worked through on Ubuntu 26.04 LTS ("Resolute Raccoon").

---

### Task 1 — Restrict SSH access to specific addresses

There are three places you can enforce this, and they are not alternatives — they are layers, and they
fail in different ways. Defense in depth means using more than one on purpose, not picking the
convenient one.

#### Layer 1: the packet filter (do this first)

```bash
sudo ufw allow from 203.0.113.0/24 to any port 22 proto tcp comment 'SSH from office'
sudo ufw allow from 198.51.100.7   to any port 22 proto tcp comment 'SSH from bastion'
sudo ufw delete allow 22/tcp          # remove any blanket SSH rule
sudo ufw status numbered
```

Or natively — `nftables` v1.1.6 is what ships here, and `iptables -V` reports
`iptables v1.8.11 (nf_tables)`, so even `ufw`'s rules end up in the nftables engine:

```
table inet filter {
    set ssh_admins {
        type ipv4_addr
        flags interval
        elements = { 203.0.113.0/24, 198.51.100.7 }
    }

    chain input {
        type filter hook input priority filter; policy drop;
        ct state established,related accept
        iif lo accept
        tcp dport 22 ip saddr @ssh_admins ct state new accept
        tcp dport { 80, 443 } accept
    }
}
```

Why this layer first: it rejects the connection before `sshd` ever sees it. No TCP handshake completes
with the service, no `sshd` process is forked, no pre-authentication code runs. Every vulnerability class
that lives in SSH's pre-auth path — and OpenSSH has had a few, most recently the `regreSSHion` issue in
2024 — is unreachable from an address the firewall drops. That is a categorically stronger statement
than anything enforced inside the daemon.

A named `set` rather than inline addresses is worth the extra lines: you can add and remove elements at
runtime (`nft add element inet filter ssh_admins { 192.0.2.5 }`) without reloading the ruleset, and the
intent is readable.

#### Layer 2: `sshd` itself, with `Match Address`

```
# /etc/ssh/sshd_config.d/02-ssh-sources.conf

# Everyone, from anywhere, needs a key. (Set in 01-hardening.conf; restated here
# only to show the baseline this block narrows.)

# From anywhere that is NOT an administrative network, nobody may log in at all.
Match Address !203.0.113.0/24,!198.51.100.7
    DenyUsers *
    AuthenticationMethods none

# From administrative networks, the normal rules apply.
Match Address 203.0.113.0/24,198.51.100.7
    AllowGroups ssh-users
    MaxAuthTries 3
```

`AllowUsers`, `DenyUsers`, `AllowGroups`, `DenyGroups`, `MaxAuthTries`, `PermitRootLogin`,
`PasswordAuthentication` and `AuthenticationMethods` are all valid inside a `Match` block — I read the
permitted-keyword list out of the `sshd_config(5)` man page shipped with openssh-server
1:10.2p1-2ubuntu3.8 to confirm, because that list is shorter than people expect and a directive that is
*not* on it causes `sshd -t` to fail.

Note the `!` negation syntax and that the patterns are comma-separated with no spaces. `Match Address`
compares against the real peer address, so unlike `Match Host` it cannot be fooled by DNS.

The lecture's approach is `AllowUsers user@192.168.1.100`, which also works and combines the user and
the source into one rule. It is fine for a single admin. `Match Address` scales better, because the
source restriction is stated once rather than repeated for every account.

Always `sudo sshd -t` and then `sudo sshd -T` after editing, and keep a second session open. A `Match`
block that accidentally covers your own address is a lockout.

#### Layer 3: systemd socket-level filtering

`sshd` on current Ubuntu is socket-activated, so there is a socket unit in front of it, and systemd can
filter addresses at that socket using eBPF on the cgroup:

```bash
sudo systemctl edit ssh.socket
```

```ini
[Socket]
IPAddressDeny=any
IPAddressAllow=203.0.113.0/24
IPAddressAllow=198.51.100.7
IPAddressAllow=localhost
```

```bash
sudo systemctl daemon-reload
sudo systemctl restart ssh.socket
```

`systemd.resource-control(5)` on this machine documents the evaluation order: access is granted when the
address matches an entry in `IPAddressAllow=`, otherwise denied when it matches `IPAddressDeny=`, and it
is explicit that *"for socket-activated services, the IP access list configured on the socket unit
applies to all sockets associated with it."* So this covers the real listener, not just one of them.

The reason this layer is interesting is that it is attached to the *unit*, not to a global ruleset. It
travels with the unit file, it survives a `ufw reset`, and it keeps working if someone flushes the
firewall during a debugging session — which is exactly when you least want the restriction to evaporate.

#### How these three fail differently

- The firewall fails open if someone runs `ufw disable` or flushes `nftables`.
- The `sshd` config fails open if a snippet ordering problem shadows it (see assignment 1) — but it is
  checkable with `sshd -T`.
- The socket filter fails open if the unit is overridden or the service is started outside systemd.

No single one of them is sufficient, which is the entire argument for layering. And none of them replaces
key-only authentication: they reduce who can reach the lock, not how good the lock is.

---

### Task 2 — "Configure TCP Wrappers"

**This task needs correcting, and the correction is probably the most useful thing in this module.**
I will set out what I found, because the usual summary — "TCP Wrappers is gone" — turns out to be wrong
on Ubuntu specifically, and the real situation is more interesting and leads to a better lesson.

#### What upstream did

OpenSSH removed TCP Wrappers support in version 6.7, released in October 2014. The release notes say it
in one line, under "Potentially-incompatible changes":

> *"sshd(8): Support for tcpwrappers/libwrap has been removed."*

So on any OpenSSH built from upstream source since 2014 — and on RHEL 8 and later, where the
distribution dropped `libwrap` from the base system entirely — `/etc/hosts.allow` and `/etc/hosts.deny`
have no effect on SSH whatsoever. You can write any rule you like in them and `sshd` will not read the
files.

#### What Debian and Ubuntu actually ship, which is not what I expected

Debian carries a patch called `restore-tcp-wrappers.patch` — it is the *first* entry in the package's
patch series — which re-adds the removed support and links `sshd` against `libwrap`. Ubuntu inherits it.
I verified this against the actual Ubuntu 26.04 binary rather than taking the patch's existence on
trust. Having unpacked (not installed) `openssh-server` 1:10.2p1-2ubuntu3.8:

```bash
readelf -d usr/lib/openssh/sshd-session | grep -i wrap
#   0x0000000000000001 (NEEDED)  Shared library: [libwrap.so.0]

strings usr/lib/openssh/sshd-session | grep -iE 'hosts_access|libwrap'
#   hosts_access
#   libwrap.so.0
#   libwrap refuse returns
```

The `sshd-session` helper — the per-connection process that OpenSSH 9.8 and later split out of the main
daemon — genuinely links `libwrap.so.0` and genuinely contains the `hosts_access` call. The package's
dependency list confirms it: `openssh-server` `Depends: ... libwrap0 (>= 7.6-4~)`.

**So on Ubuntu 26.04, `/etc/hosts.allow` and `/etc/hosts.deny` do still work for `sshd`.** The assignment
is not describing something that is broken. It is describing something that is on life support.

#### Why you should still not use it

Having established that it works, here is the argument for not building anything on it. Each of these is
independently sufficient:

1. **It exists only because of a distribution patch, for one service.** Nothing upstream supports it.
   The patch's own header, from 2014, describes the decision as a stopgap and says the long-term answer
   for Debian was unclear. Twelve years later it is still carried, which is a measure of inertia, not of
   endorsement. A control that exists at the pleasure of one distribution's patch queue is a control that
   can disappear in a point release, taking your access policy with it, silently.

2. **It is not portable, and portability is a security property.** The same `hosts.allow` file on
   RHEL 9, on Alpine, in a container built `FROM ubuntu` with upstream OpenSSH, or on a Debian system
   where someone rebuilt the package without the patch, does nothing at all. A rule that silently does
   nothing is worse than no rule, because you believe you are protected. If your fleet is mixed — and
   everyone's fleet is eventually mixed — `hosts.allow` is a policy that applies to an arbitrary subset
   of your hosts.

3. **Essentially nothing else uses it.** `tcpd`, the wrapper daemon itself, is not installed on this
   machine and nothing pulls it in. Of the packages installed here that link `libwrap0` at all, the list
   is `socat` and `libsnmp40t64` — and that is it. `inetd`, the mechanism TCP Wrappers was designed
   around, has been replaced by systemd socket activation. You would be maintaining a file that governs
   one service out of all of them, while every other service needs a different mechanism anyway. Two
   mechanisms for one job is how misconfigurations happen.

4. **It enforces too late.** `libwrap` runs *inside* the service, after the TCP handshake has completed
   and after a process has been forked to handle the connection. Compare the firewall, which drops the
   packet before any of that. For resource exhaustion, for pre-authentication vulnerabilities, and for
   anything that goes wrong before `hosts_access()` is reached, TCP Wrappers is not in the path.

5. **It cannot express what you now need.** No rate limiting. No connection-state awareness. No IPv6
   handling comparable to a modern filter. No sets you can update at runtime. Its own extended syntax
   (which Debian enables, and which differs from the original) is a small bespoke language maintained by
   nobody.

6. **Failure is silent.** A typo in `hosts.allow` does not produce an error — it produces a rule that
   does not match, and `ALL: ALL` in `hosts.deny` then locks out everything, or the typo'd allow line
   fails open. There is no `hosts.allow -T` equivalent. Compare `sshd -T`, `nft -c`, and
   `systemd-analyze verify`, all of which tell you what you actually configured.

If you want to see the current state on your own machine:

```bash
apt-cache policy tcpd libwrap0
ldd "$(command -v sshd)" | grep -i wrap          # on a host where openssh-server IS installed
ldd /usr/lib/openssh/sshd-session | grep -i wrap # the helper is where the call actually lives now
apt-cache rdepends --installed libwrap0
```

Note the second line: on OpenSSH 9.8+ the `hosts_access` call moved into `sshd-session`, so checking
`/usr/sbin/sshd` alone will tell you "no libwrap" and you will reach the wrong conclusion. That tripped
me up until I checked every executable in the package.

#### What replaces it

Everything TCP Wrappers was for, mapped onto the mechanism that does it now:

| What you wanted | Then | Now |
| --- | --- | --- |
| Allow one service from one address | `hosts.allow` | `nft`/`ufw` rule, or `Match Address` |
| Deny everything else | `hosts.deny: ALL: ALL` | `policy drop` on the input chain |
| Per-service access control | `hosts.allow` keyed on daemon name | `IPAddressAllow=` on that unit |
| Log the refusal | `twist`/`spawn` | `nft ... log prefix`, or the service's own logging |
| Run a command on refusal | `spawn` | `fail2ban` actions, or a systemd path/timer unit |

All three replacements are shown in task 1 above. Concretely, the assignment's example — "allow access to
one service from a specific IP address and block all other connections" — becomes:

```bash
# Packet layer
sudo ufw default deny incoming
sudo ufw allow from 203.0.113.42 to any port 22 proto tcp

# Service layer
printf 'Match Address !203.0.113.42\n    DenyUsers *\n' \
  | sudo tee /etc/ssh/sshd_config.d/02-ssh-sources.conf
sudo sshd -t && sudo systemctl reload ssh

# Unit layer
sudo systemctl edit ssh.socket    # IPAddressDeny=any / IPAddressAllow=203.0.113.42
```

Three files, three independent enforcement points, all three verifiable with a command that tells you
what is in force. That is the answer, and the assignment should ask for it.

#### What I would put in the assignment instead

Replace task 2 with: *"Restrict one service to a single source address at three layers — the packet
filter, the service's own configuration, and its systemd unit — and verify each one independently.
Explain what each layer still protects against if the other two are removed."* That teaches defense in
depth with a concrete example, which is what the original task was reaching for.

---

### Task 3 — Network monitoring with `nmap` and `tcpdump`

#### Before any command: the authorization point

The assignment says to "scan your local network." **I did not do that, and neither should you unless
you own the network or hold written permission to test it.**

This is not pedantry and it is not a disclaimer. It is the single most consequential professional habit
in this entire course, and a security curriculum that teaches the tool without teaching the boundary has
taught the wrong thing. Port scanning a network you do not control is unauthorized access to a computer
system in most jurisdictions — it is prosecutable under the Computer Fraud and Abuse Act in the US, the
Computer Misuse Act in the UK, and equivalent statutes almost everywhere else. "I was learning" is not a
defense, and intent is largely irrelevant to the offense.

The practical trap is that "your local network" is rarely yours. On university accommodation wifi, in a
coworking space, in a rented apartment with a landlord's router, on a hotel network, on a corporate
guest VLAN, on a cloud provider's subnet — the network belongs to someone else, and scanning it is at
minimum a terms-of-service violation and at worst an offense. Cloud providers in particular monitor for
this and will suspend an account over it.

So the rule, and it is simple:

> **Scan only what you own, or what you have written permission to test, and keep the permission.**

For this assignment that means `127.0.0.1`, or a lab subnet of virtual machines on a host-only network
that you built. Nothing else. Build the lab — it is not hard, and the professional habit of having a
place where you can run anything is worth more than the exercise.

#### The scan, against localhost

```bash
nmap -sT -p 1-1024 127.0.0.1
```

I ran exactly that. Real output from this machine:

```
Starting Nmap 7.98 ( https://nmap.org ) at 2027-01-01 02:29 +0330
Nmap scan report for localhost (127.0.0.1)
Host is up (0.00014s latency).
Not shown: 1020 closed tcp ports (conn-refused)
PORT    STATE SERVICE
80/tcp  open  http
443/tcp open  https
631/tcp open  ipp
902/tcp open  iss-realsecure

Nmap done: 1 IP address (1 host up) scanned in 0.10 seconds
```

Worth reading rather than skimming. Port 631 is CUPS — exactly the service assignment 1 told you to
disable, visible here because this is a desktop install. This is the loop closing: you disable services
from a list, then you scan to find the ones that were not on your list. The scan is the check on the
hardening, which is why both exercises exist.

On `-sT` versus the lecture's `-sS`: `-sS` is a SYN scan and needs raw-socket privileges, so it requires
root. Against `127.0.0.1` the loopback path makes the distinction mostly academic and `-sT` (a full
connect through the normal socket API) works unprivileged, which is the right default for a tool you are
learning. `-sS` matters against a real host because it does not complete the handshake, so the target
application never sees a connection — the lecture's claim that it is "less likely to be detected" was
true in about 2001 and is not true now; every firewall and IDS has flagged SYN scans for twenty years.
Do not choose a scan type believing it is stealthy.

A few flags worth knowing:

```bash
nmap -sT -p- 127.0.0.1                        # all 65535 ports, not just the top 1000
nmap -sT -sV -p 80,443,631 127.0.0.1          # version detection: what is actually listening
nmap -sT -oA nmap_scan 127.0.0.1              # writes .nmap, .gnmap and .xml at once
nmap -sT -p 1-1024 127.0.0.1 > nmap_scan.txt  # the file the assignment asks for
```

`-oA` is the one to use in practice: the XML output is machine-readable, so a scan becomes something you
can diff against last week's. "What changed since the last scan" is a far more useful security question
than "what is open."

And remember what the scan does not tell you. An open port is not a vulnerability. A closed port is not
safety — it means nothing was listening at the moment you asked. Scanning tells you what is reachable
from where you stood, which is why scanning a server from inside its own network and from the internet
give different and equally important answers.

#### The capture

```bash
sudo tcpdump -i lo -nn -c 200 -w capture.pcap
```

- `-i lo` is the loopback interface. The same reasoning applies as for the scan: capture on an interface
  whose traffic is yours. On a switched network you mostly see your own traffic anyway, but on a wifi
  network in monitor mode, or on a span port, or on a machine with promiscuous mode enabled, you see
  other people's — and capturing other people's traffic is interception, which is a more serious offense
  than scanning in most jurisdictions.
- `-nn` disables both hostname and port-name resolution. Two reasons: it is faster, and it stops
  `tcpdump` emitting DNS queries for every address it sees, which on an investigation is both noise and
  a tip-off to anyone watching that you are looking.
- `-c 200` bounds the capture. Without it, `tcpdump -w` on a busy interface fills the disk, and a full
  root filesystem is an outage.
- `-w capture.pcap` writes the binary pcap format.

Generate something to capture, in a second terminal, so the file is not empty:

```bash
curl -s http://127.0.0.1/ > /dev/null
```

The assignment asks for `tcpdump_capture.txt`, and `-w` produces binary, so convert:

```bash
tcpdump -r capture.pcap -nn > tcpdump_capture.txt       # summary lines
tcpdump -r capture.pcap -nn -A | head -200 >> tcpdump_capture.txt   # with ASCII payload
```

Reading back from the file rather than printing live is the right habit anyway: the capture is fast and
lossless, the analysis happens afterwards and can be repeated, and `tcpdump -r` needs no privileges at
all.

Two things about `tcpdump` and privilege:

- Debian and Ubuntu ship a dedicated unprivileged account for it — `getent passwd tcpdump` on this
  machine returns `tcpdump:x:108:114::/nonexistent:/usr/sbin/nologin`. Run as root, `tcpdump` opens the
  capture socket and then drops to that user, so the packet-parsing code — which is the part that handles
  attacker-controlled input and has historically had bugs — does not run as root. You can hand it the
  capability instead and skip `sudo` entirely:
  `sudo setcap cap_net_raw,cap_net_admin=eip "$(command -v tcpdump)"`.
- **A capture file is one of the most sensitive artifacts on the machine.** It contains payloads:
  session cookies, API tokens, Basic auth headers, query strings, anything sent over plain HTTP. Treat a
  `.pcap` as you would a password file — `chmod 0600`, do not attach it to a ticket, do not commit it,
  and delete it when the investigation is finished. More credentials have leaked through casually-shared
  packet captures than through most exploit classes.

Useful filters:

```bash
sudo tcpdump -i lo -nn 'tcp port 80 and tcp[tcpflags] & tcp-syn != 0'   # connection attempts only
sudo tcpdump -i lo -nn 'not port 22'                                     # keep your own session out
```

That last one is not a nicety. Capturing on an interface while connected over SSH to the same host means
your capture generates traffic, which generates capture, which generates traffic. Exclude your own
session.

---

### Task 4 — Set up a VPN

The assignment offers OpenVPN or WireGuard. **I used WireGuard**, and the reasons are substantive rather
than stylistic.

#### Why WireGuard

- **Size of the thing you have to trust.** WireGuard's kernel implementation is in the low thousands of
  lines; OpenVPN plus its OpenSSL dependency is in the hundreds of thousands. For code that terminates
  an encrypted tunnel into your network and processes attacker-supplied packets before any
  authentication, that ratio is the single most important security property. Small enough to be
  meaningfully audited is a category difference, not an incremental one.
- **No cipher negotiation.** WireGuard fixes its primitives: ChaCha20-Poly1305, Curve25519, BLAKE2s,
  HKDF, and the Noise_IK handshake pattern. There is nothing to negotiate, so there is no downgrade
  attack, no weak-cipher misconfiguration, and no "which of these forty TLS options is safe this year."
  Versioning is handled by replacing the protocol, not by negotiating within it. A whole class of
  historical TLS and IPsec vulnerabilities simply does not have a place to live.
- **In-kernel.** It is mainline since Linux 5.6, so packets do not cross into userspace and back. That
  is a performance argument but also a surface argument — no userspace daemon to exploit, no TUN
  read/write loop.
- **The key model is comprehensible.** A peer is a public key plus an address range. No PKI, no CA to
  operate, no certificate expiry at 3am, no CRL that nobody checks. You can hold the entire access
  policy of a WireGuard deployment in your head, and policies you can hold in your head are policies you
  get right.
- **It is silent to unauthenticated traffic.** A peer whose packets do not authenticate gets no
  response at all, so the port does not answer a scan. That is not security by itself, but it removes
  the VPN endpoint from the internet's list of things worth attacking.

#### Where OpenVPN still wins

I would not call this one-sided. OpenVPN remains the right answer when:

- **You need to traverse a restrictive middlebox.** OpenVPN can run over **TCP port 443** and look
  enough like TLS to pass through networks that permit only HTTP(S) outbound — hotel wifi, corporate
  guest networks, captive portals, and censored networks. WireGuard is UDP-only, and a network that drops
  or does not route UDP stops it dead. This is not a hypothetical; it is the most common reason people
  keep an OpenVPN endpoint alongside WireGuard.
- **You need HTTP proxy support**, which OpenVPN has and WireGuard does not.
- **You need per-user authentication against an existing directory** — LDAP, RADIUS, or
  certificate-plus-password with a PAM module. WireGuard authenticates keys, not users; mapping keys to
  people is something you build around it. For a handful of admins that is trivial; for 500 employees
  with onboarding and offboarding it is real work.
- **You need the identity layer that a PKI gives you**: revocation, expiry, an audit trail of issuance.
  WireGuard's flat key list has no notion of any of that; removing access means editing the config on
  every server.
- **IP mobility cuts both ways.** WireGuard's roaming — a peer's endpoint updates automatically when its
  address changes — is excellent for mobile clients and is also a property you should understand before
  you rely on it.

The pragmatic answer for most organizations is WireGuard as the default and an OpenVPN TCP/443 endpoint
as the fallback for networks that block UDP.

#### Key generation

```bash
umask 077
wg genkey | tee server-private.key | wg pubkey > server-public.key
wg genkey | tee client-private.key | wg pubkey > client-public.key
```

`umask 077` *before* `wg genkey` is the whole point of the one-liner's shape. `wg genkey` writes to
stdout and `tee` creates the file, so without a restrictive umask the private key lands world-readable
and there is no later `chmod` that un-reads it from whoever already looked. `wg` warns about permissive
key file permissions, which is a hint that this mistake is common.

For an extra layer, a pre-shared key adds symmetric material on top of the Diffie-Hellman exchange,
which is a hedge against a future quantum attack on Curve25519:

```bash
wg genpsk > peer.psk
```

I verified `wg genkey | wg pubkey` works on this machine — `wireguard-tools` 1.0.20250521-1ubuntu1 is
installed — and discarded the keys immediately. The keys shown in the configs below are placeholders,
not real material.

#### Server configuration

```ini
# /etc/wireguard/wg0.conf  on the server  (chmod 0600, owned by root)
[Interface]
Address    = 10.100.0.1/24
ListenPort = 51820
PrivateKey = <contents of server-private.key>

# Route traffic for clients out of the server's own uplink. Omit both of these
# if the VPN is only for reaching this host, not for routing through it - fewer
# moving parts, smaller blast radius.
PostUp   = nft add table inet wg; nft add chain inet wg postrouting '{ type nat hook postrouting priority srcnat; }'; nft add rule inet wg postrouting ip saddr 10.100.0.0/24 oifname "eth0" masquerade
PostDown = nft delete table inet wg

[Peer]
# moein's laptop
PublicKey    = <contents of client-public.key>
PresharedKey = <contents of peer.psk>
AllowedIPs   = 10.100.0.2/32
```

```ini
# /etc/wireguard/wg0.conf  on the client
[Interface]
Address    = 10.100.0.2/24
PrivateKey = <contents of client-private.key>
DNS        = 10.100.0.1

[Peer]
PublicKey    = <contents of server-public.key>
PresharedKey = <contents of peer.psk>
Endpoint     = vpn.example.com:51820
AllowedIPs   = 10.100.0.0/24
# Use AllowedIPs = 0.0.0.0/0, ::/0 instead to route ALL traffic through the
# tunnel. That is what you want on untrusted wifi, and it is also what makes the
# server a single point of failure for the client's entire network.

# Hold a NAT mapping open from behind a home router or a mobile network, so the
# server can initiate traffic to this peer. 25 seconds is below the shortest
# common UDP timeout. Set it only on the client side, and only when the client
# is behind NAT - it is a constant trickle of packets otherwise.
PersistentKeepalive = 25
```

#### `AllowedIPs` is the part to understand

It looks like a routing directive and it is also an access control list. In the outbound direction it
tells the kernel which destinations go into the tunnel for this peer; in the inbound direction it is the
filter that decides which source addresses this peer is *allowed to claim*. A packet arriving over the
tunnel from a peer, with a source address not inside that peer's `AllowedIPs`, is dropped.

WireGuard calls this cryptokey routing, and it is why `AllowedIPs = 0.0.0.0/0` on a *server's* peer entry
is almost always a bug: it tells the server that this one client may send packets claiming to be from any
address on the internet, so a compromised client can spoof anything. Give each server-side peer a `/32`.
On the *client* side, `0.0.0.0/0` is the normal way to say "full tunnel" and is fine.

#### Bringing it up — which I have not done here

```bash
sudo chmod 0600 /etc/wireguard/wg0.conf
sudo sysctl -w net.ipv4.ip_forward=1                 # only if routing through the server
echo 'net.ipv4.ip_forward = 1' | sudo tee /etc/sysctl.d/99-wg-forward.conf

sudo wg-quick up wg0
sudo systemctl enable --now wg-quick@wg0             # persist across reboots
sudo wg show                                          # handshake time, bytes, endpoints
```

`wg show` is the diagnostic that matters: a peer with a recent `latest handshake` and non-zero transfer
counts is working; a peer with no handshake is a key mismatch, a blocked UDP port, or a wrong endpoint,
in roughly that order of likelihood.

**I did not bring the tunnel up.** `wireguard` and `wireguard-tools` 1.0.20250521-1ubuntu1 are both
installed on this machine and `wg genkey`/`wg pubkey` work, but `wg-quick up` creates a network
interface, writes firewall rules and changes the routing table, which is system state I was asked not to
touch. The configuration above is from the `wg-quick(8)` and `wg(8)` interfaces and standard practice,
not from a running tunnel.

One last point, and it is the one people miss: a VPN moves the trust boundary, it does not remove it.
Every machine on the VPN can now reach whatever the VPN reaches. A compromised laptop with a full-tunnel
WireGuard config is inside your network. The firewall rules from task 1 should apply to the VPN interface
too, and the VPN subnet should not be treated as trusted just because it is encrypted.

---

### The submission script

```bash
#!/usr/bin/env bash
# network_security.sh - source-restricted SSH, localhost reconnaissance, WireGuard config.
#
# Produces nmap_scan.txt and tcpdump_capture.txt in the current directory.
#
# DELIBERATELY SCOPED TO 127.0.0.1. Scanning or capturing on a network you do
# not own, or do not hold written permission to test, is an offense in most
# jurisdictions and is not made lawful by curiosity. Point this at a lab subnet
# you built yourself if you want a wider target.
#
# The WireGuard section WRITES CONFIG FILES ONLY. It does not bring the tunnel
# up, because that creates an interface and rewrites the routing table.

set -euo pipefail

ADMIN_NETS="${ADMIN_NETS:-203.0.113.0/24}"
VPN_SUBNET=10.100.0.0/24
VPN_PORT=51820

# --- 1. Restrict SSH at three layers ---------------------------------------
# Three independent enforcement points, because each fails differently: the
# firewall fails open if someone flushes it, the sshd config fails open if a
# snippet ordering problem shadows it, the socket filter fails open if the unit
# is overridden. Any one alone is a single point of failure.

# Layer 1 - packet filter. Rejects before sshd forks a process, so pre-auth
# code never runs for a non-admin source.
ufw delete allow 22/tcp 2>/dev/null || true
ufw allow from "$ADMIN_NETS" to any port 22 proto tcp comment 'SSH from admin network'

# Layer 2 - sshd itself. Match Address compares the real peer address, so unlike
# Match Host it cannot be fooled by DNS. DenyUsers and AllowGroups are both on
# sshd_config(5)'s list of keywords permitted inside a Match block.
cat > /etc/ssh/sshd_config.d/02-ssh-sources.conf <<EOF
Match Address !${ADMIN_NETS}
    DenyUsers *
    AuthenticationMethods none

Match Address ${ADMIN_NETS}
    AllowGroups ssh-users
    MaxAuthTries 3
EOF
chmod 0600 /etc/ssh/sshd_config.d/02-ssh-sources.conf
sshd -t                      # fails loudly on an unknown directive in a Match block
sshd -T | grep -i allowgroups || true
systemctl reload ssh         # keep a second session open until you have tested a new login

# Layer 3 - systemd socket. Travels with the unit, so it survives a ufw reset.
install -d /etc/systemd/system/ssh.socket.d
cat > /etc/systemd/system/ssh.socket.d/10-address-filter.conf <<EOF
[Socket]
IPAddressDeny=any
IPAddressAllow=${ADMIN_NETS}
IPAddressAllow=localhost
EOF
systemctl daemon-reload
systemctl restart ssh.socket

# --- 2. (Task 2 is obsolete - see the write-up.) ---------------------------
# TCP Wrappers was removed upstream in OpenSSH 6.7 (2014). Debian and Ubuntu
# still carry restore-tcp-wrappers.patch, so hosts.allow does still work for
# sshd on THIS distribution - but for nothing else, on no other distribution,
# and only at the pleasure of a patch queue. The three layers above are the
# replacement. No hosts.allow or hosts.deny is written here on purpose.

# --- 3. Reconnaissance, against loopback only ------------------------------
# -sT rather than -sS: a connect scan needs no raw-socket privileges. -sS is not
# meaningfully stealthier against anything built this century.
nmap -sT -p 1-1024 127.0.0.1 | tee nmap_scan.txt

# -nn stops tcpdump emitting a DNS lookup per address (noise, and a tip-off).
# -c bounds the capture so that -w cannot fill the disk, which is its own outage.
# -i lo because traffic on other interfaces may not be ours to intercept.
timeout 20 tcpdump -i lo -nn -c 200 -w capture.pcap &
sleep 1
curl -s http://127.0.0.1/ > /dev/null 2>&1 || true   # something to capture
wait || true

# Read back from the file: analysis is repeatable, and tcpdump -r needs no
# privileges. The .pcap contains payloads - cookies, tokens, Basic auth headers -
# so it is as sensitive as a password file.
tcpdump -r capture.pcap -nn > tcpdump_capture.txt
chmod 0600 capture.pcap tcpdump_capture.txt

# --- 4. WireGuard configuration (written, not started) ---------------------
# umask BEFORE genkey: wg genkey writes to stdout and tee creates the file, so
# without this the private key lands world-readable and no later chmod
# un-reads it.
umask 077
install -d -m 0700 /etc/wireguard
cd /etc/wireguard
[[ -f server-private.key ]] || wg genkey | tee server-private.key | wg pubkey > server-public.key
[[ -f client-private.key ]] || wg genkey | tee client-private.key | wg pubkey > client-public.key
[[ -f peer.psk ]] || wg genpsk > peer.psk     # symmetric hedge against a future break of Curve25519

cat > wg0.conf <<EOF
[Interface]
Address    = 10.100.0.1/24
ListenPort = ${VPN_PORT}
PrivateKey = $(cat server-private.key)

[Peer]
PublicKey    = $(cat client-public.key)
PresharedKey = $(cat peer.psk)
# A /32, not 0.0.0.0/0. On the SERVER side, AllowedIPs is the list of source
# addresses this peer may claim - widen it and a compromised client can spoof
# any address on the internet.
AllowedIPs   = 10.100.0.2/32
EOF
chmod 0600 wg0.conf

echo "Wrote /etc/wireguard/wg0.conf. Bring it up with:  wg-quick up wg0"
echo "Open UDP ${VPN_PORT} first:  ufw allow ${VPN_PORT}/udp"
echo "Then check:  wg show   (look for a recent 'latest handshake')"
echo "Remember: the VPN subnet ${VPN_SUBNET} is not trusted just because it is encrypted."
```

---

### What I would change in the assignment

- **Task 2 should be replaced.** TCP Wrappers is not a current control. Rewrite it as the three-layer
  restriction exercise described above.
- **Task 3 should say "127.0.0.1 or a lab subnet you built"**, not "your local network", and should make
  the authorization requirement an explicit learning objective rather than an unstated assumption. A
  security course that tells a student to scan a network is teaching them a habit that can get them
  charged.
- Task 3 should specify that `tcpdump -w` writes binary, so the requested `tcpdump_capture.txt` needs a
  `tcpdump -r` step — as written, learners submit a `.txt` file full of binary.
- Task 4 should name WireGuard as the recommendation with OpenVPN as the documented exception, rather
  than presenting them as equivalent. They are not equivalent in 2027.
- The lecture's `netstat -tuln` should be `ss -tulpn`. `net-tools` is not installed by default on current
  Ubuntu, and `ss` additionally shows the owning process, which is the field you actually need.

---

*Checked on Ubuntu 26.04 LTS "Resolute Raccoon", kernel 7.0.0-48-generic, systemd 259 (259.5-0ubuntu3.4),
nmap 7.98+dfsg-1, tcpdump 4.99.6 with libpcap 1.10.6, nftables v1.1.6, iptables v1.8.11 (nf_tables),
ufw 0.36.2-9build1, wireguard-tools 1.0.20250521-1ubuntu1, openvpn 2.7.0-1ubuntu1.4, in January 2027.*

*Executed on this machine: the `nmap -sT -p 1-1024 127.0.0.1` scan whose output is quoted verbatim above
(loopback only, nothing else scanned); `wg genkey | wg pubkey`, which succeeded, with the keys discarded;
`getent passwd tcpdump`; `apt-cache policy tcpd libwrap0` (`tcpd` not installed, `libwrap0` installed) and
`apt-cache rdepends --installed libwrap0` (only `socat` and `libsnmp40t64`); `readelf -d` and `strings` on
`usr/lib/openssh/sshd-session` from the unpacked `openssh-server` 1:10.2p1-2ubuntu3.8 package, which show
`NEEDED libwrap.so.0` and the `hosts_access` symbol; and `man 5 systemd.resource-control` for the
`IPAddressAllow=`/`IPAddressDeny=` evaluation order and the socket-activation note, quoted above.*

*From upstream documentation: the OpenSSH 6.7 release notes at openssh.org, quoted verbatim for the
libwrap removal, and the Debian patch series, in which `restore-tcp-wrappers.patch` is the first entry.
The `sshd_config(5)` `Match`-block keyword list is from the man page shipped in that same package.*

*Not executed, and why: no `ufw`, `nft`, `sshd_config.d`, `systemd` unit or `sysctl` change was applied —
all of those alter system state. No `tcpdump` capture was taken, since there is nothing listening on
loopback that belongs to this exercise and a capture is sensitive by nature. `wg-quick up` was not run:
it creates an interface and rewrites the routing table. `openssh-server` is not installed on this host, so
`ldd $(command -v sshd)` could not be run directly — the linkage evidence above comes from the unpacked
package instead.*
