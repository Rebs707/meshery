# Vault Config Operator

> Collaborative and visual infrastructure as design for Vault Config Operator

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Category:** Provisioning / Key Management

## Components (99)

The Meshery model for Vault Config Operator supports the following components.

- auth-engine-mount
- database-secret-engine-config
- database-secret-engine-role
- database-secret-engine-static-role
- git-hub-secret-engine-config
- git-hub-secret-engine-role
- jwtoidc-auth-engine-config
- jwtoidc-auth-engine-role
- kubernetes-auth-engine-config
- kubernetes-auth-engine-role
- kubernetes-secret-engine-config
- kubernetes-secret-engine-role
- ldap-auth-engine-config
- ldap-auth-engine-group
- password-policy
- pki-secret-engine-config
- pki-secret-engine-role
- quay-secret-engine-config
- quay-secret-engine-role
- quay-secret-engine-static-role
- rabbit-mq-secret-engine-config
- rabbit-mq-secret-engine-role
- random-secret
- secret-engine-mount
- vault-secret
- policy
- group-alias
- group
- azure-auth-engine-config
- azure-auth-engine-role
- azure-secret-engine-config
- gcp-auth-engine-config
- gcp-auth-engine-role
- gcp-auth-engine-role
- azure-secret-engine-role
- cert-auth-engine-config
- cert-auth-engine-role
- cert-auth-engine-role
- audit-request-header
- audit
- entity
- entity-alias
- identity-oidc-assignment
- identity-oidc-client
- identity-oidc-provider
- identity-oidc-scope
- identity-token-config
- identity-token-key
- identity-token-role
- identity-token-role
- namespace
- ali-cloud-auth-engine-role
- app-role-auth-engine-role
- aws-auth-engine-client-config
- aws-auth-engine-identity-config
- aws-auth-engine-role
- aws-secret-engine-config
- aws-secret-engine-role
- cf-auth-engine-config
- cf-auth-engine-role
- consul-secret-engine-config
- consul-secret-engine-role
- gcp-secret-engine-config
- gcp-secret-engine-roleset
- gcp-secret-engine-static-account
- git-hub-auth-engine-config
- git-hub-auth-engine-team-map
- git-hub-auth-engine-user-map
- kerberos-auth-engine-config
- kerberos-auth-engine-group
- kerberos-auth-engine-ldap-config
- ldap-secret-engine-config
- ldap-secret-engine-dynamic-role
- ldap-secret-engine-static-role
- mongo-db-atlas-secret-engine-config
- mongo-db-atlas-secret-engine-role
- nomad-secret-engine-config
- nomad-secret-engine-role
- oci-auth-engine-config
- oci-auth-engine-role
- okta-auth-engine-config
- okta-auth-engine-group
- radius-auth-engine-config
- radius-auth-engine-user
- ssh-secret-engine-config
- ssh-secret-engine-role
- terraform-cloud-secret-engine-config
- terraform-cloud-secret-engine-role
- totp-secret-engine-key
- transit-secret-engine-key
- userpass-auth-engine-user
- cors-config
- key-rotation-config
- lease-count-quota
- logger-config
- quota-config
- rate-limit-quota
- rotation-policy
- ui-custom-header

## What are Meshery Models and Components?

Meshery Models and Components represent the fundamental building blocks of your infrastructure. Use them to define the structure and configuration of your infrastructure and deployments by incorporating their use into a Design. Think of Designs as blueprints or templates that encapsulate everything from network configurations to service definitions.

Learn more about [Models](/docs-preview/pr-preview/pr-1/concepts/logical/models/), [Components](/docs-preview/pr-preview/pr-1/concepts/logical/components/), [Relationships](/docs-preview/pr-preview/pr-1/concepts/logical/relationships/), and [Designs](/docs-preview/pr-preview/pr-1/concepts/logical/designs/).

## What is the Meshery Registry

The Meshery Registry is a vital component within Meshery, serving as a centralized repository for managing a diverse range of cloud and cloud native resources. It stores and organizes crucial information such as models, categories, components, and relationships, enabling efficient interaction and utilization of these resources within the Meshery ecosystem. You can conveniently access and manage registry data through Meshery UI, and through Meshery CLI ([mesheryctl registry](/docs-preview/pr-preview/pr-1/reference/mesheryctl/registry/)).

Learn more about the [Registry](/docs-preview/pr-preview/pr-1/concepts/logical/registry/).

## Related Models in Provisioning

- [Accurate](/docs-preview/pr-preview/pr-1/extensions/models/accurate/)
- [Akri](/docs-preview/pr-preview/pr-1/extensions/models/akri/)
- [Amazon Web Services](/docs-preview/pr-preview/pr-1/extensions/models/aws/)
- [AMD GPU](/docs-preview/pr-preview/pr-1/extensions/models/amd-gpu/)
- [APISIX](/docs-preview/pr-preview/pr-1/extensions/models/apisix/)
- [Athenz](/docs-preview/pr-preview/pr-1/extensions/models/athenz/)
- [AWS Applilcation Autoscaling](/docs-preview/pr-preview/pr-1/extensions/models/aws-applicationautoscaling-controller/)
- [AWS EC2](/docs-preview/pr-preview/pr-1/extensions/models/aws-ec2-controller/)
- [AWS Elastic Container Registry](/docs-preview/pr-preview/pr-1/extensions/models/aws-ecr-controller/)
- [AWS Elastic Container Service](/docs-preview/pr-preview/pr-1/extensions/models/aws-ecs-controller/)
- [AWS MemoryDB for Redis](/docs-preview/pr-preview/pr-1/extensions/models/aws-memorydb-controller/)
- [AWS Node Termination Handler](/docs-preview/pr-preview/pr-1/extensions/models/aws-node-termination-handler-2/)
- [Azure Active Directory (AAD)](/docs-preview/pr-preview/pr-1/extensions/models/aad-pod-identity/)
- [Azure Compute](/docs-preview/pr-preview/pr-1/extensions/models/azure-compute/)
- [Azure Container Instance](/docs-preview/pr-preview/pr-1/extensions/models/azure-container-instance/)
- [Azure Container Registry](/docs-preview/pr-preview/pr-1/extensions/models/azure-container-registry/)
- [Azure Container Service](/docs-preview/pr-preview/pr-1/extensions/models/azure-container-service/)
- [Azure Data Factory](/docs-preview/pr-preview/pr-1/extensions/models/azure-data-factory/)
- [Azure Data Protection](/docs-preview/pr-preview/pr-1/extensions/models/azure-data-protection/)
- [Azure Orkestra](/docs-preview/pr-preview/pr-1/extensions/models/azureorkestra/)
- [Azure Red Hat OpenShift](/docs-preview/pr-preview/pr-1/extensions/models/azure-red-hat-openshift/)
- [Azure Resources](/docs-preview/pr-preview/pr-1/extensions/models/azure-resources/)
- [Capsule Proxy](/docs-preview/pr-preview/pr-1/extensions/models/capsule-proxy/)
- [cert-manager](/docs-preview/pr-preview/pr-1/extensions/models/cert-manager/)
- [Cloud Custodian](/docs-preview/pr-preview/pr-1/extensions/models/cloud-custodian/)
- [Curiefense](/docs-preview/pr-preview/pr-1/extensions/models/curiefense/)
- [Devstream](/docs-preview/pr-preview/pr-1/extensions/models/devstream/)
- [Dex](/docs-preview/pr-preview/pr-1/extensions/models/dex/)
- [Dragonfly](/docs-preview/pr-preview/pr-1/extensions/models/dragonfly/)
- [EDP Argocd Operator](/docs-preview/pr-preview/pr-1/extensions/models/edp-argocd-operator/)
- [EDP Component Operator](/docs-preview/pr-preview/pr-1/extensions/models/edp-component-operator/)
- [EDP Install](/docs-preview/pr-preview/pr-1/extensions/models/edp-install/)
- [EPAM Delivery Platform](/docs-preview/pr-preview/pr-1/extensions/models/admin-console-operator/)
- [External Secrets Operator](/docs-preview/pr-preview/pr-1/extensions/models/external-secrets-operator/)
- [Falco](/docs-preview/pr-preview/pr-1/extensions/models/falco/)
- [Flyte Sandbox](/docs-preview/pr-preview/pr-1/extensions/models/flyte-sandbox/)
- [Google Cloud Platform](/docs-preview/pr-preview/pr-1/extensions/models/gcp/)
- [Harbor Operator](/docs-preview/pr-preview/pr-1/extensions/models/harbor-operator/)
- [Hexa](/docs-preview/pr-preview/pr-1/extensions/models/hexa/)
- [Identity Manager](/docs-preview/pr-preview/pr-1/extensions/models/identity-manager/)
- [in-toto](/docs-preview/pr-preview/pr-1/extensions/models/in-toto/)
- [Jfrog Distribution](/docs-preview/pr-preview/pr-1/extensions/models/distribution/)
- [Karpenter](/docs-preview/pr-preview/pr-1/extensions/models/karpenter/)
- [Keylime](/docs-preview/pr-preview/pr-1/extensions/models/keylime/)
- [Kubedl](/docs-preview/pr-preview/pr-1/extensions/models/kubedl/)
- [Kubeform Provider AWS](/docs-preview/pr-preview/pr-1/extensions/models/kubeform-provider-aws/)
- [Kubegems](/docs-preview/pr-preview/pr-1/extensions/models/kubegems/)
- [Kubegems Edge](/docs-preview/pr-preview/pr-1/extensions/models/kubegems-edge/)
- [Kubegems Installer](/docs-preview/pr-preview/pr-1/extensions/models/kubegems-installer/)
- [Kubegems Local](/docs-preview/pr-preview/pr-1/extensions/models/kubegems-local/)
- [Kubegems Models](/docs-preview/pr-preview/pr-1/extensions/models/kubegems-models/)
- [Kubernetes UI Server](/docs-preview/pr-preview/pr-1/extensions/models/kube-ui-server/)
- [Kubeslice Worker](/docs-preview/pr-preview/pr-1/extensions/models/kubeslice-worker/)
- [Kyverno Monitor](/docs-preview/pr-preview/pr-1/extensions/models/kyverno-monitor/)
- [Kyverno Operator](/docs-preview/pr-preview/pr-1/extensions/models/kyverno-operator/)
- [Notary](/docs-preview/pr-preview/pr-1/extensions/models/notary/)
- [ondat-operator](/docs-preview/pr-preview/pr-1/extensions/models/ondat-operator/)
- [Rook Ceph Cluster](/docs-preview/pr-preview/pr-1/extensions/models/rook-ceph-cluster/)
- [supabase](/docs-preview/pr-preview/pr-1/extensions/models/supabase/)
- [Superedge](/docs-preview/pr-preview/pr-1/extensions/models/superedge/)
- [Teller](/docs-preview/pr-preview/pr-1/extensions/models/teller/)
- [Tenant Operator](/docs-preview/pr-preview/pr-1/extensions/models/tenant-operator/)
- [Terraform](/docs-preview/pr-preview/pr-1/extensions/models/terraform/)
- [Tinkerbell](/docs-preview/pr-preview/pr-1/extensions/models/tinkerbell/)
- [Tuf](/docs-preview/pr-preview/pr-1/extensions/models/tuf/)
- [Vald Helm Operator](/docs-preview/pr-preview/pr-1/extensions/models/vald-helm-operator/)
- [Vault Operator](/docs-preview/pr-preview/pr-1/extensions/models/vault-operator/)
- [Vault Secrets](/docs-preview/pr-preview/pr-1/extensions/models/vault-secrets/)
