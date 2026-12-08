# Operations and observability

All optional. Monitoring needs Helm ([Getting started](GET-STARTED.md)) or ArgoCD ([GitOps and
CI/CD](GITOPS-CICD.md)); observability needs monitoring and Helm.

| guide | what it is |
|---|---|
| [Certificates for your apps: choose an option](CERTIFICATES.md) | which of three ways gives your apps a certificate their users trust: your organization's ACME CA, the CA Cluster Issuer service, or a CA in one vSphere Namespace (the first has no guide yet) |
| [Trusted certificates for ArgoCD from your own ACME CA, end to end](ACME-ARGOCD.md) | the order of work, by role, from your ACME CA and DNS zone to ArgoCD's web page serving a certificate your clients trust, with links to each step and the values that must match |
| [Harbor with a certificate from your ACME CA, end to end](ACME-HARBOR.md) | the order of work, by role, from your ACME CA and DNS zone to Harbor serving a certificate that your clients and VKS nodes trust, the blocks that request it on the Supervisor, and its renewal by a vCenter administrator |
| [Sign certificates with the CA Cluster Issuer service](CA-CLUSTERISSUER.md) | a Supervisor Service that signs certificates with an intermediate CA of your own for the apps of every vSphere Namespace of a Supervisor that one team uses (not in a VKS cluster) |
| [Sign certificates with your own CA in one vSphere Namespace](CA-ISSUER-NAMESPACE.md) | an intermediate CA of your own in one vSphere Namespace, and certificates from it for the apps that run there (not in a VKS cluster) |
| [Run a small ACME CA (only if you have none)](ACME-CA.md) | step-ca on one Linux server outside every VKS cluster, signing for one zone only after cert-manager proved the name in DNS, with a root CA whose key stays offline |
| [Run a DNS zone for your ACME CA (only if you have none)](ACME-DNS.md) | bind on the CA's server for the CA's zone, with one DNS key for each app namespace that may prove only the names granted to it |
| [Headlamp: a web console for a VKS cluster](HEADLAMP.md) | Broadcom's Headlamp add-on, logging in with your own SSO token, optional accounts with the least rights and tokens for them, optional access by name through Contour, and the Prometheus and Kubescape plugins |
| [Monitor a VKS cluster](MONITORING.md) | Prometheus, Alertmanager and Grafana in a VKS cluster, from the upstream kube-prometheus-stack chart, with Helm or ArgoCD |
| [Send a VKS cluster's logs to VCF Operations](LOGGING.md) | Broadcom's Fluent Bit add-on, sending the cluster's logs over HTTPS to Log Management in VCF Operations |
| [See a VKS cluster's logs and traces in Grafana](OBSERVABILITY.md) | Loki and Jaeger in the cluster, Broadcom's Fluent Bit add-on sending logs to Loki, a sample app with linked logs and traces, and the cluster in VCF Operations |

On one cluster use either MONITORING.md or the Prometheus add-on of HEADLAMP.md step 11.1, not
both. Logging and Observability share one Fluent Bit add-on; each guide's step says how to
keep the other's output.

## Tested on

Where each guide in this group was run, on which OS and with which versions: [Tested on](TESTED.md#operations-and-observability).

Back to [README](../README.md).
