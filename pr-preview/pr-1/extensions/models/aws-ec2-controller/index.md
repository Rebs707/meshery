# AWS EC2

> Collaborative and visual infrastructure as design for AWS EC2

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Category:** Provisioning / Compute

## Components (26)

The Meshery model for AWS EC2 supports the following components.

- field-export
- adopted-resource
- dhcp-options
- elastic-ip-address
- flow-log
- instance
- internet-gateway
- nat-gateway
- network-acl
- route-table
- security-group
- subnet
- transit-gateway
- vpc
- vpc-endpoint
- vpc-peering-connection
- vpc-endpoint-service-configuration
- capacity-reservation
- capacity-reservation
- launch-template
- transit-gateway-vpc-attachment
- transit-gateway-vpc-attachment
- iam-role-selector
- managed-prefix-list
- egress-only-internet-gateway
- egress-only-internet-gateway

<h1>How to Deploy AWS EC2 Instances with Meshery</h1>
<p>
  Learn how to configure, deploy, and manage AWS EC2 instances using Meshery.
  In order to manage AWS resources, Meshery uses
  <a
    href="https://aws.amazon.com/blogs/containers/aws-controllers-for-kubernetes-ack/"
    >AWS Controllers for Kubernetes (ACK)</a
  >. ACK facilitates the bridge between Kubernetes and AWS services, enabling
  Meshery to manage AWS resources and Meshery enabling you to benefit from the
  enhanced experience that Meshery and its extensions offer.
</p>

<p>
  To get started, you'll connect your Kubernetes cluster to Meshery. Using
  pre-configured designs available in the
  <a href="https://meshery.io/catalog">Meshery Catalog</a>, you'll then
  configure the EC2 controller with AWS credentials, deploy essential resources
  (li`e VPCs, subnets, and security groups) to create the network topology for
  your EC2 instance. Finally, you'll deploy the instance itself and verify its
  status through the AWS Management Console or Meshery.
</p>

<p>
  <a href="https://docs.meshery.io/guides/tutorials/aws/deploy-aws-ec2-instances-with-meshery"
    >Read the full guide on deploying AWS EC2 instances with Meshery ➔</a
  >
</p>

## What are Meshery Models and Components?

Meshery Models and Components represent the fundamental building blocks of your infrastructure. Use them to define the structure and configuration of your infrastructure and deployments by incorporating their use into a Design. Think of Designs as blueprints or templates that encapsulate everything from network configurations to service definitions.

Learn more about [Models](/docs-preview/pr-preview/pr-1/concepts/logical/models/), [Components](/docs-preview/pr-preview/pr-1/concepts/logical/components/), [Relationships](/docs-preview/pr-preview/pr-1/concepts/logical/relationships/), and [Designs](/docs-preview/pr-preview/pr-1/concepts/logical/designs/).

## What is the Meshery Registry

The Meshery Registry is a vital component within Meshery, serving as a centralized repository for managing a diverse range of cloud and cloud native resources. It stores and organizes crucial information such as models, categories, components, and relationships, enabling efficient interaction and utilization of these resources within the Meshery ecosystem. You can conveniently access and manage registry data through Meshery UI, and through Meshery CLI ([mesheryctl registry](/docs-preview/pr-preview/pr-1/reference/mesheryctl/registry/)).

Learn more about the [Registry](/docs-preview/pr-preview/pr-1/concepts/logical/registry/).

## Designs containing AWS EC2

- [example project](https://meshery.io/catalog/deployment/example-project-045bdba0-bc55-4bf8-8e54-1ae05ebd671c)
- [3-Tier Architecture](https://meshery.io/catalog/deployment/3-tier-architecture-0e64cfa4-c8a4-4155-a8b1-bf21aa9e5107)
- [VPC-WORKFLOW-DESIGN](https://meshery.io/catalog/deployment/vpc-workflow-design-2f7597bd-9713-461e-b64f-c571415d2a86)
- [Exam Portal with Real-Time Leaderboard (AWS)](https://meshery.io/catalog/deployment/exam-portal-with-real-time-leaderboard-aws-3cf2d3a4-460f-44a0-8efc-bfc5b5ae661c)
- [aws-infra](https://meshery.io/catalog/deployment/aws-infra-8ee7c57f-66bf-4b50-83d0-7960145b74e5)
- [EC2-CONTROLLER-DESIGN](https://meshery.io/catalog/deployment/ec2-controller-design-8f7e1431-3885-4ebf-9ef7-d2ec64bd4eb5)
- [AWS Architecture Starter Template](https://meshery.io/catalog/deployment/aws-architecture-starter-template-a3be228c-f7fe-4b12-9aa7-9fa00e14bc1a)
- [EC2-INSTANCES](https://meshery.io/catalog/deployment/ec2-instances-cca2fb89-48e1-419d-8e1b-e69e1e12931a)
- [EC2-CONTROLLER](https://meshery.io/catalog/deployment/ec2-controller-df959bcd-09c8-40b1-bf58-47ad6be30cd7)
- [Load Balanced AWS Architecture](https://meshery.io/catalog/traffic-management/load-balanced-aws-architecture-8ba4a8da-9455-4079-a771-388eb5a14a21)

## Related Models in Provisioning

- [Accurate](/docs-preview/pr-preview/pr-1/extensions/models/accurate/)
- [Akri](/docs-preview/pr-preview/pr-1/extensions/models/akri/)
- [Amazon Web Services](/docs-preview/pr-preview/pr-1/extensions/models/aws/)
- [AMD GPU](/docs-preview/pr-preview/pr-1/extensions/models/amd-gpu/)
- [APISIX](/docs-preview/pr-preview/pr-1/extensions/models/apisix/)
- [Athenz](/docs-preview/pr-preview/pr-1/extensions/models/athenz/)
- [AWS Applilcation Autoscaling](/docs-preview/pr-preview/pr-1/extensions/models/aws-applicationautoscaling-controller/)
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
- [Vault Config Operator](/docs-preview/pr-preview/pr-1/extensions/models/vault-config-operator/)
- [Vault Operator](/docs-preview/pr-preview/pr-1/extensions/models/vault-operator/)
- [Vault Secrets](/docs-preview/pr-preview/pr-1/extensions/models/vault-secrets/)
