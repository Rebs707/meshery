# OpenEBS

> Collaborative and visual infrastructure as design for OpenEBS

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Category:** Cloud Native Storage / Cloud Native Storage

## Components (36)

The Meshery model for OpenEBS supports the following components.

- block-device
- block-device-claim
- lvm-node
- lvm-snapshot
- lvm-volume
- zfs-backup
- zfs-node
- zfs-restore
- zfs-snapshot
- zfs-volume
- c-stor-backup
- c-stor-completed-backup
- c-stor-pool-cluster
- c-stor-pool-instance
- c-stor-restore
- c-stor-volume
- c-stor-volume-attachment
- c-stor-volume-config
- c-stor-volume-policy
- c-stor-volume-replica
- migration-task
- upgrade-task
- jiva-volume-policy
- jiva-volume
- volume-snapshot-class
- volume-snapshot-content
- volume-snapshot
- jaeger
- pod-monitor
- probe
- service-monitor
- grafana-agent
- integration
- logs-instance
- metrics-instance
- pod-logs

## What are Meshery Models and Components?

Meshery Models and Components represent the fundamental building blocks of your infrastructure. Use them to define the structure and configuration of your infrastructure and deployments by incorporating their use into a Design. Think of Designs as blueprints or templates that encapsulate everything from network configurations to service definitions.

Learn more about [Models](/docs-preview/pr-preview/pr-1/concepts/logical/models/), [Components](/docs-preview/pr-preview/pr-1/concepts/logical/components/), [Relationships](/docs-preview/pr-preview/pr-1/concepts/logical/relationships/), and [Designs](/docs-preview/pr-preview/pr-1/concepts/logical/designs/).

## What is the Meshery Registry

The Meshery Registry is a vital component within Meshery, serving as a centralized repository for managing a diverse range of cloud and cloud native resources. It stores and organizes crucial information such as models, categories, components, and relationships, enabling efficient interaction and utilization of these resources within the Meshery ecosystem. You can conveniently access and manage registry data through Meshery UI, and through Meshery CLI ([mesheryctl registry](/docs-preview/pr-preview/pr-1/reference/mesheryctl/registry/)).

Learn more about the [Registry](/docs-preview/pr-preview/pr-1/concepts/logical/registry/).

## Related Models in Cloud Native Storage

- [AWS Elastic File System](/docs-preview/pr-preview/pr-1/extensions/models/aws-efs-controller/)
- [AWS Simple Storage Service (S3)](/docs-preview/pr-preview/pr-1/extensions/models/aws-s3-controller/)
- [Azure Cache](/docs-preview/pr-preview/pr-1/extensions/models/azure-cache/)
- [Azure CDN](/docs-preview/pr-preview/pr-1/extensions/models/azure-cdn/)
- [Azure Storage](/docs-preview/pr-preview/pr-1/extensions/models/azure-storage/)
- [Longhorn](/docs-preview/pr-preview/pr-1/extensions/models/longhorn/)
- [Oras](/docs-preview/pr-preview/pr-1/extensions/models/oras/)
- [Piraeus Datastore](/docs-preview/pr-preview/pr-1/extensions/models/piraeus-datastore/)
- [Pravega](/docs-preview/pr-preview/pr-1/extensions/models/pravega/)
