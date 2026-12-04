# Sign certificates with the CA Cluster Issuer service

With this guide the Supervisor's own cert-manager signs TLS server certificates for apps in every
vSphere Namespace of one Supervisor. You make an intermediate CA (certificate authority) from your
root CA on your own machine and give it, with its key, to the CA Cluster Issuer, a Supervisor
Service. The service makes one ClusterIssuer, `ca-clusterissuer`, which every vSphere Namespace can
use. The certificates are Secrets in the vSphere Namespaces on the Supervisor: an app inside a VKS
cluster does not see them. Words: [GLOSSARY.md](GLOSSARY.md).

Option B of three ways to get certificates, and only for a Supervisor that one team uses (single
tenant): Broadcom says so too. It is not for an app in a VKS cluster, Harbor or ArgoCD:
[CERTIFICATES.md](CERTIFICATES.md) helps you choose.

> **Read before you start.** Any Edit or Owner user of any vSphere Namespace on this Supervisor can
> request a certificate from this service for any name its CA allows, and none is refused.

**Not run on our lab yet: step 1, registering, and the vSphere Client's install, change and uninstall;
the API install and update ran on our lab, before `-q` and `command` were added to their two curl lines.**

What you accept with it:

- cert-manager signs every name it is asked for, also one outside your zone. The intermediate CA's
  limits (step 3) are the only guard, and only clients can check them: OpenSSL, Go, Java and GnuTLS
  refuse a DNS name outside the zone (tested, with only the root CA trusted); Java and GnuTLS do not
  check the limit to TLS servers; Windows and browsers were not tested;
- while the service is installed, the CA key is on the Supervisor and in vCenter's record of the
  service, where the vSphere administrator can read it. Not tested: who else can read that record
  (users with the **Manage Supervisor Services on Supervisors** privilege), vCenter's backups and
  Supervisor backups. Uninstalling the service removes the key from vCenter's record; that it also
  removes the Supervisor's copy was not tested. Whoever copied the key can sign until the
  intermediate CA ends;
- nothing revokes a certificate it signed, unless you run a revocation service yourself: a
  certificate stays valid until it expires;
- after an uninstall, the certificates it signed cannot renew.

On Windows, run the blocks in WSL ([PREREQS.md](PREREQS.md#wsl-2-with-ubuntu)), logged in to the
Supervisor from WSL: Windows PowerShell has no `openssl`.

The steps:

1. [Check that this option fits your Supervisor](#1-check-that-this-option-fits-your-supervisor) (a vSphere administrator)
2. [Make a root CA (only if you have none)](#2-make-a-root-ca-only-if-you-have-none) (the CA's owner, on their machine)
3. [Make the service's intermediate CA](#3-make-the-services-intermediate-ca) (the CA's owner, on their machine)
4. [Write the service's values](#4-write-the-services-values) (the CA's owner, on the same machine)
5. [Register and install the service](#5-register-and-install-the-service) (a vSphere administrator)
6. [Check the service](#6-check-the-service) (a user of a vSphere Namespace)
7. [Request a certificate for an app](#7-request-a-certificate-for-an-app) (a user of a vSphere Namespace)
8. [Replace the intermediate CA before it ends](#8-replace-the-intermediate-ca-before-it-ends) (the CA's owner, a vSphere administrator and the users of the namespaces)
9. [Uninstall the service (optional)](#9-uninstall-the-service-optional) (a vSphere administrator)

## Prerequisites

- for steps 1, 5, 8 and 9, a vSphere administrator's SSO user, with a
  [Supervisor login](SUPERVISOR-LOGIN.md) ([VCF CLI](VCF.md)). Its step
  [Create Supervisor context with CA](SUPERVISOR-LOGIN.md#create-supervisor-context-with-ca) saves
  the vCenter CA, `~/.kube/vcenter-ca.pem`, that step 5's API way uses;
- for steps 6 to 8, a user with the **Namespaces Edit** or **Namespaces Owner** role on a vSphere
  Namespace ([NAMESPACE.md step 4](NAMESPACE.md#4-give-users-a-role)), logged in to the Supervisor
  ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md));
- in vCenter, for steps 5, 8 and 9, the privileges **Manage Supervisor Services** (to register and
  uninstall) and **Manage Supervisor Services on Supervisors** (to install), as Broadcom's pages name
  them; a vSphere administrator has them;
- a Harbor on the Supervisor: Broadcom's 9.1 pages list a regional Harbor, installed and configured,
  for adding and for installing a service. The service file this guide uses downloads the service
  from `projects.packages.broadcom.com`. Our lab had a Harbor on the Supervisor ([HARBOR.md](HARBOR.md));
  without one it was not tested;
- a Broadcom support account that can download **vSphere Supervisor Services**;
- [kubectl](KUBECTL.md), [jq, curl and openssl](PREREQS.md); openssl must be version 3 or later. On macOS the
  built-in `openssl` (LibreSSL) lacks what steps 2, 3, 4 and 6 use: install OpenSSL 3 with Homebrew
  (`brew install openssl@3`) and, in each terminal you use for this guide, run
  `PATH="$(brew --prefix openssl@3)/bin:$PATH"`;
- for step 8 only: [cmctl](https://cert-manager.io/docs/reference/cmctl/#installation), the
  cert-manager command line;
- the DNS zone of the apps (in this guide `apps.example.com`), never a zone that holds the name of
  vCenter, the Supervisor, Harbor, ArgoCD or your identity provider: every **Namespaces Edit** or
  **Namespaces Owner** user of any vSphere Namespace gets any name in it. It is this service's
  alone: no namespace's own intermediate CA and no ACME CA uses it, a zone above it or a zone inside
  it ([CERTIFICATES.md](CERTIFICATES.md#what-all-three-share));
- your organization's root CA, or step 2 to make one: its key for steps 3 and 8, its certificate
  for steps 3, 4, 6 and 8.

The connections this guide needs, for a firewall (all TCP, besides DNS; for a registry, also
the hosts in [Registry hosts](PREREQS.md#registry-hosts-for-a-firewall)):

| from | to | port | for |
|---|---|---|---|
| your browser | `support.broadcom.com` | 443 | downloading the service file (step 5) |
| your browser | vCenter (the vSphere Client) | 443 | registering, installing, changing and removing the service (steps 1, 5, 6, 8, 9) |
| your machine (laptop or jump box) | vCenter | 443 | the API way (steps 5 and 8) |
| your machine (laptop or jump box) | the Supervisor's address | 443 | kubectl and cmctl (steps 6, 7, 8, 9) |
| your machine (laptop or jump box) | `github.com`, `release-assets.githubusercontent.com` | 443 | cmctl (step 8 only) |
| the Supervisor | `projects.packages.broadcom.com` | 443 | the service's package (step 5) |

## 1. Check that this option fits your Supervisor

Do this before anything else. Use this option only if every user who has, or will get, **Namespaces
Edit** or **Namespaces Owner** on any vSphere Namespace of this Supervisor, also on namespaces made
later, may hold a certificate for any name in your apps' zone. Otherwise choose another option in
[CERTIFICATES.md](CERTIFICATES.md), for example
[a CA in one vSphere Namespace](CA-ISSUER-NAMESPACE.md).

**Not run on our lab yet: this step.**

1. In the vSphere Client, choose **Supervisor Management**, then the **Namespaces** tab. Open each
   namespace's **Permissions** tab and read who has **Can edit** or **Owner**.
2. Ask who will make namespaces on this Supervisor, or give users a role there, later.

**Expect:** every user and group you read may hold a certificate for any name in the zone.

**If not:** do not install the service.

## 2. Make a root CA (only if you have none)

Run this only if your organization has no root CA for these apps. It makes a root CA in
`~/vks-ca`: `root.crt`, which every client will trust, and `root.key`, which signs the
intermediate CAs. It changes nothing on the Supervisor, and replaces no root CA that is there. You
then have the root CA for step 3. After step 3, move `root.key` off this machine, to offline
media: only step 3 and step 8 need it, and it never goes to the Supervisor. Set `ROOT_CN` to the
name clients show for it, and `DAYS` to how many days it is valid.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
ROOT_CN="Example root CA"
CA_HOME="$HOME/vks-ca"
DAYS=3650

case "$(openssl verify -help 2>&1)" in
  *-no-CAstore*) OSSL=ok ;;
  *) OSSL=old ;;
esac
if [ "$OSSL" != ok ]; then
  echo "FAILED: this openssl is $(openssl version); it needs OpenSSL 3 or later (Prerequisites)"
elif [ -e "$CA_HOME/root.crt" ] || [ -e "$CA_HOME/root.key" ]; then
  echo "FAILED: $CA_HOME already holds a root CA; it was not replaced"
else
  (umask 077; mkdir -p "$CA_HOME")
  printf '%s\n' "[r]" "basicConstraints=critical,CA:TRUE" "keyUsage=critical,keyCertSign,cRLSign" "subjectKeyIdentifier=hash" > "$CA_HOME/root.ext"
  if (umask 077; openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -keyout "$CA_HOME/root.key" -out "$CA_HOME/root.crt" -days "$DAYS" -subj "/CN=$ROOT_CN" -extensions r -config "$CA_HOME/root.ext"); then
    chmod 644 "$CA_HOME/root.crt"
    openssl x509 -in "$CA_HOME/root.crt" -noout -subject -enddate
  else
    rm -f "$CA_HOME/root.key" "$CA_HOME/root.crt"
    echo "FAILED: the root CA was not made (see the error above)"
  fi
fi
```

</details>

**Expect:** a line of `-----` while the key is made, then `subject=CN = Example root CA` or
`subject=CN=Example root CA` (your `ROOT_CN`; OpenSSL builds differ in the spaces) and `notAfter=` with the date it ends.

**If not:**
- `FAILED: this openssl is …`: install OpenSSL 3 or later (on macOS as in Prerequisites); a
  `not found` line for `openssl`: install it ([PREREQS.md](PREREQS.md)).
- `FAILED: … already holds a root CA`: use that root CA in step 3, or set `CA_HOME` to another
  folder.
- `FAILED: the root CA was not made`: read the `openssl` error above it.

## 3. Make the service's intermediate CA

Run this on the machine that holds your root CA's key, before you install the service, and again
for each replacement (step 8) with a new `CA_DIR`. It makes an intermediate CA signed by your root CA
that may sign only TLS server certificates (`serverAuth`), only for names under `APPS_ZONE`, for no
IPv4 or IPv6 address, no URI and no e-mail address, and no further CA (`pathlen:0`). These limits
are the only guard: the service signs every request. It writes `intermediate.crt` and
`intermediate.key` to `CA_DIR`, and changes nothing on the Supervisor. You then have the CA for the
service's values in step 4. Set `APPS_ZONE` to your apps' DNS zone (this service's alone, and never a
zone that holds the name of vCenter, the Supervisor, Harbor, ArgoCD or your identity provider:
Prerequisites), `ROOT_CRT` and `ROOT_KEY` to your root CA's files,
`CA_NAME` to the name in its subject, `CA_DIR` to a new folder, and `DAYS` to how many days it is
valid (no longer than the root CA).

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
CA_NAME="ca-clusterissuer"
APPS_ZONE="apps.example.com"
ROOT_CRT="$HOME/vks-ca/root.crt"
ROOT_KEY="$HOME/vks-ca/root.key"
CA_DIR="$HOME/vks-ca/clusterissuer"
DAYS=1095

case "$(openssl verify -help 2>&1)" in
  *-no-CAstore*) OSSL=ok ;;
  *) OSSL=old ;;
esac
if [ "$OSSL" != ok ]; then
  echo "FAILED: this openssl is $(openssl version); it needs OpenSSL 3 or later (Prerequisites)"
elif [ -e "$CA_DIR/intermediate.crt" ]; then
  echo "FAILED: $CA_DIR/intermediate.crt exists; this folder has an intermediate CA already"
elif [ ! -s "$ROOT_CRT" ] || [ ! -s "$ROOT_KEY" ]; then
  echo "FAILED: no root CA at $ROOT_CRT and $ROOT_KEY"
else
  (umask 077; mkdir -p "$CA_DIR")
  printf '%s\n' "[i]" "basicConstraints=critical,CA:TRUE,pathlen:0" "keyUsage=critical,keyCertSign,cRLSign" "extendedKeyUsage=serverAuth" "nameConstraints=critical,permitted;DNS:$APPS_ZONE,permitted;URI:.invalid,permitted;email:.invalid,excluded;IP:0.0.0.0/0.0.0.0,excluded;IP:0:0:0:0:0:0:0:0/0:0:0:0:0:0:0:0" "subjectKeyIdentifier=hash" "authorityKeyIdentifier=keyid" > "$CA_DIR/intermediate.ext"
  if (umask 077; openssl req -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes -keyout "$CA_DIR/intermediate.key" -out "$CA_DIR/intermediate.csr" -subj "/CN=$CA_NAME intermediate CA") \
    && openssl x509 -req -in "$CA_DIR/intermediate.csr" -CA "$ROOT_CRT" -CAkey "$ROOT_KEY" -set_serial "0x$(openssl rand -hex 8)" -days "$DAYS" -extfile "$CA_DIR/intermediate.ext" -extensions i -out "$CA_DIR/intermediate.crt"; then
    rm -f "$CA_DIR/intermediate.csr"
    chmod 644 "$CA_DIR/intermediate.crt"
    openssl x509 -in "$CA_DIR/intermediate.crt" -noout -subject -enddate -ext basicConstraints,extendedKeyUsage,nameConstraints
  else
    rm -f "$CA_DIR/intermediate.key" "$CA_DIR/intermediate.csr" "$CA_DIR/intermediate.crt"
    echo "FAILED: the intermediate CA was not made (see the error above)"
  fi
fi
```

</details>

**Expect:** a line of `-----`, `Certificate request self-signature ok`, then
`subject=CN = ca-clusterissuer intermediate CA` (or `subject=CN=…`, without spaces) twice and `notAfter=` with the date it ends; then
`CA:TRUE, pathlen:0`, `TLS Web Server Authentication`, under `Permitted:` the lines
`DNS:apps.example.com` (your `APPS_ZONE`), `URI:.invalid` and `email:.invalid`, and under
`Excluded:` the lines `IP:0.0.0.0/0.0.0.0` and `IP:0:0:0:0:0:0:0:0/0:0:0:0:0:0:0:0`.

**If not:**
- `FAILED: this openssl is …`: as in step 2.
- `FAILED: … exists`: this folder has its intermediate CA already; go on with step 4. For a new
  one (step 8), set `CA_DIR` to a new folder.
- `FAILED: no root CA …`: set `ROOT_CRT` and `ROOT_KEY` to your root CA's files, or make one in
  step 2.
- `FAILED: the intermediate CA was not made`: read the `openssl` error above it; a wrong root key
  for `ROOT_CRT` shows as a key that does not match.

## 4. Write the service's values

Run this after step 3, on the same machine, to make the two values the service needs: `tls_crt`, your
intermediate CA's certificate followed by your root CA's, and `tls_key`, the intermediate CA's key,
each base64-encoded on one line. With the root in `tls_crt`, every certificate's Secret names your
root CA in `ca.crt`. It writes them to `ca-clusterissuer-values.yaml` in `CA_DIR`, readable only by
you, and prints only the file's path and the length of each line, never the key. A file that is there
already is not replaced. You then have the file step 5 gives the service.
Set `CA_DIR` and `ROOT_CRT` as in step 3.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
CA_DIR="$HOME/vks-ca/clusterissuer"
ROOT_CRT="$HOME/vks-ca/root.crt"

case "$(openssl verify -help 2>&1)" in
  *-no-CAstore*) OSSL=ok ;;
  *) OSSL=old ;;
esac
VALUES="$CA_DIR/ca-clusterissuer-values.yaml"
if [ "$OSSL" != ok ]; then
  echo "FAILED: this openssl is $(openssl version); it needs OpenSSL 3 or later (Prerequisites); nothing was written"
elif [ -e "$VALUES" ]; then
  echo "FAILED: $VALUES exists; it was not replaced"
elif [ ! -s "$CA_DIR/intermediate.crt" ] || [ ! -s "$CA_DIR/intermediate.key" ] || [ ! -s "$ROOT_CRT" ]; then
  echo "FAILED: no intermediate CA in $CA_DIR, or no root CA at $ROOT_CRT (step 3)"
elif ! openssl verify -no-CApath -no-CAstore -CAfile "$ROOT_CRT" "$CA_DIR/intermediate.crt" >/dev/null 2>&1; then
  echo "FAILED: with only $ROOT_CRT, $CA_DIR/intermediate.crt does not check out"
elif ! CRT64="$(cat "$CA_DIR/intermediate.crt" "$ROOT_CRT" | openssl base64 -A)" || ! KEY64="$(openssl base64 -A -in "$CA_DIR/intermediate.key")" \
     || [ -z "$CRT64" ] || [ -z "$KEY64" ]; then
  echo "FAILED: the values were not made (see the error above)"
elif (umask 077; printf 'tls_crt: %s\ntls_key: %s\n' "$CRT64" "$KEY64" > "$VALUES"); then
  echo "values written: $VALUES (tls_crt ${#CRT64} characters, tls_key ${#KEY64} characters)"
  ls -l "$VALUES"
else
  rm -f "$VALUES"
  echo "FAILED: $VALUES was not written"
fi
unset CRT64 KEY64
```

</details>

**Expect:** `values written: …/ca-clusterissuer-values.yaml (tls_crt <n> characters, tls_key <n>
characters)` and a line starting `-rw-------`.

**If not:**
- `FAILED: … exists`: the file of an earlier run. If step 6 passed with it, delete it and
  `intermediate.key` now (step 6's last line). Otherwise use it in step 5.
- `FAILED: this openssl is …`: as in step 2.
- `FAILED: no intermediate CA …` or `… does not check out`: run step 3 with this `CA_DIR` and your
  root CA's files.

## 5. Register and install the service

Do this once per Supervisor, after step 4. Registering adds the service to vCenter; installing it
gives the Supervisor your values, and the Supervisor's cert-manager then has the ClusterIssuer
`ca-clusterissuer`. Register it first, then install it in the vSphere Client or through the vCenter
API.

Before you start, move `root.key` off the machine of steps 2 to 4 (step 2). If the CA's owner and the
vSphere administrator are two people, or use two machines, the CA's owner gives the administrator
`ca-clusterissuer-values.yaml` only, never `intermediate.key`: on a disk or with `scp`, never through
chat, mail or a shared folder, since it holds the CA key. The administrator keeps it in a folder of
their own (`CA_DIR` below), readable only by them (`chmod 600`), and deletes it there when step 6 passes.

**Not run on our lab yet: the vSphere Client steps below; they follow Broadcom's 9.1 pages
(References). The [API way](#install-it-through-the-vcenter-api) ran on our lab, before `-q` and `command` were
added to its two curl lines.** Pictures of such
windows, for Harbor: [HARBOR.md steps 5 and 6](HARBOR.md#5-register-the-service-with-vcenter).

### Register it

1. On [support.broadcom.com](https://support.broadcom.com), in **My Downloads**, search for `vSphere
   Supervisor Services` and download the CA Cluster Issuer 9.1.2 file with **legacy** in its name
   (it downloads the service from `projects.packages.broadcom.com`; the other one needs a VCF
   Software Depot and is not covered).
2. In the vSphere Client, choose **Supervisor Management** (Broadcom's pages call it **Kubernetes
   Infrastructure**), then **Services**, and select your vCenter in the drop-down menu at the top. If a
   **CA Cluster Issuer** card is already there, go on with the install.
3. Drag the file onto the **Add New Service** card, click **NEXT**, accept the license agreement if
   there is one, and click **FINISH**.

**Expect:** a **CA Cluster Issuer** card with **Status: Active**.

**If not:** the file is refused: you chose the wrong file, or your user may not manage Supervisor
Services.

### Install it in the vSphere Client

1. On the **CA Cluster Issuer** card, choose **ACTIONS** → **Manage Service**.
2. Keep **Install Version** 9.1.2, select your Supervisor and click **NEXT**. The vSphere Client
   checks that the version fits the Supervisor: an error must be solved first, a warning must be
   acknowledged.
3. Open `ca-clusterissuer-values.yaml` (step 4) in an editor on the browser's machine, copy
   everything, paste it into the **YAML Service Config** field, and click **FINISH**. If you copied
   the file to that machine, delete it there when step 6 passes. The file holds
   the CA key: switch off clipboard history, clipboard sync and the remote-desktop clipboard first,
   and do not share your screen.
4. Run [HARBOR.md *Empty the clipboard*](HARBOR.md#empty-the-clipboard).
5. Choose the **Supervisors** tab, select your Supervisor, then **Configure** → **Supervisor
   Services** → **Overview**, tab **INSTALLED**.

**Expect:** the CA Cluster Issuer's **Status** goes from **Configuring** to **Configured**. Go on
with step 6.

**If not:** `ReconcileFailed`: the values are missing or wrong (Broadcom KB 416664): delete
the values file, write it again with step 4 and give it to the service as in step 8, item 2.

### Install it through the vCenter API

Run this instead of the vSphere Client's install, after the service is registered, on the machine
that holds the values file (step 4). First type your SSO password: this block only asks for it, and changes nothing.

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'SSO password: '; IFS= read -rs SSO_PASSWORD; echo
```

**Expect:** a new prompt, with nothing of the password shown.

**If not:** the line `SSO password:` stays: it waits for your password and Enter.

Then, in the same terminal, run this: it signs in to vCenter, sends it the values file, and signs
out. vCenter then installs the service on the Supervisor (`ACTION="install"`), or gives an installed
one new values (`ACTION="update"`, step 8). The key is not put on the clipboard, the screen or a
command line, and the block forgets the password before it signs in. Set `VCENTER_FQDN` to vCenter's
address, `VCENTER_CA` to the vCenter CA file, `SSO_USER` to the vSphere administrator's SSO user and
`CA_DIR` to the folder of `ca-clusterissuer-values.yaml`. Never read the service's record in vCenter's API on a shared screen or into a
file: it holds the CA key.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VCENTER_FQDN="vcenter.example.com"
VCENTER_CA="$HOME/.kube/vcenter-ca.pem"
SSO_USER="administrator@vsphere.local"
SERVICE_ID="ca-clusterissuer.vsphere.vmware.com"
SERVICE_VERSION="9.1.2"
CA_DIR="$HOME/vks-ca/clusterissuer"
ACTION="install"

VALUES="$CA_DIR/ca-clusterissuer-values.yaml"
S=""
vks_api() ( unset SSLKEYLOGFILE; command curl -q -sS --connect-timeout 20 --max-time 60 --cacert "$VCENTER_CA" -K "$S/session" "$@" )
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif ! S="$(mktemp -d)" || [ -z "$S" ]; then
  echo "FAILED: no temporary folder (mktemp); nothing was changed"; S=""
elif [ -z "$SSO_PASSWORD" ]; then
  echo "FAILED: no password in this terminal; run the password line above"
elif [ ! -s "$VCENTER_CA" ] || [ ! -s "$VALUES" ]; then
  echo "FAILED: not found: $VCENTER_CA or $VALUES (step 4)"
elif [ "$ACTION" != install ] && [ "$ACTION" != update ]; then
  echo "FAILED: ACTION must be install or update"
else
  B64="$(printf '%s:%s' "$SSO_USER" "$SSO_PASSWORD" | base64 | tr -d '\n')"; unset SSO_PASSWORD
  TOK="$(unset SSLKEYLOGFILE; printf 'header = "Authorization: Basic %s"\n' "$B64" | command curl -q -sS --connect-timeout 20 --max-time 60 --cacert "$VCENTER_CA" -X POST -K - "https://${VCENTER_FQDN}/api/session" | tr -d '"')"; unset B64
  case "$TOK" in
    ""|*"{"*|*" "*) LOGIN="no"; TOK="$(printf '%s' "$TOK" | head -c 300)" ;;
    *) LOGIN="yes"; (umask 077; printf 'header = "vmware-api-session-id: %s"\n' "$TOK" > "$S/session") ;;
  esac
  MOID=""; N=""; CL=""; CLR=1
  if [ "$LOGIN" = "yes" ]; then
    CL="$(vks_api "https://${VCENTER_FQDN}/api/vcenter/namespace-management/clusters")"; CLR=$?
    N="$(printf '%s' "$CL" | jq -e 'if type == "array" then length else error("not a list") end' 2>/dev/null)"
    [ "$N" = 1 ] && MOID="$(printf '%s' "$CL" | jq -r '.[0].cluster // empty')"
  fi
  if [ "$LOGIN" = "no" ]; then
    printf 'FAILED: no vCenter session: the sign-in was refused or vCenter was not reached (answer: %s); a refused sign-in counts toward the SSO lock-out, so wait before you try again; nothing was changed\n' "$TOK"
  elif [ "$CLR" -ne 0 ] || [ -z "$N" ]; then
    printf 'FAILED: the list of Supervisors was not read (answer: %s); nothing was changed\n' "$(printf '%s' "$CL" | head -c 300)"
  elif [ -z "$MOID" ]; then
    echo "FAILED: vCenter lists $N Supervisor clusters; this block works on a vCenter with exactly one; nothing was changed"
  else
    if [ "$ACTION" = install ]; then
      M=POST; URL="https://${VCENTER_FQDN}/api/vcenter/namespace-management/clusters/${MOID}/supervisor-services"; PRE="$(printf '{"supervisor_service":"%s","version":"%s",' "$SERVICE_ID" "$SERVICE_VERSION")"
    else
      M=PUT; URL="https://${VCENTER_FQDN}/api/vcenter/namespace-management/clusters/${MOID}/supervisor-services/${SERVICE_ID}"; PRE="$(printf '{"version":"%s",' "$SERVICE_VERSION")"
    fi
    OUT="$( { printf '%s"yaml_service_config":"' "$PRE"; openssl base64 -A -in "$VALUES"; printf '"}'; } | vks_api -X "$M" -H 'Content-Type: application/json' --data-binary @- -w '\n%{http_code}' "$URL")"; RC=$?
    CODE="$(printf '%s\n' "$OUT" | tail -n 1)"; BODY="$(printf '%s\n' "$OUT" | sed '$d')"
    if [ "$RC" -ne 0 ] || [ "$CODE" = 000 ]; then
      printf 'FAILED: the %s was cut (curl rc %s, HTTP %s): NOT confirmed; check CA Cluster Issuer in the vSphere Client before you run this again\n' "$ACTION" "$RC" "$CODE"
    else
      case "$CODE" in
        2??) echo "$ACTION accepted (HTTP $CODE): watch CA Cluster Issuer in the vSphere Client until it is Configured, then step 6" ;;
        *) WHY="$(printf '%s' "$BODY" | jq -r '[.error_type // empty, (.messages[]?.default_message // empty)] | join(": ")' 2>/dev/null)"
           [ -n "$WHY" ] || WHY="$(printf '%s' "$BODY" | head -c 300)"
           printf 'FAILED: the %s was refused (HTTP %s): %s\n' "$ACTION" "$CODE" "${WHY:-no answer text}" ;;
      esac
    fi
    unset OUT BODY
  fi
  if [ "$LOGIN" = "yes" ]; then vks_api -X DELETE -o /dev/null "https://${VCENTER_FQDN}/api/session"; fi; unset TOK
fi
if [ -n "$S" ]; then rm -rf "$S"; fi
```

</details>

**Expect:** a line that starts `install accepted (HTTP 204)` (`update accepted (HTTP 204)` with
`ACTION="update"`). Some minutes later the CA Cluster Issuer is **Configured** in the vSphere Client:
select your Supervisor, then **Configure** → **Supervisor Services** → **Overview**, tab
**INSTALLED**. **Not run on our lab yet: this look in the vSphere Client; on our lab a read through the
vCenter API showed the service configured.**

**If not:**
- `MISSING: jq`, `FAILED: no temporary folder …`, `FAILED: no password …`, `FAILED: not found …` or
  `FAILED: ACTION must be …`: fix what it names; nothing was sent. The terminal still holds the
  password: run this block again, or run `unset SSO_PASSWORD`.
- `FAILED: no vCenter session …`: the user or password is wrong, or vCenter is not reached; a refused
  sign-in counts toward the SSO lock-out.
- `FAILED: the list of Supervisors was not read …`: read the answer; nothing was changed.
- `FAILED: vCenter lists <n> Supervisor clusters …`: this block handles a vCenter with one Supervisor
  on one vSphere cluster; use the vSphere Client.
- `FAILED: the install was refused …` or `FAILED: the update was refused …`: read vCenter's reason.
  Check that the service is registered, and whether it is installed already: `install` is for one
  that is not, `update` for one that is.
- `FAILED: the install was cut …` or `FAILED: the update was cut …`: it may have been done. Look at
  CA Cluster Issuer in the vSphere Client before you run the block again.

## 6. Check the service

Run this after step 5, and after each replacement (step 8), before an app uses the service, to see
that OpenSSL accepts the names of your zone and refuses a name outside it (other clients:
[CERTIFICATES.md](CERTIFICATES.md#what-all-three-share)). Run it as a user with **Namespaces Edit**
or **Namespaces Owner** on a vSphere Namespace. It asks the service's ClusterIssuer `ca-clusterissuer` for two test certificates,
one for a name under `APPS_ZONE` and one for `OUTSIDE_NAME`, and checks each, with the intermediate
CA it came with, against your root CA. The service signs both: only the check shows which one
OpenSSL refuses. At its end it deletes the two test Certificates and their Secrets. You then know
that the chain is right and the intermediate CA limits the names. Set `VSPHERE_NAMESPACE`,
`APPS_ZONE` and `ROOT_CRT` to yours, `SUPERVISOR_CONTEXT` to your login's name for the Supervisor,
and `OUTSIDE_NAME` to a name outside the zone, for example your vCenter's.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
APPS_ZONE="apps.example.com"
OUTSIDE_NAME="vcenter.example.com"
ROOT_CRT="$HOME/vks-ca/root.crt"

case "$(openssl verify -help 2>&1)" in
  *-no-CAstore*) OSSL=ok ;;
  *) OSSL=old ;;
esac
T="$(mktemp -d)"
if [ "$OSSL" != ok ]; then
  echo "FAILED: this openssl is $(openssl version); it needs OpenSSL 3 or later (Prerequisites); nothing was created"
elif ! L="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get certificates.cert-manager.io,secrets ca-check-inside ca-check-outside ca-check-inside-tls ca-check-outside-tls --ignore-not-found -o name)"; then
  echo "FAILED: cannot read the namespace (see the error above); nothing was created"
elif [ -n "$L" ]; then
  echo "FAILED: left by an earlier check, delete it first: $L"
elif ! printf '%s\n' "apiVersion: cert-manager.io/v1" "kind: Certificate" "metadata:" "  name: ca-check-inside" "  namespace: $VSPHERE_NAMESPACE" "spec:" "  secretName: ca-check-inside-tls" "  commonName: ca-check.$APPS_ZONE" "  dnsNames: [\"ca-check.$APPS_ZONE\"]" "  duration: 1h" "  issuerRef:" "    kind: ClusterIssuer" "    name: ca-clusterissuer" \
    "---" "apiVersion: cert-manager.io/v1" "kind: Certificate" "metadata:" "  name: ca-check-outside" "  namespace: $VSPHERE_NAMESPACE" "spec:" "  secretName: ca-check-outside-tls" "  commonName: $OUTSIDE_NAME" "  dnsNames: [\"$OUTSIDE_NAME\"]" "  duration: 1h" "  issuerRef:" "    kind: ClusterIssuer" "    name: ca-clusterissuer" \
    | kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" create -f -; then
  echo "FAILED: the test Certificates were not created (see the error above)"
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" delete certificates.cert-manager.io ca-check-inside ca-check-outside --ignore-not-found
else
  i=0; R=""
  while [ "$i" -lt 12 ]; do
    i=$((i+1)); sleep 10
    R="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get certificates.cert-manager.io ca-check-inside ca-check-outside -o jsonpath='{range .items[*]}{.status.conditions[?(@.type=="Ready")].status}{" "}{end}')"
    case "$R" in *True*True*) break ;; esac
  done
  for n in inside outside; do
    if kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get secret "ca-check-$n-tls" -o go-template='{{with index .data "tls.crt"}}{{base64decode .}}{{end}}' > "$T/$n.crt" && [ -s "$T/$n.crt" ]; then
      echo "== $n:"
      openssl x509 -in "$T/$n.crt" -noout -subject -issuer -ext subjectAltName
      openssl verify -no-CApath -no-CAstore -CAfile "$ROOT_CRT" -untrusted "$T/$n.crt" "$T/$n.crt"
      kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get secret "ca-check-$n-tls" -o go-template='{{with index .data "ca.crt"}}{{base64decode .}}{{end}}' > "$T/$n-ca.crt"
      printf 'ca.crt: '; openssl x509 -in "$T/$n-ca.crt" -noout -subject || echo "FAILED: no ca.crt in ca-check-$n-tls"
    else
      echo "FAILED: no certificate in ca-check-$n-tls after $((i*10)) s (Ready: $R)"
    fi
  done
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" delete certificates.cert-manager.io ca-check-inside ca-check-outside
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" delete secret ca-check-inside-tls ca-check-outside-tls --ignore-not-found
fi
rm -rf "$T"
```

</details>

**Expect:** two `created` lines, then under `== inside:` `subject=CN = ca-check.apps.example.com`,
`issuer=CN = ca-clusterissuer intermediate CA` (some builds print no spaces around `=`), `DNS:ca-check.apps.example.com`, a line ending in
`inside.crt: OK` and `ca.crt: subject=CN = Example root CA` (your root CA); under `== outside:`
`DNS:vcenter.example.com` (your `OUTSIDE_NAME`),
`error 47 at 0 depth lookup: permitted subtree violation`, `verification failed` and the same
`ca.crt:` line; then four `deleted` lines.

When it passes, delete `intermediate.key` and `ca-clusterissuer-values.yaml` from `CA_DIR`, and the
values file from every machine it was copied to, also the browser's: vCenter keeps the service's
copy, and step 8 makes a new key. Keep `intermediate.crt`.

**If not:**
- `FAILED: this openssl is …`: as in step 3.
- `outside.crt: OK`: the intermediate CA does not limit the names; check the `Permitted:` lines of
  step 3. Uninstall the service (step 9): its certificates are not limited.
- `inside.crt` fails with `unable to get local issuer certificate`: `ROOT_CRT` is not the root CA
  that signed the intermediate CA.
- `ca.crt:` names the intermediate CA: `tls_crt` holds the intermediate CA without your root CA
  after it; delete the values file, write it again with step 4 and give it to the service (step 8,
  item 2).
- `FAILED: no certificate in …`: the service is not ready. In the vSphere Client, select the
  Supervisor, **Configure** → **Supervisor Services** → **Overview**, tab **INSTALLED**, and read the
  CA Cluster Issuer's **Status** (**Configured** when it works; for `ReconcileFailed` see step 5's
  **If not**); and read
  `kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" describe certificaterequests.cert-manager.io`.
- `FAILED: left by an earlier check …`: delete what it names (`kubectl … delete <name>` with the
  same `--kubeconfig` and `-n`), then run the block again.
- `Unauthorized`: run [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login).
  `Forbidden`: your user has no **Namespaces Edit** or **Namespaces Owner** role on this namespace.

## 7. Request a certificate for an app

Run this, as a user with **Namespaces Edit** or **Namespaces Owner** on its vSphere Namespace, for
each app there that serves HTTPS under your zone. It creates a cert-manager Certificate that asks the service's ClusterIssuer `ca-clusterissuer`
for a certificate for `APP_HOST`; cert-manager writes it, with its key and the intermediate CA, to
the Secret `SECRET_NAME`, which the app then reads. Run again,
it changes nothing that is already right. You then have the app's certificate in the namespace.
Set `CERT_NAME`, `SECRET_NAME` to the Secret the app reads, and `APP_HOST` to the app's name
under your zone. `SECRET_NAME` must not be a Secret that another tool writes: cert-manager and
that tool would overwrite each other.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
CERT_NAME="my-app"
SECRET_NAME="my-app-tls"
APP_HOST="my-app.apps.example.com"

if printf '%s\n' "apiVersion: cert-manager.io/v1" "kind: Certificate" "metadata:" "  name: $CERT_NAME" "  namespace: $VSPHERE_NAMESPACE" "spec:" "  secretName: $SECRET_NAME" "  commonName: $APP_HOST" "  dnsNames: [\"$APP_HOST\"]" "  issuerRef:" "    kind: ClusterIssuer" "    name: ca-clusterissuer" \
  | kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" apply -f -; then
  i=0; R=""
  while [ "$i" -lt 12 ]; do
    i=$((i+1)); sleep 10
    R="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get certificates.cert-manager.io "$CERT_NAME" -o jsonpath='{.status.conditions[?(@.type=="Ready")].status}')"
    [ "$R" = "True" ] && break
  done
  echo "Ready: $R"
else
  echo "FAILED: the Certificate $CERT_NAME was not created (see the error above)"
fi
```

</details>

**Expect:** `certificate.cert-manager.io/my-app created` (`unchanged` when run again), then
`Ready: True`.

**If not:**
- `Ready:` with nothing or `False`: read
  `kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" describe certificate my-app`;
  run step 6 to check the service.
- `APP_HOST` outside your zone: cert-manager still writes a certificate, and clients that check the
  limits refuse it (step 6). Use a name under the zone.

Each client must trust your root CA's certificate once, never the intermediate CA's:
[CERTIFICATES.md](CERTIFICATES.md#what-all-three-share) says how.

## 8. Replace the intermediate CA before it ends

cert-manager does not stop a certificate from outliving the intermediate CA that signed it, and a
client refuses it once the intermediate CA has ended. So replace the intermediate CA at least one
certificate lifetime (the Certificates' `duration`) before the `notAfter` date step 3 printed, or
when you think its key has been seen. You never need the old key.

Replacing the intermediate CA does not stop the old key: clients that trust your root CA accept what
it signs until the old intermediate CA's `notAfter`. If the key has been seen, stopping it earlier
needs clients that no longer trust your root CA.

1. Make a new intermediate CA and its values: step 3, then step 4, both with `CA_DIR` set to a new
   folder, for example `$HOME/vks-ca/clusterissuer-2`.
2. Give the service the new values, one of two ways:
   - through the vCenter API: step 5's two API blocks, with `ACTION="update"` and the new `CA_DIR`;
   - in the vSphere Client: select the Supervisor, then **Configure** → **Supervisor Services** →
     **Overview**, tab **INSTALLED**. Select **CA Cluster Issuer**, click **MANAGE**, keep the
     installed version, go on to the **YAML Service Config** field (Broadcom KB 416664 calls it
     **Optional Values**), replace its whole content with the new file's, and click **FINISH**. The
     field can show the CA key: do not share your screen. Then empty the clipboard as in step 5.
     **Not run on our lab yet: this vSphere Client way; the API way ran, before `-q` and `command` were
     added to its curl lines.**
3. New certificates are now signed by the new intermediate CA; those the service signed before keep
   the old one until they are renewed. Step 9's block lists them. Ask the **Namespaces Edit** or
   **Namespaces Owner** users of each namespace on the list to renew each certificate by name (not
   `--all`, which also renews certificates of other issuers):
   `cmctl renew --kubeconfig "$HOME/.kube/supervisor.kubeconfig" -n my-namespace my-app`. It prints
   `Manually triggered issuance of Certificate my-namespace/my-app`.
4. Run step 6 again.
5. When step 6 passes, delete `intermediate.key` and `ca-clusterissuer-values.yaml` from the new
   folder, from the old one if they are still there, and from every machine they were copied to, also
   the browser's. Keep the old `intermediate.crt` until every
   certificate it signed has been renewed.

## 9. Uninstall the service (optional)

After the uninstall the certificates it signed stay valid until they expire, but cert-manager cannot
renew them: the renewal waits with `Referenced "ClusterIssuer" not found`.

Run this before you uninstall, and for step 8, as a vSphere administrator, to see which certificates
use the service. It lists every Certificate on this Supervisor that names the ClusterIssuer
`ca-clusterissuer`, and changes nothing. It sees Certificates only, not a CertificateRequest that a
user made directly. You then know whom to tell: the owners of those namespaces
move these certificates to another issuer ([a CA in their vSphere
Namespace](CA-ISSUER-NAMESPACE.md)) or delete them. Set `SUPERVISOR_CONTEXT` to your Supervisor
login's name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"

if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif ! L="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get certificates.cert-manager.io -A -o json)"; then
  echo "FAILED: cannot list the Certificates (see the error above); do not uninstall yet"
elif ! U="$(printf '%s' "$L" | jq -r '.items[] | select(.spec.issuerRef.kind == "ClusterIssuer" and .spec.issuerRef.name == "ca-clusterissuer") | "\(.metadata.namespace)/\(.metadata.name)"')"; then
  echo "FAILED: the list was not read (see the error above); do not uninstall yet"
elif [ -n "$U" ]; then
  printf '%s\n' "$U" | sed 's/^/uses ca-clusterissuer: /'
  echo "move these first; then uninstall"
else
  echo "no Certificate names ca-clusterissuer on this Supervisor"
fi
```

</details>

**Expect:** `no Certificate names ca-clusterissuer on this Supervisor`, or a `uses
ca-clusterissuer: <namespace>/<name>` line for each certificate still on the service.

**If not:**
- `MISSING: jq`: install it ([PREREQS.md](PREREQS.md)).
- `FAILED: …`: read the error above it. `Unauthorized`: run
  [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login). `Forbidden`: your
  user is not a vSphere administrator; ask one to run it.

When the list is empty, uninstall the service. **Not run on our lab yet: these vSphere Client steps;
they follow Broadcom's 9.1 page (References). Our lab removed the service through the vCenter API.**

1. In the vSphere Client, choose **Supervisor Management** (Broadcom's pages call it **Kubernetes
   Infrastructure**), the **Supervisors** tab, and select your Supervisor.
2. Choose **Configure** → **Supervisor Services** → **Overview**, tab **INSTALLED**.
3. Select **CA Cluster Issuer**, click **UNINSTALL** and confirm.

**Expect:** **CA Cluster Issuer** disappears from the list, and the block above still prints
`no Certificate names ca-clusterissuer on this Supervisor`.

**If not:** **CA Cluster Issuer** is still in the list: wait some minutes and look again.

The uninstall removes the key from vCenter's record; that it also removes the Supervisor's copy was
not tested, nor were vCenter's and Supervisor backups. The copies you kept (the values file,
`intermediate.key`, backups) are yours to destroy. Clients that trust your root CA accept
the intermediate CA until its `notAfter`. The service stays registered in vCenter; to remove that
too, see *Delete a Supervisor Service* in References.

## References

**Official Broadcom (VCF 9.1), cert-manager and OpenSSL documentation for this guide**

- Broadcom: [Add a Supervisor Service to vCenter](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-supervisor-services-with-vsphere-iaas-control-plane/supervisor-service-life-cycle-management-and-consumption/add-a-vsphere-services-to-vcenter-server.html), [Install a Supervisor Service on a Supervisor](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-supervisor-services-with-vsphere-iaas-control-plane/supervisor-service-life-cycle-management-and-consumption/install-a-supervisor-service-on-supervisors.html) (step 5), [Uninstall a Supervisor Service from a Supervisor](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-supervisor-services-with-vsphere-iaas-control-plane/supervisor-service-life-cycle-management-and-consumption/uninstall-a-supervisor-service-version-from-a-supervisor.html), [Delete a Supervisor Service](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-supervisor-services-with-vsphere-iaas-control-plane/supervisor-service-life-cycle-management-and-consumption/delete-a-vsphere-service.html) (step 9)
- Broadcom: [KB 416664](https://knowledge.broadcom.com/external/article/416664) (the CA Cluster Issuer's `ReconcileFailed`; its values `tls_crt` and `tls_key`)
- Broadcom: vSphere Automation API 9.1, [Cluster Supervisor Services](https://developer.broadcom.com/xapis/vsphere-automation-api/9.1/vcenter-namespace-management/vcenter-namespace-management-supervisor-services-cluster-supervisor-services/) (the calls of step 5's API way; deprecated since 9.0, and they work on VCF 9.1.1)
- Broadcom (vSphere TMM): [Supervisor Services: how to find and install them](https://github.com/vsphere-tmm/Supervisor-Services/blob/main/README.md) (the `legacy` manifest), [CA Cluster Issuer configuration](https://github.com/vsphere-tmm/Supervisor-Services/blob/main/caclusterissuer/README.md) (single-tenant environments only)
- cert-manager: [CA issuer](https://cert-manager.io/docs/configuration/ca/) (name constraints and the certificate's end against the CA's are not checked when it signs), [Issuer and ClusterIssuer](https://cert-manager.io/docs/concepts/issuer/), [Certificate resource](https://cert-manager.io/docs/usage/certificate/), [cmctl](https://cert-manager.io/docs/reference/cmctl/) (`renew`)
- OpenSSL: [x509v3_config](https://docs.openssl.org/3.0/man5/x509v3_config/) (`basicConstraints`, `extendedKeyUsage`, `nameConstraints`)

Back to [README](../README.md).
