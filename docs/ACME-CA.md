# Run a small ACME CA (only if you have none)

If your organization already runs an ACME CA, skip this page: it must accept only the dns-01 challenge and keep the limits of
[CERTIFICATES.md](CERTIFICATES.md#what-all-three-share).

You build the CA (certificate authority) that signs the certificates of your apps in VKS clusters, so that no CA key is ever in a cluster and
the DNS administrator decides, name by name, who gets a certificate: option A of
[CERTIFICATES.md](CERTIFICATES.md#a-your-organizations-acme-ca-recommended).

You run step-ca, Smallstep's open-source CA server, on one Linux server outside every VKS cluster, for one zone, `k8s.example.com`.
cert-manager in your VKS clusters asks it for certificates by ACME, the protocol by which a program requests a certificate and proves that it controls the name. This CA takes one proof only, the dns-01
challenge: cert-manager writes a TXT record for the name into your DNS, and the CA reads it before it signs. The CA signs with an intermediate
CA, whose key is made on that server and stays there. The root CA is the one certificate your clients trust; it signs only the intermediate CA,
and its key is kept offline on another machine, so that whoever takes the server cannot make another CA. Both carry name constraints: limits
inside the CA certificates under which clients accept only names in your zone. The CA takes names with one label under the zone and knows no
teams: which team may prove which name is decided by the DNS keys of [ACME-DNS.md](ACME-DNS.md). Words: *ACME*, *root CA*, *intermediate CA*,
*name constraints*, *dns-01 challenge* and *Issuer* are in the [Glossary](GLOSSARY.md).

Who does what:

- you, the CA administrator, with root on the CA server: steps 1, 3 to 6, 9 to 11, and in step 2 the request. You need no role in any cluster;
- the root CA's owner, a second person, on another machine: the rest of step 2, and the signing again for step 9;
- everyone whose browser or program uses the apps: step 8, once;
- the DNS administrator runs [ACME-DNS.md](ACME-DNS.md), and each app team makes its cert-manager Issuer and certificates: on the Supervisor with [ARGOCD.md step 12](ARGOCD.md#12-use-a-certificate-from-your-acme-ca) (ArgoCD in a vSphere Namespace) or [ACME-HARBOR.md](ACME-HARBOR.md) (Harbor); in a VKS cluster, no guide yet.

The two pages for the servers need each other: the CA's name must resolve, and the CA reads the zone. The order:

1. [ACME-DNS.md](ACME-DNS.md), steps 1 to 3;
2. this page, steps 1 to 7;
3. [ACME-DNS.md](ACME-DNS.md), steps 4 to 7;
4. the app team's Issuer and certificates in each app namespace: on the Supervisor with [ARGOCD.md step 12](ARGOCD.md#12-use-a-certificate-from-your-acme-ca) or [ACME-HARBOR.md](ACME-HARBOR.md); in a VKS cluster, no guide yet.

What you accept with it:

- **Nothing takes a certificate back.** A certificate works until it ends, and its key's holder can keep it. step-ca's revoke stops no client
  from trusting it. Where someone may have had a DNS key, access lasts until the intermediate CA ends: the CA also signs certificates that
  start later (tested: 80 days ahead) and that end after its intermediate CA. Replacing the intermediate CA does not shorten that; only
  taking the root CA out of every client ends it earlier.
- **Whoever reads the intermediate CA's key signs any name of the zone.** It lies unencrypted on the server: root there, and whoever reads the server's
  disk, snapshots or backups, can sign. Clients stop it at the zone's edge, where they check it
  ([CERTIFICATES.md](CERTIFICATES.md#what-all-three-share)).
- **The CA signs any name one label under the zone** for whoever can write its TXT record, `ca.` and `ns.` of the zone too. It knows no
  teams. DNS is the only place where names are decided.
- **Whoever reaches port 443 can make accounts and orders**, without a limit, and so fill the CA's database. Open the port to the clusters and the
  CA's administrators only.
- **DNS answers are not signed.** Whoever can change an answer between the DNS server and the CA gets a certificate for that name. Keep the two on one
  server or one network segment.
- **A misspelt setting is ignored, not refused.** Step 6 is how you find out: run it after every change and restart.
- **One server.** While it is down, no certificate is made or renewed; cert-manager tries again. After a long outage all certificates that are due
  renew together.

The steps:

1. [Check the server](#1-check-the-server)
2. [Make the root CA and the intermediate CA](#2-make-the-root-ca-and-the-intermediate-ca) (you and the root CA's owner)
3. [Install step-ca](#3-install-step-ca)
4. [Put the intermediate CA and ca.json in place](#4-put-the-intermediate-ca-and-cajson-in-place)
5. [Start step-ca](#5-start-step-ca)
6. [Check the CA](#6-check-the-ca)
7. [Give the cluster administrators what they need](#7-give-the-cluster-administrators-what-they-need)
8. [Trust the root CA on the clients](#8-trust-the-root-ca-on-the-clients)
9. [Replace the intermediate CA before it ends](#9-replace-the-intermediate-ca-before-it-ends)
10. [Revoke, and a leaked key](#10-revoke-and-a-leaked-key) (when needed)
11. [Back up, restore, uninstall](#11-back-up-restore-uninstall)

## Prerequisites

- a Linux server with systemd outside every VKS cluster, with an x86_64 or aarch64 processor, a fixed address and root on it. It is also the DNS server
  ([ACME-DNS.md](ACME-DNS.md)). `/var/lib/step-ca` must not be a symbolic link, nor a mount (a bind mount, or a btrfs subvolume) of its own. Size: 2 CPUs, 2 GB of memory and a 10 GB disk held step-ca and bind together, at rest, with about 15 % of
  the memory and a quarter of the disk in use. They were installed there in another way: the blocks of the two pages did not run on that machine;
- on it [openssl 3 or later, jq, curl and tar](PREREQS.md), and cmp, dig, ip, ss and ps: on Debian and Ubuntu
  `apt-get install -y openssl jq curl bind9-dnsutils iproute2 procps`. Step 1 names what is missing. Each check of the blocks trusts only the root CA it names, not this machine's own roots, through
  OpenSSL's `-no-CApath -no-CAstore` (OpenSSL 3 or later) and curl's `--capath /dev/null` (curl built with OpenSSL, as Debian's and Ubuntu's);
- [ACME-DNS.md](ACME-DNS.md) done up to step 3: the zone is served, with the CA's name `ca.k8s.example.com` in it, and the CA reads the TXT
  records from that DNS server and no other;
- a zone for this CA alone, in this guide `k8s.example.com`, as [CERTIFICATES.md](CERTIFICATES.md#what-all-three-share) says: never one that holds
  the name of vCenter, the Supervisor or your identity provider; Harbor's or ArgoCD's name only as
  [CERTIFICATES.md](CERTIFICATES.md#what-all-three-share) allows;
- for the root CA another machine (Linux, macOS or WSL) with [openssl](PREREQS.md) 3 or later (OpenSSL's own: `openssl version` prints `OpenSSL 3.…` or `OpenSSL 4.…`;
  the blocks refuse another). PREREQS.md installs no openssl on macOS: look at the version there first. Its home folder must not be synced to a cloud and should be on
  an encrypted disk, as should its swap; do not let it hibernate while a block runs;
- two media, for example USB sticks, that are kept in separate places, and a third for a copy that is never plugged in together with both others; and a
  place apart from all of them for the passphrase, for example a sealed envelope in a safe;
- clocks: this server, the DNS server and every cluster's nodes within 5 minutes of each other.

The connections this guide needs, for a firewall (all TCP, besides DNS, which is UDP and TCP, and NTP, which is UDP):

| from | to | port | for |
|---|---|---|---|
| your machine (laptop or jump box) | your machine (the CA's server) | 22 | this guide |
| your machine (the CA's server) | your distribution's package servers | 443 or 80 | the tools above |
| your machine (the CA's server) | `github.com`, `release-assets.githubusercontent.com` | 443 | step-ca and step (step 3) |
| the cluster's nodes; for a vSphere Namespace, the Supervisor control plane (cert-manager; on a VDS network, allow both its management-network addresses (in static mode, the five consecutive addresses that start at **Starting IP Address**, in **Management Network**; with DHCP, the addresses your DHCP server gives the control plane) and its workload network's addresses (**IP Address Range(s)** of the primary network in **Workload Networks**), in the vSphere Client under **Configure** → **Supervisor** → **Network**; with NSX, the source addresses the vSphere administrator names) | your machine (the CA's server) | 443 | ACME |
| your machine (laptop or jump box) | your machine (the CA's server) | 443 | the CA administrators' checks |
| your machine (the CA's server) | your machine (the DNS server) | 53 | reading the TXT record, step 1's check |
| your machine (the CA's server) | the DNS servers it asks | 53 | the CA's own name (steps 1 and 6) |
| your machine (the CA's server) | your NTP servers | 123 | the clock |
| your machine (the CA's server) | your log server | its port | shipped logs (step 11) |

## Before you start

The blocks for the CA server run there in a root shell. In each new terminal there, run `sudo -i` first, by itself. Then paste the block.

## 1. Check the server

Run this once on the new server, after [ACME-DNS.md](ACME-DNS.md) steps 1 to 3 and before anything else of this page: a missing tool, a name that does
not resolve to this server or a wrong clock shows later as a certificate that is refused, without saying why. It reads and changes nothing. You then know
that the server is ready for step 2. Set `CA_NAME` to the CA's own name, one label under `ZONE`; `CA_IP` to this server's address; `ZONE` to the zone
of ACME-DNS.md; and `DNS_IP` to the DNS server's address.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
CA_NAME="ca.k8s.example.com"
CA_IP="192.0.2.10"
ZONE="k8s.example.com"
DNS_IP="192.0.2.10"
STEP_DIR="/etc/step-ca"
STATE_DIR="/var/lib/step-ca"
FREE_MB="1024"

BAD=0
vks_ok() { echo "ok: $1"; }
vks_bad() { echo "FAILED: $1"; BAD=$((BAD + 1)); }
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
else
  for X in openssl jq curl tar cmp dig ss ip ps getent timedatectl systemctl systemd-analyze useradd; do
    if ! command -v "$X" >/dev/null 2>&1; then vks_bad "there is no $X on this server"; fi
  done
  case "$(openssl verify -help 2>&1)" in *-no-CAstore*) vks_ok "OpenSSL 3 or later" ;; *) vks_bad "the openssl of this server is not OpenSSL 3 or later" ;; esac
  case "$(uname -m)" in x86_64|aarch64) vks_ok "processor $(uname -m)" ;; *) vks_bad "the processor is $(uname -m): step 3 knows x86_64 and aarch64" ;; esac
  if [ -d /run/systemd/system ]; then vks_ok "systemd runs"; else vks_bad "systemd does not run"; fi
  if ! printf '%s\n' "$ZONE" | grep -E '^[a-z0-9-]+([.][a-z0-9-]+)+$' >/dev/null || [ "$CA_NAME" != "${CA_NAME%%.*}.$ZONE" ]; then
    vks_bad "CA_NAME must be one label under ZONE"
  else
    vks_ok "$CA_NAME is one label under $ZONE"
  fi
  if ! OUT="$(ip -o -4 addr show)" || ! printf '%s\n' "$OUT" | grep -F " $CA_IP/" >/dev/null; then vks_bad "this server does not have the address $CA_IP"; else vks_ok "this server has $CA_IP"; fi
  if ! OUT="$(ss -Hltn)"; then
    vks_bad "the listening ports could not be read"
  elif printf '%s\n' "$OUT" | awk '$4 ~ /:443$/ {print; n = 1} END {exit n}'; then
    vks_ok "port 443 is free"
  else
    vks_bad "port 443 is in use on this server (above)"
  fi
  if ! OUT="$(getent ahostsv4 "$CA_NAME" | awk '{print $1}' | sort -u)" || [ "$OUT" != "$CA_IP" ]; then vks_bad "$CA_NAME does not resolve to $CA_IP alone on this server: ${OUT:-no address}"; else vks_ok "$CA_NAME resolves to $CA_IP"; fi
  if OUT="$(dig +norecurse +time=5 +tries=1 "@$DNS_IP" "$ZONE" SOA)" && printf '%s\n' "$OUT" | grep -F 'status: NOERROR' >/dev/null && printf '%s\n' "$OUT" | grep -E '^;; flags:[^;]* aa[ ;]' >/dev/null && printf '%s\n' "$OUT" | grep -E '[[:space:]]IN[[:space:]]+SOA[[:space:]]' >/dev/null; then
    vks_ok "$DNS_IP serves $ZONE"
  else
    vks_bad "$DNS_IP does not serve $ZONE"
  fi
  if [ "$(timedatectl show -p NTPSynchronized --value </dev/null)" = yes ]; then vks_ok "the clock is synchronized"; else vks_bad "the clock is not synchronized"; fi
  if [ -e "$STATE_DIR" ]; then
    MP="$(awk -v p="$STATE_DIR" '$5 == p {f = 1} END {if (f) print "mount"; else print "none"}' /proc/self/mountinfo)" || MP=FAILED
    if [ "$MP" != mount ] && [ "$MP" != none ]; then
      vks_bad "/proc/self/mountinfo could not be read"
    elif [ "$MP" = mount ] || [ "$(stat -c %d "$STATE_DIR")" != "$(stat -c %d "${STATE_DIR%/*}")" ]; then
      vks_bad "$STATE_DIR is another file system than ${STATE_DIR%/*}, or a mount of its own: Restore the database (step 11) could not work"
    fi
  fi
  for X in /etc /usr/local /var/lib; do
    OUT="$(df -Pk "$X" | awk 'NR == 2 {print int($4 / 1024)}')"
    if [ "${OUT:-0}" -ge "$FREE_MB" ]; then vks_ok "$X has $OUT MB free"; else vks_bad "$X has ${OUT:-0} MB free, less than $FREE_MB"; fi
  done
  if [ -e "$STEP_DIR/config/ca.json" ] || command -v step-ca >/dev/null 2>&1 || command -v step >/dev/null 2>&1 || getent passwd step >/dev/null; then
    vks_bad "there is a step-ca, a step, a user step, or $STEP_DIR/config/ca.json on this server already"
  else
    vks_ok "there is no step-ca on this server yet"
  fi
  if [ "$BAD" = 0 ]; then vks_ok "this server is ready for step 2"; else echo "FAILED: $BAD of the checks above; this server is not ready"; fi
fi
```

</details>

**Expect:** 14 `ok:` lines and no other, the last one `ok: this server is ready for step 2`.

**If not:**
- `FAILED: there is no …`: install it (Prerequisites).
- `… does not resolve …`: correct the CA's A record (ACME-DNS.md step 3), or take the CA's name out of this server's `/etc/hosts` (some installers write a
  line `127.0.1.1` with the server's own name).
- `no address` while `… serves …` says ok: run `dig +short @<DNS_IP> <CA_NAME> A`. It prints nothing: add the CA's A record
  ([ACME-DNS.md step 3](ACME-DNS.md#3-make-the-zone-and-start-bind)). It prints `CA_IP`: the DNS this server asks does not send the zone to it
  yet: delegate or forward the zone ([ACME-DNS.md, *Delegate the zone*](ACME-DNS.md#delegate-the-zone)), then run this block again.
- `… does not serve …`: `DNS_IP` or `ZONE` is not ACME-DNS.md's, or port 53 is closed.
- `… the clock is not synchronized`: set your NTP server and wait.
- `… has … MB free`: make room or a larger disk before you go on.
- `… is another file system than /var/lib, or a mount of its own`: take that mount away before step 3: *Restore the database* puts a database in place by a move from `/var/lib`.
- `… there is a step-ca, a step …`: use a new server. This check is for a server where step 3 was not done yet.

## 2. Make the root CA and the intermediate CA

Two people, two machines: the root CA's owner on a machine that is not the CA server, and you on the CA server. The intermediate CA's key is made
on the CA server and never leaves it: only a request goes out, only a certificate comes back. The order: the owner makes the root CA and
copies it to two media, you make the request, the owner signs it. Do not use the root CA of
[CA-ISSUER-NAMESPACE.md step 2](CA-ISSUER-NAMESPACE.md#2-make-a-root-ca-only-if-you-have-none): it has neither the limits nor the passphrase.

One zone for each intermediate CA, and no zone inside another's: an intermediate CA of another option with this zone, or a zone above or
inside it, signs this CA's names and clients accept them. Sibling zones (`k8s.example.com` beside `team-a.example.com`) are refused.

### Type the passphrase of a new root CA

On the root CA's owner's machine, right before the next block, which needs it: the root CA's key is kept only encrypted. Choose 15
characters or more and keep them apart from the key's copies: without the passphrase the key is worth nothing, also to you. This asks for it twice
without showing it and keeps it in this terminal only.

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'New passphrase: '; IFS= read -rs ROOT_PASS; echo; printf 'Again: '; IFS= read -rs ROOT_PASS_AGAIN; echo
```

**Expect:** the two prompts, and nothing else.

**If not:** the next block names a passphrase that is too short or typed differently: run this line again.

### Make the root CA

In the same terminal, once: every client will trust this certificate, and whoever holds its key and its passphrase signs for all of them. It
makes `root.crt`, for the clients, and `root.key`, encrypted, in a new folder, and forgets the passphrase. Disconnect the machine from every network
first, and keep it so until the media are unplugged: neither block needs one. The root CA may sign one kind of CA
below it (`pathlen:1`) and only for names under `ZONE`, for no IP address, no URI and no e-mail address: the same limits as the intermediate CA,
because not every client reads them on both. It replaces no folder. You then have the root CA to copy to two media. The folder must be on a disk that is
encrypted or leaves with you, not on a RAM disk and not in a folder that is synced to a cloud. The block turns core files off, which does not stop a program that takes dumps through a pipe (apport,
systemd-coredump): stop that one first. Set `ZONE` as in step 1, `ROOT_CN` to the name clients show, `CA_HOME` to a new folder, and `DAYS` to how many
days it is valid.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
ZONE="k8s.example.com"
ROOT_CN="Example ACME root CA"
CA_HOME="$HOME/vks-acme-ca"
DAYS="3650"

LIMITS="permitted;DNS:$ZONE,permitted;URI:.invalid,permitted;email:.invalid,excluded;IP:0.0.0.0/0.0.0.0,excluded;IP:0:0:0:0:0:0:0:0/0:0:0:0:0:0:0:0"
WANT="$(printf '%s\n' "X509v3BasicConstraints:critical" "CA:TRUE,pathlen:1" "X509v3KeyUsage:critical" "CertificateSign,CRLSign" "X509v3NameConstraints:critical" "Permitted:" "DNS:$ZONE" "URI:.invalid" "email:.invalid" "Excluded:" "IP:0.0.0.0/0.0.0.0" "IP:0:0:0:0:0:0:0:0/0:0:0:0:0:0:0:0")"
NEW="${CA_HOME:?}.new"
case "$(openssl verify -help 2>&1)" in
  *-no-CAstore*) OSSL=ok ;;
  *) OSSL=old ;;
esac
if [ "$OSSL" != ok ]; then
  echo "FAILED: this openssl is $(openssl version); it needs OpenSSL 3 or later (Prerequisites)"
elif ! printf '%s\n' "$ZONE" | grep -E '^[a-z0-9-]+([.][a-z0-9-]+)+$' >/dev/null; then
  echo "FAILED: ZONE is not a zone of two labels or more, in lower case"
elif ! printf '%s\n' "$ROOT_CN" | grep -E '^[A-Za-z0-9][A-Za-z0-9 .-]*$' >/dev/null; then
  echo "FAILED: ROOT_CN may hold letters, digits, spaces, dots and - only"
elif [ -e "$CA_HOME" ]; then
  echo "FAILED: $CA_HOME is there already; nothing was replaced"
elif [ "${#ROOT_PASS}" -lt 15 ]; then
  echo "FAILED: the passphrase has fewer than 15 characters: run the line that asks for it again"
elif [ "$ROOT_PASS" != "$ROOT_PASS_AGAIN" ]; then
  echo "FAILED: the two passphrases differ: run the line that asks for them again"
elif ! rm -rf "${CA_HOME:?}.new" || ! (umask 077; mkdir "$NEW"); then
  echo "FAILED: $NEW could not be made (read the error above)"
elif ! printf '%s\n' "[req]" "distinguished_name=d" "[d]" "[r]" "basicConstraints=critical,CA:TRUE,pathlen:1" "keyUsage=critical,keyCertSign,cRLSign" "nameConstraints=critical,$LIMITS" "subjectKeyIdentifier=hash" > "$NEW/root.ext"; then
  echo "FAILED: $NEW/root.ext was not written"
elif ! printf '%s\n' "$ROOT_PASS" | (ulimit -c 0; umask 077; exec 3<&0; openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 </dev/null | openssl pkcs8 -topk8 -v2 aes-256-cbc -iter 600000 -passout fd:3 -out "$NEW/root.key"); then
  echo "FAILED: the root CA's key was not made (read the error above)"
elif ! grep -Fx -e '-----BEGIN ENCRYPTED PRIVATE KEY-----' "$NEW/root.key" >/dev/null; then
  echo "FAILED: the root CA's key is not encrypted"
elif ! printf '%s\n' "$ROOT_PASS" | (ulimit -c 0; openssl req -x509 -new -key "$NEW/root.key" -passin stdin -days "$DAYS" -subj "/CN=$ROOT_CN" -config "$NEW/root.ext" -extensions r -out "$NEW/root.crt"); then
  echo "FAILED: the root CA's certificate was not made (read the error above)"
elif [ "$(openssl x509 -in "$NEW/root.crt" -noout -ext basicConstraints,keyUsage,extendedKeyUsage,nameConstraints | tr -d ' \r')" != "$WANT" ]; then
  echo "FAILED: the root CA's certificate does not have the limits of this guide"
elif ! chmod 644 "$NEW/root.crt" || ! rm -f "${NEW:?}/root.ext"; then
  echo "FAILED: the root CA was not finished (read the error above)"
elif ! mv -f "$NEW" "$CA_HOME"; then
  echo "FAILED: the root CA was not put in $CA_HOME (read the error above)"
else
  openssl x509 -in "$CA_HOME/root.crt" -noout -subject -enddate
  echo "ROOT_SHA256=\"$(openssl x509 -in "$CA_HOME/root.crt" -outform DER | openssl dgst -sha256 -r | cut -c1-64)\""
  echo "ok: the root CA is in $CA_HOME"
fi
unset ROOT_PASS ROOT_PASS_AGAIN
```

</details>

**Expect:** `subject=CN=Example ACME root CA` (or `CN = …`), `notAfter=` with its end, the line `ROOT_SHA256="…"` (64 characters: keep it for
step 4 and give it on another way than the file), and `ok: the root CA is in …`.

**If not:** correct what `FAILED:` names, type the passphrase again (the line above: this block forgets it each time), then run the block again. An
interrupted run leaves only `vks-acme-ca.new`, which the next run removes; close that terminal, it still has the passphrase.

### Copy the root CA to two media

Run this right after it, with both media plugged in: one lost or broken medium must not cost you the root CA. It copies `root.key` (encrypted) and
`root.crt` to two folders on two other file systems, compares every copy, and replaces nothing there. You then have two copies to keep in separate
places, the passphrase in neither. Set `CA_HOME` as above, and `COPY_1` and `COPY_2`.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
CA_HOME="$HOME/vks-acme-ca"
COPY_1="/media/one"
COPY_2="/media/two"

MOUNTS="/proc/mounts"
vks_mount() { df -P "$1" | sed -n '2s/.*[0-9]% *//p'; }
vks_here() { for X in / "$HOME" /tmp /run; do if [ -d "$X" ]; then vks_mount "$X"; fi; done; }
vks_memory() { if [ -r "$MOUNTS" ]; then for X in "$@"; do AT="$X" awk '$2 == ENVIRON["AT"] {k = $3} END {if (k ~ /^(tmpfs|ramfs|devtmpfs)$/) print ENVIRON["AT"]}' "$MOUNTS"; done; fi; }
vks_copy() {
  if [ -e "$2" ]; then
    cmp "$1" "$2"
  else
    (umask 077; command cp "$1" "$2.new") && sync && cmp "$1" "$2.new" && mv -f "$2.new" "$2" && sync
  fi
}
if ! command -v cmp >/dev/null 2>&1; then
  echo "MISSING: cmp (diffutils; PREREQS.md)"
elif [ ! -s "$CA_HOME/root.key" ] || [ ! -s "$CA_HOME/root.crt" ]; then
  echo "FAILED: there is no root CA in $CA_HOME"
elif [ ! -d "$COPY_1" ] || [ ! -d "$COPY_2" ]; then
  echo "FAILED: $COPY_1 and $COPY_2 must be folders that are there"
elif ! HOME_FS="$(vks_mount "$CA_HOME")" || ! FS_1="$(vks_mount "$COPY_1")" || ! FS_2="$(vks_mount "$COPY_2")" || [ -z "$HOME_FS" ] || [ -z "$FS_1" ] || [ -z "$FS_2" ]; then
  echo "FAILED: the file systems could not be read"
elif [ "$FS_1" = "$FS_2" ] || [ "$FS_1" = "$HOME_FS" ] || [ "$FS_2" = "$HOME_FS" ]; then
  echo "FAILED: the folder and the two copies must be on three file systems; they are on $HOME_FS, $FS_1 and $FS_2"
elif ! HERE="$(vks_here)" || [ -z "$HERE" ] || printf '%s\n' "$HERE" | grep -Fx -e "$FS_1" -e "$FS_2"; then
  echo "FAILED: a copy would be on this machine's own disk or memory (above), not on a medium: mount it first"
elif ! MEMORY="$(vks_memory "$FS_1" "$FS_2")" || [ -n "$MEMORY" ]; then
  echo "FAILED: a copy would be in memory, which is gone when the machine is turned off, or the file systems could not be read: $MEMORY"
elif ! vks_copy "$CA_HOME/root.key" "$COPY_1/root.key" || ! vks_copy "$CA_HOME/root.crt" "$COPY_1/root.crt"; then
  echo "FAILED: the copy in $COPY_1 was not made, or another file is there (read the error above)"
elif ! vks_copy "$CA_HOME/root.key" "$COPY_2/root.key" || ! vks_copy "$CA_HOME/root.crt" "$COPY_2/root.crt"; then
  echo "FAILED: the copy in $COPY_2 was not made, or another file is there (read the error above)"
else
  echo "ok: $COPY_1 and $COPY_2 hold the root CA"
fi
```

</details>

**Expect:** `ok: /media/one and /media/two hold the root CA`. Then eject both media, plug them in again and run the block again: the first run may have
compared what this machine remembers. The same `ok:` is the proof.

The blocks see that folders are on two file systems, not on the one of `/`, of your home folder, of `/tmp` or of `/run` (a folder where nothing is
mounted), and, where there is `/proc/mounts` (Linux, WSL), not in memory. They cannot see more: two partitions of one stick, another disk of the same
machine (a separate `/home`, a drive of Windows under `/mnt` in WSL) or a network drive are not two media.

**If not:**
- `… was not made, or another file is there`: a medium is full, or holds another root CA: use another folder.
- `… on this machine's own disk or memory (above) …`: no medium is mounted in that folder: mount it, or set the folder to where it is mounted.
- `… in memory, which is gone …`: use a medium.

Keep the folder itself until the intermediate CA is signed, then remove `root.key` from this machine (`rm` does not erase a disk: the key is encrypted,
and the passphrase is what protects it). For the third copy (not tested) run *[Replace a lost medium](#replace-a-lost-medium)* from one of the two, with the other
unplugged, after each signature: it knows only what was signed until then. Write the passphrase down once, seal it, and keep it apart from every copy:
nothing gets it back.

### Make the intermediate CA's key and request

Run this on the CA server, once, and again for each replacement (step 9), because a key that is signed twice gets a longer life: a new key every time.
It makes the key and a certificate request in `/etc/step-ca/next`, which only root can read, and replaces no key that is there. No running CA is
changed. The block turns core files off, which does not stop a program that takes dumps through a pipe. You then have the request file to carry to
the root CA's owner, and `REQUEST_SHA256`, which you give on another way than the file (by phone), so that nobody can swap the request. Set
`CA_NAME` as in step 1.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
CA_NAME="ca.k8s.example.com"
STEP_DIR="/etc/step-ca"

NEXT="$STEP_DIR/next"
NEW="$STEP_DIR/next.new"
vks_hash() { openssl pkey -pubin -outform DER | openssl dgst -sha256 -r | cut -c1-64; }
vks_request() {
  KEY_HASH="$(openssl pkey -in "$NEXT/intermediate_ca_key" -pubout </dev/null | vks_hash)"
  REQ_HASH="$(openssl req -in "$NEXT/intermediate.csr" -noout -pubkey </dev/null | vks_hash)"
  if [ "${#KEY_HASH}" = 64 ] && [ "$KEY_HASH" = "$REQ_HASH" ] && openssl req -in "$NEXT/intermediate.csr" -noout -verify </dev/null 2>&1 | grep -Fx 'Certificate request self-signature verify OK'; then
    echo "REQUEST_SHA256=\"$REQ_HASH\""
    echo "$1: the request is $NEXT/intermediate.csr"
  else
    echo "FAILED: $NEXT holds no key with its request; it was not replaced"
  fi
}
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! printf '%s\n' "$CA_NAME" | grep -E '^[a-z0-9-]+([.][a-z0-9-]+)+$' >/dev/null; then
  echo "FAILED: CA_NAME is not a name in lower case"
elif [ -e "$NEXT" ]; then
  vks_request kept
elif ! (umask 022; mkdir -p "$STEP_DIR") || ! rm -rf "${STEP_DIR:?}/next.new" || ! (umask 077; mkdir "$NEW"); then
  echo "FAILED: $NEW could not be made (read the error above)"
elif ! printf '%s\n' "[req]" "distinguished_name=d" "[d]" > "$NEW/req.cnf"; then
  echo "FAILED: $NEW/req.cnf was not written"
elif ! (ulimit -c 0; umask 077; openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-256 -out "$NEW/intermediate_ca_key" </dev/null); then
  echo "FAILED: the key was not made (read the error above)"
elif ! (ulimit -c 0; openssl req -new -key "$NEW/intermediate_ca_key" -subj "/CN=$CA_NAME intermediate CA $(date -u +%Y-%m-%d)" -config "$NEW/req.cnf" -out "$NEW/intermediate.csr" </dev/null); then
  echo "FAILED: the request was not made (read the error above)"
elif ! chmod 400 "$NEW/intermediate_ca_key" || [ "$(stat -c '%U:%G %a' "$NEW/intermediate_ca_key" "$NEW" | tr '\n' ' ')" != "root:root 400 root:root 700 " ]; then
  echo "FAILED: the key is not root's alone; the request was not made"
elif ! mv -f "$NEW" "$NEXT"; then
  echo "FAILED: $NEXT was not written (read the error above)"
else
  vks_request ok
fi
```

</details>

**Expect:** `Certificate request self-signature verify OK`, `REQUEST_SHA256="…"` (64 characters) and `ok: the request is /etc/step-ca/next/intermediate.csr`.
Run again: the same value and `kept:`.

**If not:** `FAILED: … holds no key with its request`: run `rm -rf /etc/step-ca/next`, then the block again, which makes a new key and a new request. Do this
also when somebody signed the old request: its certificate is then of no use here, and the same key is never signed a second time. Have the
new request signed. An interrupted run leaves `next.new`, which the next run removes.

### Copy the request out

Run this on the CA server after the block above, because only root can open `/etc/step-ca/next`. It copies the request, which is no secret, to a new
folder under `/tmp` that everyone on this server may read and only root may change. The key stays where it is. You then have a file for the
next block; the root CA's owner checks it against `REQUEST_SHA256`, so the way it travels need not be secret.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
STEP_DIR="/etc/step-ca"

CSR="$STEP_DIR/next/intermediate.csr"
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! command -v cmp >/dev/null 2>&1; then
  echo "MISSING: cmp (diffutils; PREREQS.md)"
elif [ ! -s "$CSR" ] || [ "$(grep -c '^-----BEGIN' "$CSR")" != 1 ] || ! grep -Fx -e '-----BEGIN CERTIFICATE REQUEST-----' "$CSR" >/dev/null; then
  echo "FAILED: there is no request in $CSR (the block above)"
elif ! D="$(mktemp -d /tmp/acme-request.XXXXXX)"; then
  echo "FAILED: no temporary folder"
elif ! command cp "$CSR" "$D/intermediate.csr" || ! cmp "$CSR" "$D/intermediate.csr" || ! chmod 644 "$D/intermediate.csr" || ! chmod 755 "$D"; then
  rm -rf "${D:?}"
  echo "FAILED: the request was not copied (read the error above)"
else
  echo "ok: the request is $D/intermediate.csr"
  echo "when it is copied: rm -rf '$D'"
fi
```

</details>

**Expect:** `ok: the request is /tmp/…/intermediate.csr` and `when it is copied: rm -rf '/tmp/…'`: run that line when you have the file elsewhere.

**If not:** `FAILED: there is no request in …`: run the block above first.

### Fetch the request from the CA server

Run this on your machine (laptop or jump box), after the block above, because the root CA's owner's machine has no network: it copies the request with
`scp`, as a user that may log in to the CA server (not root), and replaces no file. You then have `intermediate.csr` to carry to the root CA's owner on a
medium. The first time, `scp` shows the fingerprint of the server's key and asks: compare it with what
`ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` prints on the server itself, and answer `yes` only when they are the same. Set `CA_SERVER` to that user
and the server, `REQUEST_FILE` to the file the block above printed, and `OUT_FILE`. On Windows, run it in WSL.

**Linux, macOS, WSL (bash or zsh):**

```sh
CA_SERVER="admin@192.0.2.10"
REQUEST_FILE="/tmp/acme-request.abc123/intermediate.csr"
OUT_FILE="$HOME/intermediate.csr"

if [ -e "$OUT_FILE" ]; then
  echo "FAILED: $OUT_FILE is there already; it was not replaced"
elif ! scp "$CA_SERVER:$REQUEST_FILE" "$OUT_FILE.new"; then
  rm -f "${OUT_FILE:?}.new"
  echo "FAILED: the request was not copied (read the error above)"
elif [ "$(grep -c '^-----BEGIN' "$OUT_FILE.new")" != 1 ] || ! grep -Fx -e '-----BEGIN CERTIFICATE REQUEST-----' "$OUT_FILE.new" >/dev/null || ! mv -f "$OUT_FILE.new" "$OUT_FILE"; then
  rm -f "${OUT_FILE:?}.new"
  echo "FAILED: what came is not one request and nothing else, or $OUT_FILE was not written (read the error above)"
else
  echo "ok: the request is $OUT_FILE"
fi
```

**Expect:** `ok: the request is …/intermediate.csr`; `scp` may ask for that user's password and, the first time, to trust the server's key.

**If not:**
- `FAILED: the request was not copied`: `CA_SERVER` or `REQUEST_FILE` is wrong, or port 22 is closed. After a
  `Bad SSH2 cipher spec` (Photon OS 5): run [Photon OS 5](PREREQS.md#photon-os-5)'s line again.
- `FAILED: what came is not one request …`: `REQUEST_FILE` is another file.
- `FAILED: … is there already; it was not replaced`: the request of an earlier time: move it away.

### Type the root CA's passphrase

On the root CA's owner's machine, right before *Sign the intermediate CA*, which needs it, with the request file there and both media plugged in. It
asks for the passphrase without showing it and keeps it in this terminal only.

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'Passphrase of the root key: '; IFS= read -rs ROOT_PASS; echo
```

**Expect:** the prompt, and nothing else.

**If not:** the next block says `bad decrypt` for a wrong one: run this line again.

### Sign the intermediate CA

In the same terminal, once for each request, because the signer alone decides what the intermediate CA may do: a request that asks for anything (an
extension, `CA:TRUE`, any attribute) is refused, as is one that is not the request you were told of. It signs for 90 days: TLS server certificates only
(`serverAuth`), only for names under `ZONE`, no IP address, no URI, no e-mail address, no further CA (`pathlen:0`). It writes the certificate
and keeps a copy in `signed` on both media, so that the same key is never signed twice, whichever medium you use: a copied key would get a longer
life. You then have `intermediate.crt` to carry back with `root.crt`. Set `ZONE`, `ROOT_DIR` and `COPY_DIR` to the two media's folders, `CSR_FILE`,
`OUT_FILE` (by default next to `root.crt`, in the folder of *Make the root CA*), and `REQUEST_SHA256` to the value you were told.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
ZONE="k8s.example.com"
ROOT_DIR="/media/one"
COPY_DIR="/media/two"
CSR_FILE="$HOME/intermediate.csr"
OUT_FILE="$HOME/vks-acme-ca/intermediate.crt"
REQUEST_SHA256=""
DAYS="90"

LIMITS="permitted;DNS:$ZONE,permitted;URI:.invalid,permitted;email:.invalid,excluded;IP:0.0.0.0/0.0.0.0,excluded;IP:0:0:0:0:0:0:0:0/0:0:0:0:0:0:0:0"
vks_limits() { printf '%s\n' "X509v3BasicConstraints:critical" "CA:TRUE,pathlen:$1" "X509v3KeyUsage:critical" "CertificateSign,CRLSign"; if [ "$1" = 0 ]; then printf '%s\n' "X509v3ExtendedKeyUsage:" "TLSWebServerAuthentication"; fi; printf '%s\n' "X509v3NameConstraints:critical" "Permitted:" "DNS:$ZONE" "URI:.invalid" "email:.invalid" "Excluded:" "IP:0.0.0.0/0.0.0.0" "IP:0:0:0:0:0:0:0:0/0:0:0:0:0:0:0:0"; }
vks_has() { openssl x509 -in "$1" -noout -ext basicConstraints,keyUsage,extendedKeyUsage,nameConstraints | tr -d ' \r'; }
vks_hash() { openssl pkey -pubin -outform DER | openssl dgst -sha256 -r | cut -c1-64; }
vks_mount() { df -P "$1" | sed -n '2s/.*[0-9]% *//p'; }
vks_text() { openssl req -in "$WORK/csr" -noout "$@" </dev/null; }
KEPT="$ROOT_DIR/signed/$REQUEST_SHA256.crt"
KEPT_COPY="$COPY_DIR/signed/$REQUEST_SHA256.crt"
vks_whole() { if [ -e "$1" ] && [ "$(openssl x509 -in "$1" -noout -pubkey </dev/null | vks_hash)" != "$REQUEST_SHA256" ]; then echo "damaged: $1"; return 1; fi; }
vks_keep() {
  if [ -e "$2" ]; then
    cmp "$1" "$2"
  else
    mkdir -p "${2%/*}" && command cp "$1" "$2.new" && sync && cmp "$1" "$2.new" && mv -f "$2.new" "$2" && sync
  fi
}
WORK=""
case "$(openssl verify -help 2>&1)" in
  *-no-CAstore*) OSSL=ok ;;
  *) OSSL=old ;;
esac
if [ "$OSSL" != ok ]; then
  echo "FAILED: this openssl is $(openssl version); it needs OpenSSL 3 or later (Prerequisites)"
elif ! command -v cmp >/dev/null 2>&1; then
  echo "MISSING: cmp (diffutils; PREREQS.md)"
elif ! printf '%s\n' "$REQUEST_SHA256" | grep -E '^[0-9a-f]{64}$' >/dev/null; then
  echo "FAILED: set REQUEST_SHA256 to the 64 characters the CA administrator told you"
elif [ ! -s "$ROOT_DIR/root.crt" ] || [ ! -s "$ROOT_DIR/root.key" ]; then
  echo "FAILED: there is no root CA in $ROOT_DIR"
elif [ "$ROOT_DIR" -ef "$COPY_DIR" ] || ! cmp "$ROOT_DIR/root.crt" "$COPY_DIR/root.crt"; then
  echo "FAILED: COPY_DIR must be the other medium, with the same root.crt: the record of what was signed is kept on both"
elif ! FS_ROOT="$(vks_mount "$ROOT_DIR")" || ! FS_COPY="$(vks_mount "$COPY_DIR")" || [ -z "$FS_ROOT" ] || [ -z "$FS_COPY" ] || [ "$FS_ROOT" = "$FS_COPY" ]; then
  echo "FAILED: $ROOT_DIR and $COPY_DIR must be on two file systems: two media"
elif [ "$(vks_has "$ROOT_DIR/root.crt")" != "$(vks_limits 1)" ]; then
  echo "FAILED: the root CA in $ROOT_DIR does not have the limits of this guide for the zone $ZONE"
elif ! openssl x509 -in "$ROOT_DIR/root.crt" -noout -checkend "$((DAYS * 86400 + 86400))" >/dev/null; then
  echo "FAILED: the root CA ends before an intermediate CA of $DAYS days"
elif [ ! -d "${OUT_FILE%/*}" ]; then
  echo "FAILED: the folder of $OUT_FILE is not there: set OUT_FILE to a file in a folder you have; nothing was signed"
elif [ -e "$OUT_FILE" ]; then
  echo "FAILED: $OUT_FILE is there already; it was not replaced"
elif ! vks_whole "$KEPT" || ! vks_whole "$KEPT_COPY"; then
  echo "FAILED: a record of this request is damaged: the file above; nothing was signed"
elif [ -e "$KEPT" ] || [ -e "$KEPT_COPY" ]; then
  if [ ! -e "$KEPT" ]; then FROM="$KEPT_COPY"; else FROM="$KEPT"; fi
  if vks_keep "$FROM" "$KEPT" && vks_keep "$FROM" "$KEPT_COPY" && command cp "$FROM" "$OUT_FILE"; then echo "kept: this request was signed before; $OUT_FILE is that certificate"; else echo "FAILED: the two records of this request differ, or a file was not written (read the error above)"; fi
elif ! WORK="$(mktemp -d)" || ! command cp "$CSR_FILE" "$WORK/csr"; then
  echo "FAILED: the request $CSR_FILE could not be read"
elif [ "$(grep -c '^-----BEGIN' "$WORK/csr")" != 1 ] || ! vks_text -verify 2>&1 | grep -Fx 'Certificate request self-signature verify OK'; then
  echo "FAILED: $CSR_FILE is not one request that its own key signed"
elif [ "$(vks_text -pubkey | vks_hash)" != "$REQUEST_SHA256" ]; then
  echo "FAILED: $CSR_FILE is not the request with REQUEST_SHA256: nothing was signed"
elif ! vks_text -text | awk '/^ *Attributes:/ {a = 1; next} a == 1 {a = 2; if ($0 ~ /^ *[(]none[)]$/) n = 1} /X509v3|CA:TRUE/ {x = 1} END {exit (n == 1 && x != 1) ? 0 : 1}'; then
  echo "FAILED: the request asks for extensions or attributes; the signer alone sets them: nothing was signed"
elif ! vks_text -text | grep -F 'NIST CURVE: P-256' >/dev/null; then
  echo "FAILED: the request's key is not an EC P-256 key"
elif ! vks_text -subject -nameopt RFC2253 | grep -Ex 'subject=CN=[a-z0-9.-]+ intermediate CA [0-9-]+' >/dev/null; then
  echo "FAILED: the request's name is not a name of this guide: $(vks_text -subject -nameopt RFC2253)"
elif ! printf '%s\n' "[i]" "basicConstraints=critical,CA:TRUE,pathlen:0" "keyUsage=critical,keyCertSign,cRLSign" "extendedKeyUsage=serverAuth" "nameConstraints=critical,$LIMITS" "subjectKeyIdentifier=hash" "authorityKeyIdentifier=keyid" > "$WORK/ext"; then
  echo "FAILED: the extension file was not written"
elif ! printf '%s\n' "$ROOT_PASS" | (ulimit -c 0; openssl x509 -req -in "$WORK/csr" -CA "$ROOT_DIR/root.crt" -CAkey "$ROOT_DIR/root.key" -passin stdin -set_serial "0x$(openssl rand -hex 8)" -days "$DAYS" -sha256 -extfile "$WORK/ext" -extensions i -out "$WORK/crt"); then
  echo "FAILED: the intermediate CA was not signed (read the error above; a wrong passphrase shows as bad decrypt)"
elif [ "$(vks_has "$WORK/crt")" != "$(vks_limits 0)" ] || [ "$(openssl x509 -in "$WORK/crt" -noout -pubkey | vks_hash)" != "$REQUEST_SHA256" ] || ! openssl verify -no-CApath -no-CAstore -CAfile "$ROOT_DIR/root.crt" "$WORK/crt" >/dev/null; then
  echo "FAILED: the certificate is not the one of this guide; it was not kept"
elif ! vks_keep "$WORK/crt" "$KEPT" || ! vks_keep "$WORK/crt" "$KEPT_COPY" || ! command cp "$KEPT" "$OUT_FILE"; then
  echo "FAILED: the certificate was not written to both media and $OUT_FILE (read the error above): type the passphrase and run this block again"
else
  openssl x509 -in "$OUT_FILE" -noout -subject -enddate
  openssl x509 -in "$OUT_FILE" -noout -ext basicConstraints,extendedKeyUsage,nameConstraints
  echo "ok: $OUT_FILE is the intermediate CA"
fi
if [ -n "$WORK" ]; then rm -rf "${WORK:?}"; fi
unset ROOT_PASS
```

</details>

**Expect:** `Certificate request self-signature verify OK`, `Certificate request self-signature ok`, `subject=…`, `notAfter=` 90 days from now,
`CA:TRUE, pathlen:0`, `TLS Web Server Authentication`, under `Permitted:` `DNS:k8s.example.com`, `URI:.invalid`, `email:.invalid`, under `Excluded:` the
two `IP:` lines, and `ok: … is the intermediate CA`. A request that was signed before: `kept: …`, and `OUT_FILE` is that certificate. Take
`OUT_FILE` and `root.crt` to the CA server, and unplug both media.

**If not:**
- `FAILED: … is not the request with REQUEST_SHA256`: the file or the value is another one. Do not sign: ask the CA administrator again.
- `FAILED: the request asks for extensions …`: it was not made by this guide's block.
- `FAILED: the intermediate CA was not signed`: type the passphrase again (the line above: this block forgets it each time), then run the block again.
- `FAILED: … must be on two file systems`: both folders are on one mounted file system: set `COPY_DIR` to the other medium (the block compares mounts: it
  takes two partitions of one stick for two media).
- `FAILED: COPY_DIR must be …`: plug in the other medium; if it is lost, make a new one first ([Replace a lost medium](#replace-a-lost-medium)), which
  also copies the records.
- `FAILED: … is there already; it was not replaced`: move that file away (for step 9, the intermediate CA of an earlier time), or set `OUT_FILE`
  to a new one.
- `FAILED: the folder of … is not there`: set `OUT_FILE` to a file in a folder you have.
- `FAILED: a record of this request is damaged`: a file that does not hold the key of its name, for example of a medium that was pulled out while it
  was written. Remove that file only if the other medium has a good record of the same name; then run the block again, which copies it. If neither is
  good: a new request and a new key.
- `FAILED: the two records … differ`: two certificates for one key: somebody signed it twice. Use neither: a new request (*Make the intermediate CA's
  key and request*) and a new key.
- Interrupted: close the terminal, it still has the passphrase; then begin with the line that asks for it.
- `FAILED: there is no root CA in …` or `… does not have the limits …`: another medium, or `ZONE` is wrong.
- `FAILED: the root CA ends before …`: a new root CA first (step 9, *To replace the root CA*).

### Send the certificates to the CA server

Run this on your machine (laptop or jump box) when you have `root.crt` and `intermediate.crt` from the root CA's owner, for step 4 and again for step 9:
it copies them (for step 9 `intermediate.crt` is enough) to the folder of a user that may log in to the CA server (not root) and replaces files of the same name there. Nothing is checked yet. You then have the files for the next block.
Set `CA_SERVER` as above, `FROM_DIR` to the folder that holds `root.crt` and `intermediate.crt` (the folder of *Make the root CA*), and `TO_DIR` to that user's home folder. On Windows, run it in WSL.

**Linux, macOS, WSL (bash or zsh):**

```sh
CA_SERVER="admin@192.0.2.10"
FROM_DIR="$HOME/vks-acme-ca"
TO_DIR="/home/admin"

if [ ! -s "$FROM_DIR/intermediate.crt" ]; then
  echo "FAILED: $FROM_DIR must hold intermediate.crt; nothing was copied"
elif [ ! -s "$FROM_DIR/root.crt" ]; then
  if scp "$FROM_DIR/intermediate.crt" "$CA_SERVER:$TO_DIR/"; then echo "ok: intermediate.crt is in $TO_DIR on $CA_SERVER (there is no root.crt in $FROM_DIR: step 4 needs it, step 9 does not)"; else echo "FAILED: the certificate was not copied (read the error above)"; fi
elif ! scp "$FROM_DIR/root.crt" "$FROM_DIR/intermediate.crt" "$CA_SERVER:$TO_DIR/"; then
  echo "FAILED: the certificates were not copied (read the error above)"
else
  echo "ok: root.crt and intermediate.crt are in $TO_DIR on $CA_SERVER"
fi
```

**Expect:** `ok: root.crt and intermediate.crt are in /home/admin on admin@192.0.2.10`, or `ok: intermediate.crt is in …` when there is no `root.crt`.

**If not:**
- `FAILED: … must hold intermediate.crt`: correct `FROM_DIR`.
- `FAILED: the certificates were not copied` or `FAILED: the certificate was not copied`: `CA_SERVER` or `TO_DIR` is wrong, or port 22 is closed. After a
  `Bad SSH2 cipher spec` (Photon OS 5): run [Photon OS 5](PREREQS.md#photon-os-5)'s line again.

### Put the signed certificate in root's folder

Run this on the CA server when the root CA's owner's `root.crt` and `intermediate.crt` are there in `FROM_DIR`, for step 4 and again for step 9: those
blocks read them from a folder that nobody else can write to, so that the file that was checked is the file that is used. It takes
`intermediate.crt`, and `root.crt` when it is there, only if each holds one certificate in PEM form and nothing else (line ends of Windows are taken out), and replaces the ones of an earlier run. It does
not judge them: steps 4 and 9 do. Set `FROM_DIR` to the folder the files are in.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
FROM_DIR="/home/admin"
TO_DIR="/root"

vks_take() {
  if [ ! -f "$FROM_DIR/$1" ]; then
    echo "FAILED: $FROM_DIR/$1 is not there, or is not a file"
  elif ! (umask 077; rm -f "${TO_DIR:?}/$1.new"; timeout 20 head -c 65536 "$FROM_DIR/$1" | tr -d '\r' > "$TO_DIR/$1.new"); then
    rm -f "${TO_DIR:?}/$1.new"
    echo "FAILED: $TO_DIR/$1.new was not written (read the error above)"
  elif [ ! -s "$TO_DIR/$1.new" ] || ! openssl x509 -in "$TO_DIR/$1.new" | cmp - "$TO_DIR/$1.new"; then
    rm -f "${TO_DIR:?}/$1.new"
    echo "FAILED: $FROM_DIR/$1 does not hold one certificate, and nothing else"
  elif ! mv -f "$TO_DIR/$1.new" "$TO_DIR/$1"; then
    echo "FAILED: $TO_DIR/$1 was not written (read the error above)"
  else
    openssl x509 -in "$TO_DIR/$1" -noout -subject -enddate
    echo "ok: $TO_DIR/$1"
  fi
}
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! command -v cmp >/dev/null 2>&1; then
  echo "MISSING: cmp (diffutils; PREREQS.md)"
else
  if [ -e "$FROM_DIR/root.crt" ]; then vks_take root.crt; fi
  vks_take intermediate.crt
fi
```

</details>

**Expect:** for each file `subject=…`, `notAfter=…` and `ok: /root/…`; for step 4 both, for step 9 `intermediate.crt` is enough.

**If not:**
- `FAILED: … is not there, or is not a file`: correct `FROM_DIR`.
- `FAILED: … does not hold one certificate, and nothing else`: another file, a chain, or text around it: ask the root CA's owner for the one that *Sign the intermediate
  CA* wrote.
- The terminal closed while this ran: run it again.

### Replace a lost medium

Run this on the root CA's owner's machine when one of the two media is lost or broken, before anything is signed again: a new medium with the root CA
alone does not know what was signed. It copies `root.key` (encrypted), `root.crt` and every record in `signed` from the medium that is left to a new
one on another file system, compares each copy, and replaces nothing there; a record that does not hold the key of its name stops it. You then have two
media that both know every signed request. Whoever finds the lost medium has the encrypted key: only the passphrase protects it. Set `LEFT_DIR` to the
medium that is left and `NEW_DIR` to the new one; from then on they are `ROOT_DIR` and `COPY_DIR` of *Sign the intermediate CA*.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
LEFT_DIR="/media/one"
NEW_DIR="/media/three"

MOUNTS="/proc/mounts"
vks_mount() { df -P "$1" | sed -n '2s/.*[0-9]% *//p'; }
vks_here() { for X in / "$HOME" /tmp /run; do if [ -d "$X" ]; then vks_mount "$X"; fi; done; }
vks_memory() { if [ -r "$MOUNTS" ]; then for X in "$@"; do AT="$X" awk '$2 == ENVIRON["AT"] {k = $3} END {if (k ~ /^(tmpfs|ramfs|devtmpfs)$/) print ENVIRON["AT"]}' "$MOUNTS"; done; fi; }
vks_hash() { openssl pkey -pubin -outform DER | openssl dgst -sha256 -r | cut -c1-64; }
vks_copy() {
  if [ -e "$2" ]; then
    cmp "$1" "$2"
  else
    (umask 077; command cp "$1" "$2.new") && sync && cmp "$1" "$2.new" && mv -f "$2.new" "$2" && sync
  fi
}
vks_records() {
  while IFS= read -r X; do
    if [ -z "$X" ]; then continue; fi
    NAME="${X##*/}"
    if [ "$(openssl x509 -in "$X" -noout -pubkey </dev/null | vks_hash)" != "${NAME%.crt}" ]; then echo "damaged: $X"; exit 1; fi
    vks_copy "$X" "$NEW_DIR/signed/$NAME" </dev/null || exit 1
  done
}
LIST=""
if ! command -v cmp >/dev/null 2>&1; then
  echo "MISSING: cmp (diffutils; PREREQS.md)"
elif [ ! -s "$LEFT_DIR/root.key" ] || [ ! -s "$LEFT_DIR/root.crt" ]; then
  echo "FAILED: there is no root CA in $LEFT_DIR"
elif [ ! -d "$NEW_DIR" ]; then
  echo "FAILED: $NEW_DIR must be a folder that is there"
elif ! FS_LEFT="$(vks_mount "$LEFT_DIR")" || ! FS_NEW="$(vks_mount "$NEW_DIR")" || [ -z "$FS_LEFT" ] || [ -z "$FS_NEW" ] || [ "$FS_LEFT" = "$FS_NEW" ]; then
  echo "FAILED: $LEFT_DIR and $NEW_DIR must be on two file systems"
elif ! HERE="$(vks_here)" || [ -z "$HERE" ] || printf '%s\n' "$HERE" | grep -Fx -e "$FS_LEFT" -e "$FS_NEW"; then
  echo "FAILED: $LEFT_DIR or $NEW_DIR is on this machine's own disk or memory (above), not on a medium: mount it first"
elif ! MEMORY="$(vks_memory "$FS_LEFT" "$FS_NEW")" || [ -n "$MEMORY" ]; then
  echo "FAILED: $LEFT_DIR or $NEW_DIR is in memory, which is gone when the machine is turned off, or the file systems could not be read: $MEMORY"
elif [ -e "$LEFT_DIR/signed" ] && ! LIST="$(find "$LEFT_DIR/signed" -type f -name '*.crt')"; then
  echo "FAILED: the records in $LEFT_DIR/signed could not be read"
elif ! vks_copy "$LEFT_DIR/root.key" "$NEW_DIR/root.key" || ! vks_copy "$LEFT_DIR/root.crt" "$NEW_DIR/root.crt" || ! mkdir -p "$NEW_DIR/signed"; then
  echo "FAILED: the root CA was not copied, or another one is in $NEW_DIR (read the error above)"
elif ! printf '%s\n' "$LIST" | (vks_records); then
  echo "FAILED: a record of $LEFT_DIR/signed is damaged or was not copied (above): sign nothing with $NEW_DIR"
else
  echo "ok: $NEW_DIR holds the root CA and $(printf '%s\n' "$LIST" | grep -c .) records of what was signed"
fi
```

</details>

**Expect:** `ok: /media/three holds the root CA and … records of what was signed`: as many as you signed requests (a medium without the folder `signed`
counts 0). Then eject both, plug them in again and run the block again: the same `ok:` is the proof.

**If not:**
- `FAILED: … must be on two file systems`: the new folder is not on another medium.
- `… on this machine's own disk or memory (above) …`: no medium is mounted in one of the two folders: mount it, or set the folder to where it is mounted. Two
  partitions of one stick are not two media, and the block cannot see it.
- `… is in memory, which is gone …`: use a medium.
- `FAILED: the root CA was not copied, or another one is in …`: the new medium is full or holds another root CA: use an empty one.
- `damaged: …`: a record that does not hold the key of its name. Sign nothing with that key again: use a new request for the next signature. If you
  still have that certificate (the CA server has the one in use as `/etc/step-ca/certs/intermediate_ca.crt`), put it in the record's place and run the
  block again.

## 3. Install step-ca

Run this once on the CA server, after step 2, and again with other version and SHA-256 values for an upgrade: only the pinned programs may run here. It
takes step-ca and its command line `step` from their release archives and installs them only when the archive is the pinned one; it makes the
system user `step`, the CA's folders and the systemd unit, after `systemd-analyze` has checked the unit's text. Both archives are downloaded and checked
before any program is replaced; an upgrade replaces the unit last, so one that fails leaves the old unit. The unit's text: user `step`, the one right to listen on a port below 1024,
`/var/lib/step-ca` as the one folder to write, TXT records from `DNS_IP` alone (`--resolver`), and `--acme-strict-fqdn`. It starts nothing and stops
nothing. You then have the program for step 4. Set `DNS_IP` as in step 1.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
DNS_IP="192.0.2.10"
STEP_DIR="/etc/step-ca"
STATE_DIR="/var/lib/step-ca"
BIN_DIR="/usr/local/bin"
UNIT="/etc/systemd/system/step-ca.service"
STEP_CA_VERSION="0.30.2"
STEP_CA_SHA256_AMD64="126615795bafe3f2d3f890e2d628fa6e2857315fb48d0671d34b23047cc37d73"
STEP_CA_SHA256_ARM64="43f79d1b0b8cab9895dbadd46b0a014006f682a6b1341e1fadf0be31d4b9f4b4"
STEP_VERSION="0.31.0"
STEP_SHA256_AMD64="a7e13726efa8782f3d5459174dacf602ab3514b9431f2d42a6a75950b7685e5f"
STEP_SHA256_ARM64="9937964c7d47de47a511cd775bd07101b8ee9854db210abd402c69093f0a6fd4"

MARK="# ACME-CA.md step 3"
vks_get() {
  if ! curl -fL --connect-timeout 20 --speed-time 60 -sS -o "$D/$1.tgz" "$2" </dev/null; then
    echo "FAILED: $2 was not downloaded (read the error above)"
  elif [ "$(sha256sum "$D/$1.tgz" | cut -c1-64)" != "$3" ]; then
    echo "FAILED: $2 is not the pinned archive"
  elif ! MEMBERS="$(tar -tzf "$D/$1.tgz")" || ! MEMBER="$(printf '%s\n' "$MEMBERS" | grep -E "(^|/)$1\$")" || [ "$(printf '%s\n' "$MEMBER" | grep -c .)" != 1 ]; then
    echo "FAILED: the archive does not hold one $1"
  elif ! mkdir "$D/$1" || ! tar -xzf "$D/$1.tgz" -C "$D/$1" --no-same-owner -- "$MEMBER" || [ -L "$D/$1/$MEMBER" ] || [ ! -f "$D/$1/$MEMBER" ]; then
    echo "FAILED: $1 was not unpacked (read the error above)"
  elif ! command cp "$D/$1/$MEMBER" "$BIN_DIR/$1.new" || ! cmp "$D/$1/$MEMBER" "$BIN_DIR/$1.new" || ! chown root:root "$BIN_DIR/$1.new" || ! chmod 755 "$BIN_DIR/$1.new"; then
    rm -f "${BIN_DIR:?}/$1.new"
    echo "FAILED: $BIN_DIR/$1.new was not written (read the error above)"
  else
    case "$("$BIN_DIR/$1.new" version </dev/null 2>&1)" in
      *"$4"*) GOT="$GOT $1" ;;
      *) rm -f "${BIN_DIR:?}/$1.new"; echo "FAILED: the $1 in the archive is not $4" ;;
    esac
  fi
}
vks_place() { if mv -f "$BIN_DIR/$1.new" "$BIN_DIR/$1"; then echo "installed: $2"; else echo "FAILED: $BIN_DIR/$1 was not replaced (read the error above)"; return 1; fi; }
vks_unit() {
  printf '%s\n' "$MARK" "[Unit]" "Description=step-ca, the ACME CA" "Wants=network-online.target" "After=network-online.target named.service" "StartLimitIntervalSec=0" "" \
    "[Service]" "Type=simple" "User=step" "Group=step" "UMask=0077" "ExecStart=$BIN_DIR/step-ca --resolver $DNS_IP:53 --acme-strict-fqdn $STEP_DIR/config/ca.json" "Restart=on-failure" "RestartSec=5" \
    "AmbientCapabilities=CAP_NET_BIND_SERVICE" "CapabilityBoundingSet=CAP_NET_BIND_SERVICE" "NoNewPrivileges=yes" "LimitCORE=1" "ProtectSystem=strict" "ReadOnlyPaths=$STEP_DIR" "ReadWritePaths=$STATE_DIR" "ProtectHome=yes" "PrivateTmp=yes" "PrivateDevices=yes" \
    "ProtectKernelTunables=yes" "ProtectKernelModules=yes" "ProtectKernelLogs=yes" "ProtectControlGroups=yes" "ProtectClock=yes" "ProtectHostname=yes" "RestrictNamespaces=yes" "RestrictRealtime=yes" "RestrictSUIDSGID=yes" "LockPersonality=yes" "MemoryDenyWriteExecute=yes" "SystemCallArchitectures=native" "SystemCallFilter=@system-service" "SystemCallErrorNumber=EPERM" "RestrictAddressFamilies=AF_INET AF_INET6 AF_UNIX" "" \
    "[Install]" "WantedBy=multi-user.target"
}
vks_write() { rm -f "${UNIT:?}.new" && vks_unit > "$UNIT.new" && chmod 644 "$UNIT.new" && mv -f "$UNIT.new" "$UNIT" && vks_unit | cmp - "$UNIT"; }
vks_dir() { mkdir -p "$1" && chown "$2" "$1" && chmod u-s,g-s,o-t "$1" && chmod "$3" "$1" && [ "$(stat -c '%U:%G %a' "$1")" = "$2 $3" ]; }
case "$(uname -m)" in
  x86_64) ARCH=amd64; SHA_CA="$STEP_CA_SHA256_AMD64"; SHA_CLI="$STEP_SHA256_AMD64" ;;
  aarch64) ARCH=arm64; SHA_CA="$STEP_CA_SHA256_ARM64"; SHA_CLI="$STEP_SHA256_ARM64" ;;
  *) ARCH="" ;;
esac
MP=none
if [ -e "$STATE_DIR" ]; then MP="$(awk -v p="$STATE_DIR" '$5 == p {f = 1} END {if (f) print "mount"; else print "none"}' /proc/self/mountinfo)" || MP=FAILED; fi
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! command -v cmp >/dev/null 2>&1; then
  echo "MISSING: cmp (diffutils; PREREQS.md)"
elif [ -z "$ARCH" ]; then
  echo "FAILED: the processor is $(uname -m): this block knows x86_64 and aarch64"
elif ! printf '%s\n' "$DNS_IP" | grep -E '^[0-9]{1,3}([.][0-9]{1,3}){3}$' >/dev/null; then
  echo "FAILED: DNS_IP is not an IPv4 address"
elif [ -e "$UNIT" ] && ! grep -Fx "$MARK" "$UNIT" >/dev/null; then
  echo "FAILED: $UNIT is there and not from this block; nothing was changed"
elif [ ! -e "$UNIT" ] && systemctl cat step-ca </dev/null >/dev/null 2>&1; then
  echo "FAILED: this server has another step-ca service; nothing was changed"
elif [ ! -e "$UNIT" ] && { command -v step-ca || command -v step; }; then
  echo "FAILED: the program above is on this server already, and not from this block; nothing was changed"
elif USER_LINE="$(getent passwd step)" && [ "$(printf '%s\n' "$USER_LINE" | cut -d: -f6)" != "$STATE_DIR" ]; then
  echo "FAILED: there is a user step that is not this CA's; nothing was changed"
elif [ -L "$STEP_DIR" ] || [ -L "$STATE_DIR" ]; then
  echo "FAILED: $STEP_DIR or $STATE_DIR is a link: remove the link and move the folder itself to that place; nothing was changed"
elif [ "$MP" != mount ] && [ "$MP" != none ]; then
  echo "FAILED: /proc/self/mountinfo could not be read; nothing was changed"
elif [ -e "$STATE_DIR" ] && { [ "$MP" = mount ] || [ "$(stat -c %d "$STATE_DIR")" != "$(stat -c %d "${STATE_DIR%/*}")" ]; }; then
  echo "FAILED: $STATE_DIR is another file system than ${STATE_DIR%/*}, or a mount of its own: Restore the database (step 11) could not work; nothing was changed"
elif ! D="$(mktemp -d)"; then
  echo "FAILED: no temporary folder"
elif ! command -v systemd-analyze >/dev/null 2>&1; then
  rm -rf "${D:?}"
  echo "FAILED: there is no systemd-analyze on this server; nothing was changed"
elif ! vks_unit | sed "s#^ExecStart=$BIN_DIR/step-ca #ExecStart=/bin/sh #" > "$D/step-ca.service" || ! grep -F 'ExecStart=/bin/sh ' "$D/step-ca.service" >/dev/null; then
  rm -rf "${D:?}"
  echo "FAILED: the unit could not be written to a temporary folder; nothing was changed"
elif ! OUT="$(systemd-analyze verify --man=no "$D/step-ca.service" </dev/null 2>&1)" && [ -z "$OUT" ]; then
  rm -rf "${D:?}"
  echo "FAILED: systemd could not check the unit; nothing was changed"
elif printf '%s\n' "$OUT" | grep -F step-ca.service; then
  rm -rf "${D:?}"
  echo "FAILED: systemd has something to say about the unit (above); nothing was changed"
elif [ ! -e "$UNIT" ] && ! vks_write; then
  rm -rf "${D:?}"
  echo "FAILED: $UNIT was not written (read the error above)"
else
  GOT=""
  vks_get step-ca "https://github.com/smallstep/certificates/releases/download/v$STEP_CA_VERSION/step-ca_linux_${STEP_CA_VERSION}_$ARCH.tar.gz" "$SHA_CA" "Smallstep CA/$STEP_CA_VERSION "
  if [ "$GOT" = " step-ca" ]; then
    vks_get step "https://github.com/smallstep/cli/releases/download/v$STEP_VERSION/step_linux_${STEP_VERSION}_$ARCH.tar.gz" "$SHA_CLI" "Smallstep CLI/$STEP_VERSION "
  fi
  rm -rf "${D:?}"
  if [ "$GOT" != " step-ca step" ]; then
    rm -f "${BIN_DIR:?}/step-ca.new" "${BIN_DIR:?}/step.new"
    echo "FAILED: the programs were not installed, neither of the two (read the lines above)"
  elif ! vks_place step-ca "Smallstep CA/$STEP_CA_VERSION" || ! vks_place step "Smallstep CLI/$STEP_VERSION"; then
    echo "FAILED: a program was not replaced (above): correct it and run the block again"
  elif ! getent passwd step >/dev/null && ! useradd --system --user-group --home-dir "$STATE_DIR" --no-create-home --shell /usr/sbin/nologin step </dev/null; then
    echo "FAILED: the user step was not made (read the error above)"
  elif ! vks_dir "$STEP_DIR" root:step 750 || ! vks_dir "$STEP_DIR/config" root:step 750 || ! vks_dir "$STEP_DIR/certs" root:step 755 || ! vks_dir "$STEP_DIR/secrets" root:step 750 || ! vks_dir "$STATE_DIR" step:step 750; then
    echo "FAILED: a folder of the CA does not have the owner and mode of this guide"
  elif ! vks_write; then
    echo "FAILED: $UNIT was not written (read the error above)"
  elif ! systemctl daemon-reload </dev/null; then
    echo "FAILED: systemd did not read the unit (read the error above)"
  else
    echo "ok: step-ca $STEP_CA_VERSION and step $STEP_VERSION are installed; nothing was started"
  fi
fi
```

</details>

**Expect:** `installed: Smallstep CA/0.30.2`, `installed: Smallstep CLI/0.31.0` and `ok: step-ca 0.30.2 and step 0.31.0 are installed; nothing was started`.

**If not:**
- `FAILED: … is not the pinned archive`: something between this server and GitHub changed the file: do not install it. Neither program was installed or
  replaced.
- `FAILED: a program was not replaced`: correct the line above it and run the block again: step-ca may be the new version and `step` still the old one.
- `FAILED: … was not downloaded` or `… was not written`: no space, no way to GitHub, or `/usr/local` is read-only. Correct it and run the block again: it
  goes on from there.
- `FAILED: … another step-ca service`, `… the program above …` or `… a user step …`: use a new server.
- `FAILED: … is a link`: remove the link and move the folder it points to to that place, then run the block again.
- `FAILED: … is another file system than /var/lib, or a mount of its own`: take that mount away.
- `FAILED: systemd has something to say …`: the lines above it name a line of the unit. Lines about other units are not judged.
- After an upgrade: run step 5, which restarts step-ca, then step 6.

## 4. Put the intermediate CA and ca.json in place

Run this once, after step 3, with `root.crt` and `intermediate.crt` from the root CA's owner on this server, because step-ca also starts with a
certificate that is not its key's, has no limits, or ends tomorrow: this block refuses these. It takes the certificate only when its public key is
the one of the key made in step 2, the root CA with `ROOT_SHA256` signed it, its limits are exactly the guide's for `ZONE`, it was issued for at most 90
days, and 60 or more of them are left. It then puts the root certificate, the intermediate CA, `ca.json` and, last, the key in place (owner `root`, group `step`, nobody else). Every
limit of the CA is in `ca.json`: one address, one ACME provisioner, the dns-01 challenge only, TLS server certificates of at most 30 days, names one
label under the zone. It replaces no key, and starts nothing. Where the key is in place already it writes `root_ca.crt` or `ca.json` only when that one cannot be used: empty, cut or not there, or a root certificate that did not sign the intermediate CA in place; it keeps what was there as `.broken`. A `ca.json` that is JSON with an address and a provisioner is never written again. Never run `step ca init` on this server: it makes another provisioner and a root key. You
then have the CA for step 5. Set the values of step 1, and `ROOT_SHA256` to the value the root CA's owner told you.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
CA_NAME="ca.k8s.example.com"
CA_IP="192.0.2.10"
ZONE="k8s.example.com"
ROOT_SHA256=""
ROOT_FILE="/root/root.crt"
INT_FILE="/root/intermediate.crt"
STEP_DIR="/etc/step-ca"
DB_DIR="/var/lib/step-ca/db"
MAX_HOURS="720"

LEAF='{"subject": {{ toJson .Subject }}, "sans": {{ toJson .SANs }}, {{- if typeIs "*rsa.PublicKey" .Insecure.CR.PublicKey }}"keyUsage": ["keyEncipherment", "digitalSignature"],{{- else }}"keyUsage": ["digitalSignature"],{{- end }}"extKeyUsage": ["serverAuth"]}'
NEXT="$STEP_DIR/next"
KEY="$STEP_DIR/secrets/intermediate_ca_key"
vks_limits() { printf '%s\n' "X509v3BasicConstraints:critical" "CA:TRUE,pathlen:$1" "X509v3KeyUsage:critical" "CertificateSign,CRLSign"; if [ "$1" = 0 ]; then printf '%s\n' "X509v3ExtendedKeyUsage:" "TLSWebServerAuthentication"; fi; printf '%s\n' "X509v3NameConstraints:critical" "Permitted:" "DNS:$ZONE" "URI:.invalid" "email:.invalid" "Excluded:" "IP:0.0.0.0/0.0.0.0" "IP:0:0:0:0:0:0:0:0/0:0:0:0:0:0:0:0"; }
vks_has() { openssl x509 -in "$1" -noout -ext basicConstraints,keyUsage,extendedKeyUsage,nameConstraints | tr -d ' \r'; }
vks_hash() { openssl pkey -pubin -outform DER | openssl dgst -sha256 -r | cut -c1-64; }
vks_keyhash() { openssl pkey -in "$1" -pubout </dev/null | vks_hash; }
vks_crthash() { openssl x509 -in "$1" -noout -pubkey | vks_hash; }
vks_one() { [ "$(grep -c '^-----BEGIN' "$1")" = 1 ] && [ "$(grep -c '^-----BEGIN CERTIFICATE-----$' "$1")" = 1 ]; }
vks_left() { openssl x509 -in "$1" -noout -checkend "$(($2 * 86400))" >/dev/null; }
vks_issued() { FROM="$(date -u -d "$(openssl x509 -in "$1" -noout -startdate | cut -d= -f2)" +%s)" && TILL="$(date -u -d "$(openssl x509 -in "$1" -noout -enddate | cut -d= -f2)" +%s)" && [ "$TILL" -gt "$FROM" ] && [ "$((TILL - FROM))" -le "$(($2 * 86400))" ]; }
vks_json() {
  jq -n --arg n "$CA_NAME" --arg a "$CA_IP:443" --arg z "*.$ZONE" --arg d "$STEP_DIR" --arg b "$DB_DIR" --arg m "${MAX_HOURS}h" --arg t "$LEAF" '{
    root: "\($d)/certs/root_ca.crt", crt: "\($d)/certs/intermediate_ca.crt", key: "\($d)/secrets/intermediate_ca_key",
    address: $a, insecureAddress: "", dnsNames: [$n], logger: {format: "json"}, db: {type: "badgerv2", dataSource: $b},
    authority: {
      provisioners: [{type: "ACME", name: "acme", challenges: ["dns-01"], options: {x509: {template: $t}},
        claims: {maxTLSCertDuration: $m, defaultTLSCertDuration: $m, disableRenewal: true, allowRenewalAfterExpiry: false}}],
      policy: {x509: {allow: {dns: [$z]}}}}}'
}
vks_crt() { [ -s "$1" ] && openssl x509 -in "$1" -noout 2>/dev/null; }
vks_signed() { openssl verify -no_check_time -no-CApath -no-CAstore -CAfile "$1" "$2" >/dev/null 2>&1; }
vks_root() { vks_crt "$STEP_DIR/certs/root_ca.crt" && { ! vks_crt "$STEP_DIR/certs/intermediate_ca.crt" || vks_signed "$STEP_DIR/certs/root_ca.crt" "$STEP_DIR/certs/intermediate_ca.crt"; }; }
vks_settings() { [ -s "$STEP_DIR/config/ca.json" ] && jq -e 'type == "object" and (.address | type == "string") and (.authority.provisioners | length > 0)' "$STEP_DIR/config/ca.json" >/dev/null 2>&1; }
vks_aside() { [ ! -s "$1" ] || command cp "$1" "$1.broken"; }
vks_put() { chown "$2" "$1.new" && chmod "$3" "$1.new" && [ "$(stat -c '%U:%G %a' "$1.new")" = "$2 $3" ] && mv -f "$1.new" "$1"; }
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif ! command -v cmp >/dev/null 2>&1; then
  echo "MISSING: cmp (diffutils; PREREQS.md)"
elif ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif ! getent passwd step >/dev/null || [ ! -d "$STEP_DIR/secrets" ]; then
  echo "FAILED: step 3 is not done on this server"
elif ! printf '%s\n' "$ZONE" | grep -E '^[a-z0-9-]+([.][a-z0-9-]+)+$' >/dev/null || [ "$CA_NAME" != "${CA_NAME%%.*}.$ZONE" ]; then
  echo "FAILED: CA_NAME must be one label under ZONE"
elif ! printf '%s\n' "$CA_IP" | grep -E '^[0-9]{1,3}([.][0-9]{1,3}){3}$' >/dev/null; then
  echo "FAILED: CA_IP is not an IPv4 address"
elif [ ! -s "$ROOT_FILE" ] || [ ! -s "$INT_FILE" ] || ! vks_one "$ROOT_FILE" || ! vks_one "$INT_FILE"; then
  echo "FAILED: $ROOT_FILE and $INT_FILE must hold one certificate each, and nothing else"
elif [ "$(openssl x509 -in "$ROOT_FILE" -outform DER | openssl dgst -sha256 -r | cut -c1-64)" != "$(printf %s "$ROOT_SHA256" | tr -d ':' | tr 'A-F' 'a-f')" ]; then
  echo "FAILED: $ROOT_FILE is not the root CA with ROOT_SHA256"
elif [ "$(vks_has "$ROOT_FILE")" != "$(vks_limits 1)" ]; then
  echo "FAILED: the root CA does not have the limits of this guide for the zone $ZONE"
elif [ -e "$KEY" ] && { ! vks_root || ! vks_settings; }; then
  OLD="$STEP_DIR/certs/intermediate_ca.crt"
  if ! vks_crt "$OLD"; then OLD="$INT_FILE"; fi
  if ! vks_signed "$ROOT_FILE" "$OLD"; then
    echo "FAILED: $ROOT_FILE did not sign the intermediate CA of this server ($OLD): give the root CA it was made with; nothing was changed"
  elif ! openssl x509 -in "$OLD" -noout -subject -nameopt RFC2253 | grep -F "subject=CN=$CA_NAME intermediate CA " >/dev/null; then
    echo "FAILED: this server's intermediate CA is not the one of $CA_NAME (CA_NAME); nothing was changed"
  elif ! OUT="$(ip -o -4 addr show)" || ! printf '%s\n' "$OUT" | grep -F " $CA_IP/" >/dev/null; then
    echo "FAILED: this server does not have the address $CA_IP (CA_IP); nothing was changed"
  elif { vks_root || { vks_aside "$STEP_DIR/certs/root_ca.crt" && command cp "$ROOT_FILE" "$STEP_DIR/certs/root_ca.crt.new" && vks_put "$STEP_DIR/certs/root_ca.crt" root:step 644; }; } && { vks_settings || { vks_aside "$STEP_DIR/config/ca.json" && vks_json > "$STEP_DIR/config/ca.json.new" && [ -s "$STEP_DIR/config/ca.json.new" ] && vks_put "$STEP_DIR/config/ca.json" root:step 640; }; } && sync; then
    echo "ok: root_ca.crt or ca.json could not be used and was written again; the key and the intermediate CA were not touched: run Check ca.json (step 6), then step 5"
  else
    echo "FAILED: root_ca.crt or ca.json was not written again (read the error above)"
  fi
elif [ -e "$KEY" ]; then
  if cmp -s "$ROOT_FILE" "$STEP_DIR/certs/root_ca.crt" && cmp -s "$INT_FILE" "$STEP_DIR/certs/intermediate_ca.crt" && vks_json | cmp -s - "$STEP_DIR/config/ca.json" && [ "$(vks_keyhash "$KEY")" = "$(vks_crthash "$INT_FILE")" ] && [ "$(stat -c '%U:%G %a' "$KEY")" = "root:step 440" ] && { [ ! -e "$NEXT" ] || [ ! -e "$NEXT/intermediate_ca_key" ]; } && rm -rf "${STEP_DIR:?}/next"; then
    echo "kept: the intermediate CA, its key and ca.json are in place already"
  else
    echo "FAILED: this server has an intermediate CA's key already; it was not replaced (step 9 replaces it)"
  fi
elif [ ! -s "$NEXT/intermediate_ca_key" ]; then
  echo "FAILED: there is no key in $NEXT (step 2, on this server)"
elif [ "$(vks_keyhash "$NEXT/intermediate_ca_key")" != "$(vks_crthash "$INT_FILE")" ]; then
  echo "FAILED: $INT_FILE is not the certificate of the key in $NEXT"
elif ! openssl x509 -in "$INT_FILE" -noout -checkend 0 >/dev/null; then
  echo "FAILED: $INT_FILE has ended"
elif ! openssl verify -no-CApath -no-CAstore -CAfile "$ROOT_FILE" "$INT_FILE" >/dev/null; then
  echo "FAILED: the root CA in $ROOT_FILE did not sign $INT_FILE, or one of the two is not valid yet (read the error above)"
elif [ "$(vks_has "$INT_FILE")" != "$(vks_limits 0)" ]; then
  echo "FAILED: $INT_FILE does not have the limits of this guide for the zone $ZONE"
elif ! vks_left "$INT_FILE" 60; then
  echo "FAILED: $INT_FILE ends in less than 60 days"
elif ! vks_issued "$INT_FILE" 90; then
  echo "FAILED: $INT_FILE is valid for more than 90 days from its start to its end, or its dates could not be read"
elif ! command cp "$ROOT_FILE" "$STEP_DIR/certs/root_ca.crt.new" || ! command cp "$INT_FILE" "$STEP_DIR/certs/intermediate_ca.crt.new" || ! rm -f "${STEP_DIR:?}/config/ca.json.new" || ! vks_json > "${STEP_DIR:?}/config/ca.json.new" || [ ! -s "${STEP_DIR:?}/config/ca.json.new" ]; then
  echo "FAILED: the files were not written (read the error above); no key was put in place"
elif ! vks_put "$STEP_DIR/certs/root_ca.crt" root:step 644 || ! vks_put "$STEP_DIR/certs/intermediate_ca.crt" root:step 644 || ! vks_put "$STEP_DIR/config/ca.json" root:step 640 || ! sync; then
  echo "FAILED: a file does not have the owner and mode of this guide; no key was put in place"
elif ! chown root:step "$NEXT/intermediate_ca_key" || ! chmod 440 "$NEXT/intermediate_ca_key" || [ "$(stat -c '%U:%G %a' "$NEXT/intermediate_ca_key")" != "root:step 440" ]; then
  echo "FAILED: the key is not root's with step as its only reader; it was not put in place"
elif ! mv -f "$NEXT/intermediate_ca_key" "$KEY" || ! sync; then
  echo "FAILED: the key was not put in place (read the error above)"
elif ! rm -rf "${STEP_DIR:?}/next"; then
  echo "FAILED: $NEXT was not removed (read the error above)"
else
  openssl x509 -in "$STEP_DIR/certs/intermediate_ca.crt" -noout -subject -enddate
  echo "ok: the intermediate CA, its key and ca.json are in place"
fi
```

</details>

**Expect:** `subject=…`, `notAfter=…` and `ok: the intermediate CA, its key and ca.json are in place`. Run again: `kept: …`. Then run step 6's
*Check ca.json*.

**If not:**
- `FAILED: … is not the root CA with ROOT_SHA256`: another file or value: ask the root CA's owner again, on another way than the file.
- `FAILED: … is not the certificate of the key in …`: the request of another run was signed: send the request of `/etc/step-ca/next` again.
- `… does not have the limits …`: it was signed with other limits or for another zone, or `ZONE` is wrong here.
- `… ends in less than 60 days`, `… is valid for more than 90 days …` or `… has ended`: a new key and request (`rm -rf /etc/step-ca/next`, then step 2), and a new signature.
- `… has an intermediate CA's key already`: the CA is made. Step 9 replaces the intermediate CA, also one that has ended or whose files are empty; this block
  changes neither it nor a `ca.json` that is there.
- `FAILED: … did not sign the intermediate CA of this server`: `ROOT_FILE` is another root CA than the one this server's CA was made with.
- `… is not the one of …` or `… does not have the address …`: `CA_NAME` or `CA_IP` is wrong. If a wrong address of this server got into `ca.json`:
  `rm /etc/step-ca/config/ca.json`, then this block with the right one.
- `FAILED: root_ca.crt or ca.json was not written again`: no space, or a file system that is read-only: correct it and run this block again.
- The terminal closed while this ran: run it again.

Three facts about `ca.json`:

- an empty or misspelt `challenges` makes the CA offer http-01 and tls-alpn-01 too, and a misspelt `policy`, or one in the wrong place, lets it
  take the zone itself;
- a wrong challenge name does not stop step-ca: it starts, answers `/health` with ok, and refuses every account. A wrong policy value stops it. So a
  start proves nothing: run step 6;
- names per team cannot be set here: a policy at the provisioner is ignored, and an external account binding locked out every account.

## 5. Start step-ca

Run this after step 4, and after every change of the CA: it restarts step-ca (never a reload) and proves, from its own address and against your
root CA alone, that it answers for `CA_NAME` with the intermediate CA of step 4, that the process is the unit's (user `step`, `--resolver`,
`--acme-strict-fqdn`), and that it listens on one address; only then does it enable the service. A first start that cannot be proved or enabled is
stopped again; a service that was enabled before is left as it is. You then have a running CA for step 6. Set the values of steps 1, 3 and 4.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
CA_NAME="ca.k8s.example.com"
CA_IP="192.0.2.10"
DNS_IP="192.0.2.10"
STEP_DIR="/etc/step-ca"
STATE_DIR="/var/lib/step-ca"
BIN_DIR="/usr/local/bin"
MAX_HOURS="720"

ROOT="$STEP_DIR/certs/root_ca.crt"
INT="$STEP_DIR/certs/intermediate_ca.crt"
STARTED="$STEP_DIR/restore.started"
vks_safe() { [ ! -L "$1" ] && stat -c '%U:%G %a' "$1" | grep -Ex 'root:[^ ]+ 7[0145][0145]' >/dev/null; }
vks_word() { head -n 1 "$STARTED" 2>/dev/null; }
MARKED="$(stat -c '%i %Y %s' "$STARTED" 2>/dev/null)"
vks_lost() { [ -e "$STARTED" ] && [ "$(vks_word)" != was ] && [ "$(vks_word)" != placed ]; }
vks_hash() { openssl pkey -pubin -outform DER | openssl dgst -sha256 -r | cut -c1-64; }
vks_print() { openssl x509 "$@" -outform DER | openssl dgst -sha256 -r | cut -c1-64; }
vks_second() { awk '/^-----BEGIN CERTIFICATE-----$/ {n++} n == 2 {print} n == 2 && /^-----END CERTIFICATE-----$/ {exit}'; }
vks_ask() { printf 'GET /health HTTP/1.1\r\nHost: %s\r\nConnection: close\r\n\r\n' "$CA_NAME" | timeout 20 openssl s_client -connect "$CA_IP:443" -servername "$CA_NAME" -verify_hostname "$CA_NAME" -CAfile "$ROOT" -no-CApath -no-CAstore -verify_return_error -showcerts -ign_eof 2>&1; }
vks_do() { systemctl reset-failed step-ca </dev/null 2>/dev/null; systemctl "$1" step-ca </dev/null; }
vks_proof() {
  I=0
  while [ "$I" -lt 30 ]; do
    ANSWER="$(vks_ask)"
    case "$ANSWER" in *'"status":"ok"'*) break ;; esac
    I=$((I + 1))
    sleep 2
  done
  MAIN="$(systemctl show -p MainPID --value step-ca </dev/null)"
  case "$ANSWER" in
    *'"status":"ok"'*) ;;
    *) printf '%s\n' "$ANSWER" | grep -iE 'verify error|refused|timed out|error:' | head -3; echo "FAILED: the CA does not answer /health with a certificate of your root CA for $CA_NAME"; return 1 ;;
  esac
  if [ "$(printf '%s\n' "$ANSWER" | vks_second | vks_print)" != "$(vks_print -in "$INT")" ]; then
    echo "FAILED: the CA does not send the intermediate CA of $INT"; return 1
  elif [ "$(ps -ww -o args= -p "$MAIN" | sed 's/ *$//')" != "$BIN_DIR/step-ca --resolver $DNS_IP:53 --acme-strict-fqdn $STEP_DIR/config/ca.json" ]; then
    echo "FAILED: the running step-ca does not have the unit's command line: run step 3 again"; return 1
  elif [ "$(ps -o user= -p "$MAIN" | tr -d ' ')" != step ]; then
    echo "FAILED: the running step-ca is not the user step's"; return 1
  elif [ "$(ss -Hltnp | grep -F "pid=$MAIN," | awk '{print $4}')" != "$CA_IP:443" ]; then
    echo "FAILED: step-ca listens on other addresses than $CA_IP:443"; return 1
  fi
}
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif [ ! -e "$STEP_DIR/secrets/intermediate_ca_key" ]; then
  echo "FAILED: step 4 is not done on this server"
elif ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif ! vks_safe "$STEP_DIR"; then
  echo "FAILED: $STEP_DIR is not a folder that root alone can write to: run step 3 again, which sets its owner and mode and says what to do with a link; nothing was started"
elif [ ! -s "$STEP_DIR/config/ca.json" ] || ! jq -e 'type == "object" and (.address | type == "string") and (.authority.provisioners | length > 0)' "$STEP_DIR/config/ca.json" >/dev/null || ! openssl x509 -in "$ROOT" -noout; then
  echo "FAILED: root_ca.crt or ca.json cannot be used (empty, cut or not there): run step 4, which writes it again; nothing was started"
elif [ -e "$STEP_DIR/previous" ]; then
  echo "FAILED: step 9 was interrupted: run its block again; nothing was started"
elif [ -e "$STARTED" ] && [ -e "$STATE_DIR/db.before-restore" ] && [ "$(vks_word)" = was ]; then
  echo "FAILED: a restore did not finish: the database here, if there is one, may be an empty one, and db.before-restore is the one from before: run its block again (step 11); nothing was started"
elif [ -e "$STARTED" ] && [ ! -e "$STATE_DIR/db" ]; then
  echo "FAILED: a restore was interrupted and there is no database: run its block again (step 11), a start would make an empty one; nothing was started"
elif vks_lost || { [ -e "$STARTED" ] && [ -e "$STATE_DIR/db.before-restore" ]; }; then
  echo "FAILED: a restore of a lost database did not finish: the database here may be an empty one: run its block again (step 11); nothing was started"
elif ! openssl x509 -in "$INT" -noout || [ "$(openssl pkey -in "$STEP_DIR/secrets/intermediate_ca_key" -pubout </dev/null | vks_hash)" != "$(openssl x509 -in "$INT" -noout -pubkey | vks_hash)" ]; then
  echo "FAILED: the key is not the intermediate CA's; nothing was started"
elif ! openssl verify -no_check_time -no-CApath -no-CAstore -CAfile "$ROOT" "$INT" >/dev/null; then
  echo "FAILED: root_ca.crt did not sign the intermediate CA: run step 4, which writes root_ca.crt again; nothing was started"
elif [ "$(timedatectl show -p NTPSynchronized --value </dev/null)" != yes ]; then
  echo "FAILED: the clock is not synchronized: set your NTP server and wait (step 1 checks it), then run this block again; nothing was started"
elif ! openssl verify -no-CApath -no-CAstore -CAfile "$ROOT" "$INT" >/dev/null; then
  echo "FAILED: the intermediate CA has ended, or one of the two is not valid yet (read the error above): step 9; nothing was started"
elif ! systemctl is-active --quiet step-ca </dev/null && ! PORTS="$(ss -Hltn)"; then
  echo "FAILED: the listening ports could not be read; nothing was started"
elif ! systemctl is-active --quiet step-ca </dev/null && printf '%s\n' "$PORTS" | grep -E '[:]443[[:space:]]'; then
  echo "FAILED: another program listens on port 443 (above); nothing was started"
else
  WAS="$(systemctl is-enabled step-ca </dev/null 2>/dev/null)"
  if vks_do restart && vks_proof; then
    if ! systemctl enable step-ca </dev/null; then
      if [ "$WAS" = enabled ]; then
        echo "FAILED: step-ca is proved but was not enabled (read the error above); it was left as it is"
      elif systemctl stop step-ca </dev/null; then
        echo "FAILED: step-ca is proved but was not enabled (read the error above); it was stopped again"
      else
        echo "FAILED: step-ca is proved but was not enabled, and could not be stopped: run systemctl stop step-ca"
      fi
    elif [ -e "$STARTED" ] && { [ "$(stat -c '%i %Y %s' "$STARTED")" != "$MARKED" ] || [ -e "$STATE_DIR/db.before-restore" ] || [ ! -e "$STATE_DIR/db" ]; }; then
      echo "FAILED: a restore began while this ran: go on with it (step 11), then run this again"
    else
      if [ -e "$STARTED" ]; then
        if rm -f "${STARTED:?}" && sync; then
          echo "an interrupted restore is over: the CA runs with the database in place"
        else
          echo "FAILED: $STARTED was not removed (read the error above): remove it"
        fi
      fi
      if openssl x509 -in "$INT" -noout -checkend "$((MAX_HOURS * 3600))" >/dev/null; then
        echo "ok: the CA runs and answers for $CA_NAME: now run both checks of step 6"
      else
        echo "FAILED: the CA runs, but its intermediate CA ends before a certificate of $MAX_HOURS hours: do step 9 now"
      fi
    fi
  else
    journalctl -u step-ca -n 20 --no-pager </dev/null
    if [ "$WAS" = enabled ]; then
      echo "FAILED: step-ca was restarted and is not proved (read the lines above); it was left as it is"
    elif systemctl disable --now step-ca </dev/null; then
      systemctl reset-failed step-ca </dev/null 2>/dev/null
      echo "FAILED: step-ca is not proved (read the lines above) and was stopped again"
    else
      echo "FAILED: step-ca is not proved and could not be stopped: run systemctl disable --now step-ca"
    fi
  fi
fi
```

</details>

**Expect:** `ok: the CA runs and answers for ca.k8s.example.com: now run both checks of step 6`. Run *Check ca.json* and *Check what the CA refuses*: the
CA is ready only when both print `ok` alone.

**If not:**
- `FAILED: another program listens on port 443`: stop it, or use another server.
- `FAILED: the CA does not answer …`: read the log lines under it. `Truncate Needed`: a database file was cut: restore the last backup (step 11,
  *Restore the database*). With no backup: `mv -f -T /var/lib/step-ca/db /var/lib/step-ca/db.broken`, then run this block again: accounts and orders
  are lost.
- `an interrupted restore is over` before `ok:` is no failure. `FAILED: a restore began while this ran`: a restore was started during this run (it may
  still run): do not go to step 6; finish *Restore the database* (step 11), then this block.
- `… does not have the unit's command line` or `… is not the user step's`: run step 3 again, then this block.
- `… does not send the intermediate CA of …` or `… listens on other addresses than …`: `ca.json` was changed after step 4, which does not write it
  again: run *Check ca.json* (step 6) and do what its **If not** says, then this block.
- `FAILED: step-ca is proved but was not enabled`: correct what the error above names, then this block.
- `FAILED: step 9 was interrupted`: run its block again.
- `FAILED: root_ca.crt or ca.json cannot be used …` or `FAILED: root_ca.crt did not sign the intermediate CA`: run step 4 with its values, then *Check
  ca.json*, then this block.
- `FAILED: … is not a folder that root alone can write to`: run step 3 again, then this block.
- `FAILED: a restore was interrupted and there is no database`, `FAILED: a restore did not finish: …` or `FAILED: a restore of a lost database did not finish`: go on with step 11's *Restore the database* (its **If
  not** has both ways). After `… there is no database` or `… of a lost database …` only, and only to begin with an empty database:
  `rm /etc/step-ca/restore.started`, then this block. Never after `FAILED: a restore did not finish`: `db.before-restore` is then the database from before.
- `FAILED: the intermediate CA has ended …`: if the error above says `not yet valid`, correct the clock (step 1 checks it), then this block. If it has
  ended, or after `FAILED: the key is not the intermediate CA's`: step 9, which needs no running CA then.

## 6. Check the CA

Run both checks after step 5, after every change and after every restart. The first reads the file, the second asks the running CA.

### Check ca.json

Run this after step 4 and after every change of the file, before step-ca restarts: step-ca ignores a key it does not know, so a misspelt
`challenges` offers other proofs than dns-01 and a misspelt `policy` takes the zone itself, both without a word. It compares
every setting of the file with this guide's and changes nothing. In the certificate template alone it ignores spaces, tabs, carriage returns and
new lines outside double quotes, so a template on several lines is the same; a space in a quoted text is not ignored
(`\"` does not end the text), and a quote that is not closed fails. You then know that the file's settings are exactly this guide's. It does not
check who owns the file or the key or who may read them: `ls -l` must show `root step` and `-rw-r-----` for `ca.json`, and `root step` and
`-r--r-----` for the intermediate's key; if not: `chown root:step /etc/step-ca/config/ca.json /etc/step-ca/secrets/intermediate_ca_key`,
`chmod 640 /etc/step-ca/config/ca.json` and `chmod 440 /etc/step-ca/secrets/intermediate_ca_key`. Set the values of step 4.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
CA_JSON="/etc/step-ca/config/ca.json"
CA_NAME="ca.k8s.example.com"
CA_IP="192.0.2.10"
ZONE="k8s.example.com"
STEP_DIR="/etc/step-ca"
DB_DIR="/var/lib/step-ca/db"
MAX_HOURS="720"

LEAF='{"subject": {{ toJson .Subject }}, "sans": {{ toJson .SANs }}, {{- if typeIs "*rsa.PublicKey" .Insecure.CR.PublicKey }}"keyUsage": ["keyEncipherment", "digitalSignature"],{{- else }}"keyUsage": ["digitalSignature"],{{- end }}"extKeyUsage": ["serverAuth"]}'
SAME='if .[0] == ["authority", "provisioners", 0, "options", "x509", "template"] and (.[1] | type) == "string" then .[1] |= (if gsub("\"(?:[^\"\\\\]|\\\\.)*\""; "") | contains("\"") then "unclosed quote: " + . else gsub("(?<s>\"(?:[^\"\\\\]|\\\\.)*\")|[ \t\r\n]+"; .s // "") end) else . end'
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif ! WANT="$(jq -cn --arg n "$CA_NAME" --arg a "$CA_IP:443" --arg z "*.$ZONE" --arg d "$STEP_DIR" --arg b "$DB_DIR" --arg m "${MAX_HOURS}h" --arg t "$LEAF" '{
    root: "\($d)/certs/root_ca.crt", crt: "\($d)/certs/intermediate_ca.crt", key: "\($d)/secrets/intermediate_ca_key",
    address: $a, insecureAddress: "", dnsNames: [$n], logger: {format: "json"}, db: {type: "badgerv2", dataSource: $b},
    authority: {
      provisioners: [{type: "ACME", name: "acme", challenges: ["dns-01"], options: {x509: {template: $t}},
        claims: {maxTLSCertDuration: $m, defaultTLSCertDuration: $m, disableRenewal: true, allowRenewalAfterExpiry: false}}],
      policy: {x509: {allow: {dns: [$z]}}}}} | tostream | select(length == 2)' | jq -c "$SAME")" || [ -z "$WANT" ]; then
  echo "FAILED: the expected settings could not be made"
elif ! HAVE="$(jq -c --stream 'select(length == 2)' "$CA_JSON")" || ! HAVE="$(printf '%s\n' "$HAVE" | jq -c "$SAME")"; then
  echo "FAILED: $CA_JSON is not readable JSON"
elif printf '%s\n' "$HAVE" | grep -F '"template"],"unclosed quote: ' >/dev/null; then
  echo "FAILED: $CA_JSON: a double quote in the certificate template is not closed"
elif [ "$(printf '%s\n' "$HAVE" | LC_ALL=C sort)" = "$(printf '%s\n' "$WANT" | LC_ALL=C sort)" ]; then
  echo "ok: $CA_JSON is exactly the file of this guide"
else
  echo "FAILED: $CA_JSON is not the file of this guide:"
  printf '%s\n' "$HAVE" | while IFS= read -r LINE; do printf '%s\n' "$WANT" | grep -Fx -e "$LINE" >/dev/null || printf '  not in the guide: %s\n' "$LINE"; done
  printf '%s\n' "$WANT" | while IFS= read -r LINE; do printf '%s\n' "$HAVE" | grep -Fx -e "$LINE" >/dev/null || printf '  missing: %s\n' "$LINE"; done
fi
```

</details>

**Expect:** `ok: /etc/step-ca/config/ca.json is exactly the file of this guide`.

**If not:** `FAILED:` and the lines (none, when a setting is there twice with the same value): the file was
changed after step 4. Step 4's block writes it again only when it is empty, not there, no JSON, or without an address or a provisioner: correct the lines by hand, or take `config/ca.json` out of a backup
(step 11), with the owner and mode above. Then run this again, and step 5. Do not take a start for a
proof: with a wrong challenge name step-ca starts with the provisioner disabled and answers `/health` with ok.

Once the intermediate CA's key is in place, correct `ca.json` by hand or from a backup as above: this page has no block yet that writes it again.

### Check what the CA refuses

Run this after step 5 and after every restart of step-ca: the check of the file does not see what the running CA does. It asks the CA for
four certificates that it must refuse: for the zone itself, for a name outside it, for a name two labels under it, and for a name in it by the
http-01 proof. It then reads which provisioners and proofs the running CA offers: the orders do not try tls-alpn-01. The CA keeps an account
and, for the last order, a pending order. No certificate is issued. You then know that the CA takes only names one label under the zone, and
proves them only in DNS. `ca.` and `ns.` of the zone are such names too: the CA signs them for whoever may write their TXT records, so
[ACME-DNS.md](ACME-DNS.md#5-grant-a-name-to-a-key) never grants them. Set the names as in step 4 and `OUTSIDE_NAME` to a name outside the zone.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
CA_NAME="ca.k8s.example.com"
ZONE="k8s.example.com"
OUTSIDE_NAME="vcenter.example.com"
ROOT_CRT="/etc/step-ca/certs/root_ca.crt"

vks_order() {
  (cd "$D" && STEPPATH="$D" timeout 60 step ca certificate "$1" c.crt c.key --acme "https://$CA_NAME/acme/acme/directory" --root "$ROOT_CRT" --standalone --http-listen 127.0.0.1:18080 --force </dev/null 2>&1)
}
if ! command -v step >/dev/null 2>&1; then
  echo "MISSING: step (step 3)"
elif ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif ! command -v curl >/dev/null 2>&1; then
  echo "MISSING: curl (PREREQS.md)"
elif ! D="$(mktemp -d)"; then
  echo "FAILED: no temporary folder"
elif ! STEPPATH="$D" timeout 60 step ca health --ca-url "https://$CA_NAME" --root "$ROOT_CRT" </dev/null; then
  rm -rf "${D:?}"
  echo "FAILED: the CA does not answer, so nothing was checked"
else
  for N in "$ZONE" "$OUTSIDE_NAME" "a.refusal-check.$ZONE"; do
    R="$(vks_order "$N")"
    case "$R" in
      *"will not issue certificates for the identifier"*) echo "ok: $N is refused" ;;
      *) echo "FAILED: $N was not refused:"; printf '%s\n' "$R" ;;
    esac
  done
  N="refusal-check.$ZONE"
  R="$(vks_order "$N")"
  case "$R" in
    *"unable to validate any challenges for identifier"*) echo "ok: $N: no http-01 proof is offered" ;;
    *) echo "FAILED: $N: the CA offers another proof than dns-01, or did not take the order:"; printf '%s\n' "$R" ;;
  esac
  if ! P_JSON="$(curl -sS --connect-timeout 20 --max-time 60 --cacert "$ROOT_CRT" --capath /dev/null "https://$CA_NAME/provisioners" </dev/null)"; then
    echo "FAILED: the CA's provisioners were not read (read the error above)"
  elif ! printf '%s\n' "$P_JSON" | jq -e '.nextCursor == null or .nextCursor == ""' >/dev/null \
      || ! printf '%s\n' "$P_JSON" | jq -e '.provisioners | length == 1 and .[0].type == "ACME" and .[0].challenges == ["dns-01"]' >/dev/null; then
    echo "FAILED: the running CA offers another provisioner or proof:"
    printf '%s\n' "$P_JSON"
  else
    echo "ok: the running CA has one ACME provisioner and offers dns-01 only"
  fi
  rm -rf "${D:?}"
fi
```

</details>

**Expect:** `ok`, then `ok: k8s.example.com is refused`, `ok: vcenter.example.com is refused`,
`ok: a.refusal-check.k8s.example.com is refused`, `ok: refusal-check.k8s.example.com: no http-01 proof is offered` and
`ok: the running CA has one ACME provisioner and offers dns-01 only`.

**If not:**
- `MISSING: step (step 3)`: step 3 of this page installs it.
- `FAILED: the CA does not answer`: read `journalctl -u step-ca`.
- `FAILED: … was not refused`, `… offers another proof`, or `… another provisioner or proof`: step-ca runs other settings than the file: run
  *Check ca.json*, then step 5.

Then run this, also as root on the CA server, so that nobody changes the CA's settings over the network: it checks that the CA's remote
administration is off. It asks the CA for `/admin/admins`, which must answer 404, and for `/health`, which must answer 200, and changes
nothing. Set `CA_NAME` as in step 4.

**Root shell on the CA server (bash or zsh):**

```sh
CA_NAME="ca.k8s.example.com"
ROOT_CRT="/etc/step-ca/certs/root_ca.crt"

if ! command -v curl >/dev/null 2>&1; then
  echo "MISSING: curl (PREREQS.md)"
else
  ADMIN="$(curl -sS -o /dev/null -w '%{http_code}' --connect-timeout 20 --max-time 60 --cacert "$ROOT_CRT" --capath /dev/null "https://$CA_NAME/admin/admins" </dev/null)"
  HEALTH="$(curl -sS -o /dev/null -w '%{http_code}' --connect-timeout 20 --max-time 60 --cacert "$ROOT_CRT" --capath /dev/null "https://$CA_NAME/health" </dev/null)"
  if [ "$ADMIN" = 404 ] && [ "$HEALTH" = 200 ]; then
    echo "ok: remote administration is off (/admin/admins 404, /health 200)"
  else
    echo "FAILED: /admin/admins answered ${ADMIN:-nothing} (want 404), /health ${HEALTH:-nothing} (want 200)"
  fi
fi
```

**Expect:** `ok: remote administration is off (/admin/admins 404, /health 200)`.

**If not:**
- `/health` not `200` (`000`: no answer, with curl's error above): read `journalctl -u step-ca`.
- `/admin/admins` not `404`: remote administration is on: run *Check ca.json* (it names `enableAdmin` as not in the guide), correct the file,
  then step 5.

## 7. Give the cluster administrators what they need

Do this once for each team that will request certificates (a vSphere Namespace user, the vCenter administrator for Harbor, a VKS cluster's
administrators), so that they can make their cert-manager Issuer: [ARGOCD.md 12.1](ARGOCD.md#121-create-the-issuer) in a vSphere Namespace,
[ACME-HARBOR.md step 5](ACME-HARBOR.md#5-check-the-root-ca-and-create-the-issuer) for Harbor, no guide yet in a VKS cluster. Send:

- the ACME directory's address: `https://ca.k8s.example.com/acme/acme/directory`;
- `root.crt`, never the intermediate CA's certificate alone; and, on another way than the file, its fingerprint (`openssl x509 -in root.crt -noout -fingerprint
  -sha256`);
- the longest lifetime: 720 hours;
- the rule for names: one label under the zone; no deeper name, not the zone itself, no wildcard, no IP address.

## 8. Trust the root CA on the clients

Each machine whose browser opens the apps trusts `root.crt` once:
[CERTIFICATES.md](CERTIFICATES.md#what-all-three-share) says what to trust and which clients check the limits, and [USER-IDP-LOGIN.md step
2](USER-IDP-LOGIN.md#2-trust-the-cas-once-on-the-machine-whose-browser-you-sign-in-with) has the commands, with `CA_FILE` set to `root.crt`. Trust
the root CA's certificate alone, never the intermediate CA's: Java, when it trusts the intermediate CA itself, checks none of its limits.

## 9. Replace the intermediate CA before it ends

Do this by day 60 of its 90 days, so that no certificate that starts when it is issued outlives it; a later start can be asked for, and is
refused by clients after the intermediate CA's end. First do step 2's *Make the intermediate CA's key and request* (here) and *Sign the intermediate
CA* (the root CA's owner): a new key every time, never the same key again, and *Put the signed certificate in root's folder*. Then run this block. It takes the new certificate only with step 4's checks
and only with another key than today's, keeps today's pair aside, puts the new pair in place, restarts step-ca and proves that it serves the new
intermediate CA; if not, it puts today's pair back and restarts. If today's intermediate CA has ended, or a file of it is empty, missing or of another pair, the block says so, asks
nothing of the running CA (it may be stopped) and leaves the new pair in place whatever comes after: there is nothing to go back to. The old key is removed at the end (`rm` does not erase a disk). **This is not a
revocation:** a certificate by the old intermediate CA works until that intermediate CA's own end, which the block prints, also one that starts later.
Clients need nothing new. Set the values of step 4.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
CA_NAME="ca.k8s.example.com"
CA_IP="192.0.2.10"
ZONE="k8s.example.com"
INT_FILE="/root/intermediate.crt"
STEP_DIR="/etc/step-ca"
STATE_DIR="/var/lib/step-ca"

ROOT="$STEP_DIR/certs/root_ca.crt"
INT="$STEP_DIR/certs/intermediate_ca.crt"
KEY="$STEP_DIR/secrets/intermediate_ca_key"
NEXT="$STEP_DIR/next"
PREV="$STEP_DIR/previous"
STARTED="$STEP_DIR/restore.started"
vks_safe() { [ ! -L "$1" ] && stat -c '%U:%G %a' "$1" | grep -Ex 'root:[^ ]+ 7[0145][0145]' >/dev/null; }
vks_word() { head -n 1 "$STARTED" 2>/dev/null; }
vks_lost() { [ -e "$STARTED" ] && [ "$(vks_word)" != was ] && [ "$(vks_word)" != placed ]; }
vks_limits() { printf '%s\n' "X509v3BasicConstraints:critical" "CA:TRUE,pathlen:0" "X509v3KeyUsage:critical" "CertificateSign,CRLSign" "X509v3ExtendedKeyUsage:" "TLSWebServerAuthentication" "X509v3NameConstraints:critical" "Permitted:" "DNS:$ZONE" "URI:.invalid" "email:.invalid" "Excluded:" "IP:0.0.0.0/0.0.0.0" "IP:0:0:0:0:0:0:0:0/0:0:0:0:0:0:0:0"; }
vks_has() { openssl x509 -in "$1" -noout -ext basicConstraints,keyUsage,extendedKeyUsage,nameConstraints | tr -d ' \r'; }
vks_hash() { openssl pkey -pubin -outform DER | openssl dgst -sha256 -r | cut -c1-64; }
vks_keyhash() { openssl pkey -in "$1" -pubout </dev/null | vks_hash; }
vks_crthash() { openssl x509 -in "$1" -noout -pubkey | vks_hash; }
vks_print() { openssl x509 "$@" -outform DER | openssl dgst -sha256 -r | cut -c1-64; }
vks_second() { awk '/^-----BEGIN CERTIFICATE-----$/ {n++} n == 2 {print} n == 2 && /^-----END CERTIFICATE-----$/ {exit}'; }
vks_left() { openssl x509 -in "$1" -noout -checkend "$(($2 * 86400))" >/dev/null; }
vks_issued() { FROM="$(date -u -d "$(openssl x509 -in "$1" -noout -startdate | cut -d= -f2)" +%s)" && TILL="$(date -u -d "$(openssl x509 -in "$1" -noout -enddate | cut -d= -f2)" +%s)" && [ "$TILL" -gt "$FROM" ] && [ "$((TILL - FROM))" -le "$(($2 * 86400))" ]; }
vks_put() { chown "$2" "$1.new" && chmod "$3" "$1.new" && [ "$(stat -c '%U:%G %a' "$1.new")" = "$2 $3" ] && mv -f "$1.new" "$1"; }
vks_match() { openssl pkey -in "$1" -noout </dev/null && openssl x509 -in "$2" -noout && [ "$(vks_keyhash "$1")" = "$(vks_crthash "$2")" ]; }
vks_pair() { (umask 077; rm -f "${KEY:?}.new"; command cp "$1/intermediate_ca_key" "$KEY.new") && command cp "$2" "$INT.new" && sync && vks_put "$KEY" root:step 440 && vks_put "$INT" root:step 644 && sync; }
vks_aside() { [ ! -e "$1" ] || { command cp "$1" "$2" && cmp "$1" "$2"; }; }
vks_drop() { rm -f "${PREV:?}/ready" && sync && rm -rf "${STEP_DIR:?}/previous"; }
vks_back() { vks_match "$PREV/intermediate_ca_key" "$PREV/intermediate_ca.crt" && vks_pair "$PREV" "$PREV/intermediate_ca.crt" && vks_match "$KEY" "$INT" && vks_drop; }
vks_ask() { printf 'GET /health HTTP/1.1\r\nHost: %s\r\nConnection: close\r\n\r\n' "$CA_NAME" | timeout 20 openssl s_client -connect "$CA_IP:443" -servername "$CA_NAME" -verify_hostname "$CA_NAME" -CAfile "$ROOT" -no-CApath -no-CAstore -verify_return_error -showcerts -ign_eof 2>&1; }
vks_serves() {
  I=0
  while [ "$I" -lt 30 ]; do
    ANSWER="$(vks_ask)"
    case "$ANSWER" in *'"status":"ok"'*) if [ "$(printf '%s\n' "$ANSWER" | vks_second | vks_print)" = "$(vks_print -in "$INT")" ]; then return 0; fi ;; esac
    I=$((I + 1))
    sleep 2
  done
  return 1
}
vks_do() { systemctl reset-failed step-ca </dev/null 2>/dev/null; systemctl "$1" step-ca </dev/null; }
OK=yes
TODAY=""
OLD_END=""
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"; OK=no
elif ! command -v cmp >/dev/null 2>&1; then
  echo "MISSING: cmp (diffutils; PREREQS.md)"; OK=no
elif [ -e "$KEY" ] && ! vks_safe "$STEP_DIR"; then
  echo "FAILED: $STEP_DIR is not a folder that root alone can write to: run step 3 again, which sets its owner and mode and says what to do with a link; nothing was changed"; OK=no
elif [ -e "$STARTED" ] && { vks_lost || [ -e "$STATE_DIR/db.before-restore" ] || [ ! -e "$STATE_DIR/db" ]; }; then
  echo "FAILED: a restore did not finish: run its block again (step 11) first; nothing was changed"; OK=no
elif [ -e "$PREV/ready" ] && vks_match "$PREV/intermediate_ca_key" "$PREV/intermediate_ca.crt"; then
  if vks_back && vks_do restart; then echo "an interrupted run: its old pair was put back; going on"; else echo "FAILED: an interrupted run: the old pair in $PREV was not put back (read the error above)"; OK=no; fi
elif [ -e "$PREV/ready" ] && vks_match "$KEY" "$INT"; then
  if vks_drop && vks_do restart; then echo "an interrupted run: the pair it kept aside is damaged, the pair in place was left; going on"; else echo "FAILED: an interrupted run: $PREV was not removed, or step-ca was not restarted (read the error above)"; OK=no; fi
elif [ -e "$PREV/ready" ]; then
  echo "FAILED: an interrupted run: neither $PREV nor the files in place hold a key with its certificate; nothing was changed"; OK=no
elif [ -e "$PREV" ] && ! rm -rf "${STEP_DIR:?}/previous"; then
  echo "FAILED: $PREV of an interrupted run could not be removed"; OK=no
fi
if [ "$OK" = yes ] && [ -e "$KEY" ]; then
  if ! vks_match "$KEY" "$INT" || ! OLD_END="$(openssl x509 -in "$INT" -noout -enddate)"; then
    TODAY="is not a key with its certificate"
  elif ! openssl x509 -in "$INT" -noout -checkend 0 >/dev/null; then
    TODAY="has ended (${OLD_END#notAfter=})"
  fi
  if [ -n "$TODAY" ]; then echo "today's intermediate CA $TODAY: what the CA answers with it is not checked, and it is not put back"; fi
fi
if [ "$OK" != yes ]; then
  echo "nothing more was done"
elif [ ! -e "$KEY" ]; then
  echo "FAILED: there is no CA on this server to replace the intermediate CA of (steps 4 and 5)"
elif ! openssl x509 -in "$ROOT" -noout || { vks_match "$KEY" "$INT" && ! openssl verify -no_check_time -no-CApath -no-CAstore -CAfile "$ROOT" "$INT" >/dev/null; }; then
  echo "FAILED: $ROOT cannot be used, or did not sign today's intermediate CA: run step 4, which writes it again; nothing was changed"
elif [ "$(grep -c '^-----BEGIN' "$INT_FILE")" != 1 ] || [ "$(grep -c '^-----BEGIN CERTIFICATE-----$' "$INT_FILE")" != 1 ]; then
  echo "FAILED: $INT_FILE must hold one certificate, and nothing else"
elif [ -n "$TODAY" ] && [ "$(timedatectl show -p NTPSynchronized --value </dev/null)" != yes ]; then
  echo "FAILED: the clock is not synchronized; nothing was changed"
elif [ -n "$TODAY" ] && cmp -s "$INT_FILE" "$INT" && vks_match "$KEY" "$INT"; then
  echo "FAILED: $INT_FILE is today's intermediate CA itself: make a new key and request (step 2) and have it signed"
elif cmp -s "$INT_FILE" "$INT" && [ "$(vks_keyhash "$KEY")" = "$(vks_crthash "$INT")" ] && { [ ! -e "$NEXT/intermediate_ca_key" ] || [ "$(vks_keyhash "$NEXT/intermediate_ca_key")" = "$(vks_crthash "$INT")" ]; } && rm -rf "${STEP_DIR:?}/next"; then
  echo "kept: $INT_FILE is the intermediate CA in place already; what runs was not asked: run step 5"
elif [ ! -s "$NEXT/intermediate_ca_key" ]; then
  echo "FAILED: there is no new key in $NEXT (step 2, on this server)"
elif ! cmp -s "$INT_FILE" "$INT" && [ "$(vks_keyhash "$NEXT/intermediate_ca_key")" = "$(vks_crthash "$INT")" ]; then
  echo "FAILED: the key in $NEXT is the one in use: never sign a key again; make a new one (step 2)"
elif [ "$(vks_keyhash "$NEXT/intermediate_ca_key")" != "$(vks_crthash "$INT_FILE")" ]; then
  echo "FAILED: $INT_FILE is not the certificate of the key in $NEXT"
elif ! openssl verify -no-CApath -no-CAstore -CAfile "$ROOT" "$INT_FILE" >/dev/null; then
  echo "FAILED: the root CA of this server did not sign $INT_FILE, or it has ended (read the error above)"
elif [ "$(vks_has "$INT_FILE")" != "$(vks_limits)" ]; then
  echo "FAILED: $INT_FILE does not have the limits of this guide for the zone $ZONE"
elif ! vks_left "$INT_FILE" 60; then
  echo "FAILED: $INT_FILE ends in less than 60 days"
elif ! vks_issued "$INT_FILE" 90; then
  echo "FAILED: $INT_FILE is valid for more than 90 days from its start to its end, or its dates could not be read"
elif [ -z "$TODAY" ] && ! systemctl is-active --quiet step-ca </dev/null; then
  echo "FAILED: step-ca does not run: do step 5 first"
elif [ -z "$TODAY" ] && ! vks_serves; then
  echo "FAILED: the CA does not answer with today's intermediate CA: do step 5 first; nothing was changed"
elif ! (umask 077; mkdir "$PREV" && vks_aside "$KEY" "$PREV/intermediate_ca_key" && vks_aside "$INT" "$PREV/intermediate_ca.crt" && sync && touch "$PREV/ready" && sync); then
  echo "FAILED: today's pair could not be kept aside (read the error above); nothing was changed"
elif vks_pair "$NEXT" "$INT_FILE" && vks_do restart && vks_serves; then
  if vks_drop && rm -rf "${STEP_DIR:?}/next"; then
    openssl x509 -in "$INT" -noout -subject -enddate
    if [ -n "$TODAY" ]; then echo "ok: the CA signs with the new intermediate CA: run step 5, then step 6"; else echo "ok: the CA signs with the new intermediate CA; certificates by the old one work until its end, ${OLD_END#notAfter=}: run step 6"; fi
  else
    echo "FAILED: the CA signs with the new intermediate CA, but $PREV or $NEXT was not removed: they hold keys"
  fi
else
  journalctl -u step-ca -n 20 --no-pager </dev/null
  if [ -n "$TODAY" ]; then
    if ! cmp -s "$INT_FILE" "$INT" || ! vks_match "$KEY" "$INT"; then
      echo "FAILED: the new pair was not put in place (read the error above): correct it and run this block again"
    elif vks_drop && rm -rf "${STEP_DIR:?}/next"; then
      echo "FAILED: the CA does not serve the new intermediate CA; the old one cannot be used, so the new one was left in place: read the lines above, then run step 5"
    else
      echo "FAILED: the new intermediate CA is in place, but $PREV or $NEXT was not removed: they hold keys; run this block again"
    fi
  elif vks_back && vks_do restart && vks_serves; then
    echo "FAILED: the CA did not serve the new intermediate CA; the old one was put back and is served"
  else
    echo "FAILED: the CA does not serve the new intermediate CA and the old one is NOT proved back: read the lines above, then run step 5"
  fi
fi
```

</details>

**Expect:** `subject=…`, `notAfter=…` of the new one, and `ok: the CA signs with the new intermediate CA; certificates by the old one work until its
end, …`; when today's had ended, `today's intermediate CA has ended (…): …` first and `ok: the CA signs with the new intermediate CA: run step 5, then
step 6`. Run again: `kept: …`, which says what is in place and not what runs. Then run step 6.

**If not:**
- Correct what `FAILED:` names and run the block again. After an interruption, also one with a reboot, run it again: it puts the old pair back first.
- `FAILED: the root CA of this server did not sign …`, and step 4 says `… has an intermediate CA's key already`: `root_ca.crt` is another root CA and the
  intermediate CA's file is damaged: `rm /etc/step-ca/certs/root_ca.crt`, step 4 with the right root CA, then this block again.
- `FAILED: … is today's intermediate CA itself`: `INT_FILE` is the file of last time: a new request, a new signature, then this block.
- `FAILED: … so the new one was left in place`: read the log lines, then run step 5, which starts the new pair.
- `FAILED: … cannot be used, or did not sign …: run step 4 …`: do that, then this block again.
- `FAILED: a restore did not finish`: step 11 first. `FAILED: … is not a folder that root alone can write to`: step 3 first.
- `FAILED: the new pair was not put in place`: no space, or a file system that is read-only: correct it and run this block again; what it needs is still there.
- `FAILED: an interrupted run: neither …`: the kept pair and the files in place are damaged (empty or cut). `rm -rf /etc/step-ca/previous`, then run this block
  again with the new certificate.

**To replace the root CA** (not tested; it ends, or its media or passphrase are lost; a leaked key: [step 10](#10-revoke-and-a-leaked-key)), begin weeks before the intermediate CA
ends: until then the running CA goes on. This block refuses an intermediate CA of another root CA, and step 4's keeps the key that is there, so the order is:

1. the root CA's owner makes the new root CA (step 2, *Type the passphrase of a new root CA* to *Copy the root CA to two media*) with a new `CA_HOME`, another
   `ROOT_CN` and new media or empty folders on them; nothing on the CA server changes;
2. every client trusts the old and the new root certificate (step 8), and every app team's Issuer has both. Wait until this is done everywhere;
3. on the CA server [Uninstall](#uninstall), and leave the CA's DNS record, the grants and the old root certificate in the clients as they are (no certificate can be made or renewed from here on; those that exist work on);
4. steps 1 to 6 with the new root CA: in step 2 only the request and the signature. Accounts and orders are lost;
5. when no certificate below the old root CA is in use any more, take it out of every client and Issuer.

## 10. Revoke, and a leaked key

Revoking a DNS key, a grant or a person's role ends new certificates. It does not end orders already answered (up to 24 hours), nor
certificates already taken, also ones that start later: these are accepted until the intermediate CA that signed them ends. Replacing the
intermediate CA does not shorten that. Only taking the root CA out of every client does.

| what leaked | what to do |
|---|---|
| a DNS key | [ACME-DNS.md step 8](ACME-DNS.md#8-change-a-key-take-a-name-from-it-or-revoke-it); then look in the CA's log for what was issued for the key's names (step 11) |
| a certificate's key | the app team has cert-manager request a new one; the old one works until it ends |
| an ACME account's key | by itself it proves no name: the DNS key does |
| the intermediate CA's key, or the server, its backup or its snapshot | a new root CA (step 9, *To replace the root CA*), and the old one out of every client |
| the root CA's key and its passphrase | the same; the old root CA leaves the clients at once: do not wait for the order of step 9 |
| one medium, lost or stolen | [Replace a lost medium](#replace-a-lost-medium); whoever has it needs the passphrase too |

Lost, not leaked:

| what is lost | what to do |
|---|---|
| both media and the third copy, or the passphrase | nothing gets the root CA's key back, and no other intermediate CA can be signed. The CA works until its intermediate CA ends: replace the root CA before that (step 9, *To replace the root CA*) |
| one of the media | [Replace a lost medium](#replace-a-lost-medium), before the next signature |
| the CA server | (not tested) steps 1 to 5 on a new one, with a new key and the same root CA, then *Restore the database* (step 11) |

step-ca's own revoke only keeps step-ca from renewing a certificate: no client asks it.

## 11. Back up, restore, uninstall

### Back up the CA

Do this after step 5 and then regularly, because the database holds the accounts, the orders and what was revoked. It stops step-ca while it
copies (a copy of a running database may not open), starts it again and proves it. It writes the database, `ca.json` and the certificates, and never the
intermediate CA's key: whoever reads a backup with the key can sign for the zone, and a new server gets a new key (steps 1 to 5) instead. A
snapshot of the whole server does hold the key: treat it as the CA itself. You then have one file that only root can read, to copy off the server. Set
the values of step 1.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
CA_NAME="ca.k8s.example.com"
CA_IP="192.0.2.10"
STEP_DIR="/etc/step-ca"
STATE_DIR="/var/lib/step-ca"
BACKUP_DIR="/root/step-ca-backups"

F="$BACKUP_DIR/step-ca-$(date -u +%Y%m%dT%H%M%SZ).tar.gz"
STARTED="$STEP_DIR/restore.started"
vks_safe() { [ ! -L "$1" ] && stat -c '%U:%G %a' "$1" | grep -Ex 'root:[^ ]+ 7[0145][0145]' >/dev/null; }
vks_word() { head -n 1 "$STARTED" 2>/dev/null; }
vks_lost() { [ -e "$STARTED" ] && [ "$(vks_word)" != was ] && [ "$(vks_word)" != placed ]; }
vks_do() { systemctl reset-failed step-ca </dev/null 2>/dev/null; systemctl "$1" step-ca </dev/null; }
vks_up() {
  I=0
  while [ "$I" -lt 30 ]; do
    case "$(printf 'GET /health HTTP/1.1\r\nHost: %s\r\nConnection: close\r\n\r\n' "$CA_NAME" | timeout 20 openssl s_client -connect "$CA_IP:443" -servername "$CA_NAME" -verify_hostname "$CA_NAME" -CAfile "$STEP_DIR/certs/root_ca.crt" -no-CApath -no-CAstore -verify_return_error -ign_eof 2>&1)" in *'"status":"ok"'*) return 0 ;; esac
    I=$((I + 1))
    sleep 2
  done
  return 1
}
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif [ ! -e "$STEP_DIR/secrets/intermediate_ca_key" ]; then
  echo "FAILED: there is no CA on this server: do steps 1 to 5 first"
elif ! vks_safe "$STEP_DIR"; then
  echo "FAILED: $STEP_DIR is not a folder that root alone can write to: run step 3 again, which sets its owner and mode and says what to do with a link; nothing was copied"
elif [ -e "$STARTED" ] && { vks_lost || [ -e "$STATE_DIR/db.before-restore" ] || [ ! -e "$STATE_DIR/db" ]; }; then
  echo "FAILED: a restore did not finish: the database here may be an empty one: go on with Restore the database; nothing was copied"
elif [ -e "$STARTED" ]; then
  echo "FAILED: a restore was interrupted, and the database in place is the one that counts: run step 5, which ends it, then this block again; nothing was copied"
elif ! systemctl is-active --quiet step-ca </dev/null; then
  echo "FAILED: step-ca does not run: do step 5 first; nothing was copied"
elif [ ! -d "$STATE_DIR/db" ]; then
  echo "FAILED: there is no database in $STATE_DIR"
elif ! (umask 077; mkdir -p "$BACKUP_DIR") || ! chmod 700 "$BACKUP_DIR"; then
  echo "FAILED: $BACKUP_DIR could not be made (read the error above)"
elif [ -e "$F" ]; then
  echo "FAILED: $F is there already"
elif ! systemctl stop step-ca </dev/null || systemctl is-active --quiet step-ca </dev/null; then
  echo "FAILED: step-ca was not stopped (read the error above): run step 5"
else
  MADE=no
  if (umask 077; tar -czf "$F.new" -C "$STEP_DIR" config certs -C "$STATE_DIR" db) && LIST="$(tar -tzf "$F.new")" && printf '%s\n' "$LIST" | grep -E '^db/.' >/dev/null && ! printf '%s\n' "$LIST" | grep -E 'ca_key|secrets' && mv -f "$F.new" "$F"; then MADE=yes; else rm -f "${F:?}.new"; fi
  if ! vks_do start || ! vks_up; then
    echo "FAILED: step-ca does not answer after the backup: run step 5 (backup made: $MADE)"
  elif [ "$MADE" = yes ]; then
    echo "ok: $F (without the intermediate CA's key); step-ca runs again"
  else
    echo "FAILED: the backup was not made (read the error above); step-ca runs again"
  fi
fi
```

</details>

**Expect:** `ok: /root/step-ca-backups/step-ca-….tar.gz (without the intermediate CA's key); step-ca runs again`.

**If not:** `FAILED: step-ca does not run`, also after the terminal closed while this ran: run step 5, then this block again.
`FAILED: a restore did not finish`: this server may run with an empty database, and a backup of it would look whole: go on with *Restore the database* (its
**If not** has both ways). `FAILED: a restore was interrupted, and the database in place is the one that counts …`: run step 5, then this block again; do not restore. `FAILED: …
is not a folder that root alone can write to`: run step 3 again.

### Restore the database

Run this only when the database is lost or does not open: an older database has forgotten every account, order and revocation made since. It
puts the database of a backup in place and keeps today's beside it as `db.before-restore`; `ca.json`, the certificates and the key stay as they are. If
step-ca does not answer with it, today's database is put back. While it works there is a file `restore.started` in `/etc/step-ca`, where the user `step` cannot write; it says whether there was a database before. You then have the CA with the database of that day. Set `ARCHIVE` and the values of
step 1.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
ARCHIVE="/root/step-ca-backups/step-ca-20261201T000000Z.tar.gz"
CA_NAME="ca.k8s.example.com"
CA_IP="192.0.2.10"
STEP_DIR="/etc/step-ca"
STATE_DIR="/var/lib/step-ca"

STARTED="$STEP_DIR/restore.started"
NEW="$STATE_DIR-restore.new"
vks_safe() { [ ! -L "$1" ] && stat -c '%U:%G %a' "$1" | grep -Ex 'root:[^ ]+ 7[0145][0145]' >/dev/null; }
vks_word() { head -n 1 "$STARTED" 2>/dev/null; }
vks_lost() { [ -e "$STARTED" ] && [ "$(vks_word)" != was ] && [ "$(vks_word)" != placed ]; }
vks_mark() { rm -f "${STARTED:?}.$1" && printf '%s\n' "$1" > "$STARTED.$1" && sync && mv -f -T "$STARTED.$1" "$STARTED" && sync; }
vks_unmark() { if ! rm -f "${STARTED:?}" || ! sync; then echo "FAILED: $STARTED was not removed (read the error above): remove it"; fi; }
HAD=was
if [ -e "$STARTED" ]; then
  if [ "$(vks_word)" != was ]; then HAD=none; fi
elif [ ! -e "$STATE_DIR/db" ] && [ ! -e "$STATE_DIR/db.before-restore" ]; then
  HAD=none
fi
vks_do() { systemctl reset-failed step-ca </dev/null 2>/dev/null; systemctl "$1" step-ca </dev/null; }
vks_up() {
  I=0
  while [ "$I" -lt 30 ]; do
    case "$(printf 'GET /health HTTP/1.1\r\nHost: %s\r\nConnection: close\r\n\r\n' "$CA_NAME" | timeout 20 openssl s_client -connect "$CA_IP:443" -servername "$CA_NAME" -verify_hostname "$CA_NAME" -CAfile "$STEP_DIR/certs/root_ca.crt" -no-CApath -no-CAstore -verify_return_error -ign_eof 2>&1)" in *'"status":"ok"'*) return 0 ;; esac
    I=$((I + 1))
    sleep 2
  done
  return 1
}
MP=none
if [ -e "$STATE_DIR" ]; then MP="$(awk -v p="$STATE_DIR" '$5 == p {f = 1} END {if (f) print "mount"; else print "none"}' /proc/self/mountinfo)" || MP=FAILED; fi
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif [ ! -e "$STEP_DIR/secrets/intermediate_ca_key" ]; then
  echo "FAILED: there is no CA on this server: do steps 1 to 5 first"
elif ! vks_safe "$STEP_DIR"; then
  echo "FAILED: $STEP_DIR is not a folder that root alone can write to: run step 3 again, which sets its owner and mode and says what to do with a link; nothing was changed"
elif ! vks_safe "${STATE_DIR%/*}"; then
  echo "FAILED: ${STATE_DIR%/*} is not a folder that root alone can write to; nothing was changed"
elif [ -e "$STARTED" ] && [ "$HAD" = none ] && [ -e "$STATE_DIR/db.before-restore" ] && [ -e "$STATE_DIR/db" ]; then
  echo "FAILED: an earlier restore of a lost database did not finish: there was no database before it, so $STATE_DIR/db.before-restore is an empty one. Run systemctl stop step-ca, move $STATE_DIR/db to a new name, then run this block again; nothing was changed"
elif [ -e "$STARTED" ] && [ -e "$STATE_DIR/db.before-restore" ] && [ -e "$STATE_DIR/db" ]; then
  echo "FAILED: an earlier restore did not finish: $STATE_DIR/db.before-restore is the database from before it: never remove it. Run systemctl stop step-ca, move $STATE_DIR/db to a new name, then run this block again for the database of the backup; or then move db.before-restore to db and run step 5, for the one from before; nothing was changed"
elif [ -e "$STATE_DIR/db.before-restore" ] && [ -e "$STATE_DIR/db" ]; then
  echo "FAILED: $STATE_DIR/db.before-restore of an earlier restore is there: move it away; nothing was changed"
elif ! LIST="$(tar -tvzf "$ARCHIVE")"; then
  echo "FAILED: $ARCHIVE cannot be read"
elif printf '%s\n' "$LIST" | grep -vE '^[-d]' || printf '%s\n' "$LIST" | grep -F '../'; then
  echo "FAILED: $ARCHIVE holds links or other paths (above); nothing was changed"
elif [ "$MP" != mount ] && [ "$MP" != none ]; then
  echo "FAILED: /proc/self/mountinfo could not be read; nothing was changed"
elif ! rm -rf "${STATE_DIR:?}-restore.new" || ! (umask 077; mkdir "$NEW") || [ "$(stat -c %d "$NEW")" != "$(stat -c %d "$STATE_DIR")" ] || [ "$MP" = mount ]; then
  rm -rf "${STATE_DIR:?}-restore.new"
  echo "FAILED: $NEW was not made (read the error above), or $STATE_DIR is on another file system than it or a mount of its own; nothing was changed"
elif ! tar -xzf "$ARCHIVE" -C "$NEW" --no-same-owner db || [ ! -d "$NEW/db" ]; then
  echo "FAILED: there is no database in $ARCHIVE, or it was not unpacked (read the error above); nothing was changed"
elif ! chown -R step:step "$NEW/db" || ! chmod -R u+rwX,go-rwx "$NEW/db"; then
  echo "FAILED: the database could not be given to the user step; nothing was changed"
elif ! systemctl stop step-ca </dev/null || systemctl is-active --quiet step-ca </dev/null; then
  echo "FAILED: step-ca was not stopped (read the error above); nothing was changed"
elif ! vks_mark "$HAD"; then
  echo "FAILED: $STARTED was not written (read the error above); the database was not changed, and step-ca is stopped: run step 5"
elif [ -e "$STATE_DIR/db" ] && ! mv -f -T "$STATE_DIR/db" "$STATE_DIR/db.before-restore"; then
  echo "FAILED: today's database was not kept aside (read the error above): run step 5"
elif mv -f -T "$NEW/db" "$STATE_DIR/db" && rm -rf "${STATE_DIR:?}-restore.new" && sync && { [ "$HAD" = was ] || vks_mark placed; } && vks_do restart && vks_up; then
  vks_unmark
  if [ "$HAD" = was ]; then
    echo "ok: the CA runs with the database of $ARCHIVE; the one before is $STATE_DIR/db.before-restore"
  else
    echo "ok: the CA runs with the database of $ARCHIVE; there was none before it"
  fi
else
  journalctl -u step-ca -n 20 --no-pager </dev/null
  if [ "$HAD" = none ] || [ ! -e "$STATE_DIR/db.before-restore" ]; then
    echo "FAILED: the CA does not run with that database, and there was none before: read the lines above; then run systemctl stop step-ca, move $STATE_DIR/db to a new name and run this block for another backup"
  elif systemctl stop step-ca </dev/null && rm -rf "${STATE_DIR:?}/db" && mv -f -T "$STATE_DIR/db.before-restore" "$STATE_DIR/db" && sync && vks_do restart && vks_up; then
    vks_unmark
    echo "FAILED: the CA does not run with that database; the one before was put back and the CA runs"
  else
    echo "FAILED: the CA does not run with that database, nor with the one before: read the lines above, then run step 5"
  fi
fi
```

</details>

**Expect:** `ok: the CA runs with the database of …`, with `the one before is …` or `there was none before it`. Remove `db.before-restore` when cert-manager renews again, and never while
`/etc/step-ca/restore.started` is there.

**If not:**
- The terminal closed, or the server went down, while this ran: run it again, before step 5. After a boot between its two moves step-ca runs with a new,
  empty database until you do, and answers.
- `FAILED: … was not written …; the database was not changed, and step-ca is stopped`: no space, or a file system that is read-only: correct it and run step 5.
- When there was no database before, an interrupted restore leaves none or, after a boot, an empty one: step 5 and *Back up* send you here until this block
  ends well.
- `FAILED: an earlier restore of a lost database did not finish`: `db.before-restore` is an empty one. Run `systemctl stop step-ca`, move `db` to a new
  name (`mv -T /var/lib/step-ca/db /var/lib/step-ca/db.aside`), then this block again.
- `FAILED: the CA does not run with that database, and there was none before`: that backup does not work: read the log lines, then do what the line says
  with another backup.
- `FAILED: an earlier restore did not finish`: `db.before-restore` is the database from before the restore, and `db` is the restored one or an empty one
  that a start made. Run `systemctl stop step-ca` and move `db` to a new name (`mv -T /var/lib/step-ca/db /var/lib/step-ca/db.aside`). Then either run this
  block again, for the database of the backup, or, for the one from before, `mv -T /var/lib/step-ca/db.before-restore /var/lib/step-ca/db` and step 5.
- `FAILED: … is not a folder that root alone can write to`: for `/etc/step-ca` run step 3 again; for `/var/lib` ask who changed it.
- `… is on another file system than it or a mount of its own`: somebody made `/var/lib/step-ca` a mount of its own after step 3: take it away (not tested), then this block.
- `FAILED: … of an earlier restore is there`: that restore finished, or `restore.started` was removed by hand: look which one you want, and move the other away.

### Uninstall

Run this to end the CA, or before a new root CA. First run *Back up the CA* and copy the file off the server if you may want the accounts, orders or
`ca.json` again (*Back up* refuses while a restore did not finish, and this block then too when `db.before-restore` is there): this removes the whole of `/var/lib/step-ca`, also, when they are there,
`db.before-restore`, `db.broken` and every other folder you moved aside there, and `/etc/step-ca`. No certificate stops working: each works until its own end, at the latest the intermediate CA's end, which
the block prints, and clients trust the root CA until you take it out of each of them. What ends is every new certificate and every renewal: move the apps
to another CA first. It stops step-ca, then removes the intermediate CA's key, the two programs, the database, the user `step`, the certificates,
`ca.json` and, last, the unit, by which the block knows this guide's CA: after an interruption, run it again. Backups
and snapshots keep what they hold, and `rm` does not erase a disk: whoever reads one that has the key can sign until the intermediate CA ends. Where there
is a `ca.json` it removes anything only with `CA_NAME` set to the name in it. You then have a server without the CA. Nothing brings it back.

<details>
<summary><b>Root shell on the CA server (bash or zsh)</b></summary>

```sh
CA_NAME="ca.k8s.example.com"
STEP_DIR="/etc/step-ca"
STATE_DIR="/var/lib/step-ca"
BIN_DIR="/usr/local/bin"
UNIT="/etc/systemd/system/step-ca.service"

MARK="# ACME-CA.md step 3"
STARTED="$STEP_DIR/restore.started"
vks_safe() { [ ! -L "$1" ] && stat -c '%U:%G %a' "$1" | grep -Ex 'root:[^ ]+ 7[0145][0145]' >/dev/null; }
vks_home() { getent passwd step | cut -d: -f6; }
OURS=no
HAVE=""
if [ -e "$STEP_DIR/config/ca.json" ]; then HAVE="$(jq -r '.dnsNames[0]' "$STEP_DIR/config/ca.json")" || HAVE=FAILED; fi
if [ -e "$UNIT" ]; then
  if grep -Fx "$MARK" "$UNIT" >/dev/null; then OURS=unit; fi
elif [ "$(vks_home)" = "$STATE_DIR" ]; then
  OURS=user
elif [ -d "$STEP_DIR" ] && LIST="$(ls -A "$STEP_DIR")" && [ -z "$(printf '%s\n' "$LIST" | grep -vxE 'next|next[.]new')" ]; then
  if [ ! -e "$STEP_DIR/next/intermediate.csr" ] || openssl req -in "$STEP_DIR/next/intermediate.csr" -noout -subject -nameopt RFC2253 </dev/null | grep -F "subject=CN=$CA_NAME intermediate CA " >/dev/null; then OURS=request; fi
fi
if [ "$(id -u)" != 0 ]; then
  echo "FAILED: not root: run sudo -i first"
elif [ ! -e "$STEP_DIR" ] && [ ! -e "$UNIT" ] && [ "$OURS" = no ]; then
  echo "kept: there is no CA of this guide on this server"
elif [ "$OURS" = no ]; then
  echo "FAILED: what is on this server is not this guide's CA, or not the one of $CA_NAME; nothing was removed"
elif [ "$OURS" = request ]; then
  if rm -rf "${STEP_DIR:?}/next" "${STEP_DIR:?}/next.new" && rmdir "$STEP_DIR"; then
    echo "ok: the request and its key are removed; step 3 was not done on this server"
  else
    echo "FAILED: $STEP_DIR was not removed (read the error above): run the block again"
  fi
elif [ -e "$STEP_DIR" ] && ! vks_safe "$STEP_DIR"; then
  echo "FAILED: $STEP_DIR is not a folder that root alone can write to: run step 3 again, which sets its owner and mode and says what to do with a link; nothing was removed"
elif [ -e "$STARTED" ] && [ -e "$STATE_DIR/db.before-restore" ]; then
  echo "FAILED: a restore did not finish and $STATE_DIR/db.before-restore may be the only whole database: go on with Restore the database, or remove $STARTED if you want none of it; nothing was removed"
elif ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif [ -n "$HAVE" ] && [ "$HAVE" != "$CA_NAME" ]; then
  echo "FAILED: this server's ca.json is not readable, or not the one of $CA_NAME; nothing was removed"
elif [ -z "$HAVE" ] && [ -e "$STEP_DIR/secrets/intermediate_ca_key" ]; then
  echo "FAILED: this server has a CA's key and no ca.json to read its name from (step 4 writes it again); nothing was removed"
elif systemctl cat step-ca </dev/null >/dev/null 2>&1 && ! systemctl disable --now step-ca </dev/null; then
  echo "FAILED: step-ca was not stopped (read the error above); nothing was removed"
elif systemctl is-active --quiet step-ca </dev/null; then
  echo "FAILED: step-ca still runs; nothing was removed"
else
  if [ -s "$STEP_DIR/certs/intermediate_ca.crt" ]; then openssl x509 -in "$STEP_DIR/certs/intermediate_ca.crt" -noout -subject -enddate; fi
  if ! rm -rf "${STEP_DIR:?}/secrets" "${STEP_DIR:?}/next" "${STEP_DIR:?}/next.new" "${STEP_DIR:?}/previous"; then
    echo "FAILED: a key in $STEP_DIR was not removed (read the error above): run the block again"
  elif { [ "$OURS" = unit ] && ! rm -f "${BIN_DIR:?}/step-ca" "${BIN_DIR:?}/step" "${BIN_DIR:?}/step-ca.new" "${BIN_DIR:?}/step.new"; } || ! rm -rf "${STATE_DIR:?}" "${STATE_DIR:?}-restore.new"; then
    echo "FAILED: the database or a program was not removed (read the error above): run the block again"
  elif [ "$(vks_home)" = "$STATE_DIR" ] && ! userdel step </dev/null; then
    echo "FAILED: the user step was not removed (read the error above): run the block again"
  elif ! rm -rf "${STEP_DIR:?}"; then
    echo "FAILED: $STEP_DIR was not removed (read the error above): run the block again"
  elif ! rm -f "${UNIT:?}" || ! systemctl daemon-reload </dev/null; then
    echo "FAILED: the unit was not removed (read the error above): run the block again"
  else
    echo "ok: the CA of $CA_NAME is removed; its certificates work until their end, at the latest the date above"
  fi
fi
```

</details>

**Expect:** `subject=…` and `notAfter=…` of the intermediate CA (when there is one), and `ok: the CA of ca.k8s.example.com is removed; …`. Run again:
`kept:`. To end the CA: then remove the CA's record and grants ([ACME-DNS.md](ACME-DNS.md)), and the root CA from the clients once no certificate of it is in
use. To replace the root CA: keep the record, the grants and the old root CA in the clients, and go on with step 9's order.

**If not:** `… or not the one of …`: you are on another server. `FAILED: a restore did not finish …`: go on with *Restore the database*, or remove
`restore.started` as the line says. Anything else: correct what `FAILED:` names and run the block again.

### Watch and upgrade

- **Watch** the intermediate CA's end date, `/health`, the clock, the disk, and certificates for names you did not grant. Send the server's log to
  another machine: whoever gets root here can change it.
- **Upgrade** step-ca only by a new pinned version: step 3 with its values, step 5, step 6.
- **What was issued**: read the names and dates of the certificates the CA signed in its log (`journalctl -u step-ca`); this page has no block
  yet that lists them.

## Not tested

- The way from an empty server to the first certificate by this page alone, on any real server: the blocks ran in a container and in a sandbox, where models
  stood in for systemd, the clock, DNS and the download.
- systemd: the unit's user, right, folders and limits, a start at boot, a stop that takes long, a service that keeps failing.
- A reboot or a power loss, of the server or while a block runs: only killed blocks and a model of a boot.
- Real media: folders of RAM disks stood in for them.
- A paste into a real root terminal after `sudo -i`, also over ssh, and with aliases.
- The root CA's owner's blocks on macOS and in WSL.
- The two blocks with `scp` against a real server, and carrying the files on a medium.
- A third copy of the root CA; two real media, and other drives than the blocks can tell from media.
- A user `step` that attacks the server while a block of root runs, besides the links and swaps that were planted.
- The passphrase, the copies and the network of the root CA's owner's machine as this page advises.
- Replacing the intermediate CA with cert-manager asking meanwhile, also one that has ended.
- Replacing the root CA; a lost CA server and a restore on a new one; a lost passphrase.
- A server where `/var/lib/step-ca` is a mount of its own.
- A `ca.json` corrected by hand, or taken out of a backup.
- Commands of this page that are not in a block: `mv`, `rm`, `chown` and `chmod` in the **If not** lists, besides moving `db` and `db.before-restore`.
- An upgrade to another version of step-ca.
- Another distribution than the container's (Prerequisites name two), and an aarch64 server.
- Restoring an older database, and what cert-manager then does.
- Many certificates that renew at the same time after an outage.
- Clocks more than 5 minutes apart.
- An order for a name that your DNS search list would complete.
- Windows and browsers as clients that check the intermediate CA's limits; Java and GnuTLS check the zone and not the limit to TLS servers
  ([CERTIFICATES.md](CERTIFICATES.md#what-all-three-share)).
- bind and the CA on two servers, a server for the CA alone, and the server under load.

## References

**Official Smallstep, OpenSSL and cert-manager documentation for this guide (step-ca 0.30.2)**

- Smallstep: [Install step-ca](https://smallstep.com/docs/step-ca/installation/), [Running step-ca in production](https://smallstep.com/docs/step-ca/certificate-authority-server-production/), [Configuration](https://smallstep.com/docs/step-ca/configuration/), [Policies](https://smallstep.com/docs/step-ca/policies/), [Templates](https://smallstep.com/docs/step-ca/templates/), [Revocation](https://smallstep.com/docs/step-ca/revocation/)
- OpenSSL: [x509v3_config](https://docs.openssl.org/3.0/man5/x509v3_config/) (`basicConstraints`, `extendedKeyUsage`, `nameConstraints`)
- cert-manager: [ACME](https://cert-manager.io/docs/configuration/acme/)

Back to [README](../README.md).
