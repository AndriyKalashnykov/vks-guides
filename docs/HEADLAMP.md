# Headlamp: a web console for a VKS cluster

Headlamp is a web page for looking at and changing what runs in a Kubernetes cluster: workloads,
their logs, configuration, events, a map of how objects connect. This installs Broadcom's Headlamp
add-on (a component Broadcom packages for VKS clusters and installs from the Supervisor; Ecosystem
tier: Broadcom supports its packaging and upgrades; [what add-ons are](ADDONS.md)) in a VKS cluster,
logs in with the token of your own SSO user, and, if you choose, gives people accounts with only the
rights they need.

Headlamp has no users of its own. Whoever opens it pastes a token (a long string that works as a
login to the cluster), and Headlamp then acts with exactly that token's rights: someone with a
read-only token can look, not change.

## Prerequisites

- a VKS cluster ([CLUSTER.md](CLUSTER.md)) and its administrator kubeconfig
  ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig));
- the [VCF CLI](VCF.md) with the context `SUPERVISOR_CONTEXT` ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md)),
  and the edit or owner role on the cluster's vSphere Namespace;
- [kubectl](KUBECTL.md), [jq and openssl](PREREQS.md);
- for the Kubescape plugin only (steps 11.2 and 12): [Helm](HELM.md);
- a VKS cluster with the workers in the table below.

**The VKS cluster to make.** Choose the row with everything you will install and make the cluster
with that many workers ([CLUSTER.md](CLUSTER.md)), or add workers to a running cluster ([CLUSTER.md
step 10](CLUSTER.md#10-resize-the-cluster-optional)). Every row needs one control-plane node of
`best-effort-medium` ([CLUSTER.md step 2](CLUSTER.md#2-choose-a-name-and-the-values)). Broadcom
says not to use a small or xsmall class for workers that run apps, and to use a guaranteed class
for production ([KB
446139](https://knowledge.broadcom.com/external/article/446139/guest-cluster-deployment-via-the-local-c.html)).

| Headlamp with | workers (`best-effort-medium`, 2 CPUs, 8 GB) |
|---|---|
| nothing else (steps 1 to 9) | 1 |
| one of Contour (step 10), the Prometheus plugin (step 11.1) or the Kubescape plugin (step 11.2) | 1 |
| two or all three of them | 2 |

Measured on a VKS 3.8 cluster with `best-effort-small` workers, as the CPU and memory each part
asks Kubernetes to keep for it (a worker with 2 CPUs has about 1.9 to hand out): VKS's own pods 0.9
CPU on the first worker; Headlamp and cert-manager 0.13 CPU (0.23 while step 9 restarts Headlamp);
Contour, Prometheus and Kubescape about 0.4 CPU each, and 0.8, 0.7 and 2 GB of memory.
`best-effort-medium` has more memory but the same 2 CPUs, so CPU sets the count: two of the three
on one worker ask for 92 to 95% of its CPU, which leaves about 0.1 CPU for anything else.

The connections this guide needs, for a firewall (all TCP, besides DNS; for a registry, also
the hosts in [Registry hosts](PREREQS.md#registry-hosts-for-a-firewall)):

| from | to | port | for |
|---|---|---|---|
| your machine (laptop or jump box) | the Supervisor's address | 443 | the VCF CLI (steps 1, 2, 9 to 12) |
| your machine (laptop or jump box) | the VKS cluster's API address (in its kubeconfig) | 6443 | kubectl (all steps) |
| the cluster's nodes | `projects.packages.broadcom.com`, or your own copy of it ([ADDONS.md](ADDONS.md)) | 443 | the add-ons: Headlamp, cert-manager, and Contour and Prometheus if you use them |
| each person's browser, and your machine | Headlamp's address (step 2), or your DNS name for it with Contour (step 10) | 443 | Headlamp |
| your browser | vCenter (the vSphere Client) | 443 | Headlamp's address (step 4) |

Only for the Kubescape plugin (step 11):

| from | to | port | for |
|---|---|---|---|
| Headlamp, in the cluster | `artifacthub.io`, `github.com`, `release-assets.githubusercontent.com` | 443 | downloading the plugin when Headlamp starts |
| your machine (laptop or jump box) | `kubescape.github.io`, `github.com`, `release-assets.githubusercontent.com` | 443 | Kubescape's Helm chart |
| the cluster's nodes | `quay.io` | 443 | Kubescape's images |
| Kubescape, in the cluster | `github.com`, `release-assets.githubusercontent.com` | 443 | its scan rules, at every scan |
| Kubescape, in the cluster | `grype.anchore.io` | 443 | its vulnerability database |

## 1. Choose the Headlamp release (cluster administrator)

Run this first: step 2 needs the name of a Headlamp release, and this lists the ones your Supervisor
offers. The block first makes your Supervisor login (`SUPERVISOR_CONTEXT` from SUPERVISOR-LOGIN.md) the active
one for the VCF CLI and in its kubeconfig file, and that stays after the block. It changes nothing
else. Copy the release you choose for step 2.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
  printf '%s\n' "$VCF_USE"
  echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
else
  vcf addon available-releases list --addon-name headlamp
fi
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
  $VCF_USE
  "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
} else {
  vcf addon available-releases list --addon-name headlamp
}
```

**Expect:** rows with `ADDON-RELEASE-NAME`, among them
`headlamp.kubernetes.vmware.com.0.45.0-vmware.2-vks.1`.

**If not:**
- No `0.45.0` row: VKS on the Supervisor is older than 3.8. Release `0.42.0` does not support
  Kubernetes v1.37; use it only on a cluster with v1.33 to v1.36.
- `Unable to read password from terminal` (Windows: `The handle is invalid`): [renew the Supervisor
  login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login) and run this again.

## 2. Install cert-manager and Headlamp (cluster administrator)

Run this once, after step 1, to install Headlamp in the cluster. Headlamp's add-on gets its HTTPS
certificate from cert-manager, another add-on, so this installs cert-manager first when the cluster
does not have it. It makes your Supervisor login the active one for the VCF CLI and in its
kubeconfig file, as step 1 does (that stays), and reads the cluster with its administrator
kubeconfig (the file kubectl reads to reach the cluster), `~/.kube/<cluster>.kubeconfig`. Headlamp
takes one address from the Supervisor's load-balancer range. The block waits until Headlamp runs,
then shows its address; run it again and it skips what is already installed. Next: step 3. Set
`VSPHERE_NAMESPACE` to the cluster's vSphere Namespace, `VKS_CLUSTER` to the cluster's name, and
`HEADLAMP_RELEASE` to the release from step 1.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
HEADLAMP_RELEASE="headlamp.kubernetes.vmware.com.0.45.0-vmware.2-vks.1"
SUPERVISOR_CONTEXT="supervisor"

VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
  printf '%s\n' "$VCF_USE"
  echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
else
  if ! command -v jq >/dev/null 2>&1; then
    echo "MISSING: jq (PREREQS.md)"
  elif ! L="$(vcf addon install list --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" -o json)"; then
    echo "FAILED: the VCF CLI (see the error above)"
  else
    OK=1
    if [ "$(printf '%s' "$L" | jq '[.[]? | select(.addonName == "cert-manager")] | length')" = 1 ]; then
      echo "cert-manager: already installed"
    elif ! command -v kubectl >/dev/null 2>&1; then
      echo "MISSING: kubectl (KUBECTL.md)"
      OK=""
    elif ! C="$(kubectl --kubeconfig "$VKS_KUBECONFIG" get crd certificates.cert-manager.io -o name 2>&1)" \
         && ! printf '%s\n' "$C" | grep -qF '"certificates.cert-manager.io" not found'; then
      printf '%s\n' "$C"
      echo "FAILED: cannot read the cluster (see the error above)"
      OK=""
    elif ! printf '%s\n' "$C" | grep -qF '"certificates.cert-manager.io" not found'; then
      echo "STOPPED: this cluster has a cert-manager that is not the add-on; this guide does not cover it"
      OK=""
    else
      vcf addon install create cert-manager --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" -y || OK=""
    fi
    if [ -z "$OK" ]; then
      echo "FAILED: no cert-manager add-on (see above)"
    elif [ "$(printf '%s' "$L" | jq '[.[]? | select(.addonName == "headlamp")] | length')" = 1 ]; then
      echo "headlamp: already installed"
    elif ! vcf addon install create headlamp --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" \
           --addon-release-name "$HEADLAMP_RELEASE" -y; then
      echo "FAILED: the headlamp add-on (see the error above)"
    else
      D=""
      for i in $(seq 120); do
        D="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get deployment headlamp -o name 2>/dev/null)"
        if [ -n "$D" ]; then break; fi
        sleep 5
      done
      if [ -z "$D" ]; then
        echo "FAILED: Headlamp did not reach the cluster in 10 minutes"
      elif kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp wait --for=condition=Available deployment/headlamp --timeout=10m; then
        kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get pods,service
      else
        echo "FAILED: Headlamp did not start in 10 minutes"
      fi
    fi
  fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$HEADLAMP_RELEASE = "headlamp.kubernetes.vmware.com.0.45.0-vmware.2-vks.1"
$SUPERVISOR_CONTEXT = "supervisor"

$VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
  $VCF_USE
  "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
} else {
  $global:LASTEXITCODE = $null
  $L = vcf addon install list --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE -o json | Out-String
  if ($LASTEXITCODE -ne 0) {
    "FAILED: the VCF CLI (see the error above)"
  } else {
    $A = @(ConvertFrom-Json $L | ForEach-Object { $_ } | ForEach-Object { $_.addonName })
    $OK = $true
    if ($A -contains 'cert-manager') {
      "cert-manager: already installed"
    } elseif (-not (Get-Command kubectl -ErrorAction SilentlyContinue)) {
      "MISSING: kubectl (KUBECTL.md)"
      $OK = $false
    } elseif ($($C = (kubectl --kubeconfig $VKS_KUBECONFIG get crd certificates.cert-manager.io -o name 2>&1 | ForEach-Object { "$_" }) -join "`n"; $LASTEXITCODE -ne 0) -and $C -notmatch '"certificates\.cert-manager\.io" not found') {
      $C
      "FAILED: cannot read the cluster (see the error above)"
      $OK = $false
    } elseif ($LASTEXITCODE -eq 0) {
      "STOPPED: this cluster has a cert-manager that is not the add-on; this guide does not cover it"
      $OK = $false
    } else {
      vcf addon install create cert-manager --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE -y
      $OK = $LASTEXITCODE -eq 0
    }
    if (-not $OK) {
      "FAILED: no cert-manager add-on (see above)"
    } elseif ($A -contains 'headlamp') {
      "headlamp: already installed"
    } else {
      vcf addon install create headlamp --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE --addon-release-name $HEADLAMP_RELEASE -y
      if ($LASTEXITCODE -ne 0) {
        "FAILED: the headlamp add-on (see the error above)"
      } else {
        $D = $null
        foreach ($i in 1..120) {
          $D = kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get deployment headlamp -o name 2>$null
          if ($D) { break }
          Start-Sleep -Seconds 5
        }
        if (-not $D) {
          "FAILED: Headlamp did not reach the cluster in 10 minutes"
        } else {
          kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp wait --for=condition=Available deployment/headlamp --timeout=10m
          if ($LASTEXITCODE -eq 0) { kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get pods,service } else { "FAILED: Headlamp did not start in 10 minutes" }
        }
      }
    }
  }
}
```

</details>

**Expect:** `Addon 'cert-manager' is being installed in the cluster …`, `Addon 'headlamp' is being
installed in the cluster …`, `deployment.apps/headlamp condition met`, then the pod
`headlamp-…` `1/1 Running` and the service `headlamp` of type `LoadBalancer` with an
`EXTERNAL-IP` (Headlamp's address) and port `443`. About two minutes in all.

**If not:**
- `MISSING: kubectl`: install it ([KUBECTL.md](KUBECTL.md)), then run the block again; nothing was
  installed.
- `FAILED: cannot read the cluster`: kubectl could not read the VKS cluster; the error above says
  why (`Unauthorized`: [get its kubeconfig again](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig)).
  Nothing was installed.
- `STOPPED: … not the add-on`: someone installed cert-manager another way; use another cluster.
- `FAILED: Headlamp did not reach the cluster` or `did not start`: `vcf addon install list
  --cluster-name <cluster> -n <namespace>`: when its `READY` column says `False`, `vcf addon
  install get headlamp --cluster-name <cluster> -n <namespace>` says why. `Expected to find kind
  'cert-manager.io/v1/Issuer'`: cert-manager was not ready yet; the add-on retries by itself within
  minutes.
- `FAILED: … add-on` with `Forbidden`: you need the edit or owner role on the vSphere Namespace.
- `FAILED: the VCF CLI`: [renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login).
- `EXTERNAL-IP` stays `<pending>`: the Supervisor has no free load balancer address. With the
  Foundation Load Balancer, the vSphere Client shows its range (not which addresses are free):
  **Supervisor Management** → **Supervisors** → your Supervisor → **Configure** → **Supervisor** →
  **Network** → **Load Balancer** → **Virtual Server Network** → **VIEW DETAILS** → **Virtual IP
  Address Range(s)**. With NSX or Avi, the range is in that load balancer's own settings.

## 3. Check what the add-on set up (cluster administrator)

Run this once after the install, before you give anyone Headlamp's address: it checks that
Headlamp passes a request without a login to the cluster, which refuses it, and shows two powerful
settings the add-on made (explained below the block), so you know what to protect. It changes
nothing. The block prints Headlamp's address, the two settings, and the answer to a request
without a token, which must be a refusal. Next: step 4. Set `VKS_CLUSTER` to the cluster's name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif ! IP="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get service headlamp -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"; then
  echo "FAILED: cannot read Headlamp's service (see the error above)"
elif ! NAME="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get secret headlamp-tls-cert -o jsonpath='{.metadata.annotations.cert-manager\.io/alt-names}')" || [ -z "$NAME" ]; then
  echo "FAILED: cannot read Headlamp's certificate headlamp-tls-cert (see the error above)"
elif ! B="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get secret headlamp-tls-cert -o jsonpath='{.data.ca\.crt}')" || [ -z "$B" ] \
     || ! PEM="$(printf '%s' "$B" | base64 -d)" || [ -z "$PEM" ]; then
  echo "FAILED: no ca.crt read from Headlamp's certificate headlamp-tls-cert (see the error above, if any)"
else
  NAME="${NAME%%,*}"
  CA="$(mktemp)"
  printf '%s\n' "$PEM" > "$CA"
  echo "address: https://${IP:-none}/"
  echo "pod security of namespace headlamp: $(kubectl --kubeconfig "$VKS_KUBECONFIG" get namespace headlamp -o jsonpath='{.metadata.labels.pod-security\.kubernetes\.io/enforce}')"
  if ! CRB="$(kubectl --kubeconfig "$VKS_KUBECONFIG" get clusterrolebindings -o json)" || ! HAS="$(printf '%s\n' "$CRB" | jq -er '[.items[] | select(any(.subjects[]?; .kind == "ServiceAccount" and .namespace == "headlamp" and .name == "headlamp")) | .roleRef.name] | join(", ")')"; then
    echo "FAILED: cannot read the cluster role bindings (see the error above)"
  else
    echo "Headlamp's own account has: $HAS"
  fi
  echo "a request without a token: HTTP $(curl -s -o /dev/null -w '%{http_code}' --connect-timeout 10 --max-time 20 --cacert "$CA" --resolve "${NAME}:443:${IP}" "https://${NAME}/clusters/${VKS_CLUSTER}/api/v1/namespaces/kube-system/secrets")"
  rm -f "$CA"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

$global:LASTEXITCODE = $null
$IP = kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get service headlamp -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
if ($LASTEXITCODE -ne 0) {
  "FAILED: cannot read Headlamp's service (see the error above)"
} else {
  $global:LASTEXITCODE = $null
  $RAWS = kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get secret headlamp-tls-cert -o json
  $S = $null
  if ($LASTEXITCODE -eq 0) { try { $S = ($RAWS -join "`n") | ConvertFrom-Json -ErrorAction Stop } catch { "$_" } }
  $CAB = $null
  if ($S.data.'ca.crt') { try { $CAB = [Convert]::FromBase64String($S.data.'ca.crt') } catch { "$_" } }
  if (-not $S.metadata.annotations.'cert-manager.io/alt-names') {
    "FAILED: cannot read Headlamp's certificate headlamp-tls-cert (see the error above)"
  } elseif (-not $CAB) {
    "FAILED: no ca.crt read from Headlamp's certificate headlamp-tls-cert (see the error above, if any)"
  } else {
    $CA = [IO.Path]::GetTempFileName()
    [IO.File]::WriteAllBytes($CA, $CAB)
    $NAME = $S.metadata.annotations.'cert-manager.io/alt-names'.Split(',')[0]
    "address: https://$IP/"
    "pod security of namespace headlamp: $(kubectl --kubeconfig $VKS_KUBECONFIG get namespace headlamp -o jsonpath='{.metadata.labels.pod-security\.kubernetes\.io/enforce}')"
    $global:LASTEXITCODE = $null
    $RAW = kubectl --kubeconfig $VKS_KUBECONFIG get clusterrolebindings -o json
    $B = $null
    if ($LASTEXITCODE -eq 0) { try { $B = ($RAW -join "`n") | ConvertFrom-Json -ErrorAction Stop } catch { "$_" } }
    if ($null -ne $B.items) {
      "Headlamp's own account has: $((@($B.items | Where-Object { @($_.subjects | Where-Object { $_.kind -eq 'ServiceAccount' -and $_.namespace -eq 'headlamp' -and $_.name -eq 'headlamp' }).Count -gt 0 } | ForEach-Object { $_.roleRef.name })) -join ', ')"
    } else {
      "FAILED: cannot read the cluster role bindings (see the error above)"
    }
    $H = if ((curl.exe -s -o NUL -D - --suppress-connect-headers --connect-timeout 10 --max-time 20 --ssl-no-revoke --cacert $CA --resolve "${NAME}:443:${IP}" "https://$NAME/clusters/$VKS_CLUSTER/api/v1/namespaces/kube-system/secrets" | Out-String) -match '(?s).*HTTP/\S+ (\d{3})') { $Matches[1] } else { '000' }
    "a request without a token: HTTP $H"
    Remove-Item -Force $CA
  }
}
```

</details>

**Expect:** `address: https://<the EXTERNAL-IP>/`, `pod security of namespace headlamp:
privileged`, `Headlamp's own account has: cluster-admin`, and `a request without a token: HTTP
403`: the cluster refused it as `system:anonymous`.

**If not:** `HTTP 200` on the last line: Headlamp answers without a login; remove it (step 12) and
tell Broadcom support. `HTTP 000`: this machine does not reach the address; the people who will
use Headlamp need that address too. `FAILED: cannot read the cluster role bindings`: the error above
says why (`Unauthorized`: [get its kubeconfig again](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig)).
`FAILED: cannot read Headlamp's certificate`: cert-manager has not issued it yet; run this again in a
minute. `FAILED: no ca.crt read`: the error above says why; with no error above, the certificate's
issuer wrote no `ca.crt` (the add-on's own issuer does); its `issuerRef` shows in
`kubectl --kubeconfig <the VKS kubeconfig> -n headlamp get certificates -o yaml`.

**The two settings:**

- Headlamp's own account (the ServiceAccount `headlamp`: a Kubernetes login for a program, not a
  person) has the cluster's administrator role, `cluster-admin`. Headlamp does not use it for what
  people see and do: it uses the token each person pastes (step 7).
- Its namespace `headlamp` (a namespace inside the VKS cluster, not a vSphere Namespace) runs
  without pod security limits (`privileged`).

Anyone who may create pods or tokens in the namespace `headlamp` can use that account and so
controls the cluster. Give no one but cluster administrators rights in `headlamp`: these are
Kubernetes role bindings in the cluster, not vCenter permissions.

## 4. Check Headlamp's certificate and send its address (cluster administrator)

A vCenter user who can browse the vSphere Namespace in the vSphere Client sees Headlamp's address
there: **Supervisor Management** → **Namespaces** → your vSphere Namespace → **Resources** →
**SERVICES** → **Network** → **Services**. Click **»** next to each Load Balancer named after your
cluster (`<cluster>-…`): the one whose labels include `service.name: headlamp` is Headlamp's, and
its **External IP** is the address.

![Network Service of the vSphere Namespace: the Load Balancer with label service.name: headlamp and its External IP](img/headlamp/00-vsphere-client-address.png)

Run this before you send Headlamp's address to the people who will use it: their browser will warn
about Headlamp's certificate, because it is self-signed, which no browser trusts. The block prints
the same address as the vSphere Client (`open https://<address>/`) and compares the certificate
the address shows with the one in the cluster, so the fingerprint it prints lets them check that
the warning is only about that. It changes nothing. It needs the cluster's kubeconfig, so the
administrator runs it and sends the address and the fingerprint to each person who will use
Headlamp; they do step 5. Set `VKS_CLUSTER` to the cluster's name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

IP="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get service headlamp -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
WANT="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get secret headlamp-tls-cert -o jsonpath='{.data.tls\.crt}' | base64 -d | openssl x509 -noout -fingerprint -sha256 2>/dev/null | cut -d= -f2)"
GOT="$(openssl s_client -connect "${IP}:443" </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256 2>/dev/null | cut -d= -f2)"
if [ -z "$IP" ] || [ -z "$WANT" ]; then
  echo "FAILED: cannot read Headlamp's address or certificate from the cluster (see the error above)"
elif [ -z "$GOT" ]; then
  echo "FAILED: https://${IP}/ does not answer from this machine"
elif [ "$WANT" = "$GOT" ]; then
  echo "open https://${IP}/"
  echo "its certificate's SHA-256 fingerprint: $WANT (the same as in the cluster)"
else
  echo "DIFFERENT: https://${IP}/ shows $GOT, the cluster's certificate is $WANT. Do not log in."
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

function Fingerprint([byte[]]$Der) { (([Security.Cryptography.SHA256]::Create().ComputeHash($Der) | ForEach-Object { $_.ToString('X2') }) -join ':') }
$IP = kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get service headlamp -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
$CRT = kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get secret headlamp-tls-cert -o jsonpath='{.data.tls\.crt}'
$WANT = $null; $GOT = $null
if ($CRT) { $WANT = Fingerprint ([Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String($CRT))).RawData }
if ($IP) {
  try {
    $TCP = [Net.Sockets.TcpClient]::new($IP, 443)
    $SSL = [Net.Security.SslStream]::new($TCP.GetStream(), $false, { $true })
    $SSL.AuthenticateAsClient($IP)
    $GOT = Fingerprint $SSL.RemoteCertificate.GetRawCertData()
    $SSL.Dispose(); $TCP.Dispose()
  } catch { $_.Exception.Message }
}
if (-not $IP -or -not $WANT) {
  "FAILED: cannot read Headlamp's address or certificate from the cluster (see the error above)"
} elseif (-not $GOT) {
  "FAILED: https://$IP/ does not answer from this machine"
} elseif ($WANT -eq $GOT) {
  "open https://$IP/"
  "its certificate's SHA-256 fingerprint: $WANT (the same as in the cluster)"
} else {
  "DIFFERENT: https://$IP/ shows $GOT, the cluster's certificate is $WANT. Do not log in."
}
```

</details>

**Expect:** `open https://<address>/` and `its certificate's SHA-256 fingerprint: <fingerprint> (the
same as in the cluster)`.

**If not:** `DIFFERENT: …`: something between you and the cluster shows another certificate; do
not log in, and tell your network team. `does not answer`: this machine does not reach the
address.

## 5. Open Headlamp in the browser (each person)

Open the address from step 4 in the browser. Headlamp's certificate is self-signed (step 4), and no
browser trusts it until you accept it, so the first visit warns that the connection is not private:

<img src="img/headlamp/01-cert-warning.png" width="600" alt="Chrome warns: Your connection is not private, NET::ERR_CERT_AUTHORITY_INVALID">

Check the fingerprint: click **Not secure** left of the address, then the certificate details; the
SHA-256 fingerprint must be the one from step 4. Then click **Advanced** and **Proceed to …
(unsafe)**:

<img src="img/headlamp/02-cert-warning-advanced.png" width="600" alt="Advanced shows: Proceed to 192.168.101.148 (unsafe)">

The browser may ask again later, and does when the certificate changes (step 9).

## 6. Log in with your own SSO user

Everyone with a vCenter SSO login to the cluster pastes that login's token into Headlamp; Headlamp
then has exactly that user's rights. You hold **Can edit** or **Owner** (Prerequisites), so you use
6.1, and skip steps 1 and 2 of [ADMIN-GRANT-ACCESS.md, "The person's own SSO
account"](ADMIN-GRANT-ACCESS.md#the-persons-own-sso-account). People with narrower rights from that section use
6.2: send them steps 5, 6.2 and 7, with the address and the fingerprint from step 4, and the name
of their namespace (ADMIN-GRANT-ACCESS.md step 2); they need kubectl and jq (PREREQS.md).

First log in to the cluster with your SSO user, as in
[USER-LOGIN.md](USER-LOGIN.md#2-log-in-with-the-vcf-cli) step 2 (VCF CLI) or its optional kubectl
vSphere plugin steps, so that `~/.kube/<cluster>-<SSO_USER>.kubeconfig` holds the login. Set `SSO_USER`
in the blocks below to the name that login used, letter for letter as in that login.
The token works only for this cluster and ends 10 hours after that login; the length cannot be
changed, and the block prints when it ends.

### 6.1 As the cluster administrator

A user with **Can edit** or **Owner** on the vSphere Namespace (for example
`administrator@vsphere.local`, through the group Administrators) is an administrator of every
cluster in it. Anyone who holds that user's token can change and delete anything in the cluster,
through Headlamp and its plugins (step 11) or with kubectl, until it ends; nobody can end it sooner,
and logging out of Headlamp does not end it. The token is printed on your screen and pasted into the
browser: anyone who sees or copies it, or uses that browser before you log out of Headlamp, has it.
For daily work, make yourself a `view` or `edit` account in step 8 and give its token a short
`DAYS`.

Run this when you want to open Headlamp as yourself, after the SSO login above: Headlamp needs your
login's token, and this prints it for step 7, with a warning first when that user is an
administrator. It reads the token from `~/.kube/<cluster>-<SSO_USER>.kubeconfig` and changes
nothing; run it again to print the token again while the login lasts. Set `VKS_CLUSTER` to the
cluster's name and `SSO_USER` to your SSO user name, as above.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
SSO_USER="alice@vsphere.local"
VKS_USER_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}-${SSO_USER}.kubeconfig"
case "$SSO_USER" in */*|*\\*|*:*) SSO_USER_OK="" ;; *@*) SSO_USER_OK="yes" ;; *) SSO_USER_OK="" ;; esac
T="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" config view --raw --minify -o jsonpath='{.users[0].user.token}' 2>/dev/null)"
C="$(printf '%s' "$T" | jq -Rr 'split(".")[1] | gsub("-"; "+") | gsub("_"; "/") | . + ("=" * ((4 - length % 4) % 4)) | @base64d | fromjson | select(.exp|type=="number") | "\(.exp|floor) \([.aud] | flatten | map(select(type=="string" and startswith("vmware-tes:vc:vns:k8s:"))) | .[0] // "")"' 2>/dev/null)"
E="${C%% *}"
AUD="${C#* }"
ALL="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" auth can-i '*' '*' -A 2>/dev/null)"
if [ -z "$SSO_USER_OK" ]; then
  printf '%s\n' "STOPPED: SSO_USER is the full SSO user name, such as alice@vsphere.local: $SSO_USER"
elif ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif [ -z "$T" ] || [ -z "$E" ]; then
  echo "FAILED: no SSO login for ${VKS_CLUSTER} in ${VKS_USER_KUBECONFIG}; log in first (USER-LOGIN.md)"
elif [ "$E" -le "$(date +%s)" ]; then
  echo "ENDED: that login has ended; log in again (USER-LOGIN.md)"
elif [ "${AUD#vmware-tes:vc:vns:k8s:}" = "$AUD" ] || [ -z "${AUD#vmware-tes:vc:vns:k8s:}" ]; then
  echo "FAILED: this login is for the Supervisor, not ${VKS_CLUSTER}; log in to the cluster again (USER-LOGIN.md)"
elif [ "$ALL" != yes ] && [ "${ALL#no}" = "$ALL" ]; then
  echo "FAILED: the cluster did not answer with this login (${ALL:-no answer}); kubectl --kubeconfig ${VKS_USER_KUBECONFIG} get pods shows why"
else
  END="$(printf '%s' "$E" | jq -r 'tonumber | todate')"
  U="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" auth whoami -o jsonpath='{.status.userInfo.username}')"
  if [ "$ALL" = yes ]; then
    echo "WARNING: ${U} is an administrator of the whole cluster. Until the token ends (${END}),"
    echo "anyone who holds it, Headlamp and its plugins included, can change and delete anything in the cluster."
    echo "Logging out of Headlamp does not end it, and nobody can end it sooner."
  fi
  echo "token for ${U}:"
  echo "$T"
  echo "it ends: ${END}"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$SSO_USER = "alice@vsphere.local"
$VKS_USER_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}-${SSO_USER}.kubeconfig"
$T = kubectl --kubeconfig $VKS_USER_KUBECONFIG config view --raw --minify -o jsonpath='{.users[0].user.token}' 2>$null
$E = $null; $AUD = ""
if ($T) { try { $P = $T.Split('.')[1].Replace('-', '+').Replace('_', '/'); $P += '=' * ((4 - $P.Length % 4) % 4); $J = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($P)) | ConvertFrom-Json; if ($J.exp -is [int] -or $J.exp -is [long] -or $J.exp -is [decimal] -or $J.exp -is [double]) { $E = $J.exp }; $AUD = "$(@($J.aud) | Where-Object { "$_".StartsWith('vmware-tes:vc:vns:k8s:') } | Select-Object -First 1)" } catch { } }
$ALL = "$(kubectl --kubeconfig $VKS_USER_KUBECONFIG auth can-i '*' '*' -A 2>$null)"
if ($SSO_USER -notmatch '^[^/\\:]*@[^/\\:]*\z') {
  "STOPPED: SSO_USER is the full SSO user name, such as alice@vsphere.local: ${SSO_USER}"
} elseif (-not $T -or -not $E) {
  "FAILED: no SSO login for $VKS_CLUSTER in $VKS_USER_KUBECONFIG; log in first (USER-LOGIN.md)"
} elseif ($E -le [DateTimeOffset]::UtcNow.ToUnixTimeSeconds()) {
  "ENDED: that login has ended; log in again (USER-LOGIN.md)"
} elseif (-not $AUD.StartsWith('vmware-tes:vc:vns:k8s:') -or $AUD.Length -le 'vmware-tes:vc:vns:k8s:'.Length) {
  "FAILED: this login is for the Supervisor, not $VKS_CLUSTER; log in to the cluster again (USER-LOGIN.md)"
} elseif ($ALL -ne 'yes' -and -not $ALL.StartsWith('no')) {
  "FAILED: the cluster did not answer with this login ($(if ($ALL) { $ALL } else { 'no answer' })); kubectl --kubeconfig $VKS_USER_KUBECONFIG get pods shows why"
} else {
  $END = [DateTimeOffset]::FromUnixTimeSeconds($E).UtcDateTime.ToString('yyyy-MM-ddTHH:mm:ssZ')
  $U = kubectl --kubeconfig $VKS_USER_KUBECONFIG auth whoami -o jsonpath='{.status.userInfo.username}'
  if ($ALL -eq 'yes') {
    "WARNING: $U is an administrator of the whole cluster. Until the token ends ($END),"
    "anyone who holds it, Headlamp and its plugins included, can change and delete anything in the cluster."
    "Logging out of Headlamp does not end it, and nobody can end it sooner."
  }
  "token for ${U}:"
  $T
  "it ends: $END"
}
```

</details>

**Expect:** for an administrator, the three `WARNING:` lines; then `token for sso:<user>@<domain>:`,
the token, and `it ends:` 10 hours after the login (UTC). Paste it in step 7, then clear the
terminal; log out of Headlamp when you are done.

**If not:**
- `STOPPED: SSO_USER is …`: set `SSO_USER` to the full name with `@` and the domain, as in your login
  (USER-LOGIN.md step 2).
- `FAILED: this login is for the Supervisor …`: the file's current login is the Supervisor's; log in
  to the cluster again (USER-LOGIN.md step 2).
- `FAILED: the cluster did not answer …`: the command it names shows why.
- `FAILED: no SSO login …`: check that `SSO_USER` is letter for letter as in your login (USER-LOGIN.md
  step 2), then run that login again. A login through an external identity provider
  (ADMIN-GRANT-ACCESS-IDP.md, `vcf pinniped-auth`) keeps no token in the file: use step 8.
- `ENDED: …`: run the login in USER-LOGIN.md again.

### 6.2 As a person with narrower rights (they run it)

Someone who got rights on the cluster through [ADMIN-GRANT-ACCESS.md, "The person's own SSO
account"](ADMIN-GRANT-ACCESS.md#the-persons-own-sso-account) uses this block. Headlamp then has exactly that
user's rights. The token ends 10 hours after the login; nobody can end it sooner, only take the
user's rights away (ADMIN-GRANT-ACCESS.md). This block stops for an administrator: use 6.1.

Run this when you want to open Headlamp, after the SSO login above: Headlamp needs your login's
token, and this prints it for step 7. It reads the token from
`~/.kube/<cluster>-<SSO_USER>.kubeconfig` and changes nothing; run it again to print the token
again while the login lasts. It also checks your rights in the namespace your cluster administrator
gave you, and says when Headlamp needs that namespace's name (step 7). Set `VKS_CLUSTER` to the
cluster's name, `SSO_USER` to your SSO user name, as in step 6, and `VKS_CLUSTER_NAMESPACE` to the
namespace your administrator sent you.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
SSO_USER="alice@vsphere.local"
VKS_CLUSTER_NAMESPACE="team-a"
VKS_USER_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}-${SSO_USER}.kubeconfig"
case "$SSO_USER" in */*|*\\*|*:*) SSO_USER_OK="" ;; *@*) SSO_USER_OK="yes" ;; *) SSO_USER_OK="" ;; esac
T="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" config view --raw --minify -o jsonpath='{.users[0].user.token}' 2>/dev/null)"
C="$(printf '%s' "$T" | jq -Rr 'split(".")[1] | gsub("-"; "+") | gsub("_"; "/") | . + ("=" * ((4 - length % 4) % 4)) | @base64d | fromjson | select(.exp|type=="number") | "\(.exp|floor) \([.aud] | flatten | map(select(type=="string" and startswith("vmware-tes:vc:vns:k8s:"))) | .[0] // "")"' 2>/dev/null)"
E="${C%% *}"
AUD="${C#* }"
ALL="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" auth can-i '*' '*' -A 2>/dev/null)"
NSL="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" auth can-i list namespaces 2>/dev/null)"
if printf '%s' "$VKS_CLUSTER_NAMESPACE" | grep -qxE '[a-z0-9]([-a-z0-9]*[a-z0-9])?'; then
  POD="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" -n "$VKS_CLUSTER_NAMESPACE" auth can-i list pods 2>/dev/null)"
else
  POD=bad
fi
if [ -z "$SSO_USER_OK" ]; then
  printf '%s\n' "STOPPED: SSO_USER is the full SSO user name, such as alice@vsphere.local: $SSO_USER"
elif [ "$POD" = bad ]; then
  printf '%s\n' "STOPPED: VKS_CLUSTER_NAMESPACE is the namespace your cluster administrator sent you (a-z, 0-9, -): $VKS_CLUSTER_NAMESPACE"
elif ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif [ -z "$T" ] || [ -z "$E" ]; then
  echo "FAILED: no SSO login for ${VKS_CLUSTER} in ${VKS_USER_KUBECONFIG}; log in first (USER-LOGIN.md)"
elif [ "$E" -le "$(date +%s)" ]; then
  echo "ENDED: that login has ended; log in again (USER-LOGIN.md)"
elif [ "${AUD#vmware-tes:vc:vns:k8s:}" = "$AUD" ] || [ -z "${AUD#vmware-tes:vc:vns:k8s:}" ]; then
  echo "FAILED: this login is for the Supervisor, not ${VKS_CLUSTER}; log in to the cluster again (USER-LOGIN.md)"
elif [ "$ALL" != yes ] && [ "${ALL#no}" = "$ALL" ]; then
  echo "FAILED: the cluster did not answer with this login (${ALL:-no answer}); kubectl --kubeconfig ${VKS_USER_KUBECONFIG} get pods shows why"
elif [ "$ALL" = yes ]; then
  echo "STOPPED: this SSO user is an administrator of the cluster; use step 6.1"
else
  U="$(kubectl --kubeconfig "$VKS_USER_KUBECONFIG" auth whoami -o jsonpath='{.status.userInfo.username}')"
  if [ "${POD#no}" != "$POD" ]; then
    echo "WARNING: ${U} has no rights in namespace ${VKS_CLUSTER_NAMESPACE}; Headlamp will show nothing there. Check VKS_CLUSTER_NAMESPACE, or ask your cluster administrator for ADMIN-GRANT-ACCESS.md step 2"
  elif [ "${NSL#no}" != "$NSL" ]; then
    echo "NOTE: in Headlamp, add ${VKS_CLUSTER_NAMESPACE} under Settings > Cluster > Allowed namespaces (step 7)"
  fi
  echo "token for ${U}:"
  echo "$T"
  echo "it ends: $(printf '%s' "$E" | jq -r 'tonumber | todate')"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$SSO_USER = "alice@vsphere.local"
$VKS_CLUSTER_NAMESPACE = "team-a"
$VKS_USER_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}-${SSO_USER}.kubeconfig"
$T = kubectl --kubeconfig $VKS_USER_KUBECONFIG config view --raw --minify -o jsonpath='{.users[0].user.token}' 2>$null
$E = $null; $AUD = ""
if ($T) { try { $P = $T.Split('.')[1].Replace('-', '+').Replace('_', '/'); $P += '=' * ((4 - $P.Length % 4) % 4); $J = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($P)) | ConvertFrom-Json; if ($J.exp -is [int] -or $J.exp -is [long] -or $J.exp -is [decimal] -or $J.exp -is [double]) { $E = $J.exp }; $AUD = "$(@($J.aud) | Where-Object { "$_".StartsWith('vmware-tes:vc:vns:k8s:') } | Select-Object -First 1)" } catch { } }
$ALL = "$(kubectl --kubeconfig $VKS_USER_KUBECONFIG auth can-i '*' '*' -A 2>$null)"
$NSL = "$(kubectl --kubeconfig $VKS_USER_KUBECONFIG auth can-i list namespaces 2>$null)"
$POD = if ($VKS_CLUSTER_NAMESPACE -cmatch '^[a-z0-9]([-a-z0-9]*[a-z0-9])?\z') { "$(kubectl --kubeconfig $VKS_USER_KUBECONFIG -n $VKS_CLUSTER_NAMESPACE auth can-i list pods 2>$null)" } else { 'bad' }
if ($SSO_USER -notmatch '^[^/\\:]*@[^/\\:]*\z') {
  "STOPPED: SSO_USER is the full SSO user name, such as alice@vsphere.local: ${SSO_USER}"
} elseif ($POD -eq 'bad') {
  "STOPPED: VKS_CLUSTER_NAMESPACE is the namespace your cluster administrator sent you (a-z, 0-9, -): ${VKS_CLUSTER_NAMESPACE}"
} elseif (-not $T -or -not $E) {
  "FAILED: no SSO login for $VKS_CLUSTER in $VKS_USER_KUBECONFIG; log in first (USER-LOGIN.md)"
} elseif ($E -le [DateTimeOffset]::UtcNow.ToUnixTimeSeconds()) {
  "ENDED: that login has ended; log in again (USER-LOGIN.md)"
} elseif (-not $AUD.StartsWith('vmware-tes:vc:vns:k8s:') -or $AUD.Length -le 'vmware-tes:vc:vns:k8s:'.Length) {
  "FAILED: this login is for the Supervisor, not $VKS_CLUSTER; log in to the cluster again (USER-LOGIN.md)"
} elseif ($ALL -ne 'yes' -and -not $ALL.StartsWith('no')) {
  "FAILED: the cluster did not answer with this login ($(if ($ALL) { $ALL } else { 'no answer' })); kubectl --kubeconfig $VKS_USER_KUBECONFIG get pods shows why"
} elseif ($ALL -eq 'yes') {
  "STOPPED: this SSO user is an administrator of the cluster; use step 6.1"
} else {
  $U = kubectl --kubeconfig $VKS_USER_KUBECONFIG auth whoami -o jsonpath='{.status.userInfo.username}'
  if ($POD.StartsWith('no')) {
    "WARNING: $U has no rights in namespace ${VKS_CLUSTER_NAMESPACE}; Headlamp will show nothing there. Check VKS_CLUSTER_NAMESPACE, or ask your cluster administrator for ADMIN-GRANT-ACCESS.md step 2"
  } elseif ($NSL.StartsWith('no')) {
    "NOTE: in Headlamp, add $VKS_CLUSTER_NAMESPACE under Settings > Cluster > Allowed namespaces (step 7)"
  }
  "token for ${U}:"
  $T
  "it ends: $([DateTimeOffset]::FromUnixTimeSeconds($E).UtcDateTime.ToString('yyyy-MM-ddTHH:mm:ssZ'))"
}
```

</details>

**Expect:** `NOTE: in Headlamp, add <namespace> under Settings > Cluster > Allowed namespaces`
when your login cannot list namespaces (do that in step 7), then `token for sso:<user>@<domain>:`,
the token, and `it ends:` 10 hours after the login (UTC). Paste it in step 7, then clear the
terminal.

**If not:**
- `STOPPED: this SSO user is an administrator …`: use step 6.1.
- The `STOPPED: SSO_USER is …`, `FAILED: …` and `ENDED: …` lines: as in step 6.1.
- `WARNING: … has no rights in namespace …`: check `VKS_CLUSTER_NAMESPACE` (the name your administrator
  sent you); if it is right, the administrator has not given you rights yet: send them the name in
  that line for ADMIN-GRANT-ACCESS.md step 2. Headlamp would show you nothing until then.
- `STOPPED: VKS_CLUSTER_NAMESPACE is …`: set it to your namespace's name.

## 7. Log in to Headlamp with the token (each person, administrator included)

Paste the token into **ID token** and click **Authenticate**:

![Headlamp's login page: ID token and Authenticate](img/headlamp/03-login.png)

The person icon at the top right shows who you are logged in as, and logs you out:

![The account menu: Log out: lab-tester, hl-c1](img/headlamp/04-logged-in-as.png)

**If step 6.2 printed a `NOTE`** (you may work in one namespace, such as `team-a`, and Headlamp
cannot list the others): tell Headlamp its name once, in **Settings** (the gear at the top right) →
**Cluster** → **Allowed namespaces**: type the name and click **+**. Headlamp then offers it under
**Namespaces** and shows what is in it. Headlamp keeps this in this browser, for this cluster, and
for everyone who opens this cluster's Headlamp in it (an administrator who logs in there afterwards
sees only that namespace too): remove the name there to see every namespace again. In another
browser, set it again. The **Overview** page still shows *You don't have permissions to view this
resource* for the cluster's summary; its **Events** list shows your namespace. Lists in another
namespace show *No data to be shown*, not **No permissions**.

![Cluster Settings: Allowed namespaces with headlamp-demo](img/headlamp/16-allowed-namespaces.png)

Pick the namespace in **Namespaces** at the top right of any list, such as **Workloads → Pods**;
the **Map** has its own **Namespaces** box. Headlamp remembers the choice in this browser:

![The Namespaces list with headlamp-demo ticked](img/headlamp/05-namespaces-dropdown.png)

What an `edit` account sees and can do in its namespace:

| | |
|---|---|
| ![Deployments: hello in headlamp-demo, 2/2 pods](img/headlamp/06-deployments.png) | **Workloads → Deployments**: the namespace's deployments |
| ![Scale Replicas: desired 3](img/headlamp/07-scale.png) | the **Scale** button on a deployment |
| ![Replicas: Desired 3, Ready 3](img/headlamp/08-scaled.png) | the result |
| ![Review Changes: team: a added](img/headlamp/09-edit-review.png) | **Edit** (pencil), then **Review Changes** before **Save & Apply** |
| ![Create / Apply with a ConfigMap](img/headlamp/10-create.png) | **Create** (bottom left): paste YAML, **Apply** |
| ![ConfigMap: hello-settings](img/headlamp/11-created.png) | the new object |
| ![Delete item: hello-settings](img/headlamp/12-delete.png) | **Delete** (bin) asks first |
| ![Secrets in kube-system: Error: No permissions](img/headlamp/13-refused.png) | outside its namespace: **No permissions** (with **Allowed namespaces** set: *No data to be shown*) |
| ![Map: deployment hello, its ReplicaSets and pods](img/headlamp/14-map.png) | **Map**: how the objects connect |

Headlamp shows its own text in the browser's language; **Settings** (gear) → **General** →
**Language** changes it.

**If not:**
- `Unauthorized` or back at the login page: the token has ended or its account was deleted; log in
  with SSO again (step 6), or ask for a new token (step 8.2).
- The Namespaces list is empty: add your namespace under **Allowed namespaces**, as above (an
  account from step 8.1 can list namespaces and does not need this).

## 8. Give a person or team an account and a token (optional, cluster administrator)

For someone who does not log in with their own SSO user (step 6), or for an administrator who
wants a login with fewer rights (step 6.1). The person then opens Headlamp
(step 5) and logs in with the token (step 7).

### 8.1 Make an account for each person or team

Headlamp has no users; you make a Kubernetes account (a ServiceAccount) per person or team, with
the least rights they need, and a token for it in step 8.2. Pick one row:

| `ROLE` | `ACCESS_NAMESPACE` | they see | they can change |
|---|---|---|---|
| `view` | empty | workloads, configuration and events in every namespace | nothing |
| `view` | a namespace | that namespace | nothing |
| `edit` | a namespace | that namespace, Secrets included | create, edit, scale and delete there |

`view` sees no Secrets (stored passwords and keys); none of the three sees nodes or access rules
(who may do what). `edit` can also act as any ServiceAccount of its namespace, so the block refuses
the namespace `headlamp` and the cluster's system namespaces. An account limited to one namespace
also gets the right to list the namespaces' names (role `headlamp-namespace-lister`), so that
Headlamp's namespace list works; it sees nothing inside the other namespaces. Give no account made
here `admin` or `cluster-admin` (an administrator logs in as in step 6.1).

Run this once for each person or team who will use Headlamp without their own SSO login, and for
yourself when you want a login with fewer rights than your SSO user (step 6.1). It makes the account
in Headlamp's namespace `headlamp` and gives it the rights of the row you picked, through a binding
(it gives an account a role, as a permission does on a vCenter object). For one namespace it creates
that namespace if it is missing, and lets the account list the namespaces' names. Then it prints
what the account may and may not do. Run it again and it changes nothing. Next: its token (step
8.2). Set `VKS_CLUSTER` to the cluster's name, `ACCOUNT` to the person's or team's name (a-z, 0-9,
-), `ROLE` to `view` or `edit`, and `ACCESS_NAMESPACE` to a namespace inside the VKS cluster, not a
vSphere Namespace (it is not listed under Supervisor Management → Namespaces), or empty for every
namespace (view only).

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
ACCOUNT="team-a"
ROLE="edit"
ACCESS_NAMESPACE="team-a"

A="system:serviceaccount:headlamp:${ACCOUNT}"
case "$ROLE/$ACCESS_NAMESPACE" in
  view/|view/?*|edit/?*) OK=1 ;;
  *) OK="" ;;
esac
case "$ACCOUNT/$ACCESS_NAMESPACE" in
  headlamp/*|*/headlamp|*/kube-*|*/tkg-system|*/vmware-system-*|*/tanzu-system-*|*/kubescape|*/cert-manager) OK="" ;;
esac
if [ -z "$OK" ]; then
  echo "STOPPED: ROLE must be view or edit, edit needs ACCESS_NAMESPACE, and neither may be headlamp or a system namespace"
elif ! kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp create serviceaccount "$ACCOUNT" --dry-run=client -o yaml | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f -; then
  echo "FAILED: the account (see the error above)"
elif [ -z "$ACCESS_NAMESPACE" ]; then
  kubectl --kubeconfig "$VKS_KUBECONFIG" create clusterrolebinding "headlamp-${ACCOUNT}" --clusterrole=view --serviceaccount="headlamp:${ACCOUNT}" --dry-run=client -o yaml | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f -
  echo "may read pods everywhere: $(kubectl --kubeconfig "$VKS_KUBECONFIG" auth can-i list pods -A --as="$A")"
  echo "may read secrets: $(kubectl --kubeconfig "$VKS_KUBECONFIG" auth can-i list secrets -A --as="$A")"
  echo "may change anything: $(kubectl --kubeconfig "$VKS_KUBECONFIG" auth can-i update deployments -A --as="$A")"
else
  kubectl --kubeconfig "$VKS_KUBECONFIG" create namespace "$ACCESS_NAMESPACE" --dry-run=client -o yaml | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f -
  kubectl --kubeconfig "$VKS_KUBECONFIG" create clusterrole headlamp-namespace-lister --verb=get,list,watch --resource=namespaces --dry-run=client -o yaml | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f - >/dev/null
  kubectl --kubeconfig "$VKS_KUBECONFIG" create clusterrolebinding "headlamp-${ACCOUNT}-namespaces" --clusterrole=headlamp-namespace-lister --serviceaccount="headlamp:${ACCOUNT}" --dry-run=client -o yaml | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f -
  kubectl --kubeconfig "$VKS_KUBECONFIG" -n "$ACCESS_NAMESPACE" create rolebinding "headlamp-${ACCOUNT}" --clusterrole="$ROLE" --serviceaccount="headlamp:${ACCOUNT}" --dry-run=client -o yaml | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f -
  echo "may read pods in ${ACCESS_NAMESPACE}: $(kubectl --kubeconfig "$VKS_KUBECONFIG" -n "$ACCESS_NAMESPACE" auth can-i list pods --as="$A")"
  echo "may change deployments in ${ACCESS_NAMESPACE}: $(kubectl --kubeconfig "$VKS_KUBECONFIG" -n "$ACCESS_NAMESPACE" auth can-i update deployments --as="$A")"
  echo "may read pods in other namespaces: $(kubectl --kubeconfig "$VKS_KUBECONFIG" -n kube-system auth can-i list pods --as="$A")"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$ACCOUNT = "team-a"                                  # the person's or team's name: a-z, 0-9, -
$ROLE = "edit"                                       # view or edit
$ACCESS_NAMESPACE = "team-a"                         # empty: every namespace (view only)

$A = "system:serviceaccount:headlamp:$ACCOUNT"
function Apply-Yaml { $input | kubectl --kubeconfig $VKS_KUBECONFIG apply -f - }
if (-not (($ROLE -eq 'view') -or ($ROLE -eq 'edit' -and $ACCESS_NAMESPACE)) -or $ACCOUNT -eq 'headlamp' -or
    $ACCESS_NAMESPACE -match '^(headlamp|kube-.*|tkg-system|vmware-system-.*|tanzu-system-.*|kubescape|cert-manager)$') {
  "STOPPED: ROLE must be view or edit, edit needs ACCESS_NAMESPACE, and neither may be headlamp or a system namespace"
} else {
  kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp create serviceaccount $ACCOUNT --dry-run=client -o yaml | Apply-Yaml
  if ($LASTEXITCODE -ne 0) {
    "FAILED: the account (see the error above)"
  } elseif (-not $ACCESS_NAMESPACE) {
    kubectl --kubeconfig $VKS_KUBECONFIG create clusterrolebinding "headlamp-$ACCOUNT" --clusterrole=view "--serviceaccount=headlamp:$ACCOUNT" --dry-run=client -o yaml | Apply-Yaml
    "may read pods everywhere: $(kubectl --kubeconfig $VKS_KUBECONFIG auth can-i list pods -A "--as=$A")"
    "may read secrets: $(kubectl --kubeconfig $VKS_KUBECONFIG auth can-i list secrets -A "--as=$A")"
    "may change anything: $(kubectl --kubeconfig $VKS_KUBECONFIG auth can-i update deployments -A "--as=$A")"
  } else {
    kubectl --kubeconfig $VKS_KUBECONFIG create namespace $ACCESS_NAMESPACE --dry-run=client -o yaml | Apply-Yaml
    kubectl --kubeconfig $VKS_KUBECONFIG create clusterrole headlamp-namespace-lister --verb=get,list,watch --resource=namespaces --dry-run=client -o yaml | Apply-Yaml | Out-Null
    kubectl --kubeconfig $VKS_KUBECONFIG create clusterrolebinding "headlamp-$ACCOUNT-namespaces" --clusterrole=headlamp-namespace-lister "--serviceaccount=headlamp:$ACCOUNT" --dry-run=client -o yaml | Apply-Yaml
    kubectl --kubeconfig $VKS_KUBECONFIG -n $ACCESS_NAMESPACE create rolebinding "headlamp-$ACCOUNT" "--clusterrole=$ROLE" "--serviceaccount=headlamp:$ACCOUNT" --dry-run=client -o yaml | Apply-Yaml
    "may read pods in ${ACCESS_NAMESPACE}: $(kubectl --kubeconfig $VKS_KUBECONFIG -n $ACCESS_NAMESPACE auth can-i list pods "--as=$A")"
    "may change deployments in ${ACCESS_NAMESPACE}: $(kubectl --kubeconfig $VKS_KUBECONFIG -n $ACCESS_NAMESPACE auth can-i update deployments "--as=$A")"
    "may read pods in other namespaces: $(kubectl --kubeconfig $VKS_KUBECONFIG -n kube-system auth can-i list pods "--as=$A")"
  }
}
```

</details>

**Expect:** `serviceaccount/team-a created`, the bindings `created`, and for a namespace that did
not exist yet `namespace/team-a created` (all `unchanged` on a second run; a namespace you did not
expect means a typo). For `edit` in `team-a`: `may read pods in team-a: yes`, `may change
deployments in team-a: yes`, `may read pods in other namespaces: no`. For `view` everywhere: `yes`,
`no`, `no`.

**If not:** `STOPPED: …`: fix the three values at the top. A `yes` where you expect `no`: the
account has another binding; `kubectl --kubeconfig <the VKS kubeconfig> get
rolebindings,clusterrolebindings -A -o wide | grep headlamp:<account>` lists them.

**What it makes:** the ServiceAccount `ACCOUNT` in the namespace `headlamp`. With
`ACCESS_NAMESPACE` empty, the cluster-wide ClusterRoleBinding `headlamp-<ACCOUNT>` (the Cluster…
forms apply to the whole cluster). Otherwise `ACCESS_NAMESPACE` if it is missing, the cluster-wide
ClusterRole `headlamp-namespace-lister` and ClusterRoleBinding `headlamp-<ACCOUNT>-namespaces`,
and the RoleBinding `headlamp-<ACCOUNT>` in `ACCESS_NAMESPACE`.

### 8.2 Make a token and give it to the person

Run this after step 8.1, and again before each token ends: the person pastes the token into Headlamp
to log in (step 7). This makes a token for the account, valid for `DAYS`, and prints it once, with
the time it ends. Send it the way you send a password: not in a ticket or a shared chat. Run the
block again to give a new token before the old one ends; each token works until its own end. Set
`VKS_CLUSTER` to the cluster's name, `ACCOUNT` to the account from step 8.1 and `DAYS` to how many
days the token works.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
ACCOUNT="team-a"
DAYS=7

ALL="$(kubectl --kubeconfig "$VKS_KUBECONFIG" auth can-i '*' '*' -A --as="system:serviceaccount:headlamp:${ACCOUNT}" 2>/dev/null)"
if [ "$ALL" != no ]; then
  echo "STOPPED: ${ACCOUNT} may do everything in the cluster, or the cluster did not answer (${ALL:-no answer}); no token"
elif T="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp create token "$ACCOUNT" --duration="$((DAYS * 24))h")"; then
  echo "token for ${ACCOUNT}:"
  echo "$T"
  echo "it ends: $(printf '%s' "$T" | jq -Rr 'split(".")[1] | gsub("-"; "+") | gsub("_"; "/") | . + ("=" * ((4 - length % 4) % 4)) | @base64d | fromjson | .exp | todate')"
else
  echo "FAILED: no token (see the error above)"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$ACCOUNT = "team-a"
$DAYS = 7

$ALL = kubectl --kubeconfig $VKS_KUBECONFIG auth can-i '*' '*' -A "--as=system:serviceaccount:headlamp:$ACCOUNT" 2>$null
if ($ALL -ne 'no') {
  "STOPPED: $ACCOUNT may do everything in the cluster, or the cluster did not answer ($ALL); no token"
} else {
  $global:LASTEXITCODE = $null
  $T = kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp create token $ACCOUNT "--duration=$($DAYS * 24)h"
  if ($LASTEXITCODE -eq 0 -and $T) {
    "token for ${ACCOUNT}:"
    $T
    $P = $T.Split('.')[1].Replace('-', '+').Replace('_', '/'); $P += '=' * ((4 - $P.Length % 4) % 4)
    "it ends: $([DateTimeOffset]::FromUnixTimeSeconds(([Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($P)) | ConvertFrom-Json).exp).UtcDateTime.ToString('yyyy-MM-ddTHH:mm:ssZ'))"
  } else {
    "FAILED: no token (see the error above)"
  }
}
```

</details>

**Expect:** `token for team-a:`, a long line starting `eyJ`, and `it ends:` with a time `DAYS`
days from now (UTC). Clear the terminal afterwards.

**If not:** `STOPPED: …`: the account has more rights than step 8.1 gives (for example `headlamp`,
the add-on's own); use another. `serviceaccounts "team-a" not found`: step 8.1 first. An end time
sooner than asked: the cluster limits token lifetimes; give a new token before it ends.

### 8.3 Take a person's access away

Run this when a person or team should lose access to Headlamp. It deletes the account and every
binding that names it: every token it was given stops working within seconds. Run it again and it
deletes nothing more. Set `VKS_CLUSTER` to the cluster's name and `ACCOUNT` to the account's name.

**Linux, macOS, WSL (bash or zsh):**

```sh
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
ACCOUNT="team-a"

if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
else
  kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp delete serviceaccount "$ACCOUNT" --ignore-not-found
  kubectl --kubeconfig "$VKS_KUBECONFIG" get clusterrolebindings,rolebindings -A -o json \
    | jq -r --arg a "$ACCOUNT" '.items[] | select(any(.subjects[]?; .kind == "ServiceAccount" and .namespace == "headlamp" and .name == $a)) | "\(.kind) \(.metadata.namespace // "-") \(.metadata.name)"' \
    | while read -r KIND NS B; do if [ "$KIND" = ClusterRoleBinding ]; then kubectl --kubeconfig "$VKS_KUBECONFIG" delete clusterrolebinding "$B" </dev/null; else kubectl --kubeconfig "$VKS_KUBECONFIG" -n "$NS" delete rolebinding "$B" </dev/null; fi; done
fi
```

**Windows (PowerShell):**

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$ACCOUNT = "team-a"

kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp delete serviceaccount $ACCOUNT --ignore-not-found
(kubectl --kubeconfig $VKS_KUBECONFIG get clusterrolebindings,rolebindings -A -o json | ConvertFrom-Json).items |
  Where-Object { @($_.subjects | Where-Object { $_.kind -eq 'ServiceAccount' -and $_.namespace -eq 'headlamp' -and $_.name -eq $ACCOUNT }).Count -gt 0 } |
  ForEach-Object { if ($_.kind -eq 'ClusterRoleBinding') { kubectl --kubeconfig $VKS_KUBECONFIG delete clusterrolebinding $_.metadata.name } else { kubectl --kubeconfig $VKS_KUBECONFIG -n $_.metadata.namespace delete rolebinding $_.metadata.name } }
```

**Expect:** a `deleted` line for the account and for each binding it had. Logging out of Headlamp
does not end a token; only deleting the account (or waiting for its end) does.

**If not:** `MISSING: jq (PREREQS.md)`: install jq, then run the block again.

## 9. Change the add-on's settings (optional, cluster administrator)

The three settings of the add-on that this guide uses:

| variable | the add-on's setting | when empty or `no` |
|---|---|---|
| `HEADLAMP_HOSTNAME` | `hostname`: the name in Headlamp's certificate (step 10 uses it) | `headlamp.vks.example.com` |
| `CERT_WITH_IP` | `tls.certManager.ipAddresses`: also Headlamp's address in the certificate | name only |
| `KUBESCAPE_PLUGIN` | `pluginsManager`: the Kubescape plugin (step 11) | no plugin |

Run this only when you need one of its changes: a DNS name in Headlamp's certificate (step 10),
Headlamp's address in the certificate (`CERT_WITH_IP`), or the Kubescape plugin (step 11.2). Each
change gives the add-on all of its settings at once: a setting left out goes back to its default. So
this block always writes the three in the table above. The block first makes your Supervisor login
(`SUPERVISOR_CONTEXT` from SUPERVISOR-LOGIN.md) the active one for the VCF CLI and in its kubeconfig file, and
that stays after the block. It writes the three settings to
`~/.config/vks-guides/headlamp/addon-values.yaml` and gives them to the add-on. A new certificate is
made when the name or address changes; Headlamp reads it only when it starts, so the block then
restarts it (some seconds away), and prints the certificate's names and fingerprint. The browser
warns again for the new certificate: check its new fingerprint (steps 4 and 5). It restarts Headlamp
only when Headlamp still shows an older certificate than the one in the cluster. Set `VSPHERE_NAMESPACE`
and `VKS_CLUSTER` as in step 2, `HEADLAMP_HOSTNAME` to your DNS name for Headlamp (step 10), or
empty, which gives `headlamp.vks.example.com`, and `CERT_WITH_IP` and `KUBESCAPE_PLUGIN` to `yes`
or `no`.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
HEADLAMP_HOSTNAME="headlamp.example.com"
CERT_WITH_IP="yes"
KUBESCAPE_PLUGIN="no"
DIR="$HOME/.config/vks-guides/headlamp"
SUPERVISOR_CONTEXT="supervisor"

VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
  printf '%s\n' "$VCF_USE"
  echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
else
  mkdir -p "$DIR"
  IP="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get service headlamp -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
  {
    [ -z "$HEADLAMP_HOSTNAME" ] || printf 'hostname: %s\n' "$HEADLAMP_HOSTNAME"
    [ "$CERT_WITH_IP" != yes ] || printf 'tls:\n  certManager:\n    ipAddresses:\n      - %s\n' "$IP"
    [ "$KUBESCAPE_PLUGIN" != yes ] || printf '%s\n' 'pluginsManager:' '  enabled: true' '  configContent: |' '    plugins:' \
      '      - name: kubescape' '        source: https://artifacthub.io/packages/headlamp/kubescape-headlamp-plugin/headlamp_kubescape' '        version: 0.11.2'
  } > "$DIR/addon-values.yaml"
  [ -s "$DIR/addon-values.yaml" ] || echo '{}' > "$DIR/addon-values.yaml"
  WANT="${HEADLAMP_HOSTNAME:-headlamp.vks.example.com} "
  [ "$CERT_WITH_IP" != yes ] || WANT="${WANT}${IP}"
  if [ "$CERT_WITH_IP" = yes ] && [ -z "$IP" ]; then
    echo "FAILED: cannot read Headlamp's address (see the error above)"
  elif ! vcf addon install update headlamp --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" -f "$DIR/addon-values.yaml" -y; then
    echo "FAILED: the add-on (see the error above)"
  else
    SAN=""
    for i in $(seq 24); do
      SAN="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get secret headlamp-tls-cert -o jsonpath='{.metadata.annotations.cert-manager\.io/alt-names} {.metadata.annotations.cert-manager\.io/ip-sans}')"
      if [ "$SAN" = "$WANT" ]; then break; fi
      sleep 5
    done
    F=""
    if B="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get secret headlamp-tls-cert -o jsonpath='{.data.tls\.crt}')" && [ -n "$B" ]; then
      F="$(printf '%s' "$B" | base64 -d | openssl x509 -noout -fingerprint -sha256 | cut -d= -f2)"
    fi
    if [ "$SAN" != "$WANT" ]; then
      echo "NOT YET: the certificate is for '${SAN}', not '${WANT}'; run this block again in a minute"
    elif [ -z "$F" ]; then
      echo "FAILED: no tls.crt read from Headlamp's certificate headlamp-tls-cert (see the error above, if any); Headlamp was not restarted"
    elif [ "$(openssl s_client -connect "${IP}:443" </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha256 | cut -d= -f2)" != "$F" ]; then
      kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp rollout restart deployment headlamp \
        && kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp rollout status deployment headlamp --timeout=5m \
        && echo "certificate for ${SAN}, SHA-256 fingerprint ${F}"
    else
      echo "certificate for ${SAN}, SHA-256 fingerprint ${F}"
    fi
  fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$HEADLAMP_HOSTNAME = "headlamp.example.com"           # empty: headlamp.vks.example.com
$CERT_WITH_IP = "yes"                                # yes or no
$KUBESCAPE_PLUGIN = "no"                             # yes or no
$DIR = "$HOME\.config\vks-guides\headlamp"
$SUPERVISOR_CONTEXT = "supervisor"

function vks_fingerprint([byte[]]$Der) { (([Security.Cryptography.SHA256]::Create().ComputeHash($Der) | ForEach-Object { $_.ToString('X2') }) -join ':') }
function vks_served($Ip) {
  try {
    $TCP = [Net.Sockets.TcpClient]::new($Ip, 443); $SSL = [Net.Security.SslStream]::new($TCP.GetStream(), $false, { $true })
    $SSL.AuthenticateAsClient($Ip); $R = vks_fingerprint $SSL.RemoteCertificate.GetRawCertData(); $SSL.Dispose(); $TCP.Dispose(); $R
  } catch { $null }
}
$VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
  $VCF_USE
  "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
} else {
  New-Item -ItemType Directory -Force -Path $DIR | Out-Null
  $IP = kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get service headlamp -o jsonpath='{.status.loadBalancer.ingress[0].ip}'
  $Y = ""
  if ($HEADLAMP_HOSTNAME) { $Y += "hostname: $HEADLAMP_HOSTNAME`n" }
  if ($CERT_WITH_IP -eq 'yes') { $Y += "tls:`n  certManager:`n    ipAddresses:`n      - $IP`n" }
  if ($KUBESCAPE_PLUGIN -eq 'yes') { $Y += "pluginsManager:`n  enabled: true`n  configContent: |`n    plugins:`n      - name: kubescape`n        source: https://artifacthub.io/packages/headlamp/kubescape-headlamp-plugin/headlamp_kubescape`n        version: 0.11.2`n" }
  if (-not $Y) { $Y = "{}`n" }
  [IO.File]::WriteAllText("$DIR\addon-values.yaml", $Y)
  $NAME = if ($HEADLAMP_HOSTNAME) { $HEADLAMP_HOSTNAME } else { 'headlamp.vks.example.com' }
  if ($CERT_WITH_IP -eq 'yes' -and -not $IP) {
    "FAILED: cannot read Headlamp's address (see the error above)"
  } else {
    vcf addon install update headlamp --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE -f "$DIR\addon-values.yaml" -y
    if ($LASTEXITCODE -ne 0) {
      "FAILED: the add-on (see the error above)"
    } else {
      $OK = $false
      foreach ($i in 1..24) {
        $SAN = kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get secret headlamp-tls-cert -o jsonpath='{.metadata.annotations.cert-manager\.io/alt-names} {.metadata.annotations.cert-manager\.io/ip-sans}'
        $OK = $SAN -eq "$NAME $(if ($CERT_WITH_IP -eq 'yes') { $IP })"
        if ($OK) { break }
        Start-Sleep -Seconds 5
      }
      $F = $null
      $global:LASTEXITCODE = $null
      $B = kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get secret headlamp-tls-cert -o jsonpath='{.data.tls\.crt}'
      if ($LASTEXITCODE -eq 0 -and $B) { try { $F = vks_fingerprint ([Security.Cryptography.X509Certificates.X509Certificate2]::new([Convert]::FromBase64String("$B"))).RawData } catch { "$_" } }
      if (-not $OK) {
        "NOT YET: the certificate is for '$SAN'; run this block again in a minute"
      } elseif (-not $F) {
        "FAILED: no tls.crt read from Headlamp's certificate headlamp-tls-cert (see the error above, if any); Headlamp was not restarted"
      } elseif ((vks_served $IP) -ne $F) {
        kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp rollout restart deployment headlamp
        if ($LASTEXITCODE -eq 0) { kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp rollout status deployment headlamp --timeout=5m }
        if ($LASTEXITCODE -eq 0) { "certificate for $SAN, SHA-256 fingerprint $F" }
      } else {
        "certificate for $SAN, SHA-256 fingerprint $F"
      }
    }
  }
}
```

</details>

**Expect:** `Addon 'headlamp' in the cluster … is being updated`, then either
`deployment.apps/headlamp restarted` and `successfully rolled out`, or nothing (Headlamp already
shows the certificate in the cluster), and `certificate for headlamp.example.com <address>, SHA-256
fingerprint …` (no address with `CERT_WITH_IP="no"`). With `KUBESCAPE_PLUGIN="yes"` the add-on also
restarts Headlamp by itself, with a second container that installs the plugin.

**If not:** `NOT YET: …`: cert-manager has not made the new certificate yet; run the block again.
`FAILED: no tls.crt read …`: the error above says why; with no error above, the Secret
`headlamp-tls-cert` holds no certificate yet: run the block again in a minute.
`FAILED: the add-on`: [renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login). The
rollout does not finish, a pod stays `Pending`: the workers lack free CPU (each restart briefly
runs two Headlamp pods).

## 10. Reach Headlamp by a DNS name through Contour (optional, cluster administrator)

Instead of its own address, Headlamp can sit behind Contour, an ingress controller add-on that
serves many web apps of the cluster on one address, chosen by name. Contour passes Headlamp's
encrypted traffic through untouched, so Headlamp keeps its own certificate and the fingerprint
check of step 4 still holds. You need a DNS name for Headlamp that your DNS team can point at
Contour's address.

### 10.1 Install Contour

Run this first, because the DNS record in 10.2 needs Contour's address. This installs the Contour
add-on with its own load balancer address, and turns off the ports it would otherwise open on every
node. A Contour that is already installed is left as it is, so you may run it again. The block first
makes your Supervisor login (`SUPERVISOR_CONTEXT` from SUPERVISOR-LOGIN.md) the active one for the VCF CLI and
in its kubeconfig file, and that stays after the block. It prints Contour's address for step 10.2.
Set `VSPHERE_NAMESPACE` and `VKS_CLUSTER` as in step 2.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
CONTOUR_RELEASE="contour.kubernetes.vmware.com.1.33.7-vmware.1-vks.1"
DIR="$HOME/.config/vks-guides/headlamp"
SUPERVISOR_CONTEXT="supervisor"

VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
  printf '%s\n' "$VCF_USE"
  echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
else
  mkdir -p "$DIR"
  printf 'envoy:\n  hostPorts:\n    enable: false\n  service:\n    type: LoadBalancer\n' > "$DIR/contour-values.yaml"
  if ! command -v jq >/dev/null 2>&1; then
    echo "MISSING: jq (PREREQS.md)"
  elif ! L="$(vcf addon install list --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" -o json)"; then
    echo "FAILED: the VCF CLI (see the error above)"
  else
    if [ "$(printf '%s' "$L" | jq '[.[]? | select(.addonName == "contour")] | length')" = 1 ]; then
      echo "contour: already installed; its settings are left as they are"
    else
      vcf addon install create contour --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" \
        --addon-release-name "$CONTOUR_RELEASE" -f "$DIR/contour-values.yaml" -y
    fi
    IP=""
    for i in $(seq 60); do
      IP="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-ingress get service envoy -o jsonpath='{.status.loadBalancer.ingress[0].ip}' 2>/dev/null)"
      if [ -n "$IP" ]; then break; fi
      sleep 5
    done
    if [ -n "$IP" ]; then
      echo "Contour's address: ${IP}"
    else
      echo "FAILED: Contour has no load balancer address after 5 minutes (its service: $(kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-ingress get service envoy -o jsonpath='{.spec.type}' 2>/dev/null))"
    fi
  fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$CONTOUR_RELEASE = "contour.kubernetes.vmware.com.1.33.7-vmware.1-vks.1"
$DIR = "$HOME\.config\vks-guides\headlamp"
$SUPERVISOR_CONTEXT = "supervisor"

$VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
  $VCF_USE
  "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
} else {
  New-Item -ItemType Directory -Force -Path $DIR | Out-Null
  [IO.File]::WriteAllText("$DIR\contour-values.yaml", "envoy:`n  hostPorts:`n    enable: false`n  service:`n    type: LoadBalancer`n")
  $global:LASTEXITCODE = $null
  $L = vcf addon install list --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE -o json | Out-String
  if ($LASTEXITCODE -ne 0) {
    "FAILED: the VCF CLI (see the error above)"
  } else {
    if (@(ConvertFrom-Json $L | ForEach-Object { $_ } | Where-Object { $_.addonName -eq 'contour' }).Count -eq 1) {
      "contour: already installed; its settings are left as they are"
    } else {
      vcf addon install create contour --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE --addon-release-name $CONTOUR_RELEASE -f "$DIR\contour-values.yaml" -y
    }
    $IP = $null
    foreach ($i in 1..60) {
      $IP = kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-ingress get service envoy -o jsonpath='{.status.loadBalancer.ingress[0].ip}' 2>$null
      if ($IP) { break }
      Start-Sleep -Seconds 5
    }
    if ($IP) { "Contour's address: $IP" } else { "FAILED: Contour has no load balancer address after 5 minutes (its service: $(kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-ingress get service envoy -o jsonpath='{.spec.type}' 2>$null))" }
  }
}
```

</details>

**Expect:** `Addon 'contour' is being installed in the cluster …` (or `contour: already
installed …`), then `Contour's address: <address>`.

**If not:** `FAILED: … (its service: NodePort)`: an earlier Contour was installed without a load
balancer; whoever installed it adds `envoy.service.type: LoadBalancer` to its settings (each
`vcf addon install update` replaces all of them). `(its service: LoadBalancer)`: the Supervisor has
no free load balancer address.

### 10.2 Ask for a DNS record

Ask your DNS team for a record: your name for Headlamp (for example `headlamp.example.com`) →
Contour's address.

### 10.3 Put the name in Headlamp's certificate

Run step 9 with that name as `HEADLAMP_HOSTNAME`, keeping the `CERT_WITH_IP` and
`KUBESCAPE_PLUGIN` you used before, so that Headlamp's certificate is for it.

### 10.4 Point Contour at Headlamp

Run this once the DNS record from 10.2 exists and 10.3 is done: it makes your name lead to Headlamp.
This tells Contour to pass that name to Headlamp (it creates the HTTPProxy `headlamp` in the
namespace `headlamp`), and checks that the name answers with Headlamp's certificate; run it again
and it changes nothing. Set `VKS_CLUSTER` to the cluster's name and `HEADLAMP_HOSTNAME` to your name
for Headlamp:

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
HEADLAMP_HOSTNAME="headlamp.example.com"

printf '%s\n' 'apiVersion: projectcontour.io/v1' 'kind: HTTPProxy' 'metadata:' '  name: headlamp' '  namespace: headlamp' \
  'spec:' '  virtualhost:' "    fqdn: ${HEADLAMP_HOSTNAME}" '    tls:' '      passthrough: true' \
  '  tcpproxy:' '    services:' '      - name: headlamp' '        port: 443' \
  | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f -
S=""
for i in $(seq 24); do
  S="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get httpproxy headlamp -o jsonpath='{.status.currentStatus}')"
  if [ "$S" = valid ]; then break; fi
  sleep 5
done
CA="$(mktemp)"
if ! B="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get secret headlamp-tls-cert -o jsonpath='{.data.tls\.crt}')" || [ -z "$B" ] \
   || ! printf '%s' "$B" | base64 -d > "$CA" || [ ! -s "$CA" ]; then
  echo "FAILED: no tls.crt read from Headlamp's certificate headlamp-tls-cert (see the error above, if any)"
else
  for i in $(seq 12); do
    H="$(command curl -q -s -o /dev/null -w '%{http_code}' --connect-timeout 5 --max-time 10 --cacert "$CA" --capath /dev/null "https://${HEADLAMP_HOSTNAME}/")"
    if [ "$H" = 200 ]; then break; fi
    sleep 10
  done
  echo "Contour: ${S:-no status}; https://${HEADLAMP_HOSTNAME}/ with only Headlamp's certificate trusted: HTTP ${H}"
fi
rm -f "$CA"
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$HEADLAMP_HOSTNAME = "headlamp.example.com"

@('apiVersion: projectcontour.io/v1', 'kind: HTTPProxy', 'metadata:', '  name: headlamp', '  namespace: headlamp',
  'spec:', '  virtualhost:', "    fqdn: $HEADLAMP_HOSTNAME", '    tls:', '      passthrough: true',
  '  tcpproxy:', '    services:', '      - name: headlamp', '        port: 443') -join "`n" |
  kubectl --kubeconfig $VKS_KUBECONFIG apply -f -
$S = $null
foreach ($i in 1..24) {
  $S = kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get httpproxy headlamp -o jsonpath='{.status.currentStatus}'
  if ($S -eq 'valid') { break }
  Start-Sleep -Seconds 5
}
$CA = [IO.Path]::GetTempFileName()
$global:LASTEXITCODE = $null
$B = kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get secret headlamp-tls-cert -o jsonpath='{.data.tls\.crt}'
$CAB = $null
if ($LASTEXITCODE -eq 0 -and $B) { try { $CAB = [Convert]::FromBase64String("$B") } catch { "$_" } }
if (-not $CAB) {
  "FAILED: no tls.crt read from Headlamp's certificate headlamp-tls-cert (see the error above, if any)"
} else {
  [IO.File]::WriteAllBytes($CA, $CAB)
  foreach ($i in 1..12) {
    $H = if ((curl.exe -q -s -o NUL -D - --suppress-connect-headers --connect-timeout 5 --max-time 10 --ssl-no-revoke --cacert $CA "https://$HEADLAMP_HOSTNAME/" | Out-String) -match '(?s).*HTTP/\S+ (\d{3})') { $Matches[1] } else { '000' }
    if ($H -eq '200') { break }
    Start-Sleep -Seconds 10
  }
  "Contour: $S; https://$HEADLAMP_HOSTNAME/ with only Headlamp's certificate trusted: HTTP $H"
}
Remove-Item -Force $CA
```

</details>

**Expect:** `httpproxy.projectcontour.io/headlamp created` (`unchanged` on a second run), then
`Contour: valid; https://headlamp.example.com/ with only Headlamp's certificate trusted: HTTP 200`.
Open `https://<your name>/` in the browser and check the fingerprint step 9 printed (send it to
each person), as in step 5.

**If not:**
- `HTTP 000` after two minutes: the name does not lead to Contour yet (`nslookup <your name>` must
  answer Contour's address), or Headlamp's certificate is not for that name (step 9 with that
  `HEADLAMP_HOSTNAME`).
- `Contour: invalid` or no status: `kubectl --kubeconfig <the VKS kubeconfig> -n headlamp describe
  httpproxy headlamp` says why; another HTTPProxy may already use the name.
- `FAILED: no tls.crt read …`: the error above says why; with no error above, the Secret
  `headlamp-tls-cert` holds no certificate yet: run step 9 (10.3), then this block again.

## 11. Add plugins (optional, cluster administrator)

Plugins add pages to Headlamp. Broadcom's Headlamp carries two inside it, which need no download;
a third is downloaded when you turn it on:

| plugin | adds | comes from | on when | an account from step 8.1 also needs |
|---|---|---|---|---|
| cert-manager | **cert-manager** in the menu: certificates, issuers | inside Headlamp | always (step 2 installs cert-manager) | nothing; it sees the certificates in its namespaces |
| Prometheus | CPU, memory and network charts on pods, nodes, deployments | inside Headlamp | the Prometheus add-on is installed | `headlamp-prometheus-query` (step 11.3): it shows the whole cluster's metrics |
| Kubescape | **Kubescape**: security scan results, vulnerabilities, compliance | downloaded from ArtifactHub when turned on | Kubescape runs in the cluster and step 9 has `KUBESCAPE_PLUGIN="yes"` | an account for every namespace (empty `ACCESS_NAMESPACE`) and `headlamp-kubescape-reports` (step 11.3): its pages read the whole cluster |

The plugins have no rights of their own: each person sees in them what their token may read.

![Settings, Plugins: app-catalog, cert-manager, headlamp-clarity, kubescape-plugin, prometheus](img/headlamp/15-plugins.png)

The **cert-manager** page lists the cluster's certificates and their state (its **Expires In**
column shows `<invalid>`, a fault of the plugin; the date is in the certificate's details):

![cert-manager: four certificates, Ready](img/headlamp/21-cert-manager.png)

### 11.1 Prometheus

Run this if you want CPU, memory and network charts on Headlamp's pages for pods, nodes and
deployments: the Prometheus plugin shows them only when the Prometheus add-on is in the cluster.
This installs Broadcom's Prometheus add-on, without its Alertmanager and Pushgateway, which the
plugin does not use. Headlamp notices it and restarts within a minute with the Prometheus plugin;
the plugin finds Prometheus by itself. The block first makes your Supervisor login
(`SUPERVISOR_CONTEXT` from SUPERVISOR-LOGIN.md) the active one for the VCF CLI and in its kubeconfig file, and
that stays after the block. Run it again and it skips an installed Prometheus. Set `VSPHERE_NAMESPACE`
and `VKS_CLUSTER` as in step 2, and `PROMETHEUS_STORAGE` to the size of Prometheus's disk (the
add-on's own default is 150Gi). Skip this on a cluster where you follow
[MONITORING.md](MONITORING.md): it does not cover a cluster that runs this add-on (its step 1
counts it as a Prometheus already running). If VCF Operations' monitoring is on for this cluster
([OBSERVABILITY.md](OBSERVABILITY.md#11-let-vcf-operations-collect-the-clusters-kubernetes-metrics-optional) step 11), do not run this.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
PROMETHEUS_RELEASE="prometheus.kubernetes.vmware.com.3.13.3-vmware.1-vks.1"
PROMETHEUS_STORAGE="20Gi"
DIR="$HOME/.config/vks-guides/headlamp"
SUPERVISOR_CONTEXT="supervisor"

VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
  printf '%s\n' "$VCF_USE"
  echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
else
  mkdir -p "$DIR"
  printf 'deploycomponents:\n  alertmanager: false\n  pushgateway: false\nprometheus:\n  pvc:\n    storage: %s\n' "$PROMETHEUS_STORAGE" > "$DIR/prometheus-values.yaml"
  if ! command -v jq >/dev/null 2>&1; then
    echo "MISSING: jq (PREREQS.md)"
  elif ! L="$(vcf addon install list --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" -o json)"; then
    echo "FAILED: the VCF CLI (see the error above)"
  elif [ "$(printf '%s' "$L" | jq '[.[]? | select(.addonName == "prometheus")] | length')" = 1 ]; then
    echo "prometheus: already installed"
  elif ! vcf addon install create prometheus --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" \
         --addon-release-name "$PROMETHEUS_RELEASE" -f "$DIR/prometheus-values.yaml" -y; then
    echo "FAILED: the prometheus add-on (see the error above)"
  else
    for i in $(seq 120); do
      if kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-monitoring get deployment prometheus-server >/dev/null 2>&1; then break; fi
      sleep 5
    done
    kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-monitoring wait --for=condition=Available deployment --all --timeout=10m \
      && kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-monitoring get pods,pvc
  fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$PROMETHEUS_RELEASE = "prometheus.kubernetes.vmware.com.3.13.3-vmware.1-vks.1"
$PROMETHEUS_STORAGE = "20Gi"
$DIR = "$HOME\.config\vks-guides\headlamp"
$SUPERVISOR_CONTEXT = "supervisor"

$VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
  $VCF_USE
  "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
} else {
  New-Item -ItemType Directory -Force -Path $DIR | Out-Null
  [IO.File]::WriteAllText("$DIR\prometheus-values.yaml", "deploycomponents:`n  alertmanager: false`n  pushgateway: false`nprometheus:`n  pvc:`n    storage: $PROMETHEUS_STORAGE`n")
  $global:LASTEXITCODE = $null
  $L = vcf addon install list --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE -o json | Out-String
  if ($LASTEXITCODE -ne 0) {
    "FAILED: the VCF CLI (see the error above)"
  } elseif (@(ConvertFrom-Json $L | ForEach-Object { $_ } | Where-Object { $_.addonName -eq 'prometheus' }).Count -eq 1) {
    "prometheus: already installed"
  } else {
    vcf addon install create prometheus --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE --addon-release-name $PROMETHEUS_RELEASE -f "$DIR\prometheus-values.yaml" -y
    if ($LASTEXITCODE -ne 0) {
      "FAILED: the prometheus add-on (see the error above)"
    } else {
      foreach ($i in 1..120) {
        kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-monitoring get deployment prometheus-server *> $null
        if ($LASTEXITCODE -eq 0) { break }
        Start-Sleep -Seconds 5
      }
      kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-monitoring wait --for=condition=Available deployment --all --timeout=10m
      if ($LASTEXITCODE -eq 0) { kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-monitoring get pods,pvc }
    }
  }
}
```

</details>

**Expect:** `Addon 'prometheus' is being installed in the cluster …`, `condition met` lines, then
the pods `prometheus-server-…` (`2/2`), `prometheus-kube-state-metrics-…` and one
`prometheus-node-exporter-…` per node `Running`, and the volume `prometheus-server` `Bound`. About
two minutes.

In Headlamp, the chart button at the top of a pod's or deployment's page shows its CPU, memory,
network and disk use. For an account limited to one namespace the plugin cannot find Prometheus by
itself ("Error fetching prometheus info"): in that browser, **Settings** → **Plugins** →
**prometheus**, turn off **Auto detect**, enter `tanzu-system-monitoring/prometheus-server:80`,
**Test Connection**, **Save**:

![Prometheus plugin settings: address tanzu-system-monitoring/prometheus-server:80, Connection successful](img/headlamp/17-prometheus-settings.png)

![Deployment hello: memory over the last hour](img/headlamp/18-prometheus-chart.png)

**If not:** a pod `Pending`: the workers lack CPU or memory (about 0.4 CPU and 0.7 GB on the first
worker, plus 0.05 CPU and 64 MiB on every other node), or the storage class has no room for
`PROMETHEUS_STORAGE`. No charts in Headlamp: the account needs `headlamp-prometheus-query` (step
11.3, with `PROMETHEUS_QUERY="yes"`).

### 11.2 Kubescape

Run this only if you want Headlamp's Kubescape pages (security scan results, vulnerabilities,
compliance): the plugin shows them only when Kubescape runs in the cluster. Kubescape scans the
cluster for weak settings and its images for known vulnerabilities. It is upstream (the Kubescape
project), not a Broadcom add-on, and Broadcom does not support it, nor its plugin. This installs it
with Helm ([HELM.md](HELM.md)) into the namespace `kubescape` (a namespace inside the VKS cluster),
and adds cluster-wide object types (CRDs); six of them stay after a Helm uninstall (step 12). Its
node agent runs on every worker and needs access to it, so the namespace's pod security is
`privileged`. It asks for about 0.35 CPU and 2 GB of memory, plus 0.05 CPU and 0.18 GB on every
further worker, with the requests below, lowered from the chart's own (about 800m), and keeps its
results on a 5Gi volume. Run it again and Helm sets Kubescape to this block's chart version and
settings; with the same ones, nothing changes. Next: step 9, as the text below the block says. Set
`VKS_CLUSTER` to the cluster's name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
KUBESCAPE_CHART_VERSION="1.41.0"
DIR="$HOME/.config/vks-guides/headlamp"

mkdir -p "$DIR"
printf '%s\n' "clusterName: ${VKS_CLUSTER}" 'capabilities:' '  continuousScan: enable' \
  'kubescape:' '  resources:' '    requests:' '      cpu: 100m' 'kubevuln:' '  resources:' '    requests:' '      cpu: 100m' \
  'storage:' '  resources:' '    requests:' '      cpu: 50m' 'nodeAgent:' '  resources:' '    requests:' '      cpu: 50m' \
  > "$DIR/kubescape-values.yaml"
if kubectl --kubeconfig "$VKS_KUBECONFIG" create namespace kubescape --dry-run=client -o yaml | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f - \
   && kubectl --kubeconfig "$VKS_KUBECONFIG" label namespace kubescape pod-security.kubernetes.io/enforce=privileged --overwrite \
   && helm repo add kubescape https://kubescape.github.io/helm-charts/ --force-update \
   && helm --kubeconfig "$VKS_KUBECONFIG" upgrade --install kubescape kubescape/kubescape-operator --version "$KUBESCAPE_CHART_VERSION" \
        -n kubescape -f "$DIR/kubescape-values.yaml" --wait --timeout 10m >/dev/null; then
  kubectl --kubeconfig "$VKS_KUBECONFIG" -n kubescape get pods
else
  echo "FAILED: Kubescape (see the error above)"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$KUBESCAPE_CHART_VERSION = "1.41.0"
$DIR = "$HOME\.config\vks-guides\headlamp"

New-Item -ItemType Directory -Force -Path $DIR | Out-Null
[IO.File]::WriteAllText("$DIR\kubescape-values.yaml", ((@("clusterName: $VKS_CLUSTER", 'capabilities:', '  continuousScan: enable',
  'kubescape:', '  resources:', '    requests:', '      cpu: 100m', 'kubevuln:', '  resources:', '    requests:', '      cpu: 100m',
  'storage:', '  resources:', '    requests:', '      cpu: 50m', 'nodeAgent:', '  resources:', '    requests:', '      cpu: 50m') -join "`n") + "`n"))
$OK = $false
kubectl --kubeconfig $VKS_KUBECONFIG create namespace kubescape --dry-run=client -o yaml | kubectl --kubeconfig $VKS_KUBECONFIG apply -f -
if ($LASTEXITCODE -eq 0) { kubectl --kubeconfig $VKS_KUBECONFIG label namespace kubescape pod-security.kubernetes.io/enforce=privileged --overwrite }
if ($LASTEXITCODE -eq 0) { helm repo add kubescape https://kubescape.github.io/helm-charts/ --force-update }
if ($LASTEXITCODE -eq 0) {
  helm --kubeconfig $VKS_KUBECONFIG upgrade --install kubescape kubescape/kubescape-operator --version $KUBESCAPE_CHART_VERSION -n kubescape -f "$DIR\kubescape-values.yaml" --wait --timeout 10m | Out-Null
  $OK = $LASTEXITCODE -eq 0
}
if ($OK) { kubectl --kubeconfig $VKS_KUBECONFIG -n kubescape get pods } else { "FAILED: Kubescape (see the error above)" }
```

</details>

**Expect:** `namespace/kubescape created` and `labeled` (`unchanged` and `not labeled` on a second
run), `"kubescape" has been added to your repositories`, then the pods `kubescape-…`,
`kubevuln-…`, `operator-…`, `storage-…` and one `node-agent-…` per worker `1/1 Running`. About two
minutes. While Helm waits it may print lines such as `I1030 … "Warning: event bookmark expired"`
or `"Warning: watch ended with error"`: those are Helm's own messages, and harmless when the pods
then run.

**If not:** `FAILED: Kubescape` with `timed out waiting for the condition`: `kubectl --kubeconfig
<the VKS kubeconfig> -n kubescape get pods`; `Pending` means not enough free CPU or memory;
`ErrImagePull` means the nodes cannot reach `quay.io`.

Then run step 9 with `KUBESCAPE_PLUGIN="yes"`, keeping the `HEADLAMP_HOSTNAME` and `CERT_WITH_IP`
you used before. Vulnerability results appear by themselves within about 15 minutes. The
configuration scan runs once a day (`kubectl --kubeconfig <the VKS kubeconfig> -n kubescape get
cronjob kubescape-scheduler` shows when, in UTC); to run it now: `kubectl --kubeconfig <the VKS
kubeconfig> -n kubescape create job --from=cronjob/kubescape-scheduler kubescape-first-scan`.

Kubescape's pages show the whole cluster: an account limited to one namespace sees them empty.

![Kubescape Compliance: 82% CIS, 80% MITRE, 71% NSA, failed controls](img/headlamp/19-kubescape-compliance.png)

![Kubescape Vulnerabilities: CVEs by severity](img/headlamp/20-kubescape-vulnerabilities.png)

### 11.3 Let an account read the plugins' data (cluster administrator)

The two roles this step gives:

- `headlamp-kubescape-reports`: Kubescape's results in every namespace. Given only to an account
  with an empty `ACCESS_NAMESPACE`, when Kubescape is in the cluster: the plugin's pages read the
  whole cluster and show nothing to an account limited to one namespace.
- `headlamp-prometheus-query`, only with `PROMETHEUS_QUERY="yes"`: asks Prometheus for metrics.
  Prometheus does not follow Kubernetes rights, so the account sees the metrics of every namespace,
  and in them the names of all pods, images and Secrets. Give it only to accounts allowed to see
  that.

Run this for each account from step 8.1 that should see Prometheus charts, or (an account for every
namespace) Kubescape results: without it, the account sees neither. This gives an account from step
8.1 what the plugins read: the roles above that apply. Afterwards it sees those plugins' data in
Headlamp. Giving the same to a person who logs in with their own SSO user (step 6.2) is not covered
here. Run the block again and it changes nothing. Set `VKS_CLUSTER` to the cluster's name, `ACCOUNT`
and `ACCESS_NAMESPACE` as in step 8.1 (empty: every namespace), and `PROMETHEUS_QUERY` to `yes` to
add the whole cluster's metrics.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
ACCOUNT="team-a"
ACCESS_NAMESPACE="team-a"
PROMETHEUS_QUERY="no"

S="headlamp:${ACCOUNT}"
if ! kubectl --kubeconfig "$VKS_KUBECONFIG" -n headlamp get serviceaccount "$ACCOUNT" >/dev/null; then
  echo "STOPPED: no account ${ACCOUNT}; make it in step 8.1"
else
  if [ "$PROMETHEUS_QUERY" != yes ]; then
    echo "Prometheus plugin: PROMETHEUS_QUERY is not yes; nothing given"
  elif kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-monitoring get service prometheus-server >/dev/null 2>&1; then
    kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-monitoring create role headlamp-prometheus-query --verb=get --resource=services/proxy --resource-name=prometheus-server:80 --dry-run=client -o yaml | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f -
    kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-monitoring create rolebinding "headlamp-${ACCOUNT}-prometheus" --role=headlamp-prometheus-query --serviceaccount="$S" --dry-run=client -o yaml | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f -
  else
    echo "Prometheus plugin: no Prometheus add-on in the cluster; nothing given"
  fi
  if kubectl --kubeconfig "$VKS_KUBECONFIG" get apiservice v1beta1.spdx.softwarecomposition.kubescape.io >/dev/null 2>&1; then
    printf '%s\n' 'apiVersion: rbac.authorization.k8s.io/v1' 'kind: ClusterRole' 'metadata:' '  name: headlamp-kubescape-reports' 'rules:' \
      '  - apiGroups: ["spdx.softwarecomposition.kubescape.io"]' '    resources: ["*"]' '    verbs: ["get", "list", "watch"]' \
      | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f -
    if [ -n "$ACCESS_NAMESPACE" ]; then
      echo "Kubescape plugin: its pages need an account for every namespace; nothing given"
    else
      kubectl --kubeconfig "$VKS_KUBECONFIG" create clusterrolebinding "headlamp-${ACCOUNT}-kubescape" --clusterrole=headlamp-kubescape-reports --serviceaccount="$S" --dry-run=client -o yaml | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f -
    fi
  else
    echo "Kubescape plugin: no Kubescape in the cluster; nothing given"
  fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$ACCOUNT = "team-a"                                  # as in step 8.1
$ACCESS_NAMESPACE = "team-a"                         # as in step 8.1; empty: every namespace
$PROMETHEUS_QUERY = "no"                             # yes: the whole cluster's metrics

$S = "headlamp:$ACCOUNT"
function Apply-Yaml { $input | kubectl --kubeconfig $VKS_KUBECONFIG apply -f - }
kubectl --kubeconfig $VKS_KUBECONFIG -n headlamp get serviceaccount $ACCOUNT | Out-Null
if ($LASTEXITCODE -ne 0) {
  "STOPPED: no account $ACCOUNT; make it in step 8.1"
} else {
  kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-monitoring get service prometheus-server *> $null
  if ($PROMETHEUS_QUERY -ne 'yes') {
    "Prometheus plugin: PROMETHEUS_QUERY is not yes; nothing given"
  } elseif ($LASTEXITCODE -eq 0) {
    kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-monitoring create role headlamp-prometheus-query --verb=get --resource=services/proxy --resource-name=prometheus-server:80 --dry-run=client -o yaml | Apply-Yaml
    kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-monitoring create rolebinding "headlamp-$ACCOUNT-prometheus" --role=headlamp-prometheus-query "--serviceaccount=$S" --dry-run=client -o yaml | Apply-Yaml
  } else {
    "Prometheus plugin: no Prometheus add-on in the cluster; nothing given"
  }
  kubectl --kubeconfig $VKS_KUBECONFIG get apiservice v1beta1.spdx.softwarecomposition.kubescape.io *> $null
  if ($LASTEXITCODE -eq 0) {
    @('apiVersion: rbac.authorization.k8s.io/v1', 'kind: ClusterRole', 'metadata:', '  name: headlamp-kubescape-reports', 'rules:',
      '  - apiGroups: ["spdx.softwarecomposition.kubescape.io"]', '    resources: ["*"]', '    verbs: ["get", "list", "watch"]') -join "`n" | Apply-Yaml
    if ($ACCESS_NAMESPACE) {
      "Kubescape plugin: its pages need an account for every namespace; nothing given"
    } else {
      kubectl --kubeconfig $VKS_KUBECONFIG create clusterrolebinding "headlamp-$ACCOUNT-kubescape" --clusterrole=headlamp-kubescape-reports "--serviceaccount=$S" --dry-run=client -o yaml | Apply-Yaml
    }
  } else {
    "Kubescape plugin: no Kubescape in the cluster; nothing given"
  }
}
```

</details>

**Expect:** for each plugin whose software is in the cluster (and, for Prometheus, with
`PROMETHEUS_QUERY="yes"`), its role `created` (`unchanged` once any account has it) and its
binding `created` (`unchanged` on a second run); for the others, `… nothing given`. For an account
limited to one namespace, Kubescape gets its role but no binding: `… need an account for every
namespace; nothing given`. In Headlamp the account then sees, for an account for every namespace,
Kubescape's pages and, with Prometheus, a pod's charts.

**If not:** `STOPPED: …`: run step 8.1 first. A person still sees no charts: Headlamp asks for
metrics when a page opens; reload the page.

## 12. Remove Headlamp, its accounts and tokens (optional, cluster administrator)

Run this when the cluster should no longer have Headlamp, or when step 3 shows that Headlamp answers
without a login. This removes the Headlamp add-on, which takes the namespace `headlamp` with it:
Headlamp, its certificate, the accounts of step 8.1 (their tokens stop working) and step 10's
HTTPProxy. It then deletes what this guide gave those accounts elsewhere: their bindings, and the
roles `headlamp-namespace-lister`, `headlamp-prometheus-query` and `headlamp-kubescape-reports`.
cert-manager, Prometheus, Contour and Kubescape stay; the lines after the block remove them. SSO
tokens from step 6 keep working until they end. When it ends with `NOT YET`, run it again in a few
minutes; a second run goes on where the first stopped. The block first makes your Supervisor login
(`SUPERVISOR_CONTEXT` from SUPERVISOR-LOGIN.md) the active one for the VCF CLI and in its kubeconfig file, and
that stays after the block. Set `VSPHERE_NAMESPACE` and `VKS_CLUSTER` as in step 2.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
SUPERVISOR_CONTEXT="supervisor"

VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
  printf '%s\n' "$VCF_USE"
  echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
else
  if ! command -v jq >/dev/null 2>&1; then
    echo "MISSING: jq (PREREQS.md)"
  else
    vcf addon install delete headlamp --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" -y \
      || echo "(not deleted; on a second run the add-on is already gone, so this goes on)"
    N=x
    for i in $(seq 60); do
      N="$(kubectl --kubeconfig "$VKS_KUBECONFIG" get namespace headlamp --ignore-not-found -o name)" || N=x
      if [ -z "$N" ]; then break; fi
      sleep 5
    done
    kubectl --kubeconfig "$VKS_KUBECONFIG" get clusterrolebindings -o json \
      | jq -r '.items[] | select((.metadata.name | startswith("headlamp-")) and (.subjects | length > 0) and all(.subjects[]; .kind == "ServiceAccount" and .namespace == "headlamp")) | .metadata.name' \
      | while read -r B; do kubectl --kubeconfig "$VKS_KUBECONFIG" delete clusterrolebinding "$B" </dev/null; done
    kubectl --kubeconfig "$VKS_KUBECONFIG" get rolebindings -A -o json \
      | jq -r '.items[] | select((.metadata.name | startswith("headlamp-")) and (.subjects | length > 0) and all(.subjects[]; .kind == "ServiceAccount" and .namespace == "headlamp")) | "\(.metadata.namespace) \(.metadata.name)"' \
      | while read -r NS B; do kubectl --kubeconfig "$VKS_KUBECONFIG" -n "$NS" delete rolebinding "$B" </dev/null; done
    if ! USED="$(kubectl --kubeconfig "$VKS_KUBECONFIG" get clusterrolebindings,rolebindings -A -o jsonpath='{range .items[*]}{.roleRef.name}{"\n"}{end}')"; then
      echo "FAILED: cannot read the bindings; the roles stay (see the error above), run this again"
    else
      for R in headlamp-namespace-lister headlamp-kubescape-reports; do
        if printf '%s\n' "$USED" | grep -qx "$R"; then echo "kept: clusterrole ${R}, still used"; else kubectl --kubeconfig "$VKS_KUBECONFIG" delete clusterrole "$R" --ignore-not-found; fi
      done
      if printf '%s\n' "$USED" | grep -qx headlamp-prometheus-query; then echo "kept: role headlamp-prometheus-query, still used"; else kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-monitoring delete role headlamp-prometheus-query --ignore-not-found 2>/dev/null; fi
    fi
    if [ -z "$N" ]; then echo "removed: namespace headlamp is gone"; else echo "NOT YET: namespace headlamp is still there; run this block again in a few minutes"; fi
  fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$SUPERVISOR_CONTEXT = "supervisor"

$VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
  $VCF_USE
  "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
} else {
  vcf addon install delete headlamp --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE -y
  if ($LASTEXITCODE -ne 0) { "(not deleted; on a second run the add-on is already gone, so this goes on)" }
  $N = 'x'
  foreach ($i in 1..60) {
    $R = kubectl --kubeconfig $VKS_KUBECONFIG get namespace headlamp --ignore-not-found -o name
    if ($LASTEXITCODE -eq 0) { $N = $R; if (-not $N) { break } }
    Start-Sleep -Seconds 5
  }
  $HL = { param($o) $o.metadata.name -like 'headlamp-*' -and @($o.subjects).Count -gt 0 -and @($o.subjects | Where-Object { -not ($_.kind -eq 'ServiceAccount' -and $_.namespace -eq 'headlamp') }).Count -eq 0 }
  (kubectl --kubeconfig $VKS_KUBECONFIG get clusterrolebindings -o json | ConvertFrom-Json).items | Where-Object { & $HL $_ } |
    ForEach-Object { kubectl --kubeconfig $VKS_KUBECONFIG delete clusterrolebinding $_.metadata.name }
  (kubectl --kubeconfig $VKS_KUBECONFIG get rolebindings -A -o json | ConvertFrom-Json).items | Where-Object { & $HL $_ } |
    ForEach-Object { kubectl --kubeconfig $VKS_KUBECONFIG -n $_.metadata.namespace delete rolebinding $_.metadata.name }
  $global:LASTEXITCODE = $null
  $RAW = kubectl --kubeconfig $VKS_KUBECONFIG get clusterrolebindings,rolebindings -A -o json
  if ($LASTEXITCODE -ne 0) {
    "FAILED: cannot read the bindings; the roles stay (see the error above), run this again"
  } else {
    $USED = @((($RAW -join "`n") | ConvertFrom-Json).items | ForEach-Object { $_.roleRef.name })
    foreach ($R in 'headlamp-namespace-lister', 'headlamp-kubescape-reports') {
      if ($USED -contains $R) { "kept: clusterrole $R, still used" } else { kubectl --kubeconfig $VKS_KUBECONFIG delete clusterrole $R --ignore-not-found }
    }
    if ($USED -contains 'headlamp-prometheus-query') { "kept: role headlamp-prometheus-query, still used" } else { kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-monitoring delete role headlamp-prometheus-query --ignore-not-found 2>$null }
  }
  if (-not $N) { "removed: namespace headlamp is gone" } else { "NOT YET: namespace headlamp is still there; run this block again in a few minutes" }
}
```

</details>

**Expect:** `Addon 'headlamp' installed in the cluster … has been deleted`, `… deleted` lines for
each binding and role this guide made, and `removed: namespace headlamp is gone`. The namespaces
step 8.1 made for the accounts stay, with whatever runs in them. `kept: … still used`: a binding you
made yourself, for example for an SSO user, still names that role; delete that binding first if you
want it gone. A second run prints `Error: clusterAddon for addon headlamp … not found`, `(not
deleted; …)`, and `removed: …` again.

**If not:** `NOT YET: …`: the add-on is still being removed; run the block again. `FAILED: cannot
read the bindings`: the roles stay; check the kubeconfig and run the block again. An error about
the login at the first line: [renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login).

**Remove Kubescape.** Run this after the block above if you installed Kubescape for its plugin
(step 11.2) and nothing else in the cluster uses it. It uninstalls Kubescape with Helm, then
deletes Kubescape's API registration (so the namespace can go), the namespace `kubescape` and the
definitions Helm keeps (CRDs). You then have a cluster without Kubescape. Set `VKS_CLUSTER` as in
step 2.

**Linux, macOS, WSL (bash or zsh):**

```sh
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

helm --kubeconfig "$VKS_KUBECONFIG" uninstall kubescape -n kubescape
kubectl --kubeconfig "$VKS_KUBECONFIG" delete apiservice v1beta1.spdx.softwarecomposition.kubescape.io --ignore-not-found
kubectl --kubeconfig "$VKS_KUBECONFIG" delete namespace kubescape
kubectl --kubeconfig "$VKS_KUBECONFIG" delete crd clustersecurityexceptions.kubescape.io \
  operatorcommands.kubescape.io rules.kubescape.io runtimerulealertbindings.kubescape.io \
  securityexceptions.kubescape.io servicesscanresults.kubescape.io
```

**Windows (PowerShell):**

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

helm --kubeconfig $VKS_KUBECONFIG uninstall kubescape -n kubescape
kubectl --kubeconfig $VKS_KUBECONFIG delete apiservice v1beta1.spdx.softwarecomposition.kubescape.io --ignore-not-found
kubectl --kubeconfig $VKS_KUBECONFIG delete namespace kubescape
kubectl --kubeconfig $VKS_KUBECONFIG delete crd clustersecurityexceptions.kubescape.io operatorcommands.kubescape.io rules.kubescape.io runtimerulealertbindings.kubescape.io securityexceptions.kubescape.io servicesscanresults.kubescape.io
```

**Expect:** two `[Secret] …` lines that Helm keeps (the namespace takes them), `release "kubescape"
uninstalled`, `namespace "kubescape" deleted` and six
`customresourcedefinition.apiextensions.k8s.io "….kubescape.io" deleted` lines. The API registration
line prints nothing when Helm already removed it.

**If not:** `Release not loaded` or `NotFound`: that part was already removed; the lines after it
still run. `Unauthorized` or no connection: run
[Get the VKS cluster's kubeconfig](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig) first.

**Remove an add-on.** Run this after the blocks above only for an add-on that this guide's step
put in (it printed `Addon '<name>' is being installed`, not `already installed`): Prometheus (step
11.1), Contour (step 10) and cert-manager (step 2), cert-manager last. It first checks that nothing
still uses the add-on, and stops if something does or if it cannot tell: for cert-manager any
certificate or issuer, for Contour any HTTPProxy or Ingress, for Prometheus VCF Operations'
monitoring on the cluster (the Supervisor's label `automated-monitoring` is `enabled`). Only then
it makes your Supervisor login (`SUPERVISOR_CONTEXT` from SUPERVISOR-LOGIN.md) the active one for the VCF CLI
and in its kubeconfig file, which stays after the block, and asks the Supervisor to remove the
add-on. You then have the cluster without that add-on. Set `VSPHERE_NAMESPACE` and `VKS_CLUSTER` as in
step 2, and `ADDON` to `prometheus`, `contour` or `cert-manager`.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
ADDON="prometheus"
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"

case "$ADDON" in
  cert-manager) KIND="certificates.cert-manager.io,issuers.cert-manager.io,clusterissuers.cert-manager.io" ;;
  contour) KIND="httpproxies.projectcontour.io,ingresses.networking.k8s.io" ;;
  prometheus) KIND="monitoring" ;;
  *) KIND="" ;;
esac
if [ -z "$KIND" ]; then
  echo "STOPPED: ADDON is prometheus, contour or cert-manager: $ADDON"
else
  if [ "$KIND" = monitoring ]; then
    USED="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get clusters.cluster.x-k8s.io "$VKS_CLUSTER" -o jsonpath='{.metadata.labels.addons\.kubernetes\.vmware\.com/automated-monitoring}')"; RC=$?
    case "$USED" in enabled) USED="VCF Operations' monitoring is enabled on ${VKS_CLUSTER}" ;; *) USED="" ;; esac
  else
    USED="$(kubectl --kubeconfig "$VKS_KUBECONFIG" get "$KIND" -A -o name)"; RC=$?
  fi
  if [ "$RC" -ne 0 ]; then
    echo "FAILED: cannot check what uses ${ADDON} (see the error above); nothing removed"
  elif [ -n "$USED" ]; then
    printf '%s\n' "$USED"
    echo "DO NOT REMOVE: the cluster still uses ${ADDON} (above)"
  else
    VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
    if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
      printf '%s\n' "$VCF_USE"
      echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
    else
      vcf addon install delete "$ADDON" --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" -y
    fi
  fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$ADDON = "prometheus"
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"

$KIND = switch -CaseSensitive ($ADDON) {
  'cert-manager' { 'certificates.cert-manager.io,issuers.cert-manager.io,clusterissuers.cert-manager.io' }
  'contour' { 'httpproxies.projectcontour.io,ingresses.networking.k8s.io' }
  'prometheus' { 'monitoring' }
  default { '' }
}
if (-not $KIND) {
  "STOPPED: ADDON is prometheus, contour or cert-manager: $ADDON"
} else {
  $global:LASTEXITCODE = $null
  if ($KIND -eq 'monitoring') {
    $LABEL = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE get clusters.cluster.x-k8s.io $VKS_CLUSTER -o jsonpath='{.metadata.labels.addons\.kubernetes\.vmware\.com/automated-monitoring}'
    $USED = @(if ($LABEL -eq 'enabled') { "VCF Operations' monitoring is enabled on $VKS_CLUSTER" })
  } else {
    $USED = @(kubectl --kubeconfig $VKS_KUBECONFIG get $KIND -A -o name)
  }
  if ($LASTEXITCODE -ne 0) {
    "FAILED: cannot check what uses ${ADDON} (see the error above); nothing removed"
  } elseif (@($USED | Where-Object { $_ }).Count -gt 0) {
    $USED
    "DO NOT REMOVE: the cluster still uses ${ADDON} (above)"
  } else {
    $VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
    if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
      $VCF_USE
      "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
    } else {
      vcf addon install delete $ADDON --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE -y
    }
  }
}
```

</details>

**Expect:** `Addon '<ADDON>' installed in the cluster … has been deleted`.

**If not:**
- `DO NOT REMOVE: …`: what it lists still needs the add-on; leave it, or remove those first (their
  own guide's clean-up step).
- `FAILED: cannot check what uses …` with `the server doesn't have a resource type`: the add-on's
  definitions are gone, so it is already removed. With `Unauthorized` or no connection: run
  [Get the VKS cluster's kubeconfig](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig) or
  [renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login) first.
- `Error: clusterAddon for addon <ADDON> … not found`: it is already removed.
- `FAILED: the VCF CLI …` or `Unable to read password from terminal` (Windows: `The handle is
  invalid`): [renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login) and run this again.
- `Forbidden`: you need the edit or owner role on the vSphere Namespace.

The files this guide saved stay in `~/.config/vks-guides/headlamp` (PowerShell:
`$HOME\.config\vks-guides\headlamp`); delete that folder to remove them.

## References

**Official Broadcom, Headlamp and Kubernetes documentation for this guide**

- Broadcom: [KB 446139](https://knowledge.broadcom.com/external/article/446139/guest-cluster-deployment-via-the-local-c.html) (worker VM classes), [VKS Add-ons Release Notes](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/release-notes/vks-addons-release-notes.html) (Headlamp version, support tier), [Install an Add-on Using the VCF CLI](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/managing-vsphere-kuberenetes-service-clusters-and-workloads/managing-add-ons-in-vks-clusters/install-an-add-on-using-the-vcf-cli.html), [Configure an Installed Add-on Using the VCF CLI](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/managing-vsphere-kuberenetes-service-clusters-and-workloads/managing-add-ons-in-vks-clusters/configure-an-installed-add-on-using-vcf-cli.html)
- Headlamp: [Installation](https://headlamp.dev/docs/latest/installation/) (service account tokens), [In-cluster](https://headlamp.dev/docs/latest/installation/in-cluster/)
- Kubernetes: [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) (the `view` and `edit` roles), [kubectl create token](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_create/kubectl_create_token/)
- Contour: [TLS Termination](https://projectcontour.io/docs/1.33/config/tls-termination/) (TLS session passthrough)
- Kubescape: [Installing in your cluster](https://kubescape.io/docs/install-operator/), [kubescape-operator chart](https://artifacthub.io/packages/helm/kubescape/kubescape-operator)
