# Send a VKS cluster's logs to VCF Operations

This installs Broadcom's Fluent Bit add-on (Product tier) on a VKS cluster. Fluent Bit is a small
program that collects the logs of every app on a node and sends them on; an add-on is software
that Broadcom packages and tests for VKS, installed into a cluster from the Supervisor
([ADDONS.md](ADDONS.md)). Fluent Bit runs on every node (each VM of the cluster) and sends the
cluster's logs over HTTPS, with certificate verification, to Log Management in VCF Operations,
where they appear under **Operate** → **Logs**.

The blocks keep their files in `~/.config/vks-guides/logging` (PowerShell:
`$HOME\.config\vks-guides\logging`).

## Prerequisites

- the [VCF CLI](VCF.md) with its plugins, a [Supervisor login](SUPERVISOR-LOGIN.md) and the VKS cluster's
  kubeconfig ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig));
- [kubectl](KUBECTL.md), [curl and openssl](PREREQS.md);
- Log Management's DNS name and the CA certificate (PEM) that signed its certificate, from your
  VCF Operations administrator;
- ingestion authentication not enforced in Log Management (the default).

**The VKS cluster to make.** Any VKS cluster that runs your apps ([CLUSTER.md](CLUSTER.md)):
Fluent Bit runs one pod on every node, and with the release 5.1.2-vmware.1-vks.1 each reserves
0.2 CPU and 256 MiB of memory, so each node needs that much free. Measured on a VKS 3.8 cluster,
sending every container's logs to Loki ([OBSERVABILITY.md](OBSERVABILITY.md#5-send-the-logs-to-loki)): each Fluent Bit pod
used under 0.03 CPU and at most 15 MiB.

The connections this guide needs, for a firewall (all TCP, besides DNS; for a registry, also
the hosts in [Registry hosts](PREREQS.md#registry-hosts-for-a-firewall)):

| from | to | port | for |
|---|---|---|---|
| your machine (laptop or jump box) | the Supervisor's address | 443 | the VCF CLI (steps 1, 4, 7, 8) |
| your machine (laptop or jump box) | the VKS cluster's API address (in its kubeconfig) | 6443 | kubectl (steps 5 to 7) |
| your machine (laptop or jump box) | Log Management's DNS name | 9543 | checking its certificate (step 2) |
| the cluster's nodes | `projects.packages.broadcom.com`, or your own copy of it ([ADDONS.md](ADDONS.md)) | 443 | the Fluent Bit add-on |
| Fluent Bit, on every node | Log Management's DNS name | 9543 | sending the logs |
| the cluster's nodes | `docker.io` | 443 | the test pod's image (step 6) |
| your browser | VCF Operations | 443 | **Operate** → **Logs** (step 6) |

## 1. Find the Fluent Bit release

Run this first, to pick the Fluent Bit version that step 4 installs. It shows the Fluent Bit
versions your Supervisor offers and the add-ons your VKS cluster already has, and changes nothing on
the Supervisor or the cluster. It makes your Supervisor login (`SUPERVISOR_CONTEXT`) the active one
for the VCF CLI and in its kubeconfig file, and that stays after the block. You get the version
names: copy one for step 4. Set `VSPHERE_NAMESPACE` to the cluster's vSphere Namespace and `VKS_CLUSTER`
to the VKS cluster's name.

**Linux, macOS, WSL (bash or zsh):**

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
SUPERVISOR_CONTEXT="supervisor"

VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
  printf '%s\n' "$VCF_USE"
  echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
else
  vcf addon available-releases list --addon-name fluent-bit
  vcf addon install list --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE"
fi
```

**Windows (PowerShell):**

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$SUPERVISOR_CONTEXT = "supervisor"

$VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
  $VCF_USE
  "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
} else {
  vcf addon available-releases list --addon-name fluent-bit
  vcf addon install list --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE
}
```

**Expect:** one or more releases named `fluent-bit.kubernetes.vmware.com.<version>`; copy the newest
one's name for step 4. The cluster's list has no `fluent-bit`.

**If not:**
- `Unauthorized`, `Unable to read password from terminal` (Windows: `The handle is invalid`) or
  `provide credentials`: your Supervisor login ended; run [Renew the Supervisor
  login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login).
- `context … not found`: create the Supervisor context ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#supervisor)).
- The cluster's list already has `fluent-bit`: it is installed; to change where it sends logs,
  see step 7.

## 2. Check Log Management's certificate

Fluent Bit sends logs only to a server it trusts, so first check that you have the right
certificate. Save the CA certificate from your administrator (the file that proves Log Management's
certificate is genuine) as `~/.config/vks-guides/logging/logs-ca.crt` (PowerShell:
`$HOME\.config\vks-guides\logging\logs-ca.crt`). Then run this. It changes nothing, and:

- prints the certificate's fingerprint, a short code to compare with your administrator's;
- connects to Log Management and checks that it answers with a certificate this CA vouches for.

You then know that this CA and this name work; step 3 uses the name, step 5 the CA. Set `LOGS_FQDN`
to Log Management's DNS name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
LOGS_FQDN="logs.example.test"
LOGGING_DIR="$HOME/.config/vks-guides/logging"

CA="$LOGGING_DIR/logs-ca.crt"
if [ ! -s "$CA" ]; then
  echo "FAILED: not found: $CA"
elif ! openssl x509 -in "$CA" -noout -subject -fingerprint -sha256; then
  echo "FAILED: $CA is not a PEM certificate"
else
  H="$(command curl -q -s --cacert "$CA" --capath /dev/null --connect-timeout 20 --max-time 30 -o /dev/null -w '%{http_code}' "https://${LOGS_FQDN}:9543/api/v2/events")"
  echo "Log Management at https://${LOGS_FQDN}:9543 with this CA: http=$H"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$LOGS_FQDN = "logs.example.test"
$LOGGING_DIR = "$HOME\.config\vks-guides\logging"

$CA = "$LOGGING_DIR\logs-ca.crt"
if (-not (Test-Path $CA)) {
  "FAILED: not found: $CA"
} else {
  try {
    $X = New-Object System.Security.Cryptography.X509Certificates.X509Certificate2 $CA
    $F = [BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash($X.RawData))
    "subject=$($X.Subject)"
    "sha256 Fingerprint=$($F.Replace('-', ':'))"
    $H = if ((curl.exe -q -s --ssl-no-revoke --cacert $CA --connect-timeout 20 --max-time 30 -o NUL -D - --suppress-connect-headers "https://${LOGS_FQDN}:9543/api/v2/events" | Out-String) -match '(?s).*HTTP/\S+ (\d{3})') { $Matches[1] } else { '000' }
    "Log Management at https://${LOGS_FQDN}:9543 with this CA: http=$H"
  } catch {
    "FAILED: $CA is not a PEM certificate"
  }
}
```

</details>

**Expect:** the CA's `subject=` and `sha256 Fingerprint=…` (`SHA256 Fingerprint=` on macOS), then an
`http=` code other than `000`: the connection and the certificate are good, whatever the code.

**If not:**
- `http=000` with `logs.example.test`: set `LOGS_FQDN`.
- `http=000`: this machine cannot reach the name on port 9543, or Log Management's certificate
  was not signed by this CA or not issued for this name. Run
  `command curl -q -v --cacert <the CA file> --capath /dev/null https://<the name>:9543/api/v2/events` (Windows: `curl.exe -q -v --ssl-no-revoke --cacert <the CA file> https://<the name>:9543/api/v2/events`) and
  read the error; ask your administrator for the right CA, or a certificate issued for the name.

## 3. Write the values

Run this after step 2, to tell Fluent Bit where to send the logs. It writes the settings file
`values.yaml` on this machine: send to Log Management at `LOGS_FQDN`, over HTTPS, checking its
certificate with the CA from step 2. Running it again replaces the file. Step 4 installs Fluent
Bit with this file. Set `LOGS_FQDN` to Log Management's DNS name; the block writes nothing while it
holds the example name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
LOGS_FQDN="logs.example.test"
LOGGING_DIR="$HOME/.config/vks-guides/logging"

case "$LOGS_FQDN" in ""|logs.example.test) BAD_NAME=1 ;; *) BAD_NAME="" ;; esac
[ -z "$(printf '%s' "$LOGS_FQDN" | LC_ALL=C tr -d 'a-z0-9.-')" ] || BAD_NAME=1
if [ -n "$BAD_NAME" ]; then
  echo "NOT WRITTEN: set LOGS_FQDN to Log Management's DNS name"
else
  mkdir -p "$LOGGING_DIR"
  cat > "$LOGGING_DIR/values.yaml" <<EOF
fluent_bit:
  config:
    outputs: |
      [OUTPUT]
        Name             http
        Match            *
        Host             ${LOGS_FQDN}
        Port             9543
        URI              /api/v2/events
        Format           json
        Json_date_key    timestamp
        Json_date_format epoch_ms
        Header           Content-Type application/json
        tls              On
        tls.verify       On
        tls.ca_file      /etc/ssl/certs/tls_http.crt
  daemonset:
    secretName: tls-ca-cert
EOF
  echo "values: $LOGGING_DIR/values.yaml (Host ${LOGS_FQDN})"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$LOGS_FQDN = "logs.example.test"
$LOGGING_DIR = "$HOME\.config\vks-guides\logging"

if ($LOGS_FQDN -cnotmatch '^[a-z0-9.-]+$' -or $LOGS_FQDN -eq 'logs.example.test') {
  "NOT WRITTEN: set LOGS_FQDN to Log Management's DNS name"
} else {
  New-Item -ItemType Directory -Force -Path $LOGGING_DIR | Out-Null
  $V = @"
fluent_bit:
  config:
    outputs: |
      [OUTPUT]
        Name             http
        Match            *
        Host             $LOGS_FQDN
        Port             9543
        URI              /api/v2/events
        Format           json
        Json_date_key    timestamp
        Json_date_format epoch_ms
        Header           Content-Type application/json
        tls              On
        tls.verify       On
        tls.ca_file      /etc/ssl/certs/tls_http.crt
  daemonset:
    secretName: tls-ca-cert
"@
  [IO.File]::WriteAllText("$LOGGING_DIR\values.yaml", ($V -replace "`r`n", "`n") + "`n")
  "values: $LOGGING_DIR\values.yaml (Host $LOGS_FQDN)"
}
```

</details>

**Expect:** `values: …values.yaml (Host <your Log Management name>)`.

**If not:** `NOT WRITTEN: …`: `LOGS_FQDN` is empty, still `logs.example.test`, or holds more than
lower-case letters, digits, `.` and `-`. Set it to Log Management's DNS name and run it again.

## 4. Install the add-on

Run this after step 3, to put Fluent Bit in your VKS cluster. It asks the Supervisor to install
Broadcom's Fluent Bit add-on in the cluster, with the settings from step 3. It makes your Supervisor
login (`SUPERVISOR_CONTEXT`) the active one for the VCF CLI and in its kubeconfig file, and that
stays after the block. The Supervisor then sets Fluent Bit up on every node; it starts sending once
step 5 gives it the CA. Set `VSPHERE_NAMESPACE` and `VKS_CLUSTER` as in step 1, and `FLUENT_BIT_RELEASE`
to the version name you copied there.

**Linux, macOS, WSL (bash or zsh):**

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
FLUENT_BIT_RELEASE="fluent-bit.kubernetes.vmware.com.5.1.2-vmware.1-vks.1"
LOGGING_DIR="$HOME/.config/vks-guides/logging"
SUPERVISOR_CONTEXT="supervisor"

VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
  printf '%s\n' "$VCF_USE"
  echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
else
  vcf addon install create fluent-bit --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" \
    --addon-release-name "$FLUENT_BIT_RELEASE" -f "$LOGGING_DIR/values.yaml" -y
fi
```

**Windows (PowerShell):**

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$FLUENT_BIT_RELEASE = "fluent-bit.kubernetes.vmware.com.5.1.2-vmware.1-vks.1"
$LOGGING_DIR = "$HOME\.config\vks-guides\logging"
$SUPERVISOR_CONTEXT = "supervisor"

$VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
  $VCF_USE
  "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
} else {
  vcf addon install create fluent-bit --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE --addon-release-name $FLUENT_BIT_RELEASE -f "$LOGGING_DIR\values.yaml" -y
}
```

**Expect:** `Addon 'fluent-bit' is being installed in the cluster …`.

**If not:**
- `not found` for the release: copy its name again from step 1.
- An error that `values.yaml` does not exist (on Linux and macOS: `… values.yaml: no such file
  or directory`): run step 3 first.
- A login error (`Unauthorized`, `Unable to read password from terminal` (Windows:
  `The handle is invalid`), `provide credentials`) or `context … not found`: as in step 1.

## 5. Give Fluent Bit the CA

Run this right after step 4: Fluent Bit does not start until it has the CA certificate from
step 2. It uses the VKS cluster's kubeconfig from SUPERVISOR-LOGIN.md (`~/.kube/<VKS_CLUSTER>.kubeconfig`).
Set `VKS_CLUSTER` as in step 1. This block:

- waits until step 4 has created `tanzu-system-logging`, a namespace inside the VKS cluster (a
  folder for its objects, not a vSphere Namespace), for up to 10 minutes;
- stores the certificate there as `tls-ca-cert`, a Kubernetes Secret (an object that holds
  private data in the cluster); on a rerun it keeps the Secret that is there;
- waits until Fluent Bit runs on every node.

You then have Fluent Bit sending the logs; step 6 checks that they arrive.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
LOGGING_DIR="$HOME/.config/vks-guides/logging"

n=0
until kubectl --kubeconfig "$VKS_KUBECONFIG" get namespace tanzu-system-logging >/dev/null 2>&1 || [ "$n" -ge 40 ]; do
  sleep 15; n=$((n + 1))
done
if ! kubectl --kubeconfig "$VKS_KUBECONFIG" get namespace tanzu-system-logging >/dev/null 2>&1; then
  echo "FAILED: no namespace tanzu-system-logging after 10 minutes (step 4)"
elif kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-logging get secret tls-ca-cert 2>/dev/null \
     || kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-logging create secret generic tls-ca-cert \
          --from-file=tls_http.crt="$LOGGING_DIR/logs-ca.crt" --save-config; then
  kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-logging rollout status daemonset/fluent-bit --timeout=10m
else
  echo "FAILED: Secret not created (see the error above)"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$LOGGING_DIR = "$HOME\.config\vks-guides\logging"

$global:LASTEXITCODE = $null
$n = 0
do {
  if ($n -gt 0) { Start-Sleep 15 }
  kubectl --kubeconfig $VKS_KUBECONFIG get namespace tanzu-system-logging 2>$null | Out-Null
  $n++
} until ($LASTEXITCODE -eq 0 -or $n -gt 40)
if ($LASTEXITCODE -ne 0) {
  "FAILED: no namespace tanzu-system-logging after 10 minutes (step 4)"
} else {
  kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-logging get secret tls-ca-cert 2>$null
  if ($LASTEXITCODE -ne 0) {
    kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-logging create secret generic tls-ca-cert --from-file=tls_http.crt="$LOGGING_DIR\logs-ca.crt" --save-config
  }
  if ($LASTEXITCODE -eq 0) {
    kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-logging rollout status daemonset/fluent-bit --timeout=10m
  } else {
    "FAILED: Secret not created (see the error above)"
  }
}
```

</details>

**Expect:** `secret/tls-ca-cert created` (or, on a rerun, the existing `tls-ca-cert` listed), then
`daemon set "fluent-bit" successfully rolled out`.

**If not:** the rollout times out: run
`kubectl --kubeconfig <the VKS kubeconfig> -n tanzu-system-logging get pods` and `describe` the
one that is not `Running`.

## 6. Check that logs arrive

Run this after step 5 (and after step 7), to prove that the logs reach VCF Operations. It runs a
pod (the smallest thing Kubernetes runs: here one container) in the cluster's namespace `default`
that writes a line with a unique word into the cluster's logs, waits 30 seconds, shows the pod's
log and what Fluent Bit reports about sending, and deletes the pod. You get the word to search for
in VCF Operations, as the text below the block says. Set `VKS_CLUSTER` as in step 1.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

WORD="vks-guides-$(date +%s)"
kubectl --kubeconfig "$VKS_KUBECONFIG" -n default delete pod log-check --ignore-not-found
kubectl --kubeconfig "$VKS_KUBECONFIG" -n default apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: log-check
spec:
  restartPolicy: Never
  securityContext:
    runAsNonRoot: true
    runAsUser: 65534
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: log-check
      image: busybox:1.37
      args: ["echo", "$WORD"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
EOF
echo "search for: $WORD"
sleep 30
kubectl --kubeconfig "$VKS_KUBECONFIG" -n default logs log-check
if F="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-logging logs daemonset/fluent-bit --since=5m)"; then
  F="$(printf '%s\n' "$F" | grep -E 'HTTP status|error|warn' | tail -5)"
  if [ -n "$F" ]; then printf '%s\n' "$F"; else echo "FAILED: no HTTP status line from Fluent Bit in the last 5 minutes"; fi
else
  echo "FAILED: cannot read Fluent Bit's log (see the error above)"
fi
kubectl --kubeconfig "$VKS_KUBECONFIG" -n default delete pod log-check
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

$WORD = "vks-guides-$([DateTimeOffset]::UtcNow.ToUnixTimeSeconds())"
kubectl --kubeconfig $VKS_KUBECONFIG -n default delete pod log-check --ignore-not-found
@"
apiVersion: v1
kind: Pod
metadata:
  name: log-check
spec:
  restartPolicy: Never
  securityContext:
    runAsNonRoot: true
    runAsUser: 65534
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: log-check
      image: busybox:1.37
      args: ["echo", "$WORD"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
"@ | kubectl --kubeconfig $VKS_KUBECONFIG -n default apply -f -
"search for: $WORD"
Start-Sleep 30
kubectl --kubeconfig $VKS_KUBECONFIG -n default logs log-check
$global:LASTEXITCODE = $null
$F = kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-logging logs daemonset/fluent-bit --since=5m
if ($LASTEXITCODE -ne 0) {
  "FAILED: cannot read Fluent Bit's log (see the error above)"
} else {
  $F = @($F | Select-String 'HTTP status|error|warn' | Select-Object -Last 5)
  if ($F.Count -gt 0) { $F } else { "FAILED: no HTTP status line from Fluent Bit in the last 5 minutes" }
}
kubectl --kubeconfig $VKS_KUBECONFIG -n default delete pod log-check
```

</details>

Then in VCF Operations, open **Operate** → **Logs**, set the time range to the last 15 minutes
and search for the word the block printed.

**Expect:** `pod/log-check created`, `search for: vks-guides-…`, the word itself (the pod's log),
Fluent Bit lines with `HTTP status=200`, and the word in **Operate** → **Logs** within a few
minutes.

**If not:**
- `HTTP status=401` or another `4xx`: Log Management refuses the logs; ask your administrator
  whether ingestion authentication is enforced (this guide needs it not enforced).
- `HTTP status=200` but the word is not in **Operate** → **Logs**: widen the time range; then ask
  your administrator whether ingestion authentication is enforced, which drops logs without a
  token.
- `no upstream connections available` or a `tls` error: the nodes cannot reach Log Management on
  port 9543, or the Secret holds the wrong CA (save the right one as step 2 says, then run step 7).
- The pod's log says `waiting to start`: the nodes cannot pull `busybox:1.37` from `docker.io`;
  the Fluent Bit lines still apply.
- `FAILED: no HTTP status line from Fluent Bit`: Fluent Bit sent nothing; check that step 5 ended with
  the rollout done. `FAILED: cannot read Fluent Bit's log`: the error above it says why.

## 7. Change the destination (optional)

Run this when the logs must go to a different Log Management, or its CA changed. First run steps 2
and 3 with the new CA or name. Then this block replaces the CA certificate in the Secret
`tls-ca-cert`, asks the Supervisor to give Fluent Bit the new settings from step 3, and restarts
Fluent Bit. It makes your Supervisor login (`SUPERVISOR_CONTEXT`) the active one for the VCF CLI and
in its kubeconfig file, and that stays after the block. You then have the logs going to the new Log
Management: check with step 6. Set `VSPHERE_NAMESPACE` and `VKS_CLUSTER` as in step 1. If you also send
logs to Loki ([OBSERVABILITY.md](OBSERVABILITY.md#5-send-the-logs-to-loki) step 5), this block replaces those settings too:
run that step 5 again afterwards, with `LOGS_FQDN` set to the new name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
LOGGING_DIR="$HOME/.config/vks-guides/logging"
SUPERVISOR_CONTEXT="supervisor"

CA="$LOGGING_DIR/logs-ca.crt"
if [ ! -f "$CA" ] || [ ! -s "$CA" ]; then
  echo "FAILED: not found: $CA (step 2)"
else
  kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-logging create secret generic tls-ca-cert \
    --from-file=tls_http.crt="$CA" --dry-run=client -o yaml \
    | kubectl --kubeconfig "$VKS_KUBECONFIG" apply -f -
  VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
  if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
    printf '%s\n' "$VCF_USE"
    echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
  else
    if vcf addon install update fluent-bit --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" \
         -f "$LOGGING_DIR/values.yaml" -y; then
      sleep 30
      kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-logging rollout restart daemonset/fluent-bit
      kubectl --kubeconfig "$VKS_KUBECONFIG" -n tanzu-system-logging rollout status daemonset/fluent-bit --timeout=10m
    else
      echo "FAILED: add-on update (see the error above)"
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
$LOGGING_DIR = "$HOME\.config\vks-guides\logging"
$SUPERVISOR_CONTEXT = "supervisor"

$CA = "$LOGGING_DIR\logs-ca.crt"
if (-not (Test-Path $CA -PathType Leaf) -or (Get-Item $CA).Length -eq 0) {
  "FAILED: not found: $CA (step 2)"
} else {
  kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-logging create secret generic tls-ca-cert --from-file=tls_http.crt="$CA" --dry-run=client -o yaml |
    kubectl --kubeconfig $VKS_KUBECONFIG apply -f -
  $VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
  if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
    $VCF_USE
    "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
  } else {
    vcf addon install update fluent-bit --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE -f "$LOGGING_DIR\values.yaml" -y
    if ($LASTEXITCODE -eq 0) {
      Start-Sleep 30
      kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-logging rollout restart daemonset/fluent-bit
      kubectl --kubeconfig $VKS_KUBECONFIG -n tanzu-system-logging rollout status daemonset/fluent-bit --timeout=10m
    } else {
      "FAILED: add-on update (see the error above)"
    }
  }
}
```

</details>

**Expect:** `secret/tls-ca-cert configured` (or `unchanged`), `Addon 'fluent-bit' in the cluster …
is being updated`, `daemonset.apps/fluent-bit restarted`, then
`daemon set "fluent-bit" successfully rolled out`. Wait a minute, as the pods may restart once more,
then run step 6 again.

**If not:**
- `FAILED: not found`: save the CA as step 2 says.
- `FAILED: add-on update`: the error above it says why.
- A login error (`Unauthorized`, `Unable to read password from terminal` (Windows:
  `The handle is invalid`), `provide credentials`) or `context … not found`: as in step 1.

## 8. Uninstall (optional)

Run this when the cluster's logs should stop going to VCF Operations. It asks the Supervisor to
remove the Fluent Bit add-on from your VKS cluster. It makes your Supervisor login
(`SUPERVISOR_CONTEXT`) the active one for the VCF CLI and in its kubeconfig file, and that stays
after the block. You then have a cluster without Fluent Bit. If you also send logs to Loki
([OBSERVABILITY.md](OBSERVABILITY.md#5-send-the-logs-to-loki) step 5), this stops those too. Set `VSPHERE_NAMESPACE` and
`VKS_CLUSTER` as in step 1.

**Linux, macOS, WSL (bash or zsh):**

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
SUPERVISOR_CONTEXT="supervisor"

VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
  printf '%s\n' "$VCF_USE"
  echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
else
  vcf addon install delete fluent-bit --cluster-name "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" -y
fi
```

**Windows (PowerShell):**

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$SUPERVISOR_CONTEXT = "supervisor"

$VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
  $VCF_USE
  "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
} else {
  vcf addon install delete fluent-bit --cluster-name $VKS_CLUSTER -n $VSPHERE_NAMESPACE -y
}
```

**Expect:** `Addon 'fluent-bit' installed in the cluster … has been deleted`; the Fluent Bit pods go
away within a minute.

**If not:** a login error (`Unauthorized`, `Unable to read password from terminal` (Windows:
`The handle is invalid`), `provide credentials`) or `context … not found`: as in step 1.

## References

**Official Broadcom documentation (VCF 9.1 and 9.0) for this guide**

- [Install Fluent Bit Addon using VCF CLI](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-0/managing-vsphere-kuberenetes-service-clusters-and-workloads/installing-standard-packages-on-tkg-service-clusters/installing-standard-packages-on-tkg-cluster-using-tkr-for-vsphere-8-x/install-fluent-bit/install-fluent-bit-addon.html) (VCF 9.0 page; there is no 9.1 copy)
- [Fluent Bit Package Reference](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-0/managing-vsphere-kuberenetes-service-clusters-and-workloads/installing-standard-packages-on-tkg-service-clusters/standard-package-reference/fluent-bit-package-reference.html) (the values and the CA Secret; VCF 9.0 page)
- [VKS Add-ons Release Notes](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/release-notes/vks-addons-release-notes.html) (Fluent Bit versions and support tier)
- [Log Collection Architecture](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/infrastructure-operations/log-analysis/centralized-log-collection-architecture.html) (Log Management in VCF Operations)
- [Set up the Windows system to collect logs in VCF Operations](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/infrastructure-operations/log-analysis/overview-of-log-management-agents/install-fluent-bit-on-windows-server-for-vcf-operations-for-logs.html) (the Fluent Bit output this guide uses)
- [Agent Authentication for Log Ingestion](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-9-0-and-later/9-1/infrastructure-operations/log-analysis/overview-of-log-management-agents/agent-authentication-for-log-ingestion.html)

Back to [README](../README.md).
