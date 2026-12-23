# Importing and Exporting Designs

> Manage and transfer Meshery designs seamlessly through import and export using CLI and UI.

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

# Importing and Exporting Designs

Import a design to bring infrastructure configuration you already have into Meshery. Export a design to back it up, move it to another Meshery Server, or use it outside Meshery.

A [design](/docs-preview/pr-preview/pr-1/concepts/logical/designs/) holds **components**, such as Deployments and Services, and the **relationships** between them.

## What happens when you import

You can import any of these formats:

- Meshery Design (YAML, or an OCI image exported from Meshery)
- Kubernetes manifest (YAML)
- Helm chart (`.tgz` archive)
- Docker Compose file
- Kustomize package (archive)

Meshery Server identifies the format from the file itself. It converts Helm charts, Docker Compose files, and Kustomize packages to a Kubernetes manifest, matches each resource's `apiVersion` and `kind` to a component in the registry, builds a design from the matched components, and saves the design. Importing does not deploy anything. Deploy the design afterward from Meshery UI or with `mesheryctl design deploy`.

## Import a design

<div class="tab-container tab-level-1"><input id="import-design-tabs-7-1" type="radio" name="import-design-tabs-7" checked>
    <label for="import-design-tabs-7-1"><i class="fa fa-desktop" aria-hidden="true"></i>Meshery UI
    </label>
    <section class="tabbed" id="import-design-tabs-7-content-1"><ol>
<li>Go to <strong>Configuration</strong> &gt; <strong>Designs</strong> and click <strong>Import Design</strong>.</li>
<li>Enter a <strong>Design Name</strong>.</li>
<li>Choose an <strong>Upload method</strong>:
<ul>
<li><strong>File Upload</strong>, then pick the file from your computer.</li>
<li><strong>URL Import</strong>, then enter a direct URL to the file, for example <code>https://raw.githubusercontent.com/&lt;org&gt;/&lt;repo&gt;/main/app.yaml</code>. The URL must return the file itself, not a web page.</li>
</ul>
</li>
<li>Click <strong>Import</strong>.</li>
</ol>
</section><input id="import-design-tabs-7-2" type="radio" name="import-design-tabs-7">
    <label for="import-design-tabs-7-2"><i class="fa fa-terminal" aria-hidden="true"></i>mesheryctl
    </label>
    <section class="tabbed" id="import-design-tabs-7-content-2"><div class="highlight"><pre tabindex="0" class="chroma"><code class="language-bash" data-lang="bash"><span class="line"><span class="cl">mesheryctl design import -f &lt;path-or-URL&gt; <span class="o">[</span>-n &lt;design-name&gt;<span class="o">]</span>
</span></span></code></pre></div><ul>
<li><code>-f</code> is a local path or a direct URL to the file.</li>
<li><code>-n</code> names the design. Without it, <code>mesheryctl</code> uses the file name.</li>
<li><code>-s</code> / <code>--source-type</code> is deprecated and ignored because Meshery Server detects the format automatically.</li>
</ul>
<p>URL import restrictions and limits are documented in
<a href="/docs-preview/pr-preview/pr-1/installation/production/security-hardening/#remote-url-imports">Remote URL imports</a>.</p>
<p>For example, to import a Kubernetes manifest:</p>
<div class="highlight"><pre tabindex="0" class="chroma"><code class="language-bash" data-lang="bash"><span class="line"><span class="cl">mesheryctl design import -f ./app-deployment.yaml -n my-app
</span></span></code></pre></div><p><code>mesheryctl</code> prints the new design&rsquo;s name and ID.</p>
</section></div>

### Disabled resources in a Helm chart

**I have `worker.enabled` set to `false` in my values file. If I can see the
worker in my design does that mean I'm going to end up deploying it too?**

What does it say under status? If it's `ignored` you can leave it there.
If you do want it, change it to `enabled` before you deploy.

There may be more than one thing to enable. Where does the worker get
its settings from? If it's a ConfigMap, do you have a copy of it
in the same namespace already? If you haven't, enable that one too. Go
through the rest of the worker's dependencies the same way. You only
have to import the chart once.

| Worker status | Deploy | Undeploy |
| --- | --- | --- |
| `ignored` | Skipped | Skipped |
| `enabled` | Included | Included |

**I want to leave the worker running in shop. Do I have to set
anything else to `ignored`?**

Is shop one of the components in the design? If you want to keep
the worker you'll have to keep shop too. Try a dry run of the
undeploy. Did you get the Namespace back? Set that one to `ignored`
as well. Deleting shop will take the worker down with it.

**I've imported the chart and there's no worker. Will it show up if I open
the design again?**

No. Look for `metadata.helmDiscoveryIncomplete` in the design.
Did you get `true` there? See how far you get with `helm template`
and the same settings in the values file. Say you can turn on
the worker but as soon as you set `debugging.enabled` to `true`
Helm wants to know where to put the log. Was it set to `false`
when you imported the chart? If so Meshery tries it too. You'd get
the flag in that case, even if you got the worker too.

You can import the same chart more than once. Give the new design
a different name so you can tell it apart from the one you've
been editing.

| Search limit per chart import | Maximum |
| --- | --- |
| Time waiting for optional renders | 20 seconds |
| Extra nodes copied from YAML aliases in Lists | 400,000 |
| Text copied from YAML aliases in Lists | 10 MiB |

**Both workers use the same ConfigMap. Why didn't I get either of them?**

Turn on one worker in the values file and run `helm template`. What's
in the ConfigMap? Now turn that worker off and try the other one.
Did you get a different set of keys under the same name in the same
namespace? Which copy would you keep?

There's one more thing to check. Did you have that ConfigMap to start
with? If you did, that's the copy you get to keep. You can try each
worker in turn and leave out any that change it. That's what Meshery
does too. You won't get `metadata.helmDiscoveryIncomplete` on that
account.

If you didn't have it to start with and the two copies disagree,
you get the defaults and `metadata.helmDiscoveryIncomplete` will be set
to `true`. If both workers get the same ConfigMap, you'll see both
workers and just the one ConfigMap in the design.

**What if I already had the ConfigMap and I got the flag anyway?**

Look for the name of the ConfigMap under `metadata` in the
output of `helm template`. Say you started with one copy of
`settings`. Does turning on the worker give you a second one?
Have a look at the namespace on each. If one says `default` and
the other leaves it out you've got two copies in the same
namespace. If they disagree, Meshery keeps the defaults and
sets `metadata.helmDiscoveryIncomplete` to `true`.

**I can't find `helmDiscoveryIncomplete` either. What am I missing?**

How many things did you have to turn on to get the worker to show up in
`helm template`? Say you had to put both `jobs.enabled` and
`worker.enabled` in the values file and set them to `true`. Meshery tries
one at a time. With both off it can get to the end without finding the
worker or setting `helmDiscoveryIncomplete`. Try importing the chart with
just `jobs.enabled` turned on.

**I only had to turn on `worker.enabled`. Why didn't I get the worker?**

Have a look at the other Deployment in the output of `helm template`.
What image did you get for the API with `worker.enabled` set to `false`?
Try it again with `true`. Did the tag change? You can't get the worker
that way and keep the API the way it was. Meshery leaves the worker
out in that case. The same goes for a chart where the API disappears
altogether. If it's the second image you want, import the chart with
`worker.enabled` set to `true`.

**Why did my dry run fail when I ignored the worker?**

Have a look at `dependsOn` on the API. If you've got `dependsOn: [worker]`
there, both the dry run and the deployment will fail before Meshery deploys
the API. Enable the worker. If you do not want to run it, make sure the API
can run on its own before you remove the dependency.

**What if it's the worker that needs the API?**

Say you've got `dependsOn: [api]` on the worker. You deployed both of
them and then set the worker to `ignored`. Try a dry run of the undeploy.
It'll stop before removing anything. The worker could still be running
and you'd be taking the API away from it. If you want to take them both
down, enable the worker again first.

**My API takes the name of a namespace from the worker. If I ignore the
worker, will I still be able to undeploy the API?**

Yes. Make sure the namespace in the design is still the one you deployed
to. Meshery will read it from the worker when you undeploy the API. If you
want to deploy the API again, you'll need to supply the namespace or
enable the worker.

**I've downloaded the same design twice. Why is the image tag different?**

Check what's stored with the design. Is it just the chart? In that case
Meshery runs the templates with the default values on each download.
Does the chart make up a name for the worker too? If the name changes,
the component ID changes with it. If you want to deploy the one you
checked, keep that file.

**I have both the worker and a Secret under `worker.enabled`. How come I
only got the worker?**

Was `worker.enabled` set to `false` when you imported the chart? In that
case you won't find the Secret in the design, even after you enable the
worker. You'll have to provide it yourself, in the same namespace, before
you deploy the worker.

**Can someone I share my design with see the password I put in an
environment variable on the worker?**

Yes. If you can see the worker in your design so can they, right down to
the value you put in there. The same goes for a ConfigMap. Keep the
password out of the chart altogether and use `secretKeyRef` to refer to a
Secret you already have on the cluster.

**What happens to my worker if I go back to an older Meshery Server?**

It might get deployed. If you do have to go back, download the Kubernetes
Manifest before you switch servers. Have a look at the contents of the
file. You should see the API in there and no worker. Check the namespace
too. You'll lose the `dependsOn` list on export, so make sure you can
deploy what's left on its own before you import it as a new design.

Deploy the new design. You still have the original and it still has the
worker in it. Don't deploy that one on the older server.

### Import a Kustomize package

To import a Kustomize package, upload a `.zip`, `.tar`, `.tar.gz`, or `.tgz` archive with a file named `kustomization.yaml` at the root of the archive. Include the files it references in the same archive. For example:

```text
kustomization.yaml
deployment.yaml
service.yaml
```

You can also import the archive from a direct URL. Meshery downloads the file and takes its name from the response's `Content-Disposition` header or the last segment of the URL, so make sure that name ends in `.zip`, `.tar`, `.tar.gz`, or `.tgz`.

## Export a design

<div class="tab-container tab-level-1"><input id="export-design-tabs-8-1" type="radio" name="export-design-tabs-8" checked>
    <label for="export-design-tabs-8-1"><i class="fa fa-desktop" aria-hidden="true"></i>Meshery UI
    </label>
    <section class="tabbed" id="export-design-tabs-8-content-1"><ol>
<li>Go to <strong>Configuration</strong> &gt; <strong>Designs</strong>.</li>
<li>Click <strong>Download</strong> on the design you want to export.</li>
<li>Click the download icon next to the format you want:</li>
</ol>
<table>
  <thead>
      <tr>
          <th>Format</th>
          <th>What you get</th>
      </tr>
  </thead>
  <tbody>
      <tr>
          <td><strong>Meshery Design (yaml)</strong></td>
          <td>A complete Meshery design, including embedded images. Use it for backups or to move a design to another Meshery Server without losing anything.</td>
      </tr>
      <tr>
          <td><strong>Meshery Design (OCI image)</strong></td>
          <td>The design as an OCI image that you can push to and pull from a container registry.</td>
      </tr>
      <tr>
          <td><strong>Kubernetes Manifest (yaml)</strong></td>
          <td>The design&rsquo;s Kubernetes resources as a plain manifest, for use with <code>kubectl</code> or other tools.</td>
      </tr>
      <tr>
          <td><strong>Helm Chart (tar.gz)</strong></td>
          <td>The design&rsquo;s deployable Kubernetes resources packaged as a Helm chart.</td>
      </tr>
  </tbody>
</table>
<p>The Designs page shows a progress indicator while retrieving a design from either the grid or table view and announces success only after retrieval finishes. This notification means the file was passed to the browser for saving; it does not confirm that it was saved to disk. When downloading multiple designs from a workspace, the progress indicator stays visible until every retrieval finishes or fails, and only successful retrievals produce success notifications.</p></section><input id="export-design-tabs-8-2" type="radio" name="export-design-tabs-8">
    <label for="export-design-tabs-8-2"><i class="fa fa-terminal" aria-hidden="true"></i>mesheryctl
    </label>
    <section class="tabbed" id="export-design-tabs-8-content-2"><div class="highlight"><pre tabindex="0" class="chroma"><code class="language-bash" data-lang="bash"><span class="line"><span class="cl">mesheryctl design <span class="nb">export</span> &lt;design-name-or-ID&gt; <span class="o">[</span>--type &lt;type&gt;<span class="o">]</span> <span class="o">[</span>-o &lt;directory&gt;<span class="o">]</span>
</span></span></code></pre></div><ul>
<li><code>--type</code> is one of:
<ul>
<li><code>current</code> (default): the design as Meshery stores it now.</li>
<li><code>original</code>: the file you originally imported, such as the Helm chart or manifest.</li>
<li><code>oci</code>: the design as an OCI image.</li>
</ul>
</li>
<li><code>-o</code> is the directory to save the file in. The default is the current directory.</li>
</ul>
<p>Run the command for the format you need:</p>
<div class="highlight"><pre tabindex="0" class="chroma"><code class="language-bash" data-lang="bash"><span class="line"><span class="cl"><span class="c1"># Export the current Meshery design as YAML.</span>
</span></span><span class="line"><span class="cl">mesheryctl design <span class="nb">export</span> my-app --type current
</span></span><span class="line"><span class="cl">
</span></span><span class="line"><span class="cl"><span class="c1"># Export the current design as an OCI image.</span>
</span></span><span class="line"><span class="cl">mesheryctl design <span class="nb">export</span> my-app --type oci
</span></span><span class="line"><span class="cl">
</span></span><span class="line"><span class="cl"><span class="c1"># Retrieve the source file for a design imported from a Helm chart.</span>
</span></span><span class="line"><span class="cl">mesheryctl design <span class="nb">export</span> my-helm-design --type original
</span></span></code></pre></div><p>To generate a Helm chart or a Kubernetes manifest from your current design, use the Meshery UI.</p>
</section></div>

## See also

- [Publishing to the Meshery Catalog](/docs-preview/pr-preview/pr-1/concepts/architecture/catalog/#publish-a-design-to-the-meshery-catalog)
- [Creating a Meshery Design](/docs-preview/pr-preview/pr-1/guides/configuration-management/creating-a-meshery-design/)
- [`mesheryctl design` reference](/docs-preview/pr-preview/pr-1/reference/mesheryctl/design/)
