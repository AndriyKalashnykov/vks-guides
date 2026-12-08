# Run Nexus Repository in a VKS cluster

Nexus Repository is a server for packages and container images: a registry. An image is an app
packed with everything it needs to run; a cluster starts it as containers. This runs Nexus
Repository Community Edition, with a PostgreSQL database for its data, in a VKS cluster, gives it
an HTTPS certificate and an address, creates a Docker repository (a folder of images in Nexus)
with a user that may push and one that may only pull, and lets VKS clusters pull images from it.

> [!NOTE]
> **Why plain manifests, not Helm.** Sonatype's maintained chart,
> [nxrm-ha](https://github.com/sonatype/nxrm3-ha-repository/blob/main/nxrm-ha/README.md), is for the
> paid Pro edition; the old chart is [unsupported](https://github.com/sonatype/nxrm3-helm-repository).

Nexus is reached at one address, `NEXUS_REGISTRY`: its load balancer IP address (step 4), or a DNS
name you point at it. Every block, image name and VKS cluster uses that same value. Images are
named `<NEXUS_REGISTRY>/<repository>/<image>:<tag>`, all on port 443 (Sonatype's path-based
routing). The registry-wide image list (`/v2/_catalog`) is not available this way: tools that list
all images, such as a search box in a deployment tool, find nothing, while each repository's own
list works.

Run the steps in order. Who does what:

- a vCenter administrator: the VM class for the cluster (Prerequisites);
- you, the administrator of Nexus's cluster: steps 1 to 9, 12 and 13;
- everyone who pushes images: step 10;
- the administrator of each VKS cluster that pulls from Nexus: step 11.

## Prerequisites

- a VKS cluster for Nexus, made as below;
- the [VCF CLI](VCF.md) with the context `SUPERVISOR_CONTEXT` ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md)),
  for the cert-manager add-on (step 2), and the Supervisor kubeconfig
  `~/.kube/<SUPERVISOR_CONTEXT>.kubeconfig` for step 11;
- [kubectl](KUBECTL.md), [jq, curl and openssl](PREREQS.md), and
  [podman or docker](PREREQS.md#podman-and-docker-optional) for step 10;
- one free load-balancer address, for Nexus (step 4).

Sizing. Sonatype recommends, for its smallest profile (XS, up to 100 requests a second),
4 vCPUs and 16 GiB of memory for Nexus, with at most two-thirds of the memory given to Nexus
([System requirements](https://help.sonatype.com/en/sonatype-nexus-repository-system-requirements.html)):
the VM class `best-effort-large` (4 CPUs, 16 GB). This guide's manifests ask for 0.5 CPU and
3 GiB for Nexus (at most 4 GiB), 0.1 CPU and 512 MiB for PostgreSQL (at most 1 GiB) and a little
for nginx, so by those requests the smallest worker they fit on is `best-effort-medium` (2 CPUs,
8 GB). On such a worker Nexus used about 1.2 GiB and under 0.1 CPU at rest, and up to 1.9 GiB and
0.9 CPU while images were pushed and pulled.
The Community Edition stops adding new components above 40,000 components or 100,000 requests a
day ([3.87.0 release notes](https://help.sonatype.com/en/sonatype-nexus-repository-3-87-0-release-notes.html)).

The cluster for Nexus:

1. Its vSphere Namespace offers the VM class `best-effort-medium` or larger
   ([NAMESPACE.md step 8](NAMESPACE.md#8-check-the-namespace) lists them under `VM classes:`; a
   vCenter administrator adds one with [NAMESPACE.md step 6](NAMESPACE.md#6-add-the-vm-classes)).
2. Create the cluster with
   [CLUSTER.md step 9](CLUSTER.md#9-create-the-cluster-with-kubectl-and-a-yaml-file), with that
   `vmClass`, one control-plane node and one worker (`replicas: 1` for both). Nexus's volumes take
   25 GiB (20 GiB for images, 5 GiB for PostgreSQL) on top of the nodes
   ([CLUSTER.md step 2](CLUSTER.md#2-choose-a-name-and-the-values)).
   To change its size later, see [CLUSTER.md step 10](CLUSTER.md#10-resize-the-cluster-optional).
3. Save its kubeconfig as `~/.kube/<cluster name>.kubeconfig`
   ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig)); it is `<file>` in the **If not:** lines.

The connections this guide needs, for a firewall (all TCP, besides DNS; for a registry, also
[its other hosts](PREREQS.md#registry-hosts-for-a-firewall)):

| from | to | port | for |
|---|---|---|---|
| your machine (laptop or jump box) | the Supervisor's address | 443 | the VCF CLI (step 2), kubectl with the Supervisor kubeconfig (step 11) |
| your machine (laptop or jump box) | the VKS cluster's API address (in its kubeconfig) | 6443 | kubectl (steps 1 to 8, 12 and 13) |
| your machine (laptop or jump box) | each pulling VKS cluster's API address (its kubeconfig) | 6443 | the Secret and the test pod (step 11) |
| the cluster's nodes | `projects.packages.broadcom.com` | 443 | the cert-manager add-on (step 2) |
| the cluster's nodes | `docker.io` | 443 | the Nexus, PostgreSQL and TLS proxy images (step 6) |
| your machine (laptop or jump box) | Nexus's address (step 4) | 443 | Nexus's REST API (steps 7 to 9), login and push (step 10) |
| your machine (laptop or jump box) | `docker.io` | 443 | the test image (step 10) |
| the nodes of the VKS clusters that pull from Nexus | Nexus's address | 443 | pulling images (step 11) |

## 1. Check the cluster

Run this first, before anything is installed, to see whether the cluster has room for Nexus. It
changes nothing: it checks that the nodes (the cluster's VMs) are ready, the free memory, CPU and
image disk on each worker, that the cluster has a default storage class (the vSphere storage policy
its volumes, its disks, come from), and that no namespace `nexus` (a namespace inside the VKS
cluster, not a vSphere Namespace) exists yet. You get one line per worker to compare with what
Nexus needs (**Expect:**). Nexus, PostgreSQL, the TLS proxy and the cert-manager add-on of step 2
ask for about 0.73 CPU and 3.7 GiB of memory; pods already in the `nexus` and `cert-manager`
namespaces are not counted as using any. Set `VKS_CLUSTER` to Nexus's cluster's name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-nexus-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

WORKERS='!node-role.kubernetes.io/control-plane'
if ! command -v kubectl >/dev/null 2>&1; then echo "MISSING: kubectl (KUBECTL.md)"
elif ! command -v jq >/dev/null 2>&1; then echo "MISSING: jq (PREREQS.md)"
elif [ ! -s "$VKS_KUBECONFIG" ]; then echo "MISSING: $VKS_KUBECONFIG (SUPERVISOR-LOGIN.md)"
elif kubectl --kubeconfig "$VKS_KUBECONFIG" get nodes -o wide \
     && N="$(kubectl --kubeconfig "$VKS_KUBECONFIG" get nodes -l "$WORKERS" --no-headers -o 'custom-columns=NAME:.metadata.name,MEM:.status.allocatable.memory,CPU:.status.allocatable.cpu')" \
     && PODS="$(kubectl --kubeconfig "$VKS_KUBECONFIG" get pods -A --field-selector=status.phase!=Succeeded,status.phase!=Failed --no-headers -o 'custom-columns=NS:.metadata.namespace,NODE:.spec.nodeName,MEM:.spec.containers[*].resources.requests.memory,CPU:.spec.containers[*].resources.requests.cpu')" \
     && J="$(kubectl --kubeconfig "$VKS_KUBECONFIG" get storageclass -o json)"; then
  [ -n "$N" ] || echo "NO WORKER: this cluster has no worker node"
  { printf '%s\n' "$PODS" | sed 's/^/P /'; printf '%s\n' "$N" | sed 's/^/N /'; } | awk '
    function b(v) { if (v ~ /Ki$/) return v * 1024; if (v ~ /Mi$/) return v * 1048576; if (v ~ /Gi$/) return v * 1073741824
      if (v ~ /k$/) return v * 1000; if (v ~ /M$/) return v * 1000000; if (v ~ /G$/) return v * 1000000000; return v + 0 }
    function c(v) { if (v ~ /m$/) return v / 1000; return v + 0 }
    $1 == "P" && $2 != "nexus" && $2 != "cert-manager" {
                n = split($4, a, ","); for (i = 1; i <= n; i++) if (a[i] != "<none>") r[$3] += b(a[i])
                n = split($5, a, ","); for (i = 1; i <= n; i++) if (a[i] != "<none>") q[$3] += c(a[i]) }
    $1 == "N" && NF == 4 { printf "%s %.1f %.2f\n", $2, (b($3) - r[$2]) / 1073741824, c($4) - q[$2] }' \
  | while read -r W MEM_FREE C; do
      D="$(kubectl --kubeconfig "$VKS_KUBECONFIG" get --raw "/api/v1/nodes/$W/proxy/stats/summary" </dev/null | jq '.node.runtime.imageFs.availableBytes / 1073741824 | floor')"
      echo "worker $W: $MEM_FREE GiB memory free, $C CPU free, ${D:-?} GiB image disk free"
    done
  echo "default storage class: $(printf '%s' "$J" | jq -r '[.items[] | select(.metadata.annotations["storageclass.kubernetes.io/is-default-class"] == "true") | .metadata.name] | if length == 0 then "NONE" else join(" ") end')"
  kubectl --kubeconfig "$VKS_KUBECONFIG" get namespace nexus 2>/dev/null && echo "NOTE: namespace nexus exists already"
else
  echo "FAILED: cannot read the cluster (see the error above)"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-nexus-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

$global:LASTEXITCODE = $null; $MISS = $false
if (-not (Get-Command kubectl -ErrorAction SilentlyContinue)) { "MISSING: kubectl (KUBECTL.md)"; $MISS = $true; $global:LASTEXITCODE = 1 } elseif (-not (Test-Path $VKS_KUBECONFIG)) { "MISSING: $VKS_KUBECONFIG (SUPERVISOR-LOGIN.md)"; $MISS = $true; $global:LASTEXITCODE = 1 } else { kubectl --kubeconfig $VKS_KUBECONFIG get nodes -o wide }
if ($LASTEXITCODE -eq 0) { $N = @(kubectl --kubeconfig $VKS_KUBECONFIG get nodes -l '!node-role.kubernetes.io/control-plane' --no-headers -o 'custom-columns=NAME:.metadata.name,MEM:.status.allocatable.memory,CPU:.status.allocatable.cpu') }
if ($LASTEXITCODE -eq 0) { $P = @(kubectl --kubeconfig $VKS_KUBECONFIG get pods -A '--field-selector=status.phase!=Succeeded,status.phase!=Failed' --no-headers -o 'custom-columns=NS:.metadata.namespace,NODE:.spec.nodeName,MEM:.spec.containers[*].resources.requests.memory,CPU:.spec.containers[*].resources.requests.cpu') }
if ($LASTEXITCODE -eq 0) { $J = kubectl --kubeconfig $VKS_KUBECONFIG get storageclass -o json | Out-String }
if ($LASTEXITCODE -eq 0) {
  function B($v) { if ($v -cmatch '^([\d.]+)(Ki|Mi|Gi|k|M|G)?$') { [double]$Matches[1] * @{ '' = 1; 'Ki' = 1KB; 'Mi' = 1MB; 'Gi' = 1GB; 'k' = 1e3; 'M' = 1e6; 'G' = 1e9 }[[string]$Matches[2]] } else { 0 } }
  function C($v) { if ($v -cmatch '^([\d.]+)m$') { [double]$Matches[1] / 1000 } elseif ($v -cmatch '^[\d.]+$') { [double]$v } else { 0 } }
  if (-not $N) { "NO WORKER: this cluster has no worker node" }
  $R = @{}; $Q = @{}
  foreach ($l in $P) {
    $f = -split $l
    if ($f[0] -eq 'nexus' -or $f[0] -eq 'cert-manager') { continue }
    foreach ($c in ($f[2] -split ',')) { if ($c -and $c -ne '<none>') { $R[$f[1]] += (B $c) } }
    foreach ($c in ($f[3] -split ',')) { if ($c -and $c -ne '<none>') { $Q[$f[1]] += (C $c) } }
  }
  foreach ($l in $N) {
    $f = -split $l
    $S = kubectl --kubeconfig $VKS_KUBECONFIG get --raw "/api/v1/nodes/$($f[0])/proxy/stats/summary" | Out-String | ConvertFrom-Json
    $A = if ($S) { $S.node.runtime.imageFs.availableBytes }
    $DISK = if ($null -ne $A) { [math]::Floor($A / 1GB) } else { '?' }
    "worker $($f[0]): $([math]::Round(((B $f[1]) - $R[$f[0]]) / 1GB, 1)) GiB memory free, $([math]::Round((C $f[2]) - $Q[$f[0]], 2)) CPU free, $DISK GiB image disk free"
  }
  $D = @((ConvertFrom-Json $J).items | Where-Object { $_.metadata.annotations.'storageclass.kubernetes.io/is-default-class' -eq 'true' } | ForEach-Object { $_.metadata.name })
  "default storage class: $(if ($D.Count) { $D -join ' ' } else { 'NONE' })"
  kubectl --kubeconfig $VKS_KUBECONFIG get namespace nexus 2>$null
  if ($LASTEXITCODE -eq 0) { "NOTE: namespace nexus exists already" }
} elseif (-not $MISS) {
  "FAILED: cannot read the cluster (see the error above)"
}
```

</details>

**Expect:** each node `Ready`, a `worker …: … GiB memory free, … CPU free, … GiB image disk free`
line per worker, and `default storage class:` and a class name. Nexus needs a worker with at least
0.8 CPU, 3.8 GiB memory and 4 GiB image disk free (on a worker with its own, larger image disk:
1.3 GiB plus 15% of that disk).

**If not:**
- No worker with that much free: use a larger VM class, or give the worker its own disk for
  container images with the `workers:` part in [CICD.md's Prerequisites](CICD.md#prerequisites).
- `? GiB image disk free`: the node's statistics could not be read (the error above says why; after
  `Forbidden`, your kubeconfig may not read them); ask the cluster's administrator whether a worker
  has 4 GiB free.
- `NO WORKER`: set the node pool's `replicas` to 1 ([CLUSTER.md](CLUSTER.md#10-resize-the-cluster-optional) step 10).
- `default storage class: NONE`: give the cluster a default class as in [CLUSTER.md](CLUSTER.md#9-create-the-cluster-with-kubectl-and-a-yaml-file),
  step 9's `defaultStorageClass`.
- `NOTE: namespace nexus exists already`: Nexus may be installed; steps 3 to 6 keep what exists.

## 2. Install cert-manager

Nexus's HTTPS certificate (step 5) comes from cert-manager, a Broadcom add-on of the VKS cluster
([what add-ons are](ADDONS.md)). Run
[KEYCLOAK-VKS.md step 2](KEYCLOAK-VKS.md#2-install-cert-manager) once, with `VKS_CLUSTER` changed
from `my-keycloak-cluster` to Nexus's cluster and `VSPHERE_NAMESPACE` to its vSphere Namespace. When
the add-on is there already, it changes nothing.

**Expect:** as in that step: `condition met` for the three cert-manager deployments, or
`cert-manager: already installed`.

## 3. Create the namespace and the database password

Run this once, after step 2, to make the place Nexus runs in and its database password. It creates
the namespace `nexus` (a namespace inside the VKS cluster, not a vSphere Namespace; it is not
listed under Supervisor Management → Namespaces), which allows only pods that follow the
`restricted` Pod Security Standard (the strictest Kubernetes rules for what a pod may do), and a
Secret `nexus-db` (the cluster's way to store a password) with a random password for PostgreSQL.
You get the namespace and the password, which step 6 gives PostgreSQL and Nexus; nothing prints
it. Running it again keeps a Secret that exists: PostgreSQL keeps the password it was first given.
Set `VKS_CLUSTER` to Nexus's cluster's name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-nexus-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

vks_kubectl() { kubectl --kubeconfig "$VKS_KUBECONFIG" "$@"; }
if ! command -v kubectl >/dev/null 2>&1; then echo "MISSING: kubectl (KUBECTL.md)"
else
  vks_kubectl create namespace nexus --dry-run=client -o yaml | vks_kubectl apply -f - >/dev/null \
    && vks_kubectl label namespace nexus --overwrite pod-security.kubernetes.io/enforce=restricted \
         pod-security.kubernetes.io/audit=restricted pod-security.kubernetes.io/warn=restricted
  DB_PASSWORD=
  if vks_kubectl -n nexus get secret nexus-db >/dev/null 2>&1; then
    echo "secret nexus-db: exists, kept"
  elif ! DB_PASSWORD="$(openssl rand -hex 24)" || [ ${#DB_PASSWORD} -ne 48 ]; then
    echo "FAILED: no password made: openssl (PREREQS.md)"
  else
    printf 'apiVersion: v1\nkind: Secret\nmetadata:\n  name: nexus-db\nstringData:\n  username: nexus\n  password: %s\n' "$DB_PASSWORD" \
      | vks_kubectl -n nexus create -f -
  fi
fi
unset DB_PASSWORD
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-nexus-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

function kc { $input | kubectl --kubeconfig $VKS_KUBECONFIG @args }
$global:LASTEXITCODE = $null
if (-not (Get-Command kubectl -ErrorAction SilentlyContinue)) { "MISSING: kubectl (KUBECTL.md)" } else {
  kc create namespace nexus --dry-run=client -o yaml | kc apply -f - | Out-Null
  kc label namespace nexus --overwrite pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/audit=restricted pod-security.kubernetes.io/warn=restricted
  kc -n nexus get secret nexus-db 2>$null | Out-Null
  if ($LASTEXITCODE -eq 0) {
    "secret nexus-db: exists, kept"
  } else {
    $B = New-Object byte[] 24; [Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($B)
    $P = ($B | ForEach-Object { $_.ToString('x2') }) -join ''
    @('apiVersion: v1', 'kind: Secret', 'metadata:', '  name: nexus-db', 'stringData:', '  username: nexus', "  password: $P") | kc -n nexus create -f -
    Remove-Variable P
  }
}
```

</details>

**Expect:** `namespace/nexus labeled` (or `not labeled` when run again), then
`secret/nexus-db created` (or `exists, kept`).

**If not:** `Error from server (Forbidden)`: the kubeconfig is not the cluster's administrator file.

## 4. Create the Service and get Nexus's address

Run this before step 5, because Nexus's certificate needs Nexus's address. It creates Nexus's
Service (what gives Nexus its address), which gets an address from the Supervisor's load balancer,
port 443, and prints that address; Nexus itself starts in step 6. You get Nexus's address, for
`NEXUS_REGISTRY` (**Expect:**). Running it again keeps the Service and its address. Set
`VKS_CLUSTER` to Nexus's cluster's name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-nexus-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

cat <<'EOF' | kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus apply -f -
apiVersion: v1
kind: Service
metadata:
  name: nexus
spec:
  type: LoadBalancer
  selector:
    app: nexus
  ports:
    - name: https
      port: 443
      targetPort: 8443
EOF
IP=""
for i in $(seq 60); do
  IP="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus get service nexus -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
  [ -n "$IP" ] && break
  sleep 5
done
if [ -n "$IP" ]; then echo "Nexus's address: $IP"; else echo "FAILED: no load balancer address in 5 minutes"; fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-nexus-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

@'
apiVersion: v1
kind: Service
metadata:
  name: nexus
spec:
  type: LoadBalancer
  selector:
    app: nexus
  ports:
    - name: https
      port: 443
      targetPort: 8443
'@ | kubectl --kubeconfig $VKS_KUBECONFIG -n nexus apply -f -
$IP = ''
foreach ($i in 1..60) {
  $IP = kubectl --kubeconfig $VKS_KUBECONFIG -n nexus get service nexus -o 'jsonpath={.status.loadBalancer.ingress[0].ip}'
  if ($IP) { break }
  Start-Sleep 5
}
if ($IP) { "Nexus's address: $IP" } else { "FAILED: no load balancer address in 5 minutes" }
```

</details>

**Expect:** `service/nexus created` (`unchanged` when run again), then `Nexus's address:` and an IP
address. Use it as `NEXUS_REGISTRY` from here on, or create a DNS record (type A) for a name with
this address, in the DNS that your machine, the pushers' machines and the VKS cluster nodes use,
and use the name.

**If not:** `FAILED: no load balancer address`: the cluster has no free load balancer address. With
the Foundation Load Balancer, the vSphere Client shows the Supervisor's range (not which addresses
are free): **Supervisor Management** → **Supervisors** → your Supervisor → **Configure** →
**Supervisor** → **Network** → **Load Balancer** → **Virtual Server Network** → **VIEW DETAILS** →
**Virtual IP Address Range(s)**. With NSX or Avi, the range is in that load balancer's own
settings.

**If the address changes:** the address stays while the Service exists; deleting the Service gives
its address back, and a new Service can get another one: then step 5, step 7 and every image name,
login and VKS cluster that uses the old address must change.

## 5. Make Nexus's certificate

Run this after step 4: podman, docker and the VKS clusters reach Nexus over HTTPS, which needs a
certificate for Nexus's address. It makes a CA (certificate authority) of your own with
cert-manager, valid for 10 years, and from it a certificate for Nexus's address from step 4, for
`NEXUS_REGISTRY` when it is a DNS name, and for Nexus's name inside the cluster. You get the Secrets
`nexus-ca` and `nexus-tls` in the namespace `nexus`: step 6 gives the certificate to Nexus, and
step 7 saves the CA. Set `VKS_CLUSTER` to Nexus's cluster's name and `NEXUS_REGISTRY` to the
address step 4 printed, or the DNS name for it.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-nexus-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
NEXUS_REGISTRY="192.168.10.50"

IP="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus get service nexus -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
NAMES="    - nexus.nexus.svc"
if printf '%s\n' "$NEXUS_REGISTRY" | grep -Eqx '[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+'; then IS_IP=1; else IS_IP=""; NAMES="    - ${NEXUS_REGISTRY}
${NAMES}"; fi
if [ -z "$IP" ]; then
  echo "FAILED: the Service nexus has no address (step 4)"
elif [ -n "$IS_IP" ] && [ "$NEXUS_REGISTRY" != "$IP" ]; then
  echo "STOPPED: NEXUS_REGISTRY is $NEXUS_REGISTRY, but Nexus's address is $IP"
else
cat <<EOF | kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus apply -f - \
  && kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus wait --for=condition=Ready certificate --all --timeout=3m
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: nexus-selfsigned
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: nexus-ca
spec:
  isCA: true
  commonName: Nexus CA
  duration: 87600h
  secretName: nexus-ca
  privateKey:
    algorithm: ECDSA
    size: 256
  issuerRef:
    name: nexus-selfsigned
    kind: Issuer
---
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: nexus-ca
spec:
  ca:
    secretName: nexus-ca
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: nexus-tls
spec:
  secretName: nexus-tls
  commonName: ${NEXUS_REGISTRY}
  ipAddresses:
    - ${IP}
  dnsNames:
${NAMES}
  usages:
    - server auth
  issuerRef:
    name: nexus-ca
    kind: Issuer
EOF
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-nexus-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$NEXUS_REGISTRY = "192.168.10.50"

$global:LASTEXITCODE = $null
$IP = kubectl --kubeconfig $VKS_KUBECONFIG -n nexus get service nexus -o 'jsonpath={.status.loadBalancer.ingress[0].ip}'
$IS_IP = $NEXUS_REGISTRY -match '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$'
$NAMES = if ($IS_IP) { "    - nexus.nexus.svc" } else { "    - $NEXUS_REGISTRY`n    - nexus.nexus.svc" }
if (-not $IP) { "FAILED: the Service nexus has no address (step 4)" } elseif ($IS_IP -and $NEXUS_REGISTRY -ne $IP) { "STOPPED: NEXUS_REGISTRY is $NEXUS_REGISTRY, but Nexus's address is $IP" } else {
@"
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: nexus-selfsigned
spec:
  selfSigned: {}
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: nexus-ca
spec:
  isCA: true
  commonName: Nexus CA
  duration: 87600h
  secretName: nexus-ca
  privateKey:
    algorithm: ECDSA
    size: 256
  issuerRef:
    name: nexus-selfsigned
    kind: Issuer
---
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: nexus-ca
spec:
  ca:
    secretName: nexus-ca
---
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: nexus-tls
spec:
  secretName: nexus-tls
  commonName: $NEXUS_REGISTRY
  ipAddresses:
    - $IP
  dnsNames:
$NAMES
  usages:
    - server auth
  issuerRef:
    name: nexus-ca
    kind: Issuer
"@ | kubectl --kubeconfig $VKS_KUBECONFIG -n nexus apply -f -
if ($LASTEXITCODE -eq 0) { kubectl --kubeconfig $VKS_KUBECONFIG -n nexus wait --for=condition=Ready certificate --all --timeout=3m }
}
```

</details>

**Expect:** four `created` lines (`configured` or `unchanged` when run again), then
`certificate.cert-manager.io/nexus-ca condition met` and `…/nexus-tls condition met`.

**If not:**
- `no matches for kind "Issuer"`: step 2 did not finish.
- `failed calling webhook "webhook.cert-manager.io"`: cert-manager is still starting. Wait a minute
  and run this block again.
- `STOPPED: NEXUS_REGISTRY is …`: set `NEXUS_REGISTRY` to the address step 4 printed, or to a DNS
  name.
- `timed out`: `kubectl --kubeconfig <file> -n nexus describe certificate nexus-tls` shows why.

**Renewal:** cert-manager renews the certificate before it ends; the TLS proxy picks the new one up
within about 6 minutes, without restarting Nexus. The CA itself is renewed with a new key after
about 6.5 years: then hand out the new CA (steps 7, 10 and 11) again.

## 6. Run PostgreSQL and Nexus

Run this after step 5: it starts Nexus itself. It runs PostgreSQL (the database) with a 5 GiB
volume (a disk from the cluster's default storage class), waits until it is ready, then runs Nexus
with a 20 GiB volume for its images and files, and next to it a small nginx web server (the TLS
proxy) that takes HTTPS on Nexus's address and passes it on to Nexus. You get Nexus running on its
address; it takes a few minutes to start the first time. Running it again restarts nothing that has
not changed. Set `VKS_CLUSTER` to Nexus's cluster's name; keep the three image names at the top
unless a restore (step 12) tells you otherwise.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-nexus-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
NEXUS_IMAGE="docker.io/sonatype/nexus3:3.97.3@sha256:4b9a0efb605808c15927c751107b3f3308ae306c4b22715c96bf9bbabbb0e736"
POSTGRES_IMAGE="docker.io/library/postgres:18.6@sha256:3a4264520e121176619f54ff867d12774bc81e95e7b84db58d63bccdb6144b81"
PROXY_IMAGE="docker.io/nginxinc/nginx-unprivileged:1.30.6-alpine@sha256:f5116ed4606f3eb015dd4a8e28cb9b351476dc0ad4bc6e9f93b19cec130cdf03"

cat <<'EOF' | kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus apply -f -
apiVersion: v1
kind: ConfigMap
metadata:
  name: nexus-proxy
data:
  default.conf: |
    server {
      listen 8443 ssl;
      ssl_certificate /etc/nexus-tls/tls.crt;
      ssl_certificate_key /etc/nexus-tls/tls.key;
      client_max_body_size 0;
      proxy_request_buffering off;
      proxy_buffering off;
      location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_read_timeout 900s;
      }
    }
  start.sh: |
    s="$(sha256sum /etc/nexus-tls/tls.crt)"
    (while sleep 300; do n="$(sha256sum /etc/nexus-tls/tls.crt)"; if [ "$n" = "$s" ]; then :; else nginx -t && nginx -s reload && s="$n"; fi; done) &
    exec nginx -g 'daemon off;'
EOF
cat <<EOF | kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus apply -f -
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  selector:
    app: postgres
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 999
        runAsGroup: 999
        fsGroup: 999
        fsGroupChangePolicy: OnRootMismatch
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: postgres
          image: ${POSTGRES_IMAGE}
          args: ["-c", "max_connections=200"]
          env:
            - name: POSTGRES_DB
              value: nexus
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: nexus-db
                  key: username
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: nexus-db
                  key: password
          ports:
            - containerPort: 5432
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "nexus", "-d", "nexus"]
          resources:
            requests:
              cpu: 100m
              memory: 512Mi
            limits:
              memory: 1Gi
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 5Gi
EOF
if ! kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus rollout status statefulset/postgres --timeout=10m; then
  echo "FAILED: PostgreSQL did not start (see above)"
else
cat <<EOF | kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus apply -f -
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: nexus
spec:
  serviceName: nexus
  replicas: 1
  selector:
    matchLabels:
      app: nexus
  template:
    metadata:
      labels:
        app: nexus
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 200
        runAsGroup: 200
        fsGroup: 200
        fsGroupChangePolicy: OnRootMismatch
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: nexus
          image: ${NEXUS_IMAGE}
          env:
            - name: INSTALL4J_ADD_VM_PARAMS
              value: "-Xms1g -Xmx2g -XX:MaxDirectMemorySize=512m -Djava.util.prefs.userRoot=/nexus-data/javaprefs"
            - name: NEXUS_DATASTORE_NEXUS_JDBCURL
              value: jdbc:postgresql://postgres:5432/nexus
            - name: NEXUS_DATASTORE_NEXUS_USERNAME
              valueFrom:
                secretKeyRef:
                  name: nexus-db
                  key: username
            - name: NEXUS_DATASTORE_NEXUS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: nexus-db
                  key: password
          ports:
            - containerPort: 8081
          startupProbe:
            httpGet:
              path: /service/rest/v1/status
              port: 8081
            periodSeconds: 10
            failureThreshold: 60
          livenessProbe:
            httpGet:
              path: /service/rest/v1/status
              port: 8081
            periodSeconds: 30
            failureThreshold: 6
          readinessProbe:
            httpGet:
              path: /service/rest/v1/status
              port: 8081
          resources:
            requests:
              cpu: 500m
              memory: 3Gi
            limits:
              memory: 4Gi
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: data
              mountPath: /nexus-data
        - name: proxy
          image: ${PROXY_IMAGE}
          command: ["/bin/sh", "/etc/nginx/conf.d/start.sh"]
          ports:
            - containerPort: 8443
          resources:
            requests:
              cpu: 100m
              memory: 32Mi
            limits:
              memory: 128Mi
          securityContext:
            runAsUser: 101
            runAsGroup: 101
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: proxy-conf
              mountPath: /etc/nginx/conf.d
            - name: tls
              mountPath: /etc/nexus-tls
              readOnly: true
      volumes:
        - name: proxy-conf
          configMap:
            name: nexus-proxy
        - name: tls
          secret:
            secretName: nexus-tls
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 20Gi
EOF
kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus rollout status statefulset/nexus --timeout=15m
kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus exec postgres-0 -- psql -U nexus -d nexus -tA \
  -c "select 'database owner: ' || pg_get_userbyid(datdba) from pg_database where datname='nexus'" \
  -c "select 'pg_trgm: ' || extversion from pg_extension where extname='pg_trgm'"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-nexus-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$NEXUS_IMAGE = "docker.io/sonatype/nexus3:3.97.3@sha256:4b9a0efb605808c15927c751107b3f3308ae306c4b22715c96bf9bbabbb0e736"
$POSTGRES_IMAGE = "docker.io/library/postgres:18.6@sha256:3a4264520e121176619f54ff867d12774bc81e95e7b84db58d63bccdb6144b81"
$PROXY_IMAGE = "docker.io/nginxinc/nginx-unprivileged:1.30.6-alpine@sha256:f5116ed4606f3eb015dd4a8e28cb9b351476dc0ad4bc6e9f93b19cec130cdf03"

$global:LASTEXITCODE = $null
@'
apiVersion: v1
kind: ConfigMap
metadata:
  name: nexus-proxy
data:
  default.conf: |
    server {
      listen 8443 ssl;
      ssl_certificate /etc/nexus-tls/tls.crt;
      ssl_certificate_key /etc/nexus-tls/tls.key;
      client_max_body_size 0;
      proxy_request_buffering off;
      proxy_buffering off;
      location / {
        proxy_pass http://127.0.0.1:8081;
        proxy_set_header Host $http_host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_read_timeout 900s;
      }
    }
  start.sh: |
    s="$(sha256sum /etc/nexus-tls/tls.crt)"
    (while sleep 300; do n="$(sha256sum /etc/nexus-tls/tls.crt)"; if [ "$n" = "$s" ]; then :; else nginx -t && nginx -s reload && s="$n"; fi; done) &
    exec nginx -g 'daemon off;'
'@ | kubectl --kubeconfig $VKS_KUBECONFIG -n nexus apply -f -
@"
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  selector:
    app: postgres
  ports:
    - port: 5432
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: postgres
spec:
  serviceName: postgres
  replicas: 1
  selector:
    matchLabels:
      app: postgres
  template:
    metadata:
      labels:
        app: postgres
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 999
        runAsGroup: 999
        fsGroup: 999
        fsGroupChangePolicy: OnRootMismatch
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: postgres
          image: $POSTGRES_IMAGE
          args: ["-c", "max_connections=200"]
          env:
            - name: POSTGRES_DB
              value: nexus
            - name: POSTGRES_USER
              valueFrom:
                secretKeyRef:
                  name: nexus-db
                  key: username
            - name: POSTGRES_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: nexus-db
                  key: password
          ports:
            - containerPort: 5432
          readinessProbe:
            exec:
              command: ["pg_isready", "-U", "nexus", "-d", "nexus"]
          resources:
            requests:
              cpu: 100m
              memory: 512Mi
            limits:
              memory: 1Gi
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: data
              mountPath: /var/lib/postgresql
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 5Gi
"@ | kubectl --kubeconfig $VKS_KUBECONFIG -n nexus apply -f -
kubectl --kubeconfig $VKS_KUBECONFIG -n nexus rollout status statefulset/postgres --timeout=10m
if ($LASTEXITCODE -ne 0) { "FAILED: PostgreSQL did not start (see above)" } else {
@"
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: nexus
spec:
  serviceName: nexus
  replicas: 1
  selector:
    matchLabels:
      app: nexus
  template:
    metadata:
      labels:
        app: nexus
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 200
        runAsGroup: 200
        fsGroup: 200
        fsGroupChangePolicy: OnRootMismatch
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: nexus
          image: $NEXUS_IMAGE
          env:
            - name: INSTALL4J_ADD_VM_PARAMS
              value: "-Xms1g -Xmx2g -XX:MaxDirectMemorySize=512m -Djava.util.prefs.userRoot=/nexus-data/javaprefs"
            - name: NEXUS_DATASTORE_NEXUS_JDBCURL
              value: jdbc:postgresql://postgres:5432/nexus
            - name: NEXUS_DATASTORE_NEXUS_USERNAME
              valueFrom:
                secretKeyRef:
                  name: nexus-db
                  key: username
            - name: NEXUS_DATASTORE_NEXUS_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: nexus-db
                  key: password
          ports:
            - containerPort: 8081
          startupProbe:
            httpGet:
              path: /service/rest/v1/status
              port: 8081
            periodSeconds: 10
            failureThreshold: 60
          livenessProbe:
            httpGet:
              path: /service/rest/v1/status
              port: 8081
            periodSeconds: 30
            failureThreshold: 6
          readinessProbe:
            httpGet:
              path: /service/rest/v1/status
              port: 8081
          resources:
            requests:
              cpu: 500m
              memory: 3Gi
            limits:
              memory: 4Gi
          securityContext:
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: data
              mountPath: /nexus-data
        - name: proxy
          image: $PROXY_IMAGE
          command: ["/bin/sh", "/etc/nginx/conf.d/start.sh"]
          ports:
            - containerPort: 8443
          resources:
            requests:
              cpu: 100m
              memory: 32Mi
            limits:
              memory: 128Mi
          securityContext:
            runAsUser: 101
            runAsGroup: 101
            allowPrivilegeEscalation: false
            capabilities:
              drop: ["ALL"]
          volumeMounts:
            - name: proxy-conf
              mountPath: /etc/nginx/conf.d
            - name: tls
              mountPath: /etc/nexus-tls
              readOnly: true
      volumes:
        - name: proxy-conf
          configMap:
            name: nexus-proxy
        - name: tls
          secret:
            secretName: nexus-tls
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes: ["ReadWriteOnce"]
        resources:
          requests:
            storage: 20Gi
"@ | kubectl --kubeconfig $VKS_KUBECONFIG -n nexus apply -f -
kubectl --kubeconfig $VKS_KUBECONFIG -n nexus rollout status statefulset/nexus --timeout=15m
kubectl --kubeconfig $VKS_KUBECONFIG -n nexus exec postgres-0 -- psql -U nexus -d nexus -tA -c "select 'database owner: ' || pg_get_userbyid(datdba) from pg_database where datname='nexus'" -c "select 'pg_trgm: ' || extversion from pg_extension where extname='pg_trgm'"
}
```

</details>

**Expect:** `created` lines, `partitioned roll out complete` for PostgreSQL and then for Nexus, then
`database owner: nexus` and `pg_trgm:` with a version such as `1.6` (Nexus adds it at its first
start). A second run prints `unchanged` or `statefulset.apps/… configured` with no change: nothing
restarts.

**If not:**
- `FAILED: PostgreSQL did not start` or a timeout:
  `kubectl --kubeconfig <file> -n nexus describe pod -l app=postgres` (or `-l app=nexus`) shows the
  reason. `ImagePullBackOff`: the nodes cannot reach `docker.io`
  (see the table above). `Pending` with `Insufficient memory`: the worker is too small (see the
  Prerequisites).
- `secret "nexus-tls" not found` in `describe pod -l app=nexus`: step 5 did not finish; run it,
  then this block again.
- Nexus restarts with `too many clients already` in `kubectl --kubeconfig <file> -n nexus logs
  postgres-0`: PostgreSQL runs without `max_connections=200`; run this block again.
- A pod still in `CrashLoopBackOff` or `ImagePullBackOff` after this block ran with the fix: running
  it again does not replace that pod; run `kubectl --kubeconfig <file> -n nexus delete pod nexus-0`
  (or `postgres-0`), then this block again.
- `pg_trgm:` with nothing after it: Nexus has not finished its first start; run the last line again
  in a minute.

## 7. Save Nexus's CA and check its address

Run this after step 6, to get the file that lets others trust Nexus. It saves the CA from step 5 as
`nexus-ca.pem` in your home folder, prints its fingerprint (a short code that identifies it), and
checks that Nexus answers on `NEXUS_REGISTRY` with a certificate from that CA. You get
`nexus-ca.pem`: give it to everyone who pushes (step 10), and use it for each VKS cluster that
pulls (step 11); it holds no secret. Running it again replaces the file with the cluster's current
CA. Set `VKS_CLUSTER` and `NEXUS_REGISTRY` as in step 5.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-nexus-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
NEXUS_REGISTRY="192.168.10.50"
NEXUS_CA="$HOME/nexus-ca.pem"

if ! kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus get secret nexus-tls \
     -o go-template='{{with index .data "ca.crt"}}{{base64decode .}}{{end}}' > "$NEXUS_CA.new" \
   || ! openssl x509 -in "$NEXUS_CA.new" -noout -subject -fingerprint -sha256; then
  rm -f "$NEXUS_CA.new"; echo "FAILED: no CA read (see the error above)"
elif ! mv -f "$NEXUS_CA.new" "$NEXUS_CA"; then
  rm -f "$NEXUS_CA.new"; echo "FAILED: $NEXUS_CA not replaced (see the error above)"
else
  echo "saved $NEXUS_CA"
  command curl -q -fsS --connect-timeout 20 --cacert "$NEXUS_CA" --capath /dev/null -o /dev/null "https://${NEXUS_REGISTRY}/service/rest/v1/status/writable" \
    && echo "Nexus answers at https://${NEXUS_REGISTRY}"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-nexus-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$NEXUS_REGISTRY = "192.168.10.50"
$NEXUS_CA = "$HOME\nexus-ca.pem"

$H = $NEXUS_REGISTRY; $RV = @()
if ($NEXUS_REGISTRY -match '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$') { $H = 'nexus.nexus.svc'; $RV = '--resolve', "${H}:443:$NEXUS_REGISTRY" }
$global:LASTEXITCODE = $null
$B = kubectl --kubeconfig $VKS_KUBECONFIG -n nexus get secret nexus-tls -o 'jsonpath={.data.ca\.crt}'
if ($LASTEXITCODE -eq 0 -and $B) {
  $PEM = [Text.Encoding]::ASCII.GetString([Convert]::FromBase64String($B))
  $C = New-Object Security.Cryptography.X509Certificates.X509Certificate2 (,[Text.Encoding]::ASCII.GetBytes($PEM))
  "subject=$($C.Subject)"
  "sha256 Fingerprint=$([BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash($C.RawData)).Replace('-', ':'))"
  Set-Content -Encoding ascii -NoNewline -Path $NEXUS_CA -Value $PEM
  "saved $NEXUS_CA"
  curl.exe -q -fsS --connect-timeout 20 --ssl-no-revoke --cacert $NEXUS_CA @RV "https://$H/service/rest/v1/status/writable"
  if ($LASTEXITCODE -eq 0) { "Nexus answers at https://$NEXUS_REGISTRY" }
} else {
  "FAILED: no CA read (see the error above)"
}
```

</details>

**Expect:** a `subject=` line with `Nexus CA`, a `… Fingerprint=…` line, `saved …/nexus-ca.pem`,
then `Nexus answers at https://<NEXUS_REGISTRY>`.

**If not:**
- `Could not resolve host`: the DNS record for `NEXUS_REGISTRY` is missing, or not yet seen by this
  machine.
- `SSL: no alternative certificate subject name matches` or `SSL certificate problem`:
  `NEXUS_REGISTRY` is not the value step 5 was run with.
- `The requested URL returned error: 503`: Nexus is still starting; run the block again in a
  minute.
- `curl: (35)` right after step 6: Nexus's address is not passing traffic to Nexus yet; wait a
  minute and run this block again.
- `Connection refused` or a timeout: this machine cannot reach Nexus's address on port 443.
- `Connection refused` or SSL errors after it worked: the address changed; run step 4, then steps
  5, 7, 10 and 11 with the new address.
- `CERT_TRUST_REVOCATION_STATUS_UNKNOWN` (Windows): `curl.exe` without `--ssl-no-revoke`; a CA of
  your own publishes no revocation list.

## 8. Sign in for the first time

Run this step once, after step 7, before anyone uses Nexus. Nexus starts with the user `admin` and
a random first password in its volume; this step replaces it with one you choose and locks Nexus
down. Type the new password first, then run the second block, in the same terminal.

The second block sets `admin`'s new password, so type it first, on its own; when you run this step
again, type the password you set the first time instead. This line asks for it without showing it
and keeps it in this terminal only, not in a file. You get the password ready for the next block,
which forgets it when it ends:

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'New admin password: '; IFS= read -rs NEXUS_ADMIN_PASSWORD; echo
```

**Windows (PowerShell):**

```powershell
$NEXUS_ADMIN_PASSWORD = Read-Host 'New admin password' -AsSecureString
```

Then run this, in the same terminal, to set the new password and lock Nexus down. It changes
`admin`'s password to the one you typed, accepts
the Community Edition's end-user license agreement
([EULA](https://links.sonatype.com/products/nxrm/ce-eula); read it first: running this block
agrees to it), turns on Docker logins (the `DockerToken` realm), and turns off anonymous access.
You get a Nexus where only users who log in can read or push, and `admin` with your password,
which step 9 needs. The password is
passed to curl in a file only you can read, which is deleted at the end; it is never shown or
saved. Set `VKS_CLUSTER` and `NEXUS_REGISTRY` as in step 5.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-nexus-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
NEXUS_REGISTRY="192.168.10.50"
NEXUS_CA="$HOME/nexus-ca.pem"

U="https://${NEXUS_REGISTRY}/service/rest/v1"
vks_esc() { printf '%s' "$1" | sed 's/\\/\\\\/g; s/"/\\"/g'; }
vks_holds() { [ -n "$2" ] || return 1; case "$1" in *"$2"*|*"$(vks_esc "$2")"*) return 0 ;; esac; return 1; }
vks_cfg() { printf 'user = "admin:%s"\n' "$(vks_esc "$1")" > "$T/admin.cfg"; }
vks_nx() { SSLKEYLOGFILE= command curl -q -fsS --connect-timeout 20 --cacert "$NEXUS_CA" -K "$T/admin.cfg" "$@"; }
vks_send() {
  rm -f "$T/answer"
  C="$(SSLKEYLOGFILE= command curl -q -sS --connect-timeout 20 --cacert "$NEXUS_CA" -K "$T/admin.cfg" -o "$T/answer" -D - --suppress-connect-headers -X "$1" -H "Content-Type: $2" --data-binary @- "$U/$3" \
    | LC_ALL=C sed -n 's|^HTTP/[^ ]* \([0-9][0-9][0-9]\).*|\1|p' | tail -n 1)"
  case "$C" in
    2??) return 0 ;;
    '') printf 'FAILED: Nexus did not answer %s %s (see the error above)\n' "$1" "$3"; return 1 ;;
  esac
  W="$(cat "$T/answer" 2>/dev/null)"
  if vks_holds "$W" "$NEXUS_ADMIN_PASSWORD" || vks_holds "$W" "$P0"; then W="(withheld: it quotes a password)"; fi
  printf 'FAILED: Nexus refused %s %s (HTTP %s): %s\n' "$1" "$3" "$C" "$(printf '%s' "${W:-no reason given}" | tr -s '\n' ' ' | cut -c1-300)"
  W=""
  return 1
}
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif [ -z "${NEXUS_ADMIN_PASSWORD:-}" ]; then
  echo "STOPPED: type the new admin password first (the line above)"
elif [ ! -s "$NEXUS_CA" ]; then
  echo "MISSING: $NEXUS_CA (step 7)"
elif ! P0="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus exec nexus-0 -c nexus -- sh -c 'cat /nexus-data/admin.password 2>/dev/null; true')"; then
  echo "FAILED: cannot read nexus-0 (see the kubectl error above)"
elif T="$(umask 077 && mktemp -d)"; then
  if [ -n "$P0" ]; then
    vks_cfg "$P0"
    printf '%s' "$NEXUS_ADMIN_PASSWORD" | vks_send PUT text/plain security/users/admin/change-password \
      && echo "admin password: changed"
  else
    echo "admin password: changed before (no first password in the pod)"
  fi
  vks_cfg "$NEXUS_ADMIN_PASSWORD"
  E="$(vks_nx "$U/system/eula")" && printf '%s' "$E" | jq -c '.accepted = true' \
    | vks_send POST application/json system/eula
  printf '["NexusAuthenticatingRealm","DockerToken"]' | vks_send PUT application/json security/realms/active
  printf '{"enabled":false,"userId":"anonymous","realmName":"NexusAuthorizingRealm"}' \
    | vks_send PUT application/json security/anonymous
  echo "EULA accepted: $(vks_nx "$U/system/eula" | jq -r .accepted)"
  echo "realms: $(vks_nx "$U/security/realms/active" | jq -c .)"
  echo "anonymous access: $(vks_nx "$U/security/anonymous" | jq -r .enabled)"
  rm -rf "$T"
fi
unset P0 NEXUS_ADMIN_PASSWORD
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-nexus-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$NEXUS_REGISTRY = "192.168.10.50"
$NEXUS_CA = "$HOME\nexus-ca.pem"

$H = $NEXUS_REGISTRY; $RV = @()
if ($NEXUS_REGISTRY -match '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$') { $H = 'nexus.nexus.svc'; $RV = '--resolve', "${H}:443:$NEXUS_REGISTRY" }
$U = "https://$H/service/rest/v1"
$T = Join-Path $env:TEMP ([IO.Path]::GetRandomFileName())
$OutputEncoding = New-Object Text.UTF8Encoding $false
function vks_esc($s) { "$s".Replace('\', '\\').Replace('"', '\"') }
function vks_holds($t, $s) { $s -and ($t.Contains("$s") -or $t.Contains((vks_esc $s))) }
function vks_cfg($p) { [IO.File]::WriteAllText("$T\admin.cfg", "user = `"admin:$(vks_esc $p)`"`n") }
function vks_nx { $input | curl.exe -q -fsS --connect-timeout 20 --ssl-no-revoke --cacert $NEXUS_CA -K "$T\admin.cfg" @RV @args }
function vks_send($m, $ct, $path) {
  Remove-Item -Force -ErrorAction SilentlyContinue "$T\answer"
  $h = $input | curl.exe -q -sS --connect-timeout 20 --ssl-no-revoke --cacert $NEXUS_CA -K "$T\admin.cfg" @RV -X $m -H "Content-Type: $ct" -d '@-' -o "$T\answer" -D - --suppress-connect-headers "$U/$path" | Out-String
  $c = if ($h -match '(?ms).*^HTTP/\S+ (\d{3})') { $Matches[1] } else { '' }
  if (-not $c) { "FAILED: Nexus did not answer $m $path (see the error above)" } elseif ($c -notlike '2*') {
    $w = ''; if (Test-Path "$T\answer") { $w = [IO.File]::ReadAllText("$T\answer") }
    if ((vks_holds $w $NEW) -or (vks_holds $w $P0)) { $w = '(withheld: it quotes a password)' }
    $w = $w -replace '\s+', ' '; if (-not $w.Trim()) { $w = 'no reason given' }
    "FAILED: Nexus refused $m $path (HTTP $c): $($w.Substring(0, [Math]::Min(300, $w.Length)))"
  }
}
if (-not $NEXUS_ADMIN_PASSWORD -or $NEXUS_ADMIN_PASSWORD.Length -eq 0) { "STOPPED: type the new admin password first (the line above)" } elseif (-not (Test-Path $NEXUS_CA)) { "MISSING: $NEXUS_CA (step 7)" } elseif (-not $($P0 = kubectl --kubeconfig $VKS_KUBECONFIG -n nexus exec nexus-0 -c nexus -- sh -c 'cat /nexus-data/admin.password 2>/dev/null; true'; $LASTEXITCODE -eq 0)) { "FAILED: cannot read nexus-0 (see the kubectl error above)" } else {
  New-Item -ItemType Directory -Path $T | Out-Null
  try {
    $NEW = [Net.NetworkCredential]::new('', $NEXUS_ADMIN_PASSWORD).Password
    if ($P0) {
      vks_cfg "$P0"
      $F = $NEW | vks_send PUT text/plain security/users/admin/change-password
      if ($F) { $F } else { "admin password: changed" }
    } else { "admin password: changed before (no first password in the pod)" }
    vks_cfg $NEW
    vks_nx -o "$T\eula.json" "$U/system/eula"
    if ($LASTEXITCODE -eq 0) {
      ([IO.File]::ReadAllText("$T\eula.json") -replace '"accepted"\s*:\s*false', '"accepted":true') |
        vks_send POST application/json system/eula
    }
    '["NexusAuthenticatingRealm","DockerToken"]' | vks_send PUT application/json security/realms/active
    '{"enabled":false,"userId":"anonymous","realmName":"NexusAuthorizingRealm"}' | vks_send PUT application/json security/anonymous
    "EULA accepted: $((vks_nx "$U/system/eula" | Out-String | ConvertFrom-Json).accepted)"
    "realms: $((vks_nx "$U/security/realms/active" | Out-String | ConvertFrom-Json) -join ',')"
    "anonymous access: $((vks_nx "$U/security/anonymous" | Out-String | ConvertFrom-Json).enabled)"
  } finally { Remove-Item -Recurse -Force -ErrorAction SilentlyContinue $T; $NEW = $null; $P0 = $null }
}
Remove-Variable -ErrorAction SilentlyContinue NEXUS_ADMIN_PASSWORD
```

</details>

**Expect:** `admin password: changed` (or `changed before` when run again), then
`EULA accepted: true`, `realms: ["NexusAuthenticatingRealm","DockerToken"]` and
`anonymous access: false` (PowerShell: `True`, `NexusAuthenticatingRealm,DockerToken` and `False`).

**If not:**
- `STOPPED: type the new admin password first`: run the one-line block above, then this one, in
  the same terminal.
- `FAILED: cannot read nexus-0` under a kubectl error: the kubeconfig or the cluster is not Nexus's,
  or Nexus is not running; run step 6.
- `The requested URL returned error: 401` or `FAILED: Nexus refused … (HTTP 401)` after `changed
  before`: the password you typed is not `admin`'s current password. When run again, type the
  password you set the first time.
- `FAILED: Nexus refused PUT security/users/admin/change-password (HTTP 400): <reason>`: Nexus
  refused the password for the reason shown; type another one and run both blocks again.
- `The requested URL returned error: 429` or `FAILED: Nexus refused … (HTTP 429)`: Nexus blocks
  logins for a short while after wrong passwords; wait a minute, then type the right password with the
  line above and run both blocks again.
- Another `FAILED: Nexus refused …`: the reason after the colon is Nexus's (`(withheld: …)` when it
  quotes a password); fix it and run both blocks again.
- `FAILED: Nexus did not answer …`: the `curl:` line above it says why; run both blocks again once
  Nexus answers (step 6).
- `MISSING: …nexus-ca.pem`, `SSL certificate problem` or `curl: (60)`: run step 7, then both blocks
  again.
- a `curl:` line that names a proxy, CONNECT or SOCKS, or `curl: (6)`, `curl: (7)` or `curl: (28)`, and a
  proxy is in the way: this block reads no `.curlrc` (Windows: `_curlrc`), so its `proxy` and `noproxy` lines
  are ignored. A proxy set only there: in a new terminal, run
  `export HTTPS_PROXY=http://<proxy>:<port> https_proxy=http://<proxy>:<port>` and
  `export NO_PROXY=<vks-api-host> no_proxy=<vks-api-host>` (Windows:
  `$env:HTTPS_PROXY='http://<proxy>:<port>'; $env:NO_PROXY='<vks-api-host>'`), where `<vks-api-host>` is the
  host in the `server:` line of your VKS cluster's kubeconfig file, run both blocks there (the password line
  first), then close that terminal. A proxy set in this terminal that your `.curlrc` alone exempted Nexus
  from: run
  `export NO_PROXY="<nexus-host>,${NO_PROXY:-$no_proxy}" no_proxy="<nexus-host>,${no_proxy:-$NO_PROXY}"`
  (Windows: `$env:NO_PROXY="<nexus-host>,$env:NO_PROXY"`), where `<nexus-host>` is the address you set in
  `NEXUS_REGISTRY` at the top of the second block, and run both blocks again. A proxy that needs a login or
  its own CA: run it from a machine that reaches Nexus directly. On Windows with an IP address in
  `NEXUS_REGISTRY`, the block reaches Nexus as `nexus.nexus.svc`, a name only this machine resolves: through
  an HTTP proxy, run it from a machine that reaches Nexus directly; through a SOCKS5 proxy, use
  `socks5://<proxy>:<port>` (not `socks5h://`) in place of `http://<proxy>:<port>`; and use `nexus.nexus.svc`
  in place of `<nexus-host>`.

## 9. Create the Docker repository, a push user and a pull user

Run this step once, after step 8, to make the place images go and the two logins for it. Type three
passwords first, then run the second block, in the same terminal.

The second block logs in as `admin` and gives the two new users their passwords, so type all three
first: `admin`'s (from step 8), then the push user's and the pull user's, which you choose now. The
block below for your shell asks for each without showing it and keeps them in this terminal only, not
in a file. You get the passwords ready for the next block, which forgets them when it ends:

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'admin password: '; IFS= read -rs NEXUS_ADMIN_PASSWORD; echo; printf 'Push user password: '; IFS= read -rs NEXUS_PUSH_PASSWORD; echo; printf 'Pull user password: '; IFS= read -rs NEXUS_PULL_PASSWORD; echo
```

**Windows (PowerShell):**

```powershell
$NEXUS_ADMIN_PASSWORD = Read-Host 'admin password' -AsSecureString; $NEXUS_PUSH_PASSWORD = Read-Host 'Push user password' -AsSecureString; $NEXUS_PULL_PASSWORD = Read-Host 'Pull user password' -AsSecureString
```

Then run this, in the same terminal, to make the repository and its users. It creates a Docker
repository with path-based routing, so images are named
`<NEXUS_REGISTRY>/<NEXUS_REPO>/<image>:<tag>`, where a tag, once pushed, cannot be pushed again,
even with the same content. It then creates two users: a push user, who may read and push in that
repository only (for you and your builds), and a pull user, who may only read it (for the VKS
clusters, step 11). You get the repository and its two logins: give the push user's to those who
push (step 10), and keep the pull user's for step 11. Running it again skips what exists and changes
no password. Set `NEXUS_REGISTRY` as in step 5; keep or change the names of the repository
(`NEXUS_REPO`), the push user (`NEXUS_PUSH_USER`) and the pull user (`NEXUS_PULL_USER`).

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
NEXUS_REGISTRY="192.168.10.50"
NEXUS_CA="$HOME/nexus-ca.pem"
NEXUS_REPO="apps"
NEXUS_PUSH_USER="apps-push"
NEXUS_PULL_USER="apps-pull"

U="https://${NEXUS_REGISTRY}/service/rest/v1"
V="nx-repository-view-docker-${NEXUS_REPO}"
vks_esc() { printf '%s' "$1" | sed 's/\\/\\\\/g; s/"/\\"/g'; }
vks_holds() { [ -n "$2" ] || return 1; case "$1" in *"$2"*|*"$(vks_esc "$2")"*) return 0 ;; esac; return 1; }
vks_nx() { SSLKEYLOGFILE= command curl -q -fsS --connect-timeout 20 --cacert "$NEXUS_CA" -K "$T/admin.cfg" "$@"; }
vks_send() {
  rm -f "$T/answer"
  C="$(SSLKEYLOGFILE= command curl -q -sS --connect-timeout 20 --cacert "$NEXUS_CA" -K "$T/admin.cfg" -o "$T/answer" -D - --suppress-connect-headers -X "$1" -H "Content-Type: $2" --data-binary @- "$U/$3" \
    | LC_ALL=C sed -n 's|^HTTP/[^ ]* \([0-9][0-9][0-9]\).*|\1|p' | tail -n 1)"
  case "$C" in
    2??) return 0 ;;
    '') printf 'FAILED: Nexus did not answer %s %s (see the error above)\n' "$1" "$3"; return 1 ;;
  esac
  W="$(cat "$T/answer" 2>/dev/null)"
  if vks_holds "$W" "$NEXUS_ADMIN_PASSWORD" || vks_holds "$W" "$NEXUS_PUSH_PASSWORD" || vks_holds "$W" "$NEXUS_PULL_PASSWORD"; then W="(withheld: it quotes a password)"; fi
  printf 'FAILED: Nexus refused %s %s (HTTP %s): %s\n' "$1" "$3" "$C" "$(printf '%s' "${W:-no reason given}" | tr -s '\n' ' ' | cut -c1-300)"
  W=""
  return 1
}
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif [ -z "${NEXUS_ADMIN_PASSWORD:-}" ] || [ -z "${NEXUS_PUSH_PASSWORD:-}" ] || [ -z "${NEXUS_PULL_PASSWORD:-}" ]; then
  echo "STOPPED: type the three passwords first (the line above)"
elif [ ! -s "$NEXUS_CA" ]; then
  echo "MISSING: $NEXUS_CA (step 7)"
elif T="$(umask 077 && mktemp -d)"; then
  printf 'user = "admin:%s"\n' "$(vks_esc "$NEXUS_ADMIN_PASSWORD")" > "$T/admin.cfg"
  if vks_nx -o /dev/null "$U/repositories/docker/hosted/$NEXUS_REPO" 2>/dev/null; then
    echo "repository $NEXUS_REPO: exists"
  else
    jq -n --arg n "$NEXUS_REPO" '{name: $n, online: true,
        storage: {blobStoreName: "default", strictContentTypeValidation: true, writePolicy: "allow_once"},
        docker: {v1Enabled: false, forceBasicAuth: false, pathEnabled: true}}' \
      | vks_send POST application/json repositories/docker/hosted \
      && echo "repository $NEXUS_REPO: created"
  fi
  for K in push pull; do
    if [ "$K" = push ]; then N="$NEXUS_PUSH_USER"; P="$NEXUS_PUSH_PASSWORD"; A="read browse add edit"; else N="$NEXUS_PULL_USER"; P="$NEXUS_PULL_PASSWORD"; A="read browse"; fi
    R="${NEXUS_REPO}-${K}"
    if vks_nx -o /dev/null "$U/security/roles/$R" 2>/dev/null; then
      echo "role $R: exists"
    else
      jq -n --arg r "$R" --arg v "$V" --arg a "$A" '{id: $r, name: $r, description: ("Docker repository " + $v),
          privileges: [$a | split(" ")[] | ($v + "-" + .)], roles: []}' \
        | vks_send POST application/json security/roles \
        && echo "role $R: created"
    fi
    if vks_nx "$U/security/users?userId=$N" | jq -e --arg u "$N" 'any(.[]; .userId == $u)' >/dev/null; then
      echo "user $N: exists (password not changed)"
    else
      PW="$P" jq -n --arg u "$N" --arg r "$R" --arg k "$K" \
        '{userId: $u, firstName: $u, lastName: $k, emailAddress: ($u + "@example.com"), password: env.PW, status: "active", roles: [$r]}' \
        | vks_send POST application/json security/users \
        && echo "user $N: created"
    fi
  done
  echo "repository: $(vks_nx "$U/repositories/docker/hosted/$NEXUS_REPO" | jq -c '{pathEnabled: .docker.pathEnabled, writePolicy: .storage.writePolicy}')"
  echo "push role: $(vks_nx "$U/security/roles/${NEXUS_REPO}-push" | jq -c .privileges)"
  echo "pull role: $(vks_nx "$U/security/roles/${NEXUS_REPO}-pull" | jq -c .privileges)"
  rm -rf "$T"
fi
unset NEXUS_ADMIN_PASSWORD NEXUS_PUSH_PASSWORD NEXUS_PULL_PASSWORD; P=""
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$NEXUS_REGISTRY = "192.168.10.50"
$NEXUS_CA = "$HOME\nexus-ca.pem"
$NEXUS_REPO = "apps"
$NEXUS_PUSH_USER = "apps-push"
$NEXUS_PULL_USER = "apps-pull"

$H = $NEXUS_REGISTRY; $RV = @()
if ($NEXUS_REGISTRY -match '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$') { $H = 'nexus.nexus.svc'; $RV = '--resolve', "${H}:443:$NEXUS_REGISTRY" }
$U = "https://$H/service/rest/v1"
$V = "nx-repository-view-docker-$NEXUS_REPO"
$T = Join-Path $env:TEMP ([IO.Path]::GetRandomFileName())
$OutputEncoding = New-Object Text.UTF8Encoding $false
function vks_esc($s) { "$s".Replace('\', '\\').Replace('"', '\"') }
function vks_holds($t, $s) { $s -and ($t.Contains("$s") -or $t.Contains((vks_esc $s))) }
function vks_plain($s) { [Net.NetworkCredential]::new('', $s).Password }
function vks_nx { $input | curl.exe -q -fsS --connect-timeout 20 --ssl-no-revoke --cacert $NEXUS_CA -K "$T\admin.cfg" @RV @args }
function vks_send($m, $ct, $path) {
  Remove-Item -Force -ErrorAction SilentlyContinue "$T\answer"
  $h = $input | curl.exe -q -sS --connect-timeout 20 --ssl-no-revoke --cacert $NEXUS_CA -K "$T\admin.cfg" @RV -X $m -H "Content-Type: $ct" -d '@-' -o "$T\answer" -D - --suppress-connect-headers "$U/$path" | Out-String
  $c = if ($h -match '(?ms).*^HTTP/\S+ (\d{3})') { $Matches[1] } else { '' }
  if (-not $c) { "FAILED: Nexus did not answer $m $path (see the error above)" } elseif ($c -notlike '2*') {
    $w = ''; if (Test-Path "$T\answer") { $w = [IO.File]::ReadAllText("$T\answer") }
    if ((vks_holds $w $A) -or (vks_holds $w (vks_plain $NEXUS_PUSH_PASSWORD)) -or (vks_holds $w (vks_plain $NEXUS_PULL_PASSWORD))) { $w = '(withheld: it quotes a password)' }
    $w = $w -replace '\s+', ' '; if (-not $w.Trim()) { $w = 'no reason given' }
    "FAILED: Nexus refused $m $path (HTTP $c): $($w.Substring(0, [Math]::Min(300, $w.Length)))"
  }
}
if (-not $NEXUS_ADMIN_PASSWORD -or -not $NEXUS_PUSH_PASSWORD -or -not $NEXUS_PULL_PASSWORD -or $NEXUS_PUSH_PASSWORD.Length -eq 0 -or $NEXUS_PULL_PASSWORD.Length -eq 0) { "STOPPED: type the three passwords first (the lines above)" } elseif (-not (Test-Path $NEXUS_CA)) { "MISSING: $NEXUS_CA (step 7)" } else {
  New-Item -ItemType Directory -Path $T | Out-Null
  try {
    $A = [Net.NetworkCredential]::new('', $NEXUS_ADMIN_PASSWORD).Password
    [IO.File]::WriteAllText("$T\admin.cfg", "user = `"admin:$(vks_esc $A)`"`n")
    vks_nx -o "$T\r.json" "$U/repositories/docker/hosted/$NEXUS_REPO" 2>$null
    if ($LASTEXITCODE -eq 0) { "repository ${NEXUS_REPO}: exists" } else {
      $F = @{ name = $NEXUS_REPO; online = $true
         storage = @{ blobStoreName = 'default'; strictContentTypeValidation = $true; writePolicy = 'allow_once' }
         docker = @{ v1Enabled = $false; forceBasicAuth = $false; pathEnabled = $true } } | ConvertTo-Json -Compress |
        vks_send POST application/json repositories/docker/hosted
      if ($F) { $F } else { "repository ${NEXUS_REPO}: created" }
    }
    foreach ($K in 'push', 'pull') {
      if ($K -eq 'push') { $N = $NEXUS_PUSH_USER; $P = $NEXUS_PUSH_PASSWORD; $AC = 'read', 'browse', 'add', 'edit' } else { $N = $NEXUS_PULL_USER; $P = $NEXUS_PULL_PASSWORD; $AC = 'read', 'browse' }
      $R = "$NEXUS_REPO-$K"
      vks_nx -o "$T\r.json" "$U/security/roles/$R" 2>$null
      if ($LASTEXITCODE -eq 0) { "role ${R}: exists" } else {
        $F = @{ id = $R; name = $R; description = "Docker repository $V"
           privileges = @($AC | ForEach-Object { "$V-$_" }); roles = @() } | ConvertTo-Json -Compress |
          vks_send POST application/json security/roles
        if ($F) { $F } else { "role ${R}: created" }
      }
      if (@(vks_nx "$U/security/users?userId=$N" | Out-String | ConvertFrom-Json | ForEach-Object { $_ } | Where-Object { $_.userId -ceq $N }).Count) {
        "user ${N}: exists (password not changed)"
      } else {
        $F = @{ userId = $N; firstName = $N; lastName = $K; emailAddress = "$N@example.com"
           password = [Net.NetworkCredential]::new('', $P).Password; status = 'active'; roles = @($R) } | ConvertTo-Json -Compress |
          vks_send POST application/json security/users
        if ($F) { $F } else { "user ${N}: created" }
      }
    }
    $J = vks_nx "$U/repositories/docker/hosted/$NEXUS_REPO" | Out-String | ConvertFrom-Json
    "repository: pathEnabled $($J.docker.pathEnabled), writePolicy $($J.storage.writePolicy)"
    "push role: $((vks_nx "$U/security/roles/$NEXUS_REPO-push" | Out-String | ConvertFrom-Json).privileges -join ',')"
    "pull role: $((vks_nx "$U/security/roles/$NEXUS_REPO-pull" | Out-String | ConvertFrom-Json).privileges -join ',')"
  } finally { Remove-Item -Recurse -Force -ErrorAction SilentlyContinue $T; $A = $null }
}
Remove-Variable -ErrorAction SilentlyContinue NEXUS_ADMIN_PASSWORD, NEXUS_PUSH_PASSWORD, NEXUS_PULL_PASSWORD
```

</details>

**Expect:** `repository apps: created`, then `role apps-push: created`, `user apps-push: created`,
`role apps-pull: created`, `user apps-pull: created` (`exists` for what was there), then
`repository:` with `pathEnabled` `true` and `writePolicy` `ALLOW_ONCE`, `push role:` with the four
`nx-repository-view-docker-apps-…` privileges (`read`, `browse`, `add`, `edit`) and `pull role:`
with `read` and `browse`.

**If not:**
- `The requested URL returned error: 401` or `FAILED: Nexus refused … (HTTP 401)`: the `admin`
  password is wrong (step 8).
- `The requested URL returned error: 429` or `FAILED: Nexus refused … (HTTP 429)`: Nexus blocks
  logins for a short while after wrong passwords; wait a minute, then run both blocks again.
- `FAILED: Nexus refused POST repositories/docker/hosted (HTTP 400): <reason>`: `NEXUS_REPO` holds
  characters other than letters, digits, `-`, `_` and `.`, or another reason Nexus names.
- Another `FAILED: Nexus refused …` (at a role or a user): the reason after the colon is Nexus's
  (`(withheld: …)` when it quotes a password); fix it and run both blocks again.
- `FAILED: Nexus did not answer …`: the `curl:` line above it says why; run both blocks again once
  Nexus answers (step 6).
- `MISSING: …nexus-ca.pem`, `SSL certificate problem` or `curl: (60)`: run step 7, then both blocks
  again.
- `repository:` with `pathEnabled` `null`: the repository was made without path-based routing (for
  example in the web page). Delete it in **Settings** → **Repositories** and run both blocks again.
- a `curl:` line that names a proxy, CONNECT or SOCKS, or `curl: (6)`, `curl: (7)` or `curl: (28)`, and a
  proxy is in the way: this block reads no `.curlrc` (Windows: `_curlrc`), so its `proxy` and `noproxy` lines
  are ignored. A proxy set only there: in a new terminal, run
  `export HTTPS_PROXY=http://<proxy>:<port> https_proxy=http://<proxy>:<port>` (Windows:
  `$env:HTTPS_PROXY='http://<proxy>:<port>'`), run both blocks there (the password line first), then close
  that terminal. A proxy set in this terminal that your `.curlrc` alone exempted Nexus from: run
  `export NO_PROXY="<nexus-host>,${NO_PROXY:-$no_proxy}" no_proxy="<nexus-host>,${no_proxy:-$NO_PROXY}"`
  (Windows: `$env:NO_PROXY="<nexus-host>,$env:NO_PROXY"`), where `<nexus-host>` is the address you set in
  `NEXUS_REGISTRY` at the top of the second block, and run both blocks again. A proxy that needs a login or
  its own CA: run it from a machine that reaches Nexus directly. On Windows with an IP address in
  `NEXUS_REGISTRY`, the block reaches Nexus as `nexus.nexus.svc`, a name only this machine resolves: through
  an HTTP proxy, run it from a machine that reaches Nexus directly; through a SOCKS5 proxy, use
  `socks5://<proxy>:<port>` (not `socks5h://`) in place of `http://<proxy>:<port>`; and use `nexus.nexus.svc`
  in place of `<nexus-host>`.

## 10. Trust Nexus and push an image

podman and docker check Nexus's certificate first; until they trust Nexus's CA, `login` and `push`
stop with `x509: certificate signed by unknown authority`. Each person who pushes does this once on
their machine, with `nexus-ca.pem` from step 7.

### Trust Nexus's CA

**Linux, podman:** run this if you use podman on Linux, with `nexus-ca.pem` from step 7 in your
home folder. It copies Nexus's CA into `~/.config/containers/certs.d/<NEXUS_REGISTRY>`, the folder
in your home where podman looks for it; no `sudo` needed. You get a podman that trusts Nexus. Set
`NEXUS_REGISTRY` as in step 5.

```sh
NEXUS_REGISTRY="192.168.10.50"
NEXUS_CA="$HOME/nexus-ca.pem"

mkdir -p "$HOME/.config/containers/certs.d/$NEXUS_REGISTRY" \
  && cp "$NEXUS_CA" "$HOME/.config/containers/certs.d/$NEXUS_REGISTRY/ca.crt" && echo "podman trusts $NEXUS_REGISTRY"
```

**Linux, docker:** run this if you use docker on Linux, with `nexus-ca.pem` from step 7 in your
home folder. It copies Nexus's CA into `/etc/docker/certs.d/<NEXUS_REGISTRY>`, the system folder
where docker looks for it (podman reads this folder too). You get a docker that trusts Nexus:
docker 29.5 or newer reads the CA at once, without a restart; docker 29.0 to 29.4 logs in but stops
at the push with `x509` ([PREREQS.md](PREREQS.md#podman-and-docker-optional)). Set
`NEXUS_REGISTRY` as in step 5. Run it as a block of its own: it uses `sudo`.

```sh
NEXUS_REGISTRY="192.168.10.50"
sudo install -D -m 0644 "$HOME/nexus-ca.pem" "/etc/docker/certs.d/$NEXUS_REGISTRY/ca.crt" && echo "docker trusts $NEXUS_REGISTRY"
```

**macOS:** run this on a Mac, with podman or docker, with `nexus-ca.pem` from step 7 in your home
folder. It adds Nexus's CA to your login keychain as a trusted root CA (macOS asks for your
password). You get a keychain that trusts Nexus; then make your engine read it as in
[IMAGE.md step 2](IMAGE.md#2-trust-harbors-ca): podman `podman machine set --import-native-ca`,
Colima its own `certs.d`, Docker Desktop a restart.

```sh
security add-trusted-cert -r trustRoot -k "$HOME/Library/Keychains/login.keychain-db" "$HOME/nexus-ca.pem"
```

**Windows (PowerShell):** run this on Windows, with podman or docker, with `nexus-ca.pem` from
step 7 in your home folder. It adds Nexus's CA to your user's trusted root CAs (Windows asks you to
confirm with **Yes**). You get a Windows user that trusts Nexus; then podman
`podman machine set --import-native-ca` (machine stopped), or quit and start Docker Desktop. podman
without WSL ([PREREQS.md](PREREQS.md#windows-without-wsl)): in place of `podman machine set`, also
run the Linux podman block above on the Linux machine, with `nexus-ca.pem` in its home folder.

```powershell
Import-Certificate -FilePath "$HOME\nexus-ca.pem" -CertStoreLocation Cert:\CurrentUser\Root
```

**Expect:** `podman trusts <NEXUS_REGISTRY>` or `docker trusts <NEXUS_REGISTRY>`; macOS: no output;
Windows: a line with the CA's thumbprint and `CN=Nexus CA`.

**If not:** `Permission denied` at the docker line: run it as a user who may use `sudo`. A missing
`nexus-ca.pem` (`No such file`): run step 7 first.

### Push an image

This proves that you can push: it copies a small public image, `busybox`, into your repository.
Type the push user's password first, then run the second block, in the same terminal.

The second block logs in to Nexus as the push user, so type that user's password (step 9) first.
This line asks for it without showing it and keeps it in this terminal only, not in a file. You get
the password ready for the next block, which forgets it when it ends:

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'Push user password: '; IFS= read -rs NEXUS_PUSH_PASSWORD; echo
```

**Windows (PowerShell):**

```powershell
$NEXUS_PUSH_PASSWORD = Read-Host 'Push user password' -AsSecureString
```

Then run this, in the same terminal, to push a test image. It pulls `busybox` from Docker Hub,
names it
`<NEXUS_REGISTRY>/<NEXUS_REPO>/busybox:1.37.0`, logs in to Nexus as the push user, pushes it, and
logs out, so the login is not left on this machine. You get `busybox:1.37.0` in your repository,
the image step 11 pulls. Running it again stops at the push: a tag cannot be pushed twice. Set
`CONTAINER_ENGINE` to `podman` or `docker`, `NEXUS_REGISTRY` as in step 5, and `NEXUS_REPO` and
`NEXUS_PUSH_USER` as in step 9.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
CONTAINER_ENGINE="podman"
NEXUS_REGISTRY="192.168.10.50"
NEXUS_REPO="apps"
NEXUS_PUSH_USER="apps-push"

SRC="docker.io/library/busybox:1.37.0"
IMG="${NEXUS_REGISTRY}/${NEXUS_REPO}/busybox:1.37.0"
if [ -z "${NEXUS_PUSH_PASSWORD:-}" ]; then
  echo "STOPPED: type the push user's password first (the line above)"
elif "$CONTAINER_ENGINE" pull --platform linux/amd64 "$SRC" && "$CONTAINER_ENGINE" tag "$SRC" "$IMG" \
     && printf '%s\n' "$NEXUS_PUSH_PASSWORD" | "$CONTAINER_ENGINE" login -u "$NEXUS_PUSH_USER" --password-stdin "$NEXUS_REGISTRY"; then
  "$CONTAINER_ENGINE" push "$IMG" && echo "pushed: $IMG"
  "$CONTAINER_ENGINE" logout "$NEXUS_REGISTRY"
fi
unset NEXUS_PUSH_PASSWORD
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$CONTAINER_ENGINE = "podman"
$NEXUS_REGISTRY = "192.168.10.50"
$NEXUS_REPO = "apps"
$NEXUS_PUSH_USER = "apps-push"

$SRC = "docker.io/library/busybox:1.37.0"
$IMG = "$NEXUS_REGISTRY/$NEXUS_REPO/busybox:1.37.0"
$global:LASTEXITCODE = $null
if (-not $NEXUS_PUSH_PASSWORD -or $NEXUS_PUSH_PASSWORD.Length -eq 0) { "STOPPED: type the push user's password first (the line above)" } else {
  & $CONTAINER_ENGINE pull --platform linux/amd64 $SRC
  if ($LASTEXITCODE -eq 0) { & $CONTAINER_ENGINE tag $SRC $IMG }
  if ($LASTEXITCODE -eq 0) { [Net.NetworkCredential]::new('', $NEXUS_PUSH_PASSWORD).Password | & $CONTAINER_ENGINE login -u $NEXUS_PUSH_USER --password-stdin $NEXUS_REGISTRY }
  if ($LASTEXITCODE -eq 0) {
    & $CONTAINER_ENGINE push $IMG
    if ($LASTEXITCODE -eq 0) { "pushed: $IMG" }
    & $CONTAINER_ENGINE logout $NEXUS_REGISTRY
  }
}
Remove-Variable -ErrorAction SilentlyContinue NEXUS_PUSH_PASSWORD
```

</details>


**Expect:** the pull, `Login Succeeded`, the push, `pushed: <NEXUS_REGISTRY>/apps/busybox:1.37.0`,
then `Removed login credentials for …` (docker: `Removing login credentials for …`; docker also
prints a warning that credentials are stored unencrypted, which the logout removes, and `Not all
multiplatform-content is present and only the available single-platform image was pushed`).

**If not:**
- `x509: certificate signed by unknown authority`: trust the CA for your OS and engine (above).
- `unauthorized` (podman: `invalid username/password`) at the login: the push user's name or
  password is wrong (step 9).
- `unauthorized` at `writing manifest` after `Login Succeeded`, or `denied` or
  `insufficient_scope`: the user may not push to this repository (step 9's role).
- `StatusCode: 405`: `NEXUS_REPO` is not the repository's name.
- `redeploy is not allowed` or `cannot be updated`: this tag was pushed before (also when you run
  this step again); tags in this repository cannot be replaced. Push with a new tag.

## 11. Let VKS clusters pull from Nexus

A VKS cluster's nodes pull images themselves, so they must trust Nexus's CA, and, because anonymous
access is off, each namespace in the cluster (inside the VKS cluster, not a vSphere Namespace) that
pulls from Nexus needs a login for Nexus. Run this for each VKS cluster that pulls from Nexus,
including Nexus's own cluster if it runs images from Nexus.

### Make the nodes trust Nexus's CA

Run this first, once per VKS cluster that pulls, on a machine with `nexus-ca.pem` (step 7) and the
Supervisor kubeconfig. VKS adds a CA to every node of a cluster from a Secret in the cluster's
vSphere Namespace, named `<cluster>-user-trusted-ca-secret`, that the cluster's `osConfiguration`
setting points at. This creates that Secret on the Supervisor with `nexus-ca.pem` under the key
`nexus-ca` (Broadcom requires the CA, base64-encoded twice in the Secret, and not the server's own
certificate:
[KB 448189](https://knowledge.broadcom.com/external/article/448189/ssltls-server-certificates-specified-in.html));
the cluster does not change yet. You get the Secret that the cluster's setting (below) points at.
It needs the **Namespaces Edit** role on the vSphere Namespace. Set `VSPHERE_NAMESPACE` to the
cluster's vSphere Namespace and `VKS_CLUSTER` to the pulling cluster's name. Set
`SUPERVISOR_CONTEXT` to the name of your Supervisor login from SUPERVISOR-LOGIN.md.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
NEXUS_CA="$HOME/nexus-ca.pem"
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"

S="${VKS_CLUSTER}-user-trusted-ca-secret"
if ! openssl x509 -in "$NEXUS_CA" -noout -subject; then
  echo "FAILED: $NEXUS_CA is not a certificate (step 7)"
elif kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get secret "$S" >/dev/null 2>&1; then
  echo "STOPPED: the Secret $S exists already; add a key to it (below)"
else
  B="$(base64 < "$NEXUS_CA" | tr -d '\n')" && [ -n "$B" ] \
    && kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" create secret generic "$S" --from-literal=nexus-ca="$B"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$NEXUS_CA = "$HOME\nexus-ca.pem"
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"

$S = "$VKS_CLUSTER-user-trusted-ca-secret"
$global:LASTEXITCODE = $null
$PEM = Get-Content -Raw -ErrorAction SilentlyContinue $NEXUS_CA
if (-not $PEM -or $PEM -notmatch 'BEGIN CERTIFICATE') { "FAILED: $NEXUS_CA is not a certificate (step 7)" } else {
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE get secret $S 2>$null | Out-Null
  if ($LASTEXITCODE -eq 0) { "STOPPED: the Secret $S exists already; add a key to it (below)" } else {
    $B = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($PEM))
    kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE create secret generic $S "--from-literal=nexus-ca=$B"
  }
}
```

</details>

**Expect:** `subject=CN = Nexus CA` (newer OpenSSL: `subject=CN=Nexus CA`; Linux), then
`secret/my-vks-cluster-user-trusted-ca-secret created`.

**If not:**
- `forbidden`: you need the **Namespaces Edit** role on the vSphere Namespace.
- `STOPPED: the Secret … exists already`: add Nexus's CA to it under a new key, as below, and use
  that key in the cluster's `secretRef`.

**Add a key to the Secret, or change the CA later.** Run this instead of the block above when the
Secret exists already, or later to change the CA (a new Nexus, or step 5's CA renewed): VKS does not
watch the Secret, so keep the Secret's name and put the CA under a new key. It adds `nexus-ca.pem`
to the Secret under the key `NEXUS_CA_KEY` (`nexus-ca-2`, then `nexus-ca-3`, …), base64-encoded
twice, and keeps the Secret's other keys. You get the CA under the new key; then point the cluster's
`secretRef.key` at it with `kubectl --kubeconfig <Supervisor kubeconfig> -n <vSphere Namespace> edit
cluster <cluster name>` (it opens the cluster in a text editor; saving starts the node update,
below). Set `VSPHERE_NAMESPACE` and `VKS_CLUSTER` as in the block above, and `NEXUS_CA_KEY` to a key the
Secret does not have yet. Set `SUPERVISOR_CONTEXT` to the name of your Supervisor login from
SUPERVISOR-LOGIN.md.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
NEXUS_CA="$HOME/nexus-ca.pem"
NEXUS_CA_KEY="nexus-ca-2"
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"

S="${VKS_CLUSTER}-user-trusted-ca-secret"
if ! openssl x509 -in "$NEXUS_CA" -noout -subject; then
  echo "FAILED: $NEXUS_CA is not a certificate (step 7)"
elif B="$(base64 < "$NEXUS_CA" | tr -d '\n' | base64 | tr -d '\n')" && [ -n "$B" ]; then
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" patch secret "$S" --type merge -p "{\"data\":{\"$NEXUS_CA_KEY\":\"$B\"}}"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$NEXUS_CA = "$HOME\nexus-ca.pem"
$NEXUS_CA_KEY = "nexus-ca-2"
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"

$S = "$VKS_CLUSTER-user-trusted-ca-secret"
$T = Join-Path $env:TEMP "nexus-ca-patch.json"
$PEM = Get-Content -Raw -ErrorAction SilentlyContinue $NEXUS_CA
if (-not $PEM -or $PEM -notmatch 'BEGIN CERTIFICATE') { "FAILED: $NEXUS_CA is not a certificate (step 7)" } else {
  $B = [Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes([Convert]::ToBase64String([Text.Encoding]::ASCII.GetBytes($PEM))))
  '{"data":{"' + $NEXUS_CA_KEY + '":"' + $B + '"}}' | Set-Content -Encoding ascii $T
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE patch secret $S --type merge --patch-file $T
  Remove-Item -Force -ErrorAction SilentlyContinue $T
}
```

</details>

**Expect:** `subject=CN = Nexus CA` (newer OpenSSL: `subject=CN=Nexus CA`; Linux), then
`secret/my-vks-cluster-user-trusted-ca-secret patched`.

**If not:** `not found`: the Secret does not exist; run the block before this one instead.
`forbidden`: you need the **Namespaces Edit** role on the vSphere Namespace.
<!-- TODO-MEASURE: on VKS 3.8, that a new key in the same Secret plus a secretRef.key change rolls the nodes with the new CA -->

Then point the cluster at it.

**A new cluster:** add these lines under `variables:` in `cluster.yaml`
([CLUSTER.md step 9](CLUSTER.md#9-create-the-cluster-with-kubectl-and-a-yaml-file)), with your
cluster's name in `name:`, and create the cluster as that step says:

```yaml
      - name: osConfiguration
        value:
          trust:
            additionalTrustedCAs:
              - caCert:
                  secretRef:
                    name: my-vks-cluster-user-trusted-ca-secret
                    key: nexus-ca
```

**An existing cluster:** run this to add the same setting to a cluster that runs already; do Nexus's
own cluster last: Nexus is unavailable for a few minutes while its pod moves to the new worker. It
adds the `osConfiguration` setting, with the Secret's key `nexus-ca`, to the cluster on the
Supervisor, and stops if the cluster has that setting already. You get a cluster whose nodes trust
Nexus's CA once VKS has updated them. VKS updates every node: it replaces some and may update others
in place (a cluster with one control-plane node and one worker had both replaced in about 5
minutes), so pods move. Set `VSPHERE_NAMESPACE` and `VKS_CLUSTER` as above. Set `SUPERVISOR_CONTEXT` to
the name of your Supervisor login from SUPERVISOR-LOGIN.md.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"

S="${VKS_CLUSTER}-user-trusted-ca-secret"
P='[{"op":"add","path":"/spec/topology/variables/-","value":{"name":"osConfiguration","value":{"trust":{"additionalTrustedCAs":[{"caCert":{"secretRef":{"name":"'"$S"'","key":"nexus-ca"}}}]}}}}]'
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif ! J="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get cluster "$VKS_CLUSTER" -o json)"; then
  echo "FAILED: cannot read the cluster (see the error above)"
elif printf '%s' "$J" | jq -e '[.spec.topology.variables[]? | select(.name == "osConfiguration")] | length > 0' >/dev/null; then
  echo "STOPPED: the cluster has an osConfiguration setting already; add the caCert to it by hand (kubectl --kubeconfig '$SUPERVISOR_KUBECONFIG' -n $VSPHERE_NAMESPACE edit cluster $VKS_CLUSTER)"
else
  kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" patch cluster "$VKS_CLUSTER" --type json -p "$P" --dry-run=server >/dev/null \
    && kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" patch cluster "$VKS_CLUSTER" --type json -p "$P"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-vks-cluster"
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"

$S = "$VKS_CLUSTER-user-trusted-ca-secret"
$T = Join-Path $env:TEMP "nexus-trust-patch.json"
'[{"op":"add","path":"/spec/topology/variables/-","value":{"name":"osConfiguration","value":{"trust":{"additionalTrustedCAs":[{"caCert":{"secretRef":{"name":"' + $S + '","key":"nexus-ca"}}}]}}}}]' | Set-Content -Encoding ascii $T
$global:LASTEXITCODE = $null
$J = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE get cluster $VKS_CLUSTER -o json | Out-String
if ($LASTEXITCODE -ne 0) { "FAILED: cannot read the cluster (see the error above)" } elseif (@((ConvertFrom-Json $J).spec.topology.variables | Where-Object { $_.name -eq 'osConfiguration' }).Count) {
  "STOPPED: the cluster has an osConfiguration setting already; add the caCert to it by hand (kubectl --kubeconfig '$SUPERVISOR_KUBECONFIG' -n $VSPHERE_NAMESPACE edit cluster $VKS_CLUSTER)"
} else {
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE patch cluster $VKS_CLUSTER --type json --patch-file $T --dry-run=server | Out-Null
  if ($LASTEXITCODE -eq 0) { kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE patch cluster $VKS_CLUSTER --type json --patch-file $T }
}
Remove-Item -Force -ErrorAction SilentlyContinue $T
```

</details>

**Expect:** `cluster.cluster.x-k8s.io/my-vks-cluster patched`. Then run
[CLUSTER.md step 10](CLUSTER.md#10-resize-the-cluster-optional)'s check until both lines say `True`
(while nodes are updated they say `False`).

**If not:**
- `STOPPED: … osConfiguration setting already`: the cluster trusts another CA already; add a second
  `- caCert:` entry under its `additionalTrustedCAs` with the `kubectl … edit cluster` command the
  line prints, with this Secret's name and Nexus's key (`nexus-ca`, or the key you added above).
- `admission webhook … denied`: the cluster class refuses the variable; send the error to the
  vSphere administrator.

**A cluster made by [ARGOCD.md](ARGOCD.md#6-create-a-vks-cluster-with-argocd):** its chart has no setting for this. The patch above
works, but ArgoCD then shows the cluster OutOfSync, and a later SYNC removes the setting and updates
the nodes again; do not sync that Application afterwards.

### Check that a cluster can pull

Run this after the nodes are updated (above), once per pulling VKS cluster. Type the pull user's
password first, then run the second block, in the same terminal.

The second block stores the pull user's login in the cluster, so type that user's password
(step 9) first. This line asks for it without showing it and keeps it in this terminal only, not in
a file. You get the password ready for the next block, which forgets it when it ends:

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'Pull user password: '; IFS= read -rs NEXUS_PULL_PASSWORD; echo
```

**Windows (PowerShell):**

```powershell
$NEXUS_PULL_PASSWORD = Read-Host 'Pull user password' -AsSecureString
```

Then run this, in the same terminal, to give the cluster Nexus's login and test it. It stores the
pull user's login (it may only read) in the
namespace `default` of the VKS cluster as a pull secret: the Secret `nexus-pull` (the cluster's way
to store a password), keyed by exactly `NEXUS_REGISTRY` (as in the image names). It then runs a
test pod with the image from step 10 and deletes the pod. You get a pull secret that apps in
`default` can use, and `OK:` when the cluster pulled the image. Running it again updates the Secret
and runs the test again. Set `VKS_CLUSTER` to the pulling cluster's name, `NEXUS_REGISTRY` as in
step 5, and `NEXUS_REPO` and `NEXUS_PULL_USER` as in step 9.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
NEXUS_REGISTRY="192.168.10.50"
NEXUS_REPO="apps"
NEXUS_PULL_USER="apps-pull"

VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
kc() { kubectl --kubeconfig "$VKS_KUBECONFIG" -n default "$@"; }
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif [ -z "${NEXUS_PULL_PASSWORD:-}" ]; then
  echo "STOPPED: type the pull user's password first (the line above)"
elif PW="$NEXUS_PULL_PASSWORD" jq -n --arg h "$NEXUS_REGISTRY" --arg u "$NEXUS_PULL_USER" \
    '{apiVersion: "v1", kind: "Secret", type: "kubernetes.io/dockerconfigjson", metadata: {name: "nexus-pull"},
      data: {".dockerconfigjson": ({auths: {($h): {username: $u, password: env.PW,
        auth: ("\($u):\(env.PW)" | @base64)}}} | tojson | @base64)}}' | kc apply -f -; then
  kc delete pod nexus-pull-check --ignore-not-found >/dev/null
  kc apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: nexus-pull-check
spec:
  restartPolicy: Never
  automountServiceAccountToken: false
  imagePullSecrets:
    - name: nexus-pull
  securityContext:
    runAsNonRoot: true
    runAsUser: 65532
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: check
      image: ${NEXUS_REGISTRY}/${NEXUS_REPO}/busybox:1.37.0
      imagePullPolicy: Always
      command: ["true"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
EOF
  PUID="$(kc get pod nexus-pull-check -o jsonpath='{.metadata.uid}')"
  M=""; PH=""; n=0
  until [ -z "$PUID" ] || [ -n "$M" ] || [ "$PH" = Succeeded ] || [ "$PH" = Failed ] || [ "$n" -ge 24 ]; do
    n=$((n + 1)); sleep 5
    PH="$(kc get pod nexus-pull-check -o jsonpath='{.status.phase}')"
    M="$(kc get events --field-selector "involvedObject.uid=$PUID,reason=Failed" -o jsonpath='{.items[*].message}')"
  done
  kc delete pod nexus-pull-check --ignore-not-found >/dev/null
  case "${PUID:+made}:$PH:$M" in
    :*)                echo "FAILED: the test pod was not made (see the error above)" ;;
    *:Succeeded:*)     echo "OK: the cluster pulled ${NEXUS_REGISTRY}/${NEXUS_REPO}/busybox:1.37.0" ;;
    *"unknown authority"*) echo "CA: the nodes do not trust Nexus's CA yet" ;;
    *"certificate is valid for"*|*"cannot validate certificate"*|*"doesn't contain any IP SANs"*)
                       echo "NAME: Nexus's certificate is not for $NEXUS_REGISTRY (step 5)" ;;
    *"no such host"*)  echo "DNS: the nodes cannot resolve $NEXUS_REGISTRY" ;;
    *nauthorized*|*"access denied"*|*denied*) echo "LOGIN: Nexus refused the login in the Secret nexus-pull" ;;
    *"not found"*)     echo "IMAGE: no such image in Nexus (step 10)" ;;
    "made:Failed:")    echo "OTHER: the test pod failed and the cluster gave no reason" ;;
    "made:$PH:")       echo "NO ANSWER: the cluster reported nothing in 2 minutes" ;;
    *)                 echo "OTHER: $M" ;;
  esac
else
  echo "FAILED: the Secret nexus-pull was not made (see the error above)"
fi
unset NEXUS_PULL_PASSWORD
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$NEXUS_REGISTRY = "192.168.10.50"
$NEXUS_REPO = "apps"
$NEXUS_PULL_USER = "apps-pull"

$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
function kc { $input | kubectl --kubeconfig $VKS_KUBECONFIG -n default @args }
$global:LASTEXITCODE = $null
if (-not $NEXUS_PULL_PASSWORD -or $NEXUS_PULL_PASSWORD.Length -eq 0) { "STOPPED: type the pull user's password first (the line above)" } else {
  $P = [Net.NetworkCredential]::new('', $NEXUS_PULL_PASSWORD).Password
  $AUTH = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("${NEXUS_PULL_USER}:$P"))
  $CFG = @{ auths = @{ $NEXUS_REGISTRY = @{ username = $NEXUS_PULL_USER; password = $P; auth = $AUTH } } } | ConvertTo-Json -Depth 5 -Compress
  @{ apiVersion = 'v1'; kind = 'Secret'; type = 'kubernetes.io/dockerconfigjson'; metadata = @{ name = 'nexus-pull' }
     data = @{ '.dockerconfigjson' = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($CFG)) } } | ConvertTo-Json -Depth 5 | kc apply -f -
  $P = $null; $AUTH = $null; $CFG = $null
  if ($LASTEXITCODE -eq 0) {
    kc delete pod nexus-pull-check --ignore-not-found | Out-Null
    @"
apiVersion: v1
kind: Pod
metadata:
  name: nexus-pull-check
spec:
  restartPolicy: Never
  automountServiceAccountToken: false
  imagePullSecrets:
    - name: nexus-pull
  securityContext:
    runAsNonRoot: true
    runAsUser: 65532
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: check
      image: $NEXUS_REGISTRY/$NEXUS_REPO/busybox:1.37.0
      imagePullPolicy: Always
      command: ["true"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
"@ | kc apply -f -
    $PUID = kc get pod nexus-pull-check -o 'jsonpath={.metadata.uid}'
    $M = ''; $PH = ''; $n = 0
    while ($PUID -and -not $M -and $PH -ne 'Succeeded' -and $PH -ne 'Failed' -and $n -lt 24) {
      $n++; Start-Sleep -Seconds 5
      $PH = kc get pod nexus-pull-check -o 'jsonpath={.status.phase}'
      $M = "$(kc get events --field-selector "involvedObject.uid=$PUID,reason=Failed" -o 'jsonpath={.items[*].message}')"
    }
    kc delete pod nexus-pull-check --ignore-not-found | Out-Null
    if (-not $PUID) { "FAILED: the test pod was not made (see the error above)" } elseif ($PH -eq 'Succeeded') { "OK: the cluster pulled $NEXUS_REGISTRY/$NEXUS_REPO/busybox:1.37.0" } elseif ($M -like '*unknown authority*') { "CA: the nodes do not trust Nexus's CA yet" } elseif ($M -like '*certificate is valid for*' -or $M -like '*cannot validate certificate*' -or $M -like "*doesn't contain any IP SANs*") { "NAME: Nexus's certificate is not for $NEXUS_REGISTRY (step 5)" } elseif ($M -like '*no such host*') { "DNS: the nodes cannot resolve $NEXUS_REGISTRY" } elseif ($M -like '*nauthorized*' -or $M -like '*denied*') { "LOGIN: Nexus refused the login in the Secret nexus-pull" } elseif ($M -like '*not found*') { "IMAGE: no such image in Nexus (step 10)" } elseif (-not $M -and $PH -eq 'Failed') { "OTHER: the test pod failed and the cluster gave no reason" } elseif (-not $M) { "NO ANSWER: the cluster reported nothing in 2 minutes" } else { "OTHER: $M" }
  } else { "FAILED: the Secret nexus-pull was not made (see the error above)" }
}
Remove-Variable -ErrorAction SilentlyContinue NEXUS_PULL_PASSWORD
```

</details>

**Expect:** `secret/nexus-pull created` (or `configured`), `pod/nexus-pull-check created`, then
`OK: the cluster pulled <NEXUS_REGISTRY>/apps/busybox:1.37.0`. An app in the namespace uses the
login with `imagePullSecrets: [{name: nexus-pull}]` in its pod spec; for another namespace, run
this block with `-n default` changed.

**If not:**
- `FAILED: the Secret nexus-pull was not made` with `Unauthorized` or `provide credentials` above
  it: the login in `<file>` has expired; save the kubeconfig again
  ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig)), type the password and run this block
  again.
- `FAILED: the test pod was not made`: the cluster refused the pod; the error above says why.
- `NO ANSWER: …`: the node did not try to pull in 2 minutes; check that the cluster's nodes are
  `Ready`, then run both blocks again.
- `IMAGE: …`: push `busybox:1.37.0` to `NEXUS_REPO` (step 10).
- `OTHER: the test pod failed and the cluster gave no reason`: run both blocks again; if it says the
  same, check that the nodes are `Ready` and have free memory and disk.
- `CA: …`: the nodes are still being updated (wait until CLUSTER.md step 10's check says `True`
  twice, above), or the cluster does not point at the Secret (above).
- `NAME: …`: `NEXUS_REGISTRY` is not the value step 5 was run with.
- `DNS: …`: the DNS server the nodes use does not have the record for `NEXUS_REGISTRY`.
- `LOGIN: …`: the pull user's name or password is wrong, or the Secret's key is not exactly
  `NEXUS_REGISTRY`.
- `OTHER: …` on Nexus's own cluster while its nodes are updated: Nexus is moving to the new worker;
  wait until CLUSTER.md step 10's check says `True` and run both blocks again.
- `OTHER: …` with `i/o timeout` or `connection refused` at other times: the nodes cannot reach
  Nexus's address on port 443: a network or firewall matter.

## 12. Back up Nexus

Run this regularly, and before you change Nexus, to have a copy to restore (below); run it when
nobody pushes and no cleanup or compact task runs. Sonatype backs up the database with PostgreSQL's
own tools and the files at about the same time ([Backup and
restore](https://help.sonatype.com/en/backup-and-restore.html)). This copies, to a new folder
`nexus-backup-<date>-<time>` in your home: a dump of the database, Nexus's images and files
(`blobs`), Nexus's node identity (`keystores`), Nexus's CA (`nexus-ca.json`) and the image names of
Nexus and PostgreSQL (`images.txt`), then checks the copy; Nexus keeps running. You get a backup
folder, a new one each run: keep it as safe as an administrator's password, because `nexus-ca.json`
holds the private key of Nexus's CA, every cluster that pulls from Nexus (step 11) and every Mac or
Windows machine that added it in step 10 trusts that CA, and whoever has the file can make
certificates those clusters trust. Make sure your machine has room for the `blobs` folder; step 9's
repository can hold up to 20 GiB. Set `VKS_CLUSTER` to Nexus's cluster's name.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-nexus-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

D="$HOME/nexus-backup-$(date +%Y%m%d-%H%M%S)"
kc() { kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus "$@"; }
N="?"; L="?"
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif mkdir -m 700 "$D" \
   && kc get secret nexus-ca -o json | jq 'del(.metadata.uid, .metadata.resourceVersion, .metadata.creationTimestamp,
        .metadata.managedFields, .metadata.ownerReferences,
        .metadata.annotations["kubectl.kubernetes.io/last-applied-configuration"])' > "$D/nexus-ca.json" \
   && jq -e '.data["tls.key"] and .metadata.annotations["cert-manager.io/certificate-name"]' "$D/nexus-ca.json" >/dev/null \
   && kc get statefulset nexus postgres -o jsonpath='{range .items[*]}{.metadata.name}={.spec.template.spec.containers[0].image}{"\n"}{end}' > "$D/images.txt" \
   && kc exec postgres-0 -- sh -c 'pg_dump -U "$POSTGRES_USER" -d nexus -Fc -f /tmp/nexus-db.dump' \
   && kc cp postgres-0:/tmp/nexus-db.dump "$D/nexus-db.dump" \
   && kc cp -c nexus nexus-0:/nexus-data/blobs "$D/blobs" \
   && kc cp -c nexus nexus-0:/nexus-data/keystores "$D/keystores" \
   && F="$(kc exec nexus-0 -c nexus -- find /nexus-data/blobs -type f)" \
   && N="$(printf '%s\n' "$F" | grep -c .)" && L="$(find "$D/blobs" -type f | grep -c .)" \
   && [ -s "$D/nexus-db.dump" ] && [ -e "$D/keystores/node" ] && [ -s "$D/images.txt" ] && [ "$L" -ge "$N" ]; then
  du -sh "$D"/* && echo "backed up to $D ($L of $N blob files)"
else
  echo "FAILED: the backup in $D is not complete ($L of $N blob files; see the error above)"
fi
kc exec postgres-0 -- rm -f /tmp/nexus-db.dump
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-nexus-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

$D = "$HOME\nexus-backup-$(Get-Date -Format yyyyMMdd-HHmmss)"
function kc { kubectl --kubeconfig $VKS_KUBECONFIG -n nexus @args }
$global:LASTEXITCODE = 1
if (New-Item -ItemType Directory -Path $D -ErrorAction SilentlyContinue) {
  $SID = [Security.Principal.WindowsIdentity]::GetCurrent().User.Value
  icacls $D /inheritance:r /grant:r "*${SID}:(OI)(CI)F"
}
Push-Location $D
if ($LASTEXITCODE -eq 0) {
  $S = kc get secret nexus-ca -o json | Out-String | ConvertFrom-Json
  if ($LASTEXITCODE -eq 0 -and $S.data.'tls.key' -and $S.metadata.annotations.'cert-manager.io/certificate-name') {
    foreach ($p in 'uid', 'resourceVersion', 'creationTimestamp', 'managedFields', 'ownerReferences') { $S.metadata.PSObject.Properties.Remove($p) }
    $S.metadata.annotations.PSObject.Properties.Remove('kubectl.kubernetes.io/last-applied-configuration')
    $S | ConvertTo-Json -Depth 10 | Set-Content -Encoding ascii nexus-ca.json
  } else { $global:LASTEXITCODE = 1 }
}
if ($LASTEXITCODE -eq 0) { $NI = kc get statefulset nexus -o 'jsonpath={.spec.template.spec.containers[0].image}' }
if ($LASTEXITCODE -eq 0) { $PI = kc get statefulset postgres -o 'jsonpath={.spec.template.spec.containers[0].image}' }
if ($LASTEXITCODE -eq 0) { "nexus=$NI", "postgres=$PI" | Set-Content -Encoding ascii images.txt }
if ($LASTEXITCODE -eq 0) { kc exec postgres-0 '--' sh -c 'pg_dump -U \"$POSTGRES_USER\" -d nexus -Fc -f /tmp/nexus-db.dump' }
if ($LASTEXITCODE -eq 0) { kc cp postgres-0:/tmp/nexus-db.dump nexus-db.dump }
if ($LASTEXITCODE -eq 0) { kc cp -c nexus nexus-0:/nexus-data/blobs blobs }
if ($LASTEXITCODE -eq 0) { kc cp -c nexus nexus-0:/nexus-data/keystores keystores }
$N = '?'; $L = '?'
if ($LASTEXITCODE -eq 0) { $N = @(kc exec nexus-0 -c nexus '--' find /nexus-data/blobs -type f).Count }
if ($LASTEXITCODE -eq 0) { $L = @(Get-ChildItem -Recurse -File -Force blobs -ErrorAction SilentlyContinue).Count }
if ($LASTEXITCODE -eq 0 -and (Test-Path nexus-db.dump) -and (Get-Item nexus-db.dump).Length -gt 0 -and (Test-Path keystores\node) -and (Test-Path images.txt) -and $L -ge $N) {
  Get-ChildItem | ForEach-Object { "{0} {1:N0} MB" -f $_.Name, ((Get-ChildItem -Recurse -File $_.FullName | Measure-Object Length -Sum).Sum / 1MB) }
  "backed up to $D ($L of $N blob files)"
} else { "FAILED: the backup in $D is not complete ($L of $N blob files; see the error above)" }
Pop-Location
kc exec postgres-0 '--' rm -f /tmp/nexus-db.dump
```

</details>

**Expect:** a size line for `blobs`, `images.txt`, `keystores`, `nexus-ca.json` and `nexus-db.dump`,
then `backed up to …` with the same number twice in `(… of … blob files)`. `tar: Removing leading`
lines from kubectl are harmless.

**If not:** `FAILED: …`: run the block again; a folder from a failed run is not a backup (kubectl
copies nothing and still succeeds when a path in the pod is missing, so the block counts the
files). Keep backups somewhere other than this machine as well, as safe as the folder here.

### Restore Nexus

This puts a backup from the block above back into Nexus: its database, images, users, settings and
CA. Nexus must run the same images as when the backup was made (`images.txt`; the block checks).

- **Nexus's namespace still exists on its cluster** (its data is lost or damaged): run only the
  restore block below. Nexus keeps its address and CA; nothing changes for those who push or pull,
  besides images pushed and passwords changed after the backup.
- **A new cluster, or the namespace is gone**: run steps 1 to 3, then the first block below (it puts
  the CA back), then steps 4 to 7 with the images from `images.txt`, then the restore block. Skip
  steps 8 and 9. Nexus gets a new address from step 4. If `NEXUS_REGISTRY` is a DNS name, point it
  at the new address; nothing else changes. If it is an IP address, run steps 10 and 11 with the new
  address after the restore (step 10's push then says the tag exists).

Put the CA back (new cluster only; after step 3, before step 5). Run this so that step 5 reuses the
backup's CA instead of making a new one. It creates the Secret `nexus-ca` in the namespace `nexus`
from the backup's `nexus-ca.json`, and stops if a CA is there already. You get Nexus's old CA back,
so those who push and pull keep trusting Nexus after the restore. Set `VKS_CLUSTER` to the new
cluster's name and `NEXUS_BACKUP` to the backup's folder:

**Linux, macOS, WSL (bash or zsh):**

```sh
VKS_CLUSTER="my-nexus-cluster"
NEXUS_BACKUP="$HOME/nexus-backup-20260101-120000"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

if [ ! -s "$NEXUS_BACKUP/nexus-ca.json" ]; then
  echo "MISSING: $NEXUS_BACKUP/nexus-ca.json (step 12)"
elif kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus get secret nexus-ca >/dev/null 2>&1; then
  echo "STOPPED: namespace nexus has a CA already (see If not)"
else
  kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus create -f "$NEXUS_BACKUP/nexus-ca.json"
fi
```

**Windows (PowerShell):**

```powershell
$VKS_CLUSTER = "my-nexus-cluster"
$NEXUS_BACKUP = "$HOME\nexus-backup-20260101-120000"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

if (-not (Test-Path "$NEXUS_BACKUP\nexus-ca.json")) { "MISSING: $NEXUS_BACKUP\nexus-ca.json (step 12)" } else {
  kubectl --kubeconfig $VKS_KUBECONFIG -n nexus get secret nexus-ca 2>$null | Out-Null
  if ($LASTEXITCODE -eq 0) { "STOPPED: namespace nexus has a CA already (see If not)" } else { kubectl --kubeconfig $VKS_KUBECONFIG -n nexus create -f "$NEXUS_BACKUP\nexus-ca.json" }
}
```

**Expect:** `secret/nexus-ca created`. After steps 5 to 7, step 7 saves the same CA as before.

**If not:** `STOPPED: …`: step 5 ran before this block and made a new CA. Remove it with
`kubectl --kubeconfig <file> -n nexus delete certificate nexus-ca nexus-tls`, then the same with
`secret nexus-ca nexus-tls`, run this block again, then step 5 again.

Then run this to put the backup back (both cases above). It checks that Nexus runs the backup's
images, then **stops Nexus and deletes its database, images (blobs) and keystores, then puts the
backup's in their place: anything pushed, created or changed since the backup is gone for good.**
You get Nexus as it was at the backup, with its users, passwords and images. Set `VKS_CLUSTER` to
Nexus's cluster's name and `NEXUS_BACKUP` to the backup's folder:

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-nexus-cluster"
NEXUS_BACKUP="$HOME/nexus-backup-20260101-120000"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

B="$NEXUS_BACKUP"
vks_kc() { kubectl --kubeconfig "$VKS_KUBECONFIG" -n nexus "$@"; }
I="$(vks_kc get statefulset nexus postgres -o jsonpath='{range .items[*]}{.metadata.name}={.spec.template.spec.containers[0].image}{"\n"}{end}')"
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif [ ! -s "$B/nexus-db.dump" ] || [ ! -e "$B/keystores/node" ] || [ ! -d "$B/blobs" ] || [ ! -s "$B/images.txt" ]; then
  echo "MISSING: a complete backup in $B (step 12)"
elif [ -z "$I" ] || [ "$I" != "$(tr -d '\r' < "$B/images.txt")" ]; then
  echo "STOPPED: Nexus runs other images than the backup:"; printf '%s\n' "$I"; echo "backup:"; tr -d '\r' < "$B/images.txt"
elif ! { vks_kc scale statefulset nexus --replicas=0 && vks_kc wait --for=delete pod/nexus-0 --timeout=5m; }; then
  echo "FAILED: Nexus did not stop (see the error above)"
elif ! { vks_kc cp "$B/nexus-db.dump" postgres-0:/tmp/nexus-db.dump && vks_kc exec postgres-0 -- sh -c \
    'psql -U "$POSTGRES_USER" -d postgres -v ON_ERROR_STOP=1 -c "DROP DATABASE nexus WITH (FORCE)" -c "CREATE DATABASE nexus OWNER $POSTGRES_USER" && pg_restore -U "$POSTGRES_USER" -d nexus --no-owner --no-acl --exit-on-error --single-transaction /tmp/nexus-db.dump'; }; then
  vks_kc exec postgres-0 -- rm -f /tmp/nexus-db.dump
  echo "FAILED: the database was not restored (see the error above); Nexus stays stopped"
else
  vks_kc exec postgres-0 -- rm -f /tmp/nexus-db.dump
  P="$(vks_kc get statefulset postgres -o jsonpath='{.spec.template.spec.containers[0].image}')"
  vks_kc apply -f - <<EOF
apiVersion: v1
kind: Pod
metadata:
  name: nexus-restore
spec:
  restartPolicy: Never
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 200
    runAsGroup: 200
    fsGroup: 200
    fsGroupChangePolicy: OnRootMismatch
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: restore
      image: ${P}
      command: ["sleep", "86400"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: data
          mountPath: /nexus-data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data-nexus-0
EOF
  E="$(cd "$B" >/dev/null && find blobs keystores -type f | LC_ALL=C sort)"
  if vks_kc wait --for=condition=Ready pod/nexus-restore --timeout=5m \
     && vks_kc exec nexus-restore -- rm -rf /nexus-data/blobs /nexus-data/keystores /nexus-data/admin.password \
     && (cd "$B" >/dev/null && vks_kc cp blobs nexus-restore:/nexus-data/blobs && vks_kc cp keystores nexus-restore:/nexus-data/keystores) \
     && G="$(vks_kc exec nexus-restore -- sh -c 'cd /nexus-data && find blobs keystores -type f | LC_ALL=C sort')" \
     && [ "$G" = "$E" ]; then
    vks_kc delete pod nexus-restore --wait >/dev/null
    if ! { vks_kc scale statefulset nexus --replicas=1 && vks_kc rollout status statefulset/nexus --timeout=15m; }; then
      echo "FAILED: Nexus did not start after the restore (see If not)"
    else
      if ! C="$(vks_kc get secret nexus-ca -o jsonpath='{.data.tls\.crt}')" || [ -z "$C" ]; then
        echo "FAILED: no tls.crt read from the Secret nexus-ca (see the error above, if any)"
      elif [ "$C" = "$(jq -r '.data["tls.crt"]' "$B/nexus-ca.json")" ]; then
        echo "CA: the backup's"
      else
        echo "CA: not the backup's"
      fi
      echo "restored from $B ($(printf '%s\n' "$E" | grep -c .) files)"
    fi
  else
    vks_kc delete pod nexus-restore --ignore-not-found >/dev/null
    echo "FAILED: the files were not restored (see the error above); Nexus stays stopped"
  fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-nexus-cluster"
$NEXUS_BACKUP = "$HOME\nexus-backup-20260101-120000"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

function vks_kc { $input | kubectl --kubeconfig $VKS_KUBECONFIG -n nexus @args }
$global:LASTEXITCODE = $null
$I = "nexus=$(vks_kc get statefulset nexus -o 'jsonpath={.spec.template.spec.containers[0].image}')`npostgres=$(vks_kc get statefulset postgres -o 'jsonpath={.spec.template.spec.containers[0].image}')"
$BI = if (Test-Path "$NEXUS_BACKUP\images.txt") { @(Get-Content "$NEXUS_BACKUP\images.txt" | Where-Object { $_ }) -join "`n" }
if (-not ((Test-Path "$NEXUS_BACKUP\nexus-db.dump") -and (Test-Path "$NEXUS_BACKUP\keystores\node") -and (Test-Path "$NEXUS_BACKUP\blobs") -and $BI)) {
  "MISSING: a complete backup in $NEXUS_BACKUP (step 12)"
} elseif (-not $I -or $I -ne $BI) {
  "STOPPED: Nexus runs other images than the backup:"; $I; "backup:"; $BI
} else {
  Push-Location $NEXUS_BACKUP
  vks_kc scale statefulset nexus --replicas=0
  if ($LASTEXITCODE -eq 0) { vks_kc wait --for=delete pod/nexus-0 --timeout=5m }
  $UP = $LASTEXITCODE
  if ($UP -eq 0) { vks_kc cp nexus-db.dump postgres-0:/tmp/nexus-db.dump }
  if ($UP -eq 0 -and $LASTEXITCODE -eq 0) {
    vks_kc exec postgres-0 '--' sh -c 'psql -U \"$POSTGRES_USER\" -d postgres -v ON_ERROR_STOP=1 -c \"DROP DATABASE nexus WITH (FORCE)\" -c \"CREATE DATABASE nexus OWNER $POSTGRES_USER\" && pg_restore -U \"$POSTGRES_USER\" -d nexus --no-owner --no-acl --exit-on-error --single-transaction /tmp/nexus-db.dump'
  }
  $DB = $LASTEXITCODE
  if ($UP -eq 0) { vks_kc exec postgres-0 '--' rm -f /tmp/nexus-db.dump }
  if ($UP -ne 0) { "FAILED: Nexus did not stop (see the error above)" } elseif ($DB -ne 0) { "FAILED: the database was not restored (see the error above); Nexus stays stopped" } else {
    $P = vks_kc get statefulset postgres -o 'jsonpath={.spec.template.spec.containers[0].image}'
    @"
apiVersion: v1
kind: Pod
metadata:
  name: nexus-restore
spec:
  restartPolicy: Never
  automountServiceAccountToken: false
  securityContext:
    runAsNonRoot: true
    runAsUser: 200
    runAsGroup: 200
    fsGroup: 200
    fsGroupChangePolicy: OnRootMismatch
    seccompProfile:
      type: RuntimeDefault
  containers:
    - name: restore
      image: $P
      command: ["sleep", "86400"]
      securityContext:
        allowPrivilegeEscalation: false
        capabilities:
          drop: ["ALL"]
      volumeMounts:
        - name: data
          mountPath: /nexus-data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data-nexus-0
"@ | vks_kc apply -f -
    $E = @(Get-ChildItem -Recurse -File -Force -Path blobs, keystores | Resolve-Path -Relative | ForEach-Object { ($_ -replace '^\.\\', '') -replace '\\', '/' } | Sort-Object) -join "`n"
    if ($LASTEXITCODE -eq 0) { vks_kc wait --for=condition=Ready pod/nexus-restore --timeout=5m }
    if ($LASTEXITCODE -eq 0) { vks_kc exec nexus-restore '--' rm -rf /nexus-data/blobs /nexus-data/keystores /nexus-data/admin.password }
    if ($LASTEXITCODE -eq 0) { vks_kc cp blobs nexus-restore:/nexus-data/blobs }
    if ($LASTEXITCODE -eq 0) { vks_kc cp keystores nexus-restore:/nexus-data/keystores }
    $G = ''
    if ($LASTEXITCODE -eq 0) { $G = @(vks_kc exec nexus-restore '--' sh -c 'cd /nexus-data && find blobs keystores -type f' | Sort-Object) -join "`n" }
    if ($LASTEXITCODE -eq 0 -and $G -eq $E) {
      vks_kc delete pod nexus-restore --wait | Out-Null
      vks_kc scale statefulset nexus --replicas=1
      if ($LASTEXITCODE -eq 0) { vks_kc rollout status statefulset/nexus --timeout=15m }
      if ($LASTEXITCODE -ne 0) { "FAILED: Nexus did not start after the restore (see If not)" } else {
        $global:LASTEXITCODE = $null
        $C = vks_kc get secret nexus-ca -o 'jsonpath={.data.tls\.crt}'
        if ($LASTEXITCODE -ne 0 -or -not $C) { "FAILED: no tls.crt read from the Secret nexus-ca (see the error above, if any)" } elseif ($C -eq (Get-Content -Raw nexus-ca.json | ConvertFrom-Json).data.'tls.crt') { "CA: the backup's" } else { "CA: not the backup's" }
        "restored from $NEXUS_BACKUP ($(@($E -split "`n").Count) files)"
      }
    } else {
      vks_kc delete pod nexus-restore --ignore-not-found | Out-Null
      "FAILED: the files were not restored (see the error above); Nexus stays stopped"
    }
  }
  Pop-Location
}
```

</details>

**Expect:** `pod/nexus-0 condition met` (nothing when Nexus was stopped already), `DROP DATABASE`,
`CREATE DATABASE`, `pod/nexus-restore created`, `partitioned roll out complete`, `CA: the backup's`,
then `restored from … (… files)`.
Sign in to Nexus with the admin password it had when the backup was made; step 10's image is there.

**If not:**
- `STOPPED: Nexus runs other images than the backup`: run step 6 with the image names in
  `images.txt`, then this block again.
- `FAILED: no tls.crt read from the Secret nexus-ca`, then `restored from …`: the restore is done
  and Nexus runs; only the CA check did not run. The error above says why; when the Secret `nexus-ca`
  is missing or holds no CA, put the backup's CA back (the first block, and its **If not:**, which
  ends with step 5), then run this block again; or run step 5 and do as for `CA: not the backup's` below.
- `FAILED: Nexus did not start after the restore`: run
  `kubectl --kubeconfig <file> -n nexus logs nexus-0 -c nexus --tail=50` and fix the error shown.
- Any other `FAILED: …` above (Nexus did not stop, the database or files were not restored): Nexus
  stays stopped; fix the error shown and run the block again (it replaces everything again).
- `CA: not the backup's`: the cluster has another CA than the backup (step 5 made a new one). Those
  who push and pull no longer trust Nexus: run steps 7, 10 and 11 again, or remove the CA (the
  first block's **If not:**) and run steps 5 to 7 and this block again.

## 13. Remove Nexus (optional)

Run this when you no longer need Nexus. To delete Nexus's cluster too, run this first and
[CLUSTER.md step 8](CLUSTER.md#8-delete-the-cluster-optional) after it: a volume still in use when
the cluster goes is left behind in the vSphere Namespace and stops its removal. It deletes the
namespace `nexus` with Nexus, PostgreSQL, every image and user, and the CA, then waits until the
volumes are gone. VKS clusters that pull from Nexus can then no longer do so, and a new install
makes a different CA (What stays, below). You get a cluster without Nexus, and no volume of Nexus
left behind (what else stays: below). Set `VKS_CLUSTER` to Nexus's cluster's name.

**Linux, macOS, WSL (bash or zsh):**

```sh
VKS_CLUSTER="my-nexus-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

kubectl --kubeconfig "$VKS_KUBECONFIG" delete namespace nexus --wait --timeout=10m
V="(not checked)"
for i in $(seq 60); do
  if ! V="$(kubectl --kubeconfig "$VKS_KUBECONFIG" get pv -o jsonpath='{range .items[?(@.spec.claimRef.namespace=="nexus")]}{.metadata.name}{" "}{end}')"; then
    V="(the check failed, see the error above)"; break
  fi
  [ -z "$V" ] && break
  sleep 5
done
if [ -z "$V" ]; then echo "Nexus's volumes are gone"; else echo "STILL THERE: $V"; fi
```

**Windows (PowerShell):**

```powershell
$VKS_CLUSTER = "my-nexus-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

kubectl --kubeconfig $VKS_KUBECONFIG delete namespace nexus --wait --timeout=10m
$V = "(not checked)"
foreach ($i in 1..60) {
  $global:LASTEXITCODE = $null
  $V = kubectl --kubeconfig $VKS_KUBECONFIG get pv -o jsonpath='{range .items[?(@.spec.claimRef.namespace==''nexus'')]}{.metadata.name}{'' ''}{end}'
  if ($LASTEXITCODE -ne 0) { $V = "(the check failed, see the error above)"; break }
  if (-not $V) { break }
  Start-Sleep 5
}
if (-not $V) { "Nexus's volumes are gone" } else { "STILL THERE: $V" }
```

**Expect:** `namespace "nexus" deleted`, then `Nexus's volumes are gone`. Run again, it prints
`namespaces "nexus" not found` first.

**If not:** `STILL THERE: …`: `kubectl --kubeconfig <file> describe pv <name>` shows why. Do not
delete the cluster until it is gone. `STILL THERE: (the check failed …)`: kubectl could not read the
cluster; the error above says why (`Unauthorized`: the file has expired, [get it
again](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig)). Then run the block again.

**What stays:** VKS clusters that pull from Nexus can no longer do so; a new CA made by step 5 is a
different CA: after a new install, give each pulling cluster the new CA under a new key (step 11,
"Add a key to the Secret, or change the CA later"), or put the old CA back from a backup (step 12,
Restore Nexus). cert-manager stays, and so do the Secrets and `osConfiguration` settings of
step 11 (removing them updates the nodes again). Also left: `nexus-ca.pem`, the backups, the CA you
trusted in step 10, and the Secret `nexus-pull` in each cluster from step 11.

## Reach Nexus by a DNS name through Contour (optional)

(not tested with Nexus) With DNS names, the Contour add-on can take Nexus's HTTPS on a shared
address instead of its own load balancer: install Contour as in [HEADLAMP.md step
10](HEADLAMP.md#10-reach-headlamp-by-a-dns-name-through-contour-optional-cluster-administrator), and
give Nexus an HTTPProxy for its name with `timeoutPolicy` `response: infinity` and `idle: infinity`
(Contour's default of 15 seconds breaks large pushes and pulls). The nodes of every VKS cluster that
pulls must then resolve that name.

## References

**Official Broadcom, Sonatype, cert-manager and Kubernetes documentation for this guide**

- Broadcom: [Install an Add-on Using the VCF CLI](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/managing-vsphere-kuberenetes-service-clusters-and-workloads/managing-add-ons-in-vks-clusters/install-an-add-on-using-the-vcf-cli.html) (cert-manager), [Cluster with Additional Trusted CA Certificates](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/managing-vsphere-kuberenetes-service-clusters-and-workloads/provisioning-tkg-service-clusters/using-the-cluster-v1beta1-api/using-the-versioned-clusterclass/v1beta1-example-cluster-with-additional-trusted-ca-certificates-for-ssl-tls.html), [KB 448189](https://knowledge.broadcom.com/external/article/448189/ssltls-server-certificates-specified-in.html) (trust the CA, not the server certificate)
- Sonatype: [System requirements](https://help.sonatype.com/en/sonatype-nexus-repository-system-requirements.html), [Install with a PostgreSQL database](https://help.sonatype.com/en/install-nexus-repository-with-a-postgresql-database.html), [Docker registry](https://help.sonatype.com/en/docker-registry.html) (path-based routing), [Docker reverse proxy strategies](https://help.sonatype.com/en/docker-repository-reverse-proxy-strategies.html), [EULA REST API](https://help.sonatype.com/en/eula-rest-api.html), [Security Management API](https://help.sonatype.com/en/security-management-api.html), [Repositories API](https://help.sonatype.com/en/repositories-api.html), [Backup and restore](https://help.sonatype.com/en/backup-and-restore.html), [3.87.0 release notes](https://help.sonatype.com/en/sonatype-nexus-repository-3-87-0-release-notes.html) (Community Edition limits)
- cert-manager: [CA issuer](https://cert-manager.io/docs/configuration/ca/), [SelfSigned issuer](https://cert-manager.io/docs/configuration/selfsigned/)
- Kubernetes: [Pod Security Standards](https://kubernetes.io/docs/concepts/security/pod-security-standards/) (`restricted`), [Pull an Image from a Private Registry](https://kubernetes.io/docs/tasks/configure-pod-container/pull-image-private-registry/)

Back to [README](../README.md).
