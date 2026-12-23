# ErrInProcessCloudAuthUnavailableCode-11341

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11341` (`ErrInProcessCloudAuthUnavailableCode-11341`)
- **Severity:** Alert

## Short description

Unable to authenticate to the managed Kubernetes cluster

## Long description

In-process token minting requires cloud credentials in the Meshery process; a kubeconfig alone is not enough

## Probable cause

- The Meshery process has no cloud credentials for the cluster's account or project
- The exec credential plugin named in the kubeconfig is not installed where Meshery runs

## Suggested remediation

- For EKS, give the Meshery process AWS credentials: environment variables, a shared config profile, IAM Roles for Service Accounts, or an EC2/ECS instance role
- For GKE, give the Meshery process Application Default Credentials: GOOGLE_APPLICATION_CREDENTIALS pointing at a service-account key, or Workload Identity
- Alternatively install the exec credential plugin (the AWS CLI, aws-iam-authenticator, or gke-gcloud-auth-plugin) on the Meshery host's PATH
- If the Meshery server cannot hold cloud credentials, deploy the Meshery Operator into the cluster instead

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
