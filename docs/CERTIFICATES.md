# Certificates for your apps: choose an option

**Is the app in a VKS cluster? Option A is yours; it has no guide yet.**

An app that answers over HTTPS needs a certificate that its users' browsers and tools trust. This
page helps you choose one of three ways to get such certificates from your own CA (certificate
authority). With each of them cert-manager requests the certificate, keeps it in a Secret for the
app, and renews it. Words like *ACME*, *Issuer* and *intermediate CA* are in the
[Glossary](GLOSSARY.md).

<a id="which-option-for-which-customer"></a>

**Which option for which customer:**

| the certificate is for | the option | why this option |
|---|---|---|
| apps in a VKS cluster | **A. Your organization's ACME CA** (recommended; no guide yet) | no CA key is in the cluster; the DNS administrator decides, name by name, who gets a certificate (if your CA accepts only the dns-01 challenge) |
| apps in every vSphere Namespace of a Supervisor that one team uses (single tenant), not in a VKS cluster | **B. The CA Cluster Issuer service**: [CA-CLUSTERISSUER.md](CA-CLUSTERISSUER.md) | one Supervisor service signs for all vSphere Namespaces; every user with **Can edit** or **Owner** on any of them gets any certificate they ask for |
| apps that run in one vSphere Namespace, not in a VKS cluster | **C. A CA in the vSphere Namespace**: [CA-ISSUER-NAMESPACE.md](CA-ISSUER-NAMESPACE.md) | nothing to install; the CA key is readable by the users with **Can edit** or **Owner** on that namespace and the vSphere administrator |
| Harbor | **A. Your organization's ACME CA**, with the Supervisor's cert-manager: [ACME-HARBOR.md](ACME-HARBOR.md) | no CA key is on the Supervisor; the DNS administrator grants Harbor's name to the DNS key of Harbor's namespace; after each renewal a vCenter administrator gives Harbor the new certificate |
| Harbor, without an ACME CA | none of the three: [HARBOR.md step 13](HARBOR.md#13-use-your-organizations-certificate-optional) | Harbor takes certificate files from your certificate team |
| the web page of ArgoCD | **A. Your organization's ACME CA**, with the Supervisor's cert-manager: [ARGOCD.md step 12](ARGOCD.md#12-use-a-certificate-from-your-acme-ca) | no CA key is on the Supervisor; the DNS administrator grants the ArgoCD host name to the namespace's DNS key |
| the web page of vCenter or the Supervisor | none of the three | not covered by these guides yet |

Option A has no guide yet for apps in a VKS cluster: ask your certificate team whether they run an ACME CA that accepts only
the dns-01 challenge. Do not use B or C instead for apps in a VKS cluster: their certificates are
Secrets on the Supervisor, which an app in a VKS cluster does not see.

ArgoCD's web page uses option A with the Supervisor's cert-manager instead of the add-on:
[ARGOCD.md step 12](ARGOCD.md#12-use-a-certificate-from-your-acme-ca).
The whole order of work, from your CA and DNS zone to ArgoCD: [ACME-ARGOCD.md](ACME-ARGOCD.md).
Harbor uses option A the same way, in its own namespace on the Supervisor: [ACME-HARBOR.md](ACME-HARBOR.md).

For Keycloak, Nexus, Gitea and Octopus you need no option: [KEYCLOAK-VKS.md](KEYCLOAK-VKS.md),
[NEXUS.md](NEXUS.md), [GITEA.md](GITEA.md) (its optional HTTPS step) and [OCTOPUS.md](OCTOPUS.md)
each make a CA of their own. Each is one more CA for clients to trust; your root CA does not sign
them.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="img/certificates/which-certificate-dark.svg">
  <img src="img/certificates/which-certificate-light.svg" width="1200" alt="A chart for vCenter administrators that picks the way to get certificates for apps. Find the row of the place your app runs in. A, recommended, no guide yet: apps in a VKS cluster use your organization's ACME CA; each app namespace has a DNS key and gets only the names the DNS administrator granted to that key, if your CA accepts only the dns-01 challenge; the CA key is on the CA server, never in the cluster; you run an ACME CA, a DNS server that takes signed updates and the cert-manager add-on. ArgoCD's web page and Harbor also use option A, with the Supervisor's cert-manager. B, single tenant only: apps in every vSphere Namespace of a Supervisor, not in VKS clusters, use the CA Cluster Issuer service; every Can edit or Owner user of any vSphere Namespace gets any name they ask for, and only clients refuse a name outside the zone; the CA key is on the Supervisor and in vCenter's record of the service; you run one Supervisor service, and the key of your root CA is kept offline. C, one vSphere Namespace: apps that run in it, not in VKS clusters, use a CA in that namespace; every Can edit or Owner user there gets any name they ask for, and only clients refuse a name outside the zone; the CA key is in a Secret that they and the vSphere administrator can read and Can view users cannot; nothing is installed, and the key of your root CA is kept offline. Harbor without an ACME CA, vCenter and the Supervisor use none of the three; Harbor then takes certificate files from your certificate team, vCenter and the Supervisor are not covered by these guides yet. A band shows the order of trust: the root CA, whose key is kept off every server, signs the intermediate CA, which signs the app's certificate. Three boxes say: trust the root CA on each client, never the intermediate CA; only clients can check the limits of the intermediate CA, cert-manager does not; expect no way to take a certificate back, so it works until it ends. Footnotes say who can read the DNS keys of option A, that a refused request can hold up others, and which clients were tested.">
</picture>

## Compare the options

Three words the table uses:

- **zone**: the part of your DNS under one name, such as `apps.example.com`;
- **DNS key**: a secret shared with the DNS server (a TSIG key); the DNS administrator says which
  names each key may change;
- **signed update**: a change to the zone, sent with such a key; the DNS server refuses it for any
  other name.

| | A. ACME CA | B. CA Cluster Issuer service | C. CA in a vSphere Namespace |
|---|---|---|---|
| who it serves | apps of one namespace of a VKS cluster | apps in every vSphere Namespace, not in VKS clusters | vSphere Pods (tested) of one vSphere Namespace, not VKS clusters |
| who can request | whoever can create Certificates in the app namespace | **Can edit** or **Owner** users of any vSphere Namespace of the Supervisor | **Can edit** or **Owner** users of that vSphere Namespace |
| for which names | those granted to the namespace's DNS key | any name they ask for | any name they ask for |
| what stops other names | the DNS server refuses the key, so the CA does not sign (if your CA accepts only the dns-01 challenge) | only clients: OpenSSL, Go, Java and GnuTLS refuse a name outside the zone (tested); Windows and browsers not tested | only clients, as for B |
| where the CA key is | on your CA server, not in the cluster | on the Supervisor, and in vCenter's record of the service | in a Secret of the vSphere Namespace |
| who reads it | your CA's administrators | the vSphere administrator, from vCenter's record. Not tested: users with the **Manage Supervisor Services on Supervisors** privilege, vCenter's backups, Supervisor backups | **Can edit** and **Owner** users of that namespace, and the vSphere administrator; not **Can view**. Not tested: Supervisor backups |
| what you run | an ACME CA, a DNS server that takes signed updates, the cert-manager add-on in the VKS cluster | one Supervisor service; your root CA's key, kept offline | your root CA's key, kept offline |
| what it needs | a CA that accepts only the dns-01 challenge; a DNS key and granted names for each app namespace | a vSphere administrator; the service file from Broadcom's support portal | a **Can edit** or **Owner** user of the namespace |
| renewal, taking back | cert-manager renews it while the CA and the DNS server answer; with the CA tested, a certificate works until it ends | cert-manager renews it while the service is installed; nothing takes it back, unless you run a revocation service | cert-manager renews it; nothing takes it back, unless you run a revocation service |

Where a guide was tested: [TESTED.md](TESTED.md#operations-and-observability). Broadcom's CA
Cluster Issuer page says to use it in single-tenant environments only, and an Issuer of one
namespace (option C) where tenants share the Supervisor.

## A. Your organization's ACME CA (recommended)

For apps in VKS clusters, when your organization has, or can run, a CA that speaks ACME.
cert-manager proves that it controls the name by writing a record into your DNS zone (the dns-01
challenge); the CA reads the record and signs. Each app namespace has its own DNS key.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 600}}}%%
flowchart LR
  subgraph cluster["VKS cluster"]
    cm["cert-manager"] -- "Secret" --> app["App"]
  end
  ca["ACME CA<br>holds the CA key"]
  dns["Your DNS server"]
  cm -- "1 asks for a name" --> ca
  cm -- "2 writes the record<br>with the DNS key" --> dns
  ca -- "3 reads the record" --> dns
  ca -- "4 certificate" --> cm
```

What you accept:

- whoever can read the DNS key can get every name granted to it: users with edit rights, or who
  may run pods, in the app namespace; anyone who reads its backups; every administrator of the
  cluster, which includes **Can edit** and **Owner** users of its vSphere Namespace and tools such
  as ArgoCD. ArgoCD's own DNS key is a Secret of the vSphere Namespace that runs ArgoCD: its
  **Can edit** and **Owner** users and the vSphere administrator can read it, **Can view** users
  cannot. Harbor's is a Secret of Harbor's namespace on the Supervisor (`svc-harbor-…`). A vCenter
  administrator can read it; a **Can edit** user of another vSphere Namespace cannot;
- on upstream cert-manager (the add-on was not tested), a request that stays refused holds up that
  name in the whole cluster until someone releases it, and 60 such requests hold up every ACME
  request in the cluster;
- the certificate's Secret has no `ca.crt`: an app that needs your root CA gets it another way.

## B. The CA Cluster Issuer service (single tenant only)

For apps in the vSphere Namespaces of a Supervisor, not in VKS clusters, where every user with
**Can edit** or **Owner** may hold a certificate for any name under your apps' zone. You give the
service an intermediate CA; the Supervisor's cert-manager signs with it.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 600}}}%%
flowchart LR
  vc["vCenter<br>keeps a copy of the CA key"]
  subgraph sup["Supervisor"]
    cm["ClusterIssuer<br>signs with the CA key"]
    one["vSphere Namespace"]
    two["another<br>vSphere Namespace"]
    one -- "any name" --> cm
    two -- "any name" --> cm
  end
  vc -- "installs the service" --> cm
```

What you accept: none of their requests is refused, also in namespaces made later; vCenter keeps
the CA key in its record of the service while the service is installed, and backups made then may
hold it longer (not tested); after an uninstall the certificates cannot renew. After you replace
the intermediate CA, each certificate must be renewed to be signed by the new one. Steps:
[CA-CLUSTERISSUER.md](CA-CLUSTERISSUER.md).

## C. A CA in the vSphere Namespace

An app in a VKS cluster cannot use it. For apps that run in one vSphere Namespace whose users with
**Can edit** or **Owner** you trust with the whole zone. You put an intermediate CA in a Secret of
the namespace; the Supervisor's cert-manager signs with it, for that namespace only.

```mermaid
%%{init: {"flowchart": {"htmlLabels": false, "wrappingWidth": 600}}}%%
flowchart LR
  root["Your root CA<br>key kept offline"]
  subgraph ns["vSphere Namespace"]
    key["Secret:<br>intermediate CA and its key"] --> iss["Issuer"]
    iss -- "Secret" --> app["App"]
  end
  root -- "signs the intermediate CA" --> key
```

What you accept: every user with **Can edit** or **Owner** on the namespace can read the
intermediate CA's key, and so can the vSphere administrator; whoever reads it can sign any name in
the zone. A copied key works until the intermediate CA ends. Steps:
[CA-ISSUER-NAMESPACE.md](CA-ISSUER-NAMESPACE.md).

## What all three share

- **Your root CA.** Its key signs intermediate CAs only, and stays off every server. Clients trust
  the root CA's certificate, never the intermediate CA: Java, when it trusts the intermediate CA
  itself, checks none of its limits.
- **The intermediate CA's limits.** Make it valid only for TLS server certificates, for names
  under your apps' zone, for no IP address, and unable to sign a further CA (the guides of options B
  and C do); ask for the same limits on the intermediate CA of your ACME CA. Never put the name of
  vCenter, the Supervisor or your identity provider in any of these zones, and never the name of
  Harbor or ArgoCD in a zone of option B or C: there, whoever may request gets every name in the
  zone. Option A's zone may hold the name of Harbor or ArgoCD when your CA accepts only the dns-01
  challenge and the DNS administrator grants that one name to the one DNS key of the vSphere
  Namespace that runs it, and to no other key (no grant for the whole zone or a wildcard). The
  limits stop names outside the zone; inside it, only these grants stop another namespace.
  cert-manager does not check the limits; only clients can. OpenSSL, Go, Java and GnuTLS refuse a
  DNS name outside the zone (tested, with only the root CA trusted); Java and GnuTLS do not check
  the limit to TLS servers; Windows and browsers were not tested.
- **A zone of its own for each option and namespace.** Give option A, option B, and each vSphere
  Namespace that uses option C its own zone, never one inside another: for example
  `k8s.example.com` for option A and `team-a.example.com` for a namespace. A replacement
  intermediate CA keeps its zone. Where two zones overlap, whoever can use one CA gets names the
  other one's administrator never granted: with option C, **Can edit** and **Owner** users of that
  namespace; with option B, those of any vSphere Namespace. Clients accept them for the names both
  zones hold (tested with OpenSSL and Go). A second root CA does not change that for a client that
  trusts both.
- **Trust on the clients.** On each machine whose browser opens the apps, trust the root CA once:
  [USER-IDP-LOGIN.md step
  2](USER-IDP-LOGIN.md#2-trust-the-cas-once-on-the-machine-whose-browser-you-sign-in-with), with
  `CA_FILE` set to the root CA's certificate.
- **A renewed certificate.** cert-manager writes it to the same Secret. An app that reads the
  Secret only when it starts must be restarted. ArgoCD does not take a renewed certificate by
  itself: [ARGOCD.md step 12.5](ARGOCD.md#125-renewal) after each renewal. Harbor does not either:
  [ACME-HARBOR.md step 11](ACME-HARBOR.md#11-renewal) after each renewal.

## References

**Official Broadcom and cert-manager documentation for this page**

- Broadcom (vSphere TMM): [CA Cluster Issuer configuration](https://github.com/vsphere-tmm/Supervisor-Services/blob/main/caclusterissuer/README.md) (single-tenant environments only)
- cert-manager: [ACME](https://cert-manager.io/docs/configuration/acme/), [CA issuer](https://cert-manager.io/docs/configuration/ca/) (limits are not checked when it signs), [Issuer and ClusterIssuer](https://cert-manager.io/docs/concepts/issuer/), [Certificate resource](https://cert-manager.io/docs/usage/certificate/) (renewal)

Back to [README](../README.md).
