# Harbor with a certificate from your ACME CA, end to end

At the end, Harbor on the Supervisor serves a certificate from your own ACME CA: browsers, podman,
docker and the nodes of your VKS clusters trust it through your root CA, and cert-manager, the
Supervisor's certificate manager, renews it. Nothing is installed for this: cert-manager is part of the Supervisor. Harbor
does not take a renewed certificate by itself, so every renewal, about every 20 days, ends with
a vCenter administrator giving it to Harbor in the vSphere Client (step 11).

Five people do the work, and one person may hold more than one role:

- the **root CA's owner** keeps the root CA's key offline and signs the intermediate CA with it;
- the **CA administrator** runs the CA, the server that signs certificates;
- the **DNS administrator** runs the DNS zone in which names are proved, and decides which namespace may
  get which name;
- the **vCenter administrator** runs Harbor: Harbor runs in a namespace of its own on the Supervisor
  (`svc-harbor-…`). A vCenter administrator can work there; a **Can edit** user of another vSphere Namespace
  is refused. They request the certificate there, give it to Harbor, and hand the DNS key to that namespace together with the DNS administrator;
- **everyone who uses Harbor** (a browser, podman or docker) trusts your root CA once on each machine.

Each VKS cluster on the Supervisor takes part too: when Harbor's CA changes, VKS replaces the cluster's
nodes so that they trust the new one (step 8).

The words this page uses:

- a **zone** is the part of your DNS under one name, here `k8s.example.com`;
- **ACME** is the protocol by which a program asks a CA for a certificate and proves that it controls
  the name;
- in the **dns-01 challenge**, that program writes a TXT record for the name into the zone, and the CA
  reads it before it signs;
- a **DNS key** (a TSIG key) is a secret shared with the DNS server that lets its holder change only the
  records the DNS administrator granted to it;
- the **root CA** is the one certificate your clients trust; it signs the **intermediate CA**, which signs
  the certificates;
- an **Issuer** tells cert-manager, the Supervisor's certificate manager, where and how to ask for
  certificates, and a **Certificate** tells it which name to ask for; it keeps the result in a Secret.

The [Glossary](GLOSSARY.md) also explains ACME, the dns-01 challenge, the DNS key, the root CA, the
intermediate CA and the Issuer.

## Prerequisites

- the Prerequisites of [ACME-DNS.md](ACME-DNS.md#prerequisites) (DNS administrator) and
  [ACME-CA.md](ACME-CA.md#prerequisites) (CA administrator). The CA and the DNS zone run on one Linux
  server outside every VKS cluster. If your organization already runs an ACME CA that accepts only the
  dns-01 challenge, or DNS that takes signed updates and grants each key exact names, use it;
- Harbor installed with [HARBOR.md](HARBOR.md) steps 1 to 9 (a new Harbor: in the order step 1 gives), and its
  Prerequisites (a vCenter
  administrator's SSO user with a [Supervisor login](SUPERVISOR-LOGIN.md)). Run the blocks of this page on
  the machine that ran HARBOR.md's blocks: they read Harbor's name from its folder
  `~/.config/vks-guides/harbor-<SUPERVISOR_CONTEXT>`;
- [kubectl](KUBECTL.md) and [openssl](PREREQS.md) 3 or later (on Windows, step 8's HARBOR.md block runs
  `openssl.exe` from Git for Windows, as HARBOR.md's Prerequisites say);
- a maintenance window for step 8, and for each renewal (step 11).

The connections this guide needs, for a firewall (all TCP, besides DNS, which is UDP and TCP; for a
registry, also the hosts in [Registry hosts](PREREQS.md#registry-hosts-for-a-firewall)):

| from | to | port | for |
|---|---|---|---|
| your machine (laptop or jump box) | the Supervisor's address | 443 | kubectl with the Supervisor kubeconfig (steps 1, 4 to 9, 11 and 12) |
| your machine (laptop or jump box) | the DNS server | 22 | reading the DNS key (step 4, and after each *Change a key*, step 11) |
| the Supervisor control plane (cert-manager; on a VDS network, allow both its management-network addresses (in static mode, the five consecutive addresses that start at **Starting IP Address**, in **Management Network**; with DHCP, the addresses your DHCP server gives the control plane) and its workload network's addresses (**IP Address Range(s)** of the primary network in **Workload Networks**), in the vSphere Client under **Configure** → **Supervisor** → **Network**; with NSX, the source addresses the vSphere administrator names) | the CA server | 443 | ACME (steps 5, 6 and each renewal) |
| the Supervisor control plane (as above) | the DNS servers set for the Supervisor's workload network | 53 (UDP and TCP) | finding your zone and its name server (step 6 and each renewal) |
| the Supervisor control plane (as above) | the DNS servers set for the Supervisor's management network | 53 (UDP and TCP) | the CA's name and the zone's name server's name (steps 5, 6 and each renewal) |
| the Supervisor control plane (as above) | the DNS server | 53 (UDP and TCP) | writing (DNS UPDATE), checking and removing the TXT record (step 6 and each renewal) |
| the CA server | the DNS server | 53 | reading the TXT record |
| the DNS servers your clusters and users ask, and those set for the Supervisor's workload and management networks | the DNS server | 53 | the zone's names: Harbor's, the CA's and the name server's |
| your browser | vCenter (the vSphere Client) | 443 | giving Harbor the certificate (steps 8, 11 and 12) |
| your machine and your browser | Harbor's address | 443 | checks, podman or docker, web page (steps 8 to 12) |
| your machine (laptop or jump box) | the VKS cluster's API address (in its kubeconfig) | 6443 | kubectl (steps 1 and 9 to 12) |
| the VKS cluster's nodes | Harbor's address | 443 | pulling images from Harbor (steps 9, 11 and 12) |

## 1. Choose Harbor's name

Your CA signs only names one label under its zone, such as `harbor.k8s.example.com`, so Harbor's name
must be one. The **vCenter administrator** picks it and the **DNS administrator** agrees to it, since each
name belongs to one DNS key.

- **A new Harbor:** give it that name in [HARBOR.md step 4](HARBOR.md#4-write-the-configuration-file)
  and do HARBOR.md steps 1 to 7's [*Find the address and wait for
  Harbor*](HARBOR.md#find-the-address-and-wait-for-harbor). Then do step 2 below, and have the DNS
  administrator run only [Add an address record](ACME-DNS.md#add-an-address-record) (`HOST` the first
  label of Harbor's name, `ADDRESS` the address HARBOR.md step 7 printed) instead of HARBOR.md step
  7's *Get a DNS record*. Then do HARBOR.md step 7's [*Check the DNS record*](HARBOR.md#check-the-dns-record)
  to step 9, and go on with step 3 below (its item 3 then says `kept:`). Do this page before you create
  VKS clusters if you can: then no node is replaced in step 8.
- **A Harbor with a name outside the zone:** step 8 renames it and gives it the certificate in one
  vSphere Client change and one restart of Harbor's web server; the new CA replaces the nodes once (a
  rename alone replaces none, [HARBOR.md step 12](HARBOR.md#12-change-harbors-hostname-optional)). From
  that change on, everything that uses the old name fails until you change it: image names in pods and
  manifests, pull secrets (they are keyed by the registry's name), `podman login` and `docker login`,
  ArgoCD and Tekton sources, the redirect address registered at your identity provider if Harbor signs in
  with OIDC, and other registries that replicate to or from it. Robot accounts keep working under the new
  name. The node replacement in step 8 starts every pod again on a new node, which pulls its image again:
  change image names to the new name right after **FINISH**, or keep Harbor's name and give it a
  certificate from your certificate team with
  [HARBOR.md step 13](HARBOR.md#13-use-your-organizations-certificate-optional). To rename, first check
  with the block below what on the Supervisor or its VKS clusters pulls from Harbor by its old name. Then,
  before step 6, run HARBOR.md step 12's [Write the new name into the
  file](HARBOR.md#write-the-new-name-into-the-file) (only that block): step 6 asks for the name in that file.

Run this block before a rename, to find what uses Harbor's current name: the `hostname:` line of
`~/.config/vks-guides/harbor-<SUPERVISOR_CONTEXT>/harbor-data-values.yml`, which the block reads. Once *Write
the new name into the file* has run, that line holds the new name. The block changes nothing. Run it once for
each VKS cluster, with `VKS_CLUSTER` set to its name and its kubeconfig from [SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig). Then run it once for each vSphere
Namespace, with `VSPHERE_NAMESPACE` set to its name: the vSphere Client lists them under **Supervisor
Management** → **Namespaces**. It finds the images of the pods running now and of the Deployments, StatefulSets,
DaemonSets, CronJobs and Jobs, also those scaled to zero or waiting for their schedule, and prints each image name
that holds Harbor's name once, one per line. It does not list pull Secrets keyed by the old name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
VSPHERE_NAMESPACE=""
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
HARBOR_DIR="$HOME/.config/vks-guides/harbor-${SUPERVISOR_CONTEXT}"

HARBOR_FQDN="$(sed -n 's/^hostname: //p' "$HARBOR_DIR/harbor-data-values.yml" 2>/dev/null | tr -d '\r')"
if [ -n "$VSPHERE_NAMESPACE" ]; then WHERE="the vSphere Namespace $VSPHERE_NAMESPACE"; else WHERE="the VKS cluster $VKS_CLUSTER"; fi
if [ -z "$HARBOR_FQDN" ]; then
  echo "FAILED: no hostname in $HARBOR_DIR/harbor-data-values.yml (HARBOR.md step 4)"
elif [ -n "$VSPHERE_NAMESPACE" ] && ! IMAGES="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get pods,deploy,sts,ds,cronjob,job -o jsonpath='{..image}')"; then
  echo "FAILED: cannot list the workloads of $WHERE (see the error above)"
elif [ -z "$VSPHERE_NAMESPACE" ] && ! IMAGES="$(kubectl --kubeconfig "$HOME/.kube/${VKS_CLUSTER}.kubeconfig" get pods,deploy,sts,ds,cronjob,job -A -o jsonpath='{..image}')"; then
  echo "FAILED: cannot list the workloads of $WHERE (see the error above)"
else
  printf '%s\n' "$IMAGES" | tr ' ' '\n' | sort -u | grep -F "$HARBOR_FQDN" || echo "ok: nothing in $WHERE uses an image named $HARBOR_FQDN"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VSPHERE_NAMESPACE = ""
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$HARBOR_DIR = "$HOME\.config\vks-guides\harbor-${SUPERVISOR_CONTEXT}"

$VALUES = "$HARBOR_DIR\harbor-data-values.yml"
$HARBOR_FQDN = if (Test-Path $VALUES) { "$((Get-Content $VALUES | Where-Object { $_ -cmatch '^hostname: ' }) -replace '^hostname: ', '')".Trim() } else { '' }
$global:LASTEXITCODE = $null
$IMAGES = $null
if ($VSPHERE_NAMESPACE) {
  $WHERE = "the vSphere Namespace $VSPHERE_NAMESPACE"
  if ($HARBOR_FQDN) { $IMAGES = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE get 'pods,deploy,sts,ds,cronjob,job' -o jsonpath='{..image}' }
} else {
  $WHERE = "the VKS cluster $VKS_CLUSTER"
  if ($HARBOR_FQDN) { $IMAGES = kubectl --kubeconfig "$HOME\.kube\${VKS_CLUSTER}.kubeconfig" get 'pods,deploy,sts,ds,cronjob,job' -A -o jsonpath='{..image}' }
}
if (-not $HARBOR_FQDN) {
  "FAILED: no hostname in $VALUES (HARBOR.md step 4)"
} elseif ($LASTEXITCODE -ne 0) {
  "FAILED: cannot list the workloads of $WHERE (see the error above)"
} else {
  $HITS = @("$IMAGES" -split ' ' | Where-Object { $_ } | Sort-Object -Unique | Select-String -SimpleMatch $HARBOR_FQDN)
  if ($HITS.Count -gt 0) { $HITS | ForEach-Object { $_.Line } } else { "ok: nothing in $WHERE uses an image named $HARBOR_FQDN" }
}
```

</details>

**Expect:** `ok: nothing in … uses an image named <Harbor's name>`, or the image names that hold Harbor's name,
one per line: change each of them to the new name right after step 8's **FINISH**.

**If not:**
- `FAILED: no hostname …`: run the block on the machine that ran HARBOR.md's blocks.
- `FAILED: cannot list the workloads …`: read the error above it. On a VKS cluster, get its kubeconfig again; on
  the Supervisor, `Forbidden` means: log in as a vCenter administrator.

With its name in the zone, Harbor is found through your one DNS server
([ACME-DNS.md](ACME-DNS.md), which has no second): while it is down, nodes and clients cannot resolve
Harbor once their DNS caches expire, and no certificate is renewed.

## 2. Build the DNS zone and the CA

**DNS administrator, CA administrator and the root CA's owner.** Do items 1 to 4 of
[ACME-ARGOCD.md](ACME-ARGOCD.md#the-walkthrough): bind serves the zone, the zone is delegated, the CA
is built and checked, and the CA administrator sends the ACME directory address
(`https://ca.k8s.example.com/acme/acme/directory`), `root.crt`, and, on another way than the file, its
fingerprint ([ACME-CA.md step 7](ACME-CA.md#7-give-the-cluster-administrators-what-they-need)). The
fingerprint is `ROOT_SHA256` in steps 5 and 7. For Harbor, the check that item 2 places at item 11 comes at
step 6 below.

## 3. Make Harbor's DNS key, grant its name, add its address

**vCenter administrator:** send the DNS administrator three values:

- Harbor's namespace on the Supervisor, `svc-harbor-…`, which [HARBOR.md step
  7](HARBOR.md#find-the-address-and-wait-for-harbor) prints after `Harbor namespace:` (or step 1, run again,
  after `namespace/`);
- the Supervisor's address, which `kubectl --kubeconfig <Supervisor kubeconfig> config view --minify -o
  'jsonpath={.clusters[0].cluster.server}'` prints, without `https://` (such as `192.0.2.50:443`);
- Harbor's name (step 1) and its address, which [HARBOR.md step
  7](HARBOR.md#find-the-address-and-wait-for-harbor) prints.

**DNS administrator:** one key for Harbor's namespace keeps every other namespace from proving Harbor's
name. Run:

1. [ACME-DNS.md step 4](ACME-DNS.md#4-make-one-dns-key-for-each-app-namespace) with `VSPHERE_NAMESPACE` and
   `APP_NAMESPACE` both set to Harbor's namespace, `VKS_CLUSTER` to `supervisor`, `KEY_NAME` to
   `supervisor-<Harbor's namespace>`, and `VKS_API` to the Supervisor's address;
2. [step 5](ACME-DNS.md#5-grant-a-name-to-a-key) with `APP_HOST` set to Harbor's name. Grant it to this
   key alone;
3. [Add an address record](ACME-DNS.md#add-an-address-record) with `HOST` set to the first label of
   Harbor's name and `ADDRESS` to Harbor's address. For a Harbor that step 8 renames, this record is
   HARBOR.md step 12's item 1;
4. [step 7](ACME-DNS.md#7-check-the-zone-and-the-keys) to check.

## 4. Hand the key to Harbor's namespace

**vCenter administrator and DNS administrator, together.** cert-manager reads the DNS key from the
Secret `supervisor-<Harbor's namespace>` in Harbor's namespace. ACME-DNS.md's hand-over block needs both
logins on one machine: the vCenter administrator's Supervisor login, because a **Can edit** user of another
vSphere Namespace is refused in Harbor's namespace, and the DNS administrator's ssh login to the DNS server, which reads the key.
<!-- MEASURED 2026-12-08: a Can edit user of another vSphere Namespace is Forbidden in svc-harbor-… (get/list/create Secrets, Issuers, Certificates); Administrator@vsphere.local created all three (2026-12-07) -->

1. On that machine run `ssh <DNS_USER>@<DNS server> true` until it asks nothing; at the first question,
   compare the key with `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the DNS server.
2. DNS administrator, root on the DNS server: [Let your login read the
   key](ACME-DNS.md#let-your-login-read-the-key-root-on-the-dns-server).
3. On that machine: [Hand the key to a vSphere Namespace
   (Supervisor)](ACME-DNS.md#hand-the-key-to-a-vsphere-namespace-supervisor), with `DNS_SSH` set to
   `<DNS_USER>@<DNS server>` (item 1), `VSPHERE_NAMESPACE` set to Harbor's namespace, `KEY_NAME` and `VKS_API`
   as in step 3. The vCenter administrator's
   Supervisor login stands in for the **Can edit** that block names.
4. DNS administrator: [Take the reading away
   again](ACME-DNS.md#take-the-reading-away-again-root-on-the-dns-server).

A vCenter administrator can read the key in that Secret. A **Can edit** user of another vSphere Namespace cannot
([CERTIFICATES.md, option A](CERTIFICATES.md#a-your-organizations-acme-ca-recommended)).

## 5. Check the root CA and create the Issuer

**vCenter administrator.** Run this once, before step 6. It tells cert-manager in Harbor's namespace where
your CA is and how to prove names: cert-manager writes the TXT record `_acme-challenge.<name>` into your zone
with the DNS key, and the CA checks it before it signs. The block first checks that `ROOT_CA_FILE` is your
root CA, by the fingerprint the CA administrator sent another way, and that the DNS key's Secret is there.
It then creates the Issuer `acme-issuer` in Harbor's namespace; cert-manager opens an account at the CA and
keeps its key in the Secret `acme-issuer-account`. You get Harbor's namespace, then the Issuer ready. Set
`ACME_SERVER`, `ROOT_CA_FILE` and `ROOT_SHA256` to what the CA administrator sent (the fingerprint as
openssl prints it, with or without `:`), `DNS_ZONE` to the zone, `DNS_SERVER` to the DNS server's address
and port, and `KEY_NAME` to the key's name, or leave it empty for `supervisor-<Harbor's namespace>`.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ACME_SERVER="https://ca.k8s.example.com/acme/acme/directory"
ROOT_CA_FILE="$HOME/root.crt"
ROOT_SHA256=""
DNS_ZONE="k8s.example.com"
DNS_SERVER="192.0.2.10:53"
KEY_NAME=""

WANT="$(printf '%s' "${ROOT_SHA256##*=}" | tr -d ': ' | tr 'A-F' 'a-f')"
GOT="$(openssl x509 -in "$ROOT_CA_FILE" -outform DER 2>/dev/null | openssl dgst -sha256 -r | cut -c1-64)"
if ! openssl x509 -in "$ROOT_CA_FILE" -noout 2>/dev/null; then
  echo "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was changed"
elif [ "${#WANT}" != 64 ] || [ "$GOT" != "$WANT" ]; then
  echo "FAILED: $ROOT_CA_FILE is not the root CA with ROOT_SHA256 (its SHA-256 is $GOT); nothing was changed"
elif ! NS="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get namespace -l appplatform.vmware.com/serviceId=harbor -o jsonpath='{.items[*].metadata.name}')"; then
  echo "FAILED: cannot list the Supervisor's namespaces (see the error above); nothing was changed"
elif [ -z "$NS" ] || [ "$NS" != "${NS#* }" ]; then
  echo "FAILED: Harbor namespaces on this Supervisor: '${NS}' (expected exactly one); nothing was changed"
elif KEY_NAME="${KEY_NAME:-supervisor-$NS}"; ! HAS="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" get secret "$KEY_NAME" -o go-template='{{with .data}}{{if .secret}}ok{{end}}{{end}}')"; then
  echo "FAILED: cannot read the Secret $KEY_NAME in $NS (see the error above); nothing was changed"
elif [ "$HAS" != ok ]; then
  echo "FAILED: the Secret $KEY_NAME in $NS holds no DNS key (step 4); nothing was changed"
elif ! CA_B64="$(openssl base64 -A -in "$ROOT_CA_FILE")" || [ -z "$CA_B64" ]; then
  echo "FAILED: cannot read $ROOT_CA_FILE; nothing was changed"
elif kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" apply -f - <<EOF
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: acme-issuer
spec:
  acme:
    server: "${ACME_SERVER}"
    caBundle: "${CA_B64}"
    enableDurationFeature: true
    privateKeySecretRef:
      name: acme-issuer-account
    solvers:
      - selector:
          dnsZones:
            - "${DNS_ZONE}"
        dns01:
          rfc2136:
            nameserver: "${DNS_SERVER}"
            tsigAlgorithm: HMACSHA256
            tsigKeyName: "${KEY_NAME}"
            tsigSecretSecretRef:
              name: "${KEY_NAME}"
              key: secret
EOF
then
  echo "Harbor's namespace: $NS"
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" wait --for=condition=Ready issuer/acme-issuer --timeout=2m
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ACME_SERVER = "https://ca.k8s.example.com/acme/acme/directory"
$ROOT_CA_FILE = "$HOME\root.crt"
$ROOT_SHA256 = ""
$DNS_ZONE = "k8s.example.com"
$DNS_SERVER = "192.0.2.10:53"
$KEY_NAME = ""

$WANT = ($ROOT_SHA256 -replace '^.*=', '' -replace '[: ]', '').ToLower()
$GOT = ''
if ((Test-Path -LiteralPath $ROOT_CA_FILE -PathType Leaf) -and (Get-Content -Raw -LiteralPath $ROOT_CA_FILE) -match '-----BEGIN CERTIFICATE-----') {
  try { $GOT = ([BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash([Security.Cryptography.X509Certificates.X509Certificate2]::new((Resolve-Path -LiteralPath $ROOT_CA_FILE).Path).RawData)) -replace '-', '').ToLower() } catch { }
}
$global:LASTEXITCODE = $null
$NS = @(kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get namespace -l appplatform.vmware.com/serviceId=harbor -o name)
$RC = $LASTEXITCODE
if (-not $GOT) {
  "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was changed"
} elseif ($WANT.Length -ne 64 -or $GOT -cne $WANT) {
  "FAILED: $ROOT_CA_FILE is not the root CA with ROOT_SHA256 (its SHA-256 is $GOT); nothing was changed"
} elseif ($RC -ne 0) {
  "FAILED: cannot list the Supervisor's namespaces (see the error above); nothing was changed"
} elseif ($NS.Count -ne 1) {
  "FAILED: Harbor namespaces on this Supervisor: '$($NS -join ' ')' (expected exactly one); nothing was changed"
} else {
  $NS = $NS[0] -replace '^namespace/', ''
  if (-not $KEY_NAME) { $KEY_NAME = "supervisor-$NS" }
  $global:LASTEXITCODE = $null
  $HAS = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS get secret $KEY_NAME -o go-template='{{with .data}}{{if .secret}}ok{{end}}{{end}}'
  if ($LASTEXITCODE -ne 0) {
    "FAILED: cannot read the Secret $KEY_NAME in $NS (see the error above); nothing was changed"
  } elseif ($HAS -ne 'ok') {
    "FAILED: the Secret $KEY_NAME in $NS holds no DNS key (step 4); nothing was changed"
  } else {
    $CA_B64 = [Convert]::ToBase64String([IO.File]::ReadAllBytes((Resolve-Path -LiteralPath $ROOT_CA_FILE).Path))
    $global:LASTEXITCODE = $null
    @"
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: acme-issuer
spec:
  acme:
    server: "${ACME_SERVER}"
    caBundle: "${CA_B64}"
    enableDurationFeature: true
    privateKeySecretRef:
      name: acme-issuer-account
    solvers:
      - selector:
          dnsZones:
            - "${DNS_ZONE}"
        dns01:
          rfc2136:
            nameserver: "${DNS_SERVER}"
            tsigAlgorithm: HMACSHA256
            tsigKeyName: "${KEY_NAME}"
            tsigSecretSecretRef:
              name: "${KEY_NAME}"
              key: secret
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS apply -f -
    if ($LASTEXITCODE -eq 0) {
      "Harbor's namespace: $NS"
      kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS wait --for=condition=Ready issuer/acme-issuer --timeout=2m
    }
  }
}
```

</details>

**Expect:** `issuer.cert-manager.io/acme-issuer created` (`unchanged` on a second run), `Harbor's namespace:
svc-harbor-…`, then `issuer.cert-manager.io/acme-issuer condition met`.

**If not:**
- `FAILED: … is not a certificate file`: set `ROOT_CA_FILE` to `root.crt`, the file that starts with
  `-----BEGIN CERTIFICATE-----`.
- `FAILED: … is not the root CA with ROOT_SHA256`: set `ROOT_SHA256` to the fingerprint the CA administrator
  sent. If it is set and differs, stop and ask the CA administrator: the file is not your root CA.
- `FAILED: Harbor namespaces …`: `''`: Harbor is not installed on this Supervisor (HARBOR.md step 1).
- `NotFound` for the Secret, or `FAILED: the Secret … holds no DNS key`: do step 4, or set `KEY_NAME` to the
  name the DNS administrator told you.
- `timed out waiting for the condition`: `kubectl --kubeconfig <Supervisor kubeconfig> -n <Harbor's
  namespace> describe issuer acme-issuer` shows why. An `x509:` error: `ROOT_CA_FILE` is not the root CA that
  signed the address in `ACME_SERVER`. `no such host`: the DNS servers set for the Supervisor's management
  network do not find the CA's name ([ACME-DNS.md, Delegate the zone](ACME-DNS.md#delegate-the-zone)). A connection error: the Supervisor
  cannot reach your CA (Prerequisites table).
- `Unauthorized`: run [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login), then this
  block again. `Forbidden`: log in as a vCenter administrator.

## 6. Request the certificate

**vCenter administrator.** Run this after step 5 printed `condition met`, and, for a Harbor that step 8
renames, after HARBOR.md step 12's [Write the new name into the file](HARBOR.md#write-the-new-name-into-the-file)
(only that block; the vSphere Client comes in step 8). The Certificate `harbor-acme` tells cert-manager to
ask for Harbor's name, which the block reads from `harbor-data-values.yml`; cert-manager also renews it
before it ends. cert-manager writes the TXT record into your zone, the CA reads it and signs, and
cert-manager keeps the certificate and its key in the Secret `harbor-acme-tls` in Harbor's namespace. Harbor
does not use that Secret: step 7 copies it into files. The block waits up to 5 minutes, then lists each
part of the request. Set `DNS_ZONE` to the zone.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
HARBOR_DIR="$HOME/.config/vks-guides/harbor-${SUPERVISOR_CONTEXT}"
DNS_ZONE="k8s.example.com"

HARBOR_FQDN="$(sed -n 's/^hostname: //p' "$HARBOR_DIR/harbor-data-values.yml" 2>/dev/null | tr -d '\r')"
LABEL="${HARBOR_FQDN%".$DNS_ZONE"}"
REC="$(cat "$HARBOR_DIR/supervisor-uid" 2>/dev/null | tr -d '\r')"
if [ -z "$HARBOR_FQDN" ]; then
  echo "FAILED: no hostname in $HARBOR_DIR/harbor-data-values.yml (HARBOR.md step 4); nothing was changed"
elif [ "$LABEL" = "$HARBOR_FQDN" ] || [ -z "$LABEL" ] || [ "$LABEL" != "${LABEL#*.}" ]; then
  echo "FAILED: Harbor's name $HARBOR_FQDN is not one label under $DNS_ZONE (step 1); nothing was changed"
elif ! SUP="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get namespace kube-system -o jsonpath='{.metadata.uid}')" || [ -z "$SUP" ]; then
  echo "FAILED: cannot read the Supervisor (see the error above); nothing was changed"
elif [ "$REC" != "$SUP" ]; then
  echo "FAILED: $HARBOR_DIR is not of this Supervisor (HARBOR.md step 1); nothing was changed"
elif ! NS="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get namespace -l appplatform.vmware.com/serviceId=harbor -o jsonpath='{.items[*].metadata.name}')"; then
  echo "FAILED: cannot list the Supervisor's namespaces (see the error above); nothing was changed"
elif [ -z "$NS" ] || [ "$NS" != "${NS#* }" ]; then
  echo "FAILED: Harbor namespaces on this Supervisor: '${NS}' (expected exactly one); nothing was changed"
elif kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" apply -f - <<EOF
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: harbor-acme
spec:
  secretName: harbor-acme-tls
  issuerRef:
    name: acme-issuer
    kind: Issuer
  commonName: ${HARBOR_FQDN}
  dnsNames:
    - ${HARBOR_FQDN}
EOF
then
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" wait --for=condition=Ready certificate/harbor-acme --timeout=5m
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" get certificate,certificaterequest,order,challenge
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$HARBOR_DIR = "$HOME\.config\vks-guides\harbor-${SUPERVISOR_CONTEXT}"
$DNS_ZONE = "k8s.example.com"

$VALUES = "$HARBOR_DIR\harbor-data-values.yml"
$HARBOR_FQDN = if (Test-Path $VALUES) { "$((Get-Content $VALUES | Where-Object { $_ -cmatch '^hostname: ' }) -replace '^hostname: ', '')".Trim() } else { '' }
$REC = "$(Get-Content -Raw "$HARBOR_DIR\supervisor-uid" -ErrorAction SilentlyContinue)".Trim()
$global:LASTEXITCODE = $null
$SUP = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get namespace kube-system -o jsonpath='{.metadata.uid}'
$RC = $LASTEXITCODE
$global:LASTEXITCODE = $null
$NS = @(kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get namespace -l appplatform.vmware.com/serviceId=harbor -o name)
$RC2 = $LASTEXITCODE
if (-not $HARBOR_FQDN) {
  "FAILED: no hostname in $VALUES (HARBOR.md step 4); nothing was changed"
} elseif ($HARBOR_FQDN -cnotmatch ('^[a-z0-9-]+\.' + [regex]::Escape($DNS_ZONE) + '$')) {
  "FAILED: Harbor's name $HARBOR_FQDN is not one label under $DNS_ZONE (step 1); nothing was changed"
} elseif ($RC -ne 0 -or -not $SUP) {
  "FAILED: cannot read the Supervisor (see the error above); nothing was changed"
} elseif ($REC -cne $SUP) {
  "FAILED: $HARBOR_DIR is not of this Supervisor (HARBOR.md step 1); nothing was changed"
} elseif ($RC2 -ne 0) {
  "FAILED: cannot list the Supervisor's namespaces (see the error above); nothing was changed"
} elseif ($NS.Count -ne 1) {
  "FAILED: Harbor namespaces on this Supervisor: '$($NS -join ' ')' (expected exactly one); nothing was changed"
} else {
  $NS = $NS[0] -replace '^namespace/', ''
  $global:LASTEXITCODE = $null
  @"
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: harbor-acme
spec:
  secretName: harbor-acme-tls
  issuerRef:
    name: acme-issuer
    kind: Issuer
  commonName: ${HARBOR_FQDN}
  dnsNames:
    - ${HARBOR_FQDN}
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS apply -f -
  if ($LASTEXITCODE -eq 0) {
    kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS wait --for=condition=Ready certificate/harbor-acme --timeout=5m
    kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS get certificate,certificaterequest,order,challenge
  }
}
```

</details>

**Expect:** `certificate.cert-manager.io/harbor-acme created`, then after about a minute `… condition met`,
then the request's parts: the certificate `READY` `True` with `SECRET` `harbor-acme-tls`, its
certificaterequest `APPROVED` `True` and `READY` `True`, its order `STATE` `valid`, and no challenge left.
Harbor's own Certificates (`harbor-ca`, `harbor-tls-cert`, `harbor-…-internal-cert`, `harbor-token-service-cert`)
and their requests are listed too, all `READY` `True`: read the `harbor-acme` rows.
<!-- MEASURED 2026-12-08 end-user run (reader-A/h2): steps 5-7 run twice, Expect met; step 6 Ready in 62 s -->
<!-- NOT RUN: step 1's image check, step 11's check and step 12's block -->

**If not:**
- `FAILED: … is not one label under …`: Harbor's name must be in the zone (step 1). For a rename, run
  HARBOR.md step 12's *Write the new name into the file* first.
- `FAILED: … is not of this Supervisor`: run HARBOR.md step 1 with the same `SUPERVISOR_CONTEXT`.
- `timed out waiting for the condition`: run the block's last `kubectl` line alone to see where the request
  stands.
- A challenge that stays `pending`: `kubectl --kubeconfig <Supervisor kubeconfig> -n <Harbor's namespace>
  describe challenge` shows why. `dns: bad authentication`: the Secret holds another key than the DNS
  server; another refusal from the DNS server: the key may not write that name (step 3). A connection
  error: the Supervisor cannot reach the DNS server (Prerequisites table). `no such host` with the zone's
  name server's name (`ns.k8s.example.com`): the DNS servers set for the Supervisor's management network do not find it
  ([ACME-DNS.md, Delegate the zone](ACME-DNS.md#delegate-the-zone)).
- `Could not find the SOA record`: the Supervisor's DNS servers (those set for its workload network) do not
  find your zone: ask the DNS administrator to delegate it or forward it to the DNS server.
- An order `invalid`: `kubectl --kubeconfig <Supervisor kubeconfig> -n <Harbor's namespace> describe order`
  shows the CA's reason.
- `Forbidden`: log in as a vCenter administrator.

## 7. Write the certificate files

**vCenter administrator.** Run this after step 6, and again after each renewal (step 11). HARBOR.md step 13
takes three files: the server certificate with the intermediate CA, its key, and the root CA. This block
reads the first two from the Secret `harbor-acme-tls` and copies `ROOT_CA_FILE` as the third, after it checks
the root CA's fingerprint and that the certificate is for Harbor's name, and on Linux, macOS and WSL that the
key is the certificate's (on Windows, HARBOR.md's *Write the certificate into the file* in step 8 checks the
pair). It writes them into the folder `acme` in Harbor's folder, which only you can open (on Windows, through
its access list), and replaces the files there only when all three are written; it changes nothing on the
Supervisor. You get the certificate's name, end and serial number, then the three lines to set in
step 8. Set `ROOT_CA_FILE` and `ROOT_SHA256` as in step 5.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
HARBOR_DIR="$HOME/.config/vks-guides/harbor-${SUPERVISOR_CONTEXT}"
ROOT_CA_FILE="$HOME/root.crt"
ROOT_SHA256=""

ACME_DIR="$HARBOR_DIR/acme"
HARBOR_FQDN="$(sed -n 's/^hostname: //p' "$HARBOR_DIR/harbor-data-values.yml" 2>/dev/null | tr -d '\r')"
WANT="$(printf '%s' "${ROOT_SHA256##*=}" | tr -d ': ' | tr 'A-F' 'a-f')"
GOT="$(openssl x509 -in "$ROOT_CA_FILE" -outform DER 2>/dev/null | openssl dgst -sha256 -r | cut -c1-64)"
if [ -z "$HARBOR_FQDN" ]; then
  echo "FAILED: no hostname in $HARBOR_DIR/harbor-data-values.yml (HARBOR.md step 4); nothing was written"
elif ! openssl x509 -in "$ROOT_CA_FILE" -noout 2>/dev/null; then
  echo "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was written"
elif [ "${#WANT}" != 64 ] || [ "$GOT" != "$WANT" ]; then
  echo "FAILED: $ROOT_CA_FILE is not the root CA with ROOT_SHA256 (its SHA-256 is $GOT); nothing was written"
elif ! NS="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get namespace -l appplatform.vmware.com/serviceId=harbor -o jsonpath='{.items[*].metadata.name}')"; then
  echo "FAILED: cannot list the Supervisor's namespaces (see the error above); nothing was written"
elif [ -z "$NS" ] || [ "$NS" != "${NS#* }" ]; then
  echo "FAILED: Harbor namespaces on this Supervisor: '${NS}' (expected exactly one); nothing was written"
elif ! CRT="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" get secret harbor-acme-tls -o jsonpath='{.data.tls\.crt}')" || [ -z "$CRT" ]; then
  echo "FAILED: no certificate in the Secret harbor-acme-tls in $NS (step 6); nothing was written"
elif ! KEY="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" get secret harbor-acme-tls -o jsonpath='{.data.tls\.key}')" || [ -z "$KEY" ]; then
  echo "FAILED: no key in the Secret harbor-acme-tls in $NS (step 6); nothing was written"
elif ! mkdir -p "$ACME_DIR" || ! chmod 700 "$ACME_DIR"; then
  echo "FAILED: $ACME_DIR could not be made private (see the error above); nothing was written"
else
  rm -f "$ACME_DIR/harbor.crt.new" "$ACME_DIR/harbor.key.new" "$ACME_DIR/harbor-root-ca.crt.new"
  if ! ( umask 077
      printf '%s\n' "$CRT" | openssl base64 -d -A > "$ACME_DIR/harbor.crt.new" \
        && printf '%s\n' "$KEY" | openssl base64 -d -A > "$ACME_DIR/harbor.key.new" \
        && command cp "$ROOT_CA_FILE" "$ACME_DIR/harbor-root-ca.crt.new" ); then
    echo "FAILED: the files could not be written in $ACME_DIR (see the error above); nothing was replaced"
  elif ! openssl x509 -in "$ACME_DIR/harbor.crt.new" -noout -text 2>/dev/null | tr ',' '\n' | sed 's/^ *//' | grep -q -x -F "DNS:$HARBOR_FQDN"; then
    echo "FAILED: the certificate in harbor-acme-tls is not for $HARBOR_FQDN: run step 6 again; nothing was written"
  elif [ "$(openssl x509 -in "$ACME_DIR/harbor.crt.new" -noout -pubkey | openssl sha256)" != "$(openssl pkey -in "$ACME_DIR/harbor.key.new" -pubout | openssl sha256)" ]; then
    echo "FAILED: the key in harbor-acme-tls is not the certificate's (cert-manager is renewing it): run this block again in a minute; nothing was written"
  elif mv -f "$ACME_DIR/harbor.crt.new" "$ACME_DIR/harbor.crt" && mv -f "$ACME_DIR/harbor.key.new" "$ACME_DIR/harbor.key" \
       && mv -f "$ACME_DIR/harbor-root-ca.crt.new" "$ACME_DIR/harbor-root-ca.crt"; then
    openssl x509 -in "$ACME_DIR/harbor.crt" -noout -subject -enddate -serial
    printf 'HARBOR_TLS_CRT="%s"\nHARBOR_TLS_KEY="%s"\nHARBOR_CA_CRT="%s"\n' "$ACME_DIR/harbor.crt" "$ACME_DIR/harbor.key" "$ACME_DIR/harbor-root-ca.crt"
  else
    echo "FAILED: the files in $ACME_DIR were not all replaced (see the error above): run this block again"
  fi
  rm -f "$ACME_DIR/harbor.crt.new" "$ACME_DIR/harbor.key.new" "$ACME_DIR/harbor-root-ca.crt.new"
fi
unset CRT KEY
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$HARBOR_DIR = "$HOME\.config\vks-guides\harbor-${SUPERVISOR_CONTEXT}"
$ROOT_CA_FILE = "$HOME\root.crt"
$ROOT_SHA256 = ""

$ACME_DIR = "$HARBOR_DIR\acme"
$VALUES = "$HARBOR_DIR\harbor-data-values.yml"
$HARBOR_FQDN = if (Test-Path $VALUES) { "$((Get-Content $VALUES | Where-Object { $_ -cmatch '^hostname: ' }) -replace '^hostname: ', '')".Trim() } else { '' }
$WANT = ($ROOT_SHA256 -replace '^.*=', '' -replace '[: ]', '').ToLower()
$GOT = ''
if ((Test-Path -LiteralPath $ROOT_CA_FILE -PathType Leaf) -and (Get-Content -Raw -LiteralPath $ROOT_CA_FILE) -match '-----BEGIN CERTIFICATE-----') {
  try { $GOT = ([BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash([Security.Cryptography.X509Certificates.X509Certificate2]::new((Resolve-Path -LiteralPath $ROOT_CA_FILE).Path).RawData)) -replace '-', '').ToLower() } catch { }
}
$global:LASTEXITCODE = $null
$NS = @(kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get namespace -l appplatform.vmware.com/serviceId=harbor -o name)
$RC = $LASTEXITCODE
$CRT = ''; $KEY = ''; $RC2 = 1; $X = $null
if ($RC -eq 0 -and $NS.Count -eq 1) {
  $NS = $NS[0] -replace '^namespace/', ''
  $global:LASTEXITCODE = $null
  $CRT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS get secret harbor-acme-tls -o jsonpath='{.data.tls\.crt}'
  $RC2 = $LASTEXITCODE
  if ($RC2 -eq 0) {
    $global:LASTEXITCODE = $null
    $KEY = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS get secret harbor-acme-tls -o jsonpath='{.data.tls\.key}'
    $RC2 = $LASTEXITCODE
  }
  try { $X = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String("$CRT")) } catch { }
}
if (-not $HARBOR_FQDN) {
  "FAILED: no hostname in $VALUES (HARBOR.md step 4); nothing was written"
} elseif (-not $GOT) {
  "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was written"
} elseif ($WANT.Length -ne 64 -or $GOT -cne $WANT) {
  "FAILED: $ROOT_CA_FILE is not the root CA with ROOT_SHA256 (its SHA-256 is $GOT); nothing was written"
} elseif ($RC -ne 0) {
  "FAILED: cannot list the Supervisor's namespaces (see the error above); nothing was written"
} elseif ($NS.Count -ne 1) {
  "FAILED: Harbor namespaces on this Supervisor: '$($NS -join ' ')' (expected exactly one); nothing was written"
} elseif ($RC2 -ne 0 -or -not $X -or -not $KEY) {
  "FAILED: no certificate or key in the Secret harbor-acme-tls in $NS (step 6); nothing was written"
} elseif ($X.GetNameInfo([Security.Cryptography.X509Certificates.X509NameType]::DnsName, $false) -cne $HARBOR_FQDN) {
  "FAILED: the certificate in harbor-acme-tls is not for ${HARBOR_FQDN}: run step 6 again; nothing was written"
} else {
  New-Item -ItemType Directory -Force -Path $ACME_DIR | Out-Null
  $global:LASTEXITCODE = $null
  $ME = [Security.Principal.WindowsIdentity]::GetCurrent().User.Value
  icacls $ACME_DIR /inheritance:r /grant:r "*${ME}:(OI)(CI)F" | Out-Null
  if ($LASTEXITCODE -ne 0) {
    "FAILED: $ACME_DIR could not be made private (see the icacls error above); nothing was written"
  } else {
    $NEWF = "$ACME_DIR\harbor.crt.new", "$ACME_DIR\harbor.key.new", "$ACME_DIR\harbor-root-ca.crt.new"
    Remove-Item -Force -ErrorAction SilentlyContinue -LiteralPath $NEWF
    $Y = $null; $WERR = ''
    try {
      [IO.File]::WriteAllBytes($NEWF[0], [Convert]::FromBase64String($CRT))
      [IO.File]::WriteAllBytes($NEWF[1], [Convert]::FromBase64String($KEY))
      Copy-Item -Force -LiteralPath $ROOT_CA_FILE -Destination $NEWF[2] -ErrorAction Stop
      $Y = [Security.Cryptography.X509Certificates.X509Certificate2]::new($NEWF[0])
    } catch { $WERR = $_.Exception.Message }
    if (-not $Y) {
      "FAILED: the files could not be written in $ACME_DIR ($WERR); nothing was replaced"
    } elseif ($Y.GetNameInfo([Security.Cryptography.X509Certificates.X509NameType]::DnsName, $false) -cne $HARBOR_FQDN) {
      "FAILED: the certificate written in $ACME_DIR is not for ${HARBOR_FQDN}: run this block again; nothing was replaced"
    } else {
      try {
        Move-Item -Force -LiteralPath $NEWF[0] -Destination "$ACME_DIR\harbor.crt" -ErrorAction Stop
        Move-Item -Force -LiteralPath $NEWF[1] -Destination "$ACME_DIR\harbor.key" -ErrorAction Stop
        Move-Item -Force -LiteralPath $NEWF[2] -Destination "$ACME_DIR\harbor-root-ca.crt" -ErrorAction Stop
        "subject=$($Y.Subject)"
        "notAfter=$($Y.NotAfter)"
        "serial=$($Y.SerialNumber)"
        "`$HARBOR_TLS_CRT = `"$ACME_DIR\harbor.crt`""
        "`$HARBOR_TLS_KEY = `"$ACME_DIR\harbor.key`""
        "`$HARBOR_CA_CRT = `"$ACME_DIR\harbor-root-ca.crt`""
      } catch {
        "FAILED: the files in $ACME_DIR were not all replaced ($($_.Exception.Message)): run this block again"
      }
    }
    Remove-Item -Force -ErrorAction SilentlyContinue -LiteralPath $NEWF
  }
}
Remove-Variable CRT, KEY -ErrorAction SilentlyContinue
```

</details>

**Expect:** `subject=CN = <Harbor's name>` or `subject=CN=<Harbor's name>`, by openssl version (Windows:
`subject=CN=<Harbor's name>`), `notAfter=` about 30 days ahead, `serial=…`, then the three lines `HARBOR_TLS_CRT=…`, `HARBOR_TLS_KEY=…` and `HARBOR_CA_CRT=…`.

**If not:**
- `FAILED: … is not a certificate file` or `… is not the root CA with ROOT_SHA256`: as in step 5.
- `FAILED: no certificate …`: step 6 has not finished; run its last `kubectl` line.
- `FAILED: … is not for …`: the certificate is for an earlier name: run step 6, which asks for the name in
  `harbor-data-values.yml`, then this block again.
- `FAILED: … could not be made private`, `… could not be written` or `… not all replaced`: the error above it
  (on Windows, in the brackets) says why; fix that and run the block again before step 8.
- `FAILED: the key … is not the certificate's` (on Windows, step 8's `NOT WRITTEN: … is not the key of …`):
  cert-manager is renewing the certificate; run this block again in a minute.
- `Forbidden`: log in as a vCenter administrator.

## 8. Give Harbor the certificate

**vCenter administrator, in a maintenance window.** Harbor keeps its own copy of the certificate: HARBOR.md
step 13 writes the three files into Harbor's configuration, you paste it in the vSphere Client, and Harbor's
web server restarts with it (pushes and pulls fail for that short time). Your root CA becomes Harbor's CA, so
VKS replaces the nodes of every VKS cluster on the Supervisor to give them the new CA: read what happens, how
long it takes, and why pulls fail on a node not yet replaced, in [HARBOR.md step
13](HARBOR.md#13-use-your-organizations-certificate-optional) (*On an installed Harbor*). No order of steps
avoids that gap. In a test with one control-plane node and one or two workers per cluster, the last old node
was gone 7 to 12 minutes after **FINISH**; a cluster with more nodes takes longer, and step 12 replaces them
again. Each machine and pipeline that trusts Harbor's current CA also fails from the restart until it trusts
your root CA (step 10).

Do [HARBOR.md step 13](HARBOR.md#13-use-your-organizations-certificate-optional)'s items 1 to 4 for an
installed Harbor (its item 5 is steps 9 and 10 below), with these changes:

- skip *Request the certificate*: cert-manager made the key;
- in [Write the certificate into the file](HARBOR.md#write-the-certificate-into-the-file), set the three
  variables to the lines that step 7 printed;
- for a Harbor that this renames (step 1), only the last sentence of HARBOR.md step 12's item 2 applies
  (its *Write the new name into the file* wrote the new name before step 6, as step 1 says, and step 7
  stands in for *Request the certificate*): in the vSphere
  Client paste the whole file, which holds the new name and the certificate, in one **FINISH**; then run step 13's
  [Restart Harbor's web server](HARBOR.md#restart-harbors-web-server-1), which waits for this certificate.
  Then change everything that uses the old name (step 1). Step 9 below stands in for HARBOR.md step 12's
  item 5: here the CA changes, so VKS replaces the nodes first.

## 9. Check that each VKS cluster pulls from Harbor

**vCenter administrator.** Run [HARBOR.md step 8](HARBOR.md#8-check-that-the-vks-cluster-nodes-were-updated)
for each vSphere Namespace you recorded in step 8 (HARBOR.md step 13's item 1), until it shows every machine updated, then [HARBOR.md step
9](HARBOR.md#save-the-ca), which saves Harbor's new CA on your machine, then [HARBOR.md step
11](HARBOR.md#11-check-that-a-vks-cluster-can-pull-from-harbor) on each VKS cluster. Step 11 prints `OK: the
nodes resolve <Harbor's name> and trust its certificate`.

## 10. Trust the root CA on each client

**Everyone who uses Harbor, once per machine.**

- **podman and docker:** [IMAGE.md step 1](IMAGE.md#1-get-harbors-ca) and [step 2](IMAGE.md#2-trust-harbors-ca).
  Harbor hands out your root CA as its CA now, so the CA these steps fetch is your root CA.
- **Pipelines built with [CICD.md](CICD.md):** after step 9, run [CICD.md
  step 3](CICD.md#3-give-the-cluster-two-harbor-robots) again on the machine that ran HARBOR.md step 9, with
  the `VKS_CLUSTER` and `GIT_SERVER` you ran CICD.md with and that cluster's kubeconfig there (or copy the
  new `harbor-ca.crt` into the Harbor folder of the machine that ran CICD.md, and run it there): it refreshes
  the ConfigMap `harbor-ca` with your root CA and prints `configmap/harbor-ca configured`. Until then builds
  cannot push. For a Harbor that step 8 renamed this is not enough: CICD.md step 3 keeps the Secrets
  `harbor-push` and `harbor-pull`, which hold the old name. As its **If not** says for expired robots,
  delete both robots and both Secrets and run it again, on the machine that ran HARBOR.md step 9: its
  `harbor-data-values.yml` holds the new name, which CICD.md steps 3 and 7 read. Then give the build the new
  name: with Tekton, run [CICD.md step 7](CICD.md#with-gitea-and-tekton-2) again; with GitLab, replace the old
  name with the new one in `.gitlab-ci.yml` of the project `cicd/ci` (three places; CICD.md step 4, run
  again, keeps that file). Then run [CICD.md step 6](CICD.md#6-build-it-once) again, which builds and writes
  the new name into `deploy`: until then, ArgoCD deploys the image by its old name.
- **Browsers:** [USER-IDP-LOGIN.md step
  2](USER-IDP-LOGIN.md#2-trust-the-cas-once-on-the-machine-whose-browser-you-sign-in-with), with `CA_FILE` set
  to `$HOME/root.crt` (on Windows after WSL: `$HOME\root.crt`). On Linux set both `CA_NAME` and `OLD_NAME`
  to a name of your own, such as `ACME root CA k8s.example.com`: with that step's values the block removes
  the Keycloak CA you trust. Trust the root CA,
  never the intermediate CA ([ACME-CA.md step 8](ACME-CA.md#8-trust-the-root-ca-on-the-clients)).

A machine that already trusts your root CA, for ArgoCD for example, needs nothing new for browsers.

## 11. Renewal

Your CA signs certificates of 30 days at most ([ACME-CA.md](ACME-CA.md#4-put-the-intermediate-ca-and-cajson-in-place)),
and cert-manager renews Harbor's by itself while the CA and the DNS server answer: by default when two thirds
of its life have passed, after about 20 days. Harbor does not take the renewed certificate: about every 20
days, within about 10 days of the renewal (before the old one ends), the **vCenter administrator** runs step 7
again, then step 8 without its rename: HARBOR.md step 13's items 1 to 4. Each restart is a short gap in pushes
and pulls. Harbor's CA, your root CA, stays the same, and in a test VKS replaced no node: after the restart, run
HARBOR.md step 11, not HARBOR.md step 8's wait. Also after your intermediate CA is replaced
([ACME-CA.md step 9](ACME-CA.md#9-replace-the-intermediate-ca-before-it-ends)) the root stays: run HARBOR.md
step 11, and HARBOR.md step 8 only if it fails.
<!-- MEASURED 2026-12-08: renewal with the same intermediate and root CA replaced no machine in 30 minutes
(1 control plane + 1 worker); machine-agent-conf and the registry CA annotation unchanged; step 11 OK at +5 and
+30 min. A renewal across an intermediate CA change is not measured. -->

To see when cert-manager renews next and whether Harbor serves the latest certificate, run this check; it
changes nothing. It compares the serial number of the certificate Harbor serves at its name with the one in
`harbor-acme-tls`, and prints when the served one ends. Put the renewal time it prints in your calendar.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
HARBOR_DIR="$HOME/.config/vks-guides/harbor-${SUPERVISOR_CONTEXT}"

HARBOR_FQDN="$(sed -n 's/^hostname: //p' "$HARBOR_DIR/harbor-data-values.yml" 2>/dev/null | tr -d '\r')"
if [ -z "$HARBOR_FQDN" ]; then
  echo "FAILED: no hostname in $HARBOR_DIR/harbor-data-values.yml (HARBOR.md step 4)"
elif ! NS="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get namespace -l appplatform.vmware.com/serviceId=harbor -o jsonpath='{.items[*].metadata.name}')"; then
  echo "FAILED: cannot list the Supervisor's namespaces (see the error above)"
elif [ -z "$NS" ] || [ "$NS" != "${NS#* }" ]; then
  echo "FAILED: Harbor namespaces on this Supervisor: '${NS}' (expected exactly one)"
elif ! CRT="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" get secret harbor-acme-tls -o jsonpath='{.data.tls\.crt}')" || [ -z "$CRT" ]; then
  echo "FAILED: no certificate in the Secret harbor-acme-tls in $NS (see any error above)"
else
  RENEW="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" get certificate harbor-acme -o jsonpath='{.status.renewalTime}')"
  ISSUED="$(printf '%s\n' "$CRT" | openssl base64 -d -A | openssl x509 -noout -serial 2>/dev/null)"
  SERVED="$(openssl s_client -connect "$HARBOR_FQDN:443" -servername "$HARBOR_FQDN" </dev/null 2>/dev/null | openssl x509 -noout -serial -enddate 2>/dev/null)"
  if [ -z "$ISSUED" ] || [ -z "$SERVED" ]; then
    echo "FAILED: the issued certificate (${ISSUED:-not readable}) or the served one (${SERVED:-no answer from $HARBOR_FQDN:443}) could not be read"
  else
    printf 'Harbor at %s serves:\n%s\n' "$HARBOR_FQDN" "$SERVED"
    echo "cert-manager renews next: ${RENEW:-not readable}"
    case "$SERVED" in
      "$ISSUED"*) echo "ok: Harbor serves the latest certificate, $ISSUED" ;;
      *) echo "RUN steps 7 and 8: the latest certificate is $ISSUED" ;;
    esac
  fi
fi
unset CRT
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$HARBOR_DIR = "$HOME\.config\vks-guides\harbor-${SUPERVISOR_CONTEXT}"

$VALUES = "$HARBOR_DIR\harbor-data-values.yml"
$HARBOR_FQDN = if (Test-Path $VALUES) { "$((Get-Content $VALUES | Where-Object { $_ -cmatch '^hostname: ' }) -replace '^hostname: ', '')".Trim() } else { '' }
$global:LASTEXITCODE = $null
$NS = @(kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get namespace -l appplatform.vmware.com/serviceId=harbor -o name)
$RC = $LASTEXITCODE
$ISSUED = $null; $SRV = $null; $ERR = $null; $RENEW = $null
if ($RC -eq 0 -and $NS.Count -eq 1) {
  $NS = $NS[0] -replace '^namespace/', ''
  $global:LASTEXITCODE = $null
  $CRT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS get secret harbor-acme-tls -o jsonpath='{.data.tls\.crt}'
  if ($LASTEXITCODE -eq 0 -and $CRT) { try { $ISSUED = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($CRT)).SerialNumber } catch { } }
  $RENEW = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS get certificate harbor-acme -o jsonpath='{.status.renewalTime}'
}
if ($HARBOR_FQDN -and $ISSUED) {
  $T = [Net.Sockets.TcpClient]::new()
  try {
    if (-not $T.ConnectAsync($HARBOR_FQDN, 443).Wait(20000)) { throw "no answer from ${HARBOR_FQDN}:443" }
    $T.ReceiveTimeout = 20000
    $SS = [Net.Security.SslStream]::new($T.GetStream(), $false, { param($o, $c, $ch, $e) $true })
    $SS.AuthenticateAsClient($HARBOR_FQDN)
    $SRV = [Security.Cryptography.X509Certificates.X509Certificate2]::new($SS.RemoteCertificate)
  } catch { $ERR = "$_" } finally { $T.Close() }
}
if (-not $HARBOR_FQDN) {
  "FAILED: no hostname in $VALUES (HARBOR.md step 4)"
} elseif ($RC -ne 0) {
  "FAILED: cannot list the Supervisor's namespaces (see the error above)"
} elseif ($NS.Count -ne 1) {
  "FAILED: Harbor namespaces on this Supervisor: '$($NS -join ' ')' (expected exactly one)"
} elseif (-not $ISSUED) {
  "FAILED: no certificate in the Secret harbor-acme-tls in $NS (see any error above)"
} elseif (-not $SRV) {
  if ($ERR) { $ERR }
  "FAILED: the served certificate could not be read from ${HARBOR_FQDN}:443"
} else {
  "Harbor at $HARBOR_FQDN serves serial=$($SRV.SerialNumber), notAfter=$($SRV.NotAfter)"
  "cert-manager renews next: $(if ($RENEW) { $RENEW } else { 'not readable' })"
  if ($SRV.SerialNumber -eq $ISSUED) { "ok: Harbor serves the latest certificate, serial=$ISSUED" } else { "RUN steps 7 and 8: the latest certificate is serial=$ISSUED" }
}
Remove-Variable CRT -ErrorAction SilentlyContinue
```

</details>

**Expect:** `Harbor at <Harbor's name> serves` with its `serial=…` and `notAfter=…` (when it ends), `cert-manager
renews next: <time>`, then `ok: Harbor serves the latest certificate, serial=…`. After a renewal, until you
run steps 7 and 8: `RUN steps 7 and 8: the latest certificate is serial=…`.

**If not:**
- `RUN steps 7 and 8: …`: do them before the served certificate's `notAfter`.
- `FAILED: no certificate in the Secret …`: step 6 has not finished, or the Certificate was deleted (step 12).
- `FAILED: … could not be read`: your machine cannot resolve Harbor's name or reach it on port 443
  (Prerequisites table).
- `Forbidden`: log in as a vCenter administrator.

The others keep the chain working: the **CA administrator**, with the root CA's owner, replaces the
intermediate CA by day 60 of its 90 days ([ACME-CA.md step 9](ACME-CA.md#9-replace-the-intermediate-ca-before-it-ends)),
and the next renewal carries it, with the same root CA; the **DNS administrator**, after [Change a
key](ACME-DNS.md#change-a-key), hands the new key over as in step 4, with `REPLACE="yes"`. Until then
cert-manager cannot renew.

## 12. Go back to Harbor's own certificate

**vCenter administrator, in a maintenance window.** First do what [HARBOR.md step
13](HARBOR.md#13-use-your-organizations-certificate-optional) says at its end: set `HARBOR_TLS_CRT`,
`HARBOR_TLS_KEY` and `HARBOR_CA_CRT` to `""` and do its items again. Harbor then serves its earlier CA, and
VKS replaces the nodes again; after its HARBOR.md step 9, clients trust Harbor's CA again with [IMAGE.md steps 1
and 2](IMAGE.md#1-get-harbors-ca), compared with step 9's fingerprint, and pipelines with [CICD.md step
3](CICD.md#3-give-the-cluster-two-harbor-robots) again, as in step 10. Harbor keeps its name and its address
record. Its name stays in your zone, so keep the DNS server running, or rename Harbor with [HARBOR.md step
12](HARBOR.md#12-change-harbors-hostname-optional). Browsers keep trusting your root CA (step 10); remove it
there only if no other app uses it.

Then run this block on the same machine to stop the renewals and delete what this page made. It reads everything
it needs before it deletes anything. It stops while `harbor-data-values.yml` still holds a certificate. It also
stops while Harbor still serves a certificate from your ACME CA: it asks Harbor at the `hostname:` of
`harbor-data-values.yml`, the name Harbor has now, and checks whether that certificate chains to your root CA, the
file `harbor-root-ca.crt` that step 7 wrote into the folder `acme`. That check finds your ACME CA when Harbor sends
its intermediate CA with the certificate, as HARBOR.md step 13 gives it, or when `acme/harbor.crt` holds it. It
deletes the Certificate `harbor-acme`, its Secret `harbor-acme-tls` and, last, the folder `acme`. When no other
Certificate in Harbor's namespace uses the Issuer `acme-issuer` and no challenge is open, it also deletes the
Issuer, its account Secret `acme-issuer-account` and the DNS key's Secret, whose name it reads from the Issuer. Set
`KEY_NAME` only when the Issuer is already gone.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
HARBOR_DIR="$HOME/.config/vks-guides/harbor-${SUPERVISOR_CONTEXT}"
KEY_NAME=""

VALUES="$HARBOR_DIR/harbor-data-values.yml"
ACME_DIR="$HARBOR_DIR/acme"
HARBOR_FQDN="$(sed -n 's/^hostname: //p' "$VALUES" 2>/dev/null | tr -d '\r')"
case "$(openssl verify -help 2>&1)" in
  *-no-CAstore*) OSSL=ok ;;
  *) OSSL=old ;;
esac
READ=""
GO=""
CHK_DIR=""
if [ "$OSSL" != ok ]; then
  echo "FAILED: this openssl is $(openssl version); it needs OpenSSL 3 or later (Prerequisites); nothing was deleted"
elif [ ! -f "$VALUES" ] || [ -z "$HARBOR_FQDN" ]; then
  echo "FAILED: no hostname in $VALUES (HARBOR.md step 4); nothing was deleted"
elif grep -q '^  tls\.crt: |' "$VALUES"; then
  echo "FAILED: $VALUES still holds a certificate: first do HARBOR.md step 13 with the three variables empty; nothing was deleted"
elif ! NS="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get namespace -l appplatform.vmware.com/serviceId=harbor -o jsonpath='{.items[*].metadata.name}')"; then
  echo "FAILED: cannot list the Supervisor's namespaces (see the error above); nothing was deleted"
elif [ -z "$NS" ] || [ "$NS" != "${NS#* }" ]; then
  echo "FAILED: Harbor namespaces on this Supervisor: '${NS}' (expected exactly one); nothing was deleted"
elif ! CERTS="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" get certificate --no-headers -o 'custom-columns=NAME:.metadata.name,ISSUER:.spec.issuerRef.name')"; then
  echo "FAILED: cannot list the Certificates in $NS (see the error above); nothing was deleted"
elif ! W="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" get challenge -o name)"; then
  echo "FAILED: cannot list the challenges in $NS (see the error above); nothing was deleted"
elif ! ISS="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" get issuer acme-issuer --ignore-not-found -o jsonpath='{.metadata.name}:{.spec.acme.solvers[*].dns01.rfc2136.tsigSecretSecretRef.name}')"; then
  echo "FAILED: cannot read the Issuer acme-issuer (see the error above); nothing was deleted"
elif ! TLS="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" get secret harbor-acme-tls --ignore-not-found -o name)" \
     || ! ACCT="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" get secret acme-issuer-account --ignore-not-found -o name)"; then
  echo "FAILED: cannot read the Secrets harbor-acme-tls and acme-issuer-account in $NS (see the error above); nothing was deleted"
else
  READ=ok
  MINE="$(printf '%s\n' "$CERTS" | awk '$1 == "harbor-acme" { print $1 }')"
  OTHERS="$(printf '%s\n' "$CERTS" | awk '$1 != "harbor-acme" && $2 == "acme-issuer" { printf "%s ", $1 }')"
  if [ -n "$ISS" ]; then KEY_NAME="${ISS#*:}"; fi
fi
if [ "$READ" != ok ]; then
  :
elif [ -z "$MINE$TLS" ] && [ ! -d "$ACME_DIR" ]; then
  GO=yes
elif ! openssl x509 -in "$ACME_DIR/harbor-root-ca.crt" -noout 2>/dev/null || ! openssl x509 -in "$ACME_DIR/harbor.crt" -noout 2>/dev/null; then
  echo "FAILED: $ACME_DIR/harbor-root-ca.crt or harbor.crt (step 7) is missing or not a certificate: this block needs it to check which CA the certificate Harbor serves comes from; nothing was deleted"
elif ! CHK_DIR="$(mktemp -d)"; then
  echo "FAILED: no temporary folder (see the error above); nothing was deleted"
elif ! { openssl s_client -connect "$HARBOR_FQDN:443" -servername "$HARBOR_FQDN" -showcerts </dev/null 2>/dev/null | sed -n '/BEGIN CERT/,/END CERT/p' > "$CHK_DIR/served.pem"; openssl x509 -in "$CHK_DIR/served.pem" -noout 2>/dev/null; }; then
  echo "FAILED: the certificate Harbor serves at $HARBOR_FQDN:443 could not be read; nothing was deleted"
elif V="$(cat "$CHK_DIR/served.pem" "$ACME_DIR/harbor.crt" > "$CHK_DIR/chain.pem" 2>/dev/null; openssl verify -no-CApath -no-CAstore -no_check_time -CAfile "$ACME_DIR/harbor-root-ca.crt" -untrusted "$CHK_DIR/chain.pem" "$CHK_DIR/served.pem" 2>&1)"; then
  echo "FAILED: Harbor at $HARBOR_FQDN still serves a certificate from your ACME CA: go back to Harbor's own certificate first (HARBOR.md step 13), then run this block again; nothing was deleted"
elif case "$V" in *"error 2 at "*|*"error 18 at "*|*"error 19 at "*|*"error 20 at "*) false ;; *) true ;; esac; then
  printf '%s\n' "$V"
  echo "FAILED: cannot tell whether the certificate Harbor serves at $HARBOR_FQDN comes from your ACME CA (see openssl's lines above); nothing was deleted"
else
  echo "ok: the certificate Harbor serves at $HARBOR_FQDN is not from your ACME CA"
  GO=yes
fi
if [ -n "$CHK_DIR" ]; then rm -rf "$CHK_DIR"; fi
if [ "$GO" != yes ]; then
  :
elif ! kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" delete certificate harbor-acme --ignore-not-found; then
  echo "FAILED: the Certificate harbor-acme was not deleted (see the error above); nothing else was deleted"
else
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" delete secret harbor-acme-tls --ignore-not-found
  if [ -n "$KEY_NAME" ]; then KEY_SHOWN="$KEY_NAME"; else KEY_SHOWN="the DNS key's Secret"; fi
  if [ -n "$OTHERS" ]; then
    echo "kept: acme-issuer, acme-issuer-account and $KEY_SHOWN, which these Certificates use: $OTHERS"
  elif [ -n "$W" ]; then
    echo "NOT YET: a challenge is still open; acme-issuer, acme-issuer-account and $KEY_SHOWN were kept: run this block again in a minute"
  elif [ -n "$KEY_NAME" ]; then
    kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" delete issuer acme-issuer --ignore-not-found
    kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" delete secret acme-issuer-account "$KEY_NAME" --ignore-not-found
  else
    kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" delete issuer acme-issuer --ignore-not-found
    kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$NS" delete secret acme-issuer-account --ignore-not-found
    if [ -n "$ISS$ACCT$MINE$TLS" ] || [ -d "$ACME_DIR" ]; then
      echo "kept: the DNS key's Secret, which no Issuer names: set KEY_NAME to its name and run this block again"
    fi
  fi
  if [ ! -e "$ACME_DIR" ] && [ ! -L "$ACME_DIR" ]; then echo "already gone: $ACME_DIR"; elif rm -rf "$ACME_DIR"; then echo "deleted: $ACME_DIR"; else echo "FAILED: $ACME_DIR was not deleted (see the error above)"; fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$HARBOR_DIR = "$HOME\.config\vks-guides\harbor-${SUPERVISOR_CONTEXT}"
$KEY_NAME = ""

$VALUES = "$HARBOR_DIR\harbor-data-values.yml"
$ACME_DIR = "$HARBOR_DIR\acme"
$HARBOR_FQDN = if (Test-Path -LiteralPath $VALUES -PathType Leaf) { "$((Get-Content -LiteralPath $VALUES | Where-Object { $_ -cmatch '^hostname: ' }) -replace '^hostname: ', '')".Trim() } else { '' }
$HASCRT = $HARBOR_FQDN -and @(Get-Content -LiteralPath $VALUES | Where-Object { $_ -cmatch '^  tls\.crt: \|' }).Count -gt 0
$NS = @(); $RC = $null; $CERTS = @(); $W = $null; $ISS = $null; $TLS = $null; $ACCT = $null
$RC2 = $null; $RC3 = $null; $RC4 = $null; $RC5 = $null; $RC6 = $null
if ($HARBOR_FQDN -and -not $HASCRT) {
  $global:LASTEXITCODE = $null
  $NS = @(kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get namespace -l appplatform.vmware.com/serviceId=harbor -o name)
  $RC = $LASTEXITCODE
}
if ($RC -eq 0 -and $NS.Count -eq 1) {
  $NS = $NS[0] -replace '^namespace/', ''
  $global:LASTEXITCODE = $null
  $CERTS = @(kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS get certificate --no-headers -o 'custom-columns=NAME:.metadata.name,ISSUER:.spec.issuerRef.name')
  $RC2 = $LASTEXITCODE
  $global:LASTEXITCODE = $null
  $W = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS get challenge -o name
  $RC3 = $LASTEXITCODE
  $global:LASTEXITCODE = $null
  $ISS = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS get issuer acme-issuer --ignore-not-found -o jsonpath='{.metadata.name}:{.spec.acme.solvers[*].dns01.rfc2136.tsigSecretSecretRef.name}'
  $RC4 = $LASTEXITCODE
  $global:LASTEXITCODE = $null
  $TLS = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS get secret harbor-acme-tls --ignore-not-found -o name
  $RC5 = $LASTEXITCODE
  $global:LASTEXITCODE = $null
  $ACCT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS get secret acme-issuer-account --ignore-not-found -o name
  $RC6 = $LASTEXITCODE
}
$READ = $RC2 -eq 0 -and $RC3 -eq 0 -and $RC4 -eq 0 -and $RC5 -eq 0 -and $RC6 -eq 0
$MINE = @($CERTS | Where-Object { ($_ -split '\s+')[0] -ceq 'harbor-acme' })
$OTHERS = @($CERTS | Where-Object { $F = $_ -split '\s+'; $F[0] -cne 'harbor-acme' -and $F[1] -ceq 'acme-issuer' } | ForEach-Object { ($_ -split '\s+')[0] })
if ($READ -and $ISS) { $KEY_NAME = "$ISS" -replace '^[^:]*:', '' }
$CHECK = $MINE.Count -gt 0 -or [bool]$TLS -or (Test-Path -LiteralPath $ACME_DIR)
$ROOT = $null; $SRV = $null; $ACME = $null; $ERR = $null
$SENT = [Collections.ArrayList]::new()
if ($READ -and $CHECK) {
  try { $ROOT = [Security.Cryptography.X509Certificates.X509Certificate2]::new((Resolve-Path -LiteralPath "$ACME_DIR\harbor-root-ca.crt").Path) } catch { }
}
if ($ROOT) {
  $T = [Net.Sockets.TcpClient]::new()
  try {
    if (-not $T.ConnectAsync($HARBOR_FQDN, 443).Wait(20000)) { throw "no answer from ${HARBOR_FQDN}:443" }
    $T.ReceiveTimeout = 20000
    $SS = [Net.Security.SslStream]::new($T.GetStream(), $false, { param($o, $c, $ch, $e) if ($ch) { foreach ($EL in $ch.ChainElements) { [void]$SENT.Add([Security.Cryptography.X509Certificates.X509Certificate2]::new($EL.Certificate)) } }; $true })
    $SS.AuthenticateAsClient($HARBOR_FQDN)
    $SRV = [Security.Cryptography.X509Certificates.X509Certificate2]::new($SS.RemoteCertificate)
  } catch { $ERR = "$_" } finally { $T.Close() }
}
if ($SRV) {
  try {
    $X = [Security.Cryptography.X509Certificates.X509Chain]::new()
    $X.ChainPolicy.RevocationMode = 'NoCheck'
    $X.ChainPolicy.VerificationFlags = 'AllowUnknownCertificateAuthority, IgnoreNotTimeValid'
    [void]$X.ChainPolicy.ExtraStore.Add($ROOT)
    foreach ($C in $SENT) { [void]$X.ChainPolicy.ExtraStore.Add($C) }
    if (Test-Path -LiteralPath "$ACME_DIR\harbor.crt" -PathType Leaf) {
      foreach ($PEM in [regex]::Matches((Get-Content -Raw -LiteralPath "$ACME_DIR\harbor.crt"), '-----BEGIN CERTIFICATE-----([A-Za-z0-9+/=\s]+)-----END CERTIFICATE-----')) {
        [void]$X.ChainPolicy.ExtraStore.Add([Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String(($PEM.Groups[1].Value -replace '\s', ''))))
      }
    }
    [void]$X.Build($SRV)
    $ACME = $X.ChainElements[$X.ChainElements.Count - 1].Certificate.Thumbprint -eq $ROOT.Thumbprint
  } catch { $ERR = "$_" }
}
if (-not $HARBOR_FQDN) {
  "FAILED: no hostname in $VALUES (HARBOR.md step 4); nothing was deleted"
} elseif ($HASCRT) {
  "FAILED: $VALUES still holds a certificate: first do HARBOR.md step 13 with the three variables empty; nothing was deleted"
} elseif ($RC -ne 0) {
  "FAILED: cannot list the Supervisor's namespaces (see the error above); nothing was deleted"
} elseif ($NS.Count -ne 1) {
  "FAILED: Harbor namespaces on this Supervisor: '$($NS -join ' ')' (expected exactly one); nothing was deleted"
} elseif ($RC2 -ne 0) {
  "FAILED: cannot list the Certificates in $NS (see the error above); nothing was deleted"
} elseif ($RC3 -ne 0) {
  "FAILED: cannot list the challenges in $NS (see the error above); nothing was deleted"
} elseif ($RC4 -ne 0) {
  "FAILED: cannot read the Issuer acme-issuer (see the error above); nothing was deleted"
} elseif ($RC5 -ne 0 -or $RC6 -ne 0) {
  "FAILED: cannot read the Secrets harbor-acme-tls and acme-issuer-account in $NS (see the error above); nothing was deleted"
} elseif ($CHECK -and -not $ROOT) {
  "FAILED: $ACME_DIR\harbor-root-ca.crt (step 7) is missing or not a certificate: this block needs it to check which CA the certificate Harbor serves comes from; nothing was deleted"
} elseif ($CHECK -and -not $SRV) {
  if ($ERR) { $ERR }
  "FAILED: the certificate Harbor serves at ${HARBOR_FQDN}:443 could not be read; nothing was deleted"
} elseif ($CHECK -and $ACME -eq $true) {
  "FAILED: Harbor at $HARBOR_FQDN still serves a certificate from your ACME CA: go back to Harbor's own certificate first (HARBOR.md step 13), then run this block again; nothing was deleted"
} elseif ($CHECK -and $ACME -ne $false) {
  if ($ERR) { $ERR }
  "FAILED: cannot tell whether the certificate Harbor serves at $HARBOR_FQDN comes from your ACME CA (see the error above); nothing was deleted"
} else {
  if ($CHECK) { "ok: the certificate Harbor serves at $HARBOR_FQDN is not from your ACME CA" }
  $global:LASTEXITCODE = $null
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS delete certificate harbor-acme --ignore-not-found
  if ($LASTEXITCODE -ne 0) {
    "FAILED: the Certificate harbor-acme was not deleted (see the error above); nothing else was deleted"
  } else {
    kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS delete secret harbor-acme-tls --ignore-not-found
    $KEY_SHOWN = if ($KEY_NAME) { $KEY_NAME } else { "the DNS key's Secret" }
    if ($OTHERS.Count -gt 0) {
      "kept: acme-issuer, acme-issuer-account and $KEY_SHOWN, which these Certificates use: $($OTHERS -join ' ')"
    } elseif ($W) {
      "NOT YET: a challenge is still open; acme-issuer, acme-issuer-account and $KEY_SHOWN were kept: run this block again in a minute"
    } elseif ($KEY_NAME) {
      kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS delete issuer acme-issuer --ignore-not-found
      kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS delete secret acme-issuer-account $KEY_NAME --ignore-not-found
    } else {
      kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS delete issuer acme-issuer --ignore-not-found
      kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $NS delete secret acme-issuer-account --ignore-not-found
      if ($ISS -or $ACCT -or $CHECK) { "kept: the DNS key's Secret, which no Issuer names: set KEY_NAME to its name and run this block again" }
    }
    $WAS = Test-Path -LiteralPath $ACME_DIR
    Remove-Item -Recurse -Force -ErrorAction SilentlyContinue -LiteralPath $ACME_DIR
    if (-not $WAS) { "already gone: $ACME_DIR" } elseif (Test-Path -LiteralPath $ACME_DIR) { "FAILED: $ACME_DIR was not deleted" } else { "deleted: $ACME_DIR" }
  }
}
```

</details>

**Expect:** `ok: the certificate Harbor serves at <Harbor's name> is not from your ACME CA`,
`certificate.cert-manager.io "harbor-acme" deleted`, `secret "harbor-acme-tls" deleted`, `issuer.cert-manager.io
"acme-issuer" deleted`, `secret "acme-issuer-account" deleted` and `secret "supervisor-svc-harbor-…" deleted` (newer
kubectl adds `from <Harbor's namespace> namespace`), then `deleted: …/acme`. On a second run: `already gone: …/acme` alone:
the first run deleted everything.

**If not:**
- `already gone: …/acme` on the first run: step 7 ran on another machine; delete the folder `acme` there (it holds
  Harbor's private key).
- `FAILED: this openssl is …`: install OpenSSL 3 or later ([PREREQS.md](PREREQS.md)).
- `FAILED: … still holds a certificate` or `FAILED: Harbor at … still serves a certificate from your ACME CA`: do
  HARBOR.md step 13 with the three variables `""` first, as above, until Harbor serves its own certificate again.
- `FAILED: …harbor-root-ca.crt … (step 7) is missing …`: run the block on the machine that ran step 7, or run step 7
  again, which writes it while the Certificate `harbor-acme` is there, then this block. If you run step 7 again here,
  delete the folder `acme` on the machine that ran it before too: it holds Harbor's private key.
- `FAILED: the certificate Harbor serves … could not be read`: your machine cannot resolve Harbor's name, the
  `hostname:` line of `harbor-data-values.yml`, or reach it on port 443 (Prerequisites table).
- `FAILED: cannot tell whether the certificate Harbor serves …`: the lines above it say why the check could not
  finish: fix that, then run this block again; if they name a file in the folder `acme`, run step 7 again
  first.
- `FAILED: Harbor namespaces …` or `… cannot list …` or `… cannot read …`: read the error above it, then run the
  block again.
- `kept: acme-issuer …`: another Certificate in Harbor's namespace uses the Issuer; delete it first if you no
  longer need it, then run this block again.
- `NOT YET: a challenge is still open`: run the block again in a minute; one that stays: `kubectl --kubeconfig
  <Supervisor kubeconfig> -n <Harbor's namespace> describe challenge` shows why.
- `kept: the DNS key's Secret …` on a first run: set `KEY_NAME` to step 5's `KEY_NAME` (`supervisor-<Harbor's
  namespace>` when it was empty) and run the block again.
- `Forbidden`: log in as a vCenter administrator.

Then the DNS administrator revokes the key ([ACME-DNS.md, Revoke a key](ACME-DNS.md#revoke-a-key)). That takes
away only the key, its grants and its TXT records; Harbor's address record stays.

## Values that must match

Each value is set once and read by later steps; a value that differs breaks the chain, often with an error
that does not name it.

| value | example | set by | read by |
|---|---|---|---|
| the zone | `k8s.example.com` | ACME-DNS.md steps 2 and 3 (`ZONE`) | ACME-DNS.md steps 4, 5, 7 and 8, ACME-CA.md steps 1, 2, 4, 6 and 9 (`ZONE`), steps 5 and 6 (`DNS_ZONE`) |
| the CA's address | `https://ca.k8s.example.com/acme/acme/directory` | ACME-CA.md step 7 | step 5 (`ACME_SERVER`) |
| the root CA file and its fingerprint | `root.crt` | ACME-CA.md step 2, sent in step 7 | steps 5 and 7 (`ROOT_CA_FILE`, `ROOT_SHA256`), USER-IDP-LOGIN.md step 2 (`CA_FILE`) |
| the DNS server's address | `192.0.2.10` | ACME-DNS.md steps 2 and 3 (`DNS_IP`) | ACME-DNS.md steps 4, 5, 7 and 8 (`DNS_IP`) and step 6 (`DNS_SSH`, after the `@`), ACME-CA.md steps 1, 3 and 5 (`DNS_IP`), step 5 (`DNS_SERVER`, with `:53`) |
| Harbor's namespace | `svc-harbor-…` | the Supervisor, when Harbor is installed (HARBOR.md step 7 prints it after `Harbor namespace:`; step 1, run again, after `namespace/`) | ACME-DNS.md steps 4 to 6 (`VSPHERE_NAMESPACE`, `APP_NAMESPACE`); steps 5 to 7, 11 and 12 find it themselves |
| the Supervisor's address | `192.0.2.50:443` | the Supervisor kubeconfig (step 3) | ACME-DNS.md steps 4 to 6 (`VKS_API`) |
| the DNS key's name | `supervisor-svc-harbor-…` | ACME-DNS.md step 4 (`KEY_NAME`) | ACME-DNS.md steps 5, 6 and 8, steps 5 and 12 (`KEY_NAME`) |
| Harbor's name | `harbor.k8s.example.com` | HARBOR.md step 4 or step 12 (`hostname:` in `harbor-data-values.yml`) | ACME-DNS.md step 5 (`APP_HOST`), the address record (`HOST`), steps 1, 6, 7, 11 and 12 |
| Harbor's address | the address HARBOR.md step 7 prints | the Supervisor | the address record (step 1 for a new Harbor, else step 3; `ADDRESS`) |
| `SUPERVISOR_CONTEXT` | `supervisor` | your Supervisor login | every block of this page and of HARBOR.md |

## References

**Official cert-manager, Smallstep, bind and Broadcom documentation for this page (step-ca 0.30.2, bind 9.20, VCF 9.1)**

- cert-manager: [ACME](https://cert-manager.io/docs/configuration/acme/), [RFC-2136](https://cert-manager.io/docs/configuration/acme/dns01/rfc2136/), [Certificate resource](https://cert-manager.io/docs/usage/certificate/)
- Smallstep: [Install step-ca](https://smallstep.com/docs/step-ca/installation/), [Configuration](https://smallstep.com/docs/step-ca/configuration/)
- bind 9 reference: [9.20](https://bind9.readthedocs.io/en/v9.20.24/reference.html) ([update-policy](https://bind9.readthedocs.io/en/v9.20.24/reference.html#dynamic-update-policies))
- Broadcom (VCF 9.1): [Supervisor Service Supported Input Parameters and Day 2 Alternations](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/using-harbor-as-vcf-service/using-harbor-as-a-vcf-service/supervisor-service-supported-input-parameters-and-day-2-alternations.html) (changing Harbor's certificate and name after install), [Using Harbor as a Private Registry](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/managing-vsphere-kuberenetes-service-clusters-and-workloads/using-private-registries-with-tkg-service-clusters/install-the-harbor-supervisor-service.html) (the node update)

Back to [README](../README.md).
