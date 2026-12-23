# Azure Network

> Collaborative and visual infrastructure as design for Azure Network

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Category:** Cloud Native Network / Networking Content Delivery

## Components (50)

The Meshery model for Azure Network supports the following components.

- application-gateway
- application-security-group
- bastion-host
- dns-forwarding-ruleset
- dns-forwarding-rule-sets-forwarding-rule
- dns-forwarding-rule-sets-virtual-network-link
- dns-resolver
- dns-resolvers-inbound-endpoint
- dns-resolvers-outbound-endpoint
- dns-zone
- dns-zones-aaaa-record
- dns-zones-a-record
- dns-zones-caa-record
- dns-zones-cname-record
- dns-zones-mx-record
- dns-zones-ns-record
- dns-zones-ptr-record
- dns-zones-srv-record
- dns-zones-txt-record
- load-balancer
- load-balancers-inbound-nat-rule
- nat-gateway
- network-interface
- network-security-group
- network-security-groups-security-rule
- private-dns-zone
- private-dns-zones-aaaa-record
- private-dns-zones-a-record
- private-dns-zones-cname-record
- private-dns-zones-mx-record
- private-dns-zones-ptr-record
- private-dns-zones-srv-record
- private-dns-zones-txt-record
- private-dns-zones-virtual-network-link
- private-endpoint
- private-endpoints-private-dns-zone-group
- private-link-service
- public-ip-address
- public-ip-prefix
- route-table
- route-tables-route
- traffic-manager-profile
- traffic-manager-profiles-azure-endpoint
- traffic-manager-profiles-external-endpoint
- traffic-manager-profiles-nested-endpoint
- virtual-network-gateway
- virtual-network
- virtual-networks-subnet
- virtual-networks-virtual-network-peering
- web-application-firewall-policy

## What are Meshery Models and Components?

Meshery Models and Components represent the fundamental building blocks of your infrastructure. Use them to define the structure and configuration of your infrastructure and deployments by incorporating their use into a Design. Think of Designs as blueprints or templates that encapsulate everything from network configurations to service definitions.

Learn more about [Models](/docs-preview/pr-preview/pr-1/concepts/logical/models/), [Components](/docs-preview/pr-preview/pr-1/concepts/logical/components/), [Relationships](/docs-preview/pr-preview/pr-1/concepts/logical/relationships/), and [Designs](/docs-preview/pr-preview/pr-1/concepts/logical/designs/).

## What is the Meshery Registry

The Meshery Registry is a vital component within Meshery, serving as a centralized repository for managing a diverse range of cloud and cloud native resources. It stores and organizes crucial information such as models, categories, components, and relationships, enabling efficient interaction and utilization of these resources within the Meshery ecosystem. You can conveniently access and manage registry data through Meshery UI, and through Meshery CLI ([mesheryctl registry](/docs-preview/pr-preview/pr-1/reference/mesheryctl/registry/)).

Learn more about the [Registry](/docs-preview/pr-preview/pr-1/concepts/logical/registry/).

## Designs containing Azure Network

- [Mattermost Server Scaling for Azure design](https://meshery.io/catalog/deployment/mattermost-server-scaling-for-azure-design-d427862d-4658-437c-97f3-44208f9c8c51)

## Related Models in Cloud Native Network

- [Ambassador](/docs-preview/pr-preview/pr-1/extensions/models/ambassador/)
- [APISIX Ingress Controller](/docs-preview/pr-preview/pr-1/extensions/models/apisix-ingress-controller/)
- [AWS API Gateway](/docs-preview/pr-preview/pr-1/extensions/models/aws-api-gateway-operator/)
- [AWS API Gateway v2](/docs-preview/pr-preview/pr-1/extensions/models/aws-apigatewayv2-controller/)
- [AWS App Mesh](/docs-preview/pr-preview/pr-1/extensions/models/appmesh-controller/)
- [AWS CloudFront](/docs-preview/pr-preview/pr-1/extensions/models/aws-cloudfront-controller/)
- [AWS Load Balancer](/docs-preview/pr-preview/pr-1/extensions/models/aws-load-balancer-controller/)
- [AWS Route 53](/docs-preview/pr-preview/pr-1/extensions/models/aws-route53-controller/)
- [AWS Route 53 Resolver](/docs-preview/pr-preview/pr-1/extensions/models/aws-route53resolver-controller/)
- [AWS Target Group Binding](/docs-preview/pr-preview/pr-1/extensions/models/aws-target-group-binding/)
- [AWS VPC CNI](/docs-preview/pr-preview/pr-1/extensions/models/aws-vpc-cni/)
- [Azure Application Gateway](/docs-preview/pr-preview/pr-1/extensions/models/aks-appgw-fe/)
- [Azure Entra](/docs-preview/pr-preview/pr-1/extensions/models/azure-entra/)
- [Azure Network Front Door](/docs-preview/pr-preview/pr-1/extensions/models/azure-network-frontdoor/)
- [BFE](/docs-preview/pr-preview/pr-1/extensions/models/bfe/)
- [Cilium](/docs-preview/pr-preview/pr-1/extensions/models/cilium/)
- [Citrix Service Mesh](/docs-preview/pr-preview/pr-1/extensions/models/cpx/)
- [Cloudcore](/docs-preview/pr-preview/pr-1/extensions/models/cloudcore/)
- [CNI Host NIC](/docs-preview/pr-preview/pr-1/extensions/models/cni-hostnic/)
- [Consul](/docs-preview/pr-preview/pr-1/extensions/models/consul/)
- [Contour](/docs-preview/pr-preview/pr-1/extensions/models/contour-operator/)
- [Contrail Analytics](/docs-preview/pr-preview/pr-1/extensions/models/contrail-analytics/)
- [Emissary Ingress](/docs-preview/pr-preview/pr-1/extensions/models/emissary-ingress/)
- [HAProxy Kubernetes Ingress](/docs-preview/pr-preview/pr-1/extensions/models/kubernetes-ingress/)
- [Hybridnet](/docs-preview/pr-preview/pr-1/extensions/models/hybridnet/)
- [Ingress Azure](/docs-preview/pr-preview/pr-1/extensions/models/ingress-azure/)
- [Inlets Operator](/docs-preview/pr-preview/pr-1/extensions/models/inlets-operator/)
- [Istio](/docs-preview/pr-preview/pr-1/extensions/models/istio-base/)
- [Istio Operator](/docs-preview/pr-preview/pr-1/extensions/models/istio-operator/)
- [Istio Rate Limit Operator](/docs-preview/pr-preview/pr-1/extensions/models/istio-ratelimit-operator/)
- [Kong API Gateway](/docs-preview/pr-preview/pr-1/extensions/models/kong/)
- [Kong Mesh](/docs-preview/pr-preview/pr-1/extensions/models/kong-mesh/)
- [Kuma](/docs-preview/pr-preview/pr-1/extensions/models/kuma/)
- [Linkerd](/docs-preview/pr-preview/pr-1/extensions/models/linkerd/)
- [LoxiLB](/docs-preview/pr-preview/pr-1/extensions/models/loxilb/)
- [Metallb](/docs-preview/pr-preview/pr-1/extensions/models/metallb/)
- [NGINX](/docs-preview/pr-preview/pr-1/extensions/models/nginx/)
- [NGINX Ingress Controller](/docs-preview/pr-preview/pr-1/extensions/models/nginx-ingress/)
- [NGINX Service Mesh](/docs-preview/pr-preview/pr-1/extensions/models/nginx-service-mesh/)
- [Open Service Mesh](/docs-preview/pr-preview/pr-1/extensions/models/open-service-mesh/)
- [OpenELB](/docs-preview/pr-preview/pr-1/extensions/models/openelb/)
- [Whereabouts](/docs-preview/pr-preview/pr-1/extensions/models/whereabouts/)
