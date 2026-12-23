# KubeSphere

> Install Meshery on KubeSphere

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

<h1>Quick Start with KubeSphere <img src="/docs-preview/pr-preview/pr-1/installation/kubernetes/kubesphere/images/kubesphere.png" style="width:35px;height:35px;" /></h1>

<div class="prereqs"><h4>Prerequisites</h4>

1. Install the Meshery command line client, 
<a href="/docs-preview/pr-preview/pr-1/installation/mesheryctl/" class="meshery-light">
    mesheryctl
</a>.
</div>


[Meshery](https://meshery.io/) is the open source, cloud native manager for Kubernetes, all kinds of cloud native infrastructure, and their workloads.

This guide walks you through deploying Meshery from the KubeSphere App Store.


## Prerequisites

- Enable the OpenPitrix system (the KubeSphere App Store).
- Create a workspace, a project, and a user account. The account must be a platform regular user, invited to the project as an operator with the `operator` role. This guide uses the user `project-regular`, the project `demo-project`, and the workspace `demo-workspace`. For details, see Create Workspaces, Projects, Users and Roles in the KubeSphere documentation.


## Hands-on Lab

Follow these steps in order.

### 1. <b>Deploy Meshery from the App Store</b>


1. On the **Overview** page of the project `demo-project`, click **App Store** in the upper-left corner.
2. Search for **Meshery** in the App Store, and click the search result to open the app.

    ![meshery-app](images/meshery-app.png)
3. On the **App Information** page, click **Install** in the upper-right corner.

    ![meshery-install](images/Meshery-install.png)

4. On the **App Settings** page, set the application **Name**, **Location** (your namespace), and **App Version**, then click **Next** in the upper-right corner.

    ![meshery-info](images/Meshery-info.png)

5. Edit the **values.yaml** file as needed, or click **Install** to use the default configuration. The chart creates the Meshery service as a `LoadBalancer` by default. If your cluster has no load balancer, set `service.type` to `NodePort` here.

    ![meshery-yaml](images/Meshery-yaml.png)

6. Wait for the deployment to finish. When it completes, KubeSphere shows **Meshery** as **Running**.

    ![meshery-app-running](images/Meshery-app-running.png)



### 2. <b>Access the Meshery Dashboard</b>


1. Go to **Services** and click the Meshery service.
2. In the **Resource Status** page, copy the external IP address of the Meshery service or, if you set the service type to `NodePort`, its **NodePort**.

    ![meshery-service](images/Meshery-service.png)

3. Open Meshery UI in your browser at **${EXTERNAL_IP}:9081**, or at **${NodeIP}:${NODEPORT}** for a `NodePort` service.

    ![meshery-dashboard](images/meshery-dashboard.png)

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
