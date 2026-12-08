# Run a DNS zone for your ACME CA (only if you have none)

If your organization already runs DNS that takes signed updates and grants each key exact names, skip this page.

You build the DNS zone in which cert-manager proves the names of your apps to your ACME CA, so that you, the DNS administrator, decide name
by name which app namespace may get a certificate for which name: option A of
[CERTIFICATES.md](CERTIFICATES.md#a-your-organizations-acme-ca-recommended).

You run bind, the open-source DNS server, on one Linux server for one new zone, `k8s.example.com`; bind answers for this zone only. ACME is
the protocol by which cert-manager in your VKS clusters asks the CA for a certificate; in its dns-01 challenge, cert-manager writes a TXT
record for the name into this zone, and the CA reads it before it signs. Each app namespace has its own DNS key (a TSIG key): a secret shared
by cert-manager and bind that signs each change to the zone. A grant lets one key write the TXT record of one name, and no other. Your own DNS
stays where it is and delegates (or forwards) the zone to this server: it sends every question about a name under `k8s.example.com`
here. Words: *ACME*, *dns-01 challenge*, *DNS key (TSIG key)* and *Issuer* are in the [Glossary](GLOSSARY.md).

Who does what:

- you, the DNS administrator, with root on the server: steps 1 to 5 and 7 to 9. You need no role in any cluster for them;
- whoever runs your organization's DNS, if that is not you: the delegation in step 3;
- you again for step 6, as an SSO user who may log in to the cluster, after its administrator has run step 6's first block (and, when a key is
  revoked, the second one); for a vSphere Namespace on the Supervisor (ArgoCD's certificate), you, with **Can edit** on it: its user sends you
  what step 4 needs and has no login on this server; for Harbor's namespace (`svc-harbor-…`), you with a vCenter administrator;
- the CA administrator runs [ACME-CA.md](ACME-CA.md), and each app team makes its cert-manager Issuer and certificates: on the Supervisor with [ARGOCD.md step 12](ARGOCD.md#12-use-a-certificate-from-your-acme-ca) (ArgoCD in a vSphere Namespace) or [ACME-HARBOR.md](ACME-HARBOR.md) (Harbor); in a VKS cluster, no guide yet.

The two pages for the server need each other: the CA's name must resolve, and the CA reads the zone. The order:

1. this page, steps 1 to 3;
2. [ACME-CA.md](ACME-CA.md), steps 1 to 7;
3. this page, steps 4 to 7;
4. the app team's Issuer and certificates in each app namespace: on the Supervisor with [ARGOCD.md step 12](ARGOCD.md#12-use-a-certificate-from-your-acme-ca) or [ACME-HARBOR.md](ACME-HARBOR.md); in a VKS cluster, no guide yet.

What you accept with it:

- **Whoever can read a DNS key gets its names.** Everyone who can read Secrets in the app namespace can read its DNS key, and so request a
  certificate for every name granted to that key. That is every user with edit rights in that namespace, everyone who may run pods there or
  read its backups, and everyone who is administrator of the whole cluster: the **Can edit** (Namespaces Edit) and **Owner** (Namespaces
  Owner) users of the vSphere Namespace, holders of an administrator kubeconfig or token, and tools with one (ArgoCD, Headlamp). Count everyone who may
  create or change Issuers there too: by its source, cert-manager sends a Secret that an Issuer names to the server that the Issuer names.
- **This server holds every key in plain.** Its administrators, and whoever reads its disk, backups or snapshots, can get a certificate
  for any name of the zone, as the CA's own administrators can.
- **A key has no end date** and works from every address that reaches port 53 of this server. It stands for names, not for a person.
- **Nothing takes a certificate back.** Revoking a key ends new proofs. It does not end a certificate already taken, also one that starts
  later: access lasts until the intermediate CA that signed it ends, also after that intermediate CA is replaced.
- **One DNS server.** While it is down, nobody gets or renews a certificate of the zone. A second DNS server for the zone is not part of this
  guide.
- **An interrupted operation is not finished.** If the terminal closes while a block of step 8 runs, the key may still work. Run
  step 7 after every change: it names what was interrupted. The same block, run again, goes on.
- **The names are public and the answers are not signed.** Everyone who can ask this server sees the zone's names, and there is no DNSSEC:
  whoever can change an answer on its way from this server to the CA gets a certificate for that name. Here the two are on one server; keep
  them there.
- **A key holder can write any TXT value** at its own names, as often as it likes.

The steps:

1. [Install bind](#1-install-bind)
2. [Configure bind: one zone, closed by default](#2-configure-bind-one-zone-closed-by-default)
3. [Make the zone and start bind](#3-make-the-zone-and-start-bind), then [delegate the zone](#delegate-the-zone)
4. [Make one DNS key for each app namespace](#4-make-one-dns-key-for-each-app-namespace)
5. [Grant a name to a key](#5-grant-a-name-to-a-key)
6. [Hand the key to the namespace](#6-hand-the-key-to-the-namespace)
7. [Check the zone and the keys](#7-check-the-zone-and-the-keys)
8. [Change a key, take a name from it, or revoke it](#8-change-a-key-take-a-name-from-it-or-revoke-it) (when needed)
9. [Remove a namespace, back up (when needed)](#9-remove-a-namespace-back-up-when-needed)

## Prerequisites

- a Linux server for bind, with a fixed address, root on it, and, for step 6, `sudo` and a login of your own. It is also the CA's server
  ([ACME-CA.md](ACME-CA.md)): both ran on one virtual machine with 2 CPUs, 2 GB of memory and a 10 GB disk, with about 15 % of the memory and
  a quarter of the disk in use at rest. The blocks of the two pages did not run on that machine;
- a distribution that offers bind 9.18 or later. Prefer 9.20: ISC has ended 9.18, so use it only while your distribution updates it. Either
  must hold the fix of [CVE-2026-94300](https://kb.isc.org/docs/cve-2026-94300): bind 9.20.30 or 9.21.27 or later, or a package that your
  distribution says is fixed ([Ubuntu](https://ubuntu.com/security/CVE-2026-94300), [Debian](https://security-tracker.debian.org/tracker/CVE-2026-94300)).
  On 2026-12-01 Debian 12's is not fixed; Debian 13's is. Step 1's block does not check this (a distribution's fixed package shows an older
  upstream number): its **Expect** has the check. The
  blocks use apt and the paths of Debian's and Ubuntu's packages. Not for AlmaLinux 9's default bind (9.16), Photon OS 5 (it has no bind
  package) or Windows DNS Server;
- a zone for this CA alone, in this guide `k8s.example.com`: no other option's CA uses it, a zone above it or one inside it
  ([CERTIFICATES.md](CERTIFICATES.md#what-all-three-share)), and never one that holds the name of vCenter, the Supervisor or your identity
  provider; Harbor's or ArgoCD's name only as [CERTIFICATES.md](CERTIFICATES.md#what-all-three-share) allows. This server then answers for
  every name under it;
- names with one label under the zone (`my-app.k8s.example.com`): the CA of [ACME-CA.md](ACME-CA.md) refuses deeper names, the zone itself,
  IP addresses and wildcards;
- clocks: this server, the CA and every cluster's nodes within 5 minutes of each other (a signed update carries the time);
- someone who can delegate the zone in your DNS, or forward it to this server (step 3);
- for step 6, on your own machine: [kubectl](KUBECTL.md), the [VCF CLI](VCF.md) for the login, `ssh`, and what
  [step 6](#6-hand-the-key-to-the-namespace) lists; for a vSphere Namespace, the [Supervisor login](SUPERVISOR-LOGIN.md) instead of
  the cluster's.

The connections this guide needs, for a firewall (all TCP, besides DNS, which is UDP and TCP, and NTP, which is UDP):

| from | to | port | for |
|---|---|---|---|
| your machine (laptop or jump box) | your machine (the DNS server) | 22 | this guide; step 6 reads the key |
| your machine (the DNS server) | your distribution's package and changelog servers | 443 or 80 | bind and its changelog (step 1) |
| the cluster's nodes; for a vSphere Namespace, the Supervisor control plane (cert-manager; on a VDS network, allow both its management-network addresses (in static mode, the five consecutive addresses that start at **Starting IP Address**, in **Management Network**; with DHCP, the addresses your DHCP server gives the control plane) and its workload network's addresses (**IP Address Range(s)** of the primary network in **Workload Networks**), in the vSphere Client under **Configure** → **Supervisor** → **Network**; with NSX, the source addresses the vSphere administrator names) | your machine (the DNS server) | 53 | writing (DNS UPDATE), checking and removing the TXT record |
| the DNS servers your clusters and users ask, and those set for the Supervisor's workload and management networks | your machine (the DNS server) | 53 | the zone's names |
| your machine (the DNS server) | your NTP servers | 123 | the clock |
| your machine (laptop or jump box) | the VKS cluster's API address (in its kubeconfig) | 6443 | kubectl (step 6) |
| your machine (laptop or jump box) | the Supervisor's address (in the Supervisor kubeconfig) | 443 | kubectl (step 6, a vSphere Namespace) |

## Before you start

The blocks of this page run on the DNS server in a root shell, besides those of step 6 that are labeled for your own machine. In each new
terminal on the server, run `sudo -i` first, by itself. Then paste the block.

## 1. Install bind

Run this once on a new DNS server, to get bind without opening a DNS server to anyone yet. It writes down that it installs bind, holds bind's
service `named` with a systemd drop-in that keeps it from starting, installs bind and its tools, disables the service, checks bind's version
and takes the drop-in away again. Later updates of the package leave it stopped. It changes nothing on a server that has bind. You then have
bind 9.18 or later.

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
BIND_DIR="/etc/bind"
HOLD="/etc/systemd/system/named.service.d/vks-hold.conf"
MARK="/var/lib/vks-bind-step1"
NEVER='ConditionPathExists=!/'
NOTE="step 1 of ACME-DNS installed bind on this server"

vks_mine() { [ -f "$MARK" ] && [ "$(sed -n 1p "$MARK")" = "$NOTE" ] && [ "$(command stat -c %U "$MARK")" = root ]; }
vks_off() { case "$(systemctl is-active named </dev/null)" in inactive|failed|unknown) return 0 ;; *) return 1 ;; esac; }
vks_pkg() {
  S="$(LC_ALL=C dpkg-query -W -f '${db:Status-Abbrev}' "$1" 2>&1)"; RC=$?
  case "$RC $S" in
    "0 ii"*) echo whole ;;
    "0 "?n*) echo none ;;
    "0 "*) echo part ;;
    "1 dpkg-query: no packages found matching"*) echo none ;;
    *) echo unknown ;;
  esac
}
vks_hold() { (umask 022 && mkdir -p "${HOLD%/*}" && printf '%s\n' "[Unit]" "$NEVER" > "$HOLD"); }
vks_unit() {
  case "$(LC_ALL=C systemctl is-enabled named </dev/null 2>&1)" in
    not-found|"Failed to get unit file state for named.service: No such file or directory") echo none ;;
    disabled) echo disabled ;;
    masked|masked-runtime) echo masked ;;
    *) echo other ;;
  esac
}
vks_new() { case "$(named -v)" in "BIND 9.2"[0-9].*|"BIND 9.18."*) return 0 ;; *) return 1 ;; esac; }
vks_list() {
  if Z="$(named-checkconf -l "$BIND_DIR/named.conf")"; then return 0; fi
  printf '%s\n' "$Z"
  Z=""
  [ "$(vks_pkg bind9)" = part ]
}
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! vks_off; then
  echo "FAILED: named runs on this server already, or systemd did not answer; nothing was changed"
elif grep -sF "include \"$BIND_DIR/acme/keys.conf\";" "$BIND_DIR/named.conf" >/dev/null; then
  echo "FAILED: step 2 is done on this server already; nothing was changed"
elif [ "$(vks_unit)" = masked ]; then
  echo "FAILED: named is masked on this server; nothing was changed"
elif [ ! -e "$HOLD" ] && [ -e "$BIND_DIR/named.conf" ]; then
  echo "FAILED: bind is on this server already; nothing was changed"
elif [ ! -e "$HOLD" ] && [ "$(vks_unit)" != none ]; then
  echo "FAILED: this server has a service named already, or systemd did not answer; nothing was changed"
elif [ -e "$HOLD" ] && ! vks_mine; then
  echo "FAILED: $HOLD is there, but $MARK is not this block's; nothing was changed"
elif grep -sE '^[[:space:]]*zone' "$BIND_DIR/named.conf.local"; then
  echo "FAILED: the bind on this server serves the zones above; nothing was changed"
elif [ -e "$BIND_DIR/named.conf" ] && ! vks_list; then
  echo "FAILED: the zones of $BIND_DIR/named.conf could not be listed (read the error above); nothing was changed"
elif [ -e "$BIND_DIR/named.conf" ] && printf '%s\n' "$Z" | awk 'NF && $1 != "." && $1 != "localhost" && $1 != "127.in-addr.arpa" && $1 != "0.in-addr.arpa" && $1 != "255.in-addr.arpa"' | grep .; then
  echo "FAILED: the bind on this server serves the zones above; nothing was changed"
elif [ ! -e "$HOLD" ] && { ! (umask 022 && printf '%s\n' "$NOTE" "bind9-utils before: $(vks_pkg bind9-utils)" > "$MARK") || ! vks_mine; }; then
  echo "FAILED: $MARK was not written (read the error above); bind was not installed"
elif ! vks_hold || ! systemctl daemon-reload </dev/null; then
  echo "FAILED: $HOLD was not written, or systemd did not read it (read the error above); bind was not installed"
elif ! apt-get update </dev/null || ! DEBIAN_FRONTEND=noninteractive apt-get install -y bind9 bind9-utils bind9-dnsutils </dev/null; then
  echo "FAILED: bind was not installed (read the error above); named cannot start: run this block again"
elif ! systemctl disable --now named </dev/null || [ "$(vks_unit)" != disabled ]; then
  echo "FAILED: named is not disabled (read the error above); it cannot start: run this block again"
elif ! vks_new; then
  named -v
  echo "FAILED: this guide needs bind 9.18 or later, as a release (above is what is here); named cannot start"
elif ! ID="$(command stat -c '%i %W' "$BIND_DIR")" || ! (umask 022 && { sed -n 1,2p "$MARK"; printf 'folder %s\n' "$ID"; } > "$MARK.new" && mv -f "$MARK.new" "$MARK") || ! vks_mine; then
  echo "FAILED: $MARK was not written again (read the error above); named cannot start: run this block again"
elif ! rm -f "${HOLD:?}"; then
  echo "FAILED: $HOLD was not removed (read the error above); named cannot start: run this block again"
elif ! systemctl daemon-reload </dev/null; then
  if vks_hold; then
    echo "FAILED: systemd did not read its files again (read the error above); $HOLD was put back, so named cannot start: run this block again"
  else
    echo "FAILED: systemd did not read its files again (read the error above): run systemctl daemon-reload; then step 1 is done"
  fi
else
  V="$(named -v)"
  case "$V" in
    "BIND 9.18."*) echo "ok: $V, stopped until step 3 (ISC has ended 9.18: only while your distribution updates it)" ;;
    *) echo "ok: $V, stopped until step 3" ;;
  esac
fi
```

</details>

**Expect:** `ok: BIND 9.20.… , stopped until step 3`. Then `apt-get changelog bind9 2>/dev/null | grep -F CVE-2026-94300` prints a line that
names the fix.

**If not:**
- `FAILED: named runs …`, `FAILED: bind is on this server already` or `FAILED: step 2 is done …`, in this order:
  - this block printed `ok` here before, and *Give step 1 up* has not printed `removing bind9 …` since: go on with the next step;
  - after an interrupted [Give step 1 up](#give-step-1-up): run the give-up again, then this block;
  - the last run of this block was cut off (the terminal closed) and no give-up ran after it: it was at its end: go on with the next step;
  - else: use a new server.
- `FAILED: this server has a service named already …`: use a new server, or after an interrupted
  [Give step 1 up](#give-step-1-up): run the give-up again.
- `FAILED: … serves the zones above` or `… could not be listed`: somebody else's bind: use a new server.
- `FAILED: named is masked …`: somebody masked it. Only if nobody needs that: `systemctl unmask named`, then run the block again.
- `FAILED: … is not this block's`: somebody else made the drop-in: ask them.
- The terminal closed while this ran: run the block again; until then `named` cannot start.
- `FAILED: … was not written …`: read the error above it (no space, or not `/etc` as it should be), then run the block again.
- `FAILED: bind was not installed`: correct what apt names (also `dpkg --configure -a`: `named` cannot start) and run the block again: it goes
  on from there.
- `FAILED: named is not disabled`: read the error above it and run the block again; `named` cannot start until it says `ok`.
- `FAILED: … was not removed …` or `… did not read its files again …`: do what the line says. Steps 2 and 3 refuse while the drop-in is there.
- `FAILED: this guide needs bind 9.18 or later`: use a distribution that has it, and [give step 1 up](#give-step-1-up) here.
- The changelog check prints nothing: `apt-get changelog bind9 | head -3` shows whether the changelog arrives; if it does, this bind lacks the
  fix of CVE-2026-94300: do not start it (step 3) until `apt-get install --only-upgrade bind9` brings a fixed package, or use a distribution
  that has one and [give step 1 up](#give-step-1-up) here.
- To give up, before step 2: [Give step 1 up](#give-step-1-up).

### Give step 1 up

Run this to take bind away again, also after an interrupted step 1 and only before step 2. It refuses a bind that step 1 did not install, one
that runs, and one that serves zones. Run it only if nobody configured bind since step 1: it cannot see a resolver's settings, a zone added with
`rndc addzone` or a configuration elsewhere. It names what it removes, purges the packages `bind9` and `bind9-utils` (a `bind9-utils` that was
there before step 1 stays) with the folders `/etc/bind` and `/var/lib/bind`, after `dpkg --configure -a` if dpkg was interrupted, and only when they are gone it takes the drop-in away that keeps `named` from starting. `dig` stays, with the packages `bind9-dnsutils` and
`ubuntu-standard` (where they are): do not purge `bind9-dnsutils`, `ubuntu-standard` would go with it.

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
BIND_DIR="/etc/bind"
HOLD="/etc/systemd/system/named.service.d/vks-hold.conf"
MARK="/var/lib/vks-bind-step1"
NOTE="step 1 of ACME-DNS installed bind on this server"

vks_mine() { [ -f "$MARK" ] && [ "$(sed -n 1p "$MARK")" = "$NOTE" ] && [ "$(command stat -c %U "$MARK")" = root ]; }
vks_off() { case "$(systemctl is-active named </dev/null)" in inactive|failed|unknown) return 0 ;; *) return 1 ;; esac; }
vks_pkg() {
  S="$(LC_ALL=C dpkg-query -W -f '${db:Status-Abbrev}' "$1" 2>&1)"; RC=$?
  case "$RC $S" in
    "0 ii"*) echo whole ;;
    "0 "?n*) echo none ;;
    "0 "*) echo part ;;
    "1 dpkg-query: no packages found matching"*) echo none ;;
    *) echo unknown ;;
  esac
}
vks_utils() { [ "$(sed -n 2p "$MARK")" = "bind9-utils before: none" ]; }
vks_gone() { [ "$(vks_pkg bind9)" = none ] && { ! vks_utils || [ "$(vks_pkg bind9-utils)" = none ]; }; }
vks_same() { [ -e "$HOLD" ] || [ ! -e "$BIND_DIR" ] || [ "$(sed -n 3p "$MARK")" = "folder $(command stat -c '%i %W' "$BIND_DIR")" ]; }
vks_purge() {
  if vks_utils; then set -- bind9 bind9-utils; else set -- bind9; fi
  if [ "$(vks_pkg bind9)" = part ] || [ "$(vks_pkg bind9-utils)" = part ]; then
    echo "bind is half installed or half removed; running dpkg --configure -a first"
    DEBIAN_FRONTEND=noninteractive dpkg --configure -a </dev/null
  fi
  DEBIAN_FRONTEND=noninteractive apt-get purge -y "$@" </dev/null
}
vks_list() {
  if Z="$(named-checkconf -l "$BIND_DIR/named.conf")"; then return 0; fi
  printf '%s\n' "$Z"
  Z=""
  [ "$(vks_pkg bind9)" = part ]
}
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif [ ! -e "$MARK" ] && [ ! -e "$HOLD" ] && [ "$(vks_pkg bind9)" = none ]; then
  echo "kept: there is nothing of step 1 on this server"
elif ! vks_mine; then
  echo "FAILED: $MARK is not there or not step 1's, so this bind may be somebody else's; nothing was removed"
elif ! vks_same; then
  echo "FAILED: $BIND_DIR is not the folder that step 1 made, so this bind may be somebody else's; nothing was removed"
elif ! vks_off; then
  echo "FAILED: named runs on this server, or systemd did not answer; nothing was removed"
elif grep -sF "include \"$BIND_DIR/acme/keys.conf\";" "$BIND_DIR/named.conf" >/dev/null || [ -e "$BIND_DIR/acme" ]; then
  echo "FAILED: step 2 is done on this server, or was interrupted; nothing was removed"
elif grep -sE '^[[:space:]]*zone' "$BIND_DIR/named.conf.local"; then
  echo "FAILED: the bind on this server serves the zones above; nothing was removed"
elif [ -e "$BIND_DIR/named.conf" ] && ! vks_list; then
  echo "FAILED: the zones of $BIND_DIR/named.conf could not be listed (read the error above); nothing was removed"
elif [ -e "$BIND_DIR/named.conf" ] && printf '%s\n' "$Z" | awk 'NF && $1 != "." && $1 != "localhost" && $1 != "127.in-addr.arpa" && $1 != "0.in-addr.arpa" && $1 != "255.in-addr.arpa"' | grep .; then
  echo "FAILED: the bind on this server serves the zones above; nothing was removed"
elif ! vks_gone && { echo "removing bind9 (and bind9-utils, if step 1 installed it) with what is in $BIND_DIR and /var/lib/bind:"; ls -A "$BIND_DIR" /var/lib/bind; ! vks_purge; }; then
  echo "FAILED: bind was not removed (read the error above); $MARK stays, and so does $HOLD if it was there: correct what apt names, then run this again"
elif ! vks_gone; then
  echo "FAILED: bind9 or bind9-utils is still installed, or dpkg did not answer; $MARK stays, and so does $HOLD if it was there: run this again"
elif ! rm -f "${HOLD:?}" || ! systemctl daemon-reload </dev/null; then
  echo "FAILED: bind is removed; $HOLD was not removed, or systemd did not read that (read the error above): run this again"
elif ! rm -f "${MARK:?}" "${MARK:?}.new"; then
  echo "FAILED: bind is removed; $MARK was not removed (read the error above)"
else
  echo "ok: bind and what step 1 added are removed"
fi
```

</details>

**Expect:** `removing bind9 …` with the contents of the folders, `Purging configuration files for bind9 …`, then `ok: bind and what step 1 added are removed` (the last line only, where bind was
not installed yet). Where dpkg was interrupted (in step 1 or the give-up), it may also print `bind is half installed or half removed; running dpkg --configure -a first`, and
before it may stand an error that `named-checkconf` is not found. Run again: `kept: there is nothing of step 1 on this server`. Step 1 then works again.

**If not:**
- `FAILED: … this bind may be somebody else's`: step 1 did not install it, or bind was purged and installed again since: leave it.
- `FAILED: named runs …`, `… step 2 is done …` or `… serves the zones above`: bind is in use: this is not the way to remove it.
- `FAILED: bind was not removed` or `… is still installed …`: correct what apt names (a lock: wait), then run this again. If step 1 was interrupted, `named` still cannot start.
- `FAILED: bind is removed; …`: read the error above it, then run this again.

## 2. Configure bind: one zone, closed by default

Run this once, before bind answers anyone. It writes a `named.conf` that serves one zone on one address and refuses recursion, zone
transfers and every change that no key is granted, and keeps the package's file as `named.conf.package`. It starts nothing. Each refusal is
written out, because the defaults differ: without an `allow-transfer` line bind 9.18 gave the whole zone to another host, 9.20 did not. You
then have the configuration for step 3. Set `ZONE` and `DNS_IP` (this server's address).

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
ZONE="k8s.example.com"
DNS_IP="192.0.2.10"
BIND_DIR="/etc/bind"
ZONE_DIR="/var/lib/bind"
BIND_GROUP="bind"
HOLD="/etc/systemd/system/named.service.d/vks-hold.conf"

vks_mode() { [ "$(command stat -c '%U:%G %a' "$1")" = "root:$BIND_GROUP 640" ]; }
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif [ -e "$HOLD" ] && grep -sF "include \"$BIND_DIR/acme/keys.conf\";" "$BIND_DIR/named.conf" >/dev/null; then
  echo "FAILED: step 2 is done, and $HOLD keeps named from starting: rm -f it and run systemctl daemon-reload, then step 3; nothing was changed"
elif [ -e "$HOLD" ]; then
  echo "FAILED: step 1 did not end ($HOLD is there): run step 1 again; nothing was changed"
elif grep -sF "include \"$BIND_DIR/acme/keys.conf\";" "$BIND_DIR/named.conf" >/dev/null; then
  echo "kept: $BIND_DIR/named.conf is this guide's already; nothing was changed"
elif [ -e "$BIND_DIR/acme" ]; then
  echo "FAILED: $BIND_DIR/acme is left by an interrupted run: remove it, then run this again"
elif grep -sE '^[[:space:]]*zone' "$BIND_DIR/named.conf.local"; then
  echo "FAILED: this bind serves the zones above: use a server of its own; nothing was changed"
elif ! Z="$(named-checkconf -l "$BIND_DIR/named.conf")"; then
  printf '%s\n' "$Z"
  echo "FAILED: the zones of $BIND_DIR/named.conf could not be listed (read the error above); nothing was changed"
elif printf '%s\n' "$Z" | awk 'NF && $1 != "." && $1 != "localhost" && $1 != "127.in-addr.arpa" && $1 != "0.in-addr.arpa" && $1 != "255.in-addr.arpa"' | grep .; then
  echo "FAILED: this bind serves the zones above: use a server of its own; nothing was changed"
elif [ ! -s "$BIND_DIR/rndc.key" ]; then
  echo "FAILED: no $BIND_DIR/rndc.key (step 1)"
elif ! (umask 027 && mkdir -p "$BIND_DIR/acme/keys" \
    && printf '%s\n' "// one include line for each DNS key" > "$BIND_DIR/acme/keys.conf" \
    && printf '%s\n' "update-policy {" "  deny \"no-key\" zonesub ANY;" "};" > "$BIND_DIR/acme/grants.conf" \
    && printf '%s\n' "include \"$BIND_DIR/rndc.key\";" "include \"$BIND_DIR/acme/keys.conf\";" \
      "controls { inet 127.0.0.1 port 953 allow { 127.0.0.1; } keys { \"rndc-key\"; }; };" \
      "options {" "  directory \"$ZONE_DIR\";" "  listen-on { $DNS_IP; };" "  listen-on-v6 { none; };" \
      "  recursion no;" "  allow-recursion { none; };" "  allow-query { any; };" "  allow-transfer { none; };" \
      "  allow-update { none; };" "  dnssec-validation no;" "  notify no;" "};" \
      "zone \"$ZONE\" {" "  type primary;" "  file \"$ZONE_DIR/$ZONE.zone\";" "  include \"$BIND_DIR/acme/grants.conf\";" "};" > "$BIND_DIR/named.conf.new" \
    && chgrp -R "$BIND_GROUP" "$BIND_DIR/acme" "$BIND_DIR/named.conf.new" && chmod 750 "$BIND_DIR/acme" "$BIND_DIR/acme/keys" && chmod 640 "$BIND_DIR/acme/keys.conf" "$BIND_DIR/acme/grants.conf" "$BIND_DIR/named.conf.new" \
    && vks_mode "$BIND_DIR/acme/keys.conf" && vks_mode "$BIND_DIR/acme/grants.conf" && vks_mode "$BIND_DIR/named.conf.new" && named-checkconf "$BIND_DIR/named.conf.new"); then
  rm -rf "${BIND_DIR:?}/acme" "${BIND_DIR:?}/named.conf.new"
  echo "FAILED: the configuration was not written (read the error above); nothing was changed"
elif [ -e "$BIND_DIR/named.conf" ] && ! command cp "$BIND_DIR/named.conf" "$BIND_DIR/named.conf.package"; then
  rm -rf "${BIND_DIR:?}/acme" "${BIND_DIR:?}/named.conf.new"
  echo "FAILED: the package's named.conf was not kept; nothing was changed"
elif ! mv -f "$BIND_DIR/named.conf.new" "$BIND_DIR/named.conf"; then
  rm -rf "${BIND_DIR:?}/acme" "${BIND_DIR:?}/named.conf.new"
  echo "FAILED: $BIND_DIR/named.conf was not replaced; nothing was changed"
elif ! vks_mode "$BIND_DIR/named.conf"; then
  echo "FAILED: $BIND_DIR/named.conf is not root:$BIND_GROUP 640, so named may not read it: do not restart named; run step 7"
else
  echo "ok: $BIND_DIR/named.conf serves $ZONE on $DNS_IP only"
fi
```

</details>

**Expect:** `ok: /etc/bind/named.conf serves k8s.example.com on 192.0.2.10 only`. Run again: `kept: …`.

**If not:**
- `FAILED: step 1 did not end …`: run step 1 again. `FAILED: step 2 is done, and …`: do what the line says.
- `FAILED: this bind serves the zones above`: this guide takes the whole `named.conf`; use another server.
- `FAILED: the zones … could not be listed`: `named.conf` is missing (step 1) or broken.
- `FAILED: … left by an interrupted run`: check that `named.conf` is the package's (it has no `acme/keys.conf` line), then `rm -rf /etc/bind/acme`.
- `ok:` with a wrong `ZONE` or `DNS_IP`, only
  before step 4 (later the zone holds what the keys wrote): `systemctl disable --now named`, remove the zone file of the `ZONE` you ran with
  (`rm -f /var/lib/bind/ZONE.zone`, with its name for `ZONE`), `rm -rf /etc/bind/acme`,
  `mv -f /etc/bind/named.conf.package /etc/bind/named.conf`, then start at step 2.

## 3. Make the zone and start bind

Run this once after step 2. It writes the zone file with its name server `ns` and the CA server's name `ca`, checks it, enables and starts
`named`, and asks it for the zone. It never replaces a zone that is there (the zone file then also holds what the keys wrote): it only
starts `named`. When the zone is served it removes what step 1 wrote down: from then on *Give step 1 up* refuses. If a first start does not serve the zone, `named` is stopped again. You then have a zone to delegate. Set `CA_IP` to the CA
server's address; the rest as in step 2.

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
ZONE="k8s.example.com"
DNS_IP="192.0.2.10"
CA_IP="192.0.2.10"
BIND_DIR="/etc/bind"
ZONE_DIR="/var/lib/bind"
BIND_GROUP="bind"
HOLD="/etc/systemd/system/named.service.d/vks-hold.conf"
MARK="/var/lib/vks-bind-step1"

Z="$ZONE_DIR/$ZONE.zone"
START=no
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif [ -e "$HOLD" ]; then
  echo "FAILED: $HOLD keeps named from starting: only if step 2 is done, rm -f it and run systemctl daemon-reload, then this block; else run step 1 again; nothing was started"
elif ! grep -sF "include \"$BIND_DIR/acme/keys.conf\";" "$BIND_DIR/named.conf" >/dev/null; then
  echo "FAILED: step 2 is not done; nothing was started"
elif ! grep -Fx "zone \"$ZONE\" {" "$BIND_DIR/named.conf" >/dev/null; then
  echo "FAILED: $BIND_DIR/named.conf does not serve $ZONE (step 2); nothing was started"
elif [ -e "$Z" ]; then
  echo "kept: $Z is there already and was not changed"
  START=kept
elif [ -e "$Z.jnl" ]; then
  echo "FAILED: $Z.jnl is the journal of an earlier zone: move it away; nothing was changed"
elif ! printf '%s\n' "\$ORIGIN $ZONE." "\$TTL 60" "@ IN SOA ns hostmaster ( $(date +%s) 3600 600 86400 60 )" "@ IN NS ns" "ns IN A $DNS_IP" "ca IN A $CA_IP" > "$Z.new" \
    || ! chgrp "$BIND_GROUP" "$Z.new" || ! chmod 660 "$Z.new" || ! named-checkzone "$ZONE" "$Z.new"; then
  rm -f "${Z:?}.new"
  echo "FAILED: the zone was not written (read the error above); nothing was changed"
elif ! mv -f "$Z.new" "$Z"; then
  rm -f "${Z:?}.new"
  echo "FAILED: the zone file was not put in place"
else
  START=new
fi
if [ "$START" != no ]; then
  A=""
  if [ "$START" = new ] && { ! systemctl enable named </dev/null || ! systemctl restart named </dev/null; }; then
    echo "named did not start"
  elif [ "$START" = kept ] && ! systemctl enable --now named </dev/null; then
    echo "named did not start"
  else
    i=0
    while [ "$i" -lt 10 ]; do
      i=$((i+1)); sleep 1
      A="$(dig +time=2 +tries=1 "@$DNS_IP" "$ZONE" SOA)"
      if printf '%s\n' "$A" | grep -E '^;; flags:[^;]* aa' >/dev/null; then break; fi
      A=""
    done
  fi
  if [ -n "$A" ] && ! rm -f "${MARK:?}"; then
    echo "FAILED: $DNS_IP serves $ZONE, but $MARK was not removed (read the error above): run this again"
  elif [ -n "$A" ]; then
    echo "ok: $DNS_IP serves $ZONE"
  elif [ "$START" = kept ]; then
    echo "FAILED: $DNS_IP does not serve $ZONE: journalctl -u named"
  elif systemctl disable --now named </dev/null; then
    echo "FAILED: $DNS_IP does not serve $ZONE: journalctl -u named; named was stopped again"
  else
    echo "FAILED: $DNS_IP does not serve $ZONE, and named was not stopped: run systemctl disable --now named"
  fi
fi
```

</details>

**Expect:** `zone k8s.example.com/IN: loaded serial …`, `OK`, then `ok: 192.0.2.10 serves k8s.example.com`. Run again: `kept: …` and
the same `ok:`.

**If not:**
- `FAILED: … keeps named from starting …`: step 1's drop-in is there: do what the line says.
- `FAILED: … does not serve …`: `DNS_IP` is not an address of this server, or port 53 is taken: correct what `journalctl -u named` names, then
  run the block again.
- `FAILED: … named.conf does not serve …`: `ZONE` is not step 2's.
- A wrong `DNS_IP`, `ZONE` or `CA_IP`, only
  before step 4 (later the zone holds what the keys wrote): `systemctl disable --now named`, remove the zone file of the `ZONE` you ran with
  (`rm -f /var/lib/bind/ZONE.zone`, with its name for `ZONE`), `rm -rf /etc/bind/acme`,
  `mv -f /etc/bind/named.conf.package /etc/bind/named.conf`, then start at step 2.
- `FAILED: … is the journal of an earlier zone`: `named` would read its old changes into the new zone.

### Delegate the zone

Do this after `ok: … serves …`, so that the clusters, the CA's clients and your users find the zone. First list the names that your DNS
holds under `k8s.example.com` today: each one stops answering once the zone is delegated, until it has a record in the new zone. Then, in the
DNS that holds `example.com`, delegate `k8s.example.com` to one name server, `ns.k8s.example.com`, with `DNS_IP` as its glue record (the address of
`ns.k8s.example.com`, kept in that DNS too). If your
DNS cannot delegate, have every DNS server that your clusters and users ask forward `k8s.example.com` to `DNS_IP`.

Ask whoever runs the DNS that holds `example.com` for that list of names, and check the zone from a pod in a VKS cluster too, not only as
**Expect** says: this page has no block yet for either.

List one DNS server for the zone only. cert-manager asks every DNS server that the zone names before it lets the CA look: a second one that
could not be reached held a request until it was taken out of the zone.

An app's name needs its address record in this zone too, for its users: [Add an address record](#add-an-address-record) writes it.

**Expect:** on a machine that uses your DNS, `dig k8s.example.com SOA` answers `ns.k8s.example.com.`, and a name that is not there answers
`NXDOMAIN`. `dig` is in the package `bind9-dnsutils`, which step 1 installs on the server; on a machine without it ask with
`nslookup -type=SOA k8s.example.com`.

**If not:** where cert-manager later says `Could not find the SOA record`, your clusters' DNS does not find the zone: correct the delegation or
the forwarding. For a vSphere Namespace the checks come first at [ARGOCD.md 12.1](ARGOCD.md#121-create-the-issuer) (an Issuer with
`no such host`: the CA's name), then at [12.2](ARGOCD.md#122-request-the-certificate) (a Certificate that does not get `Ready`; its **If not**); for Harbor, at [ACME-HARBOR.md steps 5](ACME-HARBOR.md#5-check-the-root-ca-and-create-the-issuer)
and [6](ACME-HARBOR.md#6-request-the-certificate). The Supervisor's cert-manager finds the zone through the DNS servers set for its workload network,
and looks up the CA's name and the zone's name server's name (`ns.k8s.example.com`) through those set for its management network: both must
find the zone. The vSphere administrator sees both in the vSphere Client: **Supervisor Management** → **Supervisors** → *the Supervisor*
→ **Configure** → **Supervisor** → **Network**, each under **DNS Server(s)** in **Management Network** and in **Workload Networks**. From a machine
they answer, ask each of them: `dig @<server> k8s.example.com SOA` answers `ns.k8s.example.com.`

### Add an address record

Run this for each app's host name once the app has its address (for ArgoCD, the address [ARGOCD.md 12.4](ARGOCD.md#124-give-argocd-the-certificate)
prints): users find the app by that name. The zone file must not be edited while `named` runs, so the block freezes the zone and waits until
`named` has written the file, up to 30 seconds. It then makes a copy with the serial raised and the record `<HOST>.<ZONE>` pointing to `ADDRESS`
(in place of an address record of that name), checks the copy, writes it into the zone file (which keeps the file's owner and mode), and
thaws the zone, also after an error. While the zone is frozen no key can write to it. A name that has `ADDRESS` already is kept. Set `ZONE` as
in step 2, `HOST` to the name under the zone and `ADDRESS` to the app's address.

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
ZONE="k8s.example.com"
HOST="argocd"
ADDRESS="192.0.2.30"
ZONE_DIR="/var/lib/bind"

Z="$ZONE_DIR/$ZONE.zone"
NAME="$HOST.$ZONE."
C=""
vks_dump() { named-checkzone -D -o - "$ZONE" "$1" 2>/dev/null; }
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! printf '%s\n' "$HOST" | grep -Ex '[a-z0-9]([a-z0-9-]*[a-z0-9])?' >/dev/null || ! printf '%s\n' "$ADDRESS" | grep -Ex '([0-9]{1,3}[.]){3}[0-9]{1,3}' >/dev/null; then
  echo "FAILED: HOST is not one label of a-z, 0-9 and -, or ADDRESS is not an IPv4 address; nothing was changed"
elif [ ! -f "$Z" ]; then
  echo "FAILED: $Z is not there (step 3); nothing was changed"
elif ! rndc freeze "$ZONE"; then
  echo "FAILED: rndc freeze $ZONE did not work (read the error above); nothing was changed"
else
  SERIAL=""; i=0
  while [ "$i" -lt 30 ]; do
    i=$((i+1))
    SERIAL="$(rndc zonestatus "$ZONE" | sed -n 's/^serial: //p')"
    HAVE="$(vks_dump "$Z" | awk '$4 == "SOA" {print $7; exit}')"
    if [ "$SERIAL" = "$HAVE" ] && printf '%s\n' "$SERIAL" | grep -Ex '[0-9]{1,10}' >/dev/null; then break; fi
    SERIAL=""; sleep 1
  done
  OLD="$(vks_dump "$Z" | awk -v n="$NAME" '$1 == n && $4 == "A" {print $5}')"
  if [ -z "$SERIAL" ]; then
    echo "FAILED: the zone file did not reach the serial that named serves in 30 seconds; nothing was changed"
  elif [ "$OLD" = "$ADDRESS" ]; then
    echo "kept: $NAME has the address $ADDRESS already"
  elif ! C="$(mktemp "$Z.XXXXXX")" || ! vks_dump "$Z" | awk -v n="$NAME" -v s="$((SERIAL + 1))" '$1 == n && $4 == "A" {next} $4 == "SOA" {$7 = s} {print}' > "$C" \
      || ! printf '%s 60 IN A %s\n' "$NAME" "$ADDRESS" >> "$C" || ! named-checkzone "$ZONE" "$C"; then
    echo "FAILED: the new zone was not made (read the error above); nothing was changed"
  elif ! cat "$C" > "$Z"; then
    echo "FAILED: $Z was not written (read the error above): run named-checkzone $ZONE $Z"
  else
    echo "ok: $NAME is $ADDRESS, serial $((SERIAL + 1))"
  fi
  if [ -n "$C" ]; then rm -f "$C"; fi
  rndc thaw "$ZONE" || echo "FAILED: rndc thaw $ZONE did not work: run it again; until then no key can write to the zone"
fi
```

</details>

<!-- MEASURED 2026-12-08 end-user run: kept x2, ok x1, zone file kept bind:bind 644; rndc freeze on a frozen zone: "already frozen", rc 1 (bind 9.20.24) -->
**Expect:** `zone k8s.example.com/IN: loaded serial …`, `OK`, `ok: argocd.k8s.example.com. is 192.0.2.30, serial …` and `rndc thaw`'s
line about the reload and thaw. Then `dig +short @192.0.2.10 argocd.k8s.example.com A` prints
`192.0.2.30`. Run again: `kept: …`. Then run [step 7](#7-check-the-zone-and-the-keys).

**If not:**
- `FAILED: … did not reach the serial …`: run the block again; it thawed the zone.
- `FAILED: the new zone was not made`: read the error above it; the zone file was not changed.
- `FAILED: … was not written`: `named-checkzone` names what is wrong in the file; correct it with the zone frozen (`rndc freeze
  k8s.example.com`, then `rndc thaw k8s.example.com`).
- `FAILED: rndc freeze … did not work` with `already frozen` in the output: an earlier run or edit was stopped:
  run `rndc thaw k8s.example.com`, then the block again.
- A terminal closed or a Ctrl-C while the block ran: the zone may be frozen, and no key can write to it: run `rndc thaw k8s.example.com`.

To take a record out (no block yet), as root on the DNS server: `rndc freeze <zone>`; in `/var/lib/bind/<zone>.zone`
delete the line `<name>. … A …` (each name is written in full, with its trailing dot) and add 1 to the serial, the first
number after the SOA record's two names; `named-checkzone <zone> /var/lib/bind/<zone>.zone` must print `OK`; then `rndc thaw <zone>`. Keep the
file's owner `bind`: write it back with `cat new > file`, not an editor that saves a new file as root. Until the thaw no key
can write to the zone.

## 4. Make one DNS key for each app namespace

Run this once for each app namespace. It makes a key (TSIG, HMAC-SHA256) in a file of `root:bind` with mode 640, has `named` load it and
proves that `named` accepts it. The key may change nothing yet. It writes down which vSphere Namespace, VKS cluster, app namespace and cluster
API address the key is for, and refuses a key or name that is recorded for others: a cluster's and a namespace's name joined by `-` are not
always one namespace's alone (cluster `a` with namespace `b-c`, cluster `a-b` with namespace `c`, or two clusters of one name in two vSphere
Namespaces). It never replaces a key or a record: for a key that is there it only has `named` load it and proves it. You then have a key to
grant names to in step 5.

Set `KEY_NAME` to the cluster's and the namespace's name, joined by `-` (62 characters at most), and `VKS_API` to what the cluster
administrator's `kubectl --kubeconfig <admin file> config view --minify -o 'jsonpath={.clusters[0].cluster.server}'` prints, without
`https://`.

For a vSphere Namespace on the Supervisor ([ARGOCD.md step 12](ARGOCD.md#12-use-a-certificate-from-your-acme-ca)) or Harbor's namespace
`svc-harbor-…` ([ACME-HARBOR.md](ACME-HARBOR.md)), set `VSPHERE_NAMESPACE`
and `APP_NAMESPACE` both to that vSphere Namespace, `VKS_CLUSTER` to `supervisor` and `KEY_NAME` to `supervisor-<that vSphere Namespace>`.
`VKS_API` is what the namespace's user sends you: the output of `kubectl --kubeconfig <Supervisor kubeconfig> config view --minify -o
'jsonpath={.clusters[0].cluster.server}'`, without `https://` (such as `192.0.2.50:443`).
<!-- MEASURED 2026-12-07 (lab, acme-e2e probe): the Supervisor kubeconfig's server is https://<address>:443, with the port -->

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
ZONE="k8s.example.com"
DNS_IP="192.0.2.10"
KEY_NAME="my-vks-cluster-my-app"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
APP_NAMESPACE="my-app"
VKS_API="192.0.2.60:6443"
BIND_DIR="/etc/bind"
BIND_GROUP="bind"

D="$BIND_DIR/acme"
F="$D/keys/$KEY_NAME.conf"
W="$D/owners/$KEY_NAME.owner"
LINE="$KEY_NAME $VSPHERE_NAMESPACE $VKS_CLUSTER $APP_NAMESPACE $VKS_API"
MADE=no
vks_key() {
  printf 'server %s 53\nzone %s.\nprereq yxdomain %s.\nsend\n' "$DNS_IP" "$ZONE" "$ZONE" | nsupdate -k "$F" 2>&1 || echo refused
}
vks_mode() { [ "$(command stat -c '%U:%G %a' "$1")" = "root:$BIND_GROUP 640" ]; }
vks_put() { chgrp "$BIND_GROUP" "$1.new" && chmod 640 "$1.new" && vks_mode "$1.new" && mv -f "$1.new" "$1"; }
vks_back() { command cp "$1.old" "$1.new" && vks_put "$1" && vks_mode "$1"; }
vks_own() {
  if [ ! -e "$W" ]; then
    if mkdir -p "$D/owners" && U="$(mktemp "$D/owners/.new.XXXXXX")"; then
      if printf '%s\n' "$LINE" > "$U" && chmod 644 "$U" && ln "$U" "$W"; then MADE=yes; fi
      rm -f "${U:?}"
    fi
  fi
  [ "$(cat "$W")" = "$LINE" ]
}
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! printf '%s\n' "$KEY_NAME" | LC_ALL=C grep -Ex '[a-z0-9]([a-z0-9-]{0,60}[a-z0-9])?' >/dev/null; then
  echo "FAILED: KEY_NAME may hold a-z, 0-9 and - only; nothing was changed"
elif [ "$(printf '%s\n' "$VSPHERE_NAMESPACE" "$VKS_CLUSTER" "$APP_NAMESPACE" | LC_ALL=C grep -Exc '[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?')" != 3 ] || [ "$(printf '%s\n' "$VKS_API" | LC_ALL=C grep -Exc '[a-z0-9.-]+:[0-9]{1,5}')" != 1 ]; then
  echo "FAILED: a name is empty or holds more than a-z, 0-9 and -, or VKS_API is not host:port; nothing was changed"
elif [ "$KEY_NAME" != "$VKS_CLUSTER-$APP_NAMESPACE" ] && ! printf '%s\n' "$KEY_NAME" | LC_ALL=C grep -Ex "$VKS_CLUSTER-$APP_NAMESPACE-[2-9]" >/dev/null; then
  echo "FAILED: KEY_NAME is not $VKS_CLUSTER-$APP_NAMESPACE; nothing was changed"
elif [ "$KEY_NAME" = no-key ] || [ "$KEY_NAME" = rndc-key ] || [ "$KEY_NAME" = local-ddns ]; then
  echo "FAILED: $KEY_NAME is a name that bind's own files use; nothing was changed"
elif ! grep -Fx "zone \"$ZONE\" {" "$BIND_DIR/named.conf" >/dev/null; then
  echo "FAILED: $BIND_DIR/named.conf does not serve $ZONE (step 2); nothing was changed"
elif ! IN="$(sed -n '/^include /p' "$D/keys.conf")" || ! GR="$(sed -n '/^  grant /p' "$D/grants.conf")"; then
  echo "FAILED: could not read bind's configuration; nothing was changed"
elif [ ! -e "$W" ] && printf '%s\n' "$IN" | grep -Fx "include \"$F\";" >/dev/null; then
  printf '%s\n' "$GR" | grep -F "grant \"$KEY_NAME\" "
  echo "FAILED: the key $KEY_NAME is there, and no record says whose it is (its grants, if it has any, are above); nothing was changed"
elif printf '%s\n' "$IN" | grep -Fx "include \"$F\";" >/dev/null; then
  if ! vks_own; then
    cat "$W"
    echo "FAILED: the key $KEY_NAME is not recorded for $VSPHERE_NAMESPACE, $VKS_CLUSTER, $APP_NAMESPACE, $VKS_API (its record, if there is one, is above); nothing was changed"
  elif rndc reconfig </dev/null && [ -z "$(vks_key)" ]; then
    echo "kept: the key $KEY_NAME is there already, and named accepts it"
  else
    echo "FAILED: the key $KEY_NAME is there already, but named did not load it or refuses it: run step 7"
  fi
elif [ -e "$F" ]; then
  echo "FAILED: $F is left by an interrupted run: step 8 (Revoke a key) removes it"
elif grep -F "\"$KEY_NAME\"" "$D/grants.conf"; then
  echo "FAILED: grants.conf names $KEY_NAME already (above): take that line out; nothing was changed"
elif ! vks_own; then
  cat "$W"
  echo "FAILED: the name $KEY_NAME is not recorded for $VSPHERE_NAMESPACE, $VKS_CLUSTER, $APP_NAMESPACE, $VKS_API (its record, if there is one, is above); nothing was changed"
elif ! (umask 077 && tsig-keygen -a hmac-sha256 "$KEY_NAME" > "$F" && grep -E '^[[:space:]]secret "[A-Za-z0-9+/]{43}=";$' "$F" >/dev/null) || ! chgrp "$BIND_GROUP" "$F" || ! chmod 640 "$F" || ! vks_mode "$F"; then
  rm -f "${F:?}"
  echo "FAILED: the key was not made; nothing was changed"
elif ! (umask 027 && command cp "$D/keys.conf" "$D/keys.conf.new" && printf 'include "%s";\n' "$F" >> "$D/keys.conf.new" && chgrp "$BIND_GROUP" "$D/keys.conf.new" && chmod 640 "$D/keys.conf.new" \
    && sed "s#/acme/keys.conf\"#/acme/keys.conf.new\"#" "$BIND_DIR/named.conf" > "$BIND_DIR/named.conf.check" && named-checkconf "$BIND_DIR/named.conf.check" && command cp "$D/keys.conf" "$D/keys.conf.old"); then
  rm -f "${F:?}" "${D:?}/keys.conf.new"
  echo "FAILED: bind does not accept the new configuration (read the error above); nothing was changed"
elif ! vks_put "$D/keys.conf"; then
  rm -f "${F:?}" "${D:?}/keys.conf.new"
  echo "FAILED: keys.conf was not replaced; nothing was changed"
elif ! vks_mode "$D/keys.conf"; then
  echo "FAILED: $D/keys.conf is not root:$BIND_GROUP 640, so named may not read it: do not restart named; run step 7"
elif ! rndc reconfig </dev/null; then
  if vks_back "$D/keys.conf" && rm -f "${F:?}"; then
    echo "FAILED: named did not load the key; it was taken out again: journalctl -u named"
  else
    echo "FAILED: named did not load the key, and it was not taken out: run step 8 (Revoke a key)"
  fi
elif [ -z "$(vks_key)" ]; then
  echo "ok: named accepts the key $KEY_NAME; no name is granted to it"
else
  echo "FAILED: named refuses the new key $KEY_NAME: run step 7"
fi
rm -f "${BIND_DIR:?}/named.conf.check"
if [ "$MADE" = yes ] && [ ! -e "$F" ]; then rm -f "${W:?}"; fi
```

</details>

**Expect:** `ok: named accepts the key my-vks-cluster-my-app; no name is granted to it`. Run again: `kept: …`.

**If not:**
- `FAILED: the key …` or `the name … is not recorded for …`: the line above it says whose it is (key, vSphere Namespace, cluster, namespace,
  API address). Use `KEY_NAME` ending in `-2` (or `-3` to `-9`). Where the record is of a namespace that is gone and the key is revoked,
  [Take the reading away again](#take-the-reading-away-again-root-on-the-dns-server) deletes the record. Where the cluster was made again with
  another API address: [Revoke a key](#revoke-a-key), *Take the reading away again*, then this block.
- `FAILED: … no record says whose it is`: the record was deleted, or the key is older than this guide's records. *Revoke a key*, then this
  block and step 5.
- `FAILED: KEY_NAME is not …`: the name is the cluster's and the namespace's, joined by `-`, or that with `-2` to `-9`.
- `FAILED: named did not load the key`: `named` is not running, or another file it includes is broken: `journalctl -u named`.
- `FAILED: … is left by an interrupted run`: [Revoke a key](#revoke-a-key) removes a key that is not in use.
- `FAILED: … does not serve …`: `ZONE` is not step 2's.

## 5. Grant a name to a key

Run this for each name an app may get a certificate for. It lets the key `KEY_NAME` write the TXT record of that one name, and nothing
else, and proves that `named` allows it (it asks to delete a record that is not there). A name belongs to one key. It refuses a key that step 4
did not record for this namespace and cluster. You then tell the namespace's team the name. Set the values as in step 4, and `APP_HOST` to a
name with one label under the zone. The block refuses `ca.` and `ns.` of the zone: the CA signs them too for whoever may write their TXT
records.

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
ZONE="k8s.example.com"
DNS_IP="192.0.2.10"
KEY_NAME="my-vks-cluster-my-app"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
APP_NAMESPACE="my-app"
VKS_API="192.0.2.60:6443"
APP_HOST="my-app.k8s.example.com"
BIND_DIR="/etc/bind"
BIND_GROUP="bind"

W="$BIND_DIR/acme/grants.conf"
LINE="$KEY_NAME $VSPHERE_NAMESPACE $VKS_CLUSTER $APP_NAMESPACE $VKS_API"
GRANT="  grant \"$KEY_NAME\" name _acme-challenge.$APP_HOST. TXT;"
vks_grants() {
  awk -v z="$ZONE" -v d="$BIND_DIR/acme/keys/" -v k="$BIND_DIR/acme/keys.conf" '
    BEGIN {
      while ((r = (getline x < k)) > 0) {
        n = substr(x, 10 + length(d)); sub(/\.conf";$/, "", n); i++
        if (x == "include \"" d n ".conf\";" && n ~ /^[a-z0-9-]+$/ && (n in have) == 0) have[n] = 1
        else if (x != "// one include line for each DNS key") print "keys.conf line " i
      }
      if (r < 0) print "keys.conf is not readable"
    }
    {
      split($0, q, "\""); h = $4; sub(/^_acme-challenge\./, "", h); h = substr(h, 1, length(h) - length(z) - 2)
      if (NR == 1 && $0 == "update-policy {") next
      if (deny == 0 && $0 == "  grant \"" q[2] "\" name _acme-challenge." h "." z ". TXT;" && h ~ /^[a-z0-9-]+$/ && h != "ca" && h != "ns" && (q[2] in have) && (h in seen) == 0) { seen[h] = 1; next }
      if (deny == 0 && $0 == "  deny \"no-key\" zonesub ANY;") { deny = 1; next }
      if (deny == 1 && fin == 0 && $0 == "};") { fin = 1; next }
      print "grants.conf line " NR ": " $0
    }
    END { if (fin == 0) print "grants.conf has no end" }' "$BIND_DIR/acme/grants.conf"
}
vks_may() {
  printf 'server %s 53\nzone %s.\nupdate delete _acme-challenge.%s. TXT "vks-check"\nsend\n' "$DNS_IP" "$ZONE" "$APP_HOST" | nsupdate -k "$BIND_DIR/acme/keys/$KEY_NAME.conf" 2>&1 || echo refused
}
vks_mode() { [ "$(command stat -c '%U:%G %a' "$1")" = "root:$BIND_GROUP 640" ]; }
vks_put() { chgrp "$BIND_GROUP" "$1.new" && chmod 640 "$1.new" && vks_mode "$1.new" && mv -f "$1.new" "$1"; }
vks_back() { command cp "$1.old" "$1.new" && vks_put "$1" && vks_mode "$1"; }
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! grep -Fx "zone \"$ZONE\" {" "$BIND_DIR/named.conf" >/dev/null; then
  echo "FAILED: $BIND_DIR/named.conf does not serve $ZONE (step 2); nothing was changed"
elif ! printf '%s\n' "${APP_HOST%".$ZONE"}" | LC_ALL=C grep -Ex '[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?' >/dev/null || [ "$APP_HOST" != "${APP_HOST%%.*}.$ZONE" ]; then
  echo "FAILED: APP_HOST needs exactly one label under $ZONE; nothing was changed"
elif [ "$APP_HOST" = "ca.$ZONE" ] || [ "$APP_HOST" = "ns.$ZONE" ]; then
  echo "FAILED: $APP_HOST is the CA's or the DNS server's own name: never grant it; nothing was changed"
elif ! grep -F "include \"$BIND_DIR/acme/keys/$KEY_NAME.conf\";" "$BIND_DIR/acme/keys.conf" >/dev/null; then
  echo "FAILED: there is no key $KEY_NAME (step 4); nothing was changed"
elif [ "$(cat "$BIND_DIR/acme/owners/$KEY_NAME.owner")" != "$LINE" ]; then
  echo "FAILED: the key $KEY_NAME is not recorded for $VSPHERE_NAMESPACE, $VKS_CLUSTER, $APP_NAMESPACE, $VKS_API (step 4); nothing was granted"
elif ! BAD="$(vks_grants)" || [ -n "$BAD" ]; then
  printf '%s\n' "$BAD"
  echo "FAILED: the lines above are not this guide's, or a file was not read; nothing was changed"
elif grep -Fx "$GRANT" "$W" >/dev/null; then
  if rndc reconfig </dev/null && [ -z "$(vks_may)" ]; then
    echo "kept: $APP_HOST is granted to $KEY_NAME already, and named allows it"
  else
    echo "FAILED: $APP_HOST is granted to $KEY_NAME already, but named did not load it or refuses it: run step 7"
  fi
elif grep -F " name _acme-challenge.$APP_HOST. " "$W"; then
  echo "FAILED: $APP_HOST is granted to the key above; nothing was changed"
elif ! ALL="$(sed -n '/^  grant /p' "$W")"; then
  echo "FAILED: $W was not read; nothing was changed"
elif ! (umask 027 && { echo "update-policy {"; printf '%s\n' "$ALL" | sed -n '/^  grant /p'; printf '%s\n' "$GRANT" "  deny \"no-key\" zonesub ANY;" "};"; } > "$W.new" && chgrp "$BIND_GROUP" "$W.new" \
    && sed "s#/acme/grants.conf\"#/acme/grants.conf.new\"#" "$BIND_DIR/named.conf" > "$BIND_DIR/named.conf.check" && named-checkconf "$BIND_DIR/named.conf.check" && command cp "$W" "$W.old"); then
  rm -f "${W:?}.new"
  echo "FAILED: bind does not accept the new grant (read the error above); nothing was changed"
elif ! vks_put "$W"; then
  rm -f "${W:?}.new"
  echo "FAILED: $W was not replaced; nothing was changed"
elif ! vks_mode "$W"; then
  echo "FAILED: $W is not root:$BIND_GROUP 640, so named may not read it: do not restart named; run step 7"
elif ! rndc reconfig </dev/null; then
  if vks_back "$W"; then
    echo "FAILED: named did not load the grant; it was taken out again: journalctl -u named"
  else
    echo "FAILED: named did not load the grant, and $W was not put back: run step 7 and correct the file first"
  fi
elif [ -z "$(vks_may)" ]; then
  echo "ok: $KEY_NAME may prove $APP_HOST"
else
  echo "FAILED: named refuses $APP_HOST to $KEY_NAME: run step 7"
fi
rm -f "${BIND_DIR:?}/named.conf.check"
```

</details>

**Expect:** `ok: my-vks-cluster-my-app may prove my-app.k8s.example.com`. Run again: `kept: …`.

**If not:**
- `FAILED: the key … is not recorded for … (step 4)`: a name above is not step 4's, or the key is another namespace's: run step 4 with the same
  values.
- `FAILED: … is granted to the key above`: give each name to one key only; first [take it from the old key](#take-a-name-from-a-key), and not
  while a certificate the old holder got for it is valid.
- `FAILED: … are not this guide's`: take the lines out by hand, run `named-checkconf`, and only if it prints nothing `rndc reconfig`, then step 7.
- `FAILED: … does not serve …`: `ZONE` is not step 2's.

## 6. Hand the key to the namespace

Do this once for each key, and again after *Change a key*, so that the key reaches the Secret `KEY_NAME` in the app namespace and the app team
never handles it. First the cluster administrator gives your SSO user the right to write that Secret and to read none. Then you read the key
over ssh and write it, on your own machine. *What you accept* above says who can read the key from then on.

The key passes your machine: it is in the memory of the program that runs the block, and in no file, command line or shell history. Close the
terminal afterwards. Whoever controls your machine, or has the ssh key you use, can read it.

For a vSphere Namespace on the Supervisor (ArgoCD's certificate), the cluster administrator's blocks are not needed: run *Let your login read
the key*, then [Hand the key to a vSphere Namespace (Supervisor)](#hand-the-key-to-a-vsphere-namespace-supervisor), then *Take the reading
away again*.

You need, besides the Prerequisites:

- the app namespace in the cluster;
- an SSO user of your own with **Can view** on the vSphere Namespace
  ([ADMIN-GRANT-ACCESS.md step 1](ADMIN-GRANT-ACCESS.md#1-give-the-person-a-role-on-the-vsphere-namespace-vcenter-administrator)), and your login to the
  cluster ([USER-LOGIN.md step 2](USER-LOGIN.md#2-log-in-with-the-vcf-cli));
- ssh to the DNS server as `DNS_USER` with a key and no question: run `ssh alice@192.0.2.10 true` by hand until it asks nothing.

### Give the DNS administrator the right (cluster administrator)

Run this once for each key and DNS administrator, so that they can write the key's Secret without reading any. It makes a Role and a
RoleBinding in the app namespace that let `SSO_USER` create Secrets there and change the one named `KEY_NAME`, and nothing else: no reading,
listing, patching or deleting. It then asks the cluster what the name may do. You then can tell the DNS administrator to go on. Set `SSO_USER`
to the SSO user name exactly as vCenter lists it, letter case included, and `APP_NAMESPACE` to a namespace that holds one app's workloads only:
never `argocd`, `kube-system`, `cert-manager` or another namespace in which a controller or operator reads Secrets to act with them.

Creating cannot be limited to one name. The DNS administrator can also create any other Secret in that namespace that is not there yet, and
something else there may then use it:

- a Secret a tool looks for by its name or label: a Helm release's, a TLS or image pull Secret that an app names and that is not made yet, the
  `<ISSUER_NAME>-account` Secret before the app team makes its Issuer;
- a token Secret for a ServiceAccount of the namespace: the cluster then writes a token that never ends into it. The DNS administrator cannot read
  it, but everyone who may read Secrets there can.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
ADMIN_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
APP_NAMESPACE="my-app"
KEY_NAME="my-vks-cluster-my-app"
SSO_USER="Alice@vsphere.local"

SSO_NAME="sso:$SSO_USER"
B="dns-key-$KEY_NAME-$(printf '%s' "$SSO_USER" | tr 'A-Z' 'a-z' | tr -c 'a-z0-9.\n' '-')"
RULES="$(printf '[{"apiGroups":[""],"resources":["secrets"],"verbs":["create"]},{"apiGroups":[""],"resourceNames":["%s"],"resources":["secrets"],"verbs":["update"]}]' "$KEY_NAME")"
vks_adm() { kubectl --kubeconfig "$ADMIN_KUBECONFIG" -n "$APP_NAMESPACE" "$@"; }
vks_may() {
  for v in "create secrets" "update secrets/$KEY_NAME" "update secrets/other" "get secrets/$KEY_NAME" "list secrets" "watch secrets" "patch secrets/$KEY_NAME" "delete secrets/$KEY_NAME" "deletecollection secrets"; do
    A="$(vks_adm auth can-i "${v%% *}" "${v#* }" --as "$SSO_NAME" </dev/null)"; RC=$?
    case "$RC $A" in "0 yes"|"0 yes - "*) A=yes ;; "1 no"|"1 no - "*) A=no ;; *) A="no answer" ;; esac
    printf '%s: %s\n' "$v" "$A"
  done
}
WANT="$(printf '%s: yes\n' "create secrets" "update secrets/$KEY_NAME"; printf '%s: no\n' "update secrets/other" "get secrets/$KEY_NAME" "list secrets" "watch secrets" "patch secrets/$KEY_NAME" "delete secrets/$KEY_NAME" "deletecollection secrets")"
if [ "$(printf '%s\n' "$KEY_NAME" "$APP_NAMESPACE" | LC_ALL=C grep -Exc '[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?')" != 2 ] || ! printf '%s\n' "$SSO_USER" | LC_ALL=C grep -Ex '[^@:]+@[^@:]+' >/dev/null; then
  echo "FAILED: a name is empty or not well formed (SSO_USER is the full name, such as Alice@vsphere.local); nothing was changed"
elif ! vks_adm get namespace "$APP_NAMESPACE" -o name || ! R="$(vks_adm get role "$B" --ignore-not-found -o name)" || ! RB="$(vks_adm get rolebinding "$B" --ignore-not-found -o name)"; then
  echo "FAILED: could not read the namespace $APP_NAMESPACE and its Roles (read the error above); nothing was changed"
elif [ -z "$R" ] && ! printf '{"apiVersion":"rbac.authorization.k8s.io/v1","kind":"Role","metadata":{"name":"%s"},"rules":%s}\n' "$B" "$RULES" | vks_adm create -f -; then
  echo "FAILED: the Role was not created (read the error above)"
elif [ "$(vks_adm get role "$B" -o 'jsonpath={.rules}')" != "$RULES" ]; then
  echo "FAILED: the Role $B has other rules than this guide's, or was not read: delete it, then run this again"
elif [ -z "$RB" ] && ! vks_adm create rolebinding "$B" --role="$B" --user="$SSO_NAME"; then
  echo "FAILED: the RoleBinding was not created (read the error above); the Role gives nobody a right"
elif [ "$(vks_adm get rolebinding "$B" -o 'jsonpath={.roleRef.kind} {.roleRef.name} {.subjects[*].kind} {.subjects[*].name}')" != "Role $B User $SSO_NAME" ]; then
  echo "FAILED: the RoleBinding $B is not for $SSO_NAME alone, or was not read: delete it, then run this again"
elif MAY="$(vks_may)"; i=0; while [ "$MAY" != "$WANT" ] && [ "$i" -lt 5 ]; do i=$((i+1)); sleep 2; MAY="$(vks_may)"; done; [ "$MAY" != "$WANT" ]; then
  printf '%s\n' "$MAY"
  echo "FAILED: the lines above are not create and update of $KEY_NAME alone: the user has another RoleBinding, or the cluster did not answer"
else
  echo "ok: $SSO_NAME may create Secrets in $APP_NAMESPACE and change $KEY_NAME, and by that name may not read, list, patch or delete one"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$ADMIN_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$APP_NAMESPACE = "my-app"
$KEY_NAME = "my-vks-cluster-my-app"
$SSO_USER = "Alice@vsphere.local"

& {
  $SSO_NAME = "sso:$SSO_USER"
  $NAME = '^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\z'
  $B = "dns-key-$KEY_NAME-" + ($SSO_USER.ToLowerInvariant() -creplace '[^a-z0-9.]', '-')
  $RULES = '[{"apiGroups":[""],"resources":["secrets"],"verbs":["create"]},{"apiGroups":[""],"resourceNames":["' + $KEY_NAME + '"],"resources":["secrets"],"verbs":["update"]}]'
  $ADM = @('--kubeconfig', $ADMIN_KUBECONFIG, '-n', $APP_NAMESPACE)
  $OutputEncoding = [Text.Encoding]::ASCII
  if ($KEY_NAME -cnotmatch $NAME -or $APP_NAMESPACE -cnotmatch $NAME -or $SSO_USER -notmatch '^[^@:]+@[^@:]+\z') {
    "FAILED: a name is empty or not well formed (SSO_USER is the full name, such as Alice@vsphere.local); nothing was changed"; return
  }
  $READ = $true
  $global:LASTEXITCODE = $null; kubectl @ADM get namespace $APP_NAMESPACE -o name; if ($LASTEXITCODE -ne 0) { $READ = $false }
  $global:LASTEXITCODE = $null; $R = kubectl @ADM get role $B --ignore-not-found -o name; if ($LASTEXITCODE -ne 0) { $READ = $false }
  $global:LASTEXITCODE = $null; $RB = kubectl @ADM get rolebinding $B --ignore-not-found -o name; if ($LASTEXITCODE -ne 0) { $READ = $false }
  if (-not $READ) { "FAILED: could not read the namespace $APP_NAMESPACE and its Roles (read the error above); nothing was changed"; return }
  if (-not $R) {
    $global:LASTEXITCODE = $null
    '{"apiVersion":"rbac.authorization.k8s.io/v1","kind":"Role","metadata":{"name":"' + $B + '"},"rules":' + $RULES + '}' | kubectl @ADM create -f -
    if ($LASTEXITCODE -ne 0) { "FAILED: the Role was not created (read the error above)"; return }
  }
  $global:LASTEXITCODE = $null; $GOT = [string](kubectl @ADM get role $B -o 'jsonpath={.rules}')
  if ($LASTEXITCODE -ne 0 -or $GOT -cne $RULES) { "FAILED: the Role $B has other rules than this guide's, or was not read: delete it, then run this again"; return }
  if (-not $RB) {
    $global:LASTEXITCODE = $null
    kubectl @ADM create rolebinding $B "--role=$B" "--user=$SSO_NAME"
    if ($LASTEXITCODE -ne 0) { "FAILED: the RoleBinding was not created (read the error above); the Role gives nobody a right"; return }
  }
  $global:LASTEXITCODE = $null; $GOT = [string](kubectl @ADM get rolebinding $B -o 'jsonpath={.roleRef.kind} {.roleRef.name} {.subjects[*].kind} {.subjects[*].name}')
  if ($LASTEXITCODE -ne 0 -or $GOT -cne "Role $B User $SSO_NAME") { "FAILED: the RoleBinding $B is not for $SSO_NAME alone, or was not read: delete it, then run this again"; return }
  for ($i = 0; $i -lt 6; $i++) {
    $BAD = @()
    foreach ($Q in @('yes create secrets', "yes update secrets/$KEY_NAME", 'no update secrets/other', "no get secrets/$KEY_NAME", 'no list secrets', 'no watch secrets', "no patch secrets/$KEY_NAME", "no delete secrets/$KEY_NAME", 'no deletecollection secrets')) {
      $W = $Q.Split(' ')
      $global:LASTEXITCODE = $null; $GOT = [string]($null | kubectl @ADM auth can-i $W[1] $W[2] --as $SSO_NAME)
      if ($LASTEXITCODE -eq 0 -and $GOT -cmatch '^yes( - |\z)') { $GOT = 'yes' } elseif ($LASTEXITCODE -eq 1 -and $GOT -cmatch '^no( - |\z)') { $GOT = 'no' } else { $GOT = 'no answer' }
      if ($GOT -cne $W[0]) { $BAD += "$($W[1]) $($W[2]): $GOT" }
    }
    if ($BAD.Count -eq 0) { break }
    if ($i -lt 5) { Start-Sleep -Seconds 2 }
  }
  if ($BAD.Count -ne 0) {
    $BAD
    "FAILED: the lines above are not create and update of $KEY_NAME alone: the user has another RoleBinding, or the cluster did not answer"
  } else {
    "ok: $SSO_NAME may create Secrets in $APP_NAMESPACE and change $KEY_NAME, and by that name may not read, list, patch or delete one"
  }
}
```

</details>

**Expect:** `namespace/my-app`, `role.rbac.authorization.k8s.io/… created`, `rolebinding.rbac.authorization.k8s.io/… created`, then
`ok: sso:Alice@vsphere.local may create Secrets in my-app and change my-vks-cluster-my-app, and by that name may not …`. Run again: no `created` lines.

**If not:**
- `FAILED: the lines above are not …`: the user has rights of their own in the namespace (`edit`, for example): use a user without them, or
  accept that they read every Secret there. Rights through an SSO group are not asked here; the person's own login is asked when they hand the key over.
- `FAILED: the Role … has other rules` or `the RoleBinding … is not for …`: read it, delete it, run the block again.
- `FAILED: could not read …` after `NotFound`: the app namespace is not there yet.
- `Forbidden`: use the cluster administrator's kubeconfig.

### Take the right away (cluster administrator)

Run this when a key is revoked, or another DNS administrator takes over. It deletes the RoleBinding and the Role of the block above, if
the RoleBinding is for `SSO_USER` and nobody else; the right stops within seconds. It names the RoleBindings of this key, or of one whose name
begins like it, that stay. The Secret stays. Set the names as above. Then look for what may have been made with the right: list the token Secrets of the
namespace, `kubectl --kubeconfig <admin file> -n my-app get secrets --field-selector type=kubernetes.io/service-account-token`, and delete one
that nobody of the team made.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
ADMIN_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
APP_NAMESPACE="my-app"
KEY_NAME="my-vks-cluster-my-app"
SSO_USER="Alice@vsphere.local"

SSO_NAME="sso:$SSO_USER"
B="dns-key-$KEY_NAME-$(printf '%s' "$SSO_USER" | tr 'A-Z' 'a-z' | tr -c 'a-z0-9.\n' '-')"
vks_adm() { kubectl --kubeconfig "$ADMIN_KUBECONFIG" -n "$APP_NAMESPACE" "$@"; }
vks_may() {
  A="$(vks_adm auth can-i update "secrets/$KEY_NAME" --as "$SSO_NAME" </dev/null)"; RC=$?
  case "$RC $A" in "1 no"|"1 no - "*) echo no ;; *) echo "not known" ;; esac
}
vks_left() { printf '%s\n' "$LIST" | awk -v p="dns-key-$KEY_NAME-" -v b="$B" 'index($1, p) == 1 && $1 != b { print "also there: " $0 }'; }
if [ "$(printf '%s\n' "$KEY_NAME" "$APP_NAMESPACE" | LC_ALL=C grep -Exc '[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?')" != 2 ] || ! printf '%s\n' "$SSO_USER" | LC_ALL=C grep -Ex '[^@:]+@[^@:]+' >/dev/null; then
  echo "FAILED: a name is empty or not well formed (SSO_USER is the full name, such as Alice@vsphere.local); nothing was deleted"
elif ! vks_adm get namespace "$APP_NAMESPACE" -o name; then
  echo "FAILED: could not read the namespace $APP_NAMESPACE; nothing was deleted: THE RIGHT MAY STILL BE THERE"
elif ! LIST="$(vks_adm get rolebindings --no-headers -o 'custom-columns=NAME:.metadata.name,FOR:.subjects[*].name')" || ! R="$(vks_adm get role "$B" --ignore-not-found -o name)" || ! RB="$(vks_adm get rolebinding "$B" --ignore-not-found -o name)"; then
  echo "FAILED: could not read the Roles and RoleBindings of $APP_NAMESPACE; nothing was deleted: THE RIGHT MAY STILL BE THERE"
elif [ -z "$R$RB" ]; then
  vks_left
  echo "FAILED: nothing found: $APP_NAMESPACE has no RoleBinding $B; nothing was deleted: is SSO_USER or KEY_NAME spelled right?"
elif [ -n "$RB" ] && [ "$(vks_adm get rolebinding "$B" -o 'jsonpath={.roleRef.kind} {.roleRef.name} {.subjects[*].kind} {.subjects[*].name}')" != "Role $B User $SSO_NAME" ]; then
  printf '%s\n' "$LIST" | grep -F "$B "
  echo "FAILED: the RoleBinding $B is not for $SSO_NAME alone (above), or was not read; nothing was deleted"
elif [ -n "$RB" ] && ! vks_adm delete rolebinding "$B"; then
  echo "FAILED: the RoleBinding $B was not deleted (read the error above): THE RIGHT MAY STILL BE THERE"
elif [ -n "$R" ] && ! vks_adm delete role "$B"; then
  echo "FAILED: the RoleBinding is gone; the Role $B, which gives nobody a right now, was not deleted (read the error above): run this again"
elif MAY="$(vks_may)"; i=0; while [ "$MAY" != no ] && [ "$i" -lt 5 ]; do i=$((i+1)); sleep 2; MAY="$(vks_may)"; done; [ "$MAY" != no ]; then
  echo "FAILED: $SSO_NAME may still change the Secret $KEY_NAME (another RoleBinding), or the cluster did not answer"
else
  vks_left
  echo "ok: $SSO_NAME may not change the Secret $KEY_NAME any more"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$ADMIN_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$APP_NAMESPACE = "my-app"
$KEY_NAME = "my-vks-cluster-my-app"
$SSO_USER = "Alice@vsphere.local"

& {
  $SSO_NAME = "sso:$SSO_USER"
  $NAME = '^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\z'
  $B = "dns-key-$KEY_NAME-" + ($SSO_USER.ToLowerInvariant() -creplace '[^a-z0-9.]', '-')
  $ADM = @('--kubeconfig', $ADMIN_KUBECONFIG, '-n', $APP_NAMESPACE)
  if ($KEY_NAME -cnotmatch $NAME -or $APP_NAMESPACE -cnotmatch $NAME -or $SSO_USER -notmatch '^[^@:]+@[^@:]+\z') {
    "FAILED: a name is empty or not well formed (SSO_USER is the full name, such as Alice@vsphere.local); nothing was deleted"; return
  }
  $global:LASTEXITCODE = $null; kubectl @ADM get namespace $APP_NAMESPACE -o name
  if ($LASTEXITCODE -ne 0) { "FAILED: could not read the namespace ${APP_NAMESPACE}; nothing was deleted: THE RIGHT MAY STILL BE THERE"; return }
  $READ = $true
  $global:LASTEXITCODE = $null; $LIST = @(kubectl @ADM get rolebindings --no-headers -o 'custom-columns=NAME:.metadata.name,FOR:.subjects[*].name'); if ($LASTEXITCODE -ne 0) { $READ = $false }
  $global:LASTEXITCODE = $null; $R = kubectl @ADM get role $B --ignore-not-found -o name; if ($LASTEXITCODE -ne 0) { $READ = $false }
  $global:LASTEXITCODE = $null; $RB = kubectl @ADM get rolebinding $B --ignore-not-found -o name; if ($LASTEXITCODE -ne 0) { $READ = $false }
  if (-not $READ) { "FAILED: could not read the Roles and RoleBindings of ${APP_NAMESPACE}; nothing was deleted: THE RIGHT MAY STILL BE THERE"; return }
  $LEFT = @($LIST | Where-Object { $_.StartsWith("dns-key-$KEY_NAME-") -and -not $_.StartsWith("$B ") } | ForEach-Object { "also there: $_" })
  if (-not $R -and -not $RB) { $LEFT; "FAILED: nothing found: $APP_NAMESPACE has no RoleBinding ${B}; nothing was deleted: is SSO_USER or KEY_NAME spelled right?"; return }
  if ($RB) {
    $global:LASTEXITCODE = $null; $GOT = [string](kubectl @ADM get rolebinding $B -o 'jsonpath={.roleRef.kind} {.roleRef.name} {.subjects[*].kind} {.subjects[*].name}')
    if ($LASTEXITCODE -ne 0 -or $GOT -cne "Role $B User $SSO_NAME") {
      $LIST | Where-Object { $_.StartsWith("$B ") }
      "FAILED: the RoleBinding $B is not for $SSO_NAME alone (above), or was not read; nothing was deleted"; return
    }
    $global:LASTEXITCODE = $null; kubectl @ADM delete rolebinding $B
    if ($LASTEXITCODE -ne 0) { "FAILED: the RoleBinding $B was not deleted (read the error above): THE RIGHT MAY STILL BE THERE"; return }
  }
  if ($R) {
    $global:LASTEXITCODE = $null; kubectl @ADM delete role $B
    if ($LASTEXITCODE -ne 0) { "FAILED: the RoleBinding is gone; the Role $B, which gives nobody a right now, was not deleted (read the error above): run this again"; return }
  }
  for ($i = 0; $i -lt 6; $i++) {
    $global:LASTEXITCODE = $null; $GOT = [string]($null | kubectl @ADM auth can-i update "secrets/$KEY_NAME" --as $SSO_NAME)
    $MAY = -not ($LASTEXITCODE -eq 1 -and $GOT -cmatch '^no( - |\z)')
    if (-not $MAY) { break }
    if ($i -lt 5) { Start-Sleep -Seconds 2 }
  }
  if ($MAY) {
    "FAILED: $SSO_NAME may still change the Secret $KEY_NAME (another RoleBinding), or the cluster did not answer"
  } else {
    $LEFT
    "ok: $SSO_NAME may not change the Secret $KEY_NAME any more"
  }
}
```

</details>

**Expect:** `namespace/my-app`, two `deleted` lines, then `ok: … may not change the Secret … any more`. A line `also there: …` names a RoleBinding
of another DNS administrator. Run again after an `ok:`,
it says `FAILED: nothing found: …`: that is right then.

**If not:**
- `FAILED: nothing found: …` at the first run: `SSO_USER` or `KEY_NAME` is misspelled: compare it with the `also there` lines.
- `FAILED: … is not for … alone (above) …`: another user's name gives the same name for the RoleBinding, or the letter case differs: set
  `SSO_USER` to the name above, without `sso:`.
- `FAILED: … may still change …`: find the other one: `kubectl … -n my-app get rolebindings -o wide`.
- `… THE RIGHT MAY STILL BE THERE`: read the error above it, then run the block again.

### Let your login read the key (root on the DNS server)

Run this once for each key, after step 4, so that `DNS_USER`, your own login on this server, can read this one key and its record with `sudo`
without a password. It refuses a key that step 4 did not record for this namespace and cluster, and a key that another login may read already.
You then can hand the key over. Set the values as in step 4, and `DNS_USER`.

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
KEY_NAME="my-vks-cluster-my-app"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
APP_NAMESPACE="my-app"
VKS_API="192.0.2.60:6443"
DNS_USER="alice"
BIND_DIR="/etc/bind"

F="$BIND_DIR/acme/keys/$KEY_NAME.conf"
W="$BIND_DIR/acme/owners/$KEY_NAME.owner"
S="/etc/sudoers.d/acme-key-$KEY_NAME"
RULE="$DNS_USER ALL=(root) NOPASSWD: /usr/bin/cat $W $F"
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! command -v visudo >/dev/null 2>&1; then
  echo "MISSING: sudo (your distribution's package)"
elif ! printf '%s\n' "$KEY_NAME" | LC_ALL=C grep -Ex '[a-z0-9]([a-z0-9-]{0,60}[a-z0-9])?' >/dev/null; then
  echo "FAILED: KEY_NAME may hold a-z, 0-9 and - only; nothing was changed"
elif ! printf '%s\n' "$DNS_USER" | LC_ALL=C grep -Ex '[a-z_][a-z0-9_-]*' >/dev/null || ! id -u "$DNS_USER" >/dev/null; then
  echo "FAILED: DNS_USER is not a login on this server, or holds more than a-z, 0-9, _ and -; nothing was changed"
elif ! grep -Fx "include \"$F\";" "$BIND_DIR/acme/keys.conf" >/dev/null; then
  echo "FAILED: there is no key $KEY_NAME (step 4); nothing was changed"
elif [ "$(cat "$W")" != "$KEY_NAME $VSPHERE_NAMESPACE $VKS_CLUSTER $APP_NAMESPACE $VKS_API" ]; then
  echo "FAILED: the key $KEY_NAME is not recorded for $VSPHERE_NAMESPACE, $VKS_CLUSTER, $APP_NAMESPACE, $VKS_API (step 4); nothing was changed"
elif [ -e "$S" ] && [ "$(cat "$S")" = "$RULE" ]; then
  echo "kept: $DNS_USER may read the key $KEY_NAME with sudo already"
elif [ -e "$S" ]; then
  cat "$S"
  echo "FAILED: another login may read the key $KEY_NAME (above): run Take the reading away again first; nothing was changed"
elif ! (U="$(mktemp "$S.XXXXXX")" && { printf '%s\n' "$RULE" > "$U" && chmod 440 "$U" && visudo -cf "$U" >/dev/null && ln "$U" "$S"; RC=$?; rm -f "${U:?}"; exit "$RC"; }); then
  echo "FAILED: $S was not written (read the error above): step 6 cannot read the key"
else
  echo "ok: $DNS_USER may read the key $KEY_NAME with sudo"
fi
```

</details>

**Expect:** `ok: alice may read the key my-vks-cluster-my-app with sudo`. Run again: `kept: …`.

**If not:**
- `FAILED: the key … is not recorded for …`: run step 4 with the same values: it says whose key it is.
- `FAILED: another login may read …`: one login for each key. [Take the reading away again](#take-the-reading-away-again-root-on-the-dns-server), then run the block again.
- `FAILED: there is no key …`: run step 4 first.
- `FAILED: DNS_USER is not …`: a login with `@`, `.` or `\` in its name cannot be used here; use a local one.
- `FAILED: … was not written`: read the error above it, then run the block again. `File exists`: another run of this block wrote it: run it again.

### Hand the key over the first time (DNS administrator)

Run this once for each key, after the cluster administrator's block. It asks the cluster whether your login may read Secrets there and stops if it may, or if the kubeconfig is
of another cluster than `VKS_API`. It then reads the key and its record from the DNS server over ssh, refuses anything that is not exactly this namespace's record and one whole key, creates the Secret `KEY_NAME` in the app namespace, and compares what
the cluster stored with what it sent. It never replaces a Secret. You then tell the team the DNS server's address, the key's name, which is
also the Secret's, and the granted names. Set
`DNS_SSH` to your login on the DNS server, the names and `VKS_API` as in step 4, and `SSO_USER` as in your login to the cluster.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
DNS_SSH="alice@192.0.2.10"
KEY_NAME="my-vks-cluster-my-app"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
APP_NAMESPACE="my-app"
VKS_API="192.0.2.60:6443"
SSO_USER="alice@vsphere.local"
VKS_USER_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}-${SSO_USER}.kubeconfig"
BIND_DIR="/etc/bind"

(
  set +ax
  unset VKS_TEXT VKS_VALUE VKS_B64 VKS_BACK
  vks_no() {
    A="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" -n "$APP_NAMESPACE" auth can-i "$@" </dev/null)"; RC=$?
    case "$RC $A" in "1 no"|"1 no - "*) return 0 ;; *) return 1 ;; esac
  }
  if [ "$(printf '%s\n' "$KEY_NAME" "$VSPHERE_NAMESPACE" "$VKS_CLUSTER" "$APP_NAMESPACE" | LC_ALL=C grep -Exc '[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?')" != 4 ] || ! printf '%s\n' "$BIND_DIR" | LC_ALL=C grep -Ex '(/[A-Za-z0-9_.-]+)+' >/dev/null || [ "$(printf '%s\n' "$VKS_API" | LC_ALL=C grep -Exc '[a-z0-9.-]+:[0-9]{1,5}')" != 1 ]; then
    echo "FAILED: a name is empty or holds more than a-z, 0-9 and -, BIND_DIR is not a plain path, or VKS_API is not host:port; nothing was created"
  elif [ "$KEY_NAME" != "$VKS_CLUSTER-$APP_NAMESPACE" ] && ! printf '%s\n' "$KEY_NAME" | LC_ALL=C grep -Ex "$VKS_CLUSTER-$APP_NAMESPACE-[2-9]" >/dev/null; then
    echo "FAILED: KEY_NAME is not $VKS_CLUSTER-$APP_NAMESPACE; nothing was created"
  elif ! command -v kubectl >/dev/null 2>&1; then
    echo "MISSING: kubectl (KUBECTL.md)"
  elif ! command -v ssh >/dev/null 2>&1; then
    echo "MISSING: ssh"
  elif [ ! -s "$VKS_USER_KUBECONFIG" ]; then
    echo "FAILED: $VKS_USER_KUBECONFIG is not there (USER-LOGIN.md step 2); nothing was created"
  elif ! API="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" config view --minify -o 'jsonpath={.clusters[0].cluster.server}' </dev/null)" || [ "$API" != "https://$VKS_API" ]; then
    printf '%s\n' "$API"
    echo "FAILED: $VKS_USER_KUBECONFIG is not for https://$VKS_API (its address is above); nothing was created"
  elif ! vks_no get "secrets/$KEY_NAME" || ! vks_no list secrets; then
    echo "FAILED: your login may read Secrets in $APP_NAMESPACE, or the cluster did not say no (read the error above); nothing was created"
  elif ! VKS_TEXT="$(ssh -n -T -o BatchMode=yes -o ConnectTimeout=20 -- "$DNS_SSH" "sudo -n /usr/bin/cat $BIND_DIR/acme/owners/$KEY_NAME.owner $BIND_DIR/acme/keys/$KEY_NAME.conf")"; then
    echo "FAILED: the key was not read from the DNS server, or not to its end (read the error above); nothing was created"
  elif VKS_VALUE="${VKS_TEXT##*secret }"; VKS_VALUE="${VKS_VALUE#?}"; VKS_VALUE="${VKS_VALUE%?????}"; [ "${#VKS_VALUE}" != 44 ] || ! printf '%s\n' "$VKS_VALUE" | LC_ALL=C grep -Ex '[A-Za-z0-9+/]{43}=' >/dev/null; then
    echo "FAILED: the DNS server did not send a whole key (44 characters); nothing was created"
  elif [ "$VKS_TEXT" != "$(printf '%s %s %s %s %s\nkey "%s" {\n\talgorithm hmac-sha256;\n\tsecret "%s";\n};' "$KEY_NAME" "$VSPHERE_NAMESPACE" "$VKS_CLUSTER" "$APP_NAMESPACE" "$VKS_API" "$KEY_NAME" "$VKS_VALUE")" ]; then
    echo "FAILED: the DNS server's record is not for $VSPHERE_NAMESPACE, $VKS_CLUSTER, $APP_NAMESPACE, $VKS_API, or the key file is not step 4's; nothing was created"
  elif VKS_B64="$(printf '%s' "$VKS_VALUE" | base64 | tr -d '\n')"; [ "${#VKS_B64}" != 60 ]; then
    echo "FAILED: base64 did not work on this machine; nothing was created"
  elif ! VKS_BACK="$(printf '{"apiVersion":"v1","kind":"Secret","metadata":{"name":"%s","namespace":"%s"},"type":"Opaque","data":{"secret":"%s"}}\n' "$KEY_NAME" "$APP_NAMESPACE" "$VKS_B64" \
      | kubectl --kubeconfig "$VKS_USER_KUBECONFIG" -n "$APP_NAMESPACE" create -f - -o 'jsonpath={.data.secret}')"; then
    echo "FAILED: the Secret $KEY_NAME was not created, or it is not known (read the error above)"
  elif [ "$VKS_BACK" != "$VKS_B64" ]; then
    echo "FAILED: the cluster stored another value than was sent: the Secret $KEY_NAME does NOT hold the key"
  else
    echo "ok: the Secret $KEY_NAME in $APP_NAMESPACE holds the key"
  fi
)
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$DNS_SSH = "alice@192.0.2.10"
$KEY_NAME = "my-vks-cluster-my-app"
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$APP_NAMESPACE = "my-app"
$VKS_API = "192.0.2.60:6443"
$SSO_USER = "alice@vsphere.local"
$VKS_USER_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}-${SSO_USER}.kubeconfig"
$BIND_DIR = "/etc/bind"

& {
  $NAME = '^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\z'
  $NL = [string][char]10; $TAB = [string][char]9
  $OutputEncoding = [Text.Encoding]::ASCII
  if ($KEY_NAME -cnotmatch $NAME -or $VSPHERE_NAMESPACE -cnotmatch $NAME -or $VKS_CLUSTER -cnotmatch $NAME -or $APP_NAMESPACE -cnotmatch $NAME -or $BIND_DIR -cnotmatch '^(/[A-Za-z0-9_.-]+)+\z' -or $VKS_API -cnotmatch '^[a-z0-9.-]+:[0-9]{1,5}\z') {
    "FAILED: a name is empty or holds more than a-z, 0-9 and -, BIND_DIR is not a plain path, or VKS_API is not host:port; nothing was created"; return
  }
  if ($KEY_NAME -cnotmatch "^$VKS_CLUSTER-$APP_NAMESPACE(-[2-9])?\z") { "FAILED: KEY_NAME is not $VKS_CLUSTER-${APP_NAMESPACE}; nothing was created"; return }
  if (-not (Get-Command kubectl -ErrorAction SilentlyContinue)) { "MISSING: kubectl (KUBECTL.md)"; return }
  if (-not (Get-Command ssh -ErrorAction SilentlyContinue)) { "MISSING: ssh"; return }
  if (-not (Test-Path -LiteralPath $VKS_USER_KUBECONFIG -PathType Leaf)) { "FAILED: $VKS_USER_KUBECONFIG is not there (USER-LOGIN.md step 2); nothing was created"; return }
  $global:LASTEXITCODE = $null; $API = [string]($null | kubectl --kubeconfig $VKS_USER_KUBECONFIG config view --minify -o 'jsonpath={.clusters[0].cluster.server}')
  if ($LASTEXITCODE -ne 0 -or $API -cne "https://$VKS_API") { $API; "FAILED: $VKS_USER_KUBECONFIG is not for https://$VKS_API (its address is above); nothing was created"; return }
  foreach ($Q in @("get secrets/$KEY_NAME", 'list secrets')) {
    $W = $Q.Split(' ')
    $global:LASTEXITCODE = $null; $GOT = [string]($null | kubectl --kubeconfig $VKS_USER_KUBECONFIG -n $APP_NAMESPACE auth can-i $W[0] $W[1])
    if ($LASTEXITCODE -ne 1 -or $GOT -cnotmatch '^no( - |\z)') { "FAILED: your login may read Secrets in $APP_NAMESPACE, or the cluster did not say no (read the error above); nothing was created"; return }
  }
  $global:LASTEXITCODE = $null
  $TEXT = [string]::Join($NL, @(ssh -n -T -o BatchMode=yes -o ConnectTimeout=20 '--' $DNS_SSH "sudo -n /usr/bin/cat $BIND_DIR/acme/owners/$KEY_NAME.owner $BIND_DIR/acme/keys/$KEY_NAME.conf"))
  if ($LASTEXITCODE -ne 0) { "FAILED: the key was not read from the DNS server, or not to its end (read the error above); nothing was created"; return }
  if (-not [regex]::IsMatch($TEXT, 'secret "[A-Za-z0-9+/]{43}=";\n\};\z')) { "FAILED: the DNS server did not send a whole key (44 characters); nothing was created"; return }
  $VALUE = $TEXT.Substring($TEXT.Length - 49, 44)
  if ($TEXT -cne ("$KEY_NAME $VSPHERE_NAMESPACE $VKS_CLUSTER $APP_NAMESPACE $VKS_API" + $NL + 'key "' + $KEY_NAME + '" {' + $NL + $TAB + 'algorithm hmac-sha256;' + $NL + $TAB + 'secret "' + $VALUE + '";' + $NL + '};')) {
    "FAILED: the DNS server's record is not for $VSPHERE_NAMESPACE, $VKS_CLUSTER, $APP_NAMESPACE, $VKS_API, or the key file is not step 4's; nothing was created"; return
  }
  $B64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($VALUE))
  $global:LASTEXITCODE = $null
  $BACK = [string]::Join($NL, @('{"apiVersion":"v1","kind":"Secret","metadata":{"name":"' + $KEY_NAME + '","namespace":"' + $APP_NAMESPACE + '"},"type":"Opaque","data":{"secret":"' + $B64 + '"}}' | kubectl --kubeconfig $VKS_USER_KUBECONFIG -n $APP_NAMESPACE create -f - -o 'jsonpath={.data.secret}'))
  if ($LASTEXITCODE -ne 0) { "FAILED: the Secret $KEY_NAME was not created, or it is not known (read the error above)"; return }
  if ($BACK -cne $B64) { "FAILED: the cluster stored another value than was sent: the Secret $KEY_NAME does NOT hold the key"; return }
  "ok: the Secret $KEY_NAME in $APP_NAMESPACE holds the key"
}
```

</details>

**Expect:** `ok: the Secret my-vks-cluster-my-app in my-app holds the key`. Run again: `Error from server (AlreadyExists): …`, then
`FAILED: the Secret … was not created, or it is not known …`: nothing was changed.

**If not:**
- `AlreadyExists`: a Secret of that name is there, and you may not read it. If this key was handed over before, or this block ended without a
  line, run [the next block](#put-a-changed-key-in-the-secret-dns-administrator): the Secret then holds the right key. Else first ask the team what that Secret is.
- `Permission denied (publickey…)` or `Host key verification failed`: run `ssh alice@192.0.2.10 true` by hand until it asks nothing.
- `Bad SSH2 cipher spec` (Photon OS 5): run [Photon OS 5](PREREQS.md#photon-os-5)'s line again.
- `sudo: a password is required` or `sudo: interactive authentication is required`: *Let your login read the key* was not run for this key and login, or `BIND_DIR` is not the server's.
- `No such file or directory`: `KEY_NAME` is not a key of this server, or its record is not there: step 4.
- `FAILED: the DNS server did not send a whole key`: run step 7 on the server.
- `FAILED: the DNS server's record is not for …`: the key belongs to another namespace, or a name above is wrong: compare them with step 4's. Text
  that your login prints on the server (a greeting in `.bashrc`) is refused too.
- `Forbidden`: the cluster administrator's block above was not run for you, or for a name in other letter case. `NotFound`: no such namespace.
- `Unauthorized`: log in again ([USER-LOGIN.md step 4](USER-LOGIN.md#4-when-the-login-ends)).
- a timeout before `FAILED: … was not created, or it is not known`: the Secret may be there: run the next block; if it says `NotFound`, run this again.
- `FAILED: the cluster stored another value`: something in the cluster changes Secrets as they are made; the Secret is there. Ask the cluster's administrator.
- `FAILED: … is not for https://…`: the kubeconfig is of another cluster (two clusters of one name in two vSphere Namespaces share this file's name: log in
  again, to the one you mean), or `VKS_API` is not what the cluster administrator gave you. Change nothing in the record to get past this.
- `FAILED: your login may read Secrets …`: use an SSO user without rights of its own in this cluster, also through a group; or the cluster did not answer:
  read the error above.
- `FAILED: KEY_NAME is not …`: the key's name is the cluster's and the namespace's, joined by `-` (with `-2` to `-9` if step 4 said so).

### Put a changed key in the Secret (DNS administrator)

Run this at once after [Change a key](#change-a-key), so that the namespace's certificates can renew again, and after a first hand-over whose end you
do not know. It does the same as the block above, but replaces the content of the Secret that is there. Run again, it writes the same key
again. Set the values as above.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
DNS_SSH="alice@192.0.2.10"
KEY_NAME="my-vks-cluster-my-app"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
APP_NAMESPACE="my-app"
VKS_API="192.0.2.60:6443"
SSO_USER="alice@vsphere.local"
VKS_USER_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}-${SSO_USER}.kubeconfig"
BIND_DIR="/etc/bind"

(
  set +ax
  unset VKS_TEXT VKS_VALUE VKS_B64 VKS_BACK
  vks_no() {
    A="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" -n "$APP_NAMESPACE" auth can-i "$@" </dev/null)"; RC=$?
    case "$RC $A" in "1 no"|"1 no - "*) return 0 ;; *) return 1 ;; esac
  }
  if [ "$(printf '%s\n' "$KEY_NAME" "$VSPHERE_NAMESPACE" "$VKS_CLUSTER" "$APP_NAMESPACE" | LC_ALL=C grep -Exc '[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?')" != 4 ] || ! printf '%s\n' "$BIND_DIR" | LC_ALL=C grep -Ex '(/[A-Za-z0-9_.-]+)+' >/dev/null || [ "$(printf '%s\n' "$VKS_API" | LC_ALL=C grep -Exc '[a-z0-9.-]+:[0-9]{1,5}')" != 1 ]; then
    echo "FAILED: a name is empty or holds more than a-z, 0-9 and -, BIND_DIR is not a plain path, or VKS_API is not host:port; nothing was changed"
  elif [ "$KEY_NAME" != "$VKS_CLUSTER-$APP_NAMESPACE" ] && ! printf '%s\n' "$KEY_NAME" | LC_ALL=C grep -Ex "$VKS_CLUSTER-$APP_NAMESPACE-[2-9]" >/dev/null; then
    echo "FAILED: KEY_NAME is not $VKS_CLUSTER-$APP_NAMESPACE; nothing was changed"
  elif ! command -v kubectl >/dev/null 2>&1; then
    echo "MISSING: kubectl (KUBECTL.md)"
  elif ! command -v ssh >/dev/null 2>&1; then
    echo "MISSING: ssh"
  elif [ ! -s "$VKS_USER_KUBECONFIG" ]; then
    echo "FAILED: $VKS_USER_KUBECONFIG is not there (USER-LOGIN.md step 2); nothing was changed"
  elif ! API="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" config view --minify -o 'jsonpath={.clusters[0].cluster.server}' </dev/null)" || [ "$API" != "https://$VKS_API" ]; then
    printf '%s\n' "$API"
    echo "FAILED: $VKS_USER_KUBECONFIG is not for https://$VKS_API (its address is above); nothing was changed"
  elif ! vks_no get "secrets/$KEY_NAME" || ! vks_no list secrets; then
    echo "FAILED: your login may read Secrets in $APP_NAMESPACE, or the cluster did not say no (read the error above); nothing was changed"
  elif ! VKS_TEXT="$(ssh -n -T -o BatchMode=yes -o ConnectTimeout=20 -- "$DNS_SSH" "sudo -n /usr/bin/cat $BIND_DIR/acme/owners/$KEY_NAME.owner $BIND_DIR/acme/keys/$KEY_NAME.conf")"; then
    echo "FAILED: the key was not read from the DNS server, or not to its end (read the error above); nothing was changed"
  elif VKS_VALUE="${VKS_TEXT##*secret }"; VKS_VALUE="${VKS_VALUE#?}"; VKS_VALUE="${VKS_VALUE%?????}"; [ "${#VKS_VALUE}" != 44 ] || ! printf '%s\n' "$VKS_VALUE" | LC_ALL=C grep -Ex '[A-Za-z0-9+/]{43}=' >/dev/null; then
    echo "FAILED: the DNS server did not send a whole key (44 characters); nothing was changed"
  elif [ "$VKS_TEXT" != "$(printf '%s %s %s %s %s\nkey "%s" {\n\talgorithm hmac-sha256;\n\tsecret "%s";\n};' "$KEY_NAME" "$VSPHERE_NAMESPACE" "$VKS_CLUSTER" "$APP_NAMESPACE" "$VKS_API" "$KEY_NAME" "$VKS_VALUE")" ]; then
    echo "FAILED: the DNS server's record is not for $VSPHERE_NAMESPACE, $VKS_CLUSTER, $APP_NAMESPACE, $VKS_API, or the key file is not step 4's; nothing was changed"
  elif VKS_B64="$(printf '%s' "$VKS_VALUE" | base64 | tr -d '\n')"; [ "${#VKS_B64}" != 60 ]; then
    echo "FAILED: base64 did not work on this machine; nothing was changed"
  elif ! VKS_BACK="$(printf '{"apiVersion":"v1","kind":"Secret","metadata":{"name":"%s","namespace":"%s"},"type":"Opaque","data":{"secret":"%s"}}\n' "$KEY_NAME" "$APP_NAMESPACE" "$VKS_B64" \
      | kubectl --kubeconfig "$VKS_USER_KUBECONFIG" -n "$APP_NAMESPACE" replace -f - -o 'jsonpath={.data.secret}')"; then
    echo "FAILED: the Secret $KEY_NAME was not replaced, or it is not known (read the error above)"
  elif [ "$VKS_BACK" != "$VKS_B64" ]; then
    echo "FAILED: the cluster stored another value than was sent: the Secret $KEY_NAME does NOT hold the key"
  else
    echo "ok: the Secret $KEY_NAME in $APP_NAMESPACE holds the key that the DNS server has now"
  fi
)
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$DNS_SSH = "alice@192.0.2.10"
$KEY_NAME = "my-vks-cluster-my-app"
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$APP_NAMESPACE = "my-app"
$VKS_API = "192.0.2.60:6443"
$SSO_USER = "alice@vsphere.local"
$VKS_USER_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}-${SSO_USER}.kubeconfig"
$BIND_DIR = "/etc/bind"

& {
  $NAME = '^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\z'
  $NL = [string][char]10; $TAB = [string][char]9
  $OutputEncoding = [Text.Encoding]::ASCII
  if ($KEY_NAME -cnotmatch $NAME -or $VSPHERE_NAMESPACE -cnotmatch $NAME -or $VKS_CLUSTER -cnotmatch $NAME -or $APP_NAMESPACE -cnotmatch $NAME -or $BIND_DIR -cnotmatch '^(/[A-Za-z0-9_.-]+)+\z' -or $VKS_API -cnotmatch '^[a-z0-9.-]+:[0-9]{1,5}\z') {
    "FAILED: a name is empty or holds more than a-z, 0-9 and -, BIND_DIR is not a plain path, or VKS_API is not host:port; nothing was changed"; return
  }
  if ($KEY_NAME -cnotmatch "^$VKS_CLUSTER-$APP_NAMESPACE(-[2-9])?\z") { "FAILED: KEY_NAME is not $VKS_CLUSTER-${APP_NAMESPACE}; nothing was changed"; return }
  if (-not (Get-Command kubectl -ErrorAction SilentlyContinue)) { "MISSING: kubectl (KUBECTL.md)"; return }
  if (-not (Get-Command ssh -ErrorAction SilentlyContinue)) { "MISSING: ssh"; return }
  if (-not (Test-Path -LiteralPath $VKS_USER_KUBECONFIG -PathType Leaf)) { "FAILED: $VKS_USER_KUBECONFIG is not there (USER-LOGIN.md step 2); nothing was changed"; return }
  $global:LASTEXITCODE = $null; $API = [string]($null | kubectl --kubeconfig $VKS_USER_KUBECONFIG config view --minify -o 'jsonpath={.clusters[0].cluster.server}')
  if ($LASTEXITCODE -ne 0 -or $API -cne "https://$VKS_API") { $API; "FAILED: $VKS_USER_KUBECONFIG is not for https://$VKS_API (its address is above); nothing was changed"; return }
  foreach ($Q in @("get secrets/$KEY_NAME", 'list secrets')) {
    $W = $Q.Split(' ')
    $global:LASTEXITCODE = $null; $GOT = [string]($null | kubectl --kubeconfig $VKS_USER_KUBECONFIG -n $APP_NAMESPACE auth can-i $W[0] $W[1])
    if ($LASTEXITCODE -ne 1 -or $GOT -cnotmatch '^no( - |\z)') { "FAILED: your login may read Secrets in $APP_NAMESPACE, or the cluster did not say no (read the error above); nothing was changed"; return }
  }
  $global:LASTEXITCODE = $null
  $TEXT = [string]::Join($NL, @(ssh -n -T -o BatchMode=yes -o ConnectTimeout=20 '--' $DNS_SSH "sudo -n /usr/bin/cat $BIND_DIR/acme/owners/$KEY_NAME.owner $BIND_DIR/acme/keys/$KEY_NAME.conf"))
  if ($LASTEXITCODE -ne 0) { "FAILED: the key was not read from the DNS server, or not to its end (read the error above); nothing was changed"; return }
  if (-not [regex]::IsMatch($TEXT, 'secret "[A-Za-z0-9+/]{43}=";\n\};\z')) { "FAILED: the DNS server did not send a whole key (44 characters); nothing was changed"; return }
  $VALUE = $TEXT.Substring($TEXT.Length - 49, 44)
  if ($TEXT -cne ("$KEY_NAME $VSPHERE_NAMESPACE $VKS_CLUSTER $APP_NAMESPACE $VKS_API" + $NL + 'key "' + $KEY_NAME + '" {' + $NL + $TAB + 'algorithm hmac-sha256;' + $NL + $TAB + 'secret "' + $VALUE + '";' + $NL + '};')) {
    "FAILED: the DNS server's record is not for $VSPHERE_NAMESPACE, $VKS_CLUSTER, $APP_NAMESPACE, $VKS_API, or the key file is not step 4's; nothing was changed"; return
  }
  $B64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($VALUE))
  $global:LASTEXITCODE = $null
  $BACK = [string]::Join($NL, @('{"apiVersion":"v1","kind":"Secret","metadata":{"name":"' + $KEY_NAME + '","namespace":"' + $APP_NAMESPACE + '"},"type":"Opaque","data":{"secret":"' + $B64 + '"}}' | kubectl --kubeconfig $VKS_USER_KUBECONFIG -n $APP_NAMESPACE replace -f - -o 'jsonpath={.data.secret}'))
  if ($LASTEXITCODE -ne 0) { "FAILED: the Secret $KEY_NAME was not replaced, or it is not known (read the error above)"; return }
  if ($BACK -cne $B64) { "FAILED: the cluster stored another value than was sent: the Secret $KEY_NAME does NOT hold the key"; return }
  "ok: the Secret $KEY_NAME in $APP_NAMESPACE holds the key that the DNS server has now"
}
```

</details>

**Expect:** `ok: the Secret my-vks-cluster-my-app in my-app holds the key that the DNS server has now`. Run again: the same.

**If not:**
- `NotFound`: there is no such Secret: run the block above.
- `Forbidden`: as above.
- `field is immutable`: the Secret there is not this guide's (another type, or made immutable): ask the team to delete it, then run the block above.
- the other lines: as above.

A Challenge that failed with `dns: bad authentication` meanwhile stays until the app team releases it (no guide yet).

### Hand the key to a vSphere Namespace (Supervisor)

Run this once for a key of a vSphere Namespace on the Supervisor ([ARGOCD.md step 12](ARGOCD.md#12-use-a-certificate-from-your-acme-ca)),
after *Let your login read the key*; after [Change a key](#change-a-key), run *Let your login read the key* again, then this block with
`REPLACE` set to `yes`. You, the DNS administrator, run it: it needs your login on the DNS server, the one *Let your login read the key*
names, and **Can edit** on the vSphere Namespace. For Harbor's namespace (`svc-harbor-…`, [ACME-HARBOR.md](ACME-HARBOR.md) step 4), where
a **Can edit** user of another vSphere Namespace is refused and a vCenter administrator can work, run it together with a vCenter administrator, on one machine with your ssh login and their
Supervisor login. The namespace's user has no login on the DNS server. It stops if the Supervisor
kubeconfig is of another address than `VKS_API`. It then reads the key and its record from the DNS server over ssh, refuses anything that is
not exactly this namespace's record and one whole key, and creates the Secret `KEY_NAME` in the vSphere Namespace with the key under
`secret`. It reads the Secret back and compares it with what it sent, and prints neither. A Secret of that name that holds the same key is
kept; one that holds another value is replaced only with `REPLACE="yes"`. The key goes to kubectl on its input: it is in no file and no
command line. Set `DNS_SSH` to the login on the DNS server, `VSPHERE_NAMESPACE`, `KEY_NAME` and `VKS_API` as in step 4.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
DNS_SSH="alice@192.0.2.10"
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
VSPHERE_NAMESPACE="my-namespace"
KEY_NAME="supervisor-my-namespace"
VKS_API="192.0.2.50:443"
REPLACE="no"
BIND_DIR="/etc/bind"

(
  set +ax
  unset VKS_TEXT VKS_VALUE VKS_B64 VKS_BACK VKS_HAVE VKS_VERB
  if [ "$(printf '%s\n' "$KEY_NAME" "$VSPHERE_NAMESPACE" | LC_ALL=C grep -Exc '[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?')" != 2 ] || ! printf '%s\n' "$BIND_DIR" | LC_ALL=C grep -Ex '(/[A-Za-z0-9_.-]+)+' >/dev/null || [ "$(printf '%s\n' "$VKS_API" | LC_ALL=C grep -Exc '[a-z0-9.-]+:[0-9]{1,5}')" != 1 ]; then
    echo "FAILED: a name is empty or holds more than a-z, 0-9 and -, BIND_DIR is not a plain path, or VKS_API is not host:port; nothing was changed"
  elif [ "$KEY_NAME" != "supervisor-$VSPHERE_NAMESPACE" ] && ! printf '%s\n' "$KEY_NAME" | LC_ALL=C grep -Ex "supervisor-$VSPHERE_NAMESPACE-[2-9]" >/dev/null; then
    echo "FAILED: KEY_NAME is not supervisor-$VSPHERE_NAMESPACE; nothing was changed"
  elif [ "$REPLACE" != no ] && [ "$REPLACE" != yes ]; then
    echo "FAILED: REPLACE is yes or no; nothing was changed"
  elif ! command -v kubectl >/dev/null 2>&1; then
    echo "MISSING: kubectl (KUBECTL.md)"
  elif ! command -v ssh >/dev/null 2>&1; then
    echo "MISSING: ssh"
  elif [ ! -s "$SUPERVISOR_KUBECONFIG" ]; then
    echo "FAILED: $SUPERVISOR_KUBECONFIG is not there (SUPERVISOR-LOGIN.md); nothing was changed"
  elif ! API="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" config view --minify -o 'jsonpath={.clusters[0].cluster.server}' </dev/null)" || { [ "$API" != "https://$VKS_API" ] && [ "$API" != "https://${VKS_API%:443}" ]; }; then
    printf '%s\n' "$API"
    echo "FAILED: $SUPERVISOR_KUBECONFIG is not for https://$VKS_API (its address is above); nothing was changed"
  elif ! VKS_HAVE="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get secret "$KEY_NAME" --ignore-not-found -o name </dev/null)"; then
    echo "FAILED: the Secrets of $VSPHERE_NAMESPACE were not read (read the error above); nothing was changed"
  elif ! VKS_TEXT="$(ssh -n -T -o BatchMode=yes -o ConnectTimeout=20 -- "$DNS_SSH" "sudo -n /usr/bin/cat $BIND_DIR/acme/owners/$KEY_NAME.owner $BIND_DIR/acme/keys/$KEY_NAME.conf")"; then
    echo "FAILED: the key was not read from the DNS server, or not to its end (read the error above); nothing was changed"
  elif VKS_VALUE="${VKS_TEXT##*secret }"; VKS_VALUE="${VKS_VALUE#?}"; VKS_VALUE="${VKS_VALUE%?????}"; [ "${#VKS_VALUE}" != 44 ] || ! printf '%s\n' "$VKS_VALUE" | LC_ALL=C grep -Ex '[A-Za-z0-9+/]{43}=' >/dev/null; then
    echo "FAILED: the DNS server did not send a whole key (44 characters); nothing was changed"
  elif [ "$VKS_TEXT" != "$(printf '%s %s supervisor %s %s\nkey "%s" {\n\talgorithm hmac-sha256;\n\tsecret "%s";\n};' "$KEY_NAME" "$VSPHERE_NAMESPACE" "$VSPHERE_NAMESPACE" "$VKS_API" "$KEY_NAME" "$VKS_VALUE")" ]; then
    echo "FAILED: the DNS server's record is not for $VSPHERE_NAMESPACE on the Supervisor at $VKS_API, or the key file is not step 4's; nothing was changed"
  elif VKS_B64="$(printf '%s' "$VKS_VALUE" | base64 | tr -d '\n')"; [ "${#VKS_B64}" != 60 ]; then
    echo "FAILED: base64 did not work on this machine; nothing was changed"
  elif [ -n "$VKS_HAVE" ] && ! VKS_BACK="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get secret "$KEY_NAME" -o 'jsonpath={.data.secret}' </dev/null)"; then
    echo "FAILED: the Secret $KEY_NAME is there and was not read (read the error above); nothing was changed"
  elif [ -n "$VKS_HAVE" ] && [ "$VKS_BACK" = "$VKS_B64" ]; then
    echo "kept: the Secret $KEY_NAME in $VSPHERE_NAMESPACE holds the key already"
  elif [ -n "$VKS_HAVE" ] && [ "$REPLACE" != yes ]; then
    echo "FAILED: the Secret $KEY_NAME in $VSPHERE_NAMESPACE is there and holds another value; nothing was changed"
  elif VKS_VERB=create; [ -z "$VKS_HAVE" ] || VKS_VERB=replace; ! printf '{"apiVersion":"v1","kind":"Secret","metadata":{"name":"%s","namespace":"%s"},"type":"Opaque","data":{"secret":"%s"}}\n' "$KEY_NAME" "$VSPHERE_NAMESPACE" "$VKS_B64" \
      | kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" "$VKS_VERB" -f - -o name; then
    echo "FAILED: the Secret $KEY_NAME was not written (read the error above)"
  elif ! VKS_BACK="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get secret "$KEY_NAME" -o 'jsonpath={.data.secret}' </dev/null)"; then
    echo "FAILED: the Secret $KEY_NAME was written and not read back (read the error above): run this block again"
  elif [ "${#VKS_BACK}" != 60 ] || [ "$VKS_BACK" != "$VKS_B64" ]; then
    echo "FAILED: the Secret $KEY_NAME does NOT hold the key that was sent"
  else
    echo "ok: the Secret $KEY_NAME in $VSPHERE_NAMESPACE holds the key (44 characters)"
  fi
)
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$DNS_SSH = "alice@192.0.2.10"
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$VSPHERE_NAMESPACE = "my-namespace"
$KEY_NAME = "supervisor-my-namespace"
$VKS_API = "192.0.2.50:443"
$REPLACE = "no"
$BIND_DIR = "/etc/bind"

& {
  $NAME = '^[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?\z'
  $NL = [string][char]10; $TAB = [string][char]9
  $OutputEncoding = [Text.Encoding]::ASCII
  $SV = @('--kubeconfig', $SUPERVISOR_KUBECONFIG, '-n', $VSPHERE_NAMESPACE)
  if ($KEY_NAME -cnotmatch $NAME -or $VSPHERE_NAMESPACE -cnotmatch $NAME -or $BIND_DIR -cnotmatch '^(/[A-Za-z0-9_.-]+)+\z' -or $VKS_API -cnotmatch '^[a-z0-9.-]+:[0-9]{1,5}\z') {
    "FAILED: a name is empty or holds more than a-z, 0-9 and -, BIND_DIR is not a plain path, or VKS_API is not host:port; nothing was changed"; return
  }
  if ($KEY_NAME -cnotmatch "^supervisor-$VSPHERE_NAMESPACE(-[2-9])?\z") { "FAILED: KEY_NAME is not supervisor-${VSPHERE_NAMESPACE}; nothing was changed"; return }
  if ($REPLACE -cne 'no' -and $REPLACE -cne 'yes') { "FAILED: REPLACE is yes or no; nothing was changed"; return }
  if (-not (Get-Command kubectl -ErrorAction SilentlyContinue)) { "MISSING: kubectl (KUBECTL.md)"; return }
  if (-not (Get-Command ssh -ErrorAction SilentlyContinue)) { "MISSING: ssh"; return }
  if (-not (Test-Path -LiteralPath $SUPERVISOR_KUBECONFIG -PathType Leaf)) { "FAILED: $SUPERVISOR_KUBECONFIG is not there (SUPERVISOR-LOGIN.md); nothing was changed"; return }
  $global:LASTEXITCODE = $null; $API = [string]($null | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG config view --minify -o 'jsonpath={.clusters[0].cluster.server}')
  if ($LASTEXITCODE -ne 0 -or ($API -cne "https://$VKS_API" -and $API -cne ('https://' + ($VKS_API -creplace ':443\z', '')))) { $API; "FAILED: $SUPERVISOR_KUBECONFIG is not for https://$VKS_API (its address is above); nothing was changed"; return }
  $global:LASTEXITCODE = $null; $HAVE = [string]($null | kubectl @SV get secret $KEY_NAME --ignore-not-found -o name)
  if ($LASTEXITCODE -ne 0) { "FAILED: the Secrets of $VSPHERE_NAMESPACE were not read (read the error above); nothing was changed"; return }
  $global:LASTEXITCODE = $null
  $TEXT = [string]::Join($NL, @(ssh -n -T -o BatchMode=yes -o ConnectTimeout=20 '--' $DNS_SSH "sudo -n /usr/bin/cat $BIND_DIR/acme/owners/$KEY_NAME.owner $BIND_DIR/acme/keys/$KEY_NAME.conf"))
  if ($LASTEXITCODE -ne 0) { "FAILED: the key was not read from the DNS server, or not to its end (read the error above); nothing was changed"; return }
  if (-not [regex]::IsMatch($TEXT, 'secret "[A-Za-z0-9+/]{43}=";\n\};\z')) { "FAILED: the DNS server did not send a whole key (44 characters); nothing was changed"; return }
  $VALUE = $TEXT.Substring($TEXT.Length - 49, 44)
  if ($TEXT -cne ("$KEY_NAME $VSPHERE_NAMESPACE supervisor $VSPHERE_NAMESPACE $VKS_API" + $NL + 'key "' + $KEY_NAME + '" {' + $NL + $TAB + 'algorithm hmac-sha256;' + $NL + $TAB + 'secret "' + $VALUE + '";' + $NL + '};')) {
    "FAILED: the DNS server's record is not for $VSPHERE_NAMESPACE on the Supervisor at $VKS_API, or the key file is not step 4's; nothing was changed"; return
  }
  $B64 = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($VALUE))
  $VERB = 'create'
  if ($HAVE) {
    $global:LASTEXITCODE = $null; $BACK = [string]($null | kubectl @SV get secret $KEY_NAME -o 'jsonpath={.data.secret}')
    if ($LASTEXITCODE -ne 0) { "FAILED: the Secret $KEY_NAME is there and was not read (read the error above); nothing was changed"; return }
    if ($BACK -ceq $B64) { "kept: the Secret $KEY_NAME in $VSPHERE_NAMESPACE holds the key already"; return }
    if ($REPLACE -cne 'yes') { "FAILED: the Secret $KEY_NAME in $VSPHERE_NAMESPACE is there and holds another value; nothing was changed"; return }
    $VERB = 'replace'
  }
  $global:LASTEXITCODE = $null
  '{"apiVersion":"v1","kind":"Secret","metadata":{"name":"' + $KEY_NAME + '","namespace":"' + $VSPHERE_NAMESPACE + '"},"type":"Opaque","data":{"secret":"' + $B64 + '"}}' | kubectl @SV $VERB -f - -o name
  if ($LASTEXITCODE -ne 0) { "FAILED: the Secret $KEY_NAME was not written (read the error above)"; return }
  $global:LASTEXITCODE = $null; $BACK = [string]($null | kubectl @SV get secret $KEY_NAME -o 'jsonpath={.data.secret}')
  if ($LASTEXITCODE -ne 0) { "FAILED: the Secret $KEY_NAME was written and not read back (read the error above): run this block again"; return }
  if ($BACK.Length -ne 60 -or $BACK -cne $B64) { "FAILED: the Secret $KEY_NAME does NOT hold the key that was sent"; return }
  "ok: the Secret $KEY_NAME in $VSPHERE_NAMESPACE holds the key (44 characters)"
}
```

</details>

**Expect:** `secret/supervisor-my-namespace`, then `ok: the Secret supervisor-my-namespace in my-namespace holds the key (44 characters)`. Run
again: `kept: the Secret … holds the key already`. With `REPLACE="yes"` after *Change a key*: `secret/supervisor-my-namespace`, then the
same `ok:` line. Then tell the namespace's user the DNS server's address, the key's name, which is also the Secret's, and the granted name.

**If not:**
- `FAILED: … is not for https://…`: the Supervisor kubeconfig names another address than step 4 recorded. Set `VKS_API` to what the
  namespace's user sent for step 4; change nothing in the record to get past this. Or, when your own Supervisor login uses another
  address of the same Supervisor, log in again ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md)) at the address the namespace's user uses.
- `FAILED: KEY_NAME is not …`: the key's name is `supervisor-` and the vSphere Namespace's name (with `-2` to `-9` if step 4 said so).
- `FAILED: … is there and holds another value`: after *Change a key*, set `REPLACE="yes"` and run the block again. Otherwise ask the
  namespace's user what that Secret is first.
- `FAILED: the DNS server's record is not for …`: step 4 was run with other values: for a vSphere Namespace, `VKS_CLUSTER` is `supervisor`,
  and `VSPHERE_NAMESPACE` and `APP_NAMESPACE` are both the vSphere Namespace.
- `Permission denied (publickey…)`, `Host key verification failed`, `Bad SSH2 cipher spec`, `sudo: …`, `No such file or directory` or `FAILED: the DNS
  server did not send a whole key`: as in [Hand the key over the first time](#hand-the-key-over-the-first-time-dns-administrator).
- `FAILED: … written and not read back`: run the block again; it then says `kept:`.
- `FAILED: … does NOT hold the key that was sent`: something on the Supervisor changes Secrets as they are made; ask the vSphere administrator.
- `Forbidden`: your SSO user has no **Can edit** on the vSphere Namespace; for Harbor's namespace, use a vCenter administrator's login.
  `Unauthorized`: [Renew the Supervisor
  login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login), then run the block again.
- `field is immutable`: the Secret there is not this guide's (another type, or made immutable): ask the namespace's user to delete it, then
  run the block again.

### Take the reading away again (root on the DNS server)

Run this right after each hand-over, so that `DNS_USER` can no longer read the key without a password, and again after *Revoke a key*. It
deletes the line that *Let your login read the key* wrote for `sudo`; the record of step 4 stays as long as the key is there, and
after *Revoke a key* this block deletes it too. Before the next hand-over run *Let your login read the key* again. Set `KEY_NAME`.

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
KEY_NAME="my-vks-cluster-my-app"
BIND_DIR="/etc/bind"

F="$BIND_DIR/acme/keys/$KEY_NAME.conf"
W="$BIND_DIR/acme/owners/$KEY_NAME.owner"
S="/etc/sudoers.d/acme-key-$KEY_NAME"
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! printf '%s\n' "$KEY_NAME" | LC_ALL=C grep -Ex '[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?' >/dev/null; then
  echo "FAILED: KEY_NAME may hold a-z, 0-9 and - only; nothing was changed"
elif ! rm -f "${S:?}" || ! find /etc/sudoers.d -type f -name "acme-key-$KEY_NAME.*" -exec rm -f {} +; then
  echo "FAILED: $S was not deleted: THE KEY MAY STILL BE READ WITHOUT A PASSWORD"
elif ! IN="$(sed -n '/^include /p' "$BIND_DIR/acme/keys.conf")"; then
  echo "FAILED: no line for sudo is left; keys.conf was not read, so the record of $KEY_NAME is not touched"
elif [ -e "$F" ] || printf '%s\n' "$IN" | grep -F "include \"$F\";" >/dev/null; then
  echo "ok: no line for sudo is left; the key $KEY_NAME is there, so its record is not touched"
elif ! rm -f "${W:?}"; then
  echo "FAILED: no line for sudo is left; $W was not deleted"
else
  echo "ok: no line for sudo and no record of $KEY_NAME are left"
fi
```

</details>

**Expect:** `ok: no line for sudo is left; the key … is there, so its record is not touched`, or after *Revoke a key*
`ok: no line for sudo and no record of … are left`. Run again: the same.

**If not:** `FAILED: … was not deleted` or `… was not read`: read the error above it, then run the block again.

## 7. Check the zone and the keys

Run this after every change and before you blame a cluster. It asks `named` for the zone, for what it must refuse, and whether it accepts
each key with the file on this disk, and it compares each line of the key and grant files with what this guide writes. It changes nothing
and prints no key. You then know which of them fails. Use this block, not `dig -k`, to prove a key.

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
ZONE="k8s.example.com"
DNS_IP="192.0.2.10"
BIND_DIR="/etc/bind"
BIND_GROUP="bind"

C="$BIND_DIR/named.conf"
vks_grants() {
  awk -v z="$ZONE" -v d="$BIND_DIR/acme/keys/" -v k="$BIND_DIR/acme/keys.conf" '
    BEGIN {
      while ((r = (getline x < k)) > 0) {
        n = substr(x, 10 + length(d)); sub(/\.conf";$/, "", n); i++
        if (x == "include \"" d n ".conf\";" && n ~ /^[a-z0-9-]+$/ && (n in have) == 0) have[n] = 1
        else if (x != "// one include line for each DNS key") print "keys.conf line " i
      }
      if (r < 0) print "keys.conf is not readable"
    }
    {
      split($0, q, "\""); h = $4; sub(/^_acme-challenge\./, "", h); h = substr(h, 1, length(h) - length(z) - 2)
      if (NR == 1 && $0 == "update-policy {") next
      if (deny == 0 && $0 == "  grant \"" q[2] "\" name _acme-challenge." h "." z ". TXT;" && h ~ /^[a-z0-9-]+$/ && h != "ca" && h != "ns" && (q[2] in have) && (h in seen) == 0) { seen[h] = 1; next }
      if (deny == 0 && $0 == "  deny \"no-key\" zonesub ANY;") { deny = 1; next }
      if (deny == 1 && fin == 0 && $0 == "};") { fin = 1; next }
      print "grants.conf line " NR ": " $0
    }
    END { if (fin == 0) print "grants.conf has no end" }' "$BIND_DIR/acme/grants.conf"
}
vks_mode() { [ "$(command stat -c '%U:%G %a' "$1")" = "root:$BIND_GROUP 640" ]; }
vks_word() {
  if [ "$1" = 0 ] && [ -z "$2" ]; then echo accepted; return; fi
  case "$2" in
    *"NOTAUTH(BADSIG)"*) echo "BADSIG: named runs another secret than this file" ;;
    *"NOTAUTH(BADKEY)"*) echo "BADKEY: named does not know the key" ;;
    *"NOTAUTH(BADTIME)"*) echo "BADTIME: the clock" ;;
    *"update failed: REFUSED"*) echo REFUSED ;;
    *) echo "no answer that this check knows" ;;
  esac
}
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
else
  A="$(dig +time=5 +tries=1 "@$DNS_IP" "$ZONE" SOA)"
  if printf '%s\n' "$A" | grep -E '^;; flags:[^;]* aa' >/dev/null && printf '%s\n' "$A" | grep -F 'status: NOERROR' >/dev/null; then
    echo "ok: the zone is served"
    A="$(dig +time=5 +tries=1 "@$DNS_IP" "$ZONE" AXFR)"
    if printf '%s\n' "$A" | grep -F '; Transfer failed.' >/dev/null; then echo "ok: a zone transfer to this server is refused"; else echo "FAILED: a zone transfer was not refused"; fi
    A="$(dig +time=5 +tries=1 "@$DNS_IP" example.com A)"
    if printf '%s\n' "$A" | grep -F 'status: REFUSED' >/dev/null; then echo "ok: other zones are refused"; else echo "FAILED: $DNS_IP answers for other zones"; fi
    A="$(printf 'server %s 53\nzone %s.\nprereq yxdomain %s.\nsend\n' "$DNS_IP" "$ZONE" "$ZONE" | nsupdate 2>&1)"; RC=$?
    A="$(vks_word "$RC" "$A")"
    if [ "$A" = REFUSED ]; then echo "ok: a change without a key is refused"; else echo "FAILED: a change without a key: $A"; fi
  else
    echo "FAILED: the zone is not served, so a transfer, other zones and a change without a key were not asked"
  fi
  if grep -Fx "zone \"$ZONE\" {" "$C" >/dev/null && [ "$(grep -c '^zone ' "$C")" = 1 ] && grep -Fx '  allow-transfer { none; };' "$C" >/dev/null && [ "$(grep -c allow-transfer "$C")" = 1 ] \
      && grep -Fx '  allow-update { none; };' "$C" >/dev/null && [ "$(grep -c allow-update "$C")" = 1 ] && grep -Fx "  include \"$BIND_DIR/acme/grants.conf\";" "$C" >/dev/null && [ "$(grep -c include "$C")" = 3 ] && [ "$(grep -c update-policy "$C")" = 0 ]; then
    echo "ok: named.conf has the zone, no transfer, and changes by grants.conf only"
  else
    echo "FAILED: $C is not step 2's: read its zone, allow-transfer, allow-update, include and update-policy lines"
  fi
  if BAD="$(vks_grants)" && [ -z "$BAD" ]; then echo "ok: the key and grant lines are this guide's"; else printf '%s\n' "$BAD"; echo "FAILED: the lines above are not this guide's, or a file was not read"; fi
  for F in "$C" "$BIND_DIR/acme/keys.conf" "$BIND_DIR/acme/grants.conf"; do
    if vks_mode "$F"; then echo "ok: ${F##*/} is root:$BIND_GROUP 640"; else echo "FAILED: $F is not root:$BIND_GROUP 640"; fi
  done
  if ! K="$(sed -n 's/^include "\(.*\)";$/\1/p' "$BIND_DIR/acme/keys.conf")"; then echo "FAILED: could not read $BIND_DIR/acme/keys.conf"; fi
  if ! DISK="$(find "$BIND_DIR/acme/keys" -type f)"; then echo "FAILED: could not list $BIND_DIR/acme/keys"; fi
  STRAY="$(printf '%s\n' "$DISK" | sed -n '/./p' | while IFS= read -r F; do
    if ! printf '%s\n' "$K" | grep -Fx "$F" >/dev/null; then echo "FAILED: $F is on disk but not included: run Revoke a key (a .new file: Change a key)"; fi
  done)"
  if [ -z "$STRAY" ]; then echo "ok: no key file beside the included ones"; else printf '%s\n' "$STRAY"; fi
  if ! OPEN="$(find "$BIND_DIR/acme" -type f \( -name 'take-*.txt' -o -name 'revoke-*.txt' \))"; then echo "FAILED: could not list $BIND_DIR/acme"; fi
  if [ -z "$OPEN" ]; then echo "ok: no interrupted Take a name from a key or Revoke a key"; fi
  printf '%s\n' "$OPEN" | sed -n '/./p' | while IFS= read -r F; do echo "FAILED: $F: an interrupted Take a name from a key or Revoke a key: run it again"; done
  if [ -z "$K" ]; then echo "no key yet (step 4)"; else
    printf '%s\n' "$K" | while IFS= read -r F; do
      if vks_mode "$F"; then echo "ok: ${F##*/} is root:$BIND_GROUP 640"; else echo "FAILED: $F is not root:$BIND_GROUP 640"; fi
      if ! awk 'NR==1&&/^key "[a-z0-9-]+" \{$/{a=1} NR==2&&/^[ \t]+algorithm hmac-sha256;$/{b=1} NR==3&&/^[ \t]+secret "[A-Za-z0-9+\/]+=";$/{c=1} NR==4&&/^};$/{d=1} END{exit (a&&b&&c&&d&&NR==4)?0:1}' "$F"; then echo "FAILED: $F is not a key file of step 4"; continue; fi
      A="$(printf 'server %s 53\nzone %s.\nprereq yxdomain %s.\nsend\n' "$DNS_IP" "$ZONE" "$ZONE" | nsupdate -k "$F" 2>&1)"; RC=$?
      A="$(vks_word "$RC" "$A")"
      if [ "$A" = accepted ]; then echo "ok: ${F##*/} is accepted"; else echo "FAILED: ${F##*/}: $A"; fi
    done
  fi
fi
```

</details>

**Expect:** 11 `ok:` lines and two more for each key (its owner and mode, and that `named` accepts it); no `FAILED:` line. `no key yet` is right only before step 4.

**If not:**
- `REFUSED` for a key: the zone may be frozen (a thaw that did not run): `rndc thaw k8s.example.com`, then this again. Before the first key
  exists this block asks for no signed change, so it says `ok` for a frozen zone too.
- `FAILED: a zone transfer was not refused`: `named.conf` is not step 2's. A bind 9.18 with no `allow-transfer` line gives everybody the zone.
- `FAILED: … named.conf is not step 2's`: put the lines it names back. The transfer is asked from this server only, so the line itself is
  checked too.
- `FAILED: … are not this guide's`: a grant of another form can let a key write any name of the zone. Take the lines out by hand.
- `FAILED: … is on disk but not included`: a *Revoke a key* was interrupted. Run it again: until it says `ok`, the key may still work.
- `FAILED: … an interrupted Take … or Revoke …`: the file names the key and the name (`take-KEY.NAME.txt`, `revoke-KEY.txt`): until that block ends
  with `ok` or `kept`, the key may still work or its TXT records may still be served.
- `BADSIG` or `BADKEY`: a file was changed and not loaded: run `named-checkconf`, and only if it prints nothing `rndc reconfig`, then this again.
- `FAILED: … is not root:bind 640`: `chown root:bind` and `chmod 640` the file, then run this again. Do not restart `named` before.
- `BADTIME`: the clocks of `nsupdate` and `named` differ by more than 5 minutes.

## 8. Change a key, take a name from it, or revoke it

Never delete a key file by hand: while `named.conf` still includes it, `rndc reconfig` fails, the deleted key goes on working, and `named`
does not start at its next start. A change or a revoke ends new proofs by the old key. It does not end orders already answered (up to 24
hours). A certificate already taken, also one that starts later, is accepted until the OLD intermediate's own end date, even after it is
replaced. A TXT record the old key wrote stays until somebody deletes it.

After a leak: first *Change a key*; then *Revoke a key*, if the namespace must not get certificates any more; then tell the CA administrator,
who finds what was issued for the key's names ([ACME-CA.md step 10](ACME-CA.md#10-revoke-and-a-leaked-key)).

### Change a key

Run this when a key may have been copied, or someone who could read it has left. It replaces the secret under the same name: the old one
is refused as soon as `named` has loaded the new one, and records in the zone stay. The namespace's certificates cannot renew until the
new key is in its Secret, so: wait until the namespace has no open Challenge, run this, at once
[Put a changed key in the Secret](#put-a-changed-key-in-the-secret-dns-administrator) (step 6; for a vSphere Namespace on the Supervisor,
[Let your login read the key](#let-your-login-read-the-key-root-on-the-dns-server) again, then
[Hand the key to a vSphere Namespace (Supervisor)](#hand-the-key-to-a-vsphere-namespace-supervisor) with `REPLACE="yes"`), then
[Take the reading away again](#take-the-reading-away-again-root-on-the-dns-server), then have the app team check its Issuer.
No order is without a gap. Set `KEY_NAME`.

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
ZONE="k8s.example.com"
DNS_IP="192.0.2.10"
KEY_NAME="my-vks-cluster-my-app"
BIND_DIR="/etc/bind"
BIND_GROUP="bind"

F="$BIND_DIR/acme/keys/$KEY_NAME.conf"
vks_mode() { [ "$(command stat -c '%U:%G %a' "$1")" = "root:$BIND_GROUP 640" ]; }
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! grep -Fx "zone \"$ZONE\" {" "$BIND_DIR/named.conf" >/dev/null; then
  echo "FAILED: $BIND_DIR/named.conf does not serve $ZONE (step 2); nothing was changed"
elif ! grep -F "include \"$F\";" "$BIND_DIR/acme/keys.conf" >/dev/null; then
  echo "FAILED: there is no key $KEY_NAME; nothing was changed"
elif [ -n "$(printf 'server %s 53\nzone %s.\nprereq yxdomain %s.\nsend\n' "$DNS_IP" "$ZONE" "$ZONE" | nsupdate -k "$F" 2>&1 || echo refused)" ]; then
  echo "FAILED: named does not accept the key file that is there: run step 7; nothing was changed"
elif ! named-checkconf "$BIND_DIR/named.conf"; then
  echo "FAILED: named.conf is broken (read the error above): named would not load the new key; nothing was changed"
elif ! (umask 077 && tsig-keygen -a hmac-sha256 "$KEY_NAME" > "$F.new" && grep -E '^[[:space:]]secret "[A-Za-z0-9+/]{43}=";$' "$F.new" >/dev/null) || ! chgrp "$BIND_GROUP" "$F.new" || ! chmod 640 "$F.new" || ! vks_mode "$F.new"; then
  rm -f "${F:?}.new"
  echo "FAILED: the new key was not made; nothing was changed"
elif ! printf 'server %s 53\nzone %s.\nprereq yxdomain %s.\nsend\n' "$DNS_IP" "$ZONE" "$ZONE" | nsupdate -k "$F.new" 2>&1 | grep -F "NOTAUTH(BADSIG)" >/dev/null; then
  rm -f "${F:?}.new"
  echo "FAILED: named did not refuse a secret it does not know, so this check proves nothing; nothing was changed"
elif ! mv -f "$F.new" "$F"; then
  rm -f "${F:?}.new"
  echo "FAILED: the key file was not replaced: THE OLD KEY STILL WORKS"
elif ! vks_mode "$F"; then
  echo "FAILED: THE OLD KEY MAY STILL WORK: $F is not root:$BIND_GROUP 640, so named may not read it: do not restart named; run step 7"
elif ! rndc reconfig </dev/null; then
  echo "FAILED: named did not load the new key: THE OLD KEY MAY STILL WORK: run named-checkconf, and only if it prints nothing systemctl restart named, then step 7"
elif [ -z "$(printf 'server %s 53\nzone %s.\nprereq yxdomain %s.\nsend\n' "$DNS_IP" "$ZONE" "$ZONE" | nsupdate -k "$F" 2>&1 || echo refused)" ]; then
  echo "ok: the key $KEY_NAME has a new secret, and the old one is refused: hand it over (step 6)"
else
  echo "FAILED: named does not accept the new key: run step 7"
fi
```

</details>

**Expect:** `ok: the key … has a new secret, and the old one is refused: hand it over (step 6)`.

**If not:**
- `FAILED: … THE OLD KEY MAY STILL WORK`: the new secret is already in the file. Run `named-checkconf`. Only if it prints nothing, run
  `systemctl restart named`, then step 7: with a broken configuration `named` would stop and not start again.
- `FAILED: named does not accept the key file that is there`: after an interrupted run step 7 says `BADSIG`: do what it says there.

Until the new key is in the Secret, a request of that namespace fails with `dns: bad authentication` and its Challenge stays until the app
team releases it (no guide yet).

### Take a name from a key

Run this when a key must not prove one of its names any more, also before you grant the name to another key. First delete the name's
Certificate and wait until none of its Challenges is left. This deletes the name's TXT records, takes the grant out of bind's configuration,
proves that `named` refuses the name to the key, and that no TXT record of it is served. The key and its other names stay. Run again, it
only proves it. Set `KEY_NAME` and `APP_HOST`.

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
ZONE="k8s.example.com"
DNS_IP="192.0.2.10"
KEY_NAME="my-vks-cluster-my-app"
APP_HOST="my-app.k8s.example.com"
BIND_DIR="/etc/bind"
BIND_GROUP="bind"

W="$BIND_DIR/acme/grants.conf"
F="$BIND_DIR/acme/keys/$KEY_NAME.conf"
GRANT="  grant \"$KEY_NAME\" name _acme-challenge.$APP_HOST. TXT;"
OPEN="$BIND_DIR/acme/take-$KEY_NAME.${APP_HOST%%.*}.txt"
DONE=no
vks_grants() {
  awk -v z="$ZONE" -v d="$BIND_DIR/acme/keys/" -v k="$BIND_DIR/acme/keys.conf" '
    BEGIN {
      while ((r = (getline x < k)) > 0) {
        n = substr(x, 10 + length(d)); sub(/\.conf";$/, "", n); i++
        if (x == "include \"" d n ".conf\";" && n ~ /^[a-z0-9-]+$/ && (n in have) == 0) have[n] = 1
        else if (x != "// one include line for each DNS key") print "keys.conf line " i
      }
      if (r < 0) print "keys.conf is not readable"
    }
    {
      split($0, q, "\""); h = $4; sub(/^_acme-challenge\./, "", h); h = substr(h, 1, length(h) - length(z) - 2)
      if (NR == 1 && $0 == "update-policy {") next
      if (deny == 0 && $0 == "  grant \"" q[2] "\" name _acme-challenge." h "." z ". TXT;" && h ~ /^[a-z0-9-]+$/ && h != "ca" && h != "ns" && (q[2] in have) && (h in seen) == 0) { seen[h] = 1; next }
      if (deny == 0 && $0 == "  deny \"no-key\" zonesub ANY;") { deny = 1; next }
      if (deny == 1 && fin == 0 && $0 == "};") { fin = 1; next }
      print "grants.conf line " NR ": " $0
    }
    END { if (fin == 0) print "grants.conf has no end" }' "$BIND_DIR/acme/grants.conf"
}
vks_may() {
  printf 'server %s 53\nzone %s.\nupdate delete _acme-challenge.%s. TXT "vks-check"\nsend\n' "$DNS_IP" "$ZONE" "$APP_HOST" | nsupdate -k "$F" 2>&1 || echo refused
}
vks_mode() { [ "$(command stat -c '%U:%G %a' "$1")" = "root:$BIND_GROUP 640" ]; }
vks_put() { chgrp "$BIND_GROUP" "$1.new" && chmod 640 "$1.new" && vks_mode "$1.new" && mv -f "$1.new" "$1"; }
vks_back() { command cp "$1.old" "$1.new" && vks_put "$1" && vks_mode "$1"; }
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! grep -Fx "zone \"$ZONE\" {" "$BIND_DIR/named.conf" >/dev/null; then
  echo "FAILED: $BIND_DIR/named.conf does not serve $ZONE (step 2); nothing was changed"
elif ! printf '%s\n' "${APP_HOST%".$ZONE"}" | LC_ALL=C grep -Ex '[a-z0-9]([a-z0-9-]{0,61}[a-z0-9])?' >/dev/null || [ "$APP_HOST" != "${APP_HOST%%.*}.$ZONE" ]; then
  echo "FAILED: APP_HOST needs exactly one label under $ZONE; nothing was changed"
elif ! grep -F "include \"$F\";" "$BIND_DIR/acme/keys.conf" >/dev/null; then
  echo "FAILED: there is no key $KEY_NAME; nothing was changed"
elif ! BAD="$(vks_grants)" || [ -n "$BAD" ]; then
  printf '%s\n' "$BAD"
  echo "FAILED: the lines above are not this guide's, or a file was not read; nothing was changed"
elif ! ALL="$(sed -n '/^  grant /p' "$W")"; then
  echo "FAILED: $W was not read; nothing was changed"
elif ! printf '%s\n' "$ALL" | grep -Fx "$GRANT" >/dev/null; then
  if rndc reconfig </dev/null; then
    DONE=kept
  else
    echo "FAILED: named did not load the configuration: THE KEY MAY STILL PROVE $APP_HOST: run named-checkconf, correct what it names, and run this again"
  fi
elif ! printf 'server %s 53\nzone %s.\nupdate delete _acme-challenge.%s. TXT\nsend\n' "$DNS_IP" "$ZONE" "$APP_HOST" | nsupdate -k "$F" >/dev/null 2>&1; then
  echo "FAILED: the TXT records of $APP_HOST were not deleted: run step 7; the grant is still there"
elif ! (umask 027 && { echo "update-policy {"; printf '%s\n' "$ALL" | grep -Fxv "$GRANT" | sed -n '/^  grant /p'; printf '%s\n' "  deny \"no-key\" zonesub ANY;" "};"; } > "$W.new" && chgrp "$BIND_GROUP" "$W.new" \
    && sed "s#/acme/grants.conf\"#/acme/grants.conf.new\"#" "$BIND_DIR/named.conf" > "$BIND_DIR/named.conf.check" && named-checkconf "$BIND_DIR/named.conf.check" && command cp "$W" "$W.old"); then
  rm -f "${W:?}.new"
  echo "FAILED: the configuration without the grant was not written; the grant is still there"
elif ! echo "update delete _acme-challenge.$APP_HOST. TXT" > "$OPEN"; then
  rm -f "${W:?}.new"
  echo "FAILED: $OPEN was not written; the grant is still there"
elif ! vks_put "$W"; then
  rm -f "${W:?}.new" "${OPEN:?}"
  echo "FAILED: $W was not replaced; the grant is still there"
elif ! vks_mode "$W"; then
  echo "FAILED: THE KEY MAY STILL PROVE $APP_HOST: $W is not root:$BIND_GROUP 640, so named may not read it: do not restart named; run step 7"
elif rndc reconfig </dev/null; then
  DONE=yes
elif vks_back "$W" && rm -f "${OPEN:?}"; then
  echo "FAILED: named did not load the change: THE KEY MAY STILL PROVE $APP_HOST; the grant was put back: run named-checkconf"
else
  echo "FAILED: named did not load the change: THE KEY MAY STILL PROVE $APP_HOST: run named-checkconf, then this again"
fi
rm -f "${BIND_DIR:?}/named.conf.check"
if [ "$DONE" != no ]; then
  if ! vks_may | grep -F "update failed: REFUSED" >/dev/null; then
    echo "FAILED: named did not refuse $APP_HOST to $KEY_NAME: THE KEY MAY STILL PROVE IT: run step 7"
  elif [ "$DONE" = kept ] && grep -F " name _acme-challenge.$APP_HOST. " "$W"; then
    rm -f "${OPEN:?}"
    echo "kept: $APP_HOST is granted to the key above, and named refuses it to $KEY_NAME"
  elif ! dig +time=5 +tries=1 "@$DNS_IP" "_acme-challenge.$APP_HOST" TXT | grep -E '^;; flags:[^;]* aa[^;]*;.* ANSWER: 0,' >/dev/null; then
    echo "FAILED: named refuses $APP_HOST to $KEY_NAME, but a TXT record of it is still served, or named did not answer"
  elif ! rm -f "${OPEN:?}"; then
    echo "FAILED: $OPEN was not deleted"
  elif [ "$DONE" = kept ]; then
    echo "kept: $APP_HOST is not granted to $KEY_NAME, named refuses it, and no TXT record of it is served"
  else
    echo "ok: $KEY_NAME may not prove $APP_HOST any more, and no TXT record of it is served"
  fi
fi
```

</details>

**Expect:** `ok: my-vks-cluster-my-app may not prove my-app.k8s.example.com any more, and no TXT record of it is served`. Run again: `kept: …`.

**If not:**
- `FAILED: … a TXT record of it is still served`: the key wrote it again while this ran. Run [Change a key](#change-a-key), so that a copied key
  can write nothing, grant the name again (step 5), and run this block again: it deletes the record.
- `FAILED: … THE KEY MAY STILL PROVE …`: correct what `named-checkconf` names, then run the block again.

### Revoke a key

Run this when a namespace goes away or must not get certificates any more, and, after a leak, only after *Change a key*, so that the copied
key can write nothing while this runs. First delete the namespace's Certificates, and wait until none of its Challenges is left: a Challenge
whose clean-up the DNS server refuses holds its name in the whole cluster. This deletes the TXT records of the key's names, takes the
grants and the key out of bind's configuration, proves that `named` no longer knows the key and serves no TXT record of its names, and only
then deletes its file. Run again after an interruption, it goes on. Set `KEY_NAME`.

<details>
<summary><b>Root shell on the DNS server (bash or zsh)</b></summary>

```sh
ZONE="k8s.example.com"
DNS_IP="192.0.2.10"
KEY_NAME="my-vks-cluster-my-app"
BIND_DIR="/etc/bind"
BIND_GROUP="bind"

D="$BIND_DIR/acme"
F="$D/keys/$KEY_NAME.conf"
NAMES="$D/revoke-$KEY_NAME.txt"
OK=no
RESUMED=no
vks_grants() {
  awk -v z="$ZONE" -v d="$BIND_DIR/acme/keys/" -v k="$BIND_DIR/acme/keys.conf" '
    BEGIN {
      while ((r = (getline x < k)) > 0) {
        n = substr(x, 10 + length(d)); sub(/\.conf";$/, "", n); i++
        if (x == "include \"" d n ".conf\";" && n ~ /^[a-z0-9-]+$/ && (n in have) == 0) have[n] = 1
        else if (x != "// one include line for each DNS key") print "keys.conf line " i
      }
      if (r < 0) print "keys.conf is not readable"
    }
    {
      split($0, q, "\""); h = $4; sub(/^_acme-challenge\./, "", h); h = substr(h, 1, length(h) - length(z) - 2)
      if (NR == 1 && $0 == "update-policy {") next
      if (deny == 0 && $0 == "  grant \"" q[2] "\" name _acme-challenge." h "." z ". TXT;" && h ~ /^[a-z0-9-]+$/ && h != "ca" && h != "ns" && (q[2] in have) && (h in seen) == 0) { seen[h] = 1; next }
      if (deny == 0 && $0 == "  deny \"no-key\" zonesub ANY;") { deny = 1; next }
      if (deny == 1 && fin == 0 && $0 == "};") { fin = 1; next }
      print "grants.conf line " NR ": " $0
    }
    END { if (fin == 0) print "grants.conf has no end" }' "$BIND_DIR/acme/grants.conf"
}
vks_mode() { [ "$(command stat -c '%U:%G %a' "$1")" = "root:$BIND_GROUP 640" ]; }
vks_put() { chgrp "$BIND_GROUP" "$1.new" && chmod 640 "$1.new" && vks_mode "$1.new" && mv -f "$1.new" "$1"; }
vks_back() { command cp "$1.old" "$1.new" && vks_put "$1" && vks_mode "$1"; }
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! grep -Fx "zone \"$ZONE\" {" "$BIND_DIR/named.conf" >/dev/null; then
  echo "FAILED: $BIND_DIR/named.conf does not serve $ZONE (step 2); nothing was changed"
elif ! IN="$(sed -n '/^include /p' "$D/keys.conf")" || ! ALL="$(sed -n '/^  grant /p' "$D/grants.conf")"; then
  echo "FAILED: could not read bind's configuration; nothing was changed"
elif [ ! -e "$F" ] && ! printf '%s\n' "$IN" | grep -Fx "include \"$F\";" >/dev/null; then
  echo "kept: there is no key $KEY_NAME; nothing was changed"
elif ! BAD="$(vks_grants)" || [ -n "$BAD" ]; then
  printf '%s\n' "$BAD"
  echo "FAILED: the lines above are not this guide's, or a file was not read; nothing was changed: THE KEY STILL WORKS"
elif ! printf '%s\n' "$IN" | grep -Fx "include \"$F\";" >/dev/null; then
  RESUMED=yes
  if rndc reconfig </dev/null; then
    OK=yes
  else
    echo "FAILED: named did not load the configuration: THE KEY MAY STILL WORK: run named-checkconf, correct what it names, and run this again"
  fi
elif ! DEL="$(printf '%s\n' "$ALL" | sed -n "s/^  grant \"$KEY_NAME\" name \(_acme-challenge\..*\) TXT;\$/update delete \1 TXT/p")" || ! TAKEN="$(find "$D" -type f -name "take-$KEY_NAME.*.txt" -exec cat {} +)" || ! printf '%s\n' "$DEL" "$TAKEN" | sed -n '/^update /p' >> "$NAMES"; then
  echo "FAILED: the list of its names was not written; nothing was changed"
elif ! { printf 'server %s 53\nzone %s.\n' "$DNS_IP" "$ZONE"; printf '%s\n' "$DEL" | sed -n '/^update /p'; echo send; } | nsupdate -k "$F" >/dev/null 2>&1; then
  echo "FAILED: the TXT records of its names were not deleted: run step 7; the key is still there"
elif ! (umask 027 && { echo "// one include line for each DNS key"; printf '%s\n' "$IN" | grep -Fxv "include \"$F\";" | sed -n '/^include /p'; } > "$D/keys.conf.new" \
    && { echo "update-policy {"; printf '%s\n' "$ALL" | grep -Fv "  grant \"$KEY_NAME\" name " | sed -n '/^  grant /p'; printf '%s\n' "  deny \"no-key\" zonesub ANY;" "};"; } > "$D/grants.conf.new" \
    && chgrp "$BIND_GROUP" "$D/keys.conf.new" "$D/grants.conf.new" && sed -e "s#/acme/keys.conf\"#/acme/keys.conf.new\"#" -e "s#/acme/grants.conf\"#/acme/grants.conf.new\"#" "$BIND_DIR/named.conf" > "$BIND_DIR/named.conf.check" \
    && named-checkconf "$BIND_DIR/named.conf.check" && command cp "$D/keys.conf" "$D/keys.conf.old" && command cp "$D/grants.conf" "$D/grants.conf.old"); then
  rm -f "${D:?}/keys.conf.new" "${D:?}/grants.conf.new"
  echo "FAILED: the configuration without the key was not written; the key is still there"
elif ! vks_put "$D/grants.conf" || ! vks_put "$D/keys.conf"; then
  echo "FAILED: the configuration was not replaced: run this block again"
elif ! vks_mode "$D/grants.conf" || ! vks_mode "$D/keys.conf"; then
  echo "FAILED: THE KEY MAY STILL WORK: keys.conf or grants.conf is not root:$BIND_GROUP 640, so named may not read it: do not restart named; run step 7"
elif rndc reconfig </dev/null; then
  OK=yes
elif vks_back "$D/keys.conf" && vks_back "$D/grants.conf"; then
  echo "FAILED: named did not load the change: THE KEY MAY STILL WORK; the configuration was put back: run named-checkconf"
else
  echo "FAILED: named did not load the change: THE KEY MAY STILL WORK; the configuration was NOT put back: run named-checkconf, then this again"
fi
rm -f "${BIND_DIR:?}/named.conf.check"
if [ "$OK" = yes ]; then
  if ! printf 'server %s 53\nzone %s.\nprereq yxdomain %s.\nsend\n' "$DNS_IP" "$ZONE" "$ZONE" | nsupdate -k "$F" 2>&1 | grep -F "NOTAUTH(BADKEY)" >/dev/null; then
    echo "FAILED: named did not answer that it does not know the key: run step 7; $F was not deleted"
  elif [ "$RESUMED" = yes ] && [ ! -e "$NAMES" ]; then
    if rm -f "${F:?}.new" "${F:?}"; then echo "ok: the key $KEY_NAME is revoked and its file is deleted; its TXT records were not checked"; else echo "FAILED: $F was not deleted"; fi
  elif ! LIST="$(sed -n 's/^update delete \(.*\) TXT$/\1/p' "$NAMES")"; then
    echo "FAILED: $NAMES was not read, so its TXT records were not checked; $F was not deleted"
  else
    LEFT="$(printf '%s\n' "$LIST" | sed -n '/./p' | while IFS= read -r N; do
      if grep -F " name $N TXT;" "$D/grants.conf" >/dev/null; then echo "skipped: $N is granted to another key; its TXT records were not checked"; continue; fi
      if ! dig +time=5 +tries=1 "@$DNS_IP" "$N" TXT | grep -E '^;; flags:[^;]* aa[^;]*;.* ANSWER: 0,' >/dev/null; then printf '%s\n' "$N"; fi
    done)"
    SKIPPED="$(printf '%s\n' "$LEFT" | sed -n '/^skipped: /p')"
    LEFT="$(printf '%s\n' "$LEFT" | sed '/^skipped: /d')"
    if [ -n "$SKIPPED" ]; then printf '%s\n' "$SKIPPED"; fi
    if [ -n "$LEFT" ]; then
      printf '%s\n' "$LEFT"
      echo "FAILED: named does not know the key any more, but a TXT record of each name above is still served, or named did not answer; $F was not deleted"
    elif find "${D:?}" -type f -name "take-$KEY_NAME.*.txt" -exec rm -f {} + && rm -f "${NAMES:?}" "${F:?}.new" "${F:?}"; then
      if [ -n "$SKIPPED" ]; then echo "ok: the key $KEY_NAME is revoked; its file is deleted, and the TXT records of its names besides the skipped ones"; else echo "ok: the key $KEY_NAME is revoked; its file and its names' TXT records are deleted"; fi
    else
      echo "FAILED: named does not know the key any more, but $F was not deleted"
    fi
  fi
fi
```

</details>

**Expect:** `ok: the key … is revoked; its file and its names' TXT records are deleted`. Run again: `kept: there is no key …`. Then
run [Take the reading away again](#take-the-reading-away-again-root-on-the-dns-server), so that the record goes and the name is free, and have
the cluster administrator run [Take the right away](#take-the-right-away-cluster-administrator). For a key handed to a vSphere Namespace, this page made
no RoleBinding: delete the key's Secret there instead (in Harbor's namespace the vCenter administrator does,
[ACME-HARBOR.md step 12](ACME-HARBOR.md#12-go-back-to-harbors-own-certificate)), and, if a **Can edit** on that vSphere Namespace
was given to you for the hand-over (not for Harbor's namespace), ask the vCenter administrator to remove it if nothing else needs it.

**If not:**
- `FAILED: the TXT records … were not deleted`: `named` does not run, or does not accept the key: step 7.
- `FAILED: … THE KEY MAY STILL WORK`: correct what `named-checkconf` and `journalctl -u named` name, then run the block again. Do not restart
  `named` before `named-checkconf` prints nothing. If you keep the key after `the configuration was put back`, remove
  `/etc/bind/acme/revoke-KEY.txt` (with the key's name): else step 7 names it.
- `FAILED: … are not this guide's`: take the lines out by hand, then run the block again. The key works until then.
  *Change a key* works meanwhile; it ends a copied key.
- `FAILED: named did not answer that it does not know the key`: the file stays on purpose; `named` still knows the key or does not answer.
- `FAILED: … is still served`: the key wrote the record while this ran. Make another key (step 4), grant it the name (step 5),
  [take the name from it](#take-a-name-from-a-key), then run this block again. Until then step 7 names the key's file.
- `its TXT records were not checked`: an interrupted run left no list of its names. Ask for each name: `dig @192.0.2.10 _acme-challenge.… TXT`.

A Challenge that stays behind is the app team's to release (no guide yet). Never grant the
name again for a short time to get past it.

## 9. Remove a namespace, back up (when needed)

To end an app namespace's access, in this order: delete its Certificates; wait until no Challenge for its names is left in the whole
cluster; remove its Issuer; run *Revoke a key* (step 8), then
*Take the reading away again* (step 6); have the team delete the key's Secret; have the cluster administrator run *Take the right away*
(step 6). Certificates already taken work on, as *What you accept* says.

A backup or a snapshot of this server holds every key in plain: whoever reads it can get a certificate for every granted name. Back up
`named.conf`, `/etc/bind/acme` and the zone file, with the zone frozen: `rndc freeze k8s.example.com`, copy, `rndc thaw k8s.example.com`
(a terminal closed before the thaw leaves it frozen: run the thaw). The records of step 4 are in `/etc/bind/acme/owners`: without them steps 4 and 5 refuse the keys. What lets a login read a key
(`/etc/sudoers.d/acme-key-…`) is not in that backup: run *Let your login read the key* (step 6) again.

## Not tested

- A zone delegated with a name server record and glue: only forwarding was run.
- The names a delegation hides, listed before it.
- A second DNS server for the zone that drops packets, refuses, or holds older records.
- Clocks more than 5 minutes apart.
- Step 6 in a VKS cluster with an SSO user, over ssh to a real server, and on Windows PowerShell 5.1, macOS and WSL.
- That a person's login and the administrator's kubeconfig name the same API address, also after an upgrade.
- A bind of another distribution than the two of Prerequisites.
- Restoring this server from a backup.
- bind and the CA on two servers, and either under load.

## References

**Official bind, ISC and cert-manager documentation for this guide (bind 9.18 and 9.20)**

- bind 9 reference: [9.20](https://bind9.readthedocs.io/en/v9.20.24/reference.html) ([update-policy](https://bind9.readthedocs.io/en/v9.20.24/reference.html#dynamic-update-policies), [allow-transfer](https://bind9.readthedocs.io/en/v9.20.24/reference.html#namedconf-statement-allow-transfer)), [9.18](https://bind9.readthedocs.io/en/v9.18.39/reference.html)
- bind 9 commands: [nsupdate](https://bind9.readthedocs.io/en/v9.20.24/manpages.html#man-nsupdate), [tsig-keygen](https://bind9.readthedocs.io/en/v9.20.24/manpages.html#man-tsig-keygen), [named-checkconf](https://bind9.readthedocs.io/en/v9.20.24/manpages.html#man-named-checkconf), [rndc](https://bind9.readthedocs.io/en/v9.20.24/manpages.html#man-rndc)
- ISC: [BIND 9 versions and their end dates](https://www.isc.org/bind/), [CVE-2026-94300](https://kb.isc.org/docs/cve-2026-94300)
- cert-manager: [RFC 2136](https://cert-manager.io/docs/configuration/acme/dns01/rfc2136/) (its example uses another algorithm and an older command: follow this guide), [ACME](https://cert-manager.io/docs/configuration/acme/)

Back to [README](../README.md).
