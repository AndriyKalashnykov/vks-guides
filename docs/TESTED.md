# Tested on

Where each guide was run, by group; each group's page lists its guides and the order to follow.

✅ every block run, with each result its **Expect:** names for the guide's path and each "run it again"
the text asks for; "part" some of that run; — not run; n/a the guide does not apply there (the reason is
under the table). A guide with no blocks: ✅ every step clicked, "part" some steps clicked, in Chrome on
that OS. A block counts as run when its current text was pasted into an interactive shell (Windows:
pasted into PowerShell 5.1, or run as a `.ps1` file there) and its output matched its **Expect:**. A ✅
whose note under its table names blocks that were not run there counts every other block.
The WSL column covers the blocks run inside WSL (Ubuntu-24.04, as root); the block that installs WSL
itself (PREREQS, `wsl --install`) has not met its **Expect:** yet, so PREREQS is part in the Windows column.

On VCF 9.1.1 with VKS 3.8.0 (Kubernetes v1.37.1), on amd64 machines.
Not run with these versions: macOS, Debian, Windows 10 and 11, Arm machines.

## Getting started

Group page: [Getting started](GET-STARTED.md).

| guide | Ubuntu (bash) | AlmaLinux 10 (bash) | Photon OS 5 (bash) | Arch Linux (bash) | Windows Server 2025 (PowerShell 5.1) | WSL 2 Ubuntu on Windows Server 2025 (bash, as root) |
|---|---|---|---|---|---|---|
| [Prerequisites](PREREQS.md) | ✅ | ✅ | ✅ | ✅ | part | ✅ |
| [Install kubectl](KUBECTL.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Install the VCF CLI](VCF.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Log in to the Supervisor and a VKS cluster](SUPERVISOR-LOGIN.md) | ✅ | ✅ | ✅ | ✅ | ✅ | part |
| [Log in to a VKS cluster you were given access to](USER-LOGIN.md) | ✅ | ✅ | ✅ | ✅ | part | part |
| [Use your vSphere Namespace in the web page](USER-LCI.md) | part | — | — | — | — | n/a |
| [Use a kubeconfig file you were given](USER-KUBECONFIG.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Sign in with your organization's identity provider](USER-IDP-LOGIN.md) | part | part | part | part | part | part |
| [Kubeconfig files](KUBECONFIG.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Install Helm](HELM.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

n/a: USER-LCI is a web page; WSL has no browser of its own (use the Windows column).

## Identity and access

Group page: [Identity and access](ACCESS-SIGN-IN.md).

| guide | Ubuntu (bash) | AlmaLinux 10 (bash) | Photon OS 5 (bash) | Arch Linux (bash) | Windows Server 2025 (PowerShell 5.1) | WSL 2 Ubuntu on Windows Server 2025 (bash, as root) |
|---|---|---|---|---|---|---|
| [Give people and tools access to a VKS cluster](ADMIN-GRANT-ACCESS.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Give an identity provider group access to VKS clusters, through the Supervisor](ADMIN-GRANT-ACCESS-IDP.md) | part | part | part | part | part | — |
| [Run an OIDC identity provider in a VKS cluster](KEYCLOAK-VKS.md) | part | part | part | part | — | — |
| [OIDC sign-in on one VKS cluster, without the Supervisor](KEYCLOAK.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

## vSphere Namespaces and VKS clusters

Group page: [vSphere Namespaces and VKS clusters](CLUSTERS.md).

| guide | Ubuntu (bash) | AlmaLinux 10 (bash) | Photon OS 5 (bash) | Arch Linux (bash) | Windows Server 2025 (PowerShell 5.1) | WSL 2 Ubuntu on Windows Server 2025 (bash, as root) |
|---|---|---|---|---|---|---|
| [Create a vSphere Namespace](NAMESPACE.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Install Harbor](HARBOR.md) | part | — | — | — | — | — |
| [Create a VKS cluster](CLUSTER.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [VKS add-ons](ADDONS.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |

## Container images

Group page: [Container images](IMAGES.md).

| guide | Ubuntu (bash) | AlmaLinux 10 (bash) | Photon OS 5 (bash) | Arch Linux (bash) | Windows Server 2025 (PowerShell 5.1) | WSL 2 Ubuntu on Windows Server 2025 (bash, as root) |
|---|---|---|---|---|---|---|
| [Build a container image, push it to a registry and run it in a VKS cluster](IMAGE.md) | ✅ | ✅ | ✅ | ✅ | — | — |
| [Build a container image with docker, push it and run it (short version)](IMAGE-DOCKER.md) | ✅ | ✅ | ✅ | ✅ | n/a | — |

n/a: IMAGE-DOCKER is a docker-on-Linux walkthrough with no PowerShell blocks.

## GitOps and CI/CD

Group page: [GitOps and CI/CD](GITOPS-CICD.md).

| guide | Ubuntu (bash) | AlmaLinux 10 (bash) | Photon OS 5 (bash) | Arch Linux (bash) | Windows Server 2025 (PowerShell 5.1) | WSL 2 Ubuntu on Windows Server 2025 (bash, as root) |
|---|---|---|---|---|---|---|
| [ArgoCD](ARGOCD.md) | part | part | part | part | part | part |
| [Trusted certificates for ArgoCD from your own ACME CA, end to end](ACME-ARGOCD.md) | ✅ | — | — | — | — | — |
| [Run Nexus](NEXUS.md) | part | part | part | part | part | part |
| [Run Gitea](GITEA.md) | part | part | part | part | — | — |
| [Run Tekton](TEKTON.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Run GitLab](GITLAB.md) | part | — | — | — | — | — |
| [CI/CD with Gitea and Tekton](CICD.md) | — | — | — | — | — | — |
| [CI/CD with GitLab](CICD.md) | — | — | — | — | — | — |
| [Run Octopus Deploy](OCTOPUS.md) | part | part | part | part | part | part |
| [Promote releases with Octopus and ArgoCD](CD-OCTOPUS.md) | part | part | part | part | part | part |

ACME-ARGOCD has no blocks of its own: its cell is ✅ where ACME-CA, ACME-DNS and ARGOCD.md step 12 ran
with all their blocks.

## Operations and observability

Group page: [Operations and observability](OPERATE.md).

| guide | Ubuntu (bash) | AlmaLinux 10 (bash) | Photon OS 5 (bash) | Arch Linux (bash) | Windows Server 2025 (PowerShell 5.1) | WSL 2 Ubuntu on Windows Server 2025 (bash, as root) |
|---|---|---|---|---|---|---|
| [Sign certificates with the CA Cluster Issuer service](CA-CLUSTERISSUER.md) | part | part | part | — | n/a | part |
| [Sign certificates with your own CA](CA-ISSUER-NAMESPACE.md) | part | — | part | — | n/a | part |
| [Run a small ACME CA](ACME-CA.md) | ✅ | part | part | part | n/a | ✅ |
| [Run a DNS zone for your ACME CA](ACME-DNS.md) | ✅ | ✅ | ✅ | ✅ | ✅ | part |
| [Harbor with a certificate from your ACME CA, end to end](ACME-HARBOR.md) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| [Headlamp](HEADLAMP.md) | ✅ | ✅ | ✅ | ✅ | part | — |
| [Monitor a VKS cluster](MONITORING.md) | ✅ | ✅ | ✅ | ✅ | ✅ | — |
| [Send logs to VCF Operations](LOGGING.md) | — | — | — | — | — | — |
| [Logs and traces in Grafana](OBSERVABILITY.md) | part | part | part | part | — | — |

n/a: CA-CLUSTERISSUER, CA-ISSUER-NAMESPACE and ACME-CA have no PowerShell blocks; on Windows their blocks run in WSL (use the
WSL column).

ACME-CA and ACME-DNS: the blocks on the CA and DNS server install with apt, and count in the Ubuntu column. In the
other columns ✅ means the blocks on your own machine and on the root CA owner's machine ran there.
In the WSL column, four of ACME-CA's blocks on the root CA owner's machine were not run: *Type the passphrase of a
new root CA*, *Make the root CA*, *Type the root CA's passphrase* and *Sign the intermediate CA*, which need the root
CA's passphrase typed in that terminal; these runs could not type into WSL.

ACME-HARBOR: its ✅ also counts the blocks of the guides it sends you through, run in that column: in HARBOR.md
step 6's *Record the VKS cluster machines*, steps 8, 9 (*Save the CA*), 11, 12 (*Write the new name into the file*)
and, in step 13, *Write the certificate into the file* and *Restart Harbor's web server*; IMAGE.md steps 1 and 2
(docker); CICD.md steps 2 and 3; ACME-DNS.md's hand-over of the key; USER-IDP-LOGIN.md step 2. On
Windows, two of these were not run: IMAGE.md step 2's *Windows* block and USER-IDP-LOGIN.md step 2, which add a
root to your user's trusted root CAs; Windows asks you to confirm that with **Yes** on the desktop, and these runs
have no desktop. In WSL, USER-IDP-LOGIN.md step 2's *WSL* block ran (it copies the root CA to your Windows home
folder); the Windows line it then sends you to is the one not run on Windows.

Back to [README](../README.md).
