# Promote releases with Octopus and ArgoCD

This ties Octopus Deploy, ArgoCD and Nexus together. A new image version lands in Nexus; Octopus
creates a release and deploys it to `dev`; deploying means Octopus commits the new image tag into
the folder `envs/dev` of a Git repository; ArgoCD on the Supervisor sees the commit and rolls it
out to the namespace `test-web-apps-dev` of a VKS cluster. You then promote the same release to
`test` and, after an approval, to `prod`, and roll `prod` back to the previous release when you need
to. Octopus never reaches the VKS cluster: it only writes to Git and reads ArgoCD's status through
its Argo CD gateway, a small program that runs in Octopus's cluster.

The app is a page that says which version it runs. [GLOSSARY.md](GLOSSARY.md) explains the words
this guide uses (release, lifecycle, feed, gateway, sync). The Octopus Argo CD integration is a preview
feature of Octopus Server 2026.3 ([Argo CD in Octopus](https://octopus.com/docs/argo-cd)).

## Prerequisites

Do these first:

- [NEXUS.md](NEXUS.md) steps 1 to 10: Nexus with the Docker repository `apps`, its push and pull users,
  and `nexus-ca.pem`; your machine trusts Nexus's CA;
- [OCTOPUS.md](OCTOPUS.md) steps 1 to 11: Octopus Server 2026.3 with the environments `dev`, `test`
  and `prod`, the lifecycle `dev-test-prod`, the Docker feed `nexus`, and `octopus-ca.pem`;
- [GITEA.md](GITEA.md) steps 1 to 7, step 8's 1. (the repository `hello` public) and [Over HTTPS, for
  pushes and tokens](GITEA.md#over-https-for-pushes-and-tokens), with `gitea-ca.pem`;
- [ARGOCD.md](ARGOCD.md) steps 1 to 4 and 7: an ArgoCD instance and the VKS cluster for the app
  added to it. Use an ArgoCD that serves its own certificate (no Secret `argocd-server-tls` in its
  vSphere Namespace); for one with another certificate, go back to its own first, or use another
  instance;
- [NEXUS.md step 11](NEXUS.md#11-let-vks-clusters-pull-from-nexus) for the app's cluster: its nodes
  trust Nexus's CA, and [Check that a cluster can pull](NEXUS.md#check-that-a-cluster-can-pull) made
  the pull Secret `nexus-pull` in its namespace `default`.

The blocks name three VKS clusters: Octopus's (`my-octopus-cluster`), Gitea's (`my-gitea-cluster`)
and the app's (`my-app-cluster`, the one added to ArgoCD). They may be the same cluster; set each
block's `VKS_CLUSTER` to the one it names.

The ArgoCD instance is called `argocd-1`, as [ARGOCD.md step 3](ARGOCD.md#3-create-the-argocd-instance)
makes it; for another name, change `argocd-1` in the blocks.

You need [kubectl](KUBECTL.md), [Helm](HELM.md), [the VCF CLI](VCF.md), [jq, curl, openssl and git, and
podman or docker](PREREQS.md); the **Namespaces Edit** role on ArgoCD's vSphere Namespace; Octopus's
`admin` (or a user who may manage Argo CD instances, Git credentials and projects); and Gitea's
administrator.

**The VKS clusters to make.** This guide adds little to the clusters of the guides above. In
Octopus's cluster, the Argo CD gateway asks for nothing and used 1m CPU and 16 MiB
(measured on a VKS 3.8 worker). The app's cluster runs one small web server per environment (0.05 CPU and 32
MiB reserved each): one `best-effort-medium` worker with room for that is enough; the app may share
the cluster of [ARGOCD.md](ARGOCD.md), and it takes three free load-balancer addresses, one per
environment. For step 11, Gitea's cluster runs Tekton ([TEKTON.md](TEKTON.md) gives its size) and one
build at a time, which reserves 0.5 CPU, 512 MiB and 2 GiB of disk and may use up to 2 GiB and 4 GiB;
on the lab it ran on a `best-effort-large` worker next to Octopus, Nexus and Gitea.

The connections this guide needs, for a firewall (all TCP, besides DNS; for a registry, also
[its other hosts](PREREQS.md#registry-hosts-for-a-firewall)):

| from | to | port | for |
|---|---|---|---|
| your machine (laptop or jump box) | the Supervisor's address | 443 | kubectl (steps 1, 5, 6, 7, 12 and 13) |
| your machine (laptop or jump box) | the VKS clusters' API addresses (in their kubeconfigs) | 6443 | kubectl and Helm (steps 3, 4, 5, 7, 8, 11, 12 and 13) |
| your machine (laptop or jump box) | `octopus-grpc`'s address (OCTOPUS.md step 4) | 8443 | reading the certificate of Octopus's gRPC port (step 7) |
| your machine (laptop or jump box) | the app's load-balancer addresses | 80 | step 5's check of the three pages |
| your machine (laptop or jump box) | Nexus's address | 443 | pushing images (steps 2 and 9) |
| your machine (laptop or jump box) | `docker.io` | 443 | the app's base image (steps 2 and 9) |
| Gitea's cluster's nodes | `docker.io`, `ghcr.io` | 443 | the build's images (step 11) |
| the build (Gitea's cluster) | Nexus's address | 443 | pushing the image it built (step 11) |
| your machine (laptop or jump box) | `registry-1.docker.io` | 443 | the gateway's Helm chart (step 7) |
| your machine and your browser | Octopus's web address, ArgoCD's address, Gitea's HTTPS address | 443 | the web pages and REST APIs |
| the nodes of Octopus's cluster | `docker.io` | 443 | the gateway's image (step 7) |
| the gateway (Octopus's cluster) | Octopus's web and gRPC Services, in the cluster | 443 and 8443 | registering, then the link to Octopus |
| the gateway (Octopus's cluster) | ArgoCD's address | 443 | reading and syncing the Applications |
| Octopus Server | Gitea's HTTPS address | 443 | committing the new image tags |
| Octopus Server | Nexus's address | 443 | listing image versions |
| ArgoCD (the Supervisor) | Gitea's HTTPS address | 443 | reading the `deploy` repository |
| ArgoCD (the Supervisor) | the app cluster's API address | 6443 | deploying the app |
| the app cluster's nodes | Nexus's address | 443 | pulling the app's image |

## 1. Check what is in place

Run this first, to see that the guides this one builds on are done before you change anything. It
only reads: it asks Octopus for its version, Nexus and Gitea whether they answer over HTTPS with the
CAs you saved, and the Supervisor for ArgoCD's instance and the app cluster's ArgoCD destination. You
get one line per part. Set `OCTOPUS_ADDRESS`, `NEXUS_REGISTRY` and `GITEA_ADDRESS` to their addresses,
`ARGOCD_NAMESPACE` to ArgoCD's vSphere Namespace, and `VSPHERE_NAMESPACE` and `VKS_CLUSTER` to the app's
cluster.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
OCTOPUS_ADDRESS="192.168.10.70"
NEXUS_REGISTRY="192.168.10.50"
GITEA_ADDRESS="192.168.10.60"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-app-cluster"
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"

vks_fetch() { command curl -q -sS --connect-timeout 20 --max-time 30 --capath /dev/null "$@"; }
V="$(vks_fetch --cacert "$HOME/octopus-ca.pem" "https://$OCTOPUS_ADDRESS/api" | sed -n 's/.*"Version": *"\([^"]*\)".*/\1/p')"
if [ -n "$V" ]; then echo "Octopus: $V"; else echo "FAILED: Octopus did not return its version"; fi
echo "Nexus: $(vks_fetch --cacert "$HOME/nexus-ca.pem" -o /dev/null -w '%{http_code}' "https://$NEXUS_REGISTRY/service/rest/v1/status")"
echo "Gitea: $(vks_fetch --cacert "$HOME/gitea-ca.pem" -o /dev/null -w '%{http_code}' "https://$GITEA_ADDRESS/api/v1/version")"
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd argocd-1 -o jsonpath='ArgoCD: {.status.phase} https://{.status.externalIP}{"\n"}'
kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get managedentities.argocd-service.vsphere.vmware.com "vks-${VSPHERE_NAMESPACE}-${VKS_CLUSTER}" -o jsonpath='ArgoCD destination: {.status.phase}{"\n"}'
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$OCTOPUS_ADDRESS = "192.168.10.70"
$NEXUS_REGISTRY = "192.168.10.50"
$GITEA_ADDRESS = "192.168.10.60"
$ARGOCD_NAMESPACE = "my-namespace"
$VSPHERE_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-app-cluster"
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"

function vks_fetch($CA, $ADDR, $NAME, $URLPATH) {
  $RV = @(); if ($ADDR -match '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$') { $RV = '--resolve', "${NAME}:443:$ADDR"; $ADDR = $NAME }
  curl.exe -q -sS --connect-timeout 20 --max-time 30 --ssl-no-revoke --cacert $CA @RV -D - --suppress-connect-headers "https://$ADDR$URLPATH" | Out-String
}
function vks_status($T) { if ($T -match '(?s).*HTTP/\S+ (\d{3})') { $Matches[1] } else { '000' } }
$O = vks_fetch "$HOME\octopus-ca.pem" $OCTOPUS_ADDRESS 'octopus-web.octopus.svc' '/api'
$V = if ($O -match '"Version": *"([^"]*)"') { $Matches[1] } else { '' }
if ($V) { "Octopus: $V" } else { "FAILED: Octopus did not return its version" }
"Nexus: $(vks_status (vks_fetch "$HOME\nexus-ca.pem" $NEXUS_REGISTRY 'nexus.nexus.svc' '/service/rest/v1/status'))"
"Gitea: $(vks_status (vks_fetch "$HOME\gitea-ca.pem" $GITEA_ADDRESS 'gitea-https.gitea.svc' '/api/v1/version'))"
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd argocd-1 -o 'jsonpath=ArgoCD: {.status.phase} https://{.status.externalIP}{''\n''}'
kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get managedentities.argocd-service.vsphere.vmware.com "vks-${VSPHERE_NAMESPACE}-${VKS_CLUSTER}" -o 'jsonpath=ArgoCD destination: {.status.phase}{''\n''}'
```

</details>

**Expect:** `Octopus: 2026.3.…`, `Nexus: 200`, `Gitea: 200`, `ArgoCD: Ready https://<address>` and
`ArgoCD destination: Ready`.

**If not:**
- `FAILED: Octopus did not return its version`, or `Nexus:`/`Gitea:` with `000`: this machine cannot
  reach the address, or the CA file is missing or from an earlier install (`curl` prints why above the
  line); do that guide first. With no error above it, Octopus is still starting: run this again in a
  minute.
- `managedentities… not found`: do [ARGOCD.md step 7](ARGOCD.md#7-add-the-vks-cluster-to-argocd) for
  the app's cluster.
- `Octopus:` older than `2026.3`: the steps in this guide need Octopus 2026.3 or newer.

## 2. Push the first version to Nexus

Run this to give Octopus a first version to release; later, in step 9, you run it again with
`VERSION="1.0.1"` and `VERSION="1.0.2"`. It builds the app's image on your machine (an nginx page that shows its version),
names it `<NEXUS_REGISTRY>/<NEXUS_REPO>/test-web-apps:<VERSION>`, logs in to Nexus as the push user,
pushes it and logs out. You get version `1.0.0` of `test-web-apps` in Nexus; Octopus reads its
versions from there. A version cannot be pushed twice. Your machine must trust Nexus's CA
([NEXUS.md step 10](NEXUS.md#10-trust-nexus-and-push-an-image)).

The block logs in as the push user, so type that user's password
([NEXUS.md step 9](NEXUS.md#9-create-the-docker-repository-a-push-user-and-a-pull-user)) first, in
the same terminal:

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'Push user password: '; IFS= read -rs NEXUS_PUSH_PASSWORD; echo
```

**Windows (PowerShell):**

```powershell
$NEXUS_PUSH_PASSWORD = Read-Host 'Push user password' -AsSecureString
```

Then run this. Set `CONTAINER_ENGINE` to `podman` or `docker`, `NEXUS_REGISTRY`, `NEXUS_REPO` and
`NEXUS_PUSH_USER` as in NEXUS.md.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
CONTAINER_ENGINE="podman"
NEXUS_REGISTRY="192.168.10.50"
NEXUS_REPO="apps"
NEXUS_PUSH_USER="apps-push"
VERSION="1.0.0"

IMG="${NEXUS_REGISTRY}/${NEXUS_REPO}/test-web-apps:${VERSION}"
D="$(mktemp -d)"
cat > "$D/Dockerfile" <<'EOF'
FROM docker.io/nginxinc/nginx-unprivileged:1.30.6-alpine@sha256:f5116ed4606f3eb015dd4a8e28cb9b351476dc0ad4bc6e9f93b19cec130cdf03
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 8080
EOF
printf '<!doctype html>\n<html lang="en"><head><meta charset="utf-8"><title>test-web-apps</title></head>\n<body><h1>test-web-apps %s</h1></body></html>\n' "$VERSION" > "$D/index.html"
chmod 644 "$D/index.html"
if [ -z "${NEXUS_PUSH_PASSWORD:-}" ]; then
  echo "STOPPED: type the push user's password first (the line above)"
elif "$CONTAINER_ENGINE" build --platform linux/amd64 -t "$IMG" "$D" \
     && printf '%s\n' "$NEXUS_PUSH_PASSWORD" | "$CONTAINER_ENGINE" login -u "$NEXUS_PUSH_USER" --password-stdin "$NEXUS_REGISTRY"; then
  "$CONTAINER_ENGINE" push "$IMG" && echo "pushed: $IMG"
  "$CONTAINER_ENGINE" logout "$NEXUS_REGISTRY"
fi
unset NEXUS_PUSH_PASSWORD; rm -rf "$D"
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$CONTAINER_ENGINE = "podman"
$NEXUS_REGISTRY = "192.168.10.50"
$NEXUS_REPO = "apps"
$NEXUS_PUSH_USER = "apps-push"
$VERSION = "1.0.0"

$IMG = "$NEXUS_REGISTRY/$NEXUS_REPO/test-web-apps:$VERSION"
$D = Join-Path ([IO.Path]::GetTempPath()) ([IO.Path]::GetRandomFileName())
New-Item -ItemType Directory $D | Out-Null
[IO.File]::WriteAllText("$D\Dockerfile", "FROM docker.io/nginxinc/nginx-unprivileged:1.30.6-alpine@sha256:f5116ed4606f3eb015dd4a8e28cb9b351476dc0ad4bc6e9f93b19cec130cdf03`nCOPY index.html /usr/share/nginx/html/index.html`nEXPOSE 8080`n")
[IO.File]::WriteAllText("$D\index.html", "<!doctype html>`n<html lang=`"en`"><head><meta charset=`"utf-8`"><title>test-web-apps</title></head>`n<body><h1>test-web-apps $VERSION</h1></body></html>`n")
$global:LASTEXITCODE = $null
if (-not $NEXUS_PUSH_PASSWORD -or $NEXUS_PUSH_PASSWORD.Length -eq 0) { "STOPPED: type the push user's password first (the line above)" } else {
  & $CONTAINER_ENGINE build --platform linux/amd64 -t $IMG $D
  if ($LASTEXITCODE -eq 0) { [Net.NetworkCredential]::new('', $NEXUS_PUSH_PASSWORD).Password | & $CONTAINER_ENGINE login -u $NEXUS_PUSH_USER --password-stdin $NEXUS_REGISTRY }
  if ($LASTEXITCODE -eq 0) {
    & $CONTAINER_ENGINE push $IMG
    if ($LASTEXITCODE -eq 0) { "pushed: $IMG" }
    & $CONTAINER_ENGINE logout $NEXUS_REGISTRY
  }
}
Remove-Variable -ErrorAction SilentlyContinue NEXUS_PUSH_PASSWORD
Remove-Item -Recurse -Force $D
```

</details>

**Expect:** the build, `Login Succeeded`, the push, `pushed: <NEXUS_REGISTRY>/apps/test-web-apps:1.0.0`,
then `Removed login credentials for …` (docker: `Removing login credentials for …`).

**If not:** as in [NEXUS.md step 10](NEXUS.md#10-trust-nexus-and-push-an-image); `redeploy is not
allowed` means this version was pushed before: push with a new `VERSION`.

## 3. Create the deploy repository and Gitea's users

Run this once, after step 2: ArgoCD deploys what this repository says, and Octopus changes it. Type
`gitea-admin`'s password first, in the terminal where you run this guide's blocks; it stays in this
terminal only:

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'gitea-admin password: '; IFS= read -rs GITEA_PASSWORD; echo
```

**Windows (PowerShell):**

```powershell
$GITEA_PASSWORD = Read-Host 'gitea-admin password' -AsSecureString
```

Then run this, in the same terminal. Through Gitea's HTTPS address it creates the private repository
`deploy`, with the folders `envs/dev`, `envs/test` and `envs/prod`; each holds the app's Deployment
(the image `<NEXUS_REGISTRY>/<NEXUS_REPO>/test-web-apps:1.0.0`, pulled with the Secret `nexus-pull`)
and a Service with a load-balancer address. It then creates two Gitea users whose passwords no one
knows and who may create no repositories: `octopus`, who may write to `deploy`, and `argocd`, who may
only read it, and saves a token for each, readable only by you, in `~/.config/vks-guides/cd-octopus`
(`gitea-octopus.token` for step 8, `gitea-argocd.token` for step 5). A second run keeps the
repository, the users and the tokens. Set `VKS_CLUSTER` to Gitea's cluster, `GITEA_ADDRESS` to its
HTTPS address, and `NEXUS_REGISTRY` and `NEXUS_REPO` as in NEXUS.md.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-gitea-cluster"
GITEA_ADDRESS="192.168.10.60"
NEXUS_REGISTRY="192.168.10.50"
NEXUS_REPO="apps"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
CD_DIR="$HOME/.config/vks-guides/cd-octopus"

vks_gx() { kubectl --kubeconfig "$VKS_KUBECONFIG" -n gitea exec deployment/gitea -- gitea admin user "$@"; }
mkdir -p "$CD_DIR" && chmod 700 "$CD_DIR"
if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif [ -z "${GITEA_PASSWORD:-}" ]; then
  echo "STOPPED: type gitea-admin's password first (the line above)"
elif [ ! -s "$HOME/gitea-ca.pem" ]; then
  echo "MISSING: $HOME/gitea-ca.pem (GITEA.md, Over HTTPS, 4.)"
else
  GA="$(printf '%s' "$GITEA_PASSWORD" | sed 's/\\/\\\\/g; s/"/\\"/g')"
  vks_api() { printf 'user = "gitea-admin:%s"\n' "$GA" | SSLKEYLOGFILE= command curl -q -sS --connect-timeout 20 --max-time 30 --cacert "$HOME/gitea-ca.pem" -K - -H 'Content-Type: application/json' "$@"; }
  if [ "$(vks_api -o /dev/null -w '%{http_code}' "https://$GITEA_ADDRESS/api/v1/user")" != 200 ]; then
    echo "FAILED: Gitea did not accept gitea-admin and this password at https://$GITEA_ADDRESS"
  else
    echo "repository deploy: $(vks_api -o /dev/null -w '%{http_code}' -d '{"name":"deploy","private":true,"default_branch":"main"}' "https://$GITEA_ADDRESS/api/v1/user/repos")"
    for E in dev test prod; do
      for F in deployment service; do
        if [ "$F" = deployment ]; then
          Y="$(printf 'apiVersion: apps/v1\nkind: Deployment\nmetadata:\n  name: test-web-apps\nspec:\n  replicas: 1\n  strategy:\n    rollingUpdate:\n      maxUnavailable: 0\n      maxSurge: 1\n  selector:\n    matchLabels:\n      app.kubernetes.io/name: test-web-apps\n  template:\n    metadata:\n      labels:\n        app.kubernetes.io/name: test-web-apps\n    spec:\n      automountServiceAccountToken: false\n      imagePullSecrets:\n        - name: nexus-pull\n      securityContext:\n        runAsNonRoot: true\n        runAsUser: 101\n        runAsGroup: 101\n        seccompProfile:\n          type: RuntimeDefault\n      containers:\n        - name: web\n          image: %s/%s/test-web-apps:1.0.0\n          ports:\n            - name: http\n              containerPort: 8080\n          readinessProbe:\n            httpGet:\n              path: /\n              port: http\n            periodSeconds: 5\n          securityContext:\n            allowPrivilegeEscalation: false\n            readOnlyRootFilesystem: true\n            capabilities:\n              drop: ["ALL"]\n          resources:\n            requests:\n              cpu: 50m\n              memory: 32Mi\n            limits:\n              memory: 128Mi\n          volumeMounts:\n            - name: tmp\n              mountPath: /tmp\n      volumes:\n        - name: tmp\n          emptyDir: {}\n' "$NEXUS_REGISTRY" "$NEXUS_REPO")"
        else
          Y="$(printf 'apiVersion: v1\nkind: Service\nmetadata:\n  name: test-web-apps\nspec:\n  type: LoadBalancer\n  selector:\n    app.kubernetes.io/name: test-web-apps\n  ports:\n    - name: http\n      port: 80\n      targetPort: http\n')"
        fi
        B="$(jq -n --arg c "$(printf '%s\n' "$Y" | base64 | tr -d '\n')" --arg f "envs/$E/$F.yaml" '{content: $c, message: "add \($f)", branch: "main"}')"
        vks_api -o /dev/null -w "  envs/$E/$F.yaml: %{http_code}\n" --data-binary "$B" "https://$GITEA_ADDRESS/api/v1/repos/gitea-admin/deploy/contents/envs/$E/$F.yaml"
      done
    done
    for U in octopus argocd; do
      if vks_gx list | awk -v u="$U" '$2 == u { f = 1 } END { exit !f }'; then
        echo "user $U: exists, kept"
      else
        vks_gx create --username "$U" --email "$U@localhost" --random-password --must-change-password=false >/dev/null && echo "user $U: created"
        vks_api -o /dev/null -w "user $U may create no repositories: %{http_code}\n" -X PATCH \
          --data-binary "$(jq -n --arg u "$U" '{source_id: 0, login_name: $u, max_repo_creation: 0}')" "https://$GITEA_ADDRESS/api/v1/admin/users/$U"
      fi
    done
    echo "octopus writes deploy: $(vks_api -o /dev/null -w '%{http_code}' -X PUT -d '{"permission":"write"}' "https://$GITEA_ADDRESS/api/v1/repos/gitea-admin/deploy/collaborators/octopus")"
    echo "argocd reads deploy: $(vks_api -o /dev/null -w '%{http_code}' -X PUT -d '{"permission":"read"}' "https://$GITEA_ADDRESS/api/v1/repos/gitea-admin/deploy/collaborators/argocd")"
    for U in octopus argocd; do
      if [ -s "$CD_DIR/gitea-$U.token" ]; then
        echo "token for $U: kept"
      else
        [ "$U" = octopus ] && S=write:repository || S=read:repository
        ( umask 077; vks_gx generate-access-token --username "$U" --token-name "cd-octopus-$(date +%Y%m%d%H%M%S)" --scopes "$S" --raw \
            | tr -d '\r\n' > "$CD_DIR/gitea-$U.token.new" )
        if grep -Eq '^[0-9a-f]{40}$' "$CD_DIR/gitea-$U.token.new"; then
          mv "$CD_DIR/gitea-$U.token.new" "$CD_DIR/gitea-$U.token" && echo "token for $U: saved"
        else
          rm -f "$CD_DIR/gitea-$U.token.new"; echo "FAILED: Gitea made no token for $U"
        fi
      fi
    done
  fi
  GA=""
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-gitea-cluster"
$GITEA_ADDRESS = "192.168.10.60"
$NEXUS_REGISTRY = "192.168.10.50"
$NEXUS_REPO = "apps"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$CD_DIR = "$HOME\.config\vks-guides\cd-octopus"

$DEP = @'
apiVersion: apps/v1
kind: Deployment
metadata:
  name: test-web-apps
spec:
  replicas: 1
  strategy:
    rollingUpdate:
      maxUnavailable: 0
      maxSurge: 1
  selector:
    matchLabels:
      app.kubernetes.io/name: test-web-apps
  template:
    metadata:
      labels:
        app.kubernetes.io/name: test-web-apps
    spec:
      automountServiceAccountToken: false
      imagePullSecrets:
        - name: nexus-pull
      securityContext:
        runAsNonRoot: true
        runAsUser: 101
        runAsGroup: 101
        seccompProfile:
          type: RuntimeDefault
      containers:
        - name: web
          image: @IMAGE@
          ports:
            - name: http
              containerPort: 8080
          readinessProbe:
            httpGet:
              path: /
              port: http
            periodSeconds: 5
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities:
              drop: ["ALL"]
          resources:
            requests:
              cpu: 50m
              memory: 32Mi
            limits:
              memory: 128Mi
          volumeMounts:
            - name: tmp
              mountPath: /tmp
      volumes:
        - name: tmp
          emptyDir: {}
'@
$SVC = @'
apiVersion: v1
kind: Service
metadata:
  name: test-web-apps
spec:
  type: LoadBalancer
  selector:
    app.kubernetes.io/name: test-web-apps
  ports:
    - name: http
      port: 80
      targetPort: http
'@
$YAML = @{
  deployment = ($DEP -replace "`r`n", "`n").Replace('@IMAGE@', "$NEXUS_REGISTRY/$NEXUS_REPO/test-web-apps:1.0.0") + "`n"
  service = ($SVC -replace "`r`n", "`n") + "`n"
}
$GH = $GITEA_ADDRESS; $RV = @()
if ($GITEA_ADDRESS -match '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$') { $GH = 'gitea-https.gitea.svc'; $RV = '--resolve', "${GH}:443:$GITEA_ADDRESS" }
function vks_api { curl.exe -q -sS --connect-timeout 20 --max-time 30 --ssl-no-revoke --cacert "$HOME\gitea-ca.pem" -K "$CD_DIR\gitea-admin.cfg" @RV -H 'Content-Type: application/json' -o NUL -D - --suppress-connect-headers @args | Out-String }
function vks_hc($T) { if ($T -match '(?s).*HTTP/\S+ (\d{3})') { $Matches[1] } else { '000' } }
function vks_body($O) { [IO.File]::WriteAllText("$CD_DIR\body.json", ($O | ConvertTo-Json -Compress)) }
New-Item -ItemType Directory -Force -Path $CD_DIR | Out-Null
$global:LASTEXITCODE = $null
$ME = [Security.Principal.WindowsIdentity]::GetCurrent().User.Value
icacls $CD_DIR /inheritance:r /grant:r "*${ME}:(OI)(CI)F" | Out-Null
if ($LASTEXITCODE -ne 0) {
  "FAILED: $CD_DIR could not be made private (see the error above); nothing changed in Gitea"
} elseif (-not $GITEA_PASSWORD -or $GITEA_PASSWORD.Length -eq 0) {
  "STOPPED: type gitea-admin's password first (the line above)"
} elseif (-not (Test-Path "$HOME\gitea-ca.pem") -or (Get-Item "$HOME\gitea-ca.pem").Length -eq 0) {
  "MISSING: $HOME\gitea-ca.pem (GITEA.md, Over HTTPS, 4.)"
} else {
  try {
    $P = [Net.NetworkCredential]::new('', $GITEA_PASSWORD).Password.Replace('\', '\\').Replace('"', '\"')
    [IO.File]::WriteAllText("$CD_DIR\gitea-admin.cfg", "user = `"gitea-admin:$P`"`n")
    Remove-Variable P
    if ((vks_hc (vks_api "https://$GH/api/v1/user")) -ne '200') {
      "FAILED: Gitea did not accept gitea-admin and this password at https://$GITEA_ADDRESS"
    } else {
      vks_body @{ name = 'deploy'; private = $true; default_branch = 'main' }
      "repository deploy: $(vks_hc (vks_api -d "@$CD_DIR\body.json" "https://$GH/api/v1/user/repos"))"
      foreach ($E in 'dev', 'test', 'prod') {
        foreach ($F in 'deployment', 'service') {
          vks_body @{ content = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($YAML[$F])); message = "add envs/$E/$F.yaml"; branch = 'main' }
          "  envs/$E/${F}.yaml: $(vks_hc (vks_api -d "@$CD_DIR\body.json" "https://$GH/api/v1/repos/gitea-admin/deploy/contents/envs/$E/$F.yaml"))"
        }
      }
      foreach ($U in 'octopus', 'argocd') {
        if (@(kubectl --kubeconfig $VKS_KUBECONFIG -n gitea exec deployment/gitea -- gitea admin user list | Where-Object { (-split $_)[1] -ceq $U }).Count) {
          "user ${U}: exists, kept"
        } else {
          $global:LASTEXITCODE = $null
          kubectl --kubeconfig $VKS_KUBECONFIG -n gitea exec deployment/gitea -- gitea admin user create `
            --username $U --email "$U@localhost" --random-password --must-change-password=false | Out-Null
          if ($LASTEXITCODE -eq 0) { "user ${U}: created" }
          vks_body @{ source_id = 0; login_name = $U; max_repo_creation = 0 }
          "user $U may create no repositories: $(vks_hc (vks_api -X PATCH -d "@$CD_DIR\body.json" "https://$GH/api/v1/admin/users/$U"))"
        }
      }
      vks_body @{ permission = 'write' }
      "octopus writes deploy: $(vks_hc (vks_api -X PUT -d "@$CD_DIR\body.json" "https://$GH/api/v1/repos/gitea-admin/deploy/collaborators/octopus"))"
      vks_body @{ permission = 'read' }
      "argocd reads deploy: $(vks_hc (vks_api -X PUT -d "@$CD_DIR\body.json" "https://$GH/api/v1/repos/gitea-admin/deploy/collaborators/argocd"))"
      foreach ($U in 'octopus', 'argocd') {
        $TF = "$CD_DIR\gitea-$U.token"
        if ((Test-Path $TF) -and (Get-Item $TF).Length -gt 0) {
          "token for ${U}: kept"
        } else {
          $S = if ($U -eq 'octopus') { 'write:repository' } else { 'read:repository' }
          $T = (kubectl --kubeconfig $VKS_KUBECONFIG -n gitea exec deployment/gitea -- gitea admin user generate-access-token `
            --username $U --token-name "cd-octopus-$(Get-Date -Format yyyyMMddHHmmss)" --scopes $S --raw | Out-String).Trim()
          if ($T -cmatch '^[0-9a-f]{40}$') {
            [IO.File]::WriteAllText($TF, $T)
            "token for ${U}: saved"
          } else {
            "FAILED: Gitea made no token for $U"
          }
          Remove-Variable T
        }
      }
    }
  } finally {
    Remove-Item -Force -ErrorAction SilentlyContinue "$CD_DIR\gitea-admin.cfg", "$CD_DIR\body.json"
  }
}
```

</details>

**Expect:** `repository deploy: 201`, six `envs/…: 201` lines, `user octopus: created`, `user argocd:
created`, two `… may create no repositories: 200`, `octopus writes deploy: 204`, `argocd reads deploy:
204`, `token for octopus: saved` and `token for argocd: saved`. Run again: `repository deploy: 409`,
six `422` lines (the files are kept as they are), `exists, kept`, the two `204` lines and `token …:
kept` (`token …: saved` on another machine, which has no token files yet; Gitea keeps the old ones).

**If not:**
- `FAILED: Gitea did not accept …`: the password or `GITEA_ADDRESS` is wrong, or this machine does not
  trust Gitea's CA (`command curl -q -v --cacert ~/gitea-ca.pem --capath /dev/null https://<GITEA_ADDRESS>` says why; Windows: `curl.exe -q -v --ssl-no-revoke --cacert …`).
- `FAILED: … could not be made private` (Windows): the error from icacls above it says why.
- `deployments.apps "gitea" not found`: `VKS_CLUSTER` is not Gitea's cluster (both ways of GITEA.md
  step 4 run Gitea as the deployment `gitea` in the namespace `gitea`).
- `FAILED: Gitea made no token for …`: the line above it says why; run the block again.
- a `curl:` line that names a proxy, CONNECT or SOCKS, or `curl: (6)`, `curl: (7)` or `curl: (28)`, and a
  proxy is in the way: this block reads no `.curlrc` (Windows: `_curlrc`), so its `proxy` and `noproxy` lines
  are ignored. A proxy set only there: in a new terminal, run
  `export HTTPS_PROXY=http://<proxy>:<port> https_proxy=http://<proxy>:<port>` and
  `export NO_PROXY=<vks-api-host> no_proxy=<vks-api-host>` (Windows:
  `$env:HTTPS_PROXY='http://<proxy>:<port>'; $env:NO_PROXY='<vks-api-host>'`), where `<vks-api-host>` is the
  host in the `server:` line of your VKS cluster's kubeconfig file, run both blocks there (the password line
  first), then close that terminal. A proxy set in this terminal that your `.curlrc` alone exempted Gitea
  from: run
  `export NO_PROXY="<gitea-host>,${NO_PROXY:-$no_proxy}" no_proxy="<gitea-host>,${no_proxy:-$NO_PROXY}"`
  (Windows: `$env:NO_PROXY="<gitea-host>,$env:NO_PROXY"`), where `<gitea-host>` is the address you set in
  `GITEA_ADDRESS` at the top of the second block, and run this block again. A proxy that needs a login or its
  own CA: run it from a machine that reaches Gitea directly. On Windows with an IP address in `GITEA_ADDRESS`,
  the block reaches Gitea as `gitea-https.gitea.svc`, a name only this machine resolves: through an HTTP
  proxy, run it from a machine that reaches Gitea directly; through a SOCKS5 proxy, use
  `socks5://<proxy>:<port>` (not `socks5h://`) in place of `http://<proxy>:<port>`; and use
  `gitea-https.gitea.svc` in place of `<gitea-host>`.

## 4. Prepare the app cluster

Run this once, before step 5: ArgoCD deploys into namespaces that exist, and the app's pods pull from
Nexus with a login. It creates the namespaces `test-web-apps-dev`, `test-web-apps-test` and
`test-web-apps-prod` (inside the VKS cluster, not vSphere Namespaces), which allow only pods that follow
the `restricted` Pod Security Standard, and copies into each the pull Secret `nexus-pull` that
[NEXUS.md step 11](NEXUS.md#check-that-a-cluster-can-pull) made in the namespace `default`. Run again,
it updates the copies. Set `VKS_CLUSTER` to the app's cluster.

**Linux, macOS, WSL (bash or zsh):**

```sh
VKS_CLUSTER="my-app-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

kc() { kubectl --kubeconfig "$VKS_KUBECONFIG" "$@"; }
if ! command -v jq >/dev/null 2>&1; then echo "MISSING: jq (PREREQS.md)"
elif ! S="$(kc -n default get secret nexus-pull -o json)"; then echo "FAILED: no Secret nexus-pull in default (NEXUS.md step 11)"
else
  for E in dev test prod; do
    kc create namespace "test-web-apps-$E" --dry-run=client -o yaml | kc apply -f - >/dev/null \
      && kc label namespace "test-web-apps-$E" --overwrite pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/warn=restricted \
      && printf '%s' "$S" | jq --arg n "test-web-apps-$E" '{apiVersion, kind, type, data, metadata: {name: .metadata.name, namespace: $n}}' | kc apply -f -
  done
fi
```

**Windows (PowerShell):**

```powershell
$VKS_CLUSTER = "my-app-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

$global:LASTEXITCODE = $null
$S = kubectl --kubeconfig $VKS_KUBECONFIG -n default get secret nexus-pull -o json | Out-String
if ($LASTEXITCODE -ne 0) { "FAILED: no Secret nexus-pull in default (NEXUS.md step 11)" } else {
  $J = $S | ConvertFrom-Json
  foreach ($E in 'dev', 'test', 'prod') {
    kubectl --kubeconfig $VKS_KUBECONFIG create namespace "test-web-apps-$E" --dry-run=client -o yaml | kubectl --kubeconfig $VKS_KUBECONFIG apply -f - | Out-Null
    kubectl --kubeconfig $VKS_KUBECONFIG label namespace "test-web-apps-$E" --overwrite pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/warn=restricted
    @{ apiVersion = 'v1'; kind = 'Secret'; type = $J.type; data = $J.data; metadata = @{ name = 'nexus-pull'; namespace = "test-web-apps-$E" } } |
      ConvertTo-Json -Depth 5 | kubectl --kubeconfig $VKS_KUBECONFIG apply -f -
  }
}
```

**Expect:** for each environment `namespace/test-web-apps-<env> labeled` (`not labeled` when run again)
and `secret/nexus-pull created` (`configured` or `unchanged` when run again).

**If not:** `FAILED: no Secret nexus-pull in default`: run [NEXUS.md step
11](NEXUS.md#check-that-a-cluster-can-pull) for this cluster first.

## 5. Create the ArgoCD project and the three Applications

Run this once, after steps 3 and 4, on the Supervisor: ArgoCD then deploys each environment's folder
of `deploy` to its namespace, and Octopus finds the Applications by their annotations. It:

- adds Gitea's CA to ArgoCD's list of trusted Git servers (the ConfigMap `argocd-tls-certs-cm`, under
  Gitea's address), so ArgoCD checks Gitea's certificate;
- stores the Gitea user `argocd` and its token (step 3) as ArgoCD's login for `deploy`;
- creates the project `test-web-apps`, which may take only `deploy` and deploy only a Deployment and a
  Service into the three namespaces, with the role `octopus` that may only read and sync its apps and
  read their logs (step 6 makes its token);
- creates the Applications `test-web-apps-dev`, `-test` and `-prod`, each with the annotations
  `argo.octopus.com/project: test-web-apps` and `argo.octopus.com/environment: <env>`, synced
  automatically.

You get the three environments running version 1.0.0. Run again, it changes nothing. Set
`ARGOCD_NAMESPACE` to ArgoCD's vSphere Namespace, `VSPHERE_NAMESPACE` and `VKS_CLUSTER` to the app's
cluster (as in [ARGOCD.md step 7](ARGOCD.md#7-add-the-vks-cluster-to-argocd)), and `GITEA_ADDRESS` as
in step 3.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-app-cluster"
GITEA_ADDRESS="192.168.10.60"
CD_DIR="$HOME/.config/vks-guides/cd-octopus"

K() { kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" "$@"; }
REPO="https://$GITEA_ADDRESS/gitea-admin/deploy.git"
DEST="${VKS_CLUSTER}-${VSPHERE_NAMESPACE}"
if ! command -v jq >/dev/null 2>&1; then echo "MISSING: jq (PREREQS.md)"
elif [ ! -s "$HOME/gitea-ca.pem" ] || [ ! -s "$CD_DIR/gitea-argocd.token" ]; then
  echo "MISSING: $HOME/gitea-ca.pem or $CD_DIR/gitea-argocd.token (GITEA.md Over HTTPS 4., step 3)"
else
  jq -n --arg k "$GITEA_ADDRESS" --rawfile c "$HOME/gitea-ca.pem" '{data: {($k): $c}}' \
    | K patch configmap argocd-tls-certs-cm --type merge --patch-file /dev/stdin
  jq -n --arg u "$REPO" --rawfile t "$CD_DIR/gitea-argocd.token" '{apiVersion: "v1", kind: "Secret",
      metadata: {name: "repo-gitea-deploy", labels: {"argocd.argoproj.io/secret-type": "repository"}},
      stringData: {type: "git", url: $u, username: "argocd", password: $t, project: "test-web-apps"}}' | K apply -f -
  K apply -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: test-web-apps
spec:
  description: test-web-apps, promoted by Octopus
  sourceRepos:
    - ${REPO}
  destinations:
    - name: ${DEST}
      namespace: test-web-apps-dev
    - name: ${DEST}
      namespace: test-web-apps-test
    - name: ${DEST}
      namespace: test-web-apps-prod
  clusterResourceWhitelist: []
  namespaceResourceWhitelist:
    - group: apps
      kind: Deployment
    - group: ""
      kind: Service
  roles:
    - name: octopus
      description: the Octopus Argo CD gateway
      policies:
        - p, proj:test-web-apps:octopus, applications, get, test-web-apps/*, allow
        - p, proj:test-web-apps:octopus, applications, sync, test-web-apps/*, allow
        - p, proj:test-web-apps:octopus, logs, get, test-web-apps/*, allow
EOF
  for E in dev test prod; do
    K apply -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: test-web-apps-${E}
  annotations:
    argo.octopus.com/project: test-web-apps
    argo.octopus.com/environment: ${E}
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: test-web-apps
  source:
    repoURL: ${REPO}
    targetRevision: main
    path: envs/${E}
  destination:
    name: ${DEST}
    namespace: test-web-apps-${E}
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
  done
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
$VKS_CLUSTER = "my-app-cluster"
$GITEA_ADDRESS = "192.168.10.60"
$CD_DIR = "$HOME\.config\vks-guides\cd-octopus"

$KS = '--kubeconfig', $SUPERVISOR_KUBECONFIG, '-n', $ARGOCD_NAMESPACE
$REPO = "https://$GITEA_ADDRESS/gitea-admin/deploy.git"
$DEST = "${VKS_CLUSTER}-${VSPHERE_NAMESPACE}"
$CA = "$HOME\gitea-ca.pem"; $TF = "$CD_DIR\gitea-argocd.token"
if (-not (Test-Path $CA) -or (Get-Item $CA).Length -eq 0 -or -not (Test-Path $TF) -or (Get-Item $TF).Length -eq 0) {
  "MISSING: $CA or $TF (GITEA.md Over HTTPS 4., step 3)"
} else {
  [IO.File]::WriteAllText("$CD_DIR\tls-patch.json", (@{ data = @{ $GITEA_ADDRESS = [IO.File]::ReadAllText($CA) } } | ConvertTo-Json -Compress))
  kubectl @KS patch configmap argocd-tls-certs-cm --type merge --patch-file "$CD_DIR\tls-patch.json"
  Remove-Item -Force "$CD_DIR\tls-patch.json"
  @{ apiVersion = 'v1'; kind = 'Secret'
     metadata = @{ name = 'repo-gitea-deploy'; labels = @{ 'argocd.argoproj.io/secret-type' = 'repository' } }
     stringData = @{ type = 'git'; url = $REPO; username = 'argocd'; password = [IO.File]::ReadAllText($TF); project = 'test-web-apps' } } |
    ConvertTo-Json -Depth 5 | kubectl @KS apply -f -
@"
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: test-web-apps
spec:
  description: test-web-apps, promoted by Octopus
  sourceRepos:
    - ${REPO}
  destinations:
    - name: ${DEST}
      namespace: test-web-apps-dev
    - name: ${DEST}
      namespace: test-web-apps-test
    - name: ${DEST}
      namespace: test-web-apps-prod
  clusterResourceWhitelist: []
  namespaceResourceWhitelist:
    - group: apps
      kind: Deployment
    - group: ""
      kind: Service
  roles:
    - name: octopus
      description: the Octopus Argo CD gateway
      policies:
        - p, proj:test-web-apps:octopus, applications, get, test-web-apps/*, allow
        - p, proj:test-web-apps:octopus, applications, sync, test-web-apps/*, allow
        - p, proj:test-web-apps:octopus, logs, get, test-web-apps/*, allow
"@ | kubectl @KS apply -f -
  foreach ($E in 'dev', 'test', 'prod') {
@"
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: test-web-apps-${E}
  annotations:
    argo.octopus.com/project: test-web-apps
    argo.octopus.com/environment: ${E}
  finalizers:
    - resources-finalizer.argocd.argoproj.io
spec:
  project: test-web-apps
  source:
    repoURL: ${REPO}
    targetRevision: main
    path: envs/${E}
  destination:
    name: ${DEST}
    namespace: test-web-apps-${E}
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
"@ | kubectl @KS apply -f -
  }
}
```

</details>

**Expect:** `configmap/argocd-tls-certs-cm patched`, `secret/repo-gitea-deploy created`,
`appproject.argoproj.io/test-web-apps created` and three `application.argoproj.io/test-web-apps-<env>
created`, with three `Warning:` lines about the finalizer name (as in ARGOCD.md step 8). Run
again: `patched (no change)`, `configured` for the Secret and the project (`unchanged` when nothing
changed), and `unchanged` for the Applications.

**If not:** `configmaps "argocd-tls-certs-cm" not found`: `ARGOCD_NAMESPACE` is not ArgoCD's vSphere
Namespace.

Run this after the block above, to see the three environments run. It only reads: it shows ArgoCD's
status for each Application, how many of its pods are ready with which image, and what the page at
its address says. Run it again until all three show `Synced  Healthy`, `1/1` and a page; if they still
show `Unknown` after two minutes, see **If not:**. Set the values as above.

**Linux, macOS, WSL (bash or zsh):**

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VKS_CLUSTER="my-app-cluster"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

for E in dev test prod; do
  A="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get applications.argoproj.io "test-web-apps-$E" -o jsonpath='{.status.sync.status}  {.status.health.status}')"
  D="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n "test-web-apps-$E" get deployment test-web-apps -o jsonpath='{.status.readyReplicas}/{.spec.replicas} {.spec.template.spec.containers[0].image}' 2>/dev/null)"
  IP="$(kubectl --kubeconfig "$VKS_KUBECONFIG" -n "test-web-apps-$E" get service test-web-apps -o jsonpath='{.status.loadBalancer.ingress[0].ip}' 2>/dev/null)"
  P=""; [ -z "$IP" ] || P="$(curl -s --connect-timeout 10 --max-time 20 "http://$IP/" | sed -n 's/.*<h1>\(.*\)<\/h1>.*/\1/p')"
  echo "$E: ArgoCD $A | pods ${D:-none} | http://${IP:-?}/ ${P:-no page}"
done
```

**Windows (PowerShell):**

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$VKS_CLUSTER = "my-app-cluster"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

foreach ($E in 'dev', 'test', 'prod') {
  $A = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get applications.argoproj.io "test-web-apps-$E" -o 'jsonpath={.status.sync.status}  {.status.health.status}'
  $D = kubectl --kubeconfig $VKS_KUBECONFIG -n "test-web-apps-$E" get deployment test-web-apps -o 'jsonpath={.status.readyReplicas}/{.spec.replicas} {.spec.template.spec.containers[0].image}' 2>$null
  $IP = kubectl --kubeconfig $VKS_KUBECONFIG -n "test-web-apps-$E" get service test-web-apps -o 'jsonpath={.status.loadBalancer.ingress[0].ip}' 2>$null
  $P = ''
  if ($IP -and ("$(curl.exe -s --connect-timeout 10 --max-time 20 "http://$IP/")" -match '<h1>(.*)</h1>')) { $P = $Matches[1] }
  "${E}: ArgoCD $A | pods $(if ($D) { $D } else { 'none' }) | http://$(if ($IP) { $IP } else { '?' })/ $(if ($P) { $P } else { 'no page' })"
}
```

**Expect:** three lines such as `dev: ArgoCD Synced  Healthy | pods 1/1
<NEXUS_REGISTRY>/apps/test-web-apps:1.0.0 | http://<address>/ test-web-apps 1.0.0`.

**If not:**
- `Unknown` instead of `Synced`, and the ArgoCD page shows `x509: certificate signed by unknown
  authority` for the Application: ArgoCD tried Gitea before it had read Gitea's CA, and waiting does
  not clear it. Two minutes or more after the block above, in the ArgoCD page open each Application and
  click **Refresh** → **Hard Refresh**, or run `kubectl --kubeconfig <the Supervisor kubeconfig> -n
  <ArgoCD's vSphere Namespace> annotate application.argoproj.io test-web-apps-<env>
  argocd.argoproj.io/refresh=hard --overwrite`; it shows `Synced` within a minute. A refresh sooner,
  before ArgoCD has read the CA, changes nothing: refresh again.
- `pods none`: the Application is not synced yet, or its namespace is missing (step 4).
- `0/1` with `ErrImagePull` (`kubectl --kubeconfig <file> -n test-web-apps-<env> get pods`): the
  cluster's nodes do not trust Nexus's CA, or `nexus-pull` is missing (step 4).

## 6. Give the gateway its ArgoCD token

Run this once, after step 5, as ArgoCD's `admin`: the gateway signs in to ArgoCD with a token of the
project's role `octopus`, which may only read and sync the apps of the project `test-web-apps` and
read their logs. It reads ArgoCD's first `admin` password and certificate from the Supervisor,
signs in to ArgoCD, makes a token that ends after 90 days, and saves it in
`~/.config/vks-guides/cd-octopus/argocd-project.token` (readable only by you), then signs out. It
checks the token by listing the project's apps with it. You get the token that step 7 gives the
gateway; ArgoCD keeps no copy you can read again, so run this again for a new one. Set
`ARGOCD_NAMESPACE` to ArgoCD's vSphere Namespace.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
CD_DIR="$HOME/.config/vks-guides/cd-octopus"

vks_k() { kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" "$@"; }
TD=""
mkdir -p "$CD_DIR" && chmod 700 "$CD_DIR"
if command -v openssl >/dev/null 2>&1 && [ -e "$CD_DIR/argocd-server.pem" ] && ! openssl x509 -in "$CD_DIR/argocd-server.pem" -noout 2>/dev/null; then
  if grep -q 'raw data was:' "$CD_DIR/argocd-server.pem" 2>/dev/null; then DUMP=yes; else DUMP=no; fi
  if ! rm -f "$CD_DIR/argocd-server.pem"; then
    echo "FAILED: $CD_DIR/argocd-server.pem holds no certificate and is still there (see the error above)"
  elif [ "$DUMP" = yes ]; then
    echo "NOTE: deleted $CD_DIR/argocd-server.pem: it held a copy of the Secret argocd-secret (see If not)"
  fi
fi
IP="$(vks_k get argocd argocd-1 -o jsonpath='{.status.externalIP}')"
if ! command -v jq >/dev/null 2>&1; then echo "MISSING: jq (PREREQS.md)"
elif ! command -v openssl >/dev/null 2>&1; then echo "MISSING: openssl (PREREQS.md)"
elif ! OWN="$(vks_k get secret argocd-server-tls --ignore-not-found -o name)"; then
  echo "FAILED: cannot read whether the Secret argocd-server-tls exists (see the error above); $CD_DIR/argocd-project.token is as it was"
elif [ -n "$OWN" ]; then
  echo "FAILED: the Secret argocd-server-tls exists, so ArgoCD may serve another certificate (Prerequisites); $CD_DIR/argocd-project.token is as it was"
elif [ -z "$IP" ] || ! vks_k get secret argocd-secret -o go-template='{{with index .data "tls.crt"}}{{base64decode .}}{{end}}' > "$CD_DIR/argocd-server.pem.new" \
     || ! openssl x509 -in "$CD_DIR/argocd-server.pem.new" -noout; then
  rm -f "$CD_DIR/argocd-server.pem.new"
  echo "FAILED: no ArgoCD address or certificate (ARGOCD.md step 1)"
elif ! mv -f "$CD_DIR/argocd-server.pem.new" "$CD_DIR/argocd-server.pem"; then
  rm -f "$CD_DIR/argocd-server.pem.new"
  echo "FAILED: $CD_DIR/argocd-server.pem not replaced (see the error above); $CD_DIR/argocd-project.token is as it was"
elif ! TD="$(umask 077 && mktemp -d)"; then
  echo "FAILED: no temporary folder (see the error above); $CD_DIR/argocd-project.token is as it was"
elif ! B="$(vks_k get secret argocd-initial-admin-secret -o jsonpath='{.data.password}')" || [ -z "$B" ]; then
  echo "FAILED: cannot read ArgoCD's first admin password (a kubectl error above, if any, says why); $CD_DIR/argocd-project.token is as it was"
else
  vks_argocd_api() { SSLKEYLOGFILE= command curl -q -sS --resolve "argocd-server:443:$IP" --cacert "$CD_DIR/argocd-server.pem" --connect-timeout 20 --max-time 60 -H 'Content-Type: application/json' "$@"; }
  vks_argocd_auth() { printf 'header = "Authorization: Bearer %s"\n' "$1"; }
  vks_code() { LC_ALL=C sed -n 's|^HTTP/[^ ]* \([0-9][0-9][0-9]\).*|\1|p' "$TD/h" 2>/dev/null | tail -n 1; rm -f "$TD/h"; }
  vks_esc() { printf '%s' "$1" | sed 's/\\/\\\\/g; s/"/\\"/g'; }
  vks_holds() { [ -n "$2" ] || return 1; case "$1" in *"$2"*|*"$(vks_esc "$2")"*) return 0 ;; esac; return 1; }
  vks_why() {
    W="$(printf '%s\n' "$2" | jq -r '.message // .error // empty' 2>/dev/null)"
    if vks_holds "$W" "$3"; then W="(withheld: it quotes the password)"; fi
    if [ -z "$1" ]; then printf 'no answer from ArgoCD (see the error above)\n'; else printf 'HTTP %s: %s\n' "$1" "${W:-no reason given}"; fi
  }
  S="$(printf '%s' "$B" | base64 -d | jq -Rs '{username:"admin",password:.}' \
    | vks_argocd_api -D "$TD/h" --suppress-connect-headers --data-binary @- https://argocd-server/api/v1/session)"
  C="$(vks_code)"
  AT="$(printf '%s\n' "$S" | jq -r '.token // empty' 2>/dev/null)"
  if [ -z "$AT" ]; then
    printf 'FAILED: ArgoCD did not sign admin in: %s; %s is as it was\n' "$(vks_why "$C" "$S" "$(printf '%s' "$B" | base64 -d)")" "$CD_DIR/argocd-project.token"
  else
    B=""
    MT="$(vks_argocd_auth "$AT" | vks_argocd_api -K - -D "$TD/h" --suppress-connect-headers --data-binary "$(jq -n --arg id "octopus-gateway-$(date +%Y%m%d%H%M%S)" '{id:$id,expiresIn:7776000}')" \
      https://argocd-server/api/v1/projects/test-web-apps/roles/octopus/token)"
    C="$(vks_code)"
    ( umask 077
      printf '%s\n' "$MT" | jq -j '.token // empty' > "$CD_DIR/argocd-project.token.new" 2>/dev/null )
    vks_argocd_auth "$AT" | vks_argocd_api -f -K - -X DELETE -o /dev/null https://argocd-server/api/v1/session || echo "NOTE: ArgoCD sign-out failed (the session ends by itself)"
    AT=""
    if [ ! -s "$CD_DIR/argocd-project.token.new" ]; then
      rm -f "$CD_DIR/argocd-project.token.new"
      printf 'FAILED: ArgoCD made no token: %s; %s is as it was\n' "$(vks_why "$C" "$MT")" "$CD_DIR/argocd-project.token"
    elif N="$(vks_argocd_auth "$(cat "$CD_DIR/argocd-project.token.new")" | vks_argocd_api -f -K - https://argocd-server/api/v1/applications | jq -e '(.items // []) | length')" \
       && mv -f "$CD_DIR/argocd-project.token.new" "$CD_DIR/argocd-project.token"; then
      echo "token saved: lists $N apps of test-web-apps"
    else
      rm -f "$CD_DIR/argocd-project.token.new"
      echo "FAILED: no working token; $CD_DIR/argocd-project.token is as it was"
    fi
    MT=""
  fi
  S=""
  unset -f vks_argocd_api vks_argocd_auth vks_code vks_esc vks_holds vks_why
fi
if [ -n "$TD" ]; then rm -rf "$TD"; fi
B=""
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$ARGOCD_NAMESPACE = "my-namespace"
$CD_DIR = "$HOME\.config\vks-guides\cd-octopus"

$KS = '--kubeconfig', $SUPERVISOR_KUBECONFIG, '-n', $ARGOCD_NAMESPACE
New-Item -ItemType Directory -Force -Path $CD_DIR | Out-Null
$global:LASTEXITCODE = $null
$ME = [Security.Principal.WindowsIdentity]::GetCurrent().User.Value
icacls $CD_DIR /inheritance:r /grant:r "*${ME}:(OI)(CI)F" | Out-Null
$PRIVATE = $LASTEXITCODE -eq 0
$IP = kubectl @KS get argocd argocd-1 -o 'jsonpath={.status.externalIP}'
$global:LASTEXITCODE = $null
$OWN = kubectl @KS get secret argocd-server-tls --ignore-not-found -o name
$OWNOK = $LASTEXITCODE -eq 0
$global:LASTEXITCODE = $null
$CRT = kubectl @KS get secret argocd-secret -o 'jsonpath={.data.tls\.crt}'
if (-not $PRIVATE) {
  "FAILED: $CD_DIR could not be made private (see the icacls error above); $CD_DIR\argocd-project.token is as it was"
} elseif (-not $OWNOK) {
  "FAILED: cannot read whether the Secret argocd-server-tls exists (see the error above); $CD_DIR\argocd-project.token is as it was"
} elseif ($OWN) {
  "FAILED: the Secret argocd-server-tls exists, so ArgoCD may serve another certificate (Prerequisites); $CD_DIR\argocd-project.token is as it was"
} elseif (-not $IP -or $LASTEXITCODE -ne 0 -or -not $CRT) {
  "FAILED: no ArgoCD address or certificate (ARGOCD.md step 1)"
} else {
  $AC = '-sS', '--ssl-no-revoke', '--resolve', "argocd-server:443:$IP", '--cacert', "$CD_DIR\argocd-server.pem", '--connect-timeout', '20', '--max-time', '60', '-H', 'Content-Type: application/json'
  $NEW = "$CD_DIR\argocd-project.token.new"
  function vks_code {
    $h = ''; if (Test-Path "$CD_DIR\answer.h") { $h = [IO.File]::ReadAllText("$CD_DIR\answer.h"); Remove-Item -Force "$CD_DIR\answer.h" }
    if ($h -match '(?ms).*^HTTP/\S+ (\d{3})') { $Matches[1] } else { '' }
  }
  function vks_esc($s) { "$s".Replace('\', '\\').Replace('"', '\"') }
  function vks_holds($t, $s) { $s -and ($t.Contains("$s") -or $t.Contains((vks_esc $s))) }
  function vks_json($t) { try { $t | ConvertFrom-Json -ErrorAction Stop } catch { $null } }
  function vks_why($c, $t, $s) {
    $r = vks_json $t
    $w = "$(if ($r.message) { $r.message } else { $r.error })"
    if (vks_holds $w $s) { $w = '(withheld: it quotes the password)' }
    if (-not $c) { 'no answer from ArgoCD (see the error above)' } elseif ($w) { "HTTP ${c}: $w" } else { "HTTP ${c}: no reason given" }
  }
  Remove-Item -Force -ErrorAction SilentlyContinue $NEW, "$CD_DIR\answer.h"
  try {
    [IO.File]::WriteAllText("$CD_DIR\argocd-server.pem.new", [Text.Encoding]::ASCII.GetString([Convert]::FromBase64String($CRT)))
    Move-Item -Force -ErrorAction Stop "$CD_DIR\argocd-server.pem.new" "$CD_DIR\argocd-server.pem"
    $global:LASTEXITCODE = $null
    $B = kubectl @KS get secret argocd-initial-admin-secret -o 'jsonpath={.data.password}'
    if ($LASTEXITCODE -ne 0 -or -not $B) { throw "cannot read ArgoCD's first admin password (a kubectl error above, if any, says why)" }
    $P = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("$B"))
    [IO.File]::WriteAllText("$CD_DIR\login.json", (@{ username = 'admin'; password = $P } | ConvertTo-Json -Compress))
    $S = curl.exe -q @AC -D "$CD_DIR\answer.h" --suppress-connect-headers --data-binary "@$CD_DIR\login.json" https://argocd-server/api/v1/session | Out-String
    $C = vks_code
    $AT = "$((vks_json $S).token)"
    if (-not $AT) { throw "ArgoCD did not sign admin in: $(vks_why $C $S $P)" }
    [IO.File]::WriteAllText("$CD_DIR\admin.cfg", "header = `"Authorization: Bearer $AT`"`n")
    [IO.File]::WriteAllText("$CD_DIR\body.json", (@{ id = "octopus-gateway-$(Get-Date -Format yyyyMMddHHmmss)"; expiresIn = 7776000 } | ConvertTo-Json -Compress))
    $M = curl.exe -q @AC -K "$CD_DIR\admin.cfg" -D "$CD_DIR\answer.h" --suppress-connect-headers --data-binary "@$CD_DIR\body.json" https://argocd-server/api/v1/projects/test-web-apps/roles/octopus/token | Out-String
    $C = vks_code
    $MT = "$((vks_json $M).token)"
    if ($MT) { [IO.File]::WriteAllText($NEW, $MT) } else { "FAILED: ArgoCD made no token: $(vks_why $C $M); $CD_DIR\argocd-project.token is as it was" }
    $global:LASTEXITCODE = $null
    curl.exe -q @AC -f -K "$CD_DIR\admin.cfg" -X DELETE -o NUL https://argocd-server/api/v1/session
    if ($LASTEXITCODE -ne 0) { "NOTE: ArgoCD sign-out failed (the session ends by itself)" }
  } catch {
    Remove-Item -Force -ErrorAction SilentlyContinue $NEW
    "FAILED: $($_.Exception.Message); $CD_DIR\argocd-project.token is as it was"
  } finally {
    Remove-Item -Force -ErrorAction SilentlyContinue "$CD_DIR\login.json", "$CD_DIR\admin.cfg", "$CD_DIR\body.json", "$CD_DIR\answer.h", "$CD_DIR\argocd-server.pem.new"
    $B = $null; $P = $null; $S = $null; $AT = $null; $M = $null; $MT = $null
  }
  $PT = if (Test-Path $NEW) { [IO.File]::ReadAllText($NEW) } else { '' }
  [IO.File]::WriteAllText("$CD_DIR\project.cfg", "header = `"Authorization: Bearer $PT`"`n")
  $N = $null
  if ($PT) {
    $global:LASTEXITCODE = $null
    $L = curl.exe -q @AC -f -K "$CD_DIR\project.cfg" https://argocd-server/api/v1/applications | Out-String
    if ($LASTEXITCODE -eq 0) { try { $J = $L | ConvertFrom-Json -ErrorAction Stop; $N = if ($J.items) { @($J.items).Count } else { 0 } } catch { } }
  }
  if ($null -ne $N) {
    Move-Item -Force $NEW "$CD_DIR\argocd-project.token"
    "token saved: lists $N apps of test-web-apps"
  } elseif ($PT) {
    Remove-Item -Force -ErrorAction SilentlyContinue $NEW
    "FAILED: no working token; $CD_DIR\argocd-project.token is as it was"
  }
  Remove-Item -Force -ErrorAction SilentlyContinue "$CD_DIR\project.cfg"
  Remove-Variable -ErrorAction SilentlyContinue PT, J, L
}
```

</details>

**Expect:** `token saved: lists 3 apps of test-web-apps`. Run again, it makes another token and
prints the same; the earlier token keeps working until it ends (step 12 removes it).

**If not:**
- `FAILED: ArgoCD did not sign admin in: <reason>`, with a reason about the username or password:
  ArgoCD's first `admin` password was changed, so the Secret `argocd-initial-admin-secret` no longer
  holds it; ask whoever changed it for the password. `no answer from ArgoCD`: the `curl:` line above
  it says why.
- `FAILED: cannot read ArgoCD's first admin password`: the kubectl error above says why (often the
  Supervisor login ended, or the Secret `argocd-initial-admin-secret` was deleted).
- `FAILED: ArgoCD made no token: <reason>`, with a reason that names the project `test-web-apps` or
  the role `octopus`: step 5 did not create the project with its role. Another reason is ArgoCD's;
  act on it.
- `FAILED: no working token`: the new token could not list the project's apps; a `curl:` line above,
  if any, says why; run this again.
- `FAILED: no temporary folder`: the `mktemp` error above says why; fix it and run this again.
- `FAILED: … could not be made private` (Windows): the error from icacls above it says why.
- `FAILED: no ArgoCD address or certificate` under a kubectl error: the error says why (often the
  Supervisor login ended). With no error: the instance is not `Ready` ([ARGOCD.md step
  1](ARGOCD.md#1-check-for-an-argocd-you-have)). Under an error from openssl alone: the Secret
  `argocd-secret` holds no certificate (`tls.crt`).
- `FAILED: the Secret argocd-server-tls exists`: the gateway trusts ArgoCD's own certificate, and this
  ArgoCD may serve the one in that Secret. Ask whoever made the Secret, and go back to ArgoCD's own
  certificate, or use another instance.
- `FAILED: cannot read whether the Secret argocd-server-tls exists`: the kubectl error above says why
  (often the Supervisor login ended).
- `NOTE: deleted …/argocd-server.pem`: an earlier run of this block left a copy of the Secret
  `argocd-secret` in that file (ArgoCD's signing key, the hash of its `admin` password, its webhook and
  sign-in secrets). To look before you run the block: `grep 'raw data was:'
  ~/.config/vks-guides/cd-octopus/argocd-server.pem` prints a line when the file is such a copy. If step 7
  did not run after it was written, nothing more to do: only you can open its folder. If step 7 ran,
  the copy is also in Octopus's cluster:
  1. `kubectl --kubeconfig <file> -n octopus-argocd-gateway delete secret gw-certs`.
  2. ArgoCD's administrator replaces `server.secretkey` and the webhook and sign-in secrets in
     `argocd-secret`. A new `server.secretkey` ends every ArgoCD token, the gateway's too.
  3. Run steps 6 and 7 again: they make a new token and a new `gw-certs`.
  4. Last, change the `admin` password. From then on steps 6 and 12 cannot sign in: they use the
     password in the Secret `argocd-initial-admin-secret`, which still holds the old one, and stop with
     `FAILED: ArgoCD did not sign admin in`. The next rotation (step 12) needs the current password
     there.
- a `curl:` line that names a proxy, CONNECT or SOCKS, or `curl: (6)`, `curl: (7)` or `curl: (28)`, and a
  proxy is in the way: this block reaches ArgoCD as `argocd-server`, a name only this machine resolves, and
  reads no `.curlrc` (Windows: `_curlrc`), so its `proxy` and `noproxy` lines are ignored. Through an HTTP
  proxy: run it from a machine that reaches ArgoCD directly. Through a SOCKS5 proxy: in a new terminal, run
  `export HTTPS_PROXY=socks5://<proxy>:<port> https_proxy=socks5://<proxy>:<port>` and
  `export NO_PROXY=<supervisor-host> no_proxy=<supervisor-host>` (Windows:
  `$env:HTTPS_PROXY='socks5://<proxy>:<port>'; $env:NO_PROXY='<supervisor-host>'`), where `<supervisor-host>`
  is the host in the `server:` line of your Supervisor's kubeconfig file, run this block there, then close
  that terminal; `socks5h://` does not work. With a proxy set in this terminal while this machine reaches
  ArgoCD directly: run
  `export NO_PROXY="argocd-server,${NO_PROXY:-$no_proxy}" no_proxy="argocd-server,${no_proxy:-$NO_PROXY}"`
  (Windows: `$env:NO_PROXY="argocd-server,$env:NO_PROXY"`), with the name, not ArgoCD's address, and run this
  block again.

## 7. Connect Octopus to ArgoCD (the gateway)

The Argo CD gateway is a small program that Octopus provides; it runs in Octopus's cluster, keeps a
connection to Octopus (gRPC, port 8443) and to ArgoCD, and tells Octopus which Applications exist and
how they are doing. It registers itself in Octopus once, with an Octopus API key.

1. In Octopus's web page, click your user (bottom left) → **Profile** → **My API Keys** → **New API
   key**, enter a purpose such as `argocd gateway`, and click **Generate new**. Copy the key (it starts
   with `API-`); Octopus shows it once. You delete it again in 4.
2. Type the key in the terminal where you run this guide's blocks; it stays in this terminal only:

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'Octopus API key: '; IFS= read -rs OCTOPUS_API_KEY; echo
```

**Windows (PowerShell):**

```powershell
$OCTOPUS_API_KEY = Read-Host 'Octopus API key' -AsSecureString
```

3. Then run this, in the same terminal. In Octopus's cluster it creates the namespace
   `octopus-argocd-gateway` (`restricted` pods only) and in it:

   - the Service `argocd-server`, which points at ArgoCD's address, so that the gateway reaches ArgoCD
     by the name ArgoCD's certificate is made for (`argocd-server`) and checks that certificate;
   - three Secrets: the API key, step 6's ArgoCD token, and the certificates to trust (Octopus's CA
     from OCTOPUS.md step 5 and ArgoCD's own certificate);
   - the gateway, installed with Helm from Octopus's chart `octopus-argocd-gateway-chart` 2.4.0 (image
     `v2.2.1`, pinned by its digest), with its daily self-update turned off, reaching Octopus inside the
     cluster and pinned to the certificate of Octopus's gRPC port.

   It registers the gateway in Octopus as `<VKS_CLUSTER>-argocd` for the environments `dev`, `test` and
   `prod`, waits until it runs, and prints its log lines about the connections. You get Octopus and
   ArgoCD connected. Run again, it keeps the registration (it changes the gateway only if a value
   changed); after 4. a new key from 1. or the deleted one both work. Set `VKS_CLUSTER` to Octopus's
   cluster, `ARGOCD_NAMESPACE` to ArgoCD's vSphere Namespace.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-octopus-cluster"
ARGOCD_NAMESPACE="my-namespace"
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
CD_DIR="$HOME/.config/vks-guides/cd-octopus"
CHART="oci://registry-1.docker.io/octopusdeploy/octopus-argocd-gateway-chart"
NS="octopus-argocd-gateway"

vks_kc() { kubectl --kubeconfig "$VKS_KUBECONFIG" "$@"; }
ARGOCD_IP="$(kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" get argocd argocd-1 -o jsonpath='{.status.externalIP}')"
GRPC_IP="$(vks_kc -n octopus get service octopus-grpc -o jsonpath='{.status.loadBalancer.ingress[0].ip}')"
if ! command -v helm >/dev/null 2>&1; then echo "MISSING: helm (HELM.md)"
elif [ -z "${OCTOPUS_API_KEY:-}" ]; then echo "STOPPED: type the Octopus API key first (the line above)"
elif [ -z "$ARGOCD_IP" ] || [ -z "$GRPC_IP" ]; then echo "FAILED: no ArgoCD address or no octopus-grpc address (OCTOPUS.md step 4)"
elif [ ! -s "$CD_DIR/argocd-project.token" ] || ! openssl x509 -in "$CD_DIR/argocd-server.pem" -noout 2>/dev/null; then echo "MISSING: step 6's token or certificate in $CD_DIR"
elif ! TP="$(openssl s_client -connect "$GRPC_IP:8443" </dev/null 2>/dev/null | openssl x509 -noout -fingerprint -sha1 | cut -d= -f2 | tr -d :)" || [ -z "$TP" ]; then
  echo "FAILED: cannot read the certificate of Octopus's gRPC port $GRPC_IP:8443"
elif ! OCA="$(vks_kc -n octopus get secret octopus-ca -o go-template='{{with index .data "ca.crt"}}{{base64decode .}}{{end}}')" || [ -z "$OCA" ]; then
  echo "FAILED: no ca.crt in the Secret octopus-ca of the namespace octopus (OCTOPUS.md step 5); nothing was changed"
else
  vks_kc create namespace "$NS" --dry-run=client -o yaml | vks_kc apply -f - >/dev/null
  vks_kc label namespace "$NS" --overwrite pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/warn=restricted >/dev/null
  vks_kc -n "$NS" apply -f - <<EOF
apiVersion: v1
kind: Service
metadata:
  name: argocd-server
spec:
  ports:
    - name: https
      port: 443
      targetPort: 443
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: argocd-server-1
  labels:
    kubernetes.io/service-name: argocd-server
addressType: IPv4
ports:
  - name: https
    port: 443
    protocol: TCP
endpoints:
  - addresses:
      - ${ARGOCD_IP}
EOF
  printf '%s' "$OCTOPUS_API_KEY" | vks_kc -n "$NS" create secret generic octo-registration --from-file=token=/dev/stdin --dry-run=client -o yaml | vks_kc apply -f -
  vks_kc -n "$NS" create secret generic gw-project-tokens --from-file=PROJECT_AUTH_TOKEN_test-web-apps="$CD_DIR/argocd-project.token" --dry-run=client -o yaml | vks_kc apply -f -
  printf '%s\n' "$OCA" \
    | vks_kc -n "$NS" create secret generic gw-certs --from-file=octopus-server-http-certificate.pem=/dev/stdin \
        --from-file=argo-cd-server-certificate.pem="$CD_DIR/argocd-server.pem" --dry-run=client -o yaml | vks_kc apply -f -
  cat > "$CD_DIR/gateway-values.yaml" <<EOF
image:
  tag: "v2.2.1@sha256:9c8aa3317525c383a4ef623346b7c76b4dbe83b72e61c8b195d3281507b031f7"
autoUpdate:
  enabled: false
podSecurityContext:
  runAsNonRoot: true
registration:
  octopus:
    name: ${VKS_CLUSTER}-argocd
    serverApiUrl: https://octopus-web.octopus.svc
    serverAccessTokenSecretName: octo-registration
    serverAccessTokenSecretKey: token
    environments:
      - dev
      - test
      - prod
    spaceId: Spaces-1
  argocd:
    webUiUrl: https://${ARGOCD_IP}
gateway:
  serverCertificateSecretName: gw-certs
  octopus:
    serverGrpcUrl: grpc://octopus-grpc.octopus.svc:8443
    serverThumbprint: "${TP}"
  argocd:
    serverGrpcUrl: grpc://argocd-server:443
    projectAuthenticationSecretName: gw-project-tokens
EOF
  if helm upgrade --install --rollback-on-failure --timeout 6m gw "$CHART" --version 2.4.0 --kubeconfig "$VKS_KUBECONFIG" -n "$NS" -f "$CD_DIR/gateway-values.yaml" >/dev/null \
    && vks_kc -n "$NS" rollout status deployment/octopus-argocd-gateway --timeout=3m && sleep 20; then
    L="$(vks_kc -n "$NS" logs deployment/octopus-argocd-gateway | grep -E '"state":"READY"|token status' | cut -c1-200)"
    if [ -n "$L" ]; then printf '%s\n' "$L"; else echo "FAILED: no READY or token status line in the gateway's log yet"; fi
  fi
fi
unset OCTOPUS_API_KEY
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-octopus-cluster"
$ARGOCD_NAMESPACE = "my-namespace"
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$CD_DIR = "$HOME\.config\vks-guides\cd-octopus"
$CHART = "oci://registry-1.docker.io/octopusdeploy/octopus-argocd-gateway-chart"
$NS = "octopus-argocd-gateway"

$ARGOCD_IP = kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $ARGOCD_NAMESPACE get argocd argocd-1 -o 'jsonpath={.status.externalIP}'
$GRPC_IP = kubectl --kubeconfig $VKS_KUBECONFIG -n octopus get service octopus-grpc -o 'jsonpath={.status.loadBalancer.ingress[0].ip}'
$TF = "$CD_DIR\argocd-project.token"; $PEM = "$CD_DIR\argocd-server.pem"
$TP = $null; $T = $null
if ($GRPC_IP) {
  try {
    $T = New-Object Net.Sockets.TcpClient($GRPC_IP, 8443)
    $T.ReceiveTimeout = 20000; $T.SendTimeout = 20000
    $S = New-Object Net.Security.SslStream($T.GetStream(), $false, { $true })
    $S.AuthenticateAsClient($GRPC_IP)
    $TP = [Security.Cryptography.X509Certificates.X509Certificate2]::new($S.RemoteCertificate).Thumbprint
  } catch { $TP = $null } finally { if ($T) { $T.Close() } }
}
if (-not (Get-Command helm -ErrorAction SilentlyContinue)) { "MISSING: helm (HELM.md)"
} elseif (-not $OCTOPUS_API_KEY -or $OCTOPUS_API_KEY.Length -eq 0) { "STOPPED: type the Octopus API key first (the line above)"
} elseif (-not $ARGOCD_IP -or -not $GRPC_IP) { "FAILED: no ArgoCD address or no octopus-grpc address (OCTOPUS.md step 4)"
} elseif (-not (Test-Path $TF) -or (Get-Item $TF).Length -eq 0 -or -not (Test-Path $PEM) -or (Get-Item $PEM).Length -eq 0) { "MISSING: step 6's token or certificate in $CD_DIR"
} elseif (-not $TP) { "FAILED: cannot read the certificate of Octopus's gRPC port ${GRPC_IP}:8443"
} else {
  $KC = '--kubeconfig', $VKS_KUBECONFIG
  kubectl @KC create namespace $NS --dry-run=client -o yaml | kubectl @KC apply -f - | Out-Null
  kubectl @KC label namespace $NS --overwrite pod-security.kubernetes.io/enforce=restricted pod-security.kubernetes.io/warn=restricted | Out-Null
@"
apiVersion: v1
kind: Service
metadata:
  name: argocd-server
spec:
  ports:
    - name: https
      port: 443
      targetPort: 443
---
apiVersion: discovery.k8s.io/v1
kind: EndpointSlice
metadata:
  name: argocd-server-1
  labels:
    kubernetes.io/service-name: argocd-server
addressType: IPv4
ports:
  - name: https
    port: 443
    protocol: TCP
endpoints:
  - addresses:
      - ${ARGOCD_IP}
"@ | kubectl @KC -n $NS apply -f -
  @{ apiVersion = 'v1'; kind = 'Secret'; type = 'Opaque'; metadata = @{ name = 'octo-registration'; namespace = $NS }
     data = @{ token = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes([Net.NetworkCredential]::new('', $OCTOPUS_API_KEY).Password)) } } |
    ConvertTo-Json -Depth 5 | kubectl @KC apply -f -
  kubectl @KC -n $NS create secret generic gw-project-tokens "--from-file=PROJECT_AUTH_TOKEN_test-web-apps=$TF" --dry-run=client -o yaml | kubectl @KC apply -f -
  $global:LASTEXITCODE = $null
  $OCA = kubectl @KC -n octopus get secret octopus-ca -o 'jsonpath={.data.ca\.crt}'
  if ($LASTEXITCODE -ne 0 -or -not $OCA) { "FAILED: no Secret octopus-ca in the namespace octopus (OCTOPUS.md step 5)" } else {
    @{ apiVersion = 'v1'; kind = 'Secret'; type = 'Opaque'; metadata = @{ name = 'gw-certs'; namespace = $NS }
       data = @{ 'octopus-server-http-certificate.pem' = $OCA; 'argo-cd-server-certificate.pem' = [Convert]::ToBase64String([IO.File]::ReadAllBytes($PEM)) } } |
      ConvertTo-Json -Depth 5 | kubectl @KC apply -f -
    $V = @"
image:
  tag: "v2.2.1@sha256:9c8aa3317525c383a4ef623346b7c76b4dbe83b72e61c8b195d3281507b031f7"
autoUpdate:
  enabled: false
podSecurityContext:
  runAsNonRoot: true
registration:
  octopus:
    name: ${VKS_CLUSTER}-argocd
    serverApiUrl: https://octopus-web.octopus.svc
    serverAccessTokenSecretName: octo-registration
    serverAccessTokenSecretKey: token
    environments:
      - dev
      - test
      - prod
    spaceId: Spaces-1
  argocd:
    webUiUrl: https://${ARGOCD_IP}
gateway:
  serverCertificateSecretName: gw-certs
  octopus:
    serverGrpcUrl: grpc://octopus-grpc.octopus.svc:8443
    serverThumbprint: "${TP}"
  argocd:
    serverGrpcUrl: grpc://argocd-server:443
    projectAuthenticationSecretName: gw-project-tokens
"@
    [IO.File]::WriteAllText("$CD_DIR\gateway-values.yaml", ($V -replace "`r`n", "`n") + "`n")
    $global:LASTEXITCODE = $null
    helm upgrade --install --rollback-on-failure --timeout 6m gw $CHART --version 2.4.0 --kubeconfig $VKS_KUBECONFIG -n $NS -f "$CD_DIR\gateway-values.yaml" | Out-Null
    if ($LASTEXITCODE -eq 0) { kubectl @KC -n $NS rollout status deployment/octopus-argocd-gateway --timeout=3m }
    if ($LASTEXITCODE -eq 0) {
      Start-Sleep 20
      $L = @(kubectl @KC -n $NS logs deployment/octopus-argocd-gateway | Select-String -CaseSensitive -Pattern '"state":"READY"|token status' | ForEach-Object { $_.Line.Substring(0, [Math]::Min(200, $_.Line.Length)) })
      if ($L.Count -gt 0) { $L } else { "FAILED: no READY or token status line in the gateway's log yet" }
    }
  }
}
Remove-Variable -ErrorAction SilentlyContinue OCTOPUS_API_KEY
```

</details>

**Expect:** `service/argocd-server created`, `endpointslice…/argocd-server-1 created`, three `secret/…
created` lines, `deployment "octopus-argocd-gateway" successfully rolled out`, then the gateway's log
lines: `"Argo CD authentication token status"` with `"status":"ok"`, and `"state":"READY"` for
`octopus-grpc.octopus.svc:8443` and for `argocd-server:443`. Run again: `unchanged` or `configured`
lines and the same log lines.

**If not:**
- `Error: … pre-install: … octopus-argocd-gateway-registration … failed`: `kubectl --kubeconfig <file>
  -n octopus-argocd-gateway logs job/octopus-argocd-gateway-registration` says why. `invalid header
  field value for "Authorization"`: the API key was typed with a space or a line break; type it again.
  `unauthorized`: the API key is wrong or was deleted; make a new one (1.) and type it again.
  `An ArgoCDGateway with this name already exists`: an earlier install registered it; delete the
  instance in Octopus (**Infrastructure** → **Argo CD Instances**), then type the API key (2.) and run
  the block again.
- `FAILED: no ca.crt in the Secret octopus-ca`: an error from kubectl above says why (often the cluster's
  kubeconfig ended, or OCTOPUS.md step 5 was not done); run the block again after that, and type the
  API key (2.) first.
- `FAILED: no Secret octopus-ca` (Windows): the same; also when the Secret holds no `ca.crt`. The block
  had already made the namespace, the Service and two Secrets; running it again replaces them.
- `thumbprint … does not match` in the gateway's log after Octopus's gRPC certificate changed: the
  gateway keeps the thumbprint from its registration. Delete the instance in Octopus, delete the
  namespace `octopus-argocd-gateway`, then run 1. to 3. again.
- `FAILED: no READY or token status line in the gateway's log yet`: the gateway has not connected yet
  (`kubectl` prints why above the line if it cannot read the log). In a minute, read the log with
  `kubectl --kubeconfig <file> -n octopus-argocd-gateway logs deployment/octopus-argocd-gateway`.
- No `"state":"READY"` for `argocd-server:443`: the gateway cannot reach ArgoCD's address on port 443,
  or ArgoCD's certificate changed; run step 6 again (it saves the certificate), then this block.

4. In Octopus, open **Infrastructure** → **Argo CD Instances**: the instance `<VKS_CLUSTER>-argocd` is
   healthy and shows the three Applications. Then delete the API key from 1. (**Profile** → **My API
   Keys**): the gateway needs it only to register.

![Argo CD Instances: the instance healthy, 3 applications, environments dev and 2 more](img/cd-octopus/01-argocd-instances.jpg)

## 8. Create the Octopus project

Do this once, in Octopus's web page signed in as `admin`, and with one terminal block. It tells Octopus how to deploy: commit the
new image tag into the Application's folder of `deploy`, ask ArgoCD to sync, and wait until the
Application is healthy; with an approval before `prod`, and a new release for every new image in
Nexus.

**Octopus's Git login.** Octopus commits to `deploy` as the Gitea user `octopus` (step 3). Under
**Manage** → **Git Credentials** → **Add Git Credential**: **Git credential name** `gitea-deploy`,
**HTTP/HTTPS**, **Username** `octopus`, **Personal Access Token or Password** the content of
`~/.config/vks-guides/cd-octopus/gitea-octopus.token`, and under **Allowed Repositories** **Only allow
specified Git repositories** with `https://<GITEA_ADDRESS>/gitea-admin/deploy.git` (**Add to list**),
then **Save**.

![Create Git Credential: name gitea-deploy, HTTP/HTTPS, user octopus, token, allowed repository deploy.git](img/cd-octopus/02-git-credential.jpg)

**Octopus trusts Gitea.** Octopus checks Gitea's certificate when it clones `deploy`; until it trusts
Gitea's CA, the deployment stops at `Cloning repository failed` and `The remote certificate is invalid
because of errors in the certificate chain: PartialChain`. Put Nexus's and Gitea's CAs in one file and
give it to Octopus with [OCTOPUS.md step 11](OCTOPUS.md#11-trust-nexus-and-add-it-as-a-docker-feed-optional)
(set `NEXUS_CA` there to this file), then restart Octopus as that step's **If not:** says. This line
makes the file `~/octopus-extra-cas.pem` from the two CA files:

**Linux, macOS, WSL (bash or zsh):**

```sh
cat "$HOME/nexus-ca.pem" "$HOME/gitea-ca.pem" > "$HOME/octopus-extra-cas.pem" && grep -c BEGIN "$HOME/octopus-extra-cas.pem"
```

**Windows (PowerShell):**

```powershell
Get-Content "$HOME\nexus-ca.pem", "$HOME\gitea-ca.pem" | Set-Content -Encoding ascii "$HOME\octopus-extra-cas.pem"; (Select-String -Path "$HOME\octopus-extra-cas.pem" -Pattern 'BEGIN').Count
```

**Expect:** `2`.

**Expect:** after the restart, `kubectl --kubeconfig <file> -n octopus logs octopus-octopus-deploy-0 -c
ca-bundle` prints one more CA than before (the same number when Octopus already had Gitea's CA, as on a
second machine or a run again).

**The project.** **Projects** → **Add Project**: **Project name** `test-web-apps`, **Deploy to**
**Kubernetes**, **Are you using Argo CD?** **Yes**, and under **Lifecycle** `dev-test-prod` (OCTOPUS.md
step 10), then **Create Project**. The project's name must be `test-web-apps`: the Applications'
annotation `argo.octopus.com/project` (step 5) names it.

![Add New Project: test-web-apps, Kubernetes, using Argo CD Yes, lifecycle dev-test-prod](img/cd-octopus/03-add-project.jpg)

**The step that changes the image.** In the **Process Editor**, under **Argo CD**, add **Update Argo CD
Application Image Tags**. Under **Container Images** click **Add**: **Package feed** `nexus`, **Package
ID** `apps/test-web-apps` (`<NEXUS_REPO>/test-web-apps`), **Name** `test-web-apps`, then **Add
Package**. Keep the rest as it is: commit straight to `main` (**Git Commit Method** without pull
requests: Gitea has none in Octopus), **Step Verification** **Argo CD application is healthy** with a
180-second timeout, and **Trigger Sync** for all environments. **Save**.

![Reference a package: feed nexus, package ID apps/test-web-apps, name test-web-apps](img/cd-octopus/05-package-reference.jpg)

**Argo CD Applications** then shows **Applications ready to update** `3`. Right after you create the
project it may say **No Argo CD applications found matching the current scope** for a few minutes,
until the gateway reports the Applications again; reload the page.

![Process Editor: Applications ready to update 3, 1 container image will be updated](img/cd-octopus/06-apps-ready.jpg)

**An approval before prod.** **Add Step** → **Manual Intervention Required**: **Instructions** such as
`Approve the release for prod: check that test shows the new version.`, under **Environments** **Run
only for specific environments** `prod`, and under **Required** **Prevent this step from being skipped
when deploying**; **Save**. Then, in the step list's menu, **Reorder steps**: move it above the image
step, **Done**, **Save**. A release keeps the process it was created with: create releases after this.

![Process: 1 Manual Intervention Required (runs for prod), 2 Update Argo CD Application Image Tags; lifecycle dev-test-prod](img/cd-octopus/13-process-approval.jpg)

**A release for every new image.** **Triggers** → **Create Trigger** → **External feed**: **Release
trigger name** `new image in nexus`, and under **Trigger sources** tick `test-web-apps`; **Save**.
Octopus checks Nexus every three minutes; for a version higher than the one in the last release it
creates a release and, because `dev` is the lifecycle's automatic phase, deploys it to `dev`. In a
project with no release yet, its first check makes a release with the highest version already in Nexus
and deploys that to `dev`.

![Create External Feed Trigger: lifecycle preview dev, test, prod; trigger source test-web-apps](img/cd-octopus/17-trigger-create.jpg)

**Who can change what runs.** Octopus's approval holds only for people who deploy through Octopus.
These can change an environment without it: Octopus's administrators (they can change the process),
anyone who may write to `deploy` in Gitea, ArgoCD's `admin`, and anyone with **Namespaces Edit** on
ArgoCD's vSphere Namespace (they can change the Applications). Give these only to the people who may
change `prod`. A user who may deploy only to `dev` and `test` gets `Missing permission:
DeploymentCreate` for `prod` and `Missing permission: InterruptionSubmit` for its approval.

## 9. Release a new version to dev, test and prod

1. Push a new version: run step 2's block again with `VERSION="1.0.1"`.
2. Within a few minutes the trigger creates a release (Octopus numbers releases itself: `0.0.2` when the
   trigger's first check made `0.0.1`)
   with `test-web-apps` `1.0.1` and deploys it to `dev`: Octopus commits the new tag into
   `envs/dev/deployment.yaml` as the user `octopus` (message `Octopus Deploy updated image versions`),
   asks ArgoCD to sync, and waits until the Application is healthy. Watch it under **Projects** →
   `test-web-apps` → **Releases**.

   ![Deploy test-web-apps release to dev: Step 1 Update Argo CD Application Image Tags, 1.1 trigger sync, 1.2 wait, all green](img/cd-octopus/10-deploy-dev-success.jpg)

3. Run step 5's check block: `dev` shows `test-web-apps 1.0.1`; `test` and `prod` still show the
   version they had.
4. Promote it: on the release's page click **Deploy to test...**, then **Deploy**. When `test` shows
   the new version, click **Deploy to prod...** → **Deploy**. The prod deployment stops at **Manual
   Intervention Required**: click **Assign to me**, read the instructions, then **Proceed** (or **Reject
   Deployment**). Until then nothing changes in `envs/prod`.

   ![Deploy to prod: Manual Intervention Required, This task is waiting for manual intervention and must be assigned before proceeding](img/cd-octopus/14-prod-waits-approval.jpg)

5. Run step 5's check block again: all three show the new version.
6. Do 1. to 5. once more with `VERSION="1.0.2"`, so that `prod` has an earlier release to go back to
   (step 10).

If a version does not start (its pods crash), the deployment fails after the step's 180-second wait
with `Verification failed due to the timeout being exceeded (180 seconds)`. The environment keeps
serving the version before: its Deployment starts a new pod next to the old one and removes the old
one only when the new one is ready. Deploy the release before it again (step 10) to put `deploy`
back in line with what runs.

Each deployment is one commit in `deploy`, which changes only that environment's
`envs/<env>/deployment.yaml`; Gitea's history of `deploy` is the record of what ran where.

Or deploy from a terminal, with Octopus's REST API: run this to deploy a release to an environment
(the prod approval still waits in the web page). It needs an Octopus API key typed first, as in
step 7 (1. and 2.); delete the key afterwards. On Windows, Windows must trust Octopus's CA ([OCTOPUS.md
step 9](OCTOPUS.md#9-sign-in)). Set `OCTOPUS_ADDRESS` (OCTOPUS.md step 4), `RELEASE` to
the release's number and `ENVIRONMENT` to `dev`, `test` or `prod`.

**Linux, macOS, WSL (bash or zsh):**

```sh
OCTOPUS_ADDRESS="192.168.10.70"
RELEASE="0.0.2"
ENVIRONMENT="test"

if ! command -v jq >/dev/null 2>&1; then echo "MISSING: jq (PREREQS.md)"
elif [ -z "${OCTOPUS_API_KEY:-}" ]; then echo "STOPPED: type the Octopus API key first (step 7, 2.)"
else
  vks_octo() { printf 'header = "X-Octopus-ApiKey: %s"\n' "$OCTOPUS_API_KEY" | SSLKEYLOGFILE= command curl -q -sS --connect-timeout 20 --max-time 60 --cacert "$HOME/octopus-ca.pem" -K - "$@"; }
  O="https://$OCTOPUS_ADDRESS/api/Spaces-1"
  if P="$(vks_octo -f "$O/projects/test-web-apps" | jq -er .Id)" \
     && R="$(vks_octo -f "$O/projects/$P/releases/$RELEASE" | jq -er .Id)" \
     && E="$(vks_octo -f "$O/environments?name=$ENVIRONMENT" | jq -er '.Items[0].Id')"; then
    D="$(vks_octo -H 'Content-Type: application/json' --data-binary "$(jq -n --arg r "$R" --arg e "$E" '{ReleaseId: $r, EnvironmentId: $e}')" "$O/deployments")"
    if printf '%s\n' "$D" | jq -e '.TaskId' >/dev/null 2>&1; then
      printf '%s\n' "$D" | jq -r '"deployment \(.Id) started, task \(.TaskId)"'
    else
      printf 'FAILED: Octopus did not start the deployment: %s\n' "$(printf '%s\n' "$D" | jq -r '[(.Errors // [])[], .ErrorMessage] | map(select(type == "string")) | first // empty' 2>/dev/null)"
    fi
  else
    echo "FAILED: no project test-web-apps, release $RELEASE or environment $ENVIRONMENT"
  fi
  unset -f vks_octo
fi
```

**Windows (PowerShell):**

```powershell
$OCTOPUS_ADDRESS = "192.168.10.70"
$RELEASE = "0.0.2"
$ENVIRONMENT = "test"

if (-not $OCTOPUS_API_KEY) { "STOPPED: type the Octopus API key first (step 7, 2.)" } else {
  $H = @{ 'X-Octopus-ApiKey' = [Net.NetworkCredential]::new('', $OCTOPUS_API_KEY).Password }
  $O = "https://$OCTOPUS_ADDRESS/api/Spaces-1"
  try {
    $P = (Invoke-RestMethod -Headers $H "$O/projects/test-web-apps").Id
    $R = (Invoke-RestMethod -Headers $H "$O/projects/$P/releases/$RELEASE").Id
    $E = ((Invoke-RestMethod -Headers $H "$O/environments?name=$ENVIRONMENT").Items | Select-Object -First 1).Id
    if (-not $R -or -not $E) { throw "no release $RELEASE or environment $ENVIRONMENT" }
    $D = Invoke-RestMethod -Headers $H -Method Post -ContentType 'application/json' -Body (@{ ReleaseId = $R; EnvironmentId = $E } | ConvertTo-Json) "$O/deployments"
    "deployment $($D.Id) started, task $($D.TaskId)"
  } catch { "FAILED: $($_.Exception.Message)" }
}
```

**Expect:** `deployment Deployments-<n> started, task ServerTasks-<n>`; the deployment then shows on the
release's page.

**If not:**
- `FAILED: no project test-web-apps, release <RELEASE> or environment <ENVIRONMENT>` (for a wrong
  project or release with `curl: (22) The requested URL returned error: 404` above it; Windows: `FAILED:
  The remote server returned an error: (404) Not Found.`, or for a wrong environment `FAILED: no release
  <RELEASE> or environment <ENVIRONMENT>`): one of the three names is not in Octopus; the release's
  number is on **Projects** → `test-web-apps` → **Releases**.
- `curl: (22) The requested URL returned error: 401` above the `FAILED` line (Windows: `FAILED: The
  remote server returned an error: (401) Unauthorized.`): the API key is wrong or was deleted; make a
  new one (step 7, 1.).
- `FAILED: Octopus did not start the deployment: The release has not been deployed to the required
  environments before it can be promoted to this environment. …`: the release is not green yet in the
  environment before; wait for its deployment there to finish, or deploy it there first (a failed one
  again), until it shows green on the release's page, then run again. Another reason after `did not
  start the deployment:` is Octopus's own; act on it.
- `FAILED: Octopus did not start the deployment:` with nothing after it: the answer held no reason (no
  answer at all, with a `curl:` line above it, or a proxy's error page); look on the release's page
  whether the deployment started before you run again.
- Windows: `FAILED: The remote server returned an error: (400) Bad Request.`: Octopus refused the
  deployment; this block does not show its reason. If the release is not green yet in the
  environment before (look on the release's page), do as the line for `The release has not been
  deployed …` says.
- Windows: `FAILED: The underlying connection was closed: Could not establish trust relationship for the
  SSL/TLS secure channel.`: this Windows user does not trust Octopus's CA; do [OCTOPUS.md step
  9](OCTOPUS.md#9-sign-in) on this machine (it adds `octopus-ca.pem` to your user's trusted CAs).
- a `curl:` line that names a proxy, CONNECT or SOCKS, or `curl: (6)`, `curl: (7)` or `curl: (28)`, and a
  proxy is in the way: this block reads no `.curlrc`, so its `proxy` and `noproxy` lines are ignored. A proxy
  set only there: in a new terminal, type the Octopus API key (step 7, 2.; a new one from 1. if you no longer
  have it), run `export HTTPS_PROXY=http://<proxy>:<port> https_proxy=http://<proxy>:<port>`, run this block
  there, then close that terminal. A proxy set in this terminal that your `.curlrc` alone exempted Octopus
  from: run
  `export NO_PROXY="<octopus-host>,${NO_PROXY:-$no_proxy}" no_proxy="<octopus-host>,${no_proxy:-$NO_PROXY}"`,
  where `<octopus-host>` is the address you set in `OCTOPUS_ADDRESS` at the top of this block, and run this
  block again. A proxy that needs a login or its own CA: run it from a machine that reaches Octopus directly.

## 10. Roll prod back

To put `prod` back on the version it had, deploy the earlier release to `prod` again: on that release's
page, **Deploy to prod...** → **Deploy** (or the block in step 9 with its `RELEASE`). It waits for the
same approval; after **Proceed**, Octopus commits the earlier tag into `envs/prod/deployment.yaml` and
ArgoCD rolls it out. Run step 5's check block: `prod` shows the earlier version, `dev` and `test` keep
the new one.

![Deploying the earlier release to prod (the rollback): approval, then the image step, sync and wait, all green](img/cd-octopus/19-rollback-prod.jpg)

## 11. Build the image with Tekton instead (optional)

Do this if new versions should come from a build in the cluster instead of step 2 on your machine.
Tekton builds the image from a Git repository with Kaniko and pushes it to Nexus; Octopus's trigger
(step 8) then takes it from there, as for a pushed image. Install Tekton first in Gitea's cluster
([TEKTON.md](TEKTON.md) steps 1 and 2, or 1 and 3): the build clones from Gitea inside that cluster.
The build runs as root (Kaniko needs it), so its namespace allows `baseline` pods, not only
`restricted` ones; from there it can reach the other programs in the cluster over the pod network.

Run the two parts below once, in the same terminal; each asks for one password.

**The build's namespace, login and Task.** Type the push user's password (as in step 2) first:

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'Push user password: '; IFS= read -rs NEXUS_PUSH_PASSWORD; echo
```

**Windows (PowerShell):**

```powershell
$NEXUS_PUSH_PASSWORD = Read-Host 'Push user password' -AsSecureString
```

Then run this. In Gitea's cluster it creates the namespace `cd-octopus-ci` (`baseline` pods), with
Nexus's CA, a Kaniko login for the push user (the Secret `nexus-build`, read by the build only), and
the build's Task `build-test-web-apps`. Run again, it updates them. Set `VKS_CLUSTER` to Gitea's
cluster, `NEXUS_REGISTRY` and `NEXUS_PUSH_USER` as in NEXUS.md.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-gitea-cluster"
NEXUS_REGISTRY="192.168.10.50"
NEXUS_PUSH_USER="apps-push"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

kc() { kubectl --kubeconfig "$VKS_KUBECONFIG" "$@"; }
if ! command -v jq >/dev/null 2>&1; then echo "MISSING: jq (PREREQS.md)"
elif [ -z "${NEXUS_PUSH_PASSWORD:-}" ]; then
  echo "STOPPED: type the push user's password first (the line above)"
elif [ ! -s "$HOME/nexus-ca.pem" ] || ! kc get crd tasks.tekton.dev -o name >/dev/null; then
  echo "MISSING: $HOME/nexus-ca.pem, or Tekton in this cluster (TEKTON.md)"
else
  kc create namespace cd-octopus-ci --dry-run=client -o yaml | kc apply -f - >/dev/null
  kc label namespace cd-octopus-ci --overwrite pod-security.kubernetes.io/enforce=baseline pod-security.kubernetes.io/warn=baseline
  kc -n cd-octopus-ci create configmap nexus-ca --from-file=ca.crt="$HOME/nexus-ca.pem" --dry-run=client -o yaml | kc apply -f -
  printf '%s:%s' "$NEXUS_PUSH_USER" "$NEXUS_PUSH_PASSWORD" | base64 | tr -d '\n' \
    | jq -Rs --arg r "$NEXUS_REGISTRY" '{apiVersion: "v1", kind: "Secret", metadata: {name: "nexus-build", namespace: "cd-octopus-ci"},
        type: "Opaque", stringData: {"config.json": ({auths: {($r): {auth: .}}} | tojson)}}' | kc apply -f -
  kc apply -f - <<'EOF'
apiVersion: v1
kind: ServiceAccount
metadata: {name: build, namespace: cd-octopus-ci}
automountServiceAccountToken: false
---
apiVersion: tekton.dev/v1
kind: Task
metadata: {name: build-test-web-apps, namespace: cd-octopus-ci}
spec:
  params:
    - {name: app-url, type: string}
    - {name: registry, type: string}
    - {name: repo, type: string}
  results:
    - name: version
    - name: digest
  volumes:
    - {name: src, emptyDir: {}}
    - {name: push, secret: {secretName: nexus-build}}
    - {name: ca, configMap: {name: nexus-ca}}
  steps:
    - name: clone
      image: docker.io/alpine/git:v2.54.0@sha256:e8ceedc73bd80992ae8d58a7d24c58b8322146c354f1d2e81a97db4452068ec0
      env:
        - {name: HOME, value: /tmp}
        - {name: URL, value: $(params.app-url)}
      securityContext:
        allowPrivilegeEscalation: false
        runAsNonRoot: true
        runAsUser: 65532
        capabilities: {drop: ["ALL"]}
        seccompProfile: {type: RuntimeDefault}
      volumeMounts:
        - {name: src, mountPath: /src}
      script: |
        #!/bin/sh
        set -eu
        git clone -q --depth 1 "$URL" /src/app
        V="$(tr -d ' \r\n' < /src/app/VERSION)"
        printf '%s' "$V" > "$(results.version.path)"
        sed -i "s/@VERSION@/$V/" /src/app/index.html
        rm -rf /src/app/.git
        echo "building version $V"
    - name: kaniko
      image: ghcr.io/osscontainertools/kaniko:v1.29.0-debug@sha256:350929376b8a69afb1d8b362086c809e4ef6799fa1bcb317c2806ae1447b3845
      computeResources:
        requests: {cpu: 500m, memory: 512Mi, ephemeral-storage: 2Gi}
        limits: {memory: 2Gi, ephemeral-storage: 4Gi}
      volumeMounts:
        - {name: src, mountPath: /src}
        - {name: push, mountPath: /kaniko/.docker, readOnly: true}
        - {name: ca, mountPath: /run/ca, readOnly: true}
      env:
        - {name: REGISTRY, value: $(params.registry)}
        - {name: REPO, value: $(params.repo)}
      script: |
        #!/busybox/sh
        set -eu
        export SSL_CERT_DIR=/kaniko/ssl/certs
        /kaniko/executor --context=/src/app --dockerfile=/src/app/Dockerfile \
          --destination="${REGISTRY}/${REPO}/test-web-apps:$(cat "$(results.version.path)")" \
          --registry-certificate="${REGISTRY}=/run/ca/ca.crt" \
          --digest-file="$(results.digest.path)"
EOF
fi
unset NEXUS_PUSH_PASSWORD
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-gitea-cluster"
$NEXUS_REGISTRY = "192.168.10.50"
$NEXUS_PUSH_USER = "apps-push"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

$TASK = @'
apiVersion: v1
kind: ServiceAccount
metadata: {name: build, namespace: cd-octopus-ci}
automountServiceAccountToken: false
---
apiVersion: tekton.dev/v1
kind: Task
metadata: {name: build-test-web-apps, namespace: cd-octopus-ci}
spec:
  params:
    - {name: app-url, type: string}
    - {name: registry, type: string}
    - {name: repo, type: string}
  results:
    - name: version
    - name: digest
  volumes:
    - {name: src, emptyDir: {}}
    - {name: push, secret: {secretName: nexus-build}}
    - {name: ca, configMap: {name: nexus-ca}}
  steps:
    - name: clone
      image: docker.io/alpine/git:v2.54.0@sha256:e8ceedc73bd80992ae8d58a7d24c58b8322146c354f1d2e81a97db4452068ec0
      env:
        - {name: HOME, value: /tmp}
        - {name: URL, value: $(params.app-url)}
      securityContext:
        allowPrivilegeEscalation: false
        runAsNonRoot: true
        runAsUser: 65532
        capabilities: {drop: ["ALL"]}
        seccompProfile: {type: RuntimeDefault}
      volumeMounts:
        - {name: src, mountPath: /src}
      script: |
        #!/bin/sh
        set -eu
        git clone -q --depth 1 "$URL" /src/app
        V="$(tr -d ' \r\n' < /src/app/VERSION)"
        printf '%s' "$V" > "$(results.version.path)"
        sed -i "s/@VERSION@/$V/" /src/app/index.html
        rm -rf /src/app/.git
        echo "building version $V"
    - name: kaniko
      image: ghcr.io/osscontainertools/kaniko:v1.29.0-debug@sha256:350929376b8a69afb1d8b362086c809e4ef6799fa1bcb317c2806ae1447b3845
      computeResources:
        requests: {cpu: 500m, memory: 512Mi, ephemeral-storage: 2Gi}
        limits: {memory: 2Gi, ephemeral-storage: 4Gi}
      volumeMounts:
        - {name: src, mountPath: /src}
        - {name: push, mountPath: /kaniko/.docker, readOnly: true}
        - {name: ca, mountPath: /run/ca, readOnly: true}
      env:
        - {name: REGISTRY, value: $(params.registry)}
        - {name: REPO, value: $(params.repo)}
      script: |
        #!/busybox/sh
        set -eu
        export SSL_CERT_DIR=/kaniko/ssl/certs
        /kaniko/executor --context=/src/app --dockerfile=/src/app/Dockerfile \
          --destination="${REGISTRY}/${REPO}/test-web-apps:$(cat "$(results.version.path)")" \
          --registry-certificate="${REGISTRY}=/run/ca/ca.crt" \
          --digest-file="$(results.digest.path)"
'@
$KC = '--kubeconfig', $VKS_KUBECONFIG
$global:LASTEXITCODE = $null
kubectl @KC get crd tasks.tekton.dev -o name | Out-Null
$TEKTON = ($LASTEXITCODE -eq 0)
if (-not $NEXUS_PUSH_PASSWORD -or $NEXUS_PUSH_PASSWORD.Length -eq 0) {
  "STOPPED: type the push user's password first (the line above)"
} elseif (-not (Test-Path "$HOME\nexus-ca.pem") -or (Get-Item "$HOME\nexus-ca.pem").Length -eq 0 -or -not $TEKTON) {
  "MISSING: $HOME\nexus-ca.pem, or Tekton in this cluster (TEKTON.md)"
} else {
  kubectl @KC create namespace cd-octopus-ci --dry-run=client -o yaml | kubectl @KC apply -f - | Out-Null
  kubectl @KC label namespace cd-octopus-ci --overwrite pod-security.kubernetes.io/enforce=baseline pod-security.kubernetes.io/warn=baseline
  kubectl @KC -n cd-octopus-ci create configmap nexus-ca "--from-file=ca.crt=$HOME\nexus-ca.pem" --dry-run=client -o yaml | kubectl @KC apply -f -
  $A = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("${NEXUS_PUSH_USER}:" + [Net.NetworkCredential]::new('', $NEXUS_PUSH_PASSWORD).Password))
  @{ apiVersion = 'v1'; kind = 'Secret'; type = 'Opaque'; metadata = @{ name = 'nexus-build'; namespace = 'cd-octopus-ci' }
     stringData = @{ 'config.json' = (@{ auths = @{ $NEXUS_REGISTRY = @{ auth = $A } } } | ConvertTo-Json -Depth 5 -Compress) } } |
    ConvertTo-Json -Depth 5 | kubectl @KC apply -f -
  Remove-Variable A
  ($TASK -replace "`r`n", "`n") | kubectl @KC apply -f -
}
Remove-Variable -ErrorAction SilentlyContinue NEXUS_PUSH_PASSWORD
```

</details>

**Expect:** `namespace/cd-octopus-ci labeled`, `configmap/nexus-ca created`, `secret/nexus-build
created`, `serviceaccount/build created` and `task.tekton.dev/build-test-web-apps created`
(`not labeled`, `configured` or `unchanged` when run again).

**If not:** `MISSING: … or Tekton in this cluster`: install Tekton ([TEKTON.md](TEKTON.md)) in Gitea's
cluster first.

**The app's repository in Gitea.** Type `gitea-admin`'s password (as in step 3) first:

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'gitea-admin password: '; IFS= read -rs GITEA_PASSWORD; echo
```

**Windows (PowerShell):**

```powershell
$GITEA_PASSWORD = Read-Host 'gitea-admin password' -AsSecureString
```

Then run this. In Gitea it creates the public repository `app` with the app's Dockerfile, its page
(`index.html`, where the build writes the version) and the file `VERSION` with the first version to
build. Run again, it keeps the repository and its files. Set `GITEA_ADDRESS` as in step 3 and
`FIRST_VERSION` to a version not yet in Nexus.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
GITEA_ADDRESS="192.168.10.60"
FIRST_VERSION="1.0.3"

if ! command -v jq >/dev/null 2>&1; then echo "MISSING: jq (PREREQS.md)"
elif [ -z "${GITEA_PASSWORD:-}" ]; then
  echo "STOPPED: type gitea-admin's password first (the line above)"
elif [ ! -s "$HOME/gitea-ca.pem" ]; then
  echo "MISSING: $HOME/gitea-ca.pem (GITEA.md, Over HTTPS, 4.)"
else
  GA="$(printf '%s' "$GITEA_PASSWORD" | sed 's/\\/\\\\/g; s/"/\\"/g')"
  vks_api() { printf 'user = "gitea-admin:%s"\n' "$GA" | SSLKEYLOGFILE= command curl -q -sS --connect-timeout 20 --max-time 30 --cacert "$HOME/gitea-ca.pem" -K - -H 'Content-Type: application/json' "$@"; }
  echo "repository app: $(vks_api -o /dev/null -w '%{http_code}' -d '{"name":"app","private":false,"default_branch":"main"}' "https://$GITEA_ADDRESS/api/v1/user/repos")"
  for F in Dockerfile index.html VERSION; do
    case "$F" in
      Dockerfile) C="$(printf 'FROM docker.io/nginxinc/nginx-unprivileged:1.30.6-alpine@sha256:f5116ed4606f3eb015dd4a8e28cb9b351476dc0ad4bc6e9f93b19cec130cdf03\nCOPY index.html /usr/share/nginx/html/index.html\nEXPOSE 8080\n')" ;;
      index.html) C='<!doctype html>
<html lang="en"><head><meta charset="utf-8"><title>test-web-apps</title></head>
<body><h1>test-web-apps @VERSION@</h1></body></html>' ;;
      VERSION) C="$FIRST_VERSION" ;;
    esac
    B="$(jq -n --arg c "$(printf '%s\n' "$C" | base64 | tr -d '\n')" --arg f "$F" '{content: $c, message: "add \($f)", branch: "main"}')"
    vks_api -o /dev/null -w "  $F: %{http_code}\n" --data-binary "$B" "https://$GITEA_ADDRESS/api/v1/repos/gitea-admin/app/contents/$F"
  done
  GA=""
fi
unset GITEA_PASSWORD
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$GITEA_ADDRESS = "192.168.10.60"
$FIRST_VERSION = "1.0.3"
$CD_DIR = "$HOME\.config\vks-guides\cd-octopus"

$FILES = [ordered]@{
  'Dockerfile' = "FROM docker.io/nginxinc/nginx-unprivileged:1.30.6-alpine@sha256:f5116ed4606f3eb015dd4a8e28cb9b351476dc0ad4bc6e9f93b19cec130cdf03`nCOPY index.html /usr/share/nginx/html/index.html`nEXPOSE 8080`n"
  'index.html' = "<!doctype html>`n<html lang=`"en`"><head><meta charset=`"utf-8`"><title>test-web-apps</title></head>`n<body><h1>test-web-apps @VERSION@</h1></body></html>`n"
  'VERSION' = "$FIRST_VERSION`n"
}
$GH = $GITEA_ADDRESS; $RV = @()
if ($GITEA_ADDRESS -match '^[0-9]+\.[0-9]+\.[0-9]+\.[0-9]+$') { $GH = 'gitea-https.gitea.svc'; $RV = '--resolve', "${GH}:443:$GITEA_ADDRESS" }
function vks_api { curl.exe -q -sS --connect-timeout 20 --max-time 30 --ssl-no-revoke --cacert "$HOME\gitea-ca.pem" -K "$CD_DIR\gitea-admin.cfg" @RV -H 'Content-Type: application/json' -o NUL -D - --suppress-connect-headers @args | Out-String }
function vks_hc($T) { if ($T -match '(?s).*HTTP/\S+ (\d{3})') { $Matches[1] } else { '000' } }
function vks_body($O) { [IO.File]::WriteAllText("$CD_DIR\body.json", ($O | ConvertTo-Json -Compress)) }
New-Item -ItemType Directory -Force -Path $CD_DIR | Out-Null
$global:LASTEXITCODE = $null
$ME = [Security.Principal.WindowsIdentity]::GetCurrent().User.Value
icacls $CD_DIR /inheritance:r /grant:r "*${ME}:(OI)(CI)F" | Out-Null
if ($LASTEXITCODE -ne 0) {
  "FAILED: $CD_DIR could not be made private (see the error above); nothing changed in Gitea"
} elseif (-not $GITEA_PASSWORD -or $GITEA_PASSWORD.Length -eq 0) {
  "STOPPED: type gitea-admin's password first (the line above)"
} elseif (-not (Test-Path "$HOME\gitea-ca.pem") -or (Get-Item "$HOME\gitea-ca.pem").Length -eq 0) {
  "MISSING: $HOME\gitea-ca.pem (GITEA.md, Over HTTPS, 4.)"
} else {
  try {
    $P = [Net.NetworkCredential]::new('', $GITEA_PASSWORD).Password.Replace('\', '\\').Replace('"', '\"')
    [IO.File]::WriteAllText("$CD_DIR\gitea-admin.cfg", "user = `"gitea-admin:$P`"`n")
    Remove-Variable P
    vks_body @{ name = 'app'; private = $false; default_branch = 'main' }
    "repository app: $(vks_hc (vks_api -d "@$CD_DIR\body.json" "https://$GH/api/v1/user/repos"))"
    foreach ($F in $FILES.Keys) {
      vks_body @{ content = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes($FILES[$F])); message = "add $F"; branch = 'main' }
      "  ${F}: $(vks_hc (vks_api -d "@$CD_DIR\body.json" "https://$GH/api/v1/repos/gitea-admin/app/contents/$F"))"
    }
  } finally {
    Remove-Item -Force -ErrorAction SilentlyContinue "$CD_DIR\gitea-admin.cfg", "$CD_DIR\body.json"
  }
}
Remove-Variable -ErrorAction SilentlyContinue GITEA_PASSWORD
```

</details>

**Expect:** `repository app: 201` and three `201` lines (`409` and three `422` lines when run again).

**If not:**
- `FAILED: … could not be made private` (Windows): the error from icacls above it says
  why; type the password again before you run this again.
- a `curl:` line that names a proxy, CONNECT or SOCKS, or `curl: (6)`, `curl: (7)` or `curl: (28)`, and a
  proxy is in the way: this block reads no `.curlrc` (Windows: `_curlrc`), so its `proxy` and `noproxy` lines
  are ignored. A proxy set only there: in a new terminal, run
  `export HTTPS_PROXY=http://<proxy>:<port> https_proxy=http://<proxy>:<port>` (Windows:
  `$env:HTTPS_PROXY='http://<proxy>:<port>'`), run both blocks there (the password line first), then close
  that terminal. A proxy set in this terminal that your `.curlrc` alone exempted Gitea from: run
  `export NO_PROXY="<gitea-host>,${NO_PROXY:-$no_proxy}" no_proxy="<gitea-host>,${no_proxy:-$NO_PROXY}"`
  (Windows: `$env:NO_PROXY="<gitea-host>,$env:NO_PROXY"`), where `<gitea-host>` is the address you set in
  `GITEA_ADDRESS` at the top of the second block, and run both blocks again. A proxy that needs a login or its
  own CA: run it from a machine that reaches Gitea directly. On Windows with an IP address in `GITEA_ADDRESS`,
  the block reaches Gitea as `gitea-https.gitea.svc`, a name only this machine resolves: through an HTTP
  proxy, run it from a machine that reaches Gitea directly; through a SOCKS5 proxy, use
  `socks5://<proxy>:<port>` (not `socks5h://`) in place of `http://<proxy>:<port>`; and use
  `gitea-https.gitea.svc` in place of `<gitea-host>`.

Run this for each build, after you changed the app in Gitea and raised the number in `VERSION` (a
version can be pushed to Nexus only once). It runs the Task once (a TaskRun) on the repository `app`,
waits up to 10 minutes, and prints the result and the pushed version. Within a few minutes Octopus's
trigger creates a release with that version and deploys it to `dev` (step 9 from 2. on). Set
`VKS_CLUSTER` and `NEXUS_REGISTRY` as above and `NEXUS_REPO` as in NEXUS.md.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-gitea-cluster"
NEXUS_REGISTRY="192.168.10.50"
NEXUS_REPO="apps"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"

kc() { kubectl --kubeconfig "$VKS_KUBECONFIG" -n cd-octopus-ci "$@"; }
if TR="$(printf 'apiVersion: tekton.dev/v1\nkind: TaskRun\nmetadata: {generateName: build-test-web-apps-}\nspec:\n  serviceAccountName: build\n  taskRef: {name: build-test-web-apps}\n  params:\n    - {name: app-url, value: "http://gitea-http.gitea.svc:3000/gitea-admin/app.git"}\n    - {name: registry, value: "%s"}\n    - {name: repo, value: "%s"}\n' "$NEXUS_REGISTRY" "$NEXUS_REPO" | kc create -o name -f -)"; then
  echo "started $TR"
  for i in $(seq 60); do
    ST="$(kc get "$TR" -o jsonpath='{.status.conditions[0].status}')"
    if [ "$ST" = True ] || [ "$ST" = False ]; then break; fi
    sleep 10
  done
  kc get "$TR" -o jsonpath='{.status.conditions[0].reason}: {.status.conditions[0].message}{"\n"}'
  if [ "$ST" != True ] && [ "$ST" != False ]; then
    echo "STILL RUNNING after 10 minutes: run kubectl --kubeconfig $VKS_KUBECONFIG -n cd-octopus-ci get $TR later"
  elif [ "$ST" = True ]; then
    kc get "$TR" -o jsonpath='pushed version {.status.results[?(@.name=="version")].value} {.status.results[?(@.name=="digest")].value}{"\n"}'
  else
    echo "FAILED: nothing pushed; the last lines of the build:"
    kc logs -l "tekton.dev/taskRun=${TR#*/}" -c step-kaniko --tail=2
  fi
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-gitea-cluster"
$NEXUS_REGISTRY = "192.168.10.50"
$NEXUS_REPO = "apps"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"

$KC = '--kubeconfig', $VKS_KUBECONFIG, '-n', 'cd-octopus-ci'
$global:LASTEXITCODE = $null
$TR = "apiVersion: tekton.dev/v1`nkind: TaskRun`nmetadata: {generateName: build-test-web-apps-}`nspec:`n  serviceAccountName: build`n  taskRef: {name: build-test-web-apps}`n  params:`n    - {name: app-url, value: `"http://gitea-http.gitea.svc:3000/gitea-admin/app.git`"}`n    - {name: registry, value: `"$NEXUS_REGISTRY`"}`n    - {name: repo, value: `"$NEXUS_REPO`"}`n" | kubectl @KC create -o name -f -
if ($LASTEXITCODE -eq 0 -and $TR) {
  $TR = "$TR".Trim()
  "started $TR"
  $ST = ''
  foreach ($i in 1..60) {
    $ST = kubectl @KC get $TR -o 'jsonpath={.status.conditions[0].status}'
    if ($ST -eq 'True' -or $ST -eq 'False') { break }
    Start-Sleep 10
  }
  $J = $null
  try { $J = kubectl @KC get $TR -o json | Out-String | ConvertFrom-Json -ErrorAction Stop } catch { }
  "$($J.status.conditions[0].reason): $($J.status.conditions[0].message)"
  if ($ST -eq 'True') {
    $R = @{}; foreach ($x in $J.status.results) { $R[$x.name] = $x.value }
    "pushed version $($R['version']) $($R['digest'])"
  } else {
    "FAILED: nothing pushed; the last lines of the build:"
    kubectl @KC logs -l "tekton.dev/taskRun=$($TR.Split('/')[-1])" -c step-kaniko --tail=2
  }
}
```

</details>

**Expect:** `started taskrun.tekton.dev/build-test-web-apps-…`, then `Succeeded: All Steps have
completed executing` and `pushed version <VERSION> sha256:…` (about half a minute). A few minutes
later `dev` shows the new version (step 5's check block).

**If not:**
- `StepFailed: "step-kaniko" exited with code 1`, `FAILED: nothing pushed`, and a line with
  `REDEPLOY_DISABLED: … cannot be updated as asset already exists`: this version is in Nexus already;
  raise `VERSION` in Gitea and run again.
- … with `x509` or `UNAUTHORIZED`: Nexus's CA or the push user's password in the first part is wrong;
  run it again.

## 12. Rotate the tokens (optional)

Step 6's token ends after 90 days; when it ends, Octopus no longer sees ArgoCD's Applications. Do
this before then, or when a token may have leaked.

1. Run step 6 again: it makes a new token and saves it in place of the old file.
2. Run the block below. It gives the gateway the new token (the Secret `gw-project-tokens` in Octopus's
   cluster) and restarts the gateway, then signs in to ArgoCD as `admin`, deletes every token of the
   role `octopus` except the one in your token file, and signs out. You get the gateway on the new
   token and the old ones refused at once. It deletes nothing if it cannot read the role's tokens, or if
   the gateway's log does not show the new token `ok`.
   Set `VKS_CLUSTER` to Octopus's cluster and `ARGOCD_NAMESPACE` to ArgoCD's vSphere Namespace.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-octopus-cluster"
ARGOCD_NAMESPACE="my-namespace"
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
VKS_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
CD_DIR="$HOME/.config/vks-guides/cd-octopus"
NS="octopus-argocd-gateway"

vks_k() { kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" "$@"; }
vks_kc() { kubectl --kubeconfig "$VKS_KUBECONFIG" -n "$NS" "$@"; }
TD=""
IP="$(vks_k get argocd argocd-1 -o jsonpath='{.status.externalIP}')"
if ! command -v jq >/dev/null 2>&1; then echo "MISSING: jq (PREREQS.md)"
elif [ -z "$IP" ] || [ ! -s "$CD_DIR/argocd-project.token" ] || [ ! -s "$CD_DIR/argocd-server.pem" ]; then
  echo "FAILED: no ArgoCD address, or no token or certificate from step 6 in $CD_DIR"
elif vks_kc create secret generic gw-project-tokens --from-file=PROJECT_AUTH_TOKEN_test-web-apps="$CD_DIR/argocd-project.token" --dry-run=client -o yaml | vks_kc apply -f - \
     && vks_kc rollout restart deployment/octopus-argocd-gateway && vks_kc rollout status deployment/octopus-argocd-gateway --timeout=3m; then
  sleep 20; LOG="$(vks_kc logs deployment/octopus-argocd-gateway)" || LOG=FAILED
  L="$(printf '%s\n' "$LOG" | grep 'token status' | tail -1)"
  if [ -n "$L" ]; then printf '%s\n' "$L" | cut -c1-200; fi
  vks_argocd_api() { SSLKEYLOGFILE= command curl -q -sS --resolve "argocd-server:443:$IP" --cacert "$CD_DIR/argocd-server.pem" --connect-timeout 20 --max-time 60 -H 'Content-Type: application/json' "$@"; }
  if [ "$LOG" = FAILED ]; then
    echo "FAILED: cannot read the gateway's log (see the error above); the old tokens were kept"
  elif [ -z "$L" ]; then
    echo "FAILED: no token status line in the gateway's log yet; the old tokens were kept, run this again"
  elif ! printf '%s\n' "$L" | grep -q '"status":"ok"'; then
    echo "FAILED: the gateway's token status is not ok; the old tokens were kept"
  elif ! J="$(vks_k get appproject test-web-apps -o json)"; then
    echo "FAILED: cannot read the project's tokens; nothing deleted"
  else
    KEEP="$(jq -Rr 'split(".")[1] | gsub("-"; "+") | gsub("_"; "/") | @base64d | fromjson | .jti // empty' "$CD_DIR/argocd-project.token" 2>/dev/null)"
    T="$(printf '%s' "$J" | jq -r --arg k "$KEEP" '.status.jwtTokensByRole.octopus.items[]? | select(.id != $k) | "\(.iat) \(.id // "")"')"
    if [ -z "$KEEP" ]; then
      echo "FAILED: cannot read the id of the token in $CD_DIR; nothing deleted"
    elif [ -z "$T" ]; then
      echo "old tokens: none"
    elif ! TD="$(umask 077 && mktemp -d)"; then
      echo "FAILED: no temporary folder (see the error above); nothing deleted"
    elif ! B="$(vks_k get secret argocd-initial-admin-secret -o jsonpath='{.data.password}')" || [ -z "$B" ]; then
      echo "FAILED: cannot read ArgoCD's first admin password (a kubectl error above, if any, says why); nothing deleted"
    else
      vks_argocd_auth() { printf 'header = "Authorization: Bearer %s"\n' "$1"; }
      vks_code() { LC_ALL=C sed -n 's|^HTTP/[^ ]* \([0-9][0-9][0-9]\).*|\1|p' "$TD/h" 2>/dev/null | tail -n 1; rm -f "$TD/h"; }
      vks_esc() { printf '%s' "$1" | sed 's/\\/\\\\/g; s/"/\\"/g'; }
      vks_holds() { [ -n "$2" ] || return 1; case "$1" in *"$2"*|*"$(vks_esc "$2")"*) return 0 ;; esac; return 1; }
      vks_why() {
        W="$(printf '%s\n' "$2" | jq -r '.message // .error // empty' 2>/dev/null)"
        if vks_holds "$W" "$3"; then W="(withheld: it quotes the password)"; fi
        if [ -z "$1" ]; then printf 'no answer from ArgoCD (see the error above)\n'; else printf 'HTTP %s: %s\n' "$1" "${W:-no reason given}"; fi
      }
      S="$(printf '%s' "$B" | base64 -d | jq -Rs '{username:"admin",password:.}' \
        | vks_argocd_api -D "$TD/h" --suppress-connect-headers --data-binary @- https://argocd-server/api/v1/session)"
      C="$(vks_code)"
      AT="$(printf '%s\n' "$S" | jq -r '.token // empty' 2>/dev/null)"
      if [ -z "$AT" ]; then
        printf 'FAILED: ArgoCD did not sign admin in: %s; nothing deleted\n' "$(vks_why "$C" "$S" "$(printf '%s' "$B" | base64 -d)")"
      else
        B=""
        printf '%s\n' "$T" | while read -r IAT ID; do
          D="$(vks_argocd_auth "$AT" | vks_argocd_api -K - -X DELETE -D "$TD/h" --suppress-connect-headers "https://argocd-server/api/v1/projects/test-web-apps/roles/octopus/token/$IAT?id=$ID")"
          C="$(vks_code)"
          case "$C" in
            2??) echo "deleted old token $ID (issued $IAT)" ;;
            *) printf 'FAILED: old token %s not deleted: %s\n' "$ID" "$(vks_why "$C" "$D")" ;;
          esac
        done
        vks_argocd_auth "$AT" | vks_argocd_api -f -K - -X DELETE -o /dev/null https://argocd-server/api/v1/session || echo "NOTE: ArgoCD sign-out failed (the session ends by itself)"
        AT=""
      fi
      S=""; B=""
      unset -f vks_argocd_auth vks_code vks_esc vks_holds vks_why
    fi
  fi
  unset -f vks_argocd_api
else
  echo "FAILED: the gateway did not restart with the new token (see the error above)"
fi
if [ -n "$TD" ]; then rm -rf "$TD"; fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-octopus-cluster"
$ARGOCD_NAMESPACE = "my-namespace"
$SUPERVISOR_CONTEXT = "supervisor"
$SUPERVISOR_KUBECONFIG = "$HOME\.kube\${SUPERVISOR_CONTEXT}.kubeconfig"
$VKS_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$CD_DIR = "$HOME\.config\vks-guides\cd-octopus"
$NS = "octopus-argocd-gateway"

$KS = '--kubeconfig', $SUPERVISOR_KUBECONFIG, '-n', $ARGOCD_NAMESPACE
$KC = '--kubeconfig', $VKS_KUBECONFIG, '-n', $NS
$TF = "$CD_DIR\argocd-project.token"; $PEM = "$CD_DIR\argocd-server.pem"
$IP = kubectl @KS get argocd argocd-1 -o 'jsonpath={.status.externalIP}'
$OK = $false
if (-not $IP -or -not (Test-Path $TF) -or (Get-Item $TF).Length -eq 0 -or -not (Test-Path $PEM) -or (Get-Item $PEM).Length -eq 0) {
  "FAILED: no ArgoCD address, or no token or certificate from step 6 in $CD_DIR"
} else {
  $global:LASTEXITCODE = $null
  kubectl @KC create secret generic gw-project-tokens "--from-file=PROJECT_AUTH_TOKEN_test-web-apps=$TF" --dry-run=client -o yaml | kubectl @KC apply -f -
  if ($LASTEXITCODE -eq 0) { kubectl @KC rollout restart deployment/octopus-argocd-gateway }
  if ($LASTEXITCODE -eq 0) { kubectl @KC rollout status deployment/octopus-argocd-gateway --timeout=3m }
  $OK = ($LASTEXITCODE -eq 0)
  if (-not $OK) { "FAILED: the gateway did not restart with the new token (see the error above)" }
}
if ($OK) {
  Start-Sleep 20
  $global:LASTEXITCODE = $null
  $LOG = kubectl @KC logs deployment/octopus-argocd-gateway
  $LR = $LASTEXITCODE
  $L = "$($LOG | Select-String -CaseSensitive -SimpleMatch 'token status' | Select-Object -Last 1 | ForEach-Object { $_.Line })"
  if ($L) { $L.Substring(0, [Math]::Min(200, $L.Length)) }
  $AC = '-sS', '--ssl-no-revoke', '--resolve', "argocd-server:443:$IP", '--cacert', $PEM, '--connect-timeout', '20', '--max-time', '60', '-H', 'Content-Type: application/json'
  $global:LASTEXITCODE = $null
  $RAW = kubectl @KS get appproject test-web-apps -o json | Out-String
  $J = $null
  if ($LASTEXITCODE -eq 0) { try { $J = $RAW | ConvertFrom-Json -ErrorAction Stop } catch { $J = $null } }
  if ($LR -ne 0) {
    "FAILED: cannot read the gateway's log (see the error above); the old tokens were kept"
  } elseif (-not $L) {
    "FAILED: no token status line in the gateway's log yet; the old tokens were kept, run this again"
  } elseif (-not $L.Contains('"status":"ok"')) {
    "FAILED: the gateway's token status is not ok; the old tokens were kept"
  } elseif (-not $J) {
    "FAILED: cannot read the project's tokens; nothing deleted"
  } else {
    $KEEP = ''
    try {
      $B = ([IO.File]::ReadAllText($TF).Split('.')[1]).Replace('-', '+').Replace('_', '/')
      $B += '=' * ((4 - $B.Length % 4) % 4)
      $KEEP = "$(([Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($B)) | ConvertFrom-Json -ErrorAction Stop).jti)"
    } catch { $KEEP = '' }
    $T = @(foreach ($I in @($J.status.jwtTokensByRole.octopus.items)) { if ($I -and "$($I.id)" -ne $KEEP) { $I } })
    if (-not $KEEP) {
      "FAILED: cannot read the id of the token in $CD_DIR; nothing deleted"
    } elseif ($T.Count -eq 0) {
      "old tokens: none"
    } else {
      function vks_code {
        $h = ''; if (Test-Path "$CD_DIR\answer.h") { $h = [IO.File]::ReadAllText("$CD_DIR\answer.h"); Remove-Item -Force "$CD_DIR\answer.h" }
        if ($h -match '(?ms).*^HTTP/\S+ (\d{3})') { $Matches[1] } else { '' }
      }
      function vks_esc($s) { "$s".Replace('\', '\\').Replace('"', '\"') }
      function vks_holds($t, $s) { $s -and ($t.Contains("$s") -or $t.Contains((vks_esc $s))) }
      function vks_json($t) { try { $t | ConvertFrom-Json -ErrorAction Stop } catch { $null } }
      function vks_why($c, $t, $s) {
        $r = vks_json $t
        $w = "$(if ($r.message) { $r.message } else { $r.error })"
        if (vks_holds $w $s) { $w = '(withheld: it quotes the password)' }
        if (-not $c) { 'no answer from ArgoCD (see the error above)' } elseif ($w) { "HTTP ${c}: $w" } else { "HTTP ${c}: no reason given" }
      }
      Remove-Item -Force -ErrorAction SilentlyContinue "$CD_DIR\answer.h"
      try {
        $global:LASTEXITCODE = $null
        $PB = kubectl @KS get secret argocd-initial-admin-secret -o 'jsonpath={.data.password}'
        if ($LASTEXITCODE -ne 0 -or -not $PB) { throw "cannot read ArgoCD's first admin password (a kubectl error above, if any, says why); nothing deleted" }
        $P = [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String("$PB"))
        [IO.File]::WriteAllText("$CD_DIR\login.json", (@{ username = 'admin'; password = $P } | ConvertTo-Json -Compress))
        $S = curl.exe -q @AC -D "$CD_DIR\answer.h" --suppress-connect-headers --data-binary "@$CD_DIR\login.json" https://argocd-server/api/v1/session | Out-String
        $C = vks_code
        Remove-Item -Force "$CD_DIR\login.json"
        $AT = "$((vks_json $S).token)"
        if (-not $AT) { throw "ArgoCD did not sign admin in: $(vks_why $C $S $P); nothing deleted" }
        [IO.File]::WriteAllText("$CD_DIR\admin.cfg", "header = `"Authorization: Bearer $AT`"`n")
        foreach ($I in $T) {
          $IAT = "$($I.iat)"; $ID = "$($I.id)"
          $D = curl.exe -q @AC -K "$CD_DIR\admin.cfg" -X DELETE -D "$CD_DIR\answer.h" --suppress-connect-headers "https://argocd-server/api/v1/projects/test-web-apps/roles/octopus/token/${IAT}?id=${ID}" | Out-String
          $C = vks_code
          if ($C -like '2*') { "deleted old token $ID (issued $IAT)" } else { "FAILED: old token $ID not deleted: $(vks_why $C $D)" }
        }
        $global:LASTEXITCODE = $null
        curl.exe -q @AC -f -K "$CD_DIR\admin.cfg" -X DELETE -o NUL https://argocd-server/api/v1/session
        if ($LASTEXITCODE -ne 0) { "NOTE: ArgoCD sign-out failed (the session ends by itself)" }
      } catch {
        "FAILED: $($_.Exception.Message)"
      } finally {
        Remove-Item -Force -ErrorAction SilentlyContinue "$CD_DIR\login.json", "$CD_DIR\admin.cfg", "$CD_DIR\answer.h"
        $PB = $null; $P = $null; $S = $null; $AT = $null
      }
    }
  }
}
```

</details>

**Expect:** `deployment.apps/octopus-argocd-gateway restarted`, `successfully rolled out`, a log line with
`"Argo CD authentication token status"`, the new `"expires_at"` (90 days from now) and `"status":"ok"`, then one `deleted
old token …` line per older token (`old tokens: none` when there was none).

**If not:**
- `FAILED: no token status line in the gateway's log yet`: the gateway has not checked the token yet; run
  this block again.
- A log line with `"status"` other than `ok`, and `FAILED: the gateway's token status is not ok`: the token
  in the file does not work; run step 6 again, then this block.
- `FAILED: ArgoCD did not sign admin in: <reason>; nothing deleted` or `FAILED: cannot read ArgoCD's
  first admin password …; nothing deleted`: as in step 6's **If not**; the gateway already uses the
  new token, and the old ones still work until you run this again.
- `FAILED: old token … not deleted: <reason>`: that token still works; act on ArgoCD's reason (`no answer
  from ArgoCD`: the `curl:` line above it says why), then run this block again.
- `FAILED: no temporary folder`: the `mktemp` error above says why; fix it and run this again.
- `FAILED: no ArgoCD address, or no token or certificate from step 6`: the kubectl error above, if any,
  says why; else run step 6 first.
- `FAILED: the gateway did not restart with the new token`, `FAILED: cannot read the gateway's log` or
  `FAILED: cannot read the project's tokens`: the kubectl error above says why (often `VKS_CLUSTER` or
  `ARGOCD_NAMESPACE` is not the right one, or the Supervisor login ended); fix it and run this again.
- `FAILED: cannot read the id of the token in …`: the token file is not one step 6 saved; run step 6
  again, then this block.
- a `curl:` line that names a proxy, CONNECT or SOCKS, or `curl: (6)`, `curl: (7)` or `curl: (28)`, and a
  proxy is in the way: this block reaches ArgoCD as `argocd-server`, a name only this machine resolves, and
  reads no `.curlrc` (Windows: `_curlrc`), so its `proxy` and `noproxy` lines are ignored. Through an HTTP
  proxy: run it from a machine that reaches ArgoCD directly. Through a SOCKS5 proxy: in a new terminal, run
  `export HTTPS_PROXY=socks5://<proxy>:<port> https_proxy=socks5://<proxy>:<port>` and
  `export NO_PROXY=<vks-api-host>,<supervisor-host> no_proxy=<vks-api-host>,<supervisor-host>` (Windows:
  `$env:HTTPS_PROXY='socks5://<proxy>:<port>'; $env:NO_PROXY='<vks-api-host>,<supervisor-host>'`), where
  `<vks-api-host>` and `<supervisor-host>` are the hosts in the `server:` lines of your VKS cluster's and your
  Supervisor's kubeconfig files, run this block there, then close that terminal; `socks5h://` does not work.
  With a proxy set in this terminal while this machine reaches ArgoCD directly: run
  `export NO_PROXY="argocd-server,${NO_PROXY:-$no_proxy}" no_proxy="argocd-server,${no_proxy:-$NO_PROXY}"`
  (Windows: `$env:NO_PROXY="argocd-server,$env:NO_PROXY"`), with the name, not ArgoCD's address, and run this
  block again.

To change the Gitea token of `octopus` (it does not end): delete
`~/.config/vks-guides/cd-octopus/gitea-octopus.token`, run step 3 again (it makes a new one), put it into
the Git credential `gitea-deploy` (step 8), and deploy to `dev` once to check it.

### Gitea got a new CA or address

After Gitea was installed again ([GITEA.md step 9](GITEA.md#9-uninstall-optional)) or its HTTPS address
changed, give the new CA and address to both sides:

1. Run [Over HTTPS, for pushes and tokens](GITEA.md#over-https-for-pushes-and-tokens) 2. to 4. again
   (a new `~/gitea-ca.pem`); 4. checks out only once nginx serves the new certificate, about 6 minutes
   after 2. If Gitea was installed again, its repositories and users are gone: delete
   `gitea-octopus.token` and `gitea-argocd.token` in `~/.config/vks-guides/cd-octopus`, run step 3 (new
   users and tokens), and step 11's second part (the app's repository in Gitea) if you use it.
2. Run step 5 again with the new `GITEA_ADDRESS`: it adds the new CA to ArgoCD and points the project and
   the Applications at the new address. Then run step 5's check block and do its **If not:** Hard Refresh
   for an Application that shows `Unknown`.
3. In the Git credential `gitea-deploy` (step 8) change the allowed repository to the new address, and
   after a new install put in the new `gitea-octopus.token`. If the CA changed (a new install), run the
   CA line of step 8 again and give the file to Octopus with OCTOPUS.md step 11, then restart Octopus as
   that step's **If not:** says.
4. After a new install, `deploy` holds `1.0.0` for all three environments, and ArgoCD runs that in each,
   `prod` too. Deploy each environment's current release again from Octopus (step 10); `prod` waits for
   its approval.

## 13. Clean up (optional)

Do this when you no longer need the example. It removes only what this guide made; Octopus, Nexus,
Gitea, ArgoCD and the clusters stay.

1. In Octopus: **Projects** → `test-web-apps` → **Settings** → the menu (⋮) → **Delete**; then
   **Infrastructure** → **Argo CD Instances** → `<VKS_CLUSTER>-argocd` → the menu → **Delete** (the
   gateway stops reporting); then **Manage** → **Git Credentials** → `gitea-deploy` → **Delete**.
2. Run the block below. On the Supervisor it deletes the three Applications, which deletes the app in
   the three namespaces, and waits until they are gone; then the project `test-web-apps`, ArgoCD's login
   for `deploy` and Gitea's CA in ArgoCD. In the app's cluster it deletes the three namespaces; in
   Octopus's cluster it uninstalls the gateway and deletes its namespace. It stops before deleting
   anything else if an Application is still there, and before anything at all if it cannot find the
   project. It keeps Gitea's CA in ArgoCD while another Application or repository login still uses
   Gitea's address. Step 11's namespace `cd-octopus-ci` in Gitea's cluster goes too. Run again, it
   stops at the missing project. Set the values as in steps 3, 5 and 7.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
ARGOCD_NAMESPACE="my-namespace"
VKS_CLUSTER="my-app-cluster"
OCTOPUS_CLUSTER="my-octopus-cluster"
GITEA_CLUSTER="my-gitea-cluster"
GITEA_ADDRESS="192.168.10.60"

K() { kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$ARGOCD_NAMESPACE" "$@"; }
if ! command -v jq >/dev/null 2>&1; then echo "MISSING: jq (PREREQS.md)"
elif ! K get appproject test-web-apps -o name; then
  echo "FAILED: no project test-web-apps in $ARGOCD_NAMESPACE (wrong ARGOCD_NAMESPACE, or already removed); nothing deleted"
else
  for E in dev test prod; do K delete applications.argoproj.io "test-web-apps-$E" --ignore-not-found --wait=false; done
  N=""
  for i in $(seq 60); do
    if ! N="$(K get applications.argoproj.io test-web-apps-dev test-web-apps-test test-web-apps-prod --ignore-not-found -o name)"; then N="FAILED"; break; fi
    [ -z "$N" ] && break
    sleep 5
  done
  if [ -n "$N" ]; then
    echo "FAILED: Applications not gone after 5 minutes ($N); nothing else deleted"
  else
    K delete appproject test-web-apps --ignore-not-found
    K delete secret repo-gitea-deploy --ignore-not-found
    if ! A="$(K get applications.argoproj.io -o json)" || ! S="$(K get secrets -l 'argocd.argoproj.io/secret-type in (repository,repo-creds)' -o json)" \
       || ! C="$(K get configmap argocd-tls-certs-cm -o json)"; then
      echo "FAILED: cannot read ArgoCD's Applications, repositories or CAs; Gitea's CA in ArgoCD is kept"
    elif U="$( { printf '%s' "$A" | jq -r '.items[].spec | (.source.repoURL?, .sources[]?.repoURL?) | values'; printf '%s' "$S" | jq -r '.items[].data.url // empty | @base64d'; } \
              | grep -F -e "https://$GITEA_ADDRESS/" -e "https://$GITEA_ADDRESS:" )"; then
      echo "kept Gitea's CA in ArgoCD: still used by $U"
    elif printf '%s' "$C" | jq -e --arg k "$GITEA_ADDRESS" '.data[$k]' >/dev/null; then
      K patch configmap argocd-tls-certs-cm --type json -p "[{\"op\":\"remove\",\"path\":\"/data/$GITEA_ADDRESS\"}]"
    else
      echo "Gitea's CA in ArgoCD: already gone"
    fi
    for E in dev test prod; do kubectl --kubeconfig "$HOME/.kube/${VKS_CLUSTER}.kubeconfig" delete namespace "test-web-apps-$E" --ignore-not-found; done
    helm uninstall gw --kubeconfig "$HOME/.kube/${OCTOPUS_CLUSTER}.kubeconfig" -n octopus-argocd-gateway --ignore-not-found
    kubectl --kubeconfig "$HOME/.kube/${OCTOPUS_CLUSTER}.kubeconfig" delete namespace octopus-argocd-gateway --ignore-not-found
    kubectl --kubeconfig "$HOME/.kube/${GITEA_CLUSTER}.kubeconfig" delete namespace cd-octopus-ci --ignore-not-found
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
$VKS_CLUSTER = "my-app-cluster"
$OCTOPUS_CLUSTER = "my-octopus-cluster"
$GITEA_CLUSTER = "my-gitea-cluster"
$GITEA_ADDRESS = "192.168.10.60"

$KS = '--kubeconfig', $SUPERVISOR_KUBECONFIG, '-n', $ARGOCD_NAMESPACE
function kj { $global:LASTEXITCODE = $null; $R = kubectl @KS get @args -o json | Out-String; if ($LASTEXITCODE -ne 0) { return $null }; try { $R | ConvertFrom-Json -ErrorAction Stop } catch { $null } }
$global:LASTEXITCODE = $null
kubectl @KS get appproject test-web-apps -o name
if ($LASTEXITCODE -ne 0) {
  "FAILED: no project test-web-apps in $ARGOCD_NAMESPACE (wrong ARGOCD_NAMESPACE, or already removed); nothing deleted"
} else {
  foreach ($E in 'dev', 'test', 'prod') { kubectl @KS delete applications.argoproj.io "test-web-apps-$E" --ignore-not-found --wait=false }
  $N = ''
  foreach ($i in 1..60) {
    $global:LASTEXITCODE = $null
    $N = "$(kubectl @KS get applications.argoproj.io test-web-apps-dev test-web-apps-test test-web-apps-prod --ignore-not-found -o name)".Trim()
    if ($LASTEXITCODE -ne 0) { $N = 'FAILED'; break }
    if (-not $N) { break }
    Start-Sleep 5
  }
  if ($N) {
    "FAILED: Applications not gone after 5 minutes ($N); nothing else deleted"
  } else {
    kubectl @KS delete appproject test-web-apps --ignore-not-found
    kubectl @KS delete secret repo-gitea-deploy --ignore-not-found
    $A = kj 'applications.argoproj.io'
    $S = kj 'secrets' '-l' 'argocd.argoproj.io/secret-type in (repository,repo-creds)'
    $C = kj 'configmap' 'argocd-tls-certs-cm'
    if (-not $A -or -not $S -or -not $C) {
      "FAILED: cannot read ArgoCD's Applications, repositories or CAs; Gitea's CA in ArgoCD is kept"
    } else {
      $URLS = @(@($A.items) | ForEach-Object { $_.spec.source.repoURL; @($_.spec.sources) | ForEach-Object { $_.repoURL } }) + @(@($S.items) | ForEach-Object { if ($_.data.url) { [Text.Encoding]::UTF8.GetString([Convert]::FromBase64String($_.data.url)) } })
      $U = @($URLS | Where-Object { $_ -and ($_.StartsWith("https://$GITEA_ADDRESS/") -or $_.StartsWith("https://${GITEA_ADDRESS}:")) })
      if ($U.Count -gt 0) {
        "kept Gitea's CA in ArgoCD: still used by $($U -join ' ')"
      } elseif ($C.data -and @($C.data.PSObject.Properties.Name) -contains $GITEA_ADDRESS) {
        $PF = [IO.Path]::GetTempFileName()
        [IO.File]::WriteAllText($PF, (ConvertTo-Json -Compress -InputObject @(@{ op = 'remove'; path = "/data/$GITEA_ADDRESS" })))
        kubectl @KS patch configmap argocd-tls-certs-cm --type json --patch-file $PF
        Remove-Item -Force $PF
      } else {
        "Gitea's CA in ArgoCD: already gone"
      }
    }
    foreach ($E in 'dev', 'test', 'prod') { kubectl --kubeconfig "$HOME\.kube\${VKS_CLUSTER}.kubeconfig" delete namespace "test-web-apps-$E" --ignore-not-found }
    helm uninstall gw --kubeconfig "$HOME\.kube\${OCTOPUS_CLUSTER}.kubeconfig" -n octopus-argocd-gateway --ignore-not-found
    kubectl --kubeconfig "$HOME\.kube\${OCTOPUS_CLUSTER}.kubeconfig" delete namespace octopus-argocd-gateway --ignore-not-found
    kubectl --kubeconfig "$HOME\.kube\${GITEA_CLUSTER}.kubeconfig" delete namespace cd-octopus-ci --ignore-not-found
  }
}
```

</details>

**Expect:** `appproject.argoproj.io/test-web-apps`, then `… deleted` lines for the three Applications,
the project and `repo-gitea-deploy`, `configmap/argocd-tls-certs-cm patched`, the three namespaces
`deleted`, `release "gw" uninstalled`, and the namespaces `octopus-argocd-gateway` and `cd-octopus-ci`
`deleted`. Run again: `appprojects.argoproj.io "test-web-apps" not found` and `FAILED: no project
test-web-apps … nothing deleted`.

**If not:**
- `FAILED: no project test-web-apps` on the first run: `ARGOCD_NAMESPACE` is not ArgoCD's vSphere
  Namespace; nothing was deleted.
- `kept Gitea's CA in ArgoCD: still used by …`: another Application or repository login still uses
  Gitea; the CA stays until that one is gone.
- `FAILED: no project test-web-apps` on a run after one that stopped part-way (the project is already
  deleted): run the block's lines that set the values, then its last four commands alone, from the one
  that deletes the namespaces `test-web-apps-<env>`.
- After the line about Gitea's CA in ArgoCD the block prints `… i/o timeout` every 30 seconds (about 3
  minutes per command) or `kubernetes cluster unreachable`: this machine does not reach one of the
  clusters; the Supervisor's part is done. If you deleted that cluster already, what the block would delete
  there went with it: stop the block (Ctrl+C), run its lines that set the values, then those of its last
  four commands whose cluster still exists. Otherwise make this machine reach it, then run the block's last
  four commands as above.

3. In Gitea, if you no longer need them: delete the repository `deploy` (its **Settings** → **Danger
   Zone**), step 11's repository `app`, and the users `octopus` and `argocd` (**Site Administration** →
   **User Accounts**), and delete `~/.config/vks-guides/cd-octopus` and `~/octopus-extra-cas.pem`.

## References

- Octopus: [Argo CD in Octopus](https://octopus.com/docs/argo-cd)
