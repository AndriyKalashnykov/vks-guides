# Create a VKS cluster and deploy an app with ArgoCD

ArgoCD is a program that reads a folder in Git and applies what it describes to a place it may
deploy to (a *destination*): a vSphere Namespace or a VKS cluster. On a Supervisor it is the ArgoCD
Service: a vCenter administrator installs the service once, then a vSphere Namespace runs its own
ArgoCD (an *instance*). In this guide ArgoCD creates a VKS cluster from the chart in
[`argocd/guest-cluster`](../argocd/guest-cluster), then deploys the app in
[`argocd/test-web-apps`](../argocd/test-web-apps) into that cluster and keeps it in sync: if someone
changes or deletes the app on the cluster, ArgoCD puts it back.

You choose two vSphere Namespaces: one that runs ArgoCD (you set it as `ARGOCD_NAMESPACE` in the
blocks) and one that holds the VKS cluster (`VSPHERE_NAMESPACE`). They can be the same namespace.

## Prerequisites

- a [vSphere Namespace](NAMESPACE.md) where your SSO user has the **Namespaces Edit** role, and a
  [Supervisor login](SUPERVISOR-LOGIN.md);
- [kubectl](KUBECTL.md), [jq and openssl](PREREQS.md), and for steps 8 and 10.3 [curl](PREREQS.md);
- for steps 2, 10.1, 10.2 and 11: a vCenter administrator;
- three free load-balancer addresses: one for ArgoCD (step 3), one for the VKS cluster's API
  (step 6), one for the test app (step 8);
- for step 6: a vSphere Namespace that offers `best-effort-medium`, with about 84 GB of storage
  free;
- for step 12: your organization's ACME CA ([CERTIFICATES.md](CERTIFICATES.md), option A) and its
  root CA certificate in a file; a DNS key that may write only
  `_acme-challenge.<ArgoCD host name>`, in a Secret of `ARGOCD_NAMESPACE` with the key under
  `secret`, from your DNS administrator, with the key's name and the DNS server's address
  ([ACME-DNS.md, Hand the key to a vSphere Namespace](ACME-DNS.md#hand-the-key-to-a-vsphere-namespace-supervisor));
  openssl 3 or later. On macOS the built-in `openssl`
  (LibreSSL) lacks what 12.4 uses: install OpenSSL 3 with Homebrew (`brew install openssl@3`) and,
  in each terminal you use for step 12, run `PATH="$(brew --prefix openssl@3)/bin:$PATH"`.

Written for ArgoCD Service 1.3.0 on VCF 9.1.1 with VKS 3.8.

The connections this guide needs, for a firewall (all TCP, besides DNS, which is UDP and TCP; for a registry, also
the hosts in [Registry hosts](PREREQS.md#registry-hosts-for-a-firewall)):

| from | to | port | for |
|---|---|---|---|
| your machine (laptop or jump box) | the Supervisor's address | 443 | kubectl with the Supervisor login (steps 1, 3 to 12) |
| your machine (laptop or jump box) | the VKS cluster's API address (in its kubeconfig) | 6443 | kubectl (step 8) |
| your browser | `support.broadcom.com` | 443 | downloading the service manifest (steps 2, 10.2) |
| your browser | vCenter (the vSphere Client) | 443 | steps 2, 10.2 and 11 |
| the Supervisor | `projects.packages.broadcom.com` | 443 | ArgoCD's images, with the `legacy` manifest (steps 2, 3, 10.2, 10.3) |
| your browser | ArgoCD's address (step 4) | 443 | ArgoCD's web page |
| your machine (laptop or jump box) | ArgoCD's address (step 4) | 443 | asking ArgoCD its version (step 10.3), checking its certificate (steps 12.4 to 12.6) |
| ArgoCD, on the Supervisor | `github.com` | 443 | reading this repository (steps 6, 8) |
| ArgoCD, on the Supervisor | the VKS cluster's API address | 6443 | deploying the test app (steps 7, 8) |
| the VKS cluster's nodes | `docker.io` | 443 | the test app's image (step 8) |
| your machine (laptop or jump box) | the test app's address (step 8) | 80 | checking that the app answers |
| the Supervisor control plane (cert-manager; on a VDS network, allow both its management-network addresses (in static mode, the five consecutive addresses that start at **Starting IP Address**, in **Management Network**; with DHCP, the addresses your DHCP server gives the control plane) and its workload network's addresses (**IP Address Range(s)** of the primary network in **Workload Networks**), in the vSphere Client under **Configure** → **Supervisor** → **Network**; with NSX, the source addresses the vSphere administrator names) | your ACME CA | 443 | requesting ArgoCD's certificate (step 12) |
| the Supervisor control plane (as above) | the DNS servers set for the Supervisor's workload network | 53 (UDP and TCP) | finding your zone and its name server (step 12) |
| the Supervisor control plane (as above) | the DNS servers set for the Supervisor's management network | 53 (UDP and TCP) | the CA's name and the zone's name server's name (step 12) |
| the Supervisor control plane (as above) | your DNS server | 53 (UDP and TCP) | writing (DNS UPDATE) and checking the challenge record (step 12) |
| the DNS servers set for the Supervisor's workload and management networks | your DNS server | 53 (UDP and TCP) | the zone's names: the challenge record, the CA's and the name server's (step 12) |
| your ACME CA | your DNS server | 53 | reading the challenge record (step 12) |

## 1. Check for an ArgoCD you have

Run this first, so you can skip the steps that are already done. It only reads, with your
Supervisor login from SUPERVISOR-LOGIN.md, and changes nothing: it checks whether the ArgoCD Service is
installed on the Supervisor, whether your vSphere Namespace already runs its own ArgoCD, and
whether ArgoCD's first `admin` password can still be read. You get one line for each thing found,
and **Expect** says which step to go to. Set `ARGOCD_NAMESPACE` to the vSphere Namespace that runs
ArgoCD, or will.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get argocdversion argocd-supported-versions -o name
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd -o jsonpath='{range .items[*]}{"ArgoCD instance: "}{.metadata.name}{"  "}{.status.phase}{"  https://"}{.status.externalIP}{"\n"}{end}'
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret argocd-initial-admin-secret --ignore-not-found -o name
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"

kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get argocdversion argocd-supported-versions -o name
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd -o jsonpath='{range .items[*]}{''ArgoCD instance: ''}{.metadata.name}{''  ''}{.status.phase}{''  https://''}{.status.externalIP}{''\n''}{end}'
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret argocd-initial-admin-secret --ignore-not-found -o name
```

**Expect:** three lines: `argocdversion…/argocd-supported-versions` (the service is installed),
`ArgoCD instance: <name>  Ready  https://<address>` (your namespace runs ArgoCD), and
`secret/argocd-initial-admin-secret`. With all three, go to
[step 4](#4-log-in-to-the-argocd-web-page).

**If not:**
- `the server doesn't have a resource type "argocdversion"`: the service is not installed. Do
  step 2 (a vCenter administrator).
- The first line only: the service is installed and your namespace has no instance. Go to
  [step 3](#3-create-the-argocd-instance).
- No `secret/…` line: someone changed the admin password and removed the first one. Ask them for
  the login.
- `Forbidden`: your SSO user has no **Namespaces Edit** role on the namespace.
  `Unauthorized`: run [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login).
- `Failed` instead of `Ready`: after a service upgrade, run step 10.3; otherwise `kubectl
  --kubeconfig <Supervisor kubeconfig> -n <namespace> describe argocd <name>` shows why.

## 2. Install the ArgoCD Service (vCenter administrator)

Needs the privileges **Manage Supervisor Services** and **Manage Supervisor Services on
Supervisors**.

1. Download the service manifest: [Broadcom support](https://support.broadcom.com/group/ecx/downloads)
   → **My Downloads** → search **vSphere Supervisor Services** → **ArgoCD Service** → **1.3.0**.
   Tick **I agree to the Terms and Conditions** if the page shows it. Take release 1.3.0 even
   when a newer one is listed. Broadcom offers two manifests, which differ only in where the
   Supervisor downloads ArgoCD from:
   - `supervisor-service-argocd-1.3.0-25873627.yml` (*Supervisor 9.1 with Software Depot
     configured*): from the VCF Software Depot (`depot.kube-system.svc`). For a VCF 9.1 with a
     depot.
   - `supervisor-service-argocd-legacy-1.3.0-25873627.yml` (*packages.broadcom.com will reach EOS
     at the end of 2027*): from `projects.packages.broadcom.com`. For a Supervisor without a depot.

Before you upload the file, check that it arrived whole. This prints its checksum (SHA-256) and
changes nothing. You compare the checksum with the **SHA2** value on the download page, then go on
with item 2 below. Set `MANIFEST` to the file you downloaded.

**Linux, macOS, WSL (bash or zsh):**

```sh
MANIFEST="$HOME/Downloads/supervisor-service-argocd-legacy-1.3.0-25873627.yml"

if [ ! -f "$MANIFEST" ]; then
  echo "FAILED: not found: $MANIFEST"
else
  sha256sum "$MANIFEST" 2>/dev/null || shasum -a 256 "$MANIFEST"
fi
```

**Windows (PowerShell):**

```powershell
$MANIFEST = "$HOME\Downloads\supervisor-service-argocd-legacy-1.3.0-25873627.yml"

if (-not (Test-Path $MANIFEST)) {
  "FAILED: not found: $MANIFEST"
} else {
  "$((Get-FileHash -Algorithm SHA256 $MANIFEST).Hash.ToLower())  $MANIFEST"
}
```

**Expect:** the value the download page shows as **SHA2**:

| file | SHA-256 |
|---|---|
| `supervisor-service-argocd-1.3.0-25873627.yml` | `0171c53e208fc39a731b9c6986f8280024fd92cd9155da9e5013c3ff5ae3f116` |
| `supervisor-service-argocd-legacy-1.3.0-25873627.yml` | `dd6575eae06f68178849f2281db98d05076263eb63ae35f08709de1c618e551f` |

**If not:** `FAILED: not found`: set `MANIFEST` to where the browser saved the file. A different
checksum: delete the file and download it again; do not use it.

2. In the vSphere Client (`https://<your vCenter>/ui`): menu (☰) → **Supervisor Management** →
   **Services**. If an **ArgoCD Service** card is there (click **Active Versions** to see its
   version): on 1.3.0, skip to 4; on an older version, use step 10 instead.
3. On the **Add New Service** card click **ADD**, then **UPLOAD**, and choose the manifest. The
   window shows **ArgoCD Service**, `argocd-service.vsphere.vmware.com`, `1.3.0-25873627`. Click
   **FINISH**. The pictures of this step show release 1.2.0.

   ![The New Service window after the upload: ArgoCD Service, argocd-service.vsphere.vmware.com, version 1.2.0-25642124, and FINISH](img/argocd/01-new-service-uploaded.png)

   The page shows *Service 'ArgoCD Service' is successfully registered* and an **ArgoCD
   Service** card.

   ![The Services tab with the green registered line and the ArgoCD Service card with its ACTIONS menu](img/argocd/02-registered.png)

4. On the **ArgoCD Service** card click **ACTIONS** → **Manage Service**. Leave **Install
   Version** at `1.3.0-25873627`, select your Supervisor, click **NEXT**. Wait for
   **Compatibility Check** and **Signature Verification** to **Pass**, click **NEXT**. Leave
   **YAML Service Config** empty, click **FINISH**.

   ![The Manage: ArgoCD Service window, Configure step: Install Version 1.2.0-25642124 and the Supervisor selected](img/argocd/03-install-configure.png)

   ![The Review step with the YAML Service Config box empty and FINISH](img/argocd/04-install-review.png)

5. **Supervisors** tab → your Supervisor's row → **View** in the **Services** column.

**Expect:** **ArgoCD Service**, **Configured**, `1.3.0-25873627`, after about a minute.

![The Supervisor's installed services with ArgoCD Service Configured, version 1.2.0-25642124](img/argocd/05-installed.png)

**If not:**
- No **ADD** button, or the upload is refused: your user lacks **Manage Supervisor Services**.
- An error naming the YAML: wrong file; do not edit the manifest.
- **Configuring** for more than 10 minutes: the Supervisor cannot download ArgoCD. With the
  `legacy` file, allow `projects.packages.broadcom.com`; with the other, check the VCF Software
  Depot, or uninstall (step 11) and install the `legacy` file.

## 3. Create the ArgoCD instance

Do this step if step 1 found no ArgoCD instance in your namespace. An instance is your own ArgoCD,
which the ArgoCD Service runs in your vSphere Namespace, in the ArgoCD version you choose. This
lists the ArgoCD versions the service offers and changes nothing. You get one line per version, and
you pick one of them in the next block.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get argocdversion argocd-supported-versions -o jsonpath='{range .spec.versions[*]}{.version}{"  "}{.description}{"\n"}{end}'
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"

kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get argocdversion argocd-supported-versions -o jsonpath='{range .spec.versions[*]}{.version}{''  ''}{.description}{''\n''}{end}'
```

**Expect:** lines such as `3.5.3+vmware.1-vks.1  Recommended version.`

**If not:** `the server doesn't have a resource type "argocdversion"`: step 2 is not finished. No
`3.5.` line: the service is older than 1.3.0; a 1.2 service works for steps 3 to 9. Step 10
upgrades a 1.2 service; an older one moves to 1.2.0 first, which upgrades only from 1.1.0.

Run this to get your own ArgoCD. It creates the instance `argocd-1` in the vSphere Namespace
`ARGOCD_NAMESPACE`, and the Supervisor starts ArgoCD there on one of your free load-balancer
addresses. You get ArgoCD's address, which step 1's block shows once ArgoCD is ready. Set
`ARGOCD_VERSION` to the first *Recommended* version from the list above.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
ARGOCD_VERSION="3.5.3+vmware.1-vks.1"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" apply -f - <<EOF
apiVersion: argocd-service.vsphere.vmware.com/v1alpha1
kind: ArgoCD
metadata:
  name: argocd-1
spec:
  version: "${ARGOCD_VERSION}"
EOF
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$ARGOCD_VERSION = "3.5.3+vmware.1-vks.1"

@"
apiVersion: argocd-service.vsphere.vmware.com/v1alpha1
kind: ArgoCD
metadata:
  name: argocd-1
spec:
  version: "${ARGOCD_VERSION}"
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE apply -f -
```

**Expect:** `argocd.argocd-service.vsphere.vmware.com/argocd-1 created`. Then run step 1's block
every half minute until it shows `Ready` and an address, which can take a few minutes.

**If not:**
- `Forbidden`: your SSO user has no **Namespaces Edit** role on the namespace.
- `failed calling webhook` with `connection refused`: the service is still starting after step 2.
  Wait a minute and run the block again.
- Not `Ready` after 10 minutes: `kubectl --kubeconfig <Supervisor kubeconfig> -n <namespace>
  describe argocd argocd-1` shows why. No address: the Supervisor has no free load-balancer
  address.

## 4. Log in to the ArgoCD web page

Run this once step 1 shows your instance `Ready`: in ArgoCD's web page you watch and start what
ArgoCD deploys. This only reads, and prints what you need to log in there:

- its address;
- the fingerprint of its certificate. Unless you gave ArgoCD one (step 12), ArgoCD made the certificate itself, so your browser cannot check it and warns. Comparing the
  fingerprint shows that you reached your ArgoCD;
- the first password of the user `admin`, to log in with.

Set `ARGOCD_INSTANCE` to the instance's name from step 1, or `argocd-1` if you created it in
step 3. Clear the terminal afterwards: the password stays on the screen.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
ARGOCD_INSTANCE="argocd-1"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='https://{.status.externalIP}{"\n"}'
CRT="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret argocd-server-tls -o go-template='{{with index .data "tls.crt"}}{{base64decode .}}{{end}}' 2>/dev/null)" || CRT=""
if [ -z "$CRT" ]; then
  CRT="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret argocd-secret -o go-template='{{with index .data "tls.crt"}}{{base64decode .}}{{end}}')" || CRT=""
fi
if [ -n "$CRT" ]; then
  printf '%s\n' "$CRT" | openssl x509 -noout -fingerprint -sha256
else
  echo "FAILED: no tls.crt in argocd-server-tls or argocd-secret"
fi
PASS="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret argocd-initial-admin-secret -o go-template='{{with index .data "password"}}{{base64decode .}}{{end}}')" || PASS=""
if [ -n "$PASS" ]; then
  printf '%s\n' "$PASS"
else
  echo "FAILED: no password in argocd-initial-admin-secret"
fi
unset PASS
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$ARGOCD_INSTANCE = "argocd-1"

$global:LASTEXITCODE = $null
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='https://{.status.externalIP}{''\n''}'
$global:LASTEXITCODE = $null
$CRT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret argocd-server-tls -o jsonpath='{.data.tls\.crt}' 2>$null
if ($LASTEXITCODE -ne 0 -or -not $CRT) {
  $global:LASTEXITCODE = $null
  $CRT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret argocd-secret -o jsonpath='{.data.tls\.crt}'
}
if ($LASTEXITCODE -eq 0 -and $CRT) {
  $X = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($CRT))
  $H = [BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash($X.RawData))
  "sha256 Fingerprint=$($H.Replace('-', ':'))"
} else {
  "FAILED: no tls.crt in argocd-server-tls or argocd-secret"
}
$global:LASTEXITCODE = $null
$PASS = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret argocd-initial-admin-secret -o go-template='{{with .data.password}}{{base64decode .}}{{end}}'
if ($LASTEXITCODE -eq 0 -and $PASS) {
  $PASS
} else {
  "FAILED: no password in argocd-initial-admin-secret"
}
Remove-Variable PASS
```

**Expect:** `https://<address>`, `sha256 Fingerprint=…` (`SHA256 Fingerprint=` on macOS), then the
password on a line of its own.

1. Open the address in your browser. It warns, for example *Your connection is not private*.
   After step 12, open `https://<ArgoCD host name>` instead: with your root CA trusted, it does
   not warn.
2. Open the certificate (Chrome: **Not secure** → **Certificate details**). Compare its
   **SHA-256** fingerprint of the **Certificate** (not the **Public Key**) with the printed one,
   ignoring colons and upper/lower case.
3. Only if they match: go on (Chrome: **Advanced** → **Proceed to …**) and log in as `admin` with
   the printed password.

**Expect:** the **Applications** page, *No applications available to you just yet*.

**If not:**
- Different fingerprints: something between you and ArgoCD replaces certificates (a company
  proxy), or the address is another server. Do not type the password. If `argocd-server-tls`
  exists, check it first: ArgoCD 3.5 serves an earlier certificate while that Secret has no label
  `app.kubernetes.io/part-of: argocd`, and while its `tls.crt` and `tls.key` do not belong together
  (a server that restarts then stops with `private key does not match public key`).
- `secrets "argocd-initial-admin-secret" not found`: someone changed the admin password and
  removed the first one. Ask them for it.
- `Unauthorized`: run [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login), then this
  block again.
- `Forbidden`: your SSO user has no **Namespaces Edit** role on the namespace.
- `FAILED: no tls.crt in argocd-server-tls or argocd-secret` with no error above it: ArgoCD has not
  made its certificate yet. Wait a minute and run the block again.
- `FAILED: no password in argocd-initial-admin-secret` with no error above it: the Secret holds no
  password. Ask whoever changed the admin password for it.

This guide needs no `argocd` program. Broadcom builds it two ways: `vcf argocd`, from the
[VCF CLI](VCF.md) plugin bundle, and `argocd-cli-…-vcf.gz` (amd64) on this service's download
page.

## 5. Let ArgoCD manage your vSphere Namespace

**Whoever can log in to this ArgoCD as `admin`, or has Namespaces Edit on `ARGOCD_NAMESPACE`
(it can read ArgoCD's admin password there), can then do everything Namespaces Edit allows in
`VSPHERE_NAMESPACE`**: create and delete VKS clusters and VMs, and read every VKS cluster's
kubeconfig. Give both only to people who may do that.

ArgoCD can create a VKS cluster only in a vSphere Namespace it may change. Run this once for the
vSphere Namespace that will hold the VKS cluster (set `VSPHERE_NAMESPACE` to it). It allows ArgoCD in
there:

- ArgoCD's account `argocd-k8s-sa` (a login for the ArgoCD program, not a person) gets the `edit`
  role there, the same rights as **Namespaces Edit**;
- the namespace becomes a *destination*, a place ArgoCD may deploy to, named after the namespace,
  for the project `vks-clusters` that step 6 creates. The ArgoCD Service keeps it as the
  ManagedEntity `ns-<namespace>`, its record of one destination.

Afterwards ArgoCD may create VKS clusters in that namespace, which step 6 does.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-k8s-sa-edit
  namespace: ${VSPHERE_NAMESPACE}
subjects:
  - kind: ServiceAccount
    name: argocd-k8s-sa
    namespace: ${ARGOCD_NAMESPACE}
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: edit
---
apiVersion: argocd-service.vsphere.vmware.com/v1alpha1
kind: ManagedEntity
metadata:
  name: ns-${VSPHERE_NAMESPACE}
  namespace: ${ARGOCD_NAMESPACE}
spec:
  argoCDProject: vks-clusters
  targetRef:
    apiGroup: ""
    kind: Namespace
    name: ${VSPHERE_NAMESPACE}
EOF
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"

@"
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-k8s-sa-edit
  namespace: ${VSPHERE_NAMESPACE}
subjects:
  - kind: ServiceAccount
    name: argocd-k8s-sa
    namespace: ${ARGOCD_NAMESPACE}
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: edit
---
apiVersion: argocd-service.vsphere.vmware.com/v1alpha1
kind: ManagedEntity
metadata:
  name: ns-${VSPHERE_NAMESPACE}
  namespace: ${ARGOCD_NAMESPACE}
spec:
  argoCDProject: vks-clusters
  targetRef:
    apiGroup: ""
    kind: Namespace
    name: ${VSPHERE_NAMESPACE}
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG apply -f -
```

</details>

**Expect:** `rolebinding…/argocd-k8s-sa-edit created` and `managedentity…/ns-<namespace>
created` (`unchanged` on a second run). `configured` or `unchanged` on your first run: someone
else made them; stop and ask them.

**If not:**
- `Unauthorized`: run [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login), then this
  block again.
- `Forbidden`: your SSO user has no **Namespaces Edit** role on the namespace.

Run this right after the block above, to see that ArgoCD accepted the namespace as a destination.
It only reads, and changes nothing. You get the destination `ns-<namespace>` and its state:

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get managedentity
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"

kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get managedentity
```

**Expect:** `ns-<namespace>` with `PHASE` `Ready`. In the ArgoCD page, **Settings** →
**Clusters** lists the namespace at `https://kubernetes.default.svc/?context=<namespace>`, status
**Unknown** until an Application uses it (picture in step 7).

**If not:** not `Ready` after a minute: `kubectl --kubeconfig <Supervisor kubeconfig> -n <ArgoCD
namespace> get managedentity ns-<namespace> -o yaml` shows, under `conditions`, the ones with
`status: "False"` and why.
`MissingRoleBinding`: the RoleBinding was not created.

## 6. Create a VKS cluster with ArgoCD

In ArgoCD, an *Application* is a folder in Git that ArgoCD applies to a destination; to *sync* it
is to apply it now. A *project* sets limits for a group of Applications. Run this once, before the
cluster's Application below. It creates the project `vks-clusters` in ArgoCD and nothing else.
You get a project in which the cluster's Application can only read this repository, deploy only
to `VSPHERE_NAMESPACE`, and create only VKS clusters.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" apply -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: vks-clusters
spec:
  description: VKS clusters from vks-guides into ${VSPHERE_NAMESPACE}
  sourceRepos:
    - https://github.com/AndriyKalashnykov/vks-guides.git
  destinations:
    - name: ${VSPHERE_NAMESPACE}
      namespace: ${VSPHERE_NAMESPACE}
  namespaceResourceWhitelist:
    - group: cluster.x-k8s.io
      kind: Cluster
EOF
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"

@"
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: vks-clusters
spec:
  description: VKS clusters from vks-guides into ${VSPHERE_NAMESPACE}
  sourceRepos:
    - https://github.com/AndriyKalashnykov/vks-guides.git
  destinations:
    - name: ${VSPHERE_NAMESPACE}
      namespace: ${VSPHERE_NAMESPACE}
  namespaceResourceWhitelist:
    - group: cluster.x-k8s.io
      kind: Cluster
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE apply -f -
```

</details>

**Expect:** `appproject.argoproj.io/vks-clusters created`.

**If not:**
- `Unauthorized`: run [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login), then this
  block again.
- `Forbidden`: your SSO user has no **Namespaces Edit** role on `ARGOCD_NAMESPACE`.

The cluster's Application needs four values. This lists the choices for a new VKS cluster in
`VSPHERE_NAMESPACE`, and changes nothing. You get four lists, and you copy one value from each list into
the Application block below:

- Kubernetes versions, written as the cluster needs them (without the `-vkr.N` ending);
- cluster classes: VMware's templates for a cluster;
- VM classes: the size of each node, in CPUs and memory;
- storage classes: where the cluster's disks go.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
VSPHERE_NAMESPACE="my-namespace"

echo "Kubernetes versions:"
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get kr -o json \
  | jq -r '.items[] | select([.status.conditions[]? | select(.type == "Ready" or .type == "Compatible") | .status] | length == 2 and all(. == "True")) | .spec.version | sub("-vkr[.][0-9]+$"; "")'
echo "Cluster classes:"
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n vmware-system-vks-public get clusterclass -o jsonpath='{range .items[*]}{.metadata.name}{"\n"}{end}'
echo "VM classes:"
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get virtualmachineclass --no-headers
echo "Storage classes:"
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get storagepolicyquota \
  -o jsonpath='{range .items[*].status.total[*]}{.storageClassName}{"\n"}{end}' | sort -u
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$VSPHERE_NAMESPACE = "my-namespace"

$global:LASTEXITCODE = $null
"Kubernetes versions:"
$J = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get kr -o json
if ($LASTEXITCODE -eq 0) {
  ($J | Out-String | ConvertFrom-Json).items | Where-Object {
    @($_.status.conditions | Where-Object { ($_.type -eq 'Ready' -or $_.type -eq 'Compatible') -and $_.status -eq 'True' }).Count -eq 2
  } | ForEach-Object { $_.spec.version -replace '-vkr\.[0-9]+$', '' }
}
"Cluster classes:"
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n vmware-system-vks-public get clusterclass -o jsonpath='{range .items[*]}{.metadata.name}{''\n''}{end}'
"VM classes:"
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE get virtualmachineclass --no-headers
"Storage classes:"
$J = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE get storagepolicyquota -o json
if ($LASTEXITCODE -eq 0) {
  ($J | Out-String | ConvertFrom-Json).items | ForEach-Object { $_.status.total } |
    ForEach-Object { $_.storageClassName } | Sort-Object -Unique
}
```

</details>

**Expect:** under each heading at least one line, for example `v1.37.1+vmware.4`,
`builtin-generic-v3.8.0`, `best-effort-medium  2  8Gi …`, `wcp-vmfs`.

**If not:** an empty list or `Forbidden`: run [Check the namespace](NAMESPACE.md#8-check-the-namespace).

Choose a name for the new VKS cluster that no cluster in `VSPHERE_NAMESPACE` has: lower-case letters,
digits and `-`, starting with a letter. ArgoCD would take over an existing cluster of that name,
and deleting the Application would delete it. This checks that neither a VKS cluster nor an
Application has the name now, and changes nothing. You get two `NotFound` lines when the name is
free. Set `VKS_CLUSTER` to the name:

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get clusters.cluster.x-k8s.io "$VKS_CLUSTER"
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get applications.argoproj.io "$VKS_CLUSTER"
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"

kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE get clusters.cluster.x-k8s.io $VKS_CLUSTER
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get applications.argoproj.io $VKS_CLUSTER
```

**Expect:** two `Error from server (NotFound): …` lines.

**If not:** a cluster or Application is listed: choose another `VKS_CLUSTER`.

Run this once the name is free. It creates the Application for your VKS cluster in ArgoCD: it points
ArgoCD at the folder `argocd/guest-cluster` of this repository, with your cluster's name and the
four values from the lists above. No VKS cluster is created yet: ArgoCD shows what it would create,
and creates the cluster only when you click **SYNC** below. Set `VKS_CLUSTER` to the name, and
`K8S_VERSION`, `CLUSTER_CLASS`, `VM_CLASS` and `STORAGE_CLASS` to a value from each list (for a VM
class, its first column; [CLUSTER.md step 2](CLUSTER.md#2-choose-a-name-and-the-values) says which).
The cluster has one control-plane node and two workers of that class; with `best-effort-medium` it
takes about 84 GB of the namespace's storage.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
K8S_VERSION="v1.37.1+vmware.4"
CLUSTER_CLASS="builtin-generic-v3.8.0"
VM_CLASS="best-effort-medium"
STORAGE_CLASS="wcp-vmfs"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" apply -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ${VKS_CLUSTER}
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: vks-clusters
  source:
    repoURL: https://github.com/AndriyKalashnykov/vks-guides.git
    targetRevision: "b0802ca479f40c5d11e13c7534fae8b92d1891a7"
    path: argocd/guest-cluster
    helm:
      valuesObject:
        name: "${VKS_CLUSTER}"
        kubernetesVersion: "${K8S_VERSION}"
        clusterClass: "${CLUSTER_CLASS}"
        vmClass: "${VM_CLASS}"
        storageClass: "${STORAGE_CLASS}"
  destination:
    name: ${VSPHERE_NAMESPACE}
    namespace: ${VSPHERE_NAMESPACE}
EOF
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$K8S_VERSION = "v1.37.1+vmware.4"
$CLUSTER_CLASS = "builtin-generic-v3.8.0"
$VM_CLASS = "best-effort-medium"
$STORAGE_CLASS = "wcp-vmfs"

@"
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ${VKS_CLUSTER}
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: vks-clusters
  source:
    repoURL: https://github.com/AndriyKalashnykov/vks-guides.git
    targetRevision: "b0802ca479f40c5d11e13c7534fae8b92d1891a7"
    path: argocd/guest-cluster
    helm:
      valuesObject:
        name: "${VKS_CLUSTER}"
        kubernetesVersion: "${K8S_VERSION}"
        clusterClass: "${CLUSTER_CLASS}"
        vmClass: "${VM_CLASS}"
        storageClass: "${STORAGE_CLASS}"
  destination:
    name: ${VSPHERE_NAMESPACE}
    namespace: ${VSPHERE_NAMESPACE}
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE apply -f -
```

</details>

**Expect:** `application.argoproj.io/<cluster> created`, after a `Warning:` about the finalizer
name (harmless: it is Argo CD's documented name). In the ArgoCD page, a tile named after the
cluster: **Missing** and **OutOfSync**.

![The Applications page: a cluster already synced, Healthy and Synced, and a new one, Missing and OutOfSync](img/argocd/06-applications.png)

**If not:**
- `application destination … is not permitted in project`: create the project above.
- The tile shows `ComparisonError` with `repository not accessible` or a timeout: the Supervisor
  cannot reach `github.com`. Behind a proxy, add it to the instance:
  `kubectl --kubeconfig <Supervisor kubeconfig> -n <ArgoCD namespace> patch argocd argocd-1
  --type merge -p '{"spec":{"repo":{"proxy":{"httpsProxy":"http://<proxy>:<port>"}}}}'`
  (PowerShell: write each `"` inside the quotes as `\"`).
- `set kubernetesVersion` or another `set …`: that value is empty.

Now look at it, then sync:

1. Click the tile, then **DIFF**. The right half shows, in green, the `Cluster` with your
   values. The left half must be empty. If it is not, a cluster of that name exists: do not
   sync; delete the Application in the ArgoCD page with **Non-cascading** and choose another
   name.

   ![The DIFF tab: the left half empty, the right half in green with the Cluster: serviceDomain cluster.local, builtin-generic-v3.8.0, best-effort-medium, wcp-vmfs and v1.37.1+vmware.4](img/argocd/07-diff.jpg)

2. Close it, click **SYNC**, then **SYNCHRONIZE**.

   ![The SYNC panel: SYNCHRONIZE at the top, the pinned revision, and the Cluster ticked under SYNCHRONIZE RESOURCES](img/argocd/08-sync.png)

Run this after the sync, to follow the build of the VKS cluster. It only reads: it shows whether
ArgoCD has finished (`Synced  Healthy`) and whether the VKS cluster is ready (`AVAILABLE` `True`).
VKS builds the cluster in 5 to 10 minutes: run it again every few minutes.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get applications.argoproj.io "$VKS_CLUSTER" -o jsonpath='{.status.sync.status}  {.status.health.status}{"\n"}'
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get clusters.cluster.x-k8s.io "$VKS_CLUSTER"
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"

kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get applications.argoproj.io $VKS_CLUSTER -o jsonpath='{.status.sync.status}  {.status.health.status}{''\n''}'
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE get clusters.cluster.x-k8s.io $VKS_CLUSTER
```

**Expect:** `Synced  Healthy`, and the cluster with `AVAILABLE` `True`.

**If not:**
- `OutOfSync` right after a sync: `K8S_VERSION` has a `-vkr.N` ending. Run the Application block
  again without it.
- `Progressing` after 30 minutes: `kubectl --kubeconfig <Supervisor kubeconfig> -n <namespace>
  describe clusters.cluster.x-k8s.io <cluster>` shows what it waits for (a VM class too small, a
  namespace without room).

ArgoCD changes this cluster only when you click **SYNC**; it does not recreate a cluster deleted
elsewhere. To use the cluster, run [Get the VKS cluster's kubeconfig](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig).

## 7. Add the VKS cluster to ArgoCD

So far ArgoCD can only create VKS clusters. To deploy apps into a VKS cluster, it needs that
cluster's login. Run this once per VKS cluster, when step 6 shows it `AVAILABLE`. This:

- lets ArgoCD's account `argocd-k8s-sa` read VKS clusters and their logins (the
  role `argocd-manage-vks`, which the ArgoCD Service installs on the Supervisor);
- asks the ArgoCD Service to add the cluster as a destination: one for every app, step 8's,
  [MONITORING.md](MONITORING.md#9-install-with-argocd-instead-of-steps-4-and-5)'s and [CICD.md](CICD.md#5-let-argocd-deploy-it)'s alike. Each app's project says what it
  may deploy there.

Nothing is installed on the cluster. Set `VKS_CLUSTER` to the cluster's name. Afterwards ArgoCD
may deploy apps to the cluster, as step 8 does.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
ROLE="argocd-manage-vks"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-k8s-sa-vks
  namespace: ${VSPHERE_NAMESPACE}
subjects:
  - kind: ServiceAccount
    name: argocd-k8s-sa
    namespace: ${ARGOCD_NAMESPACE}
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: ${ROLE}
---
apiVersion: argocd-service.vsphere.vmware.com/v1alpha1
kind: ManagedEntity
metadata:
  name: vks-${VSPHERE_NAMESPACE}-${VKS_CLUSTER}
  namespace: ${ARGOCD_NAMESPACE}
spec:
  targetRef:
    apiGroup: cluster.x-k8s.io
    kind: Cluster
    name: ${VKS_CLUSTER}
    namespace: ${VSPHERE_NAMESPACE}
EOF
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$ROLE = "argocd-manage-vks"

@"
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-k8s-sa-vks
  namespace: ${VSPHERE_NAMESPACE}
subjects:
  - kind: ServiceAccount
    name: argocd-k8s-sa
    namespace: ${ARGOCD_NAMESPACE}
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: ${ROLE}
---
apiVersion: argocd-service.vsphere.vmware.com/v1alpha1
kind: ManagedEntity
metadata:
  name: vks-${VSPHERE_NAMESPACE}-${VKS_CLUSTER}
  namespace: ${ARGOCD_NAMESPACE}
spec:
  targetRef:
    apiGroup: cluster.x-k8s.io
    kind: Cluster
    name: ${VKS_CLUSTER}
    namespace: ${VSPHERE_NAMESPACE}
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG apply -f -
```

</details>

**Expect:** `rolebinding…/argocd-k8s-sa-vks created` and `managedentity…/vks-<namespace>-<cluster>
created`.

**If not:**
- `clusterroles.rbac.authorization.k8s.io "argocd-manage-vks" not found`: your ArgoCD Service did
  not install that role. Set `ROLE="edit"` and run the block again: ArgoCD then gets everything
  Namespaces Edit allows in `VSPHERE_NAMESPACE`, as step 5 describes.
- `Forbidden` on the RoleBinding: your role may not grant `ROLE`. Ask a vCenter administrator to
  run the block.
- `spec.targetRef is already in use by another ManagedEntity`: the cluster is already added, by
  the policy below; nothing to do.
- You ran this block before, with an `argoCDProject:` line in it: that line let every app of that
  project deploy anywhere on the cluster, and running the block again leaves it in place. Delete
  the destination (`kubectl --kubeconfig <Supervisor kubeconfig> -n <ArgoCD namespace> delete
  managedentity vks-<namespace>-<cluster>`) and run the block again.

Run this after the block above, and again now and then. It only reads: it checks that the cluster
was added, and shows when ArgoCD's login to it ends; after that date ArgoCD cannot deploy to it.
That login is the VKS cluster's administrator certificate, which ArgoCD keeps in a Secret (a
Kubernetes object that holds a login or password) in `ARGOCD_NAMESPACE`.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get managedentity
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
else
  CFG="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret "cls-vks-${VSPHERE_NAMESPACE}-${VKS_CLUSTER}" \
    -o go-template='{{with index .data "config"}}{{base64decode .}}{{end}}')" || CFG=""
  CERT=""
  if [ -n "$CFG" ]; then
    CERT="$(printf '%s\n' "$CFG" | jq -r '.tlsClientConfig.certData // empty | @base64d')"
  fi
  if [ -z "$CERT" ]; then
    echo "FAILED: no certificate stored for ${VKS_CLUSTER}-${VSPHERE_NAMESPACE}"
  else
    printf '%s\n' "$CERT" | openssl x509 -noout -subject -enddate
  fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"

$global:LASTEXITCODE = $null
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get managedentity
$C = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret "cls-vks-${VSPHERE_NAMESPACE}-${VKS_CLUSTER}" `
  -o go-template='{{with .data.config}}{{base64decode .}}{{end}}'
$D = if ($LASTEXITCODE -eq 0 -and $C) { ($C | Out-String | ConvertFrom-Json).tlsClientConfig.certData }
if (-not $D) {
  "FAILED: no certificate stored for ${VKS_CLUSTER}-${VSPHERE_NAMESPACE}"
} else {
  $X = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($D))
  "subject=$($X.Subject)"
  "notAfter=$($X.NotAfter.ToUniversalTime().ToString('u'))"
}
```

</details>

**Expect:** `vks-<namespace>-<cluster>` `Ready` (and `ns-<namespace>` if you did step 5); then
`subject=…` and `notAfter=…`, a date after today, at most a year away. In the ArgoCD page, **Settings**
→ **Clusters** lists `<cluster>-<namespace>` at `https://<address>:6443`.

![Settings, Clusters: the VKS cluster at https://192.168.101.134:6443 with status Unknown, and the namespace with status Successful](img/argocd/09-clusters.png)

**If not:**
- Not `Ready`: `kubectl --kubeconfig <Supervisor kubeconfig> -n <ArgoCD namespace> get
  managedentity vks-<namespace>-<cluster> -o yaml` shows, under `conditions`, the ones with
  `status: "False"` and why.
  `MissingRoleBinding`: the RoleBinding above is missing.
- `secrets "cls-vks-…" not found`: `kubectl --kubeconfig <Supervisor kubeconfig> -n <ArgoCD
  namespace> get secret -l argocd.argoproj.io/secret-type=cluster` lists the stored destinations.
- `FAILED: no certificate stored for …` with no error above it: the Secret holds no certificate
  for the cluster. Delete the destination (`kubectl --kubeconfig <Supervisor kubeconfig> -n <ArgoCD
  namespace> delete managedentity vks-<namespace>-<cluster>`) and run the block above again.
- `MISSING: jq (PREREQS.md)`: install jq ([PREREQS.md](PREREQS.md)) and run the block again.

**Who can use ArgoCD's login:** anyone who may read Secrets in `ARGOCD_NAMESPACE`, or log in to
this ArgoCD as `admin`, can use the cluster as its administrator until that certificate ends.

ArgoCD's certificate is a copy of the one in the VKS cluster's kubeconfig, made when the cluster
was added. When its end date (`notAfter`) is near, run this. It only reads, and prints the end
date of the kubeconfig's certificate as the Supervisor holds it now; a later date means that
adding the cluster again gives ArgoCD a newer certificate:

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"

if K="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get secret "${VKS_CLUSTER}-kubeconfig" -o go-template='{{with index .data "value"}}{{base64decode .}}{{end}}')" \
  && [ -n "$K" ] && C="$(printf '%s\n' "$K" | sed -n 's/^ *client-certificate-data: //p')" && [ -n "$C" ]; then
  printf '%s' "$C" | openssl base64 -d -A | openssl x509 -noout -enddate
else
  echo "FAILED: cannot read ${VKS_CLUSTER}-kubeconfig (see the error above)"
fi
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"

$C = $null
$global:LASTEXITCODE = $null
$K = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE get secret "${VKS_CLUSTER}-kubeconfig" -o jsonpath='{.data.value}'
if ($LASTEXITCODE -eq 0 -and $K) {
  $Y = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("$K"))
  $C = (($Y -split "`n") | Where-Object { $_ -match '^\s*client-certificate-data: ' }) -replace '^\s*client-certificate-data: ', ''
}
if ("$C".Trim()) {
  $X = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2 (,[Convert]::FromBase64String("$C".Trim()))
  "notAfter=$($X.NotAfter.ToUniversalTime().ToString('u'))"
} else {
  "FAILED: cannot read ${VKS_CLUSTER}-kubeconfig (see the error above)"
}
```

**Expect:** `notAfter=…`. A later date than ArgoCD's: delete the destination and register again
(the apps on the cluster keep running, and their Applications show `Unknown` until the
destination is back):
`kubectl --kubeconfig <Supervisor kubeconfig> -n <ArgoCD namespace> delete managedentity
vks-<namespace>-<cluster>`, then the registration block above. The same date: ask a vCenter
administrator.

**If not:**
- `secrets "<cluster>-kubeconfig" not found`: check `VKS_CLUSTER` and `VSPHERE_NAMESPACE`.
- `Unauthorized`: run [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login), then this
  block again.
- `FAILED: cannot read <cluster>-kubeconfig` with no error above: the Secret holds no
  `client-certificate-data`; ask a vCenter administrator.

### Add every VKS cluster of a namespace (optional)

Use this instead of step 7's first block when ArgoCD should deploy to every VKS cluster of a
vSphere Namespace. Instead of one ManagedEntity (the ArgoCD Service's record of one destination)
per cluster, it creates a policy that asks the ArgoCD Service to add every VKS cluster in
`VSPHERE_NAMESPACE`, also the ones created later once they are ready, the same way as step 7's first
block. You get the same destination `<cluster>-<namespace>` and the same Secret, so step 8 and the
checks above work unchanged. A cluster already added with step 7's first block stays as it is.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"
ROLE="argocd-manage-vks"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" apply -f - <<EOF
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-k8s-sa-vks
  namespace: ${VSPHERE_NAMESPACE}
subjects:
  - kind: ServiceAccount
    name: argocd-k8s-sa
    namespace: ${ARGOCD_NAMESPACE}
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: ${ROLE}
---
apiVersion: argocd-service.vsphere.vmware.com/v1alpha1
kind: EntityManagementPolicy
metadata:
  name: vks-clusters-${VSPHERE_NAMESPACE}
  namespace: ${ARGOCD_NAMESPACE}
spec:
  rules:
    - apiGroup: cluster.x-k8s.io
      kind: Cluster
      namespaces:
        nameSelector:
          - ${VSPHERE_NAMESPACE}
EOF
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"
$ROLE = "argocd-manage-vks"

@"
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: argocd-k8s-sa-vks
  namespace: ${VSPHERE_NAMESPACE}
subjects:
  - kind: ServiceAccount
    name: argocd-k8s-sa
    namespace: ${ARGOCD_NAMESPACE}
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: ${ROLE}
---
apiVersion: argocd-service.vsphere.vmware.com/v1alpha1
kind: EntityManagementPolicy
metadata:
  name: vks-clusters-${VSPHERE_NAMESPACE}
  namespace: ${ARGOCD_NAMESPACE}
spec:
  rules:
    - apiGroup: cluster.x-k8s.io
      kind: Cluster
      namespaces:
        nameSelector:
          - ${VSPHERE_NAMESPACE}
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG apply -f -
```

</details>

**Expect:** `rolebinding…/argocd-k8s-sa-vks created` (or `unchanged`) and
`entitymanagementpolicy…/vks-clusters-<namespace> created`.

**If not:**
- `clusterroles…"argocd-manage-vks" not found`: your ArgoCD Service did not install that role. Set
  `ROLE="edit"` and run the block again: ArgoCD then gets everything Namespaces Edit allows in
  `VSPHERE_NAMESPACE`, as step 5 describes.
- `Forbidden`: as for the block above.

Run this after the policy block, to see that the policy added your clusters. It only reads, and
changes nothing. You get what the policy decided for each cluster, then the destinations it made:

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get entitymanagementpolicy "vks-clusters-${VSPHERE_NAMESPACE}" \
  -o jsonpath='{range .status.decisions[*]}{.name}{"  "}{.outcome}{"  "}{.reason}{"\n"}{end}'
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get managedentity
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"

kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get entitymanagementpolicy "vks-clusters-${VSPHERE_NAMESPACE}" `
  -o jsonpath='{range .status.decisions[*]}{.name}{''  ''}{.outcome}{''  ''}{.reason}{''\n''}{end}'
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get managedentity
```

**Expect:** a line per cluster within a minute: `<cluster>  EligibleAndManaged  The entity is
managed by the policy`, and the ManagedEntity `vkscluster---<namespace>---<cluster>`, `Ready`. A
cluster added with the block above shows `EligibleButNotManaged`.

**If not:** no line: the policy has not run yet; run the block again in a minute.

Deleting the policy keeps the clusters it added; step 9 removes them one by one. A cluster whose
ManagedEntity you delete, the policy's or the block above's, is added again only when the cluster
or the policy changes; to add it at once, delete the policy and run the policy block again.

## 8. Deploy the test app

Run this once step 7 shows the VKS cluster `Ready`, to prove that ArgoCD can run apps there. It
has ArgoCD deploy a small test web server (nginx) into your VKS cluster from the folder
[`argocd/test-web-apps`](../argocd/test-web-apps). It creates in ArgoCD:

- the project `test-web-apps`, which limits ArgoCD to this one app on this cluster;
- the Application `test-web-apps`, which ArgoCD deploys at once.

On the cluster you get the namespace `test-web-apps` (inside the VKS cluster, not a vSphere
Namespace), five copies (pods) of the web server, and a Service: an address you can open from
your machine. If someone changes or deletes them on the cluster, ArgoCD puts them back. Set
`VKS_CLUSTER` to the cluster from step 6.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" apply -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: test-web-apps
spec:
  description: test-web-apps from vks-guides into ${VKS_CLUSTER}
  sourceRepos:
    - https://github.com/AndriyKalashnykov/vks-guides.git
  destinations:
    - name: ${VKS_CLUSTER}-${VSPHERE_NAMESPACE}
      namespace: test-web-apps
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace
      name: test-web-apps
  namespaceResourceWhitelist:
    - group: apps
      kind: Deployment
    - group: ""
      kind: Service
---
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: test-web-apps
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: test-web-apps
  source:
    repoURL: https://github.com/AndriyKalashnykov/vks-guides.git
    targetRevision: "173fba41691ffd7c0379443a6ca2fb014a3205d8"
    path: argocd/test-web-apps
  destination:
    name: ${VKS_CLUSTER}-${VSPHERE_NAMESPACE}
    namespace: test-web-apps
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"

@"
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: test-web-apps
spec:
  description: test-web-apps from vks-guides into ${VKS_CLUSTER}
  sourceRepos:
    - https://github.com/AndriyKalashnykov/vks-guides.git
  destinations:
    - name: ${VKS_CLUSTER}-${VSPHERE_NAMESPACE}
      namespace: test-web-apps
  clusterResourceWhitelist:
    - group: ""
      kind: Namespace
      name: test-web-apps
  namespaceResourceWhitelist:
    - group: apps
      kind: Deployment
    - group: ""
      kind: Service
---
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: test-web-apps
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: test-web-apps
  source:
    repoURL: https://github.com/AndriyKalashnykov/vks-guides.git
    targetRevision: "173fba41691ffd7c0379443a6ca2fb014a3205d8"
    path: argocd/test-web-apps
  destination:
    name: ${VKS_CLUSTER}-${VSPHERE_NAMESPACE}
    namespace: test-web-apps
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE apply -f -
```

</details>

**Expect:** `appproject.argoproj.io/test-web-apps created` and
`application.argoproj.io/test-web-apps created`, after the same finalizer `Warning:` as in step 6.

**If not:** `strict decoding error: unknown field "spec.clusterResourceWhitelist[0].name"`: your
ArgoCD is older than 3.3. Delete the line `name: test-web-apps` under `kind: Namespace` and run it
again (the Application then shows `unchanged`); the project may then create a namespace with any
name.

Run this after the block above, to see the app run. It only reads, and shows ArgoCD's status for
the app, how many of the five pods are ready, and whether its address answers. It needs the VKS
cluster's kubeconfig file `~/.kube/<cluster>.kubeconfig` from
[Get the VKS cluster's kubeconfig](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig). Run it again until
it shows `5/5`: a minute or two.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get applications.argoproj.io test-web-apps -o jsonpath='{.status.sync.status}  {.status.health.status}{"\n"}'
kubectl --kubeconfig "$VKS_KUBECONFIG" -n test-web-apps get deployment test-web-apps
IP="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n test-web-apps get service test-web-apps -o jsonpath='{.status.loadBalancer.ingress[0].ip}{.status.loadBalancer.ingress[0].hostname}')"
if [ -z "$IP" ]; then
  echo "No address yet: run this block again in a minute"
else
  curl -s -o /dev/null --connect-timeout 20 --max-time 30 -w "http://${IP}/ answers %{http_code}\n" "http://${IP}/"
fi
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get applications.argoproj.io test-web-apps -o jsonpath='{.status.sync.status}  {.status.health.status}{''\n''}'
kubectl --kubeconfig $VKS_KUBECONFIG -n test-web-apps get deployment test-web-apps
$IP = kubectl --kubeconfig $VKS_KUBECONFIG -n test-web-apps get service test-web-apps -o jsonpath='{.status.loadBalancer.ingress[0].ip}{.status.loadBalancer.ingress[0].hostname}'
if (-not $IP) {
  "No address yet: run this block again in a minute"
} else {
  curl.exe -s -o NUL --connect-timeout 20 --max-time 30 -w "http://${IP}/ answers %{http_code}\n" "http://${IP}/"
}
```

**Expect:** `Synced  Healthy`, then `test-web-apps   5/5   5   5`, then
`http://<address>/ answers 200`. In the ArgoCD page, `test-web-apps` is **Healthy** and
**Synced**, with its namespace, Service and Deployment.

![The test-web-apps Application: Healthy, Synced, auto sync enabled, and its ns, svc and deploy](img/argocd/10-test-web-apps.png)

**If not:**
- The tile in the ArgoCD page shows `application destination … is not permitted in project`:
  step 7 is not done, or its destination has another name (**Settings** → **Clusters** shows it).
- `OutOfSync`, and the tile shows `ComparisonError`: see the proxy line in step 6.
- `0/5` with `ErrImagePull` or `ImagePullBackOff` (`kubectl --kubeconfig <cluster.kubeconfig> -n
  test-web-apps get pods`): the cluster cannot pull from `docker.io`. Copy the image into a
  registry it can reach, change `image:` in your own copy of the folder, and point `repoURL` and
  `sourceRepos` in step 8's block at that copy.
- `No address yet` for more than 5 minutes: the Supervisor has no free load-balancer address.
- `answers 000`: this machine cannot reach the address.

## 9. Clean up (optional)

If you installed monitoring with ArgoCD, run [MONITORING.md](MONITORING.md#10-uninstall-with-argocd-optional) step 10 first. Do
these in order: an Application can be deleted only while ArgoCD still reaches its
destination, and deleting an Application deletes what it created.

Run this first, while ArgoCD still reaches the VKS cluster. It deletes the Application
`test-web-apps`, which makes ArgoCD delete the test app and its namespace on the VKS cluster, then
the project `test-web-apps` in ArgoCD. Afterwards the test app is gone; the VKS cluster itself
stays:

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete applications.argoproj.io test-web-apps --timeout=5m \
  && kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete appproject test-web-apps
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"

$global:LASTEXITCODE = $null
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete applications.argoproj.io test-web-apps --timeout=5m
if ($LASTEXITCODE -eq 0) { kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete appproject test-web-apps }
```

**Expect:** `application.argoproj.io "test-web-apps" deleted`, then
`appproject.argoproj.io "test-web-apps" deleted`. Newer kubectl adds `from <namespace>
namespace` to each `deleted` line.

**If not:** `timed out waiting`: ArgoCD cannot reach the VKS cluster (step 7's certificate ended,
or the cluster is gone). In the ArgoCD page, delete the Application with **Non-cascading**.

Run this next, only when you no longer need the VKS cluster or any app on it. It removes the VKS
cluster from ArgoCD's destinations and takes back ArgoCD's access to it. Then it deletes the
cluster's Application, which makes ArgoCD delete the VKS cluster itself; that takes a few minutes:

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete managedentity "vks-${VSPHERE_NAMESPACE}-${VKS_CLUSTER}" "vkscluster---${VSPHERE_NAMESPACE}---${VKS_CLUSTER}" --ignore-not-found
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" delete rolebinding argocd-k8s-sa-vks --ignore-not-found
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete applications.argoproj.io "$VKS_CLUSTER" --wait=false
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"

kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete managedentity "vks-${VSPHERE_NAMESPACE}-${VKS_CLUSTER}" "vkscluster---${VSPHERE_NAMESPACE}---${VKS_CLUSTER}" --ignore-not-found
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE delete rolebinding argocd-k8s-sa-vks --ignore-not-found
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete applications.argoproj.io $VKS_CLUSTER --wait=false
```

**Expect:** three `… deleted` lines. Then run the name check of step 6 every few minutes until it
prints two `NotFound` lines.

**If not:**
- `Error from server (NotFound)` for the Application: it is already gone, or `VKS_CLUSTER` is not
  its name.
- `Unauthorized`: run [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login), then this
  block again. `Forbidden`: your SSO user has no **Namespaces Edit** role on the namespace.

Run this once the cluster is gone, to take back ArgoCD's rights in your vSphere Namespace. It
deletes the project `vks-clusters`, the namespace destination, ArgoCD's `edit` role in
`VSPHERE_NAMESPACE` and step 7's policy. Run it only if steps 5 and 6 printed `created` for them (and
step 7 for the policy). It deletes nothing while an Application of the project is left.
Afterwards ArgoCD may no longer create VKS clusters in `VSPHERE_NAMESPACE`.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"

if ! A="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get applications.argoproj.io -o jsonpath="{range .items[?(@.spec.project=='vks-clusters')]}{.metadata.name}{' '}{end}")"; then
  echo "Nothing deleted: cannot list the Applications (see the error above)"
elif [ -n "$A" ]; then
  echo "Nothing deleted: these Applications still use vks-clusters: $A"
else
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete appproject vks-clusters --ignore-not-found
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete managedentity "ns-${VSPHERE_NAMESPACE}" --ignore-not-found
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete entitymanagementpolicy "vks-clusters-${VSPHERE_NAMESPACE}" --ignore-not-found
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" delete rolebinding argocd-k8s-sa-edit --ignore-not-found
fi
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"

$global:LASTEXITCODE = $null
$A = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get applications.argoproj.io -o jsonpath='{range .items[?(@.spec.project==''vks-clusters'')]}{.metadata.name}{'' ''}{end}'
if ($LASTEXITCODE -ne 0) { "Nothing deleted: cannot list the Applications (see the error above)" } elseif ("$A".Trim()) { "Nothing deleted: these Applications still use vks-clusters: $A" } else {
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete appproject vks-clusters --ignore-not-found
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete managedentity "ns-${VSPHERE_NAMESPACE}" --ignore-not-found
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete entitymanagementpolicy "vks-clusters-${VSPHERE_NAMESPACE}" --ignore-not-found
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE delete rolebinding argocd-k8s-sa-edit --ignore-not-found
}
```

**Expect:** three `… deleted` lines, four with the policy.

**If not:** `Nothing deleted: these Applications …`: a cluster Application is still being
deleted; run step 6's name check until it prints two `NotFound` lines, then this block again.

Run this last, when nobody uses this ArgoCD any more. It deletes the instance `argocd-1`, then what
it leaves behind: two Secrets, one of them the first `admin` password, and its project `default`.
Run it only if step 3 printed `created`. Afterwards ArgoCD's web page and address are gone.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete argocd argocd-1 --ignore-not-found --timeout=5m \
  && kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete secret argocd-initial-admin-secret argocd-redis --ignore-not-found \
  && kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete appproject default --ignore-not-found
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"

$global:LASTEXITCODE = $null
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete argocd argocd-1 --ignore-not-found --timeout=5m
if ($LASTEXITCODE -eq 0) {
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete secret argocd-initial-admin-secret argocd-redis --ignore-not-found
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete appproject default --ignore-not-found
}
```

**Expect:** up to four `… deleted` lines.

**If not:** an error on the instance deletes nothing else.
- `Unauthorized`: run [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login), then this
  block again. `Forbidden`: your SSO user has no **Namespaces Edit** role on the namespace.
- `timed out waiting`: the instance is still being removed; run the block again in a few minutes.
- `the server doesn't have a resource type "argocd"`: the ArgoCD Service is removed, and the
  instance with it; run the last two `kubectl` commands alone (in sh without the `&&`).

## 10. Upgrade to ArgoCD Service 1.3.0

Do this when the service runs 1.2.0 and you want ArgoCD 3.5: step 3's version list then has no
`3.5.` line. The upgrade has three parts, in this order: a vCenter administrator checks every
ArgoCD instance on the Supervisor (10.1) and upgrades the service (10.2); then each instance's owner
upgrades their instance (10.3) and checks it (10.4).

### 10.1 Check that every instance can follow (vCenter administrator)

Run this before 10.2: ArgoCD Service 1.3.0's upgrade check accepts only instances on ArgoCD 3.4 or
3.5, and an instance below 3.4 must move to 3.4 while the service is still on 1.2.0. It lists every
instance in every vSphere Namespace with its ArgoCD version, and changes nothing. You get each
instance, then one line that says whether to go on.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"

OFFERED="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get argocdversion argocd-supported-versions -o jsonpath='{range .spec.versions[*]}{.version}{"\n"}{end}')" || OFFERED=""
LIST="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get argocd -A -o jsonpath='{range .items[*]}{.metadata.namespace}{" "}{.metadata.name}{" "}{.spec.version}{"\n"}{end}')" || LIST="FAILED"

if [ -z "$OFFERED" ] || [ "$LIST" = "FAILED" ]; then
  echo "FAILED: cannot read the service or the instances (see the error above)"
else
  printf '%s\n' "$LIST"
  OLD="$(printf '%s\n' "$LIST" | awk 'NF == 3 { split($3, v, "."); if (v[1] + 0 < 3 || (v[1] + 0 == 3 && v[2] + 0 < 4)) print $1 "/" $2 " " $3 }')"
  if printf '%s\n' "$OFFERED" | grep -q '^3\.5\.'; then
    echo "DONE: the service already offers ArgoCD 3.5; each owner goes on with 10.3"
    printf '%s\n' "$LIST" | while read -r NS NAME VER; do
      if [ -n "$VER" ] && ! printf '%s\n' "$OFFERED" | grep -qxF "$VER"; then echo "UPGRADE: $NS/$NAME $VER is not offered; its owner runs 10.3"; fi
    done
  elif ! printf '%s\n' "$OFFERED" | grep -q '^3\.4\.'; then
    echo "STOP: the service is older than 1.2.0; a vCenter administrator installs 1.2.0 first"
  elif [ -n "$OLD" ]; then
    printf '%s\n' "$OLD" | while read -r X; do echo "STOP: $X is below ArgoCD 3.4"; done
  else
    echo "OK: every instance is on ArgoCD 3.4 or newer; go on with 10.2"
  fi
fi
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"

$OFFERED = @(kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get argocdversion argocd-supported-versions -o jsonpath='{range .spec.versions[*]}{.version}{''\n''}{end}')
$OK1 = $LASTEXITCODE -eq 0
$LIST = @(kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get argocd -A -o jsonpath='{range .items[*]}{.metadata.namespace}{'' ''}{.metadata.name}{'' ''}{.spec.version}{''\n''}{end}')
if (-not $OK1 -or $LASTEXITCODE -ne 0 -or $OFFERED.Count -eq 0) {
  "FAILED: cannot read the service or the instances (see the error above)"
} else {
  $LIST
  $OLD = @($LIST | Where-Object { $_ } | ForEach-Object {
    $f = $_ -split ' '
    if ($f.Count -eq 3 -and [version](($f[2] -split '\+')[0]) -lt [version]'3.4') { "$($f[0])/$($f[1]) $($f[2])" }
  })
  if (@($OFFERED | Where-Object { $_ -like '3.5.*' }).Count -gt 0) {
    "DONE: the service already offers ArgoCD 3.5; each owner goes on with 10.3"
    $LIST | Where-Object { $_ } | ForEach-Object {
      $f = $_ -split ' '
      if ($f.Count -eq 3 -and $OFFERED -notcontains $f[2]) { "UPGRADE: $($f[0])/$($f[1]) $($f[2]) is not offered; its owner runs 10.3" }
    }
  } elseif (@($OFFERED | Where-Object { $_ -like '3.4.*' }).Count -eq 0) {
    "STOP: the service is older than 1.2.0; a vCenter administrator installs 1.2.0 first"
  } elseif ($OLD.Count -gt 0) {
    $OLD | ForEach-Object { "STOP: $_ is below ArgoCD 3.4" }
  } else {
    "OK: every instance is on ArgoCD 3.4 or newer; go on with 10.2"
  }
}
```

**Expect:** a line `<namespace> <instance> <version>` per instance, then `OK: every instance is
on ArgoCD 3.4 or newer; go on with 10.2`.

**If not:**
- `STOP: <namespace>/<instance> <version> is below ArgoCD 3.4`: that instance's owner runs 10.3
  now, with a `3.4.` version from step 3's list; then run this again.
- `DONE: …`: the service is already upgraded; each `UPGRADE: …` instance's owner runs 10.3.
- `STOP: the service is older than 1.2.0`: add release 1.2.0 with **Add New Version** and
  **Manage Service** as in 10.2 (1.2.0 upgrades only from 1.1.0), then come back.
- `Forbidden`: a vCenter administrator must run this; it reads every namespace.

### 10.2 Upgrade the service (vCenter administrator)

Do this after 10.1 printed `OK`. It registers ArgoCD Service 1.3.0 in vCenter and installs it on
the Supervisor in place of 1.2.0, in about a minute. **There is no way back: Broadcom documents
none, and 1.2.0 accepts neither 1.3.0 nor ArgoCD 3.5 instances.** Tell the instances' owners
first: right after it, an instance on a version 1.3.0 does not offer (such as
`3.4.4+vmware.1-vks.1`) shows `Failed` in step 1 but keeps serving, until its owner runs 10.3.

1. Download the 1.3.0 manifest as in step 2, item 1, of the same kind as the one step 2 installed
   (`-legacy-` in its name or not), and check it with step 2's checksum block and table.
2. vSphere Client: menu (☰) → **Supervisor Management** → **Services**. On the **ArgoCD Service**
   card click **ACTIONS** → **Add New Version**, then **UPLOAD**, choose the manifest, click
   **NEXT** if the window shows it, accept the EULA if one is shown, and click **FINISH**.
3. On the card click **ACTIONS** → **Manage Service**. Set **Install Version** to
   `1.3.0-25873627` (not the `1.2.0-25642124` that is there now), select your Supervisor, click
   **NEXT**. Wait for **Compatibility Check** and **Signature Verification** to **Pass**, click
   **NEXT**, leave **YAML Service Config** empty, and click **FINISH**.

**Expect:** after about a minute, **Active Versions** lists `1.3.0-25873627` on your Supervisor
and `1.2.0-25642124` on one fewer, and the Supervisor's services (**Supervisors** tab → **View** in
the **Services** column) show **ArgoCD Service**, **Configured**, `1.3.0-25873627`.

![The Versions window of ArgoCD Service: 1.3.0-25873627 Active on 1 Supervisor, 1.2.0-25642124 Active on 0](img/argocd/11-upgrade-versions.png)

![The Supervisor's installed services: ArgoCD Service Configured, version and desired version 1.3.0-25873627, Trusted](img/argocd/12-upgrade-installed.png)

**If not:**
- **Compatibility Check** does not pass: an instance is below ArgoCD 3.4, or the service is older
  than 1.2.0; run 10.1 and do what it prints, then **Manage Service** again.
- **Configuring** for more than 10 minutes: the Supervisor cannot download 1.3.0. With the
  `legacy` file, allow `projects.packages.broadcom.com`; with the other, check the VCF Software
  Depot. Do not uninstall the service: that removes every instance.

### 10.3 Upgrade your ArgoCD instance

Run this after 10.2, for each instance you own; or before 10.2 when 10.1 printed `STOP` for your
instance. It sets the instance to a new ArgoCD version, waits until the Supervisor has rolled it
out, then asks ArgoCD for the version it runs. ArgoCD's web page and its Applications stay; the
page may not answer for a minute while ArgoCD restarts. Set `ARGOCD_NAMESPACE`,
`ARGOCD_INSTANCE` (step 1 shows it) and `ARGOCD_VERSION` to a version from step 3's list: the first
*Recommended* one, or a `3.4.` one when 10.1 printed `STOP`.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
ARGOCD_INSTANCE="argocd-1"
ARGOCD_VERSION="3.5.3+vmware.1-vks.1"

if kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" patch argocd "$ARGOCD_INSTANCE" --type merge -p "spec: {version: $ARGOCD_VERSION}"; then
  GEN="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.metadata.generation}')"
  STATE=""
  for i in $(seq 60); do
    STATE="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.status.observedGeneration} {.status.phase}')"
    if [ "$STATE" = "$GEN Ready" ]; then break; fi
    sleep 10
  done
  IP="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.status.externalIP}')"
  if [ "$STATE" != "$GEN Ready" ]; then
    echo "NOT YET: $STATE (generation $GEN); run this block again in a few minutes"
  else
    RUNS=""
    for i in $(seq 30); do
      RUNS="$(curl -sk --connect-timeout 5 --max-time 10 "https://$IP/api/version")"
      case "$RUNS" in *"v${ARGOCD_VERSION%%+*}+"*) break ;; esac
      sleep 10
    done
    case "$RUNS" in
      *"v${ARGOCD_VERSION%%+*}+"*) echo "ArgoCD at https://$IP runs: $RUNS" ;;
      *) echo "NOT YET: ArgoCD at https://$IP answers: $RUNS; run this block again in a minute" ;;
    esac
  fi
fi
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$ARGOCD_INSTANCE = "argocd-1"
$ARGOCD_VERSION = "3.5.3+vmware.1-vks.1"

kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE patch argocd $ARGOCD_INSTANCE --type merge -p "spec: {version: $ARGOCD_VERSION}"
if ($LASTEXITCODE -eq 0) {
  $GEN = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.metadata.generation}'
  $STATE = ""
  foreach ($i in 1..60) {
    $STATE = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.status.observedGeneration} {.status.phase}'
    if ($STATE -eq "$GEN Ready") { break }
    Start-Sleep -Seconds 10
  }
  $IP = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.status.externalIP}'
  if ($STATE -ne "$GEN Ready") {
    "NOT YET: $STATE (generation $GEN); run this block again in a few minutes"
  } else {
    $RUNS = ""
    foreach ($i in 1..30) {
      $RUNS = curl.exe -sk --connect-timeout 5 --max-time 10 "https://$IP/api/version"
      if ($RUNS -like "*v$(($ARGOCD_VERSION -split '\+')[0])+*") { break }
      Start-Sleep -Seconds 10
    }
    if ($RUNS -like "*v$(($ARGOCD_VERSION -split '\+')[0])+*") { "ArgoCD at https://$IP runs: $RUNS" } else { "NOT YET: ArgoCD at https://$IP answers: $RUNS; run this block again in a minute" }
  }
}
```

**Expect:** `argocd.argocd-service.vsphere.vmware.com/<instance> patched`, then after one to a few
minutes `ArgoCD at https://<address> runs: {"Version":"v<the version you set>+…"}`.

**If not:**
- `patched (no change)`: the instance already runs that version.
- `Forbidden`: your SSO user has no **Namespaces Edit** role on the namespace.
- `admission webhook … denied the request: spec.version … is not in the supported versions list`:
  take a version from step 3's list. `… downgrade … is not allowed`: an instance cannot go back to
  an older version.
- `NOT YET`: run the block again; still not `Ready` after 15 minutes: `kubectl --kubeconfig
  <Supervisor kubeconfig> -n <namespace> describe argocd <instance>` shows why.

### 10.4 Check your Applications after the upgrade

Run this after 10.3, to see that ArgoCD still deploys what it deployed before. ArgoCD 3.5 renders
Helm charts with Helm 4, so an Application can show `OutOfSync` or `Unknown` although nothing
changed in Git. It lists every Application in the namespace with its sync and health state, then
the vSphere Namespaces and VKS clusters the instance manages (ManagedEntities), and changes
nothing. Set `ARGOCD_NAMESPACE` as in step 1.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get applications.argoproj.io -o jsonpath='{range .items[*]}{"Application: "}{.metadata.name}{"  "}{.status.sync.status}{"  "}{.status.health.status}{"\n"}{end}'
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get managedentities.argocd-service.vsphere.vmware.com
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"

kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get applications.argoproj.io -o jsonpath='{range .items[*]}{''Application: ''}{.metadata.name}{''  ''}{.status.sync.status}{''  ''}{.status.health.status}{''\n''}{end}'
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get managedentities.argocd-service.vsphere.vmware.com
```

**Expect:** `Application: <name>  Synced  Healthy` for each Application, then one row per
ManagedEntity with **PHASE** `Ready` (`No resources found` when the instance manages none).

**If not:**
- `OutOfSync` on an Application you did not change: open it on ArgoCD's web page (step 4) and read
  **DIFF**; click **SYNC** only when it changes nothing under `spec.topology` (that can replace a
  VKS cluster's nodes).
- `Unknown`: the web page shows the comparison error; see
  [Argo CD's 3.4 to 3.5 notes](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/upgrading/3.4-3.5/).
- `Progressing` or `Missing`: wait a minute after 10.3 and run this again.
- No lines at all: the namespace has no Applications (step 9 removed the test app).

## 11. Remove the ArgoCD Service (vCenter administrator)

Do this step only if step 2 installed the service, and only when no ArgoCD instance is left on the
Supervisor: removing the service removes the instances with it. This lists the instances in every
vSphere Namespace, and changes nothing. You get `No resources found` when none is left:

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"

kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" get argocd -A
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"

kubectl --kubeconfig $SUPERVISOR_KUBECONFIG get argocd -A
```

**Expect:** `No resources found`.

**If not:** a list: do not go on until their owners have deleted them. `Forbidden`: a vCenter
administrator must run this.

1. vSphere Client: **Supervisor Management** → **Supervisors** → **View** in your Supervisor's
   **Services** column. Select **ArgoCD Service**, click **UNINSTALL**, then **UNINSTALL** again.
2. Only if no other Supervisor of this vCenter will use it: **Services** tab → **ArgoCD
   Service** card → **ACTIONS** → **Delete**. Section *2. Uninstall all versions from
   Supervisors* must have a green tick, and the table under section 3 must show `0` under
   **Supervisors**; otherwise stop and close the window. Click **CONFIRM** under *1. Deactivate
   service*, **CONFIRM** under *3. Delete all versions of the Service*, then **DELETE**.

**Expect:** the row disappears from the Supervisor's services; after 2, *'ArgoCD Service'
successfully deleted.*

## 12. Use a certificate from your ACME CA

Do this when your organization runs an ACME CA ([CERTIFICATES.md](CERTIFICATES.md), option A).
You get ArgoCD's web page with a certificate from your own CA, which a browser that trusts your
root CA opens without a warning. ACME is the protocol such a CA speaks: a program proves that it
controls a name, then the CA signs a certificate for it. Here that program is the Supervisor's
cert-manager, and ArgoCD serves a copy of the certificate. Nothing else is installed on the
Supervisor for this: cert-manager is part of the Supervisor (it signs as
`system:serviceaccount:vmware-system-cert-manager:cert-manager`); the CA Cluster Issuer Supervisor
Service is option B ([CA-CLUSTERISSUER.md](CA-CLUSTERISSUER.md)) and is not needed.
<!-- MEASURED: run1.log (lab evidence, 2026-12-07) -->
[ACME-ARGOCD.md](ACME-ARGOCD.md) puts this step in order with the work of the CA and DNS
administrators.

The order of work:

- the CA administrator gives you the CA's ACME directory address, the one address of the CA that
  cert-manager starts from (with [ACME-CA.md](ACME-CA.md):
  `https://ca.k8s.example.com/acme/acme/directory`), and the root CA's certificate file;
- the DNS administrator gives `ARGOCD_NAMESPACE` a DNS key for ArgoCD's host name
  ([ACME-DNS.md, Hand the key to a vSphere Namespace](ACME-DNS.md#hand-the-key-to-a-vsphere-namespace-supervisor));
- you, with **Namespaces Edit** on `ARGOCD_NAMESPACE`, run 12.1 to 12.4;
- after 12.4, the DNS administrator adds a record that points the host name to ArgoCD's address
  (step 1, or the one 12.4 prints): [ACME-DNS.md, Add an address record](ACME-DNS.md#add-an-address-record);
- after each renewal by cert-manager, you run 12.5: ArgoCD does not take a renewed certificate by
  itself.

### 12.1 Create the Issuer

Run this once for the vSphere Namespace, before 12.2. cert-manager proves a name with the dns-01
challenge: it writes a TXT record `_acme-challenge.<name>` into your zone, and the CA checks that
record before it signs. The DNS key (a TSIG key) lets cert-manager write only that record on your
DNS server. An Issuer tells cert-manager where and how to ask for certificates. The block checks
your root CA file and the DNS key's Secret, then creates the Issuer `acme-issuer` in
`ARGOCD_NAMESPACE`: where your ACME CA is, which root CA signs the CA's address, and to prove names
under `DNS_ZONE` with the DNS key. `enableDurationFeature` makes cert-manager ask the CA for the
life that a Certificate's `duration` names; 12.2 names none, so your CA decides the life (30 days
with [ACME-CA.md](ACME-CA.md)).
cert-manager then opens an account at the CA and keeps its key in the Secret
`acme-issuer-account`. Set `ACME_SERVER` to your CA's ACME directory address, `ROOT_CA_FILE` to
your root CA's certificate, `DNS_ZONE` to the zone, and `DNS_SERVER` (address and port) and
`KEY_NAME` (also the Secret's name) to what the DNS administrator told you.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
ACME_SERVER="https://ca.k8s.example.com/acme/acme/directory"
ROOT_CA_FILE="$HOME/root.crt"
DNS_ZONE="k8s.example.com"
DNS_SERVER="192.0.2.10:53"
KEY_NAME="supervisor-my-namespace"

if ! openssl x509 -in "$ROOT_CA_FILE" -noout 2>/dev/null; then
  echo "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was changed"
elif ! HAS="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret "$KEY_NAME" -o go-template='{{with .data}}{{if .secret}}ok{{end}}{{end}}')"; then
  echo "FAILED: cannot read the Secret $KEY_NAME (see the error above); nothing was changed"
elif [ "$HAS" != ok ]; then
  echo "FAILED: the Secret $KEY_NAME holds no DNS key; ask the DNS administrator; nothing was changed"
elif ! CA_B64="$(openssl base64 -A -in "$ROOT_CA_FILE")" || [ -z "$CA_B64" ]; then
  echo "FAILED: cannot read $ROOT_CA_FILE; nothing was changed"
elif kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" apply -f - <<EOF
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
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" wait --for=condition=Ready issuer/acme-issuer --timeout=2m
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$ACME_SERVER = "https://ca.k8s.example.com/acme/acme/directory"
$ROOT_CA_FILE = "$HOME\root.crt"
$DNS_ZONE = "k8s.example.com"
$DNS_SERVER = "192.0.2.10:53"
$KEY_NAME = "supervisor-my-namespace"

$global:LASTEXITCODE = $null
$HAS = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret $KEY_NAME -o go-template='{{with .data}}{{if .secret}}ok{{end}}{{end}}'
$RC = $LASTEXITCODE
if (-not (Test-Path -LiteralPath $ROOT_CA_FILE -PathType Leaf) -or (Get-Content -Raw -LiteralPath $ROOT_CA_FILE) -notmatch '-----BEGIN CERTIFICATE-----') {
  "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was changed"
} elseif ($RC -ne 0) {
  "FAILED: cannot read the Secret $KEY_NAME (see the error above); nothing was changed"
} elseif ($HAS -ne 'ok') {
  "FAILED: the Secret $KEY_NAME holds no DNS key; ask the DNS administrator; nothing was changed"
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
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE apply -f -
  if ($LASTEXITCODE -eq 0) {
    kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE wait --for=condition=Ready issuer/acme-issuer --timeout=2m
  }
}
```

</details>

**Expect:** `issuer.cert-manager.io/acme-issuer created` (`unchanged` on a second run), then
`issuer.cert-manager.io/acme-issuer condition met`.

**If not:**
- `FAILED: … is not a certificate file`: set `ROOT_CA_FILE` to your root CA's certificate, the
  file that starts with `-----BEGIN CERTIFICATE-----`.
- `NotFound` for the Secret, or `FAILED: the Secret … holds no DNS key`: `KEY_NAME` is not the
  Secret's name, or the key is not in this namespace yet: ask the DNS administrator
  ([ACME-DNS.md, Hand the key to a vSphere Namespace](ACME-DNS.md#hand-the-key-to-a-vsphere-namespace-supervisor)).
- `timed out waiting for the condition`: `kubectl --kubeconfig <Supervisor kubeconfig> -n
  <namespace> describe issuer acme-issuer` shows why. An `x509:` error: `ROOT_CA_FILE` is not the
  root CA that signed the address in `ACME_SERVER`. `no such host`: the DNS servers set for the
  Supervisor's management network do not find the CA's name ([ACME-DNS.md, Delegate the zone](ACME-DNS.md#delegate-the-zone)). A
  connection error: the Supervisor cannot reach your CA (Prerequisites table).
- `Unauthorized`: run [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login), then this
  block again. `Forbidden`: `ARGOCD_NAMESPACE` is not your vSphere Namespace, or your SSO user has no **Namespaces Edit** role on it.

### 12.2 Request the certificate

Run this after 12.1 printed `condition met`. A Certificate tells cert-manager what to ask for; it
also renews the certificate before it ends. This one asks for `ARGOCD_HOST`, a name under
`DNS_ZONE` that the DNS administrator granted to the key. cert-manager writes a record into
your zone, the CA reads it and signs, and cert-manager keeps the certificate and its key in the
Secret `<instance>-custom-tls`. The block waits up to 5 minutes, then lists each part of the
request. Set `ARGOCD_INSTANCE` to the instance's name from step 1, or `argocd-1` when 12.4 will create
it, and `ARGOCD_HOST` to ArgoCD's host name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
ARGOCD_INSTANCE="argocd-1"
ARGOCD_HOST="argocd.k8s.example.com"

if kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" apply -f - <<EOF
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: ${ARGOCD_INSTANCE}-tls
spec:
  secretName: ${ARGOCD_INSTANCE}-custom-tls
  issuerRef:
    name: acme-issuer
    kind: Issuer
  commonName: ${ARGOCD_HOST}
  dnsNames:
    - ${ARGOCD_HOST}
EOF
then
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" wait --for=condition=Ready "certificate/${ARGOCD_INSTANCE}-tls" --timeout=5m
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get certificate,certificaterequest,order,challenge
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$ARGOCD_INSTANCE = "argocd-1"
$ARGOCD_HOST = "argocd.k8s.example.com"

$global:LASTEXITCODE = $null
@"
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: ${ARGOCD_INSTANCE}-tls
spec:
  secretName: ${ARGOCD_INSTANCE}-custom-tls
  issuerRef:
    name: acme-issuer
    kind: Issuer
  commonName: ${ARGOCD_HOST}
  dnsNames:
    - ${ARGOCD_HOST}
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE apply -f -
if ($LASTEXITCODE -eq 0) {
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE wait --for=condition=Ready "certificate/${ARGOCD_INSTANCE}-tls" --timeout=5m
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get certificate,certificaterequest,order,challenge
}
```

</details>

**Expect:** `certificate.cert-manager.io/<instance>-tls created`, then after about a minute
`… condition met`, then the request's parts: the certificate `READY` `True` with `SECRET`
`<instance>-custom-tls`, its certificaterequest `APPROVED` `True` and `READY` `True`, its order
`STATE` `valid`, and no challenge left (cert-manager's steps: the certificaterequest is its request to your
CA, the order the ACME order, and the challenge the record it writes).

**If not:**
- `timed out waiting for the condition`: run the block's last `kubectl` line alone to see where the
  request stands, or `kubectl --kubeconfig <Supervisor kubeconfig> -n <namespace> get challenge -w`
  to watch it go from `pending` to `valid`.
- A challenge that stays `pending`: `kubectl --kubeconfig <Supervisor kubeconfig> -n <namespace>
  describe challenge` shows why. `dns: bad authentication`: the Secret holds another key than the
  DNS server; another refusal from the DNS server: the key may not write that name. Ask the DNS
  administrator. A connection error: the Supervisor cannot reach the DNS server (Prerequisites
  table). `no such host` with the zone's name server's name (`ns.k8s.example.com`): the DNS servers set for the
  Supervisor's management network do not find it ([ACME-DNS.md, Delegate the zone](ACME-DNS.md#delegate-the-zone)).
- `Could not find the SOA record`: the Supervisor's DNS servers (those set for its workload network)
  do not find your zone: ask the DNS administrator to delegate it or forward it to the DNS server.
- An order `invalid`: `kubectl --kubeconfig <Supervisor kubeconfig> -n <namespace> describe order`
  shows the CA's reason. For a host name more than one label under `DNS_ZONE` (such as
  `argocd.team.k8s.example.com`), your CA may sign only names one label under the zone: use one
  such as `argocd.k8s.example.com`, or ask the CA administrator.
- `Forbidden`: `ARGOCD_NAMESPACE` is not your vSphere Namespace, or your SSO user has no **Namespaces Edit** role on it.

### 12.3 Copy the certificate for ArgoCD

Run this after 12.2 printed `condition met`. It copies the certificate and its key from
`<instance>-custom-tls` into a Secret of its own, the one 12.4 gives ArgoCD, and changes nothing
else. The copy's name is `argocd-tls-` and the first 8 hex digits of the certificate's serial number,
so each certificate gets a new name: 12.4, 12.5 and 12.6 work the name out the same way. It applies
the copy server-side, so that the key is not also kept in an annotation.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
ARGOCD_INSTANCE="argocd-1"

if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif ! J="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret "${ARGOCD_INSTANCE}-custom-tls" -o json)"; then
  echo "FAILED: cannot read the Secret ${ARGOCD_INSTANCE}-custom-tls (see the error above); nothing was copied"
else
  SERIAL="$(printf '%s\n' "$J" | jq -r '.data["tls.crt"] // ""' | openssl base64 -d -A | openssl x509 -noout -serial 2>/dev/null)"
  TLS_SECRET="argocd-tls-$(printf '%s\n' "${SERIAL#serial=}" | cut -c1-8 | tr 'A-F' 'a-f')"
  if [ -z "$SERIAL" ] || ! C="$(printf '%s\n' "$J" | jq --arg n "$TLS_SECRET" 'if (.data["tls.crt"] // "") == "" or (.data["tls.key"] // "") == "" then error("no certificate") else . end | del(.metadata.uid, .metadata.resourceVersion, .metadata.creationTimestamp, .metadata.ownerReferences, .metadata.managedFields, .metadata.annotations, .metadata.labels) | .metadata.name = $n')"; then
    echo "FAILED: the Secret ${ARGOCD_INSTANCE}-custom-tls holds no certificate yet; nothing was copied"
  else
    printf '%s\n' "$C" | kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" apply --server-side -f -
  fi
fi
unset J C
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$ARGOCD_INSTANCE = "argocd-1"

$global:LASTEXITCODE = $null
$J = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret "${ARGOCD_INSTANCE}-custom-tls" -o json
if ($LASTEXITCODE -ne 0) {
  "FAILED: cannot read the Secret ${ARGOCD_INSTANCE}-custom-tls (see the error above); nothing was copied"
} else {
  $S = $J | Out-String | ConvertFrom-Json
  $SERIAL = ""
  try { $SERIAL = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($S.data.'tls.crt')).SerialNumber -replace '^(00)+(?=.)', '' } catch { }
  if (-not $SERIAL -or -not $S.data.'tls.key') {
    "FAILED: the Secret ${ARGOCD_INSTANCE}-custom-tls holds no certificate yet; nothing was copied"
  } else {
    $TLS_SECRET = "argocd-tls-" + $SERIAL.Substring(0, [Math]::Min(8, $SERIAL.Length)).ToLower()
    foreach ($F in 'uid', 'resourceVersion', 'creationTimestamp', 'ownerReferences', 'managedFields', 'annotations', 'labels') { $S.metadata.PSObject.Properties.Remove($F) }
    $S.metadata.name = $TLS_SECRET
    $S | ConvertTo-Json -Depth 20 | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE apply --server-side -f -
  }
}
Remove-Variable J, S -ErrorAction SilentlyContinue
```

</details>

**Expect:** `secret/argocd-tls-<8 hex digits> serverside-applied` (also on a second run).

**If not:**
- `MISSING: jq`: install it ([PREREQS.md](PREREQS.md)).
- `NotFound` and `FAILED: cannot read the Secret …`, or `FAILED: … holds no certificate yet`:
  `ARGOCD_INSTANCE` or `ARGOCD_NAMESPACE` is not the one of 12.2, or 12.2 has not finished; run its last
  `kubectl` line.
- `Forbidden`: `ARGOCD_NAMESPACE` is not your vSphere Namespace, or your SSO user has no **Namespaces Edit** role on it.
- ArgoCD already serves an earlier certificate of this guide (cert-manager renewed it): run 12.5
  instead of this step and 12.4; 12.5 also deletes the earlier copy.

### 12.4 Give ArgoCD the certificate

Run this after 12.3. The instance's `spec.server.tlsCert.secretRef` names the Secret whose
certificate ArgoCD serves. The block works out the name of 12.3's copy from the certificate in
`<instance>-custom-tls`, and stops when that copy is missing. It creates the instance
`ARGOCD_INSTANCE` with ArgoCD's host name and the copy, or patches both into the instance you have
and keeps the rest. Once the Supervisor has rolled ArgoCD out and the ArgoCD Service has copied the
certificate into the Secret `argocd-server-tls` that ArgoCD's server reads (10 minutes at most each), it
connects to ArgoCD's address as `ARGOCD_HOST` every 10 seconds and compares the serial number of the
certificate it is shown with the one 12.2 issued, until it is shown twice in a row. ArgoCD's server does
not always load a certificate that arrives together with a new address: when it shows another
certificate three times, or once and then the issued one, the block restarts
it once (it deletes the `argocd-server` pod) and waits up to about 3 minutes. Then it checks the
certificate with your root CA only. Set `ARGOCD_VERSION` as in step 3 (used only for a new instance),
and `ROOT_CA_FILE` as in 12.1.

<!-- MEASURED 2026-12-08 Ubuntu walkbox, acme-arch, guide-built ACME CA: first run hit the restart arm (pod deleted, ok: serial 43132D7D…), second run patched (no change) + ok, no restart -->

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
ARGOCD_INSTANCE="argocd-1"
ARGOCD_VERSION="3.5.3+vmware.1-vks.1"
ARGOCD_HOST="argocd.k8s.example.com"
ROOT_CA_FILE="$HOME/root.crt"

vks_probe() {
  OUT="$(openssl s_client -connect "$IP:443" -servername "$ARGOCD_HOST" </dev/null 2>&1)"
  SERVED="$(printf '%s\n' "$OUT" | openssl x509 -noout -serial 2>/dev/null)"
}
SOURCE="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret "${ARGOCD_INSTANCE}-custom-tls" -o jsonpath='{.data.tls\.crt}' | openssl base64 -d -A | openssl x509 -noout -serial 2>/dev/null)"
TLS_SECRET="argocd-tls-$(printf '%s\n' "${SOURCE#serial=}" | cut -c1-8 | tr 'A-F' 'a-f')"
case "$(openssl s_client -help 2>&1)" in
  *-no-CAstore*) OSSL=ok ;;
  *) OSSL=old ;;
esac
if [ "$OSSL" != ok ]; then
  echo "FAILED: this openssl is $(openssl version); it needs OpenSSL 3 or later (Prerequisites); nothing was changed"
elif ! openssl x509 -in "$ROOT_CA_FILE" -noout 2>/dev/null; then
  echo "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was changed"
elif [ -z "$SOURCE" ]; then
  echo "FAILED: no certificate in the Secret ${ARGOCD_INSTANCE}-custom-tls (see any error above; 12.2 must have finished); nothing was changed"
elif ! HAVE="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret "$TLS_SECRET" --ignore-not-found -o name)"; then
  echo "FAILED: cannot read the Secret $TLS_SECRET (see the error above); nothing was changed"
elif [ -z "$HAVE" ]; then
  echo "FAILED: no copy $TLS_SECRET of the certificate $SOURCE: run 12.3 first; nothing was changed"
elif ! V="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" --ignore-not-found -o jsonpath='{.spec.version}')"; then
  echo "FAILED: cannot read the instance $ARGOCD_INSTANCE (see the error above); nothing was changed"
elif [ -n "$V" ] && ! kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" patch argocd "$ARGOCD_INSTANCE" --type merge -p "spec: {url: 'https://$ARGOCD_HOST', server: {tlsCert: {secretRef: {name: $TLS_SECRET}}}}"; then
  echo "FAILED: the instance was not changed (see the error above)"
elif [ -z "$V" ] && ! kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" apply -f - <<EOF
apiVersion: argocd-service.vsphere.vmware.com/v1alpha1
kind: ArgoCD
metadata:
  name: ${ARGOCD_INSTANCE}
spec:
  version: "${ARGOCD_VERSION}"
  url: https://${ARGOCD_HOST}
  server:
    tlsCert:
      secretRef:
        name: ${TLS_SECRET}
EOF
then
  echo "FAILED: the instance was not created (see the error above)"
else
  GEN="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.metadata.generation}')"
  STATE=""; IP=""; OUT=""; SERVED=""; COPIED=""; RESTART=""; MATCH=""; OLD=""; STALE=""; RC=1; NC=0; MISS=0; OLDS=0; SAME=0
  for i in $(seq 60); do
    STATE="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.status.observedGeneration} {.status.phase} {.status.externalIP}')"
    case "$STATE" in
      "$GEN Ready "?*) IP="${STATE#"$GEN Ready "}"; break ;;
    esac
    sleep 10
  done
  if [ -n "$IP" ]; then
    for i in $(seq 60); do
      if ! CRT="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret argocd-server-tls --ignore-not-found -o jsonpath='{.data.tls\.crt}')"; then COPIED=error; break; fi
      if [ "$(printf '%s\n' "$CRT" | openssl base64 -d -A | openssl x509 -noout -serial 2>/dev/null)" = "$SOURCE" ]; then COPIED=yes; break; fi
      sleep 10
    done
  fi
  if [ "$COPIED" = yes ]; then
    for i in $(seq 18); do
      vks_probe
      if [ "$SERVED" = "$SOURCE" ]; then SAME=$((SAME+1)); else SAME=0; fi
      if [ "$SAME" -ge 2 ]; then MATCH=yes; break; fi
      case "$OUT" in *CONNECTED*) NC=0 ;; *"timed out"*) if [ "$i" -gt 6 ]; then NC=3; else NC=$((NC+1)); fi ;; *) if [ "$i" -gt 6 ]; then NC=$((NC+1)); fi ;; esac
      if [ -n "$SERVED" ] && [ "$SERVED" != "$SOURCE" ]; then MISS=$((MISS+1)); OLDS=$((OLDS+1)); OLD="$SERVED"; fi
      if [ "$NC" -ge 3 ] || [ "$MISS" -ge 3 ]; then break; fi
      sleep 10
    done
    if [ "$SAME" -ge 1 ]; then MATCH=yes; fi
  fi
  if [ "$MISS" -ge 3 ] || { [ "$MATCH" = yes ] && [ "$OLDS" -ge 1 ]; }; then
    MATCH=""; SAME=0
    echo "restarting ArgoCD's server so that it reads the new certificate"
    if kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete pod -l app.kubernetes.io/name=argocd-server; then
      NC=0; SAME=0
      for i in $(seq 18); do
        sleep 10
        vks_probe
        if [ "$SERVED" = "$SOURCE" ]; then SAME=$((SAME+1)); else SAME=0; fi
        if [ -n "$SERVED" ] && [ "$SERVED" != "$SOURCE" ]; then STALE=yes; OLD="$SERVED"; fi
        if [ "$SAME" -ge 2 ]; then MATCH=yes; break; fi
        case "$OUT" in *CONNECTED*) NC=0 ;; *"timed out"*) NC=3 ;; *) if [ "$i" -gt 6 ]; then NC=$((NC+1)); fi ;; esac
        if [ "$NC" -ge 3 ]; then break; fi
      done
    else
      RESTART=failed
    fi
  fi
  if [ "$SAME" -ge 1 ]; then MATCH=yes; fi
  if [ "$MATCH" = yes ]; then
    OUT="$(openssl s_client -connect "$IP:443" -servername "$ARGOCD_HOST" -verify_hostname "$ARGOCD_HOST" -verify_return_error -no-CApath -no-CAstore -CAfile "$ROOT_CA_FILE" </dev/null 2>&1)"; RC=$?
    SERVED="$(printf '%s\n' "$OUT" | openssl x509 -noout -serial 2>/dev/null)"
  fi
  if [ -z "$IP" ]; then
    echo "NOT YET: $STATE (generation $GEN); run this block again in a few minutes"
  elif [ "$COPIED" = error ]; then
    echo "FAILED: cannot read the Secret argocd-server-tls (see the error above); nothing was restarted"
  elif [ "$COPIED" != yes ]; then
    echo "NOT YET: the ArgoCD Service has not copied the certificate to argocd-server-tls yet; nothing was restarted; run this block again"
  elif [ "$RESTART" = failed ]; then
    echo "FAILED: the argocd-server pod was not deleted (see the error above); ArgoCD still serves $OLD"
  elif [ -n "$STALE" ]; then
    echo "FAILED: ArgoCD serves $OLD, the issued certificate is $SOURCE; run this block again"
  elif [ "$MATCH" = yes ] && [ "$RC" -eq 0 ] && [ "$SERVED" = "$SOURCE" ]; then
    echo "ok: ArgoCD at https://$IP serves the certificate of $ARGOCD_HOST that your root CA signed, $SERVED"
  elif [ "$MATCH" = yes ] && { [ -z "$SERVED" ] || [ "$SERVED" = "$SOURCE" ]; }; then
    printf '%s\n' "$OUT" | grep -i 'error'
    echo "FAILED: ArgoCD at $IP shows no certificate for $ARGOCD_HOST that your root CA signed"
  elif [ -z "$SERVED" ]; then
    printf '%s\n' "$OUT" | grep -i 'error'
    echo "FAILED: no certificate from ArgoCD at $IP:443 (see the error above)"
  else
    echo "FAILED: ArgoCD serves $SERVED, the issued certificate is $SOURCE; run this block again"
  fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$ARGOCD_INSTANCE = "argocd-1"
$ARGOCD_VERSION = "3.5.3+vmware.1-vks.1"
$ARGOCD_HOST = "argocd.k8s.example.com"
$ROOT_CA_FILE = "$HOME\root.crt"

function vks_probe {
  $script:SRV = $null; $script:SENT = @(); $script:ERRS = $null; $script:ERR = $null; $script:UP = $false; $script:SERVED = $null
  $T = [Net.Sockets.TcpClient]::new()
  try {
    if (-not $T.ConnectAsync($IP, 443).Wait(20000)) { throw "no answer from ${IP}:443" }
    $script:UP = $true
    $T.ReceiveTimeout = 20000
    $S = [Net.Security.SslStream]::new($T.GetStream(), $false, { param($o, $c, $ch, $e) $script:SRV = [Security.Cryptography.X509Certificates.X509Certificate2]::new($c); $script:SENT = @($ch.ChainElements | ForEach-Object { $_.Certificate }); $script:ERRS = $e; $true })
    $S.AuthenticateAsClient($ARGOCD_HOST)
  } catch { $script:ERR = "$_" } finally { $T.Close() }
  if ($script:SRV) { $script:SERVED = $script:SRV.SerialNumber }
}
$global:LASTEXITCODE = $null
$CRT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret "${ARGOCD_INSTANCE}-custom-tls" -o jsonpath='{.data.tls\.crt}'
$SOURCE = ""
if ($LASTEXITCODE -eq 0 -and $CRT) { try { $SOURCE = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($CRT)).SerialNumber } catch { } }
$N = $SOURCE -replace '^(00)+(?=.)', ''
$TLS_SECRET = "argocd-tls-" + $N.Substring(0, [Math]::Min(8, $N.Length)).ToLower()
$HAVE = $null; $V = $null
$global:LASTEXITCODE = $null
if ($SOURCE) { $HAVE = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret $TLS_SECRET --ignore-not-found -o name }
$RC = $LASTEXITCODE
if ($HAVE -and $RC -eq 0) { $V = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE --ignore-not-found -o jsonpath='{.spec.version}'; $RC = $LASTEXITCODE }
$ROOT = $null; if (Test-Path -LiteralPath $ROOT_CA_FILE -PathType Leaf) { try { $ROOT = [Security.Cryptography.X509Certificates.X509Certificate2]::new((Resolve-Path -LiteralPath $ROOT_CA_FILE).Path) } catch { } }
if (-not $SOURCE) {
  "FAILED: no certificate in the Secret ${ARGOCD_INSTANCE}-custom-tls (see any error above; 12.2 must have finished); nothing was changed"
} elseif ($RC -ne 0) {
  "FAILED: cannot read the Secret $TLS_SECRET or the instance $ARGOCD_INSTANCE (see the error above); nothing was changed"
} elseif (-not $HAVE) {
  "FAILED: no copy $TLS_SECRET of the certificate serial=${SOURCE}: run 12.3 first; nothing was changed"
} elseif (-not $ROOT) {
  "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was changed"
} else {
  $global:LASTEXITCODE = $null
  if ($V) {
    kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE patch argocd $ARGOCD_INSTANCE --type merge -p "spec: {url: 'https://$ARGOCD_HOST', server: {tlsCert: {secretRef: {name: $TLS_SECRET}}}}"
  } else {
    @"
apiVersion: argocd-service.vsphere.vmware.com/v1alpha1
kind: ArgoCD
metadata:
  name: ${ARGOCD_INSTANCE}
spec:
  version: "${ARGOCD_VERSION}"
  url: https://${ARGOCD_HOST}
  server:
    tlsCert:
      secretRef:
        name: ${TLS_SECRET}
"@ | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE apply -f -
  }
  if ($LASTEXITCODE -ne 0) {
    "FAILED: the instance was not changed (see the error above)"
  } else {
    $GEN = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.metadata.generation}'
    $STATE = ""; $IP = $null; $COPIED = $null; $RESTART = $null; $MATCH = $false; $OK = $false; $SERVED = $null; $ERR = $null; $UP = $false; $NC = 0; $MISS = 0; $OLDS = 0; $OLD = $null; $STALE = $false; $SAME = 0
    foreach ($i in 1..60) {
      $STATE = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.status.observedGeneration} {.status.phase} {.status.externalIP}'
      if ($STATE -like "$GEN Ready ?*") { $IP = $STATE.Substring("$GEN Ready ".Length); break }
      Start-Sleep -Seconds 10
    }
    if ($IP) {
      foreach ($i in 1..60) {
        $global:LASTEXITCODE = $null
        $TLS_CRT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret argocd-server-tls --ignore-not-found -o jsonpath='{.data.tls\.crt}'
        if ($LASTEXITCODE -ne 0) { $COPIED = 'error'; break }
        $CUR = $null
        if ($TLS_CRT) { try { $CUR = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($TLS_CRT)).SerialNumber } catch { } }
        if ($CUR -eq $SOURCE) { $COPIED = 'yes'; break }
        Start-Sleep -Seconds 10
      }
    }
    if ($COPIED -eq 'yes') {
      foreach ($i in 1..18) {
        vks_probe
        if ($SERVED -eq $SOURCE) { $SAME++ } else { $SAME = 0 }
        if ($SAME -ge 2) { $MATCH = $true; break }
        if ($UP) { $NC = 0 } elseif ($i -gt 6) { $NC++ }
        if ($SERVED -and $SERVED -ne $SOURCE) { $MISS++; $OLDS++; $OLD = $SERVED }
        if ($NC -ge 3 -or $MISS -ge 3) { break }
        Start-Sleep -Seconds 10
      }
      if ($SAME -ge 1) { $MATCH = $true }
    }
    if ($MISS -ge 3 -or ($MATCH -and $OLDS -ge 1)) {
      $MATCH = $false; $SAME = 0
      "restarting ArgoCD's server so that it reads the new certificate"
      $global:LASTEXITCODE = $null
      kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete pod -l app.kubernetes.io/name=argocd-server
      if ($LASTEXITCODE -ne 0) {
        $RESTART = 'failed'
      } else {
        $NC = 0; $SAME = 0
        foreach ($i in 1..18) {
          Start-Sleep -Seconds 10
          vks_probe
          if ($SERVED -eq $SOURCE) { $SAME++ } else { $SAME = 0 }
          if ($SERVED -and $SERVED -ne $SOURCE) { $STALE = $true; $OLD = $SERVED }
          if ($SAME -ge 2) { $MATCH = $true; break }
          if ($UP) { $NC = 0 } elseif ($i -gt 6) { $NC++ }
          if ($NC -ge 3) { break }
        }
      }
    }
    if ($SAME -ge 1) { $MATCH = $true }
    if ($MATCH) {
      vks_probe
      $C = [Security.Cryptography.X509Certificates.X509Chain]::new()
      $C.ChainPolicy.RevocationMode = 'NoCheck'
      $C.ChainPolicy.VerificationFlags = 'AllowUnknownCertificateAuthority'
      $C.ChainPolicy.ExtraStore.Add($ROOT) | Out-Null
      foreach ($X in $script:SENT) { $C.ChainPolicy.ExtraStore.Add($X) | Out-Null }
      $CHAIN = $script:SRV -and $C.Build($script:SRV) -and $C.ChainElements[$C.ChainElements.Count - 1].Certificate.Thumbprint -eq $ROOT.Thumbprint
      $OK = $CHAIN -and $SERVED -eq $SOURCE -and -not ($script:ERRS -band [Net.Security.SslPolicyErrors]::RemoteCertificateNameMismatch)
    }
    if (-not $IP) {
      "NOT YET: $STATE (generation $GEN); run this block again in a few minutes"
    } elseif ($COPIED -eq 'error') {
      "FAILED: cannot read the Secret argocd-server-tls (see the error above); nothing was restarted"
    } elseif ($COPIED -ne 'yes') {
      "NOT YET: the ArgoCD Service has not copied the certificate to argocd-server-tls yet; nothing was restarted; run this block again"
    } elseif ($RESTART -eq 'failed') {
      "FAILED: the argocd-server pod was not deleted (see the error above); ArgoCD still serves serial=$OLD"
    } elseif ($STALE) {
      "FAILED: ArgoCD serves serial=$OLD, the issued certificate is serial=${SOURCE}; run this block again"
    } elseif ($OK) {
      "ok: ArgoCD at https://$IP serves the certificate of $ARGOCD_HOST that your root CA signed, serial=$SOURCE"
    } elseif ($MATCH -and (-not $SERVED -or $SERVED -eq $SOURCE -or -not $CHAIN)) {
      "FAILED: ArgoCD at $IP shows no certificate for $ARGOCD_HOST that your root CA signed"
    } elseif (-not $SERVED) {
      if ($ERR) { $ERR }
      "FAILED: no certificate from ArgoCD at ${IP}:443 (see the error above)"
    } else {
      "FAILED: ArgoCD serves serial=$SERVED, the issued certificate is serial=${SOURCE}; run this block again"
    }
  }
}
```

</details>

**Expect:** `argocd.argocd-service.vsphere.vmware.com/<instance> created` (`patched` for an
instance you have, `patched (no change)` on a second run), then after one to a few minutes `ok: ArgoCD at https://<address> serves the
certificate of <host name> that your root CA signed, serial=…`. When ArgoCD's server showed another
certificate after the copy, even once (it kept its earlier one), `restarting ArgoCD's server so that it
reads the new certificate` and `pod "argocd-server-…" deleted` (newer kubectl: `… deleted from
<namespace> namespace`) come before the `ok:` line. A second run
prints `patched (no change)` and the `ok:` line, with no restart. Once the DNS administrator has
added the record that points the host name to that address, open `https://<host name>` in a
browser that trusts your root CA ([CERTIFICATES.md](CERTIFICATES.md#what-all-three-share),
*Trust on the clients*): it does not warn. Before that record and that trust, the browser does not
find the name, or warns.

**If not:**
- `FAILED: … shows no certificate … that your root CA signed`: ArgoCD serves the issued certificate, but
  the check with your root CA failed: `ARGOCD_HOST` is not the name of 12.2, or `ROOT_CA_FILE` is not
  the root of your ACME CA (on Linux, macOS and WSL the `verify error` line above says which; Windows
  prints no such line). When the line above is a connection error (`Connection refused`, `connect
  error`) or `self-signed certificate`, or the names are right, run this block again: a connection may
  still have shown ArgoCD's earlier certificate; the block restarts the server when it sees that
  certificate, which can take more than one run.
- `FAILED: no certificate from ArgoCD at …`: your machine cannot reach ArgoCD's address on port 443
  (Prerequisites table), or, after `restarting`, the new server does not answer yet: run this block
  again.
- `NOT YET: the ArgoCD Service has not copied the certificate to argocd-server-tls yet`: run this block
  again in a few minutes.
- `FAILED: the argocd-server pod was not deleted`: read the error above it, then run this block again.
- `FAILED: cannot read the Secret argocd-server-tls`: read the error above it, then run this block again.
- `FAILED: no certificate in the Secret …`: 12.2 has not finished; run its last `kubectl` line.
- `FAILED: no copy … run 12.3 first`: run 12.3, then this block again. When ArgoCD already serves
  an earlier certificate of this guide, run 12.5 instead.
- `FAILED: ArgoCD serves …, the issued certificate is …`: run this block again; if it stays, `kubectl
  --kubeconfig <Supervisor kubeconfig> -n <namespace> describe argocd <instance>` shows why.
- Signing in to ArgoCD through your identity provider fails with a redirect error: the instance now
  has the address `https://<host name>`; ask the identity provider's administrator to allow
  `https://<host name>/auth/callback` as a redirect URL.
- `admission webhook … denied the request: spec.version …`: set `ARGOCD_VERSION` to a version from
  step 3's list.
- `admission webhook "vargocd-v1alpha1.kb.io" denied the request: only one ArgoCD CR is allowed per
  namespace`: the namespace runs an instance under another name. Set `ARGOCD_INSTANCE` to the name
  [step 1](#1-check-for-an-argocd-you-have) lists, and run 12.2, 12.3 and this block again with it.
  Then delete what 12.2 and 12.3 made under the other name: `kubectl --kubeconfig <Supervisor
  kubeconfig> -n <namespace> delete certificate <other name>-tls`, then `… delete secret <other
  name>-custom-tls` and the `argocd-tls-…` Secret that the instance does not name.
- `NOT YET`: run the block again; still not `Ready` after 15 minutes: `kubectl --kubeconfig
  <Supervisor kubeconfig> -n <namespace> describe argocd <instance>` shows why.
- `FAILED: this openssl is …`: install OpenSSL 3 (on macOS as in Prerequisites).
- `Forbidden`: your SSO user has no **Namespaces Edit** role on the namespace.

### 12.5 Renewal

Run this after each renewal, before the certificate ArgoCD serves ends. cert-manager renews the
certificate by itself and writes the new one into `<instance>-custom-tls`: by default when two
thirds of its life have passed, so after about 20 days for a certificate of 30 days (your CA decides
the life). ArgoCD (ArgoCD Service 1.3.0) does not pick up a renewed certificate by itself (it was
not followed in 15 minutes): run 12.5 after each renewal. With 30 days, you have about 10 days from
the renewal, until the old certificate ends. To see when cert-manager renews next, run `kubectl
--kubeconfig <Supervisor kubeconfig> -n <namespace> get certificate <instance>-tls -o
jsonpath='{.status.renewalTime}'`, and put that time in your calendar; after it, 12.4 prints
`FAILED: no copy … run 12.3 first`: run 12.5 instead.
<!-- MEASURED 2026-12-07 (lab evidence 2026-12-07-owner-argocd-acme): run3 904 s, run7 602 s, run5 with an annotation 301 s: the renewed certificate was not served -->

To see whether ArgoCD serves the latest certificate, run this check; it changes nothing. It compares the
serial number of the certificate ArgoCD serves with the one in `<instance>-custom-tls`, and prints when
the served one ends. Set `ARGOCD_HOST` as in 12.2.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
ARGOCD_INSTANCE="argocd-1"
ARGOCD_HOST="argocd.k8s.example.com"

if ! IP="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.status.externalIP}')" || [ -z "$IP" ]; then
  echo "FAILED: no address for the instance $ARGOCD_INSTANCE (see any error above)"
elif ! CRT="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret "${ARGOCD_INSTANCE}-custom-tls" -o jsonpath='{.data.tls\.crt}')" || [ -z "$CRT" ]; then
  echo "FAILED: no certificate in the Secret ${ARGOCD_INSTANCE}-custom-tls (see any error above)"
else
  ISSUED="$(printf '%s\n' "$CRT" | openssl base64 -d -A | openssl x509 -noout -serial 2>/dev/null)"
  SERVED="$(openssl s_client -connect "$IP:443" -servername "$ARGOCD_HOST" </dev/null 2>/dev/null | openssl x509 -noout -serial -enddate 2>/dev/null)"
  if [ -z "$ISSUED" ] || [ -z "$SERVED" ]; then
    echo "FAILED: the issued certificate (${ISSUED:-not readable}) or the served one (${SERVED:-no answer from $IP:443}) could not be read"
  else
    printf 'ArgoCD at %s serves:\n%s\n' "$IP" "$SERVED"
    NAMED="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.spec.server.tlsCert.secretRef.name}')"
    HELD=""
    if [ -n "$NAMED" ]; then HELD="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret "$NAMED" -o jsonpath='{.data.tls\.crt}' | openssl base64 -d -A | openssl x509 -noout -serial 2>/dev/null)"; fi
    case "$SERVED" in
      "$ISSUED"*) echo "ok: ArgoCD serves the latest certificate, $ISSUED" ;;
      *) if [ "$HELD" = "$ISSUED" ]; then
           echo "RUN 12.4 again: ArgoCD has not loaded the certificate it names, $ISSUED in the Secret $NAMED"
         else
           echo "RUN 12.5: the latest certificate is $ISSUED"
         fi ;;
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
$ARGOCD_NAMESPACE = "my-namespace"
$ARGOCD_INSTANCE = "argocd-1"
$ARGOCD_HOST = "argocd.k8s.example.com"

$global:LASTEXITCODE = $null
$IP = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.status.externalIP}'
$RC = $LASTEXITCODE
$global:LASTEXITCODE = $null
$CRT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret "${ARGOCD_INSTANCE}-custom-tls" -o jsonpath='{.data.tls\.crt}'
$RC2 = $LASTEXITCODE
$ISSUED = $null; $SRV = $null; $ERR = $null
if ($RC2 -eq 0 -and $CRT) { try { $ISSUED = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($CRT)).SerialNumber } catch { } }
if ($RC -eq 0 -and $IP) {
  $T = [Net.Sockets.TcpClient]::new()
  try {
    if (-not $T.ConnectAsync($IP, 443).Wait(20000)) { throw "no answer from ${IP}:443" }
    $T.ReceiveTimeout = 20000
    $SS = [Net.Security.SslStream]::new($T.GetStream(), $false, { param($o, $c, $ch, $e) $true })
    $SS.AuthenticateAsClient($ARGOCD_HOST)
    $SRV = [Security.Cryptography.X509Certificates.X509Certificate2]::new($SS.RemoteCertificate)
  } catch { $ERR = "$_" } finally { $T.Close() }
}
if ($RC -ne 0 -or -not $IP) {
  "FAILED: no address for the instance $ARGOCD_INSTANCE (see any error above)"
} elseif (-not $ISSUED) {
  "FAILED: no certificate in the Secret ${ARGOCD_INSTANCE}-custom-tls (see any error above)"
} elseif (-not $SRV) {
  if ($ERR) { $ERR }
  "FAILED: the served certificate could not be read from ${IP}:443"
} else {
  "ArgoCD at $IP serves serial=$($SRV.SerialNumber), notAfter=$($SRV.NotAfter)"
  $HELD = $null
  $global:LASTEXITCODE = $null
  $NAMED = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.spec.server.tlsCert.secretRef.name}'
  if ($LASTEXITCODE -eq 0 -and $NAMED) {
    $global:LASTEXITCODE = $null
    $NAMED_CRT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret $NAMED -o jsonpath='{.data.tls\.crt}'
    if ($LASTEXITCODE -eq 0 -and $NAMED_CRT) { try { $HELD = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($NAMED_CRT)).SerialNumber } catch { } }
  }
  if ($SRV.SerialNumber -eq $ISSUED) {
    "ok: ArgoCD serves the latest certificate, serial=$ISSUED"
  } elseif ($HELD -eq $ISSUED) {
    "RUN 12.4 again: ArgoCD has not loaded the certificate it names, serial=$ISSUED in the Secret $NAMED"
  } else {
    "RUN 12.5: the latest certificate is serial=$ISSUED"
  }
}
Remove-Variable CRT -ErrorAction SilentlyContinue
```

</details>

<!-- MEASURED 2026-12-08 end-user run, user acme-e2e (Can edit on the namespace): ok:, no RUN line -->
**Expect:** `ArgoCD at <address> serves` with its `serial=…` and `notAfter=…` (when it ends), then `ok:
ArgoCD serves the latest certificate, serial=…`. After a renewal, until you run 12.5: `RUN 12.5: the latest
certificate is serial=…`.

**If not:**
- `RUN 12.5: …`: run 12.5.
- `RUN 12.4 again: …`: the instance already names a copy of the latest certificate, but ArgoCD's server
  has not loaded it; run 12.4 again (12.5 cannot help: it would name the same copy).
- `FAILED: no address …`: `ARGOCD_INSTANCE` is not the instance's name (step 1), or it is not `Ready` yet.
- `FAILED: no certificate in the Secret …`: 12.2 has not finished; run its last `kubectl` line.
- `FAILED: … could not be read`: your machine cannot reach ArgoCD's address on port 443 (Prerequisites
  table).
- `Forbidden`: your SSO user has no **Namespaces Edit** role on the namespace.

ArgoCD takes a renewed certificate only from a Secret with a new name. Never do any of these: each
was tried, and none made ArgoCD serve the renewed certificate:

- copying the renewed certificate into the Secret the instance already names;
- restarting `argocd-server`, or adding an annotation to the instance: after a renewal in place, the
  Secret `argocd-server-tls` that the server reads still holds the old certificate;
- pointing `secretRef` straight at `<instance>-custom-tls`: cert-manager renews that Secret in
  place, and ArgoCD keeps the old certificate;
- taking `tlsCert` out of the instance and letting cert-manager write `argocd-server-tls`: the
  ArgoCD Service deletes `argocd-server-tls` once `tlsCert` is out (12.6).

The block reads which copy the instance names now, copies the renewed certificate into a new Secret
named as in 12.3, and points the instance at it. As in 12.4, it waits until the instance is `Ready`
and the ArgoCD Service has copied the certificate into `argocd-server-tls`, then until ArgoCD shows the
new certificate twice in a row, and restarts ArgoCD's server once when it shows another one. Only after
the check with your root CA it deletes the copy the instance named before. Set `ARGOCD_HOST` as in 12.2
and `ROOT_CA_FILE` as in 12.1.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
ARGOCD_INSTANCE="argocd-1"
ARGOCD_HOST="argocd.k8s.example.com"
ROOT_CA_FILE="$HOME/root.crt"

vks_probe() {
  OUT="$(openssl s_client -connect "$IP:443" -servername "$ARGOCD_HOST" </dev/null 2>&1)"
  SERVED="$(printf '%s\n' "$OUT" | openssl x509 -noout -serial 2>/dev/null)"
}
case "$(openssl s_client -help 2>&1)" in
  *-no-CAstore*) OSSL=ok ;;
  *) OSSL=old ;;
esac
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif [ "$OSSL" != ok ]; then
  echo "FAILED: this openssl is $(openssl version); it needs OpenSSL 3 or later (Prerequisites); nothing was changed"
elif ! openssl x509 -in "$ROOT_CA_FILE" -noout 2>/dev/null; then
  echo "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was changed"
elif ! OLD="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.spec.server.tlsCert.secretRef.name}')"; then
  echo "FAILED: cannot read the instance $ARGOCD_INSTANCE (see the error above); nothing was changed"
elif [ -z "$OLD" ]; then
  echo "FAILED: the instance $ARGOCD_INSTANCE names no Secret of yours: run 12.3 and 12.4 first; nothing was changed"
elif ! J="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret "${ARGOCD_INSTANCE}-custom-tls" -o json)"; then
  echo "FAILED: cannot read the Secret ${ARGOCD_INSTANCE}-custom-tls (see the error above); nothing was changed"
else
  SERIAL="$(printf '%s\n' "$J" | jq -r '.data["tls.crt"] // ""' | openssl base64 -d -A | openssl x509 -noout -serial 2>/dev/null)"
  NEW="argocd-tls-$(printf '%s\n' "${SERIAL#serial=}" | cut -c1-8 | tr 'A-F' 'a-f')"
  if [ -z "$SERIAL" ] || ! C="$(printf '%s\n' "$J" | jq --arg n "$NEW" 'if (.data["tls.crt"] // "") == "" or (.data["tls.key"] // "") == "" then error("no certificate") else . end | del(.metadata.uid, .metadata.resourceVersion, .metadata.creationTimestamp, .metadata.ownerReferences, .metadata.managedFields, .metadata.annotations, .metadata.labels) | .metadata.name = $n')"; then
    echo "FAILED: the Secret ${ARGOCD_INSTANCE}-custom-tls holds no certificate; nothing was changed"
  elif ! printf '%s\n' "$C" | kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" apply --server-side -f -; then
    echo "FAILED: the copy $NEW was not made (see the error above); nothing else was changed"
  elif ! kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" patch argocd "$ARGOCD_INSTANCE" --type merge -p "spec: {server: {tlsCert: {secretRef: {name: $NEW}}}}"; then
    echo "FAILED: the instance was not changed (see the error above); it still names $OLD"
  else
    GEN="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.metadata.generation}')"
    STATE=""; IP=""; OUT=""; SERVED=""; COPIED=""; RESTART=""; MATCH=""; PREV=""; STALE=""; RC=1; NC=0; MISS=0; SAME=0
    for i in $(seq 60); do
      STATE="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.status.observedGeneration} {.status.phase} {.status.externalIP}')"
      case "$STATE" in
        "$GEN Ready "?*) IP="${STATE#"$GEN Ready "}"; break ;;
      esac
      sleep 10
    done
    if [ -n "$IP" ]; then
      for i in $(seq 60); do
        if ! CRT="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret argocd-server-tls --ignore-not-found -o jsonpath='{.data.tls\.crt}')"; then COPIED=error; break; fi
        if [ "$(printf '%s\n' "$CRT" | openssl base64 -d -A | openssl x509 -noout -serial 2>/dev/null)" = "$SERIAL" ]; then COPIED=yes; break; fi
        sleep 10
      done
    fi
    if [ "$COPIED" = yes ]; then
      for i in $(seq 18); do
        vks_probe
        if [ "$SERVED" = "$SERIAL" ]; then SAME=$((SAME+1)); else SAME=0; fi
        if [ "$SAME" -ge 2 ]; then MATCH=yes; break; fi
        case "$OUT" in *CONNECTED*) NC=0 ;; *"timed out"*) if [ "$i" -gt 6 ]; then NC=3; else NC=$((NC+1)); fi ;; *) if [ "$i" -gt 6 ]; then NC=$((NC+1)); fi ;; esac
        if [ -n "$SERVED" ] && [ "$SERVED" != "$SERIAL" ]; then MISS=$((MISS+1)); PREV="$SERVED"; fi
        if [ "$NC" -ge 3 ] || [ "$MISS" -ge 3 ]; then break; fi
        sleep 10
      done
      if [ "$SAME" -ge 1 ]; then MATCH=yes; fi
    fi
    if [ "$MISS" -ge 3 ] || { [ "$MATCH" = yes ] && [ "$MISS" -ge 1 ]; }; then
      MATCH=""; SAME=0
      echo "restarting ArgoCD's server so that it reads the new certificate"
      if kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete pod -l app.kubernetes.io/name=argocd-server; then
        NC=0
        for i in $(seq 18); do
          sleep 10
          vks_probe
          if [ "$SERVED" = "$SERIAL" ]; then SAME=$((SAME+1)); else SAME=0; fi
          if [ -n "$SERVED" ] && [ "$SERVED" != "$SERIAL" ]; then STALE=yes; PREV="$SERVED"; fi
          if [ "$SAME" -ge 2 ]; then MATCH=yes; break; fi
          case "$OUT" in *CONNECTED*) NC=0 ;; *"timed out"*) NC=3 ;; *) if [ "$i" -gt 6 ]; then NC=$((NC+1)); fi ;; esac
          if [ "$NC" -ge 3 ]; then break; fi
        done
      else
        RESTART=failed
      fi
    fi
    if [ "$SAME" -ge 1 ]; then MATCH=yes; fi
    if [ "$MATCH" = yes ]; then
      OUT="$(openssl s_client -connect "$IP:443" -servername "$ARGOCD_HOST" -verify_hostname "$ARGOCD_HOST" -verify_return_error -no-CApath -no-CAstore -CAfile "$ROOT_CA_FILE" </dev/null 2>&1)"; RC=$?
      SERVED="$(printf '%s\n' "$OUT" | openssl x509 -noout -serial 2>/dev/null)"
    fi
    if [ -z "$IP" ]; then
      echo "NOT YET: $STATE (generation $GEN); $OLD was not deleted; run this block again in a few minutes"
    elif [ "$COPIED" = error ]; then
      echo "FAILED: cannot read the Secret argocd-server-tls (see the error above); $OLD was not deleted"
    elif [ "$COPIED" != yes ]; then
      echo "NOT YET: the ArgoCD Service has not copied the certificate to argocd-server-tls yet; $OLD was not deleted; run this block again"
    elif [ "$RESTART" = failed ]; then
      echo "FAILED: the argocd-server pod was not deleted (see the error above); ArgoCD still serves $PREV; $OLD was not deleted"
    elif [ -n "$STALE" ]; then
      echo "FAILED: ArgoCD at $IP does not serve $SERIAL signed by your root CA yet (it serves $PREV); $OLD was not deleted"
    elif [ "$MATCH" = yes ] && [ "$RC" -eq 0 ] && [ "$SERVED" = "$SERIAL" ]; then
      echo "ok: ArgoCD at https://$IP serves the renewed certificate of $ARGOCD_HOST that your root CA signed, $SERIAL, from the Secret $NEW"
      if [ "$OLD" = "$NEW" ]; then
        echo "nothing to delete: the instance already named $NEW"
      elif ! CUR="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.spec.server.tlsCert.secretRef.name}')" || [ "$CUR" != "$NEW" ]; then
        echo "FAILED: the instance does not name $NEW now (${CUR:-not readable}); $OLD was not deleted"
      else
        case "$OLD" in
          argocd-tls-*) kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete secret "$OLD" --ignore-not-found ;;
          *) echo "kept: $OLD, which this guide did not make; delete it when nothing uses it" ;;
        esac
      fi
    else
      case "$SERVED" in "" | "$SERIAL") printf '%s\n' "$OUT" | grep -i 'error' ;; esac
      echo "FAILED: ArgoCD at $IP does not serve $SERIAL signed by your root CA yet (it serves ${SERVED:-nothing readable}); $OLD was not deleted"
    fi
  fi
fi
unset J C
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$ARGOCD_INSTANCE = "argocd-1"
$ARGOCD_HOST = "argocd.k8s.example.com"
$ROOT_CA_FILE = "$HOME\root.crt"

function vks_probe {
  $script:SRV = $null; $script:SENT = @(); $script:ERRS = $null; $script:ERR = $null; $script:UP = $false; $script:SERVED = $null
  $T = [Net.Sockets.TcpClient]::new()
  try {
    if (-not $T.ConnectAsync($IP, 443).Wait(20000)) { throw "no answer from ${IP}:443" }
    $script:UP = $true
    $T.ReceiveTimeout = 20000
    $SS = [Net.Security.SslStream]::new($T.GetStream(), $false, { param($o, $c, $ch, $e) $script:SRV = [Security.Cryptography.X509Certificates.X509Certificate2]::new($c); $script:SENT = @($ch.ChainElements | ForEach-Object { $_.Certificate }); $script:ERRS = $e; $true })
    $SS.AuthenticateAsClient($ARGOCD_HOST)
  } catch { $script:ERR = "$_" } finally { $T.Close() }
  if ($script:SRV) { $script:SERVED = $script:SRV.SerialNumber }
}
$global:LASTEXITCODE = $null
$OLD = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.spec.server.tlsCert.secretRef.name}'
$RC = $LASTEXITCODE
$J = $null; $S = $null; $SERIAL = ""
if ($RC -eq 0 -and $OLD) {
  $global:LASTEXITCODE = $null
  $J = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret "${ARGOCD_INSTANCE}-custom-tls" -o json
  $RC = $LASTEXITCODE
}
if ($RC -eq 0 -and $J) {
  $S = $J | Out-String | ConvertFrom-Json
  try { $SERIAL = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($S.data.'tls.crt')).SerialNumber } catch { }
}
$ROOT = $null; if (Test-Path -LiteralPath $ROOT_CA_FILE -PathType Leaf) { try { $ROOT = [Security.Cryptography.X509Certificates.X509Certificate2]::new((Resolve-Path -LiteralPath $ROOT_CA_FILE).Path) } catch { } }
if ($RC -ne 0) {
  "FAILED: cannot read the instance $ARGOCD_INSTANCE or the Secret ${ARGOCD_INSTANCE}-custom-tls (see the error above); nothing was changed"
} elseif (-not $OLD) {
  "FAILED: the instance $ARGOCD_INSTANCE names no Secret of yours: run 12.3 and 12.4 first; nothing was changed"
} elseif (-not $SERIAL -or -not $S.data.'tls.key') {
  "FAILED: the Secret ${ARGOCD_INSTANCE}-custom-tls holds no certificate; nothing was changed"
} elseif (-not $ROOT) {
  "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was changed"
} else {
  $N = $SERIAL -replace '^(00)+(?=.)', ''
  $NEW = "argocd-tls-" + $N.Substring(0, [Math]::Min(8, $N.Length)).ToLower()
  foreach ($F in 'uid', 'resourceVersion', 'creationTimestamp', 'ownerReferences', 'managedFields', 'annotations', 'labels') { $S.metadata.PSObject.Properties.Remove($F) }
  $S.metadata.name = $NEW
  $global:LASTEXITCODE = $null
  $S | ConvertTo-Json -Depth 20 | kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE apply --server-side -f -
  if ($LASTEXITCODE -ne 0) {
    "FAILED: the copy $NEW was not made (see the error above); nothing else was changed"
  } else {
    $global:LASTEXITCODE = $null
    kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE patch argocd $ARGOCD_INSTANCE --type merge -p "spec: {server: {tlsCert: {secretRef: {name: $NEW}}}}"
    if ($LASTEXITCODE -ne 0) {
      "FAILED: the instance was not changed (see the error above); it still names $OLD"
    } else {
      $GEN = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.metadata.generation}'
      $STATE = ""; $IP = $null; $COPIED = $null; $RESTART = $null; $MATCH = $false; $OK = $false; $SERVED = $null; $ERR = $null; $UP = $false; $NC = 0; $MISS = 0; $PREV = $null; $STALE = $false; $SAME = 0
      foreach ($i in 1..60) {
        $STATE = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.status.observedGeneration} {.status.phase} {.status.externalIP}'
        if ($STATE -like "$GEN Ready ?*") { $IP = $STATE.Substring("$GEN Ready ".Length); break }
        Start-Sleep -Seconds 10
      }
      if ($IP) {
        foreach ($i in 1..60) {
          $global:LASTEXITCODE = $null
          $TLS_CRT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret argocd-server-tls --ignore-not-found -o jsonpath='{.data.tls\.crt}'
          if ($LASTEXITCODE -ne 0) { $COPIED = 'error'; break }
          $HELD = $null
          if ($TLS_CRT) { try { $HELD = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($TLS_CRT)).SerialNumber } catch { } }
          if ($HELD -eq $SERIAL) { $COPIED = 'yes'; break }
          Start-Sleep -Seconds 10
        }
      }
      if ($COPIED -eq 'yes') {
        foreach ($i in 1..18) {
          vks_probe
          if ($SERVED -eq $SERIAL) { $SAME++ } else { $SAME = 0 }
          if ($SAME -ge 2) { $MATCH = $true; break }
          if ($UP) { $NC = 0 } elseif ($i -gt 6) { $NC++ }
          if ($SERVED -and $SERVED -ne $SERIAL) { $MISS++; $PREV = $SERVED }
          if ($NC -ge 3 -or $MISS -ge 3) { break }
          Start-Sleep -Seconds 10
        }
        if ($SAME -ge 1) { $MATCH = $true }
      }
      if ($MISS -ge 3 -or ($MATCH -and $MISS -ge 1)) {
        $MATCH = $false; $SAME = 0
        "restarting ArgoCD's server so that it reads the new certificate"
        $global:LASTEXITCODE = $null
        kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete pod -l app.kubernetes.io/name=argocd-server
        if ($LASTEXITCODE -ne 0) {
          $RESTART = 'failed'
        } else {
          $NC = 0
          foreach ($i in 1..18) {
            Start-Sleep -Seconds 10
            vks_probe
            if ($SERVED -eq $SERIAL) { $SAME++ } else { $SAME = 0 }
            if ($SERVED -and $SERVED -ne $SERIAL) { $STALE = $true; $PREV = $SERVED }
            if ($SAME -ge 2) { $MATCH = $true; break }
            if ($UP) { $NC = 0 } elseif ($i -gt 6) { $NC++ }
            if ($NC -ge 3) { break }
          }
        }
      }
      if ($SAME -ge 1) { $MATCH = $true }
      if ($MATCH) {
        vks_probe
        $C = [Security.Cryptography.X509Certificates.X509Chain]::new()
        $C.ChainPolicy.RevocationMode = 'NoCheck'
        $C.ChainPolicy.VerificationFlags = 'AllowUnknownCertificateAuthority'
        $C.ChainPolicy.ExtraStore.Add($ROOT) | Out-Null
        foreach ($X in $script:SENT) { $C.ChainPolicy.ExtraStore.Add($X) | Out-Null }
        $OK = $script:SRV -and $SERVED -eq $SERIAL -and $C.Build($script:SRV) -and $C.ChainElements[$C.ChainElements.Count - 1].Certificate.Thumbprint -eq $ROOT.Thumbprint -and -not ($script:ERRS -band [Net.Security.SslPolicyErrors]::RemoteCertificateNameMismatch)
      }
      if (-not $IP) {
        "NOT YET: $STATE (generation $GEN); $OLD was not deleted; run this block again in a few minutes"
      } elseif ($COPIED -eq 'error') {
        "FAILED: cannot read the Secret argocd-server-tls (see the error above); $OLD was not deleted"
      } elseif ($COPIED -ne 'yes') {
        "NOT YET: the ArgoCD Service has not copied the certificate to argocd-server-tls yet; $OLD was not deleted; run this block again"
      } elseif ($RESTART -eq 'failed') {
        "FAILED: the argocd-server pod was not deleted (see the error above); ArgoCD still serves serial=$PREV; $OLD was not deleted"
      } elseif ($STALE) {
        "FAILED: ArgoCD at $IP does not serve serial=$N signed by your root CA yet (it serves serial=$PREV); $OLD was not deleted"
      } elseif ($OK) {
        "ok: ArgoCD at https://$IP serves the renewed certificate of $ARGOCD_HOST that your root CA signed, serial=$N, from the Secret $NEW"
        $global:LASTEXITCODE = $null
        $CUR = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.spec.server.tlsCert.secretRef.name}'
        if ($OLD -eq $NEW) {
          "nothing to delete: the instance already named $NEW"
        } elseif ($LASTEXITCODE -ne 0 -or $CUR -ne $NEW) {
          "FAILED: the instance does not name $NEW now ($CUR); $OLD was not deleted"
        } elseif ($OLD -like 'argocd-tls-*') {
          kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete secret $OLD --ignore-not-found
        } else {
          "kept: $OLD, which this guide did not make; delete it when nothing uses it"
        }
      } else {
        if ($ERR) { $ERR }
        "FAILED: ArgoCD at $IP does not serve serial=$N signed by your root CA yet; $OLD was not deleted"
      }
    }
  }
}
Remove-Variable J, S -ErrorAction SilentlyContinue
```

</details>

**Expect:** `secret/argocd-tls-<8 hex digits> serverside-applied`,
`argocd.argocd-service.vsphere.vmware.com/<instance> patched`, then after up to a few minutes `ok:
ArgoCD at https://<address> serves the renewed certificate of <host name> that your root CA signed,
serial=…, from the Secret argocd-tls-<8 hex digits>` and `secret "argocd-tls-<the earlier 8 hex
digits>" deleted` (newer kubectl: `… deleted from <namespace> namespace`). The 8 hex digits are
the first of the serial number. When ArgoCD's server showed another certificate after the copy, even
once, `restarting ArgoCD's server so that it reads the new certificate` and `pod "argocd-server-…"
deleted` come before the `ok:` line. On a second run with no renewal in between: `patched (no change)`, the same `ok:` line, and `nothing to delete: the
instance already named argocd-tls-…`. 12.4 then prints `ok:` again.

**If not:**
- `MISSING: jq`: install it ([PREREQS.md](PREREQS.md)).
- `FAILED: the instance … names no Secret of yours`: do 12.3 and 12.4 first.
- `FAILED: … holds no certificate`: cert-manager has not finished the renewal; `kubectl
  --kubeconfig <Supervisor kubeconfig> -n <namespace> get certificate <instance>-tls` shows `READY`
  `True` when it has. Then run this block again.
- `NOT YET`: run the block again; still not `Ready` after 15 minutes: `kubectl --kubeconfig
  <Supervisor kubeconfig> -n <namespace> describe argocd <instance>` shows why.
- `FAILED: cannot read the Secret argocd-server-tls` or `FAILED: the argocd-server pod was not deleted`:
  read the error above it, then run the block again.
- `FAILED: ArgoCD at … does not serve … signed by your root CA yet`: running the block again does
  not delete the earlier copy: the instance already names the new copy, so a second run cannot tell
  which copy came before. After `verify error:num=18:self-signed certificate`, or with no error line: ArgoCD's server
  still serves another certificate (num=18: its own): run 12.4, which restarts the server when it has not
  loaded the certificate the instance names; once 12.4 prints `ok:`, delete the copy that this block's
  `FAILED` line named before `was not deleted`: `kubectl --kubeconfig <Supervisor kubeconfig> -n
  <namespace> delete secret <that name>`. After another `verify error` line: as in 12.4
  (`ARGOCD_HOST` or `ROOT_CA_FILE`). After another error line, a connection error: your machine cannot
  reach ArgoCD's address on port 443 (Prerequisites table).
- A run that printed `NOT YET` or `FAILED` named a copy that `was not deleted`, and a later run
  printed `nothing to delete`: that earlier copy is left. Delete it with `kubectl --kubeconfig
  <Supervisor kubeconfig> -n <namespace> delete secret <that name>` once a run has printed `ok:`.
- `kept: …`: the instance named a Secret that 12.3 or this block did not make; delete it yourself
  when nothing else uses it.
- `FAILED: this openssl is …`: install OpenSSL 3 (on macOS as in Prerequisites).
- `Forbidden`: your SSO user has no **Namespaces Edit** role on the namespace.

### 12.6 Go back to ArgoCD's own certificate

Do this to take this guide's certificate out of the instance and delete what step 12 made. ArgoCD then serves
a certificate it makes itself, which no browser trusts: its web page shows a browser warning again, as before
step 12. The block checks with your root CA that ArgoCD serves your certificate now (also after it has ended), then takes `tlsCert` out
of the instance and keeps the instance's other `spec.server` settings. It waits until the Supervisor has
rolled ArgoCD out, and until the ArgoCD Service has deleted the Secret `argocd-server-tls` (this can take
several minutes; 10 minutes at most each). The running `argocd-server` pod keeps serving your certificate
until it is replaced. So the block then checks every 10 seconds; when ArgoCD shows another certificate than
its own three times, or once before its own twice in a row, it deletes that pod once (the ArgoCD Service
owns its Deployment: never `kubectl rollout restart` it), and checks every 10 seconds, for 3 minutes at
most, until the new pod serves ArgoCD's own certificate, one it signed itself, twice in a row. Then it deletes the
Certificate, its Secret `<instance>-custom-tls` and 12.3's copy of the certificate, and the Issuer and its
account Secret when no other Certificate of the namespace uses them. The DNS key's Secret stays: it is the
DNS administrator's. After this block ArgoCD has no Secret `argocd-server-tls`, as
[CD-OCTOPUS.md](CD-OCTOPUS.md) needs. Set `ROOT_CA_FILE` as in 12.1.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
ARGOCD_INSTANCE="argocd-1"
ROOT_CA_FILE="$HOME/root.crt"

vks_served() {
  OUT="$(openssl s_client -connect "$IP:443" -no_check_time -no-CApath -no-CAstore -CAfile "$ROOT_CA_FILE" </dev/null 2>&1)"
  ISSUER="$(printf '%s\n' "$OUT" | openssl x509 -noout -issuer 2>/dev/null)"
  if [ -z "$ISSUER" ]; then
    SERVED=none
  else
    case "$OUT" in
      *"Verify return code: 0 (ok)"*) SERVED=yours ;;
      *"Verify return code: 18 "*) SERVED=own ;;
      *) SERVED=other ;;
    esac
  fi
}
case "$(openssl s_client -help 2>&1)" in
  *-no-CAstore*) OSSL=ok ;;
  *) OSSL=old ;;
esac
OUT=""; ISSUER=""; SERVED=""; IP=""; PATCH=""; TYPE=""
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif [ "$OSSL" != ok ]; then
  echo "FAILED: this openssl is $(openssl version); it needs OpenSSL 3 or later (Prerequisites); nothing was changed"
elif ! openssl x509 -in "$ROOT_CA_FILE" -noout 2>/dev/null; then
  echo "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was changed"
elif ! J="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o json)"; then
  echo "FAILED: cannot read the instance $ARGOCD_INSTANCE (see the error above); nothing was changed"
elif ! KEYS="$(printf '%s\n' "$J" | jq -r '.spec.server // {} | keys | join(" ")')" || ! TLS_SECRET="$(printf '%s\n' "$J" | jq -r '.spec.server.tlsCert.secretRef.name // ""')"; then
  echo "FAILED: cannot read the settings of the instance $ARGOCD_INSTANCE; nothing was changed"
else
  IP="$(printf '%s\n' "$J" | jq -r '.status.externalIP // ""')"
  case " $KEYS " in
    " tlsCert ") TYPE=merge; PATCH='spec: {server: null}' ;;
    *" tlsCert "*) TYPE=json; PATCH='[{op: remove, path: /spec/server/tlsCert}]' ;;
  esac
  if [ -n "$PATCH" ] && [ -n "$IP" ]; then vks_served; fi
  if [ -n "$PATCH" ] && [ "$SERVED" != yours ]; then
    printf '%s\n' "$OUT" | grep -i 'error'
    echo "FAILED: ArgoCD at ${IP:-no address} shows no certificate that $ROOT_CA_FILE signed (${ISSUER:-none}); nothing was changed"
  elif [ -n "$PATCH" ] && ! kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" patch argocd "$ARGOCD_INSTANCE" --type "$TYPE" -p "$PATCH"; then
    echo "FAILED: the instance was not changed (see the error above); nothing was deleted"
  else
    GEN="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.metadata.generation}')"
    STATE=""; IP=""; SERVED=""; GONE=""; HINT=""
    case "$TLS_SECRET" in
      argocd-tls-*) HINT="; the instance named the copy ${TLS_SECRET}: after a run prints ok:, delete it if it is still there" ;;
    esac
    for i in $(seq 60); do
      STATE="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd "$ARGOCD_INSTANCE" -o jsonpath='{.status.observedGeneration} {.status.phase} {.status.externalIP}')"
      case "$STATE" in
        "$GEN Ready "?*) IP="${STATE#"$GEN Ready "}"; break ;;
      esac
      sleep 10
    done
    if [ -n "$IP" ]; then
      for i in $(seq 60); do
        if ! LEFT="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret argocd-server-tls --ignore-not-found -o name)"; then GONE=error; break; fi
        if [ -z "$LEFT" ]; then GONE=yes; break; fi
        sleep 10
      done
    fi
    SAME=0; MISS=0; NC=0; STALE=""; PREV=""
    if [ "$GONE" = yes ]; then
      for i in $(seq 18); do
        vks_served
        if [ "$SERVED" = own ]; then SAME=$((SAME+1)); else SAME=0; fi
        if [ "$SAME" -ge 2 ]; then break; fi
        case "$SERVED" in none) if [ "$i" -gt 6 ]; then NC=$((NC+1)); fi ;; *) NC=0 ;; esac; case "$OUT" in *CONNECTED*) ;; *"timed out"*) NC=3 ;; esac
        case "$SERVED" in yours | other) MISS=$((MISS+1)) ;; esac
        if [ "$NC" -ge 3 ] || [ "$MISS" -ge 3 ]; then break; fi
        sleep 10
      done
    fi
    if [ "$MISS" -ge 3 ] || { [ "$SAME" -ge 1 ] && [ "$MISS" -ge 1 ]; }; then
      SAME=0
      if kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete pod -l app.kubernetes.io/name=argocd-server; then
        NC=0
        for i in $(seq 18); do
          sleep 10
          vks_served
          if [ "$SERVED" = own ]; then SAME=$((SAME+1)); else SAME=0; fi
          case "$SERVED" in yours | other) STALE="$SERVED"; PREV="$ISSUER" ;; esac
          if [ "$SAME" -ge 2 ]; then break; fi
          case "$SERVED" in none) if [ "$i" -gt 6 ]; then NC=$((NC+1)); fi ;; *) NC=0 ;; esac; case "$OUT" in *CONNECTED*) ;; *"timed out"*) NC=3 ;; esac
          if [ "$NC" -ge 3 ]; then break; fi
        done
      else
        SERVED=kept
      fi
    fi
    if [ "$SAME" -eq 1 ]; then
      vks_served
      if [ "$SERVED" = own ]; then SAME=2; fi
    fi
    if [ -n "$STALE" ]; then SERVED="$STALE"; ISSUER="$PREV"; fi
    if [ -z "$IP" ]; then
      echo "NOT YET: $STATE (generation $GEN); step 12's Certificate and Secrets were kept; run this block again in a few minutes$HINT"
    elif [ "$GONE" = error ]; then
      echo "FAILED: cannot read the Secret argocd-server-tls (see the error above); nothing was deleted$HINT"
    elif [ "$GONE" != yes ]; then
      echo "NOT YET: the ArgoCD Service has not removed argocd-server-tls yet; nothing was deleted; run this block again$HINT"
    elif [ "$SERVED" = kept ]; then
      echo "FAILED: the argocd-server pod was not deleted (see the error above); step 12's Certificate and Secrets were kept$HINT"
    elif [ "$SERVED" = yours ]; then
      echo "NOT YET: ArgoCD at $IP still serves a certificate that your root CA signed; step 12's Certificate and Secrets were kept; run this block again$HINT"
    elif [ "$SERVED" = none ]; then
      printf '%s\n' "$OUT" | grep -i 'error'
      echo "FAILED: ArgoCD at $IP shows no certificate; step 12's Certificate and Secrets were kept; run this block again in a minute$HINT"
    elif [ "$SERVED" = own ]; then
      echo "ok: ArgoCD at https://$IP serves its own certificate, $ISSUER"
      if ! CRT="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get secret "${ARGOCD_INSTANCE}-custom-tls" --ignore-not-found -o jsonpath='{.data.tls\.crt}')"; then
        echo "FAILED: cannot read the Secret ${ARGOCD_INSTANCE}-custom-tls (see the error above); step 12's Certificate and Secrets were kept; run this block again$HINT"
      else
        COPY="$(printf '%s\n' "$CRT" | openssl base64 -d -A | openssl x509 -noout -serial 2>/dev/null)"
        if [ -n "$COPY" ]; then COPY="argocd-tls-$(printf '%s\n' "${COPY#serial=}" | cut -c1-8 | tr 'A-F' 'a-f')"; fi
        kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete certificate "${ARGOCD_INSTANCE}-tls" --ignore-not-found
        kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete secret "${ARGOCD_INSTANCE}-custom-tls" --ignore-not-found
        case "$TLS_SECRET" in
          argocd-tls-*) kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete secret "$TLS_SECRET" --ignore-not-found ;;
          "") ;;
          "${ARGOCD_INSTANCE}-custom-tls") ;;
          *) echo "kept: $TLS_SECRET, which this guide did not make; delete it when nothing uses it" ;;
        esac
        if [ -n "$COPY" ] && [ "$COPY" != "$TLS_SECRET" ]; then
          kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete secret "$COPY" --ignore-not-found
        fi
        if ! N="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get certificate -o jsonpath='{.items[*].spec.issuerRef.name}')"; then
          echo "FAILED: cannot list the Certificates; acme-issuer and acme-issuer-account were not removed"
        else
          case " $N " in
            *" acme-issuer "*) echo "kept: acme-issuer and acme-issuer-account, another Certificate uses them" ;;
            *) kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete issuer acme-issuer --ignore-not-found
               kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" delete secret acme-issuer-account --ignore-not-found ;;
          esac
        fi
      fi
    else
      echo "FAILED: ArgoCD at $IP serves a certificate that neither your root CA nor ArgoCD made ($ISSUER); step 12's Certificate and Secrets were kept$HINT"
    fi
  fi
fi
unset J
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$ARGOCD_INSTANCE = "argocd-1"
$ROOT_CA_FILE = "$HOME\root.crt"

function vks_served {
  $script:SERVED = 'none'; $script:ISSUER = $null; $script:ERR = $null; $script:SRV = $null; $script:SENT = @()
  $T = [Net.Sockets.TcpClient]::new()
  try {
    if (-not $T.ConnectAsync($IP, 443).Wait(20000)) { throw "no answer from ${IP}:443" }
    $T.ReceiveTimeout = 20000
    $SS = [Net.Security.SslStream]::new($T.GetStream(), $false, { param($o, $c, $ch, $e) $script:SRV = [Security.Cryptography.X509Certificates.X509Certificate2]::new($c); $script:SENT = @($ch.ChainElements | ForEach-Object { $_.Certificate }); $true })
    $SS.AuthenticateAsClient($IP)
  } catch { $script:ERR = "$_" } finally { $T.Close() }
  if ($script:SRV) {
    $script:ISSUER = $script:SRV.Issuer
    $C = [Security.Cryptography.X509Certificates.X509Chain]::new()
    $C.ChainPolicy.RevocationMode = 'NoCheck'
    $C.ChainPolicy.VerificationFlags = 'AllowUnknownCertificateAuthority, IgnoreNotTimeValid'
    $C.ChainPolicy.ExtraStore.Add($ROOT) | Out-Null
    foreach ($X in $script:SENT) { $C.ChainPolicy.ExtraStore.Add($X) | Out-Null }
    $script:SERVED = 'other'
    if ($C.Build($script:SRV) -and $C.ChainElements[$C.ChainElements.Count - 1].Certificate.Thumbprint -eq $ROOT.Thumbprint) {
      $script:SERVED = 'yours'
    } elseif ($script:SRV.Subject -eq $script:SRV.Issuer) {
      $script:SERVED = 'own'
    }
  }
}
$ROOT = $null; if (Test-Path -LiteralPath $ROOT_CA_FILE -PathType Leaf) { try { $ROOT = [Security.Cryptography.X509Certificates.X509Certificate2]::new((Resolve-Path -LiteralPath $ROOT_CA_FILE).Path) } catch { } }
$global:LASTEXITCODE = $null
$J = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o json
$RC = $LASTEXITCODE
$A = $null; $KEYS = @(); $TLS_SECRET = $null; $IP = $null; $PATCH = $null; $TYPE = $null; $SERVED = $null; $ISSUER = $null; $ERR = $null
if ($RC -eq 0) { try { $A = $J | Out-String | ConvertFrom-Json } catch { } }
if ($A) {
  if ($A.spec.server) { $KEYS = @($A.spec.server.PSObject.Properties.Name) }
  $TLS_SECRET = $A.spec.server.tlsCert.secretRef.name
  $IP = $A.status.externalIP
  if ($KEYS -contains 'tlsCert' -and $KEYS.Count -eq 1) { $TYPE = 'merge'; $PATCH = 'spec: {server: null}' }
  if ($KEYS -contains 'tlsCert' -and $KEYS.Count -gt 1) { $TYPE = 'json'; $PATCH = '[{op: remove, path: /spec/server/tlsCert}]' }
}
if (-not $ROOT) {
  "FAILED: $ROOT_CA_FILE is not a certificate file (PEM); nothing was changed"
} elseif (-not $A) {
  "FAILED: cannot read the instance $ARGOCD_INSTANCE (see the error above); nothing was changed"
} else {
  if ($PATCH -and $IP) { vks_served }
  if ($PATCH -and $SERVED -ne 'yours') {
    if ($ERR) { $ERR }
    "FAILED: ArgoCD at $IP shows no certificate that $ROOT_CA_FILE signed ($ISSUER); nothing was changed"
  } else {
    $global:LASTEXITCODE = 0
    if ($PATCH) { kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE patch argocd $ARGOCD_INSTANCE --type $TYPE -p $PATCH }
    if ($LASTEXITCODE -ne 0) {
      "FAILED: the instance was not changed (see the error above); nothing was deleted"
    } else {
      $GEN = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.metadata.generation}'
      $STATE = ""; $IP = $null; $SERVED = $null; $GONE = $null; $HINT = ""
      if ($TLS_SECRET -like 'argocd-tls-*') { $HINT = "; the instance named the copy ${TLS_SECRET}: after a run prints ok:, delete it if it is still there" }
      foreach ($i in 1..60) {
        $STATE = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd $ARGOCD_INSTANCE -o jsonpath='{.status.observedGeneration} {.status.phase} {.status.externalIP}'
        if ($STATE -like "$GEN Ready ?*") { $IP = $STATE.Substring("$GEN Ready ".Length); break }
        Start-Sleep -Seconds 10
      }
      if ($IP) {
        foreach ($i in 1..60) {
          $global:LASTEXITCODE = $null
          $LEFT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret argocd-server-tls --ignore-not-found -o name
          if ($LASTEXITCODE -ne 0) { $GONE = 'error'; break }
          if (-not $LEFT) { $GONE = 'yes'; break }
          Start-Sleep -Seconds 10
        }
      }
      $SAME = 0; $MISS = 0; $NC = 0; $STALE = $null; $PREV = $null
      if ($GONE -eq 'yes') {
        foreach ($i in 1..18) {
          vks_served
          if ($SERVED -eq 'own') { $SAME++ } else { $SAME = 0 }
          if ($SAME -ge 2) { break }
          if ($SERVED -ne 'none') { $NC = 0 } elseif ($i -gt 6) { $NC++ }
          if ($SERVED -eq 'yours' -or $SERVED -eq 'other') { $MISS++ }
          if ($NC -ge 3 -or $MISS -ge 3) { break }
          Start-Sleep -Seconds 10
        }
      }
      if ($MISS -ge 3 -or ($SAME -ge 1 -and $MISS -ge 1)) {
        $SAME = 0
        $global:LASTEXITCODE = $null
        kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete pod -l app.kubernetes.io/name=argocd-server
        if ($LASTEXITCODE -ne 0) {
          $SERVED = 'kept'
        } else {
          $NC = 0
          foreach ($i in 1..18) {
            Start-Sleep -Seconds 10
            vks_served
            if ($SERVED -eq 'own') { $SAME++ } else { $SAME = 0 }
            if ($SERVED -eq 'yours' -or $SERVED -eq 'other') { $STALE = $SERVED; $PREV = $ISSUER }
            if ($SAME -ge 2) { break }
            if ($SERVED -ne 'none') { $NC = 0 } elseif ($i -gt 6) { $NC++ }
            if ($NC -ge 3) { break }
          }
        }
      }
      if ($SAME -eq 1) {
        vks_served
        if ($SERVED -eq 'own') { $SAME = 2 }
      }
      if ($STALE) { $SERVED = $STALE; $ISSUER = $PREV }
      if (-not $IP) {
        "NOT YET: $STATE (generation $GEN); step 12's Certificate and Secrets were kept; run this block again in a few minutes$HINT"
      } elseif ($GONE -eq 'error') {
        "FAILED: cannot read the Secret argocd-server-tls (see the error above); nothing was deleted$HINT"
      } elseif ($GONE -ne 'yes') {
        "NOT YET: the ArgoCD Service has not removed argocd-server-tls yet; nothing was deleted; run this block again$HINT"
      } elseif ($SERVED -eq 'kept') {
        "FAILED: the argocd-server pod was not deleted (see the error above); step 12's Certificate and Secrets were kept$HINT"
      } elseif ($SERVED -eq 'yours') {
        "NOT YET: ArgoCD at $IP still serves a certificate that your root CA signed; step 12's Certificate and Secrets were kept; run this block again$HINT"
      } elseif ($SERVED -eq 'none') {
        if ($ERR) { $ERR }
        "FAILED: ArgoCD at $IP shows no certificate; step 12's Certificate and Secrets were kept; run this block again in a minute$HINT"
      } elseif ($SERVED -eq 'own') {
        "ok: ArgoCD at https://$IP serves its own certificate, issuer=$ISSUER"
        $global:LASTEXITCODE = $null
        $CRT = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get secret "${ARGOCD_INSTANCE}-custom-tls" --ignore-not-found -o jsonpath='{.data.tls\.crt}'
        if ($LASTEXITCODE -ne 0) {
          "FAILED: cannot read the Secret ${ARGOCD_INSTANCE}-custom-tls (see the error above); step 12's Certificate and Secrets were kept; run this block again$HINT"
        } else {
          $COPY = $null
          if ($CRT) { try { $H = [Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($CRT)).SerialNumber -replace '^(00)+(?=.)', ''; $COPY = "argocd-tls-" + $H.Substring(0, [Math]::Min(8, $H.Length)).ToLower() } catch { } }
          kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete certificate "${ARGOCD_INSTANCE}-tls" --ignore-not-found
          kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete secret "${ARGOCD_INSTANCE}-custom-tls" --ignore-not-found
          if ($TLS_SECRET -like 'argocd-tls-*') {
            kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete secret $TLS_SECRET --ignore-not-found
          } elseif ($TLS_SECRET -and $TLS_SECRET -ne "${ARGOCD_INSTANCE}-custom-tls") {
            "kept: $TLS_SECRET, which this guide did not make; delete it when nothing uses it"
          }
          if ($COPY -and $COPY -ne $TLS_SECRET) { kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete secret $COPY --ignore-not-found }
          $global:LASTEXITCODE = $null
          $N = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get certificate -o jsonpath='{.items[*].spec.issuerRef.name}'
          if ($LASTEXITCODE -ne 0) {
            "FAILED: cannot list the Certificates; acme-issuer and acme-issuer-account were not removed"
          } elseif ("$N" -split ' ' -contains 'acme-issuer') {
            "kept: acme-issuer and acme-issuer-account, another Certificate uses them"
          } else {
            kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete issuer acme-issuer --ignore-not-found
            kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE delete secret acme-issuer-account --ignore-not-found
          }
        }
      } else {
        "FAILED: ArgoCD at $IP serves a certificate that neither your root CA nor ArgoCD made ($ISSUER); step 12's Certificate and Secrets were kept$HINT"
      }
    }
  }
}
Remove-Variable J, A -ErrorAction SilentlyContinue
```

</details>

<!-- MEASURED 2026-12-08 end-user runs, user acme-e2e (Can edit on the namespace): the pod delete was allowed; first run ok, second run the ok: line alone (part D with the earlier two-way check; part E on this text, ArgoCD's own arm, verify code 18). The other arm and an expired certificate from your CA: emulated only (OpenSSL 3.0.16 and 3.5.5 s_server, a Go copy of ArgoCD's certificate). Its parts MEASURED 2026-12-07/08 (lab evidence 2026-12-07-owner-argocd-acme, run10 to run14): the merge patch spec.server.tlsCert: null left server: {} and phase Failed; spec.server: null (tlsCert alone) and the JSON patch remove (with replicas) went Ready; argocd-server-tls deleted; the old pod served the old certificate 10+ minutes; a pod delete brought issuer O=Argo CD within 20 s -->
<!-- STUB ONLY (tier B, 2026-12-08): the wait until argocd-server-tls is gone, and the name of 12.3's copy worked out from <instance>-custom-tls, were tested against a kubectl stub, not on the lab -->
**Expect:** `argocd.argocd-service.vsphere.vmware.com/<instance> patched`, then, after up to several minutes,
`pod "argocd-server-…" deleted` (newer kubectl: `… deleted from <namespace> namespace`), then within a minute
`ok: ArgoCD at https://<address> serves its own certificate, issuer=O=Argo CD`, then
`certificate.cert-manager.io "<instance>-tls" deleted`, `secret "<instance>-custom-tls" deleted`,
`secret "argocd-tls-<8 hex digits>" deleted`, `issuer.cert-manager.io "acme-issuer" deleted` and
`secret "acme-issuer-account" deleted`. A run after `NOT YET` prints the same lines without `patched` (and
without `pod … deleted` when ArgoCD already serves its own certificate). On a second run: the `ok:` line alone. The browser warns on
ArgoCD's page again: ArgoCD's own certificate is self-signed.

**If not:**
- `MISSING: jq`: install it ([PREREQS.md](PREREQS.md)).
- `FAILED: cannot read the instance`: read the error above it; `NotFound`: `ARGOCD_INSTANCE` is not
  the instance's name (step 1).
- `FAILED: ArgoCD at … shows no certificate that … signed`, with nothing changed: `ROOT_CA_FILE` is not
  the root of your ACME CA (set it as in 12.1), or, after an error line, your machine cannot reach
  ArgoCD's address on port 443 (Prerequisites table).
- `NOT YET: … (generation …)`: run the block again; still not `Ready` after 15 minutes: `kubectl
  --kubeconfig <Supervisor kubeconfig> -n <namespace> describe argocd <instance>` shows why.
- `NOT YET: the ArgoCD Service has not removed argocd-server-tls yet`: run the block again in a few
  minutes.
- `FAILED: cannot read the Secret …`: read the error above it, then run the block again.
- `NOT YET: ArgoCD at … still serves a certificate that your root CA signed`: run the block again: it
  deletes the pod again when ArgoCD still shows that certificate.
- `FAILED: the argocd-server pod was not deleted`: read the error above it, then run the block again.
- `FAILED: ArgoCD at … shows no certificate`: the new pod does not answer yet, or your machine cannot reach
  ArgoCD's address on port 443 (Prerequisites table).
- `FAILED: ArgoCD at … serves a certificate that neither your root CA nor ArgoCD made`: step 12's Certificate
  and Secrets were kept. Right after `patched`: something other than ArgoCD answers at that address: `kubectl
  --kubeconfig <Supervisor kubeconfig> -n <namespace> describe argocd <instance>` shows why. On a later run:
  `ROOT_CA_FILE` is not the root of your ACME CA: set it as in 12.1, then run the block again.
- A `NOT YET` or `FAILED` line that ends `the instance named the copy argocd-tls-…: after a run prints ok:,
  delete it if it is still there`: a later run no longer sees that name (the instance names no copy any
  more), and deletes only the copy named after the certificate in `<instance>-custom-tls`. Once a run has
  printed `ok:`, `kubectl --kubeconfig <Supervisor kubeconfig> -n <namespace> get secret <that name>`;
  when it is still listed, `kubectl --kubeconfig <Supervisor kubeconfig> -n <namespace> delete secret
  <that name>`. An earlier copy that 12.5 left: `kubectl --kubeconfig <Supervisor kubeconfig> -n
  <namespace> get secret` lists it as `argocd-tls-…`; delete it the same way.
- `kept: acme-issuer …`: another Certificate of the namespace uses the Issuer; delete it first if
  you no longer need it, then run this block again.
- `kept: <name>, which this guide did not make`: the instance named a Secret of yours; delete it
  when nothing uses it.
- `FAILED: cannot list the Certificates`: read the error above it, then run the block again.
- `FAILED: this openssl is …`: install OpenSSL 3 (on macOS as in Prerequisites).
- `Forbidden`: your SSO user has no **Namespaces Edit** role on the namespace.

## References

**Official Broadcom documentation (VCF 9.1), Argo CD and cert-manager documentation for this guide**

- [Supervisor Services: how to find and install them](https://github.com/vsphere-tmm/Supervisor-Services/blob/main/README.md) (the `legacy` manifest)
- [Add a Supervisor Service to vCenter](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-supervisor-services-with-vsphere-iaas-control-plane/supervisor-service-life-cycle-management-and-consumption/add-a-vsphere-services-to-vcenter-server.html)
- [Install a Supervisor Service on a Supervisor](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-supervisor-services-with-vsphere-iaas-control-plane/supervisor-service-life-cycle-management-and-consumption/install-a-supervisor-service-on-supervisors.html)
- [Deploy an Argo CD Instance on a Supervisor without VCF Automation](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/using-argo-cd-service/deploying-and-managing-an-argo-cd-instance-as-a-supervisor-service/deploy-and-argo-cd-instance-on-a-supervisor-without-vcf-automation.html)
- [Approach 1: Add and Manage a vSphere Namespace in an Argo CD Instance on Supervisor Service by Using kubectl](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/using-argo-cd-service/deploying-and-managing-an-argo-cd-instance-as-a-supervisor-service/register-a-vsphere-namespace-as-a-target-cluster-in-argo-cd-supervisor-service/approach-1-add-and-manage-a-vsphere-namespace-in-an-argo-cd-instance-on-supervisor-service/manage-a-vsphere-namespace-in-an-argo-cd-instance-on-supervisor-service-using-kubect.html)
- [Workflow for Provisioning VKS Clusters Using kubectl](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/managing-vsphere-kuberenetes-service-clusters-and-workloads/provisioning-tkg-service-clusters/workflow-for-provisioning-tkg-clusters-using-kubectl.html) (Kubernetes releases, VM classes, storage classes)
- [Register and Manage VKS Clusters in an Argo CD Instance on Supervisor Service by Using kubectl](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/using-argo-cd-service/deploying-and-managing-an-argo-cd-instance-as-a-supervisor-service/registering-and-managing-vks-clusters-in-argo-cd-supervisor-service/create-a-cluster-by-argocd.html)
- Argo CD 3.5: [Getting Started: Sync (Deploy) The Application](https://argo-cd.readthedocs.io/en/release-3.5/getting_started/#7-sync-deploy-the-application), [TLS configuration](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/tls/), [Declarative Setup](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/declarative-setup/), [Helm](https://argo-cd.readthedocs.io/en/release-3.5/user-guide/helm/), [Automated Sync Policy](https://argo-cd.readthedocs.io/en/release-3.5/user-guide/auto_sync/), [App Deletion](https://argo-cd.readthedocs.io/en/release-3.5/user-guide/app_deletion/)
- [Argo CD Service API](https://developer.broadcom.com/xapis/argocd-service-api/latest/api-docs.html) (the `ArgoCD` and `ManagedEntity` fields)
- [Argo CD: upgrading 3.4 to 3.5](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/upgrading/3.4-3.5/) (step 10.4)
- [Add a New Version to a Supervisor Service](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-supervisor-services-with-vsphere-iaas-control-plane/supervisor-service-life-cycle-management-and-consumption/add-a-new-version-to-a-vsphere-service.html) (step 10.2)
- [Upgrade a Supervisor Service to a Newer Version](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-supervisor-services-with-vsphere-iaas-control-plane/supervisor-service-life-cycle-management-and-consumption/upgrade-a-supervisor-service-to-a-new-version.html) (step 10.2)
- [ArgoCD Service 1.3.0 release notes](https://github.com/vsphere-tmm/Supervisor-Services/blob/main/argocd-service/release-notes-v1.3.0.md) (step 10: instances below ArgoCD 3.4 move to 3.4 first)
- [Uninstall a Supervisor Service from a Supervisor](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-supervisor-services-with-vsphere-iaas-control-plane/supervisor-service-life-cycle-management-and-consumption/uninstall-a-supervisor-service-version-from-a-supervisor.html)
- [Delete a Supervisor Service](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-supervisor-services-with-vsphere-iaas-control-plane/supervisor-service-life-cycle-management-and-consumption/delete-a-vsphere-service.html)
- cert-manager (step 12): [ACME](https://cert-manager.io/docs/configuration/acme/) (`caBundle`, solver `selector.dnsZones`), [RFC-2136](https://cert-manager.io/docs/configuration/acme/dns01/rfc2136/), [Certificate resource](https://cert-manager.io/docs/usage/certificate/)

Back to [README](../README.md).
