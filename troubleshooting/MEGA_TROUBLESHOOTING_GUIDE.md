# ResolveOps Platform: Mega Troubleshooting Guide

This guide documents the critical issues, deadlocks, and CI/CD bugs encountered during the deployment of the ResolveOps AI platform and the QuickHaul application. It serves as a historical record and a runbook for platform engineers who might encounter similar issues in the future.

---

## 1. ArgoCD CRLF Encoding Issues (InvalidImageName)

### **The Symptom**
Kubernetes failed to schedule pods, continually throwing `InvalidImageName` errors:
```
Failed to apply default image tag "<ACR_LOGIN_SERVER>/quickhaul-frontend:dev-placeholder\r": couldn't parse image name
```
### **The Root Cause**
ArgoCD applications running on a Linux cluster were pulling `application.yaml` and `values-dev.yaml` files that had been created or edited on a Windows machine. These files contained Windows-style carriage return line endings (`\r\n` / CRLF).
When ArgoCD injected string parameters (like `targetRevision` or `global.imageRegistry`), it included the invisible `\r` character. This trailing carriage return corrupted the Docker image tag, causing the container runtime to reject it.

### **The Fix**
We enforced strict Linux-style `LF` (`\n`) line endings on all Kubernetes manifests. A Python utility script was used to scan all `*.yaml` files in the `gitops/` and `quickhaul/argocd/` directories and automatically convert `\r\n` to `\n`.
```bash
# Example python fix script excerpt:
content = content.replace(b'\r\n', b'\n')
```

---

## 2. Docker Image Tagging Errors (Branch Name Slashes)

### **The Symptom**
The GitHub Actions CI/CD pipeline failed during the Docker build/push phase because the image tag was rejected.

### **The Root Cause**
The CI pipeline was triggered on the `feature/dev` branch. It attempted to use the branch name directly as the Docker tag prefix (`feature/dev-abcdefg`). However, the `/` character is strictly forbidden in Docker image tags.

### **The Fix**
We updated the CI workflow (`resolveops-ci.yml` and `quickhaul-dev-ci.yml`) to sanitize the branch name by replacing all forward slashes with hyphens using the `tr` command before tagging the image.
```bash
SAFE_REF=$(echo "${{ github.ref_name }}" | tr '/' '-')
```

---

## 3. Key Vault FailedMount Errors (GitOps Variable Expansion)

### **The Symptom**
ResolveOps pods were stuck indefinitely in the `ContainerCreating` phase.
```
MountVolume.SetUp failed for volume "secrets-store-inline": failed to mount objects: secretProviderClass not found
```

### **The Root Cause**
The `SecretProviderClass` manifest contained environment variables such as `${WORKLOAD_IDENTITY_CLIENT_ID}` and `${KEY_VAULT_NAME}`. Because GitOps tools (like ArgoCD) apply raw manifests directly from the Git repository, these variables were never expanded (unlike `envsubst` which was historically run locally by the user). The Azure CSI driver could not find a key vault named literally `${KEY_VAULT_NAME}`.

### **The Fix**
We replaced the variables with their hardcoded string values (`66d65a45-1250-42ba-aa25-1e309bb99532` and `sathvik-kv-05`) directly into the `kubernetes/base/secretproviderclass.yaml` manifest in the repository.

---

## 4. Kubernetes Autoscaling Deadlocks (Pending Pods)

### **The Symptom**
New, healthy deployments were applied to the cluster, but the new pods remained stuck in a `Pending` state indefinitely. The event logs showed:
```
0/3 nodes are available: 3 Too many pods.
```

### **The Root Cause**
The old Kubernetes `ReplicaSets` contained broken images (due to the CRLF and invalid tag issues mentioned above). Because these old pods were in `ImagePullBackOff` or `InvalidImageName` states, Kubernetes refused to terminate them until the new deployment successfully spun up its pods (standard Rolling Update strategy).
However, the old pods were consuming all available slot capacity across the 3 user-mode nodes. The cluster was perfectly gridlocked.

### **The Fix**
We broke the deadlock by forcing Kubernetes to delete all broken ReplicaSets, instantly freeing up capacity for the new healthy ReplicaSets to schedule their pods.
```bash
kubectl delete rs --all -n quickhaul-dev
kubectl delete rs --all -n resolveops-ai
```

---

## 5. Snyk Pipeline Hard Stops

### **The Symptom**
The CI pipeline failed during the `Unified Security Scan` job with Exit Code 1, preventing the image build entirely.

### **The Root Cause**
In the `resolveops-templates` repository, the reusable CI template had a `continue-on-error: true` flag on the Snyk Vulnerability Scan step, but the **Snyk Authentication** step (`snyk auth`) did not have this flag. Because no Snyk token was provided in the repository secrets, the `snyk auth` step threw an unhandled error and immediately killed the pipeline.

### **The Fix**
We modified the `ci-reusable-template.yml` in the templates repository to include `continue-on-error: true` on both the installation and authentication steps, preventing missing API keys from acting as hard-blockers for development builds.

---

## 6. ArgoCD Tracking Wrong Branches (dev-placeholder errors)

### **The Symptom**
Even after the pipelines successfully built and pushed images to ACR, the QuickHaul cluster kept trying to pull `<ACR_LOGIN_SERVER>/quickhaul-frontend:dev-placeholder`.

### **The Root Cause**
We updated `quickhaul-dev.yaml` to point to `targetRevision: feature/dev` inside the repository. However, the ArgoCD `Application` *inside the actual cluster* was still running the older version that pointed to `targetRevision: main`. 
The `main` branch contained literal placeholder strings. Thus, ArgoCD stubbornly deployed the literal string placeholders into the cluster.

### **The Fix**
The user had to log into the Jumpbox, pull the `feature/dev` branch, and manually re-apply the ArgoCD `Application` manifest so ArgoCD would redirect its tracking to the correct branch.
```bash
git checkout feature/dev
git pull origin feature/dev
kubectl apply -f quickhaul/argocd/quickhaul-dev.yaml
```

---

## 7. Azure Workload Identity Federation Mismatch (401 Unauthorized)

### **The Symptom**
The `ai-rca-service` successfully started but could not mount its Key Vault secrets. The Kubelet emitted a `FailedMount` warning with the error:
```
ClientAssertionCredential authentication failed. FromAssertion(): ... reply status code was 401
AADSTS700213: No matching federated identity record found for presented assertion subject 'system:serviceaccount:resolveops-ai:resolveops-workload-identity-sa'.
```

### **The Root Cause**
A namespace and naming mismatch existed between the Terraform infrastructure deployment and the Kubernetes application deployment.
Terraform provisioned the Workload Identity Federation credential for the namespace `resolveops` and the service account `resolveops-workload-sa`. However, the application was actually deployed into the `resolveops-ai` namespace utilizing the `resolveops-workload-identity-sa` service account. Azure AD correctly rejected the token request because the presented subject did not match the registered credential.

### **The Fix**
We updated the Terraform configuration variables (`terraform.tfvars`) to match the actual Kubernetes deployment topology:
```hcl
resolveops_namespace = "resolveops-ai"
workload_identity_service_account = "resolveops-workload-identity-sa"
```
We then reapplied the Terraform plan, which automatically synced the correct federated credential into Azure Active Directory, immediately granting the pod access to the secrets.
