# Docker Extension

> Install Docker Extension for Meshery

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

<h1>Quick Start with Docker Extension <img src="../images/docker.svg" style="width:35px;height:35px;" /></h1>

The Docker Extension for Meshery runs Meshery inside Docker Desktop, so you can use Meshery's collaborative cloud native management features right next to Docker Desktop's built-in Kubernetes.

## Prerequisites

- Docker Desktop 4.10 or later.
- Kubernetes enabled in Docker Desktop, using the kubeadm cluster type. If you use kind, see [Install on kind](/docs-preview/pr-preview/pr-1/installation/kubernetes/kind/) instead.

## Install the Docker Meshery Extension

Install the extension in one of three ways:

- [Using Docker Desktop](#using-docker-desktop)
- [Using Docker Hub](#using-docker-hub)
- [Using Docker CLI](#using-docker-cli)

### Using Docker Desktop

Open the **Extensions** marketplace in Docker Desktop, search for Meshery, and click **Install**.

[![Docker Meshery Extension Install](images/docker-desktop-meshery-extension-install.png)](images/docker-desktop-meshery-extension-install.png)

When the installation finishes, click **Open**, or click **Meshery** under **Extensions** in the left sidebar.

[![Docker Meshery Extension Open](images/docker-desktop-meshery-extension-open.png)](images/docker-desktop-meshery-extension-open.png)

Click **Login** to open the _Meshery Cloud_ login page. Log in or sign up, and Meshery Cloud returns you to Docker Desktop. The extension always uses the Meshery Cloud Provider (`PROVIDER=Meshery`).

[![Docker Meshery Extension Login](images/docker-desktop-meshery-extension-login.png)](images/docker-desktop-meshery-extension-login.png)

Finally, click **Launch Meshery** to open Meshery UI in a browser window. It runs at `http://localhost:9081/` by default.

[![Docker Meshery Extension Launch](images/docker-desktop-meshery-extension-launch.png)](images/docker-desktop-meshery-extension-launch.png)

You can also open `http://localhost:9081/` directly in a browser on the same machine and complete the _Meshery Cloud_ login there.

### Using Docker Hub

You can also install the extension from Docker Hub. Go to the [Meshery Docker Extension](https://hub.docker.com/extensions/meshery/docker-extension-meshery) page and click **Open in Docker Desktop**. After installation, the steps are the same as above.

[![Docker Hub Extension](images/docker-hub-meshery-extension.png)](images/docker-hub-meshery-extension.png)

### Using Docker CLI

To install the extension from the command line, run:

<!--
{% capture code_content %}docker extension install meshery/docker-extension-meshery{% endcapture %} -->
<!-- {% include code.html code=code_content %} -->

<pre class="codeblock-pre" style="padding: 0; font-size: 0px;">
  <div class="codeblock" style="display: block;">
    <!-- Updated style for clipboardjs -->
    <div class="clipboardjs" style="padding: 0; height: 0.5rem; overflow: hidden;">
      <span style="font-size: 0;">docker extension install meshery/docker-extension-meshery</span> 
    </div>
    <div class="window-buttons"></div>
    <div id="termynal2" style="width: 100%; height: 200px; max-width: 100%;" data-termynal="">
      <span data-ty="input">docker extension install meshery/docker-extension-meshery</span>
      <span data-ty="progress"></span>
      <span data-ty="">Successfully installed Meshery</span>
      <span data-ty="input">mesheryctl system dashboard</span>
    </div>
  </div>
</pre>

The extension runs as a set of containers inside your Docker Desktop virtual machine. You can now use Meshery to manage and monitor your cloud native infrastructure.

## Remove Meshery as a Docker Extension

Remove the extension from Docker Desktop or from the command line.

### Removing from Docker Desktop

Go to **Manage** under **Extensions**, click the ellipsis button (three vertical dots), and select **Uninstall**.

[![Remove Meshery Docker Desktop Extension](images/docker-desktop-meshery-extension-remove.png)](images/docker-desktop-meshery-extension-remove.png)

### Removing using Docker CLI

To remove the extension from the command line, run `docker extension rm`:



<pre class="codeblock-pre">
	<span class="codeblock">
		<code class="clipboardjs">$ docker extension rm meshery/docker-extension-meshery</code>
	</span>
</pre>


### Additional Cleanup

Uninstalling the extension can leave images and networks behind. To remove them:

**Remove Meshery Images (if necessary)**

The extension pulls Docker images, and depending on how you configured Meshery, it may have pulled more. List your images with `docker images`, then remove each Meshery image you no longer need with `docker rmi`. For example:



<pre class="codeblock-pre">
	<span class="codeblock">
		<code class="clipboardjs">docker rmi meshery/meshery:stable-latest</code>
	</span>
</pre>



**Remove Meshery Docker Networks (if necessary)**

Meshery creates its own Docker networks, which can remain after you uninstall the extension. List them with `docker network ls`, then remove each one with `docker network rm`. For example:



<pre class="codeblock-pre">
	<span class="codeblock">
		<code class="clipboardjs">docker network rm meshery_default</code>
	</span>
</pre>



<script src="/docs-preview/pr-preview/pr-1/js/terminal.js" data-termynal-container="#termynal2"></script>

<div class="related-discussions">
  <h3>Recent Discussions with "meshery" Tag</h3><ul><li>
          <a href="https://discuss.meshery.io/t/proposal-reducing-duplicate-prs-by-flagging-work-opened-before-issue-assignment/8506" target="_blank" rel="noopener noreferrer">
            Proposal :- Reducing duplicate PRs by flagging work opened before issue assignment
          </a>
        </li><li>
          <a href="https://discuss.meshery.io/t/looking-for-a-meshmate-to-help-me-find-my-footing/8585" target="_blank" rel="noopener noreferrer">
            Looking for a MeshMate to help me find my footing
          </a>
        </li><li>
          <a href="https://discuss.meshery.io/t/looking-for-a-meshmate-to-guide-me-to-my-first-contribution-go-kubernetes/8561" target="_blank" rel="noopener noreferrer">
            Looking for a MeshMate to guide me to my first contribution (Go / Kubernetes)
          </a>
        </li><li>
          <a href="https://discuss.meshery.io/t/seeking-a-meshmate-for-my-first-open-source-contribution/8563" target="_blank" rel="noopener noreferrer">
             Seeking a MeshMate for My First Open Source Contribution
          </a>
        </li><li>
          <a href="https://discuss.meshery.io/t/looking-for-a-meshmate-devops-nats-jetstream-aiming-for-lfx-gsoc-2027/8343" target="_blank" rel="noopener noreferrer">
            Looking for a MeshMate: DevOps &#43; NATS JetStream, aiming for LFX/GSoC 2027 😛
          </a>
        </li><li>
          <a href="https://discuss.meshery.io/t/how-can-solve-the-task/8482" target="_blank" rel="noopener noreferrer">
            How can solve the task
          </a>
        </li><li>
          <a href="https://discuss.meshery.io/t/design-spec-selective-retry-for-failed-deployment-components-meshery-meshery-23911/8545" target="_blank" rel="noopener noreferrer">
            [Design Spec] Selective Retry for Failed Deployment Components (meshery/meshery#23911)
          </a>
        </li><li>
          <a href="https://discuss.meshery.io/t/thank-you-im-happy-to-be-here/8522" target="_blank" rel="noopener noreferrer">
            Thank you ! I&#39;m happy to be here
          </a>
        </li></ul><p>
    <a href="https://discuss.meshery.io/tag/meshery" target="_blank" rel="noopener noreferrer">
      View all discussions tagged with <code>meshery</code>
    </a>
  </p>
</div>
