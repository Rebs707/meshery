# Creating a Meshery Design

> Learn how to create a Meshery Design using the built-in Design Configurator in Meshery UI or the mesheryctl CLI.

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

A Meshery Design is the primary unit of configuration management in Meshery. It is a declarative document that describes the desired state of your infrastructure and applications: the components you want, their configuration, and their relationships. You can share, version, export, and import designs, and deploy designs that contain deployable components.

See [Meshery Designs](/docs-preview/pr-preview/pr-1/concepts/logical/designs/) for a full description of design capabilities.

Start with [Meshery installed](/docs-preview/pr-preview/pr-1/installation/) and running. Use Kanvas Designer for a visual canvas, or use the built-in Design Configurator to fill in component forms and edit YAML.

## Create an annotation-only diagram in Kanvas

Kanvas Designer is available in the [Meshery Playground](/docs-preview/pr-preview/pr-1/installation/playground/) and on instances with the extension enabled.

1. Open Kanvas in Designer mode and rename **Untitled Design**, for example to `Request flow`.
2. Open the **Shapes** picker in the dock and drag two shapes onto the canvas. Double-click each shape to label it, for example *API gateway* and *Backend*.
3. Drag an arrow from the **Arrows** library in the Shapes picker to show the direction of requests. Use the **Textbox** tool to add a label such as *HTTPS*.
4. Wait for the cloud with a check mark beside the design name. It indicates that Kanvas saved your changes.

These elements are visual annotations. See [Canvas Objects](https://docs.layer5.io/kanvas/reference/canvas-objects/) for more diagramming tools. To learn how to register your own visual component and place it on the canvas, follow [Lab 2 of the model and design tutorial](/docs-preview/pr-preview/pr-1/guides/tutorials/playground/kubecon-build-your-own-model-and-design/#lab-2-create-a-custom-model-and-add-it-to-your-design).

## Create a design with deployable components

<div class="tab-container tab-level-1"><input id="creating-a-meshery-design-tabs-4-1" type="radio" name="creating-a-meshery-design-tabs-4" checked>
    <label for="creating-a-meshery-design-tabs-4-1"><i class="fa fa-desktop" aria-hidden="true"></i>Meshery UI
    </label>
    <section class="tabbed" id="creating-a-meshery-design-tabs-4-content-1"><h2 id="using-the-design-configurator-in-meshery-ui">
	Using the Design Configurator in Meshery UI
</h2>
<p>The Design Configurator is built into Meshery UI. It lists the components of a model, gives each one a form generated from its schema, and shows the resulting design as YAML next to the forms, so you don&rsquo;t have to write YAML by hand.</p>
<h3 id="step-1-open-the-design-configurator">
	Step 1: Open the Design Configurator
</h3>
<ol>
<li>In Meshery UI, go to <strong>Configuration</strong> &gt; <strong>Designs</strong>.</li>
<li>Click <strong>Create Design</strong>. To edit an existing design instead, open it from the list.</li>
</ol>
<p>The configurator opens with a YAML editor. You need <strong>View Designs</strong> to open it and <strong>Create New Design</strong> to save a new design. Saving changes to an existing design requires <strong>Edit Design</strong>. See <a href="/docs-preview/pr-preview/pr-1/reference/extensibility/authorization/">Extensibility: Authorization</a>.</p>
<h3 id="step-2-name-your-design">
	Step 2: Name your design
</h3>
<p>Enter a name in the <strong>Design Name</strong> field in the toolbar. Meshery uses this name when you save, share, or deploy the design.</p>
<h3 id="step-3-choose-a-model">
	Step 3: Choose a model
</h3>
<ol>
<li>In the <strong>Select Category</strong> dropdown, choose a category, for example <em>Orchestration &amp; Management</em>.</li>
<li>In the <strong>Select Model</strong> dropdown, choose a model in that category, for example <em>Kubernetes</em>.</li>
</ol>
<p>The configurator lists a form for each component of the model, such as <em>Deployment</em>, <em>Service</em>, and <em>ConfigMap</em>, next to the YAML editor.</p>
<h3 id="step-4-configure-components">
	Step 4: Configure components
</h3>
<p>Expand a component&rsquo;s form and fill in its fields. Each form is generated from the component&rsquo;s schema, so it marks required fields and shows nested properties you can expand. As you fill in a form, the configurator adds the component to the design and updates the YAML.</p>
<p>Use these values to build the same workload as the downloaded manifest in the <strong>mesheryctl</strong> tab:</p>
<table>
  <thead>
      <tr>
          <th>Component</th>
          <th>Fields to set</th>
      </tr>
  </thead>
  <tbody>
      <tr>
          <td>Deployment</td>
          <td>Set <code>metadata.name</code> to <code>kubecon-demo</code> and <code>spec.replicas</code> to <code>1</code>. Set both <code>spec.selector.matchLabels</code> and <code>spec.template.metadata.labels</code> to <code>app: kubecon-demo</code>. In the pod template, add a container named <code>meshery-milestone</code> with image <code>meshery/meshery-milestone:latest</code> and container port <code>80</code>.</td>
      </tr>
      <tr>
          <td>Service</td>
          <td>Set <code>metadata.name</code> to <code>kubecon-demo</code>, <code>spec.type</code> to <code>ClusterIP</code>, and <code>spec.selector</code> to <code>app: kubecon-demo</code>. Add a port with <code>port: 80</code> and numeric <code>targetPort: 80</code>.</td>
      </tr>
  </tbody>
</table>
<p>Use the same namespace for both components if you set one. The Service selects the Deployment&rsquo;s pods by their matching label.</p>
<p>Choose another category or model at any time to add components from it to the same design. Changing the category clears the selected model and collapses its component forms; choose a model in the new category to show its forms again.</p>
<h3 id="step-5-save-the-design">
	Step 5: Save the design
</h3>
<ul>
<li>For a new design, click the <strong>Save Design as New File</strong> icon.</li>
<li>For a design you opened from the list, click the <strong>Update Design</strong> icon to save your changes, or <strong>Save Design as New File</strong> to save a copy.</li>
</ul>
<p>Return to <strong>Configuration</strong> &gt; <strong>Designs</strong> and find the saved design. In table view, open its row action menu. In grid view, use the card&rsquo;s <strong>Action</strong> control. Choose <strong>Validate Design</strong>. This requires the <strong>Validate Design</strong> permission and checks component configuration against available schemas. You can save and validate without a connected Kubernetes cluster.</p>
<h2 id="editing-yaml-directly">
	Editing YAML directly
</h2>
<p>The YAML editor sits next to the component forms. To write or paste a design by hand, edit the YAML in that editor. It must follow the design schema in <a href="https://github.com/meshery/schemas">Meshery Schemas</a>. Your edits update the design, and changes from the forms appear in the editor.</p>
<h2 id="starting-from-an-existing-design">
	Starting from an existing design
</h2>
<p>Instead of starting from nothing, import a design from the <a href="https://meshery.io/catalog">Meshery Catalog</a>, from a URL, or from a Kubernetes manifest, Helm chart, or Docker Compose file. See <a href="/docs-preview/pr-preview/pr-1/guides/configuration-management/import-export-designs/">Importing and Exporting Designs</a>.</p>
<img src="images/pattern-import.png" width="60%" alt="Importing a design in Meshery UI" /></section><input id="creating-a-meshery-design-tabs-4-2" type="radio" name="creating-a-meshery-design-tabs-4">
    <label for="creating-a-meshery-design-tabs-4-2"><i class="fa fa-terminal" aria-hidden="true"></i>mesheryctl
    </label>
    <section class="tabbed" id="creating-a-meshery-design-tabs-4-content-2"><h2 id="using-mesheryctl">
	Using mesheryctl
</h2>
<p>Install <a href="/docs-preview/pr-preview/pr-1/installation/mesheryctl/"><code>mesheryctl</code></a>, select the context for the Meshery Server you want to use, and authenticate if that server requires it. Run <code>mesheryctl system context view</code> to confirm the server URL before importing. If you use the Playground, follow the <a href="/docs-preview/pr-preview/pr-1/guides/tutorials/playground/kubecon-build-your-own-model-and-design/#lab-1-create-and-publish-your-design">CLI setup in Lab 1</a>. Your account needs permission to import and view designs.</p>
<h3 id="import-a-design-from-a-file">
	Import a design from a file
</h3>
<div class="highlight"><pre tabindex="0" class="chroma"><code class="language-bash" data-lang="bash"><span class="line"><span class="cl">mesheryctl design import -f your-design.yaml -n <span class="s2">&#34;My Design&#34;</span>
</span></span></code></pre></div><p><code>-f</code> accepts a local path or a direct URL. The file can be a Meshery design, a Kubernetes manifest, a Helm chart, or a Docker Compose file.</p>
<p>Download <a href="/docs-preview/pr-preview/pr-1/guides/tutorials/playground/kubecon-build-your-own-model-and-design/kubecon-design.yaml"><code>kubecon-design.yaml</code></a> from the KubeCon tutorial. Run these commands from the download directory and replace <code>web-stack-your-handle</code> with a unique design name:</p>
<div class="highlight"><pre tabindex="0" class="chroma"><code class="language-bash" data-lang="bash"><span class="line"><span class="cl">mesheryctl design import -f ./kubecon-design.yaml -n web-stack-your-handle
</span></span><span class="line"><span class="cl">mesheryctl design view web-stack-your-handle
</span></span></code></pre></div><p>Meshery converts the manifest and saves the design without deploying it. The view command prints Meshery Design YAML. Confirm it includes a Deployment and a Service, then open the saved design in <strong>Configuration</strong> &gt; <strong>Designs</strong> and run <strong>Validate Design</strong> if your account has that permission.</p>
<h3 id="optional-deploy-the-saved-design">
	Optional: Deploy the saved design
</h3>
<p>Before deploying, connect a Kubernetes cluster to Meshery, confirm the target context and namespace, and make sure you have permission to deploy there. Use the saved design name from the import step:</p>
<div class="highlight"><pre tabindex="0" class="chroma"><code class="language-bash" data-lang="bash"><span class="line"><span class="cl">mesheryctl design deploy web-stack-your-handle
</span></span></code></pre></div><h3 id="list-saved-designs">
	List saved designs
</h3>
<div class="highlight"><pre tabindex="0" class="chroma"><code class="language-bash" data-lang="bash"><span class="line"><span class="cl">mesheryctl design list
</span></span></code></pre></div><p>See the <a href="/docs-preview/pr-preview/pr-1/reference/mesheryctl/design/"><code>mesheryctl design</code> reference</a> for the full subcommand reference.</p>
</section></div>

## Export or publish your saved design

- [Importing and Exporting Designs](/docs-preview/pr-preview/pr-1/guides/configuration-management/import-export-designs/) covers downloading Meshery YAML, OCI images, Kubernetes manifests, and Helm charts.
- [Publish a design to the Meshery Catalog](/docs-preview/pr-preview/pr-1/concepts/architecture/catalog/#publish-a-design-to-the-meshery-catalog) to share it with the community.
