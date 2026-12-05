# Give an identity provider group access to VKS clusters, through the Supervisor

Pick this when people are in your organization's identity provider and have no vCenter account.
Once the vCenter administrator has registered an external OpenID Connect (OIDC) identity provider
on the Supervisor (for Keycloak, the example in this guide: [KEYCLOAK-VKS.md step 11](KEYCLOAK-VKS.md#11-register-keycloak-with-the-supervisor-optional)),
people in one of its groups sign in to the VKS clusters in a browser with their identity provider
account.

One Supervisor takes one identity provider, for all its VKS clusters. The cluster knows the person
as `<prefix>:<user>` and their groups as `<prefix>:<group>`; the prefix is set when the provider is
registered.

First, the identity provider's administrator makes the group, adds the people, and sends the
group's name to the vCenter administrator and the cluster administrator. The provider must send
group names without a leading `/`, or the cluster sees `<prefix>:/<group>` (in Keycloak: the group
mapper of the client `supervisor`,
[KEYCLOAK-VKS.md step 11.2](KEYCLOAK-VKS.md#112-make-the-client-keycloak-administrator), with
**Full group path** off).

For the other ways to give access (a person's own vCenter SSO account, a ServiceAccount token, a
personal certificate), see [Give people and tools access to a VKS cluster](ADMIN-GRANT-ACCESS.md).

The steps:

1. [Read the provider name and prefix](#1-read-the-provider-name-and-prefix-vcenter-administrator) (vCenter administrator)
2. [Give the group a role on the vSphere Namespace](#2-give-the-group-a-role-on-the-vsphere-namespace-vcenter-administrator) (vCenter administrator)
3. [Give the group rights inside the VKS cluster](#3-give-the-group-rights-inside-the-vks-cluster-cluster-administrator) (cluster administrator)
4. [Make the group's kubeconfig and hand it over](#4-make-the-groups-kubeconfig-and-hand-it-over-cluster-administrator) (cluster administrator)
5. [Log in](USER-IDP-LOGIN.md#3-sign-in-through-the-supervisor) (the person, in its own guide)
6. [Log out](USER-IDP-LOGIN.md#4-log-out-part-a) (the person, in its own guide)
7. [Take one person's access away](#7-take-one-persons-access-away-identity-providers-administrator) (identity provider's administrator)
8. [Take the group's access away](#8-take-the-groups-access-away-cluster-administrator-vcenter-administrator) (cluster administrator, vCenter administrator)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/access/way-idp-group-dark.svg">
  <img src="img/access/way-idp-group-light.svg" width="1200" alt="A group from an identity provider, through the Supervisor: the identity provider&#x27;s administrator makes the group, the vCenter administrator gives it a role on the vSphere Namespace, and the cluster administrator gives it rights in one namespace inside the VKS cluster and makes one file with no secret for the whole group, with which people sign in in a browser with their own account. One person loses access when the identity provider&#x27;s administrator disables them or ends their sessions, and a credential the cluster already gave them keeps working until it expires; the group loses it when the cluster administrator deletes its binding and the vCenter administrator removes its role.">
</picture>

## Prerequisites

- the identity provider registered on the Supervisor (for Keycloak:
  [KEYCLOAK-VKS.md step 11](KEYCLOAK-VKS.md#11-register-keycloak-with-the-supervisor-optional));
- vCenter administrator: the vCenter CA ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#create-supervisor-context-with-ca),
  step 1), curl and jq ([PREREQS.md](PREREQS.md));
- cluster administrator: the VKS cluster's administrator kubeconfig
  ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig)), [kubectl](KUBECTL.md), and a Supervisor
  login with the **Can edit** role on the vSphere Namespace
  ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#create-supervisor-context-with-ca));
- the person: what [USER-IDP-LOGIN.md](USER-IDP-LOGIN.md#prerequisites) lists for part A
  (kubectl, the VCF CLI, a browser that trusts the vCenter CA and the identity provider's CA).

The connections this guide needs, for a firewall (all TCP, besides DNS; the Supervisor's DNS
servers must resolve the identity provider's name):

| from | to | port | for |
|---|---|---|---|
| the vCenter administrator's machine | vCenter | 443 | [Give the group a role on the vSphere Namespace](#2-give-the-group-a-role-on-the-vsphere-namespace-vcenter-administrator) |
| the cluster administrator's machine | the VKS cluster's API address (in its kubeconfig) | 6443 | [Give the group rights](#3-give-the-group-rights-inside-the-vks-cluster-cluster-administrator) |
| the cluster administrator's machine | the Supervisor's address | 443 | [Make the group's kubeconfig](#4-make-the-groups-kubeconfig-and-hand-it-over-cluster-administrator) |
| the person's machine | the Supervisor's address | 443 | the sign-in through the Supervisor ([USER-IDP-LOGIN.md step 3](USER-IDP-LOGIN.md#3-sign-in-through-the-supervisor)) |
| the person's machine | the VKS cluster's API address | 6443 | kubectl with the group's file |
| the person's browser | the Supervisor's address, and the identity provider | 443 | the person's sign-in ([USER-IDP-LOGIN.md step 3](USER-IDP-LOGIN.md#3-sign-in-through-the-supervisor)) |
| the Supervisor's control plane | the identity provider | 443 (or the Issuer URL's port) | checking the sign-in ([USER-IDP-LOGIN.md step 3](USER-IDP-LOGIN.md#3-sign-in-through-the-supervisor)) |
| the VKS cluster's control-plane nodes | the Supervisor's address | 443 | checking group sign-ins ([USER-IDP-LOGIN.md step 3](USER-IDP-LOGIN.md#3-sign-in-through-the-supervisor)) |

## 1. Read the provider name and prefix (vCenter administrator)

In the vSphere Client: menu > **Supervisor Management** > **Supervisors** > your Supervisor >
**Configure** > **Supervisor** > **Identity Providers** shows a card for the provider (here
**keycloak**). Its **VIEW SETTINGS** shows the **Provider Name**, the **Issuer URL** (the provider's
address; for Keycloak, your realm), the **Groups Claim** and the **Prefix**.

Keep the **Provider Name** for step 2, and send the **Prefix** to the cluster administrator for
step 3. No card: the provider is not registered yet ([KEYCLOAK-VKS.md step 11](KEYCLOAK-VKS.md#11-register-keycloak-with-the-supervisor-optional)).

![The Supervisor's Identity Providers page with a card for keycloak](img/access/01-identity-providers.jpg)

![The identity provider's settings: Provider Name, Issuer URL, Username Claim, Groups Claim, Prefix, Client ID](img/access/02-identity-provider-settings.jpg)

## 2. Give the group a role on the vSphere Namespace (vCenter administrator)

The vSphere Client's **Add Permission** window offers only vCenter's own domains, so this step
uses vCenter's API, with the vCenter administrator's password. Type that password first, so that it
never shows on the screen or in the shell's history. This line only keeps it in this terminal;
nothing else changes. You then have the password ready for the next block, which uses it and
removes it. **A few failed logins in a row lock the user for some minutes.**

**Linux, macOS, WSL (bash or zsh):**

```sh
printf 'SSO password: '; IFS= read -rs SSO_PASSWORD; echo
```

**Windows (PowerShell):**

```powershell
$SSO_PASSWORD = Read-Host 'SSO password' -AsSecureString
```

Then, in the same terminal, run this for each group that should sign in to the Supervisor's VKS
clusters, and with `ROLE="REMOVE"` when it should no longer. It gives the identity provider's group
`KC_GROUP` (without the prefix) the role `ROLE` on the vSphere Namespace: `VIEW` (Can view) for
people who only use the clusters, `EDIT` (Can edit), which makes every member an administrator of
every VKS cluster in the namespace, or `REMOVE` to take the role away. A group that already has a
role gets the new one. It then reads the permission back. The group's members can then sign in;
step 3 gives them rights inside the cluster.

Set `VCENTER_FQDN` to vCenter's address, `VCENTER_CA` to the vCenter CA file
([Create Supervisor context with CA](SUPERVISOR-LOGIN.md#create-supervisor-context-with-ca), step 1),
`SSO_USER` to the vCenter administrator's SSO user, `IDP_NAME` to the **Provider Name** from step
1, `VSPHERE_NAMESPACE` to the vSphere Namespace, `ROLE` to `VIEW`, `EDIT` or `REMOVE`, and `KC_GROUP`
to the group's name at the identity provider (in Keycloak, as the realm lists it), letters,
digits, `-` or `_` only.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VCENTER_FQDN="vcenter.example.com"
VCENTER_CA="$HOME/.kube/vcenter-ca.pem"
SSO_USER="administrator@vsphere.local"
IDP_NAME="keycloak"
VSPHERE_NAMESPACE="my-namespace"
KC_GROUP="k8s-devs"
ROLE="VIEW"

if ! command -v jq >/dev/null 2>&1; then
  echo "MISSING: jq (PREREQS.md)"
elif [ -z "$SSO_PASSWORD" ]; then
  echo "FAILED: no password in this terminal; run the password line above"
elif [ ! -f "$VCENTER_CA" ] || [ ! -s "$VCENTER_CA" ]; then
  echo "FAILED: not found: $VCENTER_CA"
else
  B64="$(printf '%s:%s' "$SSO_USER" "$SSO_PASSWORD" | base64 | tr -d '\n')"; unset SSO_PASSWORD
  TOK="$(printf 'header = "Authorization: Basic %s"\n' "$B64" | SSLKEYLOGFILE= command curl -q -sS --connect-timeout 20 --cacert "$VCENTER_CA" -X POST -K - "https://${VCENTER_FQDN}/api/session" | tr -d '"')"; unset B64
  case "$TOK" in
    ""|*"{"*|*" "*) LOGIN="no" ;;
    *) LOGIN="yes" ;;
  esac
  vks_api() { printf 'header = "vmware-api-session-id: %s"\n' "$TOK" | SSLKEYLOGFILE= command curl -q -sS --connect-timeout 20 --cacert "$VCENTER_CA" -K - "$@"; }
  SUP=""; IDP=""
  if [ "$LOGIN" = "yes" ]; then SUP="$(vks_api "https://${VCENTER_FQDN}/api/vcenter/namespaces/instances/v2/${VSPHERE_NAMESPACE}" | jq -r '.supervisor // empty' 2>/dev/null)"; fi
  if [ -n "$SUP" ]; then IDP="$(vks_api "https://${VCENTER_FQDN}/api/vcenter/namespace-management/supervisors/${SUP}/identity/providers" | jq -r --arg n "$IDP_NAME" '.[]? | select(.display_name == $n) | .provider' 2>/dev/null)"; fi
  URL="https://${VCENTER_FQDN}/api/vcenter/namespaces/instances/${VSPHERE_NAMESPACE}/access/no-domain/${KC_GROUP}?type=GROUP"
  if [ "$LOGIN" = "no" ]; then
    echo "FAILED: no vCenter session: the sign-in was refused or vCenter was not reached (answer: $TOK); a refused sign-in counts toward the SSO lock-out, so wait before you try again; nothing was changed"
  elif [ -z "$SUP" ]; then
    echo "FAILED: no vSphere Namespace ${VSPHERE_NAMESPACE} (or this user cannot read it); nothing was changed"
  elif [ -z "$IDP" ]; then
    echo "FAILED: no identity provider ${IDP_NAME} on the Supervisor of ${VSPHERE_NAMESPACE} (step 1); nothing was changed"
  else
    if [ "$ROLE" = "REMOVE" ]; then
      vks_api -X DELETE "$URL"
    elif vks_api "$URL" | grep -q '"role"'; then
      vks_api -X PUT -H 'Content-Type: application/json' -d "{\"role\":\"${ROLE}\",\"identity_provider\":\"${IDP}\"}" "$URL"
    else
      vks_api -X POST -H 'Content-Type: application/json' -d "{\"role\":\"${ROLE}\",\"identity_provider\":\"${IDP}\"}" "$URL"
    fi
    echo "now: $(vks_api "$URL")"
  fi
  if [ "$LOGIN" = "yes" ]; then vks_api -X DELETE "https://${VCENTER_FQDN}/api/session"; fi; unset TOK
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VCENTER_FQDN = "vcenter.example.com"
$VCENTER_CA = "$HOME\.kube\vcenter-ca.pem"
$SSO_USER = "administrator@vsphere.local"
$IDP_NAME = "keycloak"
$VSPHERE_NAMESPACE = "my-namespace"
$KC_GROUP = "k8s-devs"
$ROLE = "VIEW"

if (-not $SSO_PASSWORD -or $SSO_PASSWORD.Length -eq 0) {
  "FAILED: no password in this PowerShell; run the password line above"
} elseif (-not (Test-Path $VCENTER_CA -PathType Leaf) -or (Get-Item $VCENTER_CA).Length -eq 0) {
  "FAILED: not found: $VCENTER_CA"
} else {
  $B64 = [Convert]::ToBase64String([Text.Encoding]::UTF8.GetBytes("${SSO_USER}:" + [Net.NetworkCredential]::new('', $SSO_PASSWORD).Password))
  Remove-Variable SSO_PASSWORD
  $TOK = ("header = `"Authorization: Basic $B64`"" | curl.exe -q -sS --connect-timeout 20 --ssl-no-revoke --cacert $VCENTER_CA -X POST -K - "https://$VCENTER_FQDN/api/session") -replace '"', ''
  Remove-Variable B64
  function vks_api { "header = `"vmware-api-session-id: $TOK`"" | curl.exe -q -sS --connect-timeout 20 --ssl-no-revoke --cacert $VCENTER_CA -K - @args }
  $LOGIN = ("$TOK" -ne '' -and "$TOK" -notmatch '[{ ]')
  $SUP = $null; $IDP = $null
  if ($LOGIN) { try { $SUP = (vks_api "https://$VCENTER_FQDN/api/vcenter/namespaces/instances/v2/$VSPHERE_NAMESPACE" | ConvertFrom-Json).supervisor } catch { } }
  if ($SUP) { $IDP = (@(vks_api "https://$VCENTER_FQDN/api/vcenter/namespace-management/supervisors/$SUP/identity/providers" | ConvertFrom-Json) | Where-Object { $_.display_name -eq $IDP_NAME }).provider }
  $URL = "https://$VCENTER_FQDN/api/vcenter/namespaces/instances/$VSPHERE_NAMESPACE/access/no-domain/${KC_GROUP}?type=GROUP"
  if (-not $LOGIN) {
    "FAILED: no vCenter session: the sign-in was refused or vCenter was not reached (answer: $TOK); a refused sign-in counts toward the SSO lock-out, so wait before you try again; nothing was changed"
  } elseif (-not $SUP) {
    "FAILED: no vSphere Namespace $VSPHERE_NAMESPACE (or this user cannot read it); nothing was changed"
  } elseif (-not $IDP) {
    "FAILED: no identity provider $IDP_NAME on the Supervisor of $VSPHERE_NAMESPACE (step 1); nothing was changed"
  } else {
    if ($ROLE -eq "REMOVE") {
      vks_api -X DELETE $URL
    } else {
      $METHOD = "POST"; if ((vks_api $URL) -match '"role"') { $METHOD = "PUT" }
      $BODY = Join-Path $env:TEMP ([guid]::NewGuid())
      Set-Content -Encoding ascii -Path $BODY -Value (@{ role = $ROLE; identity_provider = $IDP } | ConvertTo-Json -Compress)
      vks_api -X $METHOD -H "Content-Type: application/json" --data-binary "@$BODY" $URL
      Remove-Item -Force $BODY
    }
    "now: $(vks_api $URL)"
  }
  if ($LOGIN) { vks_api -X DELETE "https://$VCENTER_FQDN/api/session" | Out-Null }; Remove-Variable TOK
}
```

</details>

**Expect:** `now: {"identity_provider":"…","role":"VIEW","inherited":false}`; for `REMOVE`,
`now: {"error_type":"UNSUPPORTED",…"Principal k8s-devs on domain no-domain and type GROUP is not
associated with namespace my-namespace."…}`. Within a minute the Supervisor gives the group the matching
Kubernetes role in the vSphere Namespace (a RoleBinding `view:<prefix>:<group>`).

**If not:**
- `FAILED: no password …`: run the password line, then this block.
- `FAILED: not found: …`: save the vCenter CA first
  ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#create-supervisor-context-with-ca), step 1).
- `FAILED: no vCenter session …` under `curl: (60)` or `SSL`: `VCENTER_CA` is not vCenter's CA.
- `FAILED: no vCenter session …` under another `curl:` error: this machine does not reach
  `VCENTER_FQDN` on port 443.
- `FAILED: no vCenter session …` with an `UNAUTHENTICATED` answer: the password or `SSO_USER` is
  wrong. Each refused sign-in counts toward the SSO lock-out: check both, wait a few minutes, then run
  the password line and this block again.
- `FAILED: no vSphere Namespace …`: check `VSPHERE_NAMESPACE` (as vCenter lists it), and that
  `SSO_USER` may read it.
- `FAILED: no identity provider …`: no provider with that **Provider Name** is registered on that
  Supervisor; check `IDP_NAME` (step 1), or register it first
  ([KEYCLOAK-VKS.md step 11](KEYCLOAK-VKS.md#11-register-keycloak-with-the-supervisor-optional)).
- a `curl:` line that names a proxy, CONNECT or SOCKS, or `curl: (6)`, `curl: (7)` or `curl: (28)`, and a
  proxy is in the way: this block reads no `.curlrc` (Windows: `_curlrc`), so its `proxy` and `noproxy` lines
  are ignored. A proxy set only there: in a new terminal, run
  `export HTTPS_PROXY=http://<proxy>:<port> https_proxy=http://<proxy>:<port>` (Windows:
  `$env:HTTPS_PROXY='http://<proxy>:<port>'`), run both blocks there (the password line first), then close
  that terminal. A proxy set in this terminal that your `.curlrc` alone exempted vCenter from: run
  `export NO_PROXY="<vcenter-host>,${NO_PROXY:-$no_proxy}" no_proxy="<vcenter-host>,${no_proxy:-$NO_PROXY}"`
  (Windows: `$env:NO_PROXY="<vcenter-host>,$env:NO_PROXY"`), where `<vcenter-host>` is the address you set in
  `VCENTER_FQDN` at the top of the second block, and run both blocks again. A proxy that needs a login or its
  own CA: run it from a machine that reaches vCenter directly.

**Provider registered again:** after the provider was removed and registered again, run this block
for each group again.

## 3. Give the group rights inside the VKS cluster (cluster administrator)

Do this so that the group can work inside the cluster: the role on the vSphere Namespace from
step 2 lets the person sign in; with **Can view** it gives no rights inside the VKS cluster. It
makes the namespace `VKS_CLUSTER_NAMESPACE` inside the VKS cluster (a folder for the team's workloads, not
the vSphere Namespace) if it is not there, and a RoleBinding (the record that gives a group a role
in one namespace) that gives the group `ROLE` in it: `edit` to deploy, `view` to read only. Every
member then has those rights; step 4 makes their file. Run it once per group and namespace; for the
same group, role and namespace again it answers `already exists`. Run it with another `ROLE` and it
replaces the binding of the same kind and prints `removed …`: with a namespace, `-edit` and `-view` in
that namespace; with `"*"`, the `-cluster-admin` and `-view` ClusterRoleBindings. A run with a
namespace leaves the group's ClusterRoleBindings, and a `"*"` run its RoleBindings: step 8 deletes
both kinds.

With `VKS_CLUSTER_NAMESPACE="*"` it gives the group the whole cluster instead and prints a `WARNING`:
with `ROLE="edit"`, `cluster-admin` (a ClusterRoleBinding named `<KC_PREFIX>-<KC_GROUP>-cluster-admin`);
with `ROLE="view"`, read-only (a ClusterRoleBinding `<KC_PREFIX>-<KC_GROUP>-view` to the built-in `view`
role): every member reads every namespace, pod logs included (they can hold credentials), but not Secrets; nodes only as their names and CPU and memory figures (`kubectl top nodes`). This is for a group whose role on the vSphere Namespace is **Can view**: **Can edit** already
makes every member an administrator of the clusters. A cluster administrator (`"*"` with `edit`) can
make other logins that keep working after step 8. An empty `VKS_CLUSTER_NAMESPACE`, or a `ROLE` other
than `edit` or `view`, stops the block before it changes anything.

Set `VKS_CLUSTER` to the cluster's name (`ADMIN_KUBECONFIG` is then its administrator kubeconfig
from [SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#get-the-vks-clusters-kubeconfig); change it if you saved that file
elsewhere), `KC_PREFIX` to the prefix from step 1, `KC_GROUP` to the group's name from step 2,
`VKS_CLUSTER_NAMESPACE` to the team's namespace (or `"*"` for the whole cluster) and `ROLE` to `edit` or `view`.

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VKS_CLUSTER="my-vks-cluster"
ADMIN_KUBECONFIG="$HOME/.kube/${VKS_CLUSTER}.kubeconfig"
KC_PREFIX="keycloak-sv"
KC_GROUP="k8s-devs"
VKS_CLUSTER_NAMESPACE="team-a"
ROLE="edit"

adm() { kubectl --kubeconfig "$ADMIN_KUBECONFIG" "$@"; }
G="${KC_PREFIX}:${KC_GROUP}"
case "$ROLE" in
  edit|view) ROLE_OK="yes" ;;
  *) ROLE_OK="no" ;;
esac
if [ -z "$VKS_CLUSTER_NAMESPACE" ]; then
  echo 'STOPPED: VKS_CLUSTER_NAMESPACE is empty: set the namespace, or "*" for the whole cluster (cluster-admin with edit, read-only with view); nothing was changed'
elif [ "$ROLE_OK" = "no" ]; then
  echo 'STOPPED: ROLE is edit or view; nothing was changed'
elif [ "$VKS_CLUSTER_NAMESPACE" = "*" ] && [ "$ROLE" = "edit" ]; then
  echo "WARNING: VKS_CLUSTER_NAMESPACE is \"*\": group ${G} gets cluster-admin on the whole cluster"
  O="$(adm delete clusterrolebinding "${KC_PREFIX}-${KC_GROUP}-view" --ignore-not-found)"
  if [ -n "$O" ]; then echo "removed ClusterRoleBinding ${KC_PREFIX}-${KC_GROUP}-view"; fi
  adm create clusterrolebinding "${KC_PREFIX}-${KC_GROUP}-cluster-admin" --clusterrole=cluster-admin --group="$G"
  echo "group may do everything: $(adm auth can-i '*' '*' --all-namespaces --as=group-check --as-group="$G")"
elif [ "$VKS_CLUSTER_NAMESPACE" = "*" ]; then
  echo "WARNING: VKS_CLUSTER_NAMESPACE is \"*\": group ${G} gets read access to every namespace, pod logs included (they can hold credentials); not Secrets; nodes only as their names and CPU and memory figures (kubectl top nodes)"
  O="$(adm delete clusterrolebinding "${KC_PREFIX}-${KC_GROUP}-cluster-admin" --ignore-not-found)"
  if [ -n "$O" ]; then echo "removed ClusterRoleBinding ${KC_PREFIX}-${KC_GROUP}-cluster-admin"; fi
  adm create clusterrolebinding "${KC_PREFIX}-${KC_GROUP}-view" --clusterrole=view --group="$G"
  echo "group may list pods in kube-system: $(adm auth can-i list pods -n kube-system --as=group-check --as-group="$G")"
  echo "group may list namespaces: $(adm auth can-i list namespaces --as=group-check --as-group="$G")"
  echo "group may get secrets in kube-system: $(adm auth can-i get secrets -n kube-system --as=group-check --as-group="$G")"
  echo "group may list nodes: $(adm auth can-i list nodes --as=group-check --as-group="$G")"
  echo "group may create deployments in default: $(adm auth can-i create deployments -n default --as=group-check --as-group="$G")"
else
  if ! adm get namespace "$VKS_CLUSTER_NAMESPACE" >/dev/null 2>&1; then adm create namespace "$VKS_CLUSTER_NAMESPACE" >/dev/null; fi
  OTHER="view"; if [ "$ROLE" = "view" ]; then OTHER="edit"; fi
  O="$(adm -n "$VKS_CLUSTER_NAMESPACE" delete rolebinding "${KC_PREFIX}-${KC_GROUP}-${OTHER}" --ignore-not-found)"
  if [ -n "$O" ]; then echo "removed RoleBinding ${KC_PREFIX}-${KC_GROUP}-${OTHER} in ${VKS_CLUSTER_NAMESPACE}"; fi
  adm -n "$VKS_CLUSTER_NAMESPACE" create rolebinding "${KC_PREFIX}-${KC_GROUP}-${ROLE}" --clusterrole="$ROLE" --group="$G"
  echo "group may create deployments in $VKS_CLUSTER_NAMESPACE: $(adm -n "$VKS_CLUSTER_NAMESPACE" auth can-i create deployments --as=group-check --as-group="$G")"
fi
```

</details>

<details>
<summary><b>Windows (PowerShell)</b></summary>

```powershell
$VKS_CLUSTER = "my-vks-cluster"
$ADMIN_KUBECONFIG = "$HOME\.kube\${VKS_CLUSTER}.kubeconfig"
$KC_PREFIX = "keycloak-sv"
$KC_GROUP = "k8s-devs"
$VKS_CLUSTER_NAMESPACE = "team-a"
$ROLE = "edit"

function adm { kubectl --kubeconfig $ADMIN_KUBECONFIG @args }
$G = "${KC_PREFIX}:$KC_GROUP"
if (-not $VKS_CLUSTER_NAMESPACE) {
  'STOPPED: VKS_CLUSTER_NAMESPACE is empty: set the namespace, or "*" for the whole cluster (cluster-admin with edit, read-only with view); nothing was changed'
} elseif (-not ($ROLE -ceq 'edit' -or $ROLE -ceq 'view')) {
  'STOPPED: ROLE is edit or view; nothing was changed'
} elseif ($VKS_CLUSTER_NAMESPACE -eq '*' -and $ROLE -ceq 'edit') {
  "WARNING: VKS_CLUSTER_NAMESPACE is `"*`": group $G gets cluster-admin on the whole cluster"
  $O = adm delete clusterrolebinding "$KC_PREFIX-$KC_GROUP-view" --ignore-not-found
  if ($O) { "removed ClusterRoleBinding $KC_PREFIX-$KC_GROUP-view" }
  adm create clusterrolebinding "$KC_PREFIX-$KC_GROUP-cluster-admin" --clusterrole=cluster-admin "--group=$G"
  "group may do everything: $(adm auth can-i '*' '*' --all-namespaces --as=group-check "--as-group=$G")"
} elseif ($VKS_CLUSTER_NAMESPACE -eq '*') {
  "WARNING: VKS_CLUSTER_NAMESPACE is `"*`": group $G gets read access to every namespace, pod logs included (they can hold credentials); not Secrets; nodes only as their names and CPU and memory figures (kubectl top nodes)"
  $O = adm delete clusterrolebinding "$KC_PREFIX-$KC_GROUP-cluster-admin" --ignore-not-found
  if ($O) { "removed ClusterRoleBinding $KC_PREFIX-$KC_GROUP-cluster-admin" }
  adm create clusterrolebinding "$KC_PREFIX-$KC_GROUP-view" --clusterrole=view "--group=$G"
  "group may list pods in kube-system: $(adm auth can-i list pods -n kube-system --as=group-check "--as-group=$G")"
  "group may list namespaces: $(adm auth can-i list namespaces --as=group-check "--as-group=$G")"
  "group may get secrets in kube-system: $(adm auth can-i get secrets -n kube-system --as=group-check "--as-group=$G")"
  "group may list nodes: $(adm auth can-i list nodes --as=group-check "--as-group=$G")"
  "group may create deployments in default: $(adm auth can-i create deployments -n default --as=group-check "--as-group=$G")"
} else {
  kubectl --kubeconfig $ADMIN_KUBECONFIG get namespace $VKS_CLUSTER_NAMESPACE 2>$null | Out-Null
  if ($LASTEXITCODE -ne 0) { adm create namespace $VKS_CLUSTER_NAMESPACE | Out-Null }
  $OTHER = 'view'; if ($ROLE -ceq 'view') { $OTHER = 'edit' }
  $O = adm -n $VKS_CLUSTER_NAMESPACE delete rolebinding "$KC_PREFIX-$KC_GROUP-$OTHER" --ignore-not-found
  if ($O) { "removed RoleBinding $KC_PREFIX-$KC_GROUP-$OTHER in $VKS_CLUSTER_NAMESPACE" }
  adm -n $VKS_CLUSTER_NAMESPACE create rolebinding "$KC_PREFIX-$KC_GROUP-$ROLE" "--clusterrole=$ROLE" "--group=$G"
  "group may create deployments in ${VKS_CLUSTER_NAMESPACE}: $(adm -n $VKS_CLUSTER_NAMESPACE auth can-i create deployments --as=group-check "--as-group=$G")"
}
```

</details>

**Expect:** `rolebinding.rbac.authorization.k8s.io/keycloak-sv-k8s-devs-edit created` and `group may create
deployments in team-a: yes` (`no` with `ROLE="view"`). With `VKS_CLUSTER_NAMESPACE="*"`, the `WARNING` line,
then with `ROLE="edit"` `clusterrolebinding.rbac.authorization.k8s.io/keycloak-sv-k8s-devs-cluster-admin created`
and `group may do everything: yes`; with `ROLE="view"`
`clusterrolebinding.rbac.authorization.k8s.io/keycloak-sv-k8s-devs-view created`, `group may list pods in
kube-system: yes`, `group may list namespaces: yes`, `group may get secrets in kube-system: no`, `group
may list nodes: no` and `group may create deployments in default: no`. A re-run with another `ROLE`
also prints `removed …` for the binding it replaced, and the checks then match the new `ROLE`. The
check asks the cluster as a member of the group would be asked; it works at once, also for people
already signed in.

**If not:** `already exists`: the group already has it. `STOPPED: …`: set `VKS_CLUSTER_NAMESPACE`, or
`ROLE` to `edit` or `view` (in small letters), and run the block again. `group may create deployments in
default: yes` with `"*"` and `view`: an earlier run with `VKS_CLUSTER_NAMESPACE="default"` and `edit`
left a RoleBinding there; delete only it with `kubectl --kubeconfig <admin file> -n default delete
rolebinding keycloak-sv-k8s-devs-edit`. A `yes`
where `no` is expected: an older binding for that group is still there: find it with `kubectl
--kubeconfig <admin file> get rolebindings,clusterrolebindings -A -o wide | grep keycloak-sv:k8s-devs`
and delete it.

To take it away, delete the group's bindings as in [step 8](#8-take-the-groups-access-away-cluster-administrator-vcenter-administrator).

## 4. Make the group's kubeconfig and hand it over (cluster administrator)

Do this once per cluster, after step 3, to make the file the people use. It needs your Supervisor
login with the **Can edit** role ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#create-supervisor-context-with-ca)) and makes
it the active one for the VCF CLI and in its kubeconfig file, and that stays after the block. It
writes a kubeconfig for the VKS cluster that holds no password, token or key: when used, the file
runs the VCF CLI (`vcf pinniped-auth`), which asks for a sign-in at the identity provider. Then it
shows which program the file runs. You then have `KC_KUBECONFIG`: one file for the whole group,
which may be sent by email or chat (below). Run again, it replaces that file only when the new one
checks out.

Set `VSPHERE_NAMESPACE` to the vSphere Namespace, `VKS_CLUSTER` to the cluster, and
`SUPERVISOR_CONTEXT` to your Supervisor login's name ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#create-supervisor-context-with-ca)).

<details>
<summary><b>Linux, macOS, WSL (bash or zsh)</b></summary>

```sh
VSPHERE_NAMESPACE="my-namespace"
VKS_CLUSTER="my-vks-cluster"
SUPERVISOR_CONTEXT="supervisor"
SUPERVISOR_KUBECONFIG="$HOME/.kube/${SUPERVISOR_CONTEXT}.kubeconfig"
KC_KUBECONFIG="$HOME/${VKS_CLUSTER}-keycloak-sv.kubeconfig"

rm -f "$KC_KUBECONFIG.new"
VCF_USE="$(vcf context use "$SUPERVISOR_CONTEXT" </dev/null 2>&1)"
RUNS=""
if ! printf '%s\n' "$VCF_USE" | grep -qF "Successfully activated context '${SUPERVISOR_CONTEXT}'"; then
  printf '%s\n' "$VCF_USE"
  echo "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
elif ! kubectl --kubeconfig "$SUPERVISOR_KUBECONFIG" -n "$VSPHERE_NAMESPACE" get clusters.cluster.x-k8s.io "$VKS_CLUSTER" -o name >/dev/null; then
  echo "FAILED: cannot read the cluster $VKS_CLUSTER in $VSPHERE_NAMESPACE (see the error above)"
elif vcf cluster kubeconfig get "$VKS_CLUSTER" -n "$VSPHERE_NAMESPACE" --export-file "$KC_KUBECONFIG.new" </dev/null \
   && RUNS="$(kubectl --kubeconfig "$KC_KUBECONFIG.new" config view -o jsonpath='{.users[0].user.exec.command} {.users[0].user.exec.args[0]}')" \
   && [ "$RUNS" = "vcf pinniped-auth" ]; then
  if mv -f "$KC_KUBECONFIG.new" "$KC_KUBECONFIG"; then echo "runs: $RUNS"; echo "saved $KC_KUBECONFIG"
  else echo "FAILED: $KC_KUBECONFIG is as it was (see the mv error above)"; fi
else
  rm -f "$KC_KUBECONFIG.new"
  echo "FAILED: the new file runs '$RUNS'; $KC_KUBECONFIG is as it was (see the error above)"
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
$KC_KUBECONFIG = "$HOME\${VKS_CLUSTER}-keycloak-sv.kubeconfig"

Remove-Item -Force -ErrorAction SilentlyContinue "$KC_KUBECONFIG.new"
& {
  $VCF_USE = ($null | vcf context use $SUPERVISOR_CONTEXT 2>&1 | ForEach-Object { "$_" }) -join "`n"
  if (-not $VCF_USE.Contains("Successfully activated context '${SUPERVISOR_CONTEXT}'")) {
    $VCF_USE
    "FAILED: the VCF CLI is not on context ${SUPERVISOR_CONTEXT}: log in or renew (SUPERVISOR-LOGIN.md), then run this again"
    return
  }
  $global:LASTEXITCODE = $null
  kubectl --kubeconfig $SUPERVISOR_KUBECONFIG -n $VSPHERE_NAMESPACE get clusters.cluster.x-k8s.io $VKS_CLUSTER -o name | Out-Null
  if ($LASTEXITCODE -ne 0) {
    "FAILED: cannot read the cluster $VKS_CLUSTER in $VSPHERE_NAMESPACE (see the error above)"
    return
  }
  $null | vcf cluster kubeconfig get $VKS_CLUSTER -n $VSPHERE_NAMESPACE --export-file "$KC_KUBECONFIG.new"
  $RUNS = kubectl --kubeconfig "$KC_KUBECONFIG.new" config view -o jsonpath='{.users[0].user.exec.command} {.users[0].user.exec.args[0]}'
  if ($RUNS -ceq 'vcf pinniped-auth') {
    Move-Item -Force "$KC_KUBECONFIG.new" $KC_KUBECONFIG
    if ($?) { "runs: $RUNS"; "saved $KC_KUBECONFIG" } else { "FAILED: $KC_KUBECONFIG is as it was (see the error above)" }
  } else {
    Remove-Item -Force -ErrorAction SilentlyContinue "$KC_KUBECONFIG.new"
    "FAILED: the new file runs '$RUNS'; $KC_KUBECONFIG is as it was (see the error above)"
  }
}
```

</details>

**Expect:** `You can now access the cluster by specifying '--kubeconfig ….new' flag` (the block
renames that file), then `runs: vcf pinniped-auth` and `saved …`.

**If not:**
- `FAILED: the VCF CLI is not on context …`, under `Unable to read password from terminal` (Windows:
  `The handle is invalid`): run [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login),
  then this block again; under `context … not found`: log in to the Supervisor first
  ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#create-supervisor-context-with-ca)).
- `FAILED: cannot read the cluster …` after `clusters.cluster.x-k8s.io "…" not found`: check
  `VKS_CLUSTER`; after `namespaces "…" not found`: check `VSPHERE_NAMESPACE`.
- `FAILED: cannot read the cluster …` after `Forbidden`: check `VSPHERE_NAMESPACE` (a user who is not
  a vCenter administrator gets `Forbidden` for a name that does not exist); if it is right, ask
  for the **Can edit** role on it.
- `FAILED: cannot read the cluster …` after `Unauthorized`: run
  [Renew the Supervisor login](SUPERVISOR-LOGIN.md#renew-the-supervisor-login), then this block again.
- `FAILED: cannot read the cluster …` after `… .kubeconfig: no such file or directory` (Windows:
  `cannot find the file specified`): log in to the Supervisor first
  ([SUPERVISOR-LOGIN.md](SUPERVISOR-LOGIN.md#create-supervisor-context-with-ca)).
- `FAILED: the new file runs '…'`: the fetch failed (the error is above) or made another kind of
  file; the file you had is unchanged.
- `FAILED: … is as it was`, under a `mv` or `Move-Item` error: the file could not be replaced (the
  error says why); the new one stays as `….new`.
- No answer for minutes: the cluster is not ready yet ([CLUSTER.md](CLUSTER.md#6-wait-for-the-cluster)), or your role
  cannot read the cluster's details; ask for **Can edit**.

Send the people the file, the namespace from step 3 (with `"*"`: tell them they have the whole cluster, read-only with `view`)
and the cluster's address (the file's `server:` line), so that they can check the file before they use it.
Also send them [USER-IDP-LOGIN.md](USER-IDP-LOGIN.md) and the two CA files its browser needs (the
vCenter CA and the identity provider's CA; they hold no secret).

## 5. Log in (the person)

The person signs in with [USER-IDP-LOGIN.md](USER-IDP-LOGIN.md)'s
[step 3](USER-IDP-LOGIN.md#3-sign-in-through-the-supervisor), after its steps 1 and 2. When they
report `no` or `Forbidden`: the group has no rights in that namespace (step 3), or they are not in
the group at the identity provider.

## 6. Log out (the person)

The person logs out with [USER-IDP-LOGIN.md](USER-IDP-LOGIN.md)'s
[step 4](USER-IDP-LOGIN.md#4-log-out-part-a).

## 7. Take one person's access away (identity provider's administrator)

Disable the user at the identity provider, or end their sessions there: their next sign-in renewal
is refused. A credential the cluster already gave them keeps working until it expires, at most
5 minutes later. In Keycloak:

- **Disable** the user, or sign them out (the user's **Sessions** tab > **Sign out**).
- Removing them from one of their groups takes that group away at the next renewal, but not from
  their **last** group: then also disable the user or sign them out.
- Before you enable a user again, sign them out, or their old sign-in can work again.

With `edit`, the person could make tokens for any ServiceAccount in that namespace and start workloads there;
those keep working: delete those workloads, re-create every ServiceAccount there that has rights, and restart the workloads that use those ServiceAccounts.

## 8. Take the group's access away (cluster administrator, vCenter administrator)

- Cluster administrator: delete the group's bindings from step 3, whatever `ROLE` it used: its
  ClusterRoleBindings (`kubectl --kubeconfig <admin file> delete clusterrolebinding
  keycloak-sv-k8s-devs-cluster-admin keycloak-sv-k8s-devs-view --ignore-not-found`) and, in each
  namespace step 3 used, its RoleBindings (`kubectl --kubeconfig <admin file> -n team-a delete
  rolebinding keycloak-sv-k8s-devs-edit keycloak-sv-k8s-devs-view --ignore-not-found`). Then check as a
  member of the group: `kubectl --kubeconfig <admin file> auth can-i list pods --all-namespaces
  --as=group-check --as-group=keycloak-sv:k8s-devs` and `kubectl --kubeconfig <admin file> auth can-i
  list pods -n team-a --as=group-check --as-group=keycloak-sv:k8s-devs` both answer `no`.
- vCenter administrator: run step 2 with `ROLE="REMOVE"`. For a group with **Can edit**, that role
  is what made it an administrator of the clusters. Logins members made as an administrator (with
  **Can edit**, or `"*"` and `edit`) keep working.

With `edit`, members could make tokens for any ServiceAccount in that namespace and start workloads there;
those keep working: delete those workloads, re-create every ServiceAccount there that has rights, and restart the workloads that use those ServiceAccounts.

## References

**Official Broadcom documentation (VCF 9.1), Kubernetes documentation and vCenter API reference for this guide**

- [Configure an External Identity Provider for VKS Clusters](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/managing-vsphere-kubernetes-service/connecting-to-tkg-service-clusters-using-an-external-identity-provider/configure-an-external-idp-for-use-with-tkg-service-clusters.html), [Configure vSphere Namespace Permissions for External Identity Provider Users and Groups](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vsphere-supervisor-services-and-standalone-components/latest/managing-vsphere-kuberenetes-service-clusters-and-workloads/configuring-identity-and-access-for-tkg-service-clusters/connecting-to-tkg-service-clusters-using-an-external-identity-provider/configure-vsphere-namespace-permissions-for-external-idp-users-and-groups.html)
- vCenter API 9.1.1: [Namespaces Instances Access](https://developer.broadcom.com/xapis/vsphere-automation-api/9.1.1/data-structures/Vcenter%20Namespaces%20Instances%20Access/) (the `identity_provider` of a namespace permission)
- [VCF CLI command reference: cluster](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-consumption/latest/consumer-interfaces-in-vcf/installing-and-using-vcf-cli-v9/command-reference2/cluster2.html) (`vcf cluster kubeconfig get --export-file`)
- Kubernetes: [Using RBAC Authorization](https://kubernetes.io/docs/reference/access-authn-authz/rbac/) (the `edit` and `view` roles)

Back to [README](../README.md).
