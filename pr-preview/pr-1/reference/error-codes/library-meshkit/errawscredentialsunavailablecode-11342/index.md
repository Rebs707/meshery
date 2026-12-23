# ErrAWSCredentialsUnavailableCode-11342

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** library / meshkit
- **Code:** `meshkit-11342` (`ErrAWSCredentialsUnavailableCode-11342`)
- **Severity:** Alert

## Short description

AWS credentials are not available for EKS token minting

## Probable cause

- No AWS credentials are configured in the environment, shared config files, web identity (IRSA), or instance metadata
- The AWS profile named in the kubeconfig does not exist where Meshery runs
- The role named with --role-arn or -r cannot be assumed with the available credentials
- The profile uses an AWS IAM Identity Center (SSO) session that has expired, or an assume-role that requires MFA, neither of which is supported in process

## Suggested remediation

- Configure AWS credentials for the Meshery process (for example AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY, AWS_PROFILE, IRSA, or an instance role)
- Verify that the credentials are allowed to assume the role referenced by the kubeconfig

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
