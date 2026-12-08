# Trusted certificates for ArgoCD from your own ACME CA, end to end

At the end, ArgoCD's web page on the Supervisor serves a certificate from your own ACME CA, and every
browser and tool that trusts your root CA opens it without a warning. The Supervisor is the Kubernetes
control plane vCenter runs once a vCenter administrator turns it on (**Supervisor Management** in the
vSphere Client); a vSphere Namespace is your part of it, with the role a vCenter administrator gives you.
The ArgoCD Service, installed once on the Supervisor, runs one ArgoCD (an instance) in each vSphere
Namespace that asks for one.

This page puts the work of three guides in order and links the exact step for each part; it has no
blocks of its own. Four people do the work, and one person may hold more than one role:

- the **root CA's owner** keeps the root CA's key offline and signs the intermediate CA with it;
- the **CA administrator** runs the CA, the server that signs certificates;
- the **DNS administrator** runs the DNS zone in which names are proved, and decides which namespace may
  get which name;
- the **vSphere Namespace user**, with **Can edit** (Namespaces Edit) on the vSphere Namespace that runs
  ArgoCD, picks ArgoCD's host name, requests the certificate and gives it to ArgoCD.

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
  certificates, and a **Certificate** tells it which name to ask for.

The [Glossary](GLOSSARY.md) also explains ACME, the dns-01 challenge, the DNS key, the root CA, the
intermediate CA and the Issuer.

## Prerequisites

- the Prerequisites of each guide this page links: [ACME-DNS.md](ACME-DNS.md#prerequisites) (DNS
  administrator), [ACME-CA.md](ACME-CA.md#prerequisites) (CA administrator) and
  [ARGOCD.md](ARGOCD.md#prerequisites) (vSphere Namespace user, its step 12 part). The CA and the DNS
  zone run on one Linux server outside every VKS cluster;
- if your organization already runs an ACME CA that accepts only the dns-01 challenge, or DNS that takes
  signed updates and grants each key exact names, use it and skip the matching items below;
- the ArgoCD Service installed on the Supervisor ([ARGOCD.md step
  2](ARGOCD.md#2-install-the-argocd-service-vcenter-administrator), a vCenter administrator). ARGOCD.md
  step 12 is written for ArgoCD Service 1.3.0; [ARGOCD.md step
  10](ARGOCD.md#10-upgrade-to-argocd-service-130) upgrades a 1.2.0 service. Nothing
  else is installed on the Supervisor for this: cert-manager is part of the Supervisor (it signs as
  `system:serviceaccount:vmware-system-cert-manager:cert-manager`); the CA Cluster Issuer Supervisor
  Service is option B ([CA-CLUSTERISSUER.md](CA-CLUSTERISSUER.md)) and is not needed;
  <!-- MEASURED: run1.log (lab evidence, 2026-12-07) -->
- for a new ArgoCD instance (item 9), one free load-balancer address on the Supervisor;
- the connections, for a firewall: the tables in the three Prerequisites above.

## The walkthrough

Do the items in this order: each one needs what the items before it made.

1. **DNS administrator: install bind and serve the zone.** bind is the DNS server that answers for your
   zone and accepts changes signed with a DNS key. Run [ACME-DNS.md step 1](ACME-DNS.md#1-install-bind),
   [step 2](ACME-DNS.md#2-configure-bind-one-zone-closed-by-default) and
   [step 3](ACME-DNS.md#3-make-the-zone-and-start-bind); step 3 also writes the CA's name `ca.k8s.example.com` into the zone.
2. **DNS administrator, with whoever runs your organization's DNS: delegate the zone.** Delegating
   sends every question about a name in the zone to your new DNS server; forwarding does the same per DNS
   server. Do [Delegate the zone](ACME-DNS.md#delegate-the-zone). The Supervisor must find the zone
   through both of its sets of DNS servers (the vSphere administrator sees them in the vSphere
   Client: **Supervisor Management** → **Supervisors** → *your Supervisor* → **Configure** → **Supervisor** → **Network**):
   its cert-manager asks those of its workload network for the zone's name server, and those of its
   management network for the CA's name and the zone's name server's name (`ns.k8s.example.com`), which cert-manager looks up to check the record. Nothing checks this from the
   Supervisor before item 10: there, an Issuer with `no such host` means its management network's DNS
   servers do not find the CA's name (12.1's **If not**), and at item 11 a Certificate that does not
   get `Ready` and `Could not find the SOA record` mean its workload network's do not find the zone,
   and a challenge with `no such host` for `ns.k8s.example.com` means its management network's do not find
   the name server's name (12.2's **If not**).
3. **CA administrator, and the root CA's owner for step 2: build the CA.** The CA signs only names that
   cert-manager proved in the zone, and the root CA's key stays offline. Run
   [ACME-CA.md step 1](ACME-CA.md#1-check-the-server),
   [step 2](ACME-CA.md#2-make-the-root-ca-and-the-intermediate-ca),
   [step 3](ACME-CA.md#3-install-step-ca),
   [step 4](ACME-CA.md#4-put-the-intermediate-ca-and-cajson-in-place),
   step 6's [*Check ca.json*](ACME-CA.md#check-cajson), [step 5](ACME-CA.md#5-start-step-ca), then
   step 6's [*Check what the CA refuses*](ACME-CA.md#check-what-the-ca-refuses).
4. **CA administrator: hand over the CA's address and the root CA.** The vSphere Namespace user needs
   both to make the Issuer. Do [ACME-CA.md step 7](ACME-CA.md#7-give-the-cluster-administrators-what-they-need):
   send the ACME directory address, the one address of the CA that cert-manager starts from
   (`https://ca.k8s.example.com/acme/acme/directory`), and `root.crt`, and its fingerprint by another way.
5. **vSphere Namespace user: send the DNS administrator what the key needs.** The DNS key is made for one
   vSphere Namespace on one Supervisor, and granted one host name. Send the vSphere Namespace's name; the
   Supervisor's address, which `kubectl --kubeconfig <Supervisor kubeconfig> config view --minify -o
   'jsonpath={.clusters[0].cluster.server}'` prints, without `https://` (such as `192.0.2.50:443`); and ArgoCD's host name. You pick the host name, one label under the zone (such as
   `argocd.k8s.example.com`); the DNS administrator agrees to it, since each name belongs to one key.
6. **DNS administrator: make a DNS key for the vSphere Namespace that runs ArgoCD.** One key per
   namespace keeps one namespace from proving another's names. Run
   [ACME-DNS.md step 4](ACME-DNS.md#4-make-one-dns-key-for-each-app-namespace), with `VSPHERE_NAMESPACE` and
   `APP_NAMESPACE` both set to that vSphere Namespace, `VKS_CLUSTER` to `supervisor`, `KEY_NAME` to
   `supervisor-<that vSphere Namespace>`, and `VKS_API` to the Supervisor's address that item 5 sent.
7. **DNS administrator: grant ArgoCD's host name to that key.** A grant lets the key write the TXT record
   of that one name, and no other. Run [ACME-DNS.md step 5](ACME-DNS.md#5-grant-a-name-to-a-key) with
   `APP_HOST` set to the host name of item 5, then
   [step 7](ACME-DNS.md#7-check-the-zone-and-the-keys) to check.
8. **DNS administrator: hand the key over.** cert-manager reads
   the key from the Secret `KEY_NAME` in the vSphere Namespace that runs ArgoCD, under `secret`: the 44
   characters between the quotes on the `secret` line of `/etc/bind/acme/keys/<KEY_NAME>.conf`, with no
   newline. The DNS administrator works from their own machine, with kubectl, [the Supervisor
   login](SUPERVISOR-LOGIN.md), and
   ssh to the DNS server as `DNS_USER` with a key, and needs **Can edit** on that vSphere Namespace (a
   vCenter administrator grants it, as in [ADMIN-GRANT-ACCESS.md step
   1](ADMIN-GRANT-ACCESS.md#1-give-the-person-a-role-on-the-vsphere-namespace-vcenter-administrator), with
   **Can edit**). On that machine, first run `ssh <DNS_USER>@<DNS server> true` until it asks nothing; at
   the first question, compare the key with `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` on the DNS
   server. Then run [Let your login read the key](ACME-DNS.md#let-your-login-read-the-key-root-on-the-dns-server)
   (root on the DNS server), then [Hand the key to a vSphere Namespace
   (Supervisor)](ACME-DNS.md#hand-the-key-to-a-vsphere-namespace-supervisor) (on your own machine), then [Take the reading away
   again](ACME-DNS.md#take-the-reading-away-again-root-on-the-dns-server). The **Can edit** and **Owner**
   users of the vSphere Namespace that runs ArgoCD and the vSphere administrator can read the key
   ([CERTIFICATES.md, option A](CERTIFICATES.md#a-your-organizations-acme-ca-recommended)). Then tell the
   vSphere Namespace user the DNS server's address, the key's name and the granted host name.
9. **vSphere Namespace user: find your ArgoCD instance.** A vSphere Namespace runs one ArgoCD instance
   at most: the Supervisor refuses a second one with `admission webhook "vargocd-v1alpha1.kb.io" denied
   the request: only one ArgoCD CR is allowed per namespace`. Run [ARGOCD.md step
   1](ARGOCD.md#1-check-for-an-argocd-you-have). If it lists an instance, set `ARGOCD_INSTANCE` to its
   name in 12.2 to 12.6. If not, keep `argocd-1` and set `ARGOCD_VERSION` to a version that [ARGOCD.md
   step 3](ARGOCD.md#3-create-the-argocd-instance)'s first block lists (do not run its second block: 12.4
   creates the instance, on one free load-balancer address).
10. **vSphere Namespace user: check the root CA, then create the Issuer.** Run
    `openssl x509 -in "$HOME/root.crt" -noout -fingerprint -sha256` (Windows PowerShell:
    `[BitConverter]::ToString([Security.Cryptography.SHA256]::Create().ComputeHash(([Security.Cryptography.X509Certificates.X509Certificate2]::new("$HOME\root.crt")).RawData))`,
    with `-` where openssl prints `:`)<!-- UNVERIFIED: the PowerShell fingerprint line was not run on Windows PowerShell 5.1 -->
    and compare its output with the fingerprint the CA administrator sent another way. If they differ, stop and ask the CA administrator: the file is not your root CA. Then
    run [ARGOCD.md 12.1](ARGOCD.md#121-create-the-issuer) with the values of items 4 to 8.
11. **vSphere Namespace user: request the certificate.** cert-manager proves the name in the zone, the CA
    signs, and the certificate lands in a Secret. Run
    [ARGOCD.md 12.2](ARGOCD.md#122-request-the-certificate).
12. **vSphere Namespace user: copy the certificate for ArgoCD.** ArgoCD reads the certificate from a Secret
    of its own. Run [ARGOCD.md 12.3](ARGOCD.md#123-copy-the-certificate-for-argocd).
13. **vSphere Namespace user: give ArgoCD the certificate.** Run
    [ARGOCD.md 12.4](ARGOCD.md#124-give-argocd-the-certificate): it changes the instance, or creates
    one. Its `ok:` line proves the certificate with your root CA; a browser opens the page only after
    items 14 and 15. Send the DNS administrator the address in its `ok:` line (without `https://`) and the
    host name.
14. **DNS administrator: point the host name to ArgoCD.** Browsers find ArgoCD by its host name, so the
    zone needs an address record for it. Run [ACME-DNS.md, Add an address
    record](ACME-DNS.md#add-an-address-record) with `HOST` set to the first label of the host name and
    `ADDRESS` to the address the vSphere Namespace user sent (without `https://`).
15. **Everyone whose browser opens ArgoCD: trust the root CA, once per machine.** Do [ACME-CA.md
    step 8](ACME-CA.md#8-trust-the-root-ca-on-the-clients): it sends you to [USER-IDP-LOGIN.md step
    2](USER-IDP-LOGIN.md#2-trust-the-cas-once-on-the-machine-whose-browser-you-sign-in-with), run with
    `CA_FILE` set to `$HOME/root.crt` (on Windows after WSL: `$HOME\root.crt`). On Linux set BOTH `CA_NAME`
    and `OLD_NAME` to a name of your own, such as `ACME root CA k8s.example.com`: with that step's
    values the block removes the Keycloak CA you trust and puts your root CA in its place. That step
    covers browsers only (Firefox through its own list); a tool such as curl takes `root.crt` itself.
    Trust the root CA, never the intermediate CA.

ArgoCD's web page then opens at `https://<host name>` without a warning.

## Values that must match

Each value is set once and read by later steps; a value that differs breaks the chain, often with an error
that does not name it. The examples are those of ACME-DNS.md, ACME-CA.md and ARGOCD.md step 12.

| value | example | set by | read by |
|---|---|---|---|
| the zone | `k8s.example.com` | ACME-DNS.md steps 2 and 3 (`ZONE`) | ACME-DNS.md steps 4, 5, 7 and 8, ACME-CA.md steps 1, 2, 4, 6 and 9 (`ZONE`), ARGOCD.md 12.1 (`DNS_ZONE`) |
| the CA's name | `ca.k8s.example.com` | ACME-DNS.md step 3 (the record `ca`) | ACME-CA.md steps 1, 2, 4 to 6, 9 and 11 (`CA_NAME`) |
| the CA server's address | `192.0.2.10` | the CA server | ACME-DNS.md step 3 (`CA_IP`, the record `ca`), ACME-CA.md steps 1, 4 to 6, 9 and 11 (`CA_IP`) |
| the CA's address | `https://ca.k8s.example.com/acme/acme/directory` | ACME-CA.md step 7 | ARGOCD.md 12.1 (`ACME_SERVER`) |
| the DNS server's address | `192.0.2.10` | ACME-DNS.md steps 2 and 3 (`DNS_IP`) | ACME-DNS.md steps 4, 5, 7 and 8 (`DNS_IP`) and step 6 (`DNS_SSH`, after the `@`), ACME-CA.md steps 1, 3 and 5 (`DNS_IP`), ARGOCD.md 12.1 (`DNS_SERVER`, with `:53`) |
| the vSphere Namespace that runs ArgoCD | `my-namespace` | the vCenter administrator | ACME-DNS.md steps 4 to 6 (`VSPHERE_NAMESPACE`, `APP_NAMESPACE`), ARGOCD.md steps 1 and 12 (`ARGOCD_NAMESPACE`) |
| the Supervisor's address | `192.0.2.50:443` | the Supervisor kubeconfig of the vSphere Namespace user (item 5) | ACME-DNS.md steps 4 to 6 (`VKS_API`) |
| the DNS key's name | `supervisor-my-namespace` | ACME-DNS.md step 4 (`KEY_NAME`) | ACME-DNS.md steps 5, 6 and 8, ARGOCD.md 12.1 (`KEY_NAME`) |
| the Secret that holds the DNS key | the Secret `KEY_NAME` in the vSphere Namespace that runs ArgoCD, with the key under `secret` | the key hand-over (item 8) | ARGOCD.md 12.1 |
| ArgoCD's host name | `argocd.k8s.example.com` | the vSphere Namespace user (item 5), granted in ACME-DNS.md step 5 (`APP_HOST`) | ARGOCD.md 12.2, 12.4 and 12.5 (`ARGOCD_HOST`), the address record (item 14) |
| the ArgoCD instance | `argocd-1` | ARGOCD.md step 1 lists it, or 12.4 creates it (item 9) | ARGOCD.md 12.2 to 12.6 (`ARGOCD_INSTANCE`) |
| the ArgoCD version, for a new instance | `3.5.3+vmware.1-vks.1` | ARGOCD.md step 3's list | ARGOCD.md 12.4 (`ARGOCD_VERSION`) |
| ArgoCD's address | the address 12.4 prints | the Supervisor | the address record (item 14) |
| the root CA file | `root.crt` | ACME-CA.md step 2, sent in step 7 | ARGOCD.md 12.1, 12.4, 12.5 and 12.6 (`ROOT_CA_FILE`), USER-IDP-LOGIN.md step 2 (`CA_FILE`) |

## Renewal

cert-manager renews ArgoCD's certificate by itself while the CA and the DNS server answer: by default
when two thirds of its life have passed, so after about 20 days for the 30-day certificates of
[ACME-CA.md](ACME-CA.md). ArgoCD does not pick up a renewed certificate by itself (it was not followed in
15 minutes). So after each renewal, within about 10 days (before the old certificate ends), the **vSphere
Namespace user** runs [ARGOCD.md 12.5](ARGOCD.md#125-renewal), which gives ArgoCD a copy of the new
certificate under a new name and then deletes the old copy. 12.5 says how to read the next renewal time
(put it in your calendar), has a check that shows whether ArgoCD serves the latest certificate (it prints
`RUN 12.5` when not, or `RUN 12.4 again` when ArgoCD's server has not loaded the copy the instance already
names), and says what not to try instead.

The others keep the chain working:

- the **CA administrator**, with the root CA's owner, replaces the intermediate CA by day 60 of its 90
  days ([ACME-CA.md step 9](ACME-CA.md#9-replace-the-intermediate-ca-before-it-ends)); clients need
  nothing new;
- the **DNS administrator**, after changing the key ([ACME-DNS.md, Change a key](ACME-DNS.md#change-a-key)),
  puts the new key in the Secret at once: [Let your login read the
  key](ACME-DNS.md#let-your-login-read-the-key-root-on-the-dns-server) again, then [Hand the key to a
  vSphere Namespace (Supervisor)](ACME-DNS.md#hand-the-key-to-a-vsphere-namespace-supervisor) with
  `REPLACE="yes"` (until then cert-manager cannot renew), then [Take the reading away
  again](ACME-DNS.md#take-the-reading-away-again-root-on-the-dns-server).

## References

**Official cert-manager, Smallstep, bind and Argo CD documentation for this page (step-ca 0.30.2, bind 9.20, Argo CD 3.5)**

- cert-manager: [ACME](https://cert-manager.io/docs/configuration/acme/), [RFC-2136](https://cert-manager.io/docs/configuration/acme/dns01/rfc2136/), [Certificate resource](https://cert-manager.io/docs/usage/certificate/)
- Smallstep: [Install step-ca](https://smallstep.com/docs/step-ca/installation/), [Configuration](https://smallstep.com/docs/step-ca/configuration/)
- bind 9 reference: [9.20](https://bind9.readthedocs.io/en/v9.20.24/reference.html) ([update-policy](https://bind9.readthedocs.io/en/v9.20.24/reference.html#dynamic-update-policies))
- Argo CD 3.5: [TLS configuration](https://argo-cd.readthedocs.io/en/release-3.5/operator-manual/tls/)
- Broadcom (VCF 9.1): [Deploy an Argo CD Instance on a Supervisor without VCF Automation](https://techdocs.broadcom.com/us/en/vmware-cis/vcf/vcf-service-administration-and-development/9-1/using-argo-cd-service/deploying-and-managing-an-argo-cd-instance-as-a-supervisor-service/deploy-and-argo-cd-instance-on-a-supervisor-without-vcf-automation.html)

Back to [README](../README.md).
