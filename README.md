# ArgoCD Setup Guide - Minikube & AWS EKS

A comprehensive guide for setting up ArgoCD (Argo Continuous Delivery) on both Minikube and AWS EKS clusters. This documentation covers installation, configuration, and troubleshooting steps with detailed explanations.

## Table of Contents
- Prerequisites
- Key Terms & Definitions
- Minikube Setup
- ArgoCD Installation
- Accessing ArgoCD UI
- Application Deployment Demo
- AWS EKS Setup
- Troubleshooting
- Best Practices


## Prerequisites

Before starting, ensure you have the following tools installed:

- **kubectl** - Kubernetes command-line tool
- **helm** - Kubernetes package manager
- **minikube** - Local Kubernetes cluster (for local setup)
- **AWS CLI** - For EKS setup
- **eksctl** - EKS cluster management tool (for AWS setup)

## Key Terms & Definitions

| Term | Definition |
|------|------------|
| **ArgoCD** | A declarative, GitOps continuous delivery tool for Kubernetes that automatically syncs applications from Git repositories |
| **Minikube** | A tool that runs a single-node Kubernetes cluster locally for development and testing |
| **EKS** | Amazon Elastic Kubernetes Service - AWS managed Kubernetes service |
| **kubectl** | Command-line interface for running commands against Kubernetes clusters |
| **Helm** | Package manager for Kubernetes that uses charts to define, install, and upgrade applications |
| **Namespace** | Virtual clusters within a physical Kubernetes cluster for resource isolation |
| **NodePort** | Kubernetes service type that exposes services on each node's IP at a static port |
| **GitOps** | Operational framework that uses Git repositories as the single source of truth for infrastructure and applications |

## Minikube Setup

### Step 1: Install Helm

```bash
sudo snap install helm --classic
```

**What this does:** Installs Helm 3.19.0 using snap package manager with classic confinement, giving it access to system resources.

### Step 2: Verify Helm Installation

```bash
helm version
```

**Output:**
```
version.BuildInfo{Version:"v3.19.0", GitCommit:"3d8990f0836691f0229297773f3524598f46bda6", GitTreeState:"clean", GoVersion:"go1.24.7"}
```

**What this does:** Displays the installed Helm version and build information to confirm successful installation.

> ℹ️ **Tip:** If you accidentally type `helm -version` (with a dash), you'll get an error. The correct command is `helm version` (with a space).

### Step 3: Check Kubernetes Cluster Status

```bash
kubectl get namespaces
```

**Output:**
```
NAME              STATUS   AGE
default           Active   33m
kube-node-lease   Active   33m
kube-public       Active   33m
kube-system       Active   33m
```

**What this does:** Lists all namespaces in your Kubernetes cluster to verify cluster connectivity and show default namespaces created by Kubernetes.

## ArgoCD Installation

### Step 1: Add ArgoCD Helm Repository

```bash
helm repo add argo https://argoproj.github.io/argo-helm
```

**Output:**
```
"argo" has been added to your repositories
```

**What this does:** Adds the official ArgoCD Helm chart repository to your local Helm repositories, allowing you to install ArgoCD charts.

### Step 2: Create ArgoCD Namespace

```bash
kubectl create namespace argocd
```

**Output:**
```
namespace/argocd created
```

**What this does:** Creates a dedicated namespace called "argocd" to isolate ArgoCD resources from other applications in your cluster.

### Step 3: Install ArgoCD with Helm

**First attempt (failed):**
```bash
helm install my-argo-cd argo/argo-cd --version 8.5.0 -n argocd
```

**Output:**
```
Error: INSTALLATION FAILED: failed pre-install: 1 error occurred:
	* timed out waiting for the condition
```

**What happened:** The installation timed out due to default timeout limits. This is common with ArgoCD as it has multiple components that need time to start.

### Step 4: Check Installation Status

```bash
kubectl get pods -n argocd
```

**Output (initially):**
```
NAME                                        READY   STATUS      RESTARTS   AGE
my-argo-cd-argocd-redis-secret-init-2xnl8   0/1     Completed   0          7m17s
```

**Output (later):**
```
No resources found in argocd namespace.
```

**What this shows:** The installation partially succeeded but then failed, leaving some completed init jobs but no running pods.

### Step 5: Clean Up Failed Installation

```bash
helm list -n argocd
```

**Output:**
```
NAME      	NAMESPACE	REVISION	UPDATED                                	STATUS	CHART        	APP VERSION
my-argo-cd	argocd   	1       	2025-09-17 04:30:22.141837457 -0400 EDT	failed	argo-cd-8.5.0	v3.1.5     
```

**What this does:** Lists all Helm releases in the argocd namespace, showing the failed installation status.

```bash
helm uninstall my-argo-cd -n argocd
```

**Output:**
```
These resources were kept due to the resource policy:
[CustomResourceDefinition] applications.argoproj.io
[CustomResourceDefinition] applicationsets.argoproj.io
[CustomResourceDefinition] appprojects.argoproj.io

release "my-argo-cd" uninstalled
```

**What this does:** Removes the failed Helm release. Note that Custom Resource Definitions (CRDs) are kept for safety reasons.

### Step 6: Retry Installation with Extended Timeout

```bash
helm install my-argo-cd argo/argo-cd --version 8.5.0 -n argocd --timeout 10m
```

**Output:**
```
I0917 04:43:23.663790   36116 warnings.go:110] "Warning: unrecognized format \"int64\""
I0917 04:43:23.792228   36116 warnings.go:110] "Warning: unrecognized format \"int64\""
I0917 04:43:24.147741   36116 warnings.go:110] "Warning: unrecognized format \"int64\""
NAME: my-argo-cd
LAST DEPLOYED: Wed Sep 17 04:43:17 2025
NAMESPACE: argocd
STATUS: deployed
REVISION: 1
TEST SUITE: None
NOTES:
In order to access the server UI you have the following options:

1. kubectl port-forward service/my-argo-cd-argocd-server -n argocd 8080:443

    and then open the browser on http://localhost:8080 and accept the certificate

2. enable ingress in the values file `server.ingress.enabled` and either
      - Add the annotation for ssl passthrough: https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/#option-1-ssl-passthrough
      - Set the `configs.params."server.insecure"` in the values file and terminate SSL at your ingress: https://argo-cd.readthedocs.io/en/stable/operator-manual/ingress/#option-2-multiple-ingress-objects-and-hosts


After reaching the UI the first time you can login with username: admin and the random password generated during the installation. You can find the password by running:

kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

(You should delete the initial secret afterwards as suggested by the Getting Started Guide: https://argo-cd.readthedocs.io/en/stable/getting_started/#4-login-using-the-cli)
```

**What this does:** Successfully installs ArgoCD with a 10-minute timeout, providing access instructions and login information.

> ⚠️ **Note:** The warnings about "int64" format are harmless and can be ignored.

### Step 7: Verify Installation

```bash
kubectl get all -n argocd
```

**Output:**
```
NAME                                                               READY   STATUS    RESTARTS   AGE
pod/my-argo-cd-argocd-application-controller-0                     1/1     Running   0          6m4s
pod/my-argo-cd-argocd-applicationset-controller-796c9f8949-c74t2   1/1     Running   0          6m4s
pod/my-argo-cd-argocd-dex-server-6f64f47f94-qx5x9                  1/1     Running   0          6m4s
pod/my-argo-cd-argocd-notifications-controller-9d47bdc5f-6dtzm     1/1     Running   0          6m4s
pod/my-argo-cd-argocd-redis-858cbd6b4-sp895                        1/1     Running   0          6m4s
pod/my-argo-cd-argocd-repo-server-76f7cc4854-4mg2n                 1/1     Running   0          6m4s
pod/my-argo-cd-argocd-server-7b9658fcff-rft2j                      1/1     Running   0          6m4s

NAME                                                  TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)             AGE
service/my-argo-cd-argocd-applicationset-controller   ClusterIP   10.105.60.181    <none>        7000/TCP            6m4s
service/my-argo-cd-argocd-dex-server                  ClusterIP   10.103.219.90    <none>        5556/TCP,5557/TCP   6m4s
service/my-argo-cd-argocd-redis                       ClusterIP   10.96.213.148    <none>        6379/TCP            6m4s
service/my-argo-cd-argocd-repo-server                 ClusterIP   10.102.99.17     <none>        8081/TCP            6m4s
service/my-argo-cd-argocd-server                      ClusterIP   10.100.104.208   <none>        80/TCP,443/TCP      6m4s

NAME                                                          READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/my-argo-cd-argocd-applicationset-controller   1/1     1            1           6m4s
deployment.apps/my-argo-cd-argocd-dex-server                  1/1     1            1           6m4s
deployment.apps/my-argo-cd-argocd-notifications-controller    1/1     1            1           6m4s
deployment.apps/my-argo-cd-argocd-redis                       1/1     1            1           6m4s
deployment.apps/my-argo-cd-argocd-repo-server                 1/1     1            1           6m4s
deployment.apps/my-argo-cd-argocd-server                      1/1     1            1           6m4s

NAME                                                                     DESIRED   CURRENT   READY   AGE
replicaset.apps/my-argo-cd-argocd-applicationset-controller-796c9f8949   1         1         1       6m4s
replicaset.apps/my-argo-cd-argocd-dex-server-6f64f47f94                  1         1         1       6m4s
replicaset.apps/my-argo-cd-argocd-notifications-controller-9d47bdc5f     1         1         1       6m4s
replicaset.apps/my-argo-cd-argocd-redis-858cbd6b4                        1         1         1       6m4s
replicaset.apps/my-argo-cd-argocd-repo-server-76f7cc4854                 1         1         1       6m4s
replicaset.apps/my-argo-cd-argocd-server-7b9658fcff                      1         1         1       6m4s

NAME                                                        READY   AGE
statefulset.apps/my-argo-cd-argocd-application-controller   1/1     87m
```

**What this shows:** All ArgoCD components are successfully running, including:
- **Application Controller**: Manages applications and syncs them with Git repositories
- **Dex Server**: Handles authentication and authorization
- **Redis**: Caching and session storage
- **Repo Server**: Manages Git repository connections
- **Server**: Main API server and web UI
- **ApplicationSet Controller**: Manages ApplicationSets for multi-cluster deployments
- **Notifications Controller**: Handles notifications and alerts

## Accessing ArgoCD UI

### Step 1: Expose ArgoCD Server Service

```bash
KUBE_EDITOR="gedit" kubectl edit service/my-argo-cd-argocd-server -n argocd
```

**What this does:** Opens the ArgoCD server service configuration in gedit editor to change the service type from ClusterIP to NodePort for external access.

**Service configuration change:**
- Change `type: ClusterIP` to `type: NodePort`

### Step 2: Verify Service Exposure

```bash
kubectl get svc -n argocd
```

**Output:**
```
NAME                                          TYPE        CLUSTER-IP       EXTERNAL-IP   PORT(S)                      AGE
my-argo-cd-argocd-applicationset-controller   ClusterIP   10.105.60.181    <none>        7000/TCP                     16m
my-argo-cd-argocd-dex-server                  ClusterIP   10.103.219.90    <none>        5556/TCP,5557/TCP            16m
my-argo-cd-argocd-redis                       ClusterIP   10.96.213.148    <none>        6379/TCP                     16m
my-argo-cd-argocd-repo-server                 ClusterIP   10.102.99.17     <none>        8081/TCP                     16m
my-argo-cd-argocd-server                      NodePort    10.100.104.208   <none>        80:30428/TCP,443:32303/TCP   16m
```

**What this shows:** The ArgoCD server is now exposed as a NodePort service on ports 30428 (HTTP) and 32303 (HTTPS).

### Step 3: Get Minikube Service URLs

```bash
minikube service list -n argocd
```

**Output:**
```
┌───────────┬─────────────────────────────────────────────┬──────────────┬───────────────────────────┐
│ NAMESPACE │                    NAME                     │ TARGET PORT  │            URL            │
├───────────┼─────────────────────────────────────────────┼──────────────┼───────────────────────────┤
│ argocd    │ my-argo-cd-argocd-applicationset-controller │ No node port │                           │
│ argocd    │ my-argo-cd-argocd-dex-server                │ No node port │                           │
│ argocd    │ my-argo-cd-argocd-redis                     │ No node port │                           │
│ argocd    │ my-argo-cd-argocd-repo-server               │ No node port │                           │
│ argocd    │ my-argo-cd-argocd-server                    │ http/80      │ http://192.168.49.2:30428 │
│           │                                             │ https/443    │ http://192.168.49.2:32303 │
└───────────┴─────────────────────────────────────────────┴──────────────┴───────────────────────────┘
```

**What this shows:** The ArgoCD UI is accessible at `http://192.168.49.2:30428` (HTTP) or `http://192.168.49.2:32303` (HTTPS).

### Step 4: Get Admin Password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

**Output:**
```
u9ku8Y61EX356Kow
```

**What this does:** Retrieves and decodes the randomly generated admin password for the initial ArgoCD login.

> ℹ️ **Login Credentials:**
> - **Username:** `admin`
> - **Password:** `u9ku8Y61EX356Kow` (from command output)
> - **URL:** `http://192.168.49.2:30428` or `https://192.168.49.2:32303`

## Application Deployment Demo

### Step 1: Create Application Namespace

```bash
kubectl create ns book-app
```

**Output:**
```
namespace/book-app created
```

**What this does:** Creates a namespace for deploying a sample application that will be managed by ArgoCD.

### Step 2: Monitor Application Deployment

The application was deployed through ArgoCD's web interface. Let's verify the deployment:

```bash
kubectl get svc -n book-app
```

**Output:**
```
NAME                          TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE
book-app-k8s-helm-guestbook   ClusterIP   10.96.97.103   <none>        80/TCP    31m
```

**What this shows:** A guestbook application service is running in the book-app namespace.

### Step 3: Expose Application Service

```bash
KUBE_EDITOR="gedit" kubectl edit svc book-app-k8s-helm-guestbook -n book-app
```

**What this does:** Changes the service type from ClusterIP to NodePort to make the application accessible externally.

### Step 4: Verify Application Access

```bash
minikube service list -n book-app
```

**Output:**
```
┌───────────┬─────────────────────────────┬─────────────┬───────────────────────────┐
│ NAMESPACE │            NAME             │ TARGET PORT │            URL            │
├───────────┼─────────────────────────────┼─────────────┼───────────────────────────┤
│ book-app  │ book-app-k8s-helm-guestbook │ http/80     │ http://192.168.49.2:32311 │
└───────────┴─────────────────────────────┴─────────────┴───────────────────────────┘
```

**What this shows:** The guestbook application is now accessible at `http://192.168.49.2:32311`.

### Step 5: Demonstrate GitOps Auto-Sync

**Initial pod count:**
```bash
kubectl get pods -n book-app
```

**Output:**
```
NAME                                          READY   STATUS    RESTARTS   AGE
book-app-k8s-helm-guestbook-77566548d-p5frg   1/1     Running   0          41m
```

**After updating replica count in Git repository:**
```bash
kubectl get pods -n book-app
```

**Output:**
```
NAME                                          READY   STATUS    RESTARTS   AGE
book-app-k8s-helm-guestbook-77566548d-m5fsr   1/1     Running   0          6s
book-app-k8s-helm-guestbook-77566548d-p5frg   1/1     Running   0          43m
```

**After further increasing replicas:**
```bash
kubectl get pods -n book-app
```

**Output:**
```
NAME                                          READY   STATUS    RESTARTS   AGE
book-app-k8s-helm-guestbook-77566548d-64lhd   1/1     Running   0          17s
book-app-k8s-helm-guestbook-77566548d-bfbgr   1/1     Running   0          17s
book-app-k8s-helm-guestbook-77566548d-g5cqn   1/1     Running   0          17s
book-app-k8s-helm-guestbook-77566548d-gp99x   1/1     Running   0          17s
book-app-k8s-helm-guestbook-77566548d-m5fsr   1/1     Running   0          4m15s
book-app-k8s-helm-guestbook-77566548d-ncnds   1/1     Running   0          17s
book-app-k8s-helm-guestbook-77566548d-p5frg   1/1     Running   0          47m
book-app-k8s-helm-guestbook-77566548d-q59bg   1/1     Running   0          17s
book-app-k8s-helm-guestbook-77566548d-rhqd8   1/1     Running   0          17s
book-app-k8s-helm-guestbook-77566548d-rkh9k   1/1     Running   0          17s
book-app-k8s-helm-guestbook-77566548d-zswfd   1/1     Running   0          17s
book-app-k8s-helm-guestbook-77566548d-zx9bq   1/1     Running   0          17s
```

**What this demonstrates:** ArgoCD automatically detected changes in the Git repository and scaled the application from 1 replica to 2, then to 12 replicas, showcasing the GitOps workflow.

## AWS EKS Setup

### Prerequisites for EKS

```bash
# Install AWS CLI
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Install eksctl
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Configure AWS credentials
aws configure
```

### Step 1: Create EKS Cluster

```bash
# Create EKS cluster
eksctl create cluster \
  --name argocd-cluster \
  --region us-west-2 \
  --nodegroup-name worker-nodes \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 1 \
  --nodes-max 3 \
  --managed
```

**What this does:** Creates a managed EKS cluster with 2 worker nodes, suitable for running ArgoCD and applications.

### Step 2: Update kubectl Context

```bash
# Update kubeconfig for EKS
aws eks update-kubeconfig --region us-west-2 --name argocd-cluster

# Verify cluster access
kubectl get nodes
```

**What this does:** Configures kubectl to connect to your EKS cluster and verifies node connectivity.

### Step 3: Install ArgoCD on EKS

```bash
# Add Helm repository (if not already added)
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update

# Create namespace
kubectl create namespace argocd

# Install ArgoCD with LoadBalancer service type for EKS
helm install my-argo-cd argo/argo-cd \
  --version 8.5.0 \
  --namespace argocd \
  --set server.service.type=LoadBalancer \
  --timeout 10m
```

**What this does:** Installs ArgoCD on EKS with a LoadBalancer service type, which will automatically create an AWS Application Load Balancer.

### Step 4: Get LoadBalancer URL

```bash
# Wait for LoadBalancer to be provisioned
kubectl get svc -n argocd -w

# Get the external URL
kubectl get svc my-argo-cd-argocd-server -n argocd -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

**Expected Output:**
```
a1b2c3d4e5f6g7h8-1234567890.us-west-2.elb.amazonaws.com
```

### Step 5: Access ArgoCD on EKS

```bash
# Get admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
```

**Access Details:**
- **URL:** `https://[LoadBalancer-URL]`
- **Username:** `admin`
- **Password:** Output from the command above

### Step 6: Configure HTTPS (Optional)

For production use, configure proper SSL certificates:

```bash
# Using AWS Certificate Manager
# 1. Request certificate in ACM
# 2. Add annotations to ArgoCD server service
kubectl annotate svc my-argo-cd-argocd-server -n argocd \
  service.beta.kubernetes.io/aws-load-balancer-ssl-cert=arn:aws:acm:us-west-2:ACCOUNT:certificate/CERT-ID \
  service.beta.kubernetes.io/aws-load-balancer-backend-protocol=https \
  service.beta.kubernetes.io/aws-load-balancer-ssl-ports=https
```

## Troubleshooting

### Common Issues and Solutions

#### 1. Installation Timeout

**Problem:**
```
Error: INSTALLATION FAILED: failed pre-install: 1 error occurred:
	* timed out waiting for the condition
```

**Solution:**
```bash
# Increase timeout to 10 minutes
helm install my-argo-cd argo/argo-cd --version 8.5.0 -n argocd --timeout 10m
```

#### 2. Cannot Reuse Release Name

**Problem:**
```
Error: INSTALLATION FAILED: cannot re-use a name that is still in use
```

**Solution:**
```bash
# Check existing releases
helm list -n argocd

# Uninstall failed release
helm uninstall my-argo-cd -n argocd

# Retry installation
helm install my-argo-cd argo/argo-cd --version 8.5.0 -n argocd --timeout 10m
```

#### 3. Pods Not Starting

**Problem:** Pods stuck in `Pending` or `CrashLoopBackOff` state.

**Solution:**
```bash
# Check pod details
kubectl describe pod <pod-name> -n argocd

# Check logs
kubectl logs <pod-name> -n argocd

# Check resource availability
kubectl top nodes
kubectl get events -n argocd --sort-by='.lastTimestamp'
```

#### 4. Cannot Access UI

**Problem:** ArgoCD UI not accessible after changing service type.

**Solution:**
```bash
# Verify service type
kubectl get svc -n argocd

# For Minikube, get the URL
minikube service my-argo-cd-argocd-server -n argocd --url

# For EKS, check LoadBalancer status
kubectl get svc my-argo-cd-argocd-server -n argocd
```

#### 5. Forgot Admin Password

**Solution:**
```bash
# Retrieve the password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Or reset the password
kubectl -n argocd patch secret argocd-secret \
  -p '{"data": {"admin.password": null, "admin.passwordMtime": null}}'
```

### Debugging Commands

```bash
# Check all resources in ArgoCD namespace
kubectl get all -n argocd

# View ArgoCD server logs
kubectl logs deployment/my-argo-cd-argocd-server -n argocd

# Check ArgoCD server configuration
kubectl get configmap argocd-cmd-params-cm -n argocd -o yaml

# Describe ArgoCD server service
kubectl describe svc my-argo-cd-argocd-server -n argocd

# Check cluster events
kubectl get events --sort-by='.lastTimestamp' -A
```

## Best Practices

### Security

1. **Change Default Password**
   ```bash
   # Delete the initial admin secret after first login
   kubectl -n argocd delete secret argocd-initial-admin-secret
   ```

2. **Enable RBAC**
   ```yaml
   # Configure proper RBAC policies in argocd-rbac-cm ConfigMap
   policy.default: role:readonly
   policy.csv: |
     p, role:admin, applications, *, */*, allow
     p, role:admin, clusters, *, *, allow
     p, role:admin, repositories, *, *, allow
   ```

3. **Use HTTPS**
   ```bash
   # Always use HTTPS in production
   # Configure proper SSL certificates
   ```

### Performance

1. **Resource Limits**
   ```yaml
   # Set appropriate resource limits
   server:
     resources:
       limits:
         cpu: 500m
         memory: 512Mi
       requests:
         cpu: 250m
         memory: 256Mi
   ```

2. **High Availability**
   ```bash
   # Enable HA for production
   helm install my-argo-cd argo/argo-cd \
     --set controller.replicas=2 \
     --set server.replicas=2 \
     --set repoServer.replicas=2
   ```

### Monitoring

1. **Enable Metrics**
   ```yaml
   # Enable Prometheus metrics
   server:
     metrics:
       enabled: true
   controller:
     metrics:
       enabled: true
   ```

2. **Set Up Alerts**
   ```yaml
   # Configure notifications
   notifications:
     enabled: true
   ```

### Backup

1. **Export Configurations**
   ```bash
   # Backup ArgoCD applications
   kubectl get applications -n argocd -o yaml > argocd-apps-backup.yaml
   
   # Backup ArgoCD projects
   kubectl get appprojects -n argocd -o yaml > argocd-projects-backup.yaml
   ```

---

## Conclusion

This guide demonstrates the complete setup of ArgoCD on both Minikube and AWS EKS. The GitOps approach with ArgoCD enables:

- **Declarative Configuration**: All application configurations are stored in Git
- **Automated Synchronization**: Applications are automatically updated when Git repositories change  
- **Version Control**: Complete audit trail of all changes through Git history
- **Rollback Capabilities**: Easy rollback to previous versions
- **Multi-Environment Support**: Manage multiple environments from a single control plane

> ℹ️ **Next Steps**: Explore ArgoCD's advanced features like ApplicationSets, Sync Waves, and Multi-cluster management for more complex deployment scenarios.

---

**Documentation Version:** 1.0  
**Last Updated:** September 17, 2025  
**ArgoCD Version:** v8.5.0  
**Kubernetes Version:** 1.24+
**Auth. M. Aftab** 
