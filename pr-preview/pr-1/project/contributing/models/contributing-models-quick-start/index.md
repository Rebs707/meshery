# Contributing to Models Quick Start

> A no-fluff guide to creating your own Meshery Models quickly.

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

**Models follow Meshery's schema-driven development approach.** Model, Component, and Relationship definitions are validated against schemas in [`Model schema`](https://github.com/meshery/schemas/tree/master/schemas/constructs/v1beta1/model). See [Contributing to Schemas](/docs-preview/pr-preview/pr-1/project/contributing/contributing-schemas/) for details.

[Meshery Models](/docs-preview/pr-preview/pr-1/concepts/logical/models/) are a way to represent the architecture of a system or application. Models are defined in JSON and can be used to visualize the components and relationships between them. This guide will walk you through the process of creating a new model.

[Meshery Components](/docs-preview/pr-preview/pr-1/concepts/logical/components/) are the building blocks of a model. Each component represents a different part of the system or application. Components can be anything from a database to a microservice to a server. Relationships define how components interact with each other. For example, a database component might have a relationship with a microservice component that represents the microservice's dependency on the database.

### Creating your first Meshery Model

To get started quickly, check out the [Creating Models](/docs-preview/pr-preview/pr-1/guides/configuration-management/creating-models/)  guide for step-by-step instructions.

### Contributing a Model Definition

1. Fork and clone the [meshery/meshery](https://github.com/meshery/meshery) repository.
1. Create a new branch in your fork.
1. Generate or scaffold your model files using `mesheryctl registry generate` or `mesheryctl model init`.
1. Place your model definition under `models/<model-name>/<model-version>/<definition-version>/` (for example, `models/example/v1.0.0/v1.0.0/`).
   - **Important for `mesheryctl model init`:** While `mesheryctl registry generate` creates the nested `<definition-version>` directory automatically, `mesheryctl model init example --path models --version v1.0.0` writes `model.json`, `components/`, and `relationships/` directly under `models/example/v1.0.0/`. Move those generated files into a definition-version subdirectory such as `models/example/v1.0.0/v1.0.0/` so Meshery Server's seeder can discover `model.json`.
1. Commit your signed-off changes (`git commit -s`) and create a pull request to the `meshery/meshery` repository.
1. Once your pull request is merged, your model will be included in the next Meshery release.

> To package and import an exported model as an OCI image, see [Push or Pull a Model Image](/docs-preview/pr-preview/pr-1/guides/configuration-management/push-pull-model-image/) (`mesheryctl model build --path models <model-name>/<model-version>` and `mesheryctl model import`). To publish to the [Meshery Catalog](https://meshery.io/catalog), open the [Model Catalog issue template](https://github.com/meshery/meshery/blob/master/.github/ISSUE_TEMPLATE/model-catalog.md).

### Next Steps

To learn more about how to contribute and customize your models, check out the full [Contributing to Models](/docs-preview/pr-preview/pr-1/project/contributing/models/models/) documentation. We encourage you to get involved in the development of Meshery Models and to share your feedback!

<div class="alert alert-info" role="alert"><div class="h4 alert-heading" role="heading">Meshery Models are Extensible</div>


Meshery Models are designed to be extensible, allowing you to define new components as needed. If you have an idea for a new component, please create one and share it with the Meshery community.
</div>
