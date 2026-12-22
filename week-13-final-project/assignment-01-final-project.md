# DMI with Agentic AI — Cohort 3

# Final Project Submission

Part of the DevOps Micro Internship (DMI) with Agentic AI

**Individual Cloud Deployment · Claude Code · Portfolio Evidence**

**Submission deadline:** 28 Nov 2026  

**Submission link:** [Click here](https://docs.google.com/forms/d/e/1FAIpQLSfNQlcGeESHw9vCvh29FQ-oxm6XeekPdW_KKAdIuLyPyPg3KQ/viewform?usp=header)

## Student Details

| Field | Your response |
| --- | --- |
| Full name | Inibehe Emmanuel Sunday |
| Cohort 3 group | Group 3 |
| GitHub username | sundayinibehe75-afk |
| LinkedIn profile URL | https://www.linkedin.com/in/emmanuel-sunday-210a08323 |
| Individual platform repository URL | https://github.com/sundayinibehe75-afk/petclinic-platform |

## Purpose

Build and deploy a platform for the existing Spring Petclinic Microservices application on your selected cloud platform individually. Use **Claude Code** to support platform engineering, review, and troubleshooting, while keeping infrastructure-changing decisions under human control.

## How to Complete This Document

Complete **Part A**. Submit **one completed document per student**. 

| Part | Required outcome |
| --- | --- |
| **Part A — Individual Project Deployment** | Personally build and deploy your own platform on your selected cloud platform using Claude Code, verify the application, and document your work. |


**Cloud deployment on AWS or Azure and Claude Code use are mandatory in both parts.** A local-only Docker Compose deployment does not satisfy either part. Local runs may be included as preparation evidence. 


### Cloud and Architecture Choices

Choose **AWS or Azure** for each project and record your choice in A1. You do not need to deploy to both cloud providers or submit separate dev and prod evidence. Both projects must run on Kubernetes and use Claude Code.

You may adapt the networking, services, resource sizes, deployment tools, and monitoring design to suit your project. NAT gateways and higher-cost resources are allowed. Record significant decisions and their trade-offs in the architecture decision section for each project. No additional screenshots are required for those decisions.


### Repository Responsibilities

| Repository | Purpose | Student responsibility |
| --- | --- | --- |
| [Spring Petclinic Microservices](https://github.com/spring-petclinic/spring-petclinic-microservices) | Existing application source code | Use the supplied application without modifying its application code. |
| Team platform repository | Team infrastructure, deployment automation, platform configuration, documentation, and Claude Code setup | One team member forks the [platform starter repository](https://github.com/pravinmishraaws/petclinic-platform) and adds all team members as collaborators. Use this shared repository, work on separate branches, and review changes through pull requests before merging into `main`. |
| Individual platform repository | Individual infrastructure, deployment automation, platform configuration, documentation, and Claude Code setup | Keep your individual implementation and deployment in a separate repository. |

Platform starter repository: [Petclinic Platform](https://github.com/pravinmishraaws/petclinic-platform). Adapt its cloud-specific configuration for Azure if you choose Azure.

Keep platform code and configuration in your platform repository. Use the project guidelines as your starting point and document architecture changes in the decision section below.


### Evidence Instructions

1. Replace every response placeholder with your own answer or link.

2. Include the required repository URLs, presentation links, and evidence.

3. Record the cloud region and deployment date for the project.

4. Remove credentials, tokens, private keys, and sensitive values from screenshots and logs. Do not commit secrets or Terraform state files.

5. Capture deployment evidence before cleanup. If the application is unavailable after cleanup, include dated screenshots and verification output.

6. Check that mentors can access your repositories, presentation, recording, screenshots, and published posts.


### Mandatory Agentic AI Evidence — Both Parts

Use Claude Code throughout your platform engineering workflow to support planning, infrastructure development, deployment, review, and troubleshooting. Include screenshots and brief explanations showing how you used Claude Code, reviewed its recommendations, and validated the results.

For **individual projects**, include focused evidence showing:

- A platform task you completed using Claude Code.

- How Claude Code assisted with implementation, review, or troubleshooting.

- How you reviewed its recommendations and verified the results.

Include relevant screenshots and brief explanations. Review and approve infrastructure changes before applying them.

---

# Part A — Individual Cloud Deployment

Complete this part personally. Include evidence of your own platform work, Claude Code workflow, cloud deployment, and verification.

## Task A1 — Deployment Details

### Goal

Record your individual platform repository and cloud deployment details.

### Evidence

| Field | Your response |
| --- | --- |
| Individual platform repository URL | https://github.com/sundayinibehe75-afk/petclinic-platform |
| Cloud platform | AWS |
| Cloud region | eu-central-1 (Frankfurt) |
| Cloud services used | EKS (managed node group on EC2, t4g.small), RDS for MySQL, VPC, ECR, Application Load Balancer, Route 53, ACM, Secrets Manager, IAM (OIDC provider and IRSA roles), EventBridge and SQS (Karpenter interruption handling), CloudWatch Logs (EKS control plane logs), S3 and DynamoDB (Terraform state and lock), AWS Budgets. In the cluster: Karpenter, Argo CD, External Secrets Operator, Prometheus, Grafana, Loki and Zipkin. |
| Deployment date | 20 December 2026 |
| Application URL | https://petclinic-dev.inibehesunday.online |

---

## Task A2 — Platform Repository and Architecture

### Goal

Show your individual platform architecture and explain how your repository is organized.

### Evidence

### Architecture Diagram

Add your architecture diagram showing the cloud resources, Kubernetes cluster, application traffic flow, deployment tools, and monitoring components.

![alt text](screenshots/Assignment-01-Task-A2.png)

### Architecture Decisions and Changes

Record significant architecture decisions, including changes from the proposed design. Copy the table for each decision you want to explain.

| Field | Your response |
| --- | --- |
| Decision name | All-public subnets, no NAT Gateway (ADR-0001) |
| Decision status | Accepted |
| Context | A NAT Gateway costs about $35–65 a month per environment, more than the rest of dev. VPC endpoints would also cost per endpoint. |
| Decision | Two public subnets in two AZs, no NAT, no VPC endpoints. Security groups are the perimeter: RDS accepts 3306 only from the node security group, and only the ALB accepts the internet, on 80 and 443. |
| Consequences | Saves the NAT cost. Less defense in depth, and nodes have public IPs. For real production I would move nodes and RDS to private subnets. |

| Field | Your response |
| --- | --- |
| Decision name | One generic Helm chart for all 8 services (ADR-0007) |
| Decision status | Accepted (supersedes ADR-0004, plain YAML) |
| Context | I started with plain YAML and Kustomize, but the 8 services were almost identical, so every change to the common pattern had to be made 8 times. |
| Decision | One chart, helm/petclinic-service/, with a values file per service and one per environment. Argo CD deploys from it. |
| Consequences | One place to change the common pattern. Templates are less transparent, so I check the output with helm template before committing. A ConfigMap change alone does not restart pods. |

| Field | Your response |
| --- | --- |
| Decision name | Karpenter instead of Cluster Autoscaler (ADR-0013) |
| Decision status | Accepted |
| Context | The managed node group has a fixed size range, so the cluster needs an autoscaler for load spikes and later for Spot capacity. |
| Decision | Karpenter, with an IRSA role for the controller, an SQS interruption queue fed by EventBridge rules, and a NodePool. The managed node group stays as base capacity. |
| Consequences | Faster scale-up and instance choice per workload. More IAM and one more controller to upgrade in step with the Kubernetes version. The controller policy uses scoped statements, not ec2:*. |

If you followed the proposed architecture without changes, write: **“No architecture changes were made.”**

---

#### Screenshot A2-1 — Platform Repository Structure

Add a screenshot of your platform repository’s folder structure in VS Code or GitHub.

Below the screenshot, identify the folders containing:

- Terraform infrastructure code.

- Kubernetes deployment files, Helm charts, and Helm values where used.

- CI/CD and ArgoCD configuration, or the deployment tools you selected.

- Claude Code configuration.

- Project documentation.

![alt text](screenshots/Assignment-01-Task-A2-1.png)

| Folder or file | What it holds |
| --- | --- |
| `terraform/` | Infrastructure as code: the modules and the dev and prod environments for VPC, EKS, RDS, ECR, DNS and secrets. |
| `k8s/` | Kubernetes manifests. `base` and `overlays` hold the Kustomize files, and `argocd` holds the Argo CD Applications. |
| `helm/` and `helm-values/` | One generic Helm chart for all 8 services, plus a values file per service and per environment. |
| `.github/workflows/` | CI/CD with GitHub Actions. The workflows update the image tags after a build. |
| `.claude/` and `CLAUDE.md` | Claude Code configuration: agents, hooks, rules and skills, plus the project rules in `CLAUDE.md`. |
| `docs/` | Documentation: architecture, runbook, security audit, Helm guide and ADRs. |
| `scripts/` | Helper scripts, for example installing the load balancer controller and validating Helm. |

---

## Task A3 — Individual Agentic AI Evidence — Required

### Goal

Demonstrate how you used Claude Code during your individual project and verified its work.

### Task You Worked On

Choose **one task** you completed using Claude Code—for example, configuring Terraform, reviewing Kubernetes manifests, or troubleshooting a deployment.

**What was the task, and how did Claude Code help?**

The task was a security audit of the whole infrastructure codebase before
I finished the project. I ran my security-auditor subagent, which is a
read-only agent that reviews Terraform, Kubernetes manifests and the
GitHub Actions workflows for exposed secrets, over-privileged IAM,
missing encryption and public access. It also runs Checkov over the
Terraform code through the AWS Terraform MCP server.

Claude Code produced a findings register in docs/security-audit.md, with
each finding given a severity, a file and line reference, and a
suggested fix. I worked through the Critical and High findings, fixed
them, and then ran the audit again to confirm.

### Evidence

#### Screenshot A3-1 — Working with Claude Code

Add a screenshot showing your request to Claude Code and its response or actions for the chosen task. Use additional screenshots if needed.

![alt text](screenshots/Assignment-01-Task-A3-1.png)

---

#### Screenshot A3-2 — Verification Result

Add a screenshot showing how you verified the result—for example, successful Terraform validation, a successful pipeline run, or Kubernetes pods showing `Running` with all containers ready.

![alt text](screenshots/Assignment-01-Task-A3-2.png)

**What did you check before accepting Claude Code’s work? Mention any recommendation you corrected or rejected, if applicable.**

For each finding I asked three questions: what exactly it changed, whether
it matched the story and the spec, and whether the report used words like
"public", "wildcard" or "unencrypted" that needed a closer look. I opened
the file and line myself rather than trusting the summary.

I rejected some recommendations. Checkov flagged the nodes and subnets as
publicly accessible (CKV_AWS_130). That is true, but it is a decision I
made on purpose: ADR-0001 chose public subnets with no NAT Gateway,
because a NAT Gateway costs more per month than the rest of the dev
environment. Instead of changing the design, I added a Checkov skip with
a comment pointing to that ADR, so the reason is recorded in the code.

I also rejected hardening that was not in the stories or the spec. My
project rule is to build what the acceptance criteria ask for and nothing
more, so extra suggestions were logged in the register as open findings
with their severity instead of being implemented.

**How did you confirm that the result worked?**

I ran the audit again against the current commit. It reported no Critical
or High findings, and confirmed that the only commit since the previous
audit, the RDS debug pod quoting fix in the runbook, was safe. The
remaining findings are Medium and Low and are recorded as open in
docs/security-audit.md with the reason.

### Claude Code Features Used

Which features supported your chosen task: `CLAUDE.md`, skills, subagents, MCP connections, or hooks?

Name the features used and briefly explain how they helped. You do not need to attach their configuration files.

- CLAUDE.md: the project rules, including least-privilege IAM and "no
  extras beyond the spec". The agent followed these rules when judging
  findings.
- Subagent: .claude/agents/security-auditor.md. A read-only agent limited
  to Read, Grep, Glob and non-mutating Bash, so it can report problems but
  cannot change or delete anything.
- Skill: /security-scan, which runs Checkov on a chosen module or on all
  of the Terraform and sorts the findings by severity.
- MCP: the AWS Terraform MCP server, used to run the Checkov scan, and the
  AWS Knowledge MCP server for checking AWS service details.
- Hooks: block-secret-commit.sh stops a commit that contains a secret, and
  block-destroy.sh stops Claude Code from running terraform destroy. These
  protected me while the audit work was going on.

**Use evidence from your individual project for this section.**

---

## Task A4 — Cloud Provisioning and Deployment

### Goal

Create the required cloud infrastructure and deploy Spring Petclinic to Kubernetes using your platform.

### Step 1 — Prepare the Environment

#### Prerequisites and Configuration

List the tools and configuration needed to run your deployment. Include the relevant configuration file names and required variable names. Do not include secret values.

Tools: AWS CLI v2 (credentials for eu-central-1), Terraform, kubectl, Helm,
Git, and Docker for the image builds in CI.

Configuration files:
- terraform/environments/dev/terraform.tfvars, copied from the committed
  terraform.tfvars.example. It is gitignored because it holds my own IP
  and account identifiers.
- terraform/environments/dev/backend.tf, which points Terraform at the S3
  state bucket (key petclinic/dev/terraform.tfstate) and the DynamoDB lock
  table.

Variables set in terraform.tfvars:
  aws_region, environment, project, vpc_cidr, public_subnet_cidrs,
  availability_zones, eks_cluster_admin_principal_arns,
  eks_public_access_cidrs, and dns_alb_dns_name (set after the ALB exists).

One variable is passed as an environment variable instead of a file, so the
value never touches the repo:
  TF_VAR_openai_api_key

#### Commands Used

Paste the commands you used to obtain your platform repository and prepare the application source or container images. If your pipeline performs these steps, provide the pipeline file link instead.

```text
# Platform repository
git clone https://github.com/sundayinibehe75-afk/petclinic-platform.git
cd petclinic-platform

# Application repository (source of the container images)
git clone https://github.com/sundayinibehe75-afk/spring-petclinic-microservices.git

# Terraform input values
cp terraform/environments/dev/terraform.tfvars.example \
   terraform/environments/dev/terraform.tfvars
# then edit it: my public IP as /32, and the IAM principals for cluster admin

# The secret is passed as an environment variable, never typed at a prompt
export TF_VAR_openai_api_key="<value>"

# Images: built and pushed to ECR by GitHub Actions in the application repo
#   .github/workflows/build-push.yml       (on push to main: detects which
#                                           services changed, calls the reusable
#                                           workflow per service, then dispatches
#                                           to the platform repo)
#   .github/workflows/ecr-build-push.yml   (reusable: builds one service image,
#                                           scans it with Trivy, pushes to ECR)
#   .github/actions/ecr-login              (composite action: OIDC login to AWS
#                                           and Docker login to ECR)
# The platform repo never builds images; it only updates the image tag:
#   .github/workflows/update-image-tags.yml      (receives the dispatch event)
#   .github/workflows/reusable-update-tags.yml   (writes image.tag, commits)
```

### Step 2 — Provision your selected cloud platform Resources

### Infrastructure Provisioning

Briefly explain how you created the cloud infrastructure. Include the commands you ran or the provisioning pipeline link.

I created the infrastructure with Terraform from
terraform/environments/dev. The root module calls the vpc, ecr, secrets,
eks, karpenter, rds and dns modules. I always run a plan first, save it to
a file, read it, and then apply exactly that saved plan, so what is applied
is what I reviewed.

#### Screenshot A4-1 — Successful Infrastructure Provisioning

Add a screenshot showing successful infrastructure provisioning. For Terraform, show the completed `terraform apply` output. If provisioning runs through a pipeline, show the successful run.

Include the reviewed plan summary if your workflow uses a plan and approval step.

![alt text](screenshots/Assignment-01-Task-A4-1.png)

---

#### Screenshot A4-2 — Cloud Resources

Add screenshots showing the cloud resources created for your individual project, with the cloud region visible. Use additional screenshots where needed.

![alt text](screenshots/Assignment-01-Task-A4-2a.png)
![alt text](screenshots/Assignment-01-Task-A4-2b.png)

### Step 3 — Deploy the Application

### Deployment Method

Briefly explain how you deployed Spring Petclinic to Kubernetes. Include the commands you ran or the deployment pipeline link.

Deployment is GitOps, with Argo CD doing the deploying and Helm as the packaging.

The 8 services share one generic Helm chart, `helm/petclinic-service/`, instead of 8 copies of the same manifests. Each service has a values file with its own port, profiles, config and init containers, and each environment has a values file with the namespace, the ECR registry, the RDS URL and the replica count. The service file is applied first and the environment file second, so the environment wins.

The flow:

1. In the application repository, `build-push.yml` detects which services changed, builds only those images and pushes them to ECR, tagged with the 7-character commit SHA.
2. It sends a `repository_dispatch` event to the platform repository, where `update-image-tags.yml` calls `reusable-update-tags.yml`. That sets `image.tag` in `helm-values/{service}.yaml` for the services that were built, and commits the change.
3. Argo CD watches the platform repository. Each service has an Application pointing at the chart with its two values files. In dev the sync policy is automated with prune and selfHeal, so the commit deploys by itself. In prod the sync is manual, so a person approves the release.

CI never deploys. The workflows hold no kubectl, no Helm and no AWS deployment credentials; they only change a line in Git, which keeps the cluster credentials out of CI.

When I rebuilt the dev cluster to verify the platform, I installed the releases directly with Helm, using the same chart and the same values files, because Argo CD had not been reinstalled on the new cluster:

```bash
helm upgrade --install customers-service helm/petclinic-service/ \
  -n petclinic-dev -f helm-values/customers-service.yaml \
  -f helm-values/dev.yaml

helm list -n petclinic-dev
```

Pipeline files:

- `.github/workflows/update-image-tags.yml`
- `.github/workflows/reusable-update-tags.yml`
- `k8s/argocd/applications/dev/`

#### Screenshots A4-3 — Build and Application Deployment

Add a screenshot of your successful image build-and-push workflow and a screenshot showing the application deployment succeeded. For the reference workflow, show GitHub Actions and ArgoCD applications marked `Synced` and `Healthy`. If you chose different tools, show equivalent results and explain the choice in your architecture decisions.

![alt text](screenshots/Assignment-01-Task-A4-3a.png)

![alt text](screenshots/Assignment-01-Task-A4-3b.png)

![alt text](screenshots/Assignment-01-Task-A4-3c.png)

---

#### Screenshot A4-4 — Kubernetes Pod Status

Run:

```bash
kubectl get pods -n petclinic-dev
```

Replace `<application-namespace>` with your application’s namespace.

Add a screenshot showing the application pods in the `Running` state, with all containers ready in the `READY` column. Explain any pods that are not running or ready.

![alt text](screenshots/Assignment-01-Task-A4-4.png)

### Startup Dependencies

Briefly explain:

1. How the application services receive their configuration.

Each service gets a ConfigMap that the chart renders from its values file,
loaded into the container with envFrom, holding the config server URL, the
JDBC URL and the observability settings. Shared Spring configuration comes
from the config-server at http://config-server:8888. The database username
and password are not in any file: Secrets Manager holds them, the External
Secrets Operator syncs them into the rds-credentials Kubernetes Secret, and
the chart injects them as environment variables with secretKeyRef.


2. How services discover and connect to one another.

Through Eureka. The discovery-server runs at discovery-server:8761 and every
service registers with it at startup. The api-gateway then routes requests
by service name rather than by IP address, so pods can be replaced without
changing any configuration.

3. How your deployment checks that services are ready to receive traffic.

Three Spring Boot Actuator probes on each container: a startup probe on
/actuator/health that allows up to five minutes for the JVM to start, a
readiness probe on /actuator/health/readiness that decides whether the pod
receives traffic, and a liveness probe on /actuator/health/liveness that
restarts the container if it stops responding. Services that depend on
others also have busybox init containers, wait-for-config-server and
wait-for-discovery-server, which poll those endpoints until they answer, so
a service does not start before its dependencies. From outside the cluster,
the ALB health-checks the api-gateway pods on /actuator/health on port 8080.

---

## Task A5 — Application Verification in the Cloud

### Goal

Verify that Spring Petclinic works correctly through your individual cloud deployment.

### Application URL

**Application URL:** https://petclinic-dev.inibehesunday.online

Complete the following checks using this deployment.

### Evidence

#### Screenshot A5-1 — Application Homepage

Open your application URL and add a screenshot showing the Spring Petclinic homepage, with the URL visible in the browser.

![alt text](screenshots/Assignment-01-Task-A5-1.png)

---

#### Screenshot A5-2 — Owners List

Navigate to **Find Owners** and search without entering a name. Add a screenshot showing the returned owners list.

![alt text](screenshots/Assignment-01-Task-A5-2.png)

---

#### Screenshot A5-3 — Pet Details and Visit History

Open an owner’s details. Add a screenshot showing their pets and visit history.

![alt text](screenshots/Assignment-01-Task-A5-3.png)

---

#### Screenshot A5-4 — Add a Visit

Add a visit for a pet using demonstration data. Submit it, then capture a screenshot showing the new visit in the pet’s visit history.

![alt text](screenshots/Assignment-01-Task-A5-4.png)

---

#### Screenshot A5-5 — Veterinarians List

Open the **Veterinarians** page. Add a screenshot showing the veterinarians and their specialties.

![alt text](screenshots/Assignment-01-Task-A5-5.png)

### Functional Test Summary

Briefly state whether all five checks passed. If any check failed, describe the issue and its current status.

All five checks passed. The homepage loaded over HTTPS, Find Owners
returned the full owners list, an owner's page showed their pets and
visit history, a new visit was added and appeared in the history, and
the Veterinarians page listed the vets with their specialties. This
confirmed the full path worked end to end: the ALB and TLS, the
api-gateway routing, the backend services, and the RDS database.

---

## Task A6 — Observability Verification

### Goal

Verify service registration, application health, metrics, dashboards, and request traces for your individual cloud deployment.

### Evidence

Use the tools listed below, or the equivalent tools selected for your architecture. If you used an alternative, name it and provide evidence of the same check. Explain the change in your architecture decisions.

#### Screenshot A6-1 — Eureka Service Registration

Open the Eureka dashboard. Take a screenshot showing the registered application services.

![alt text](screenshots/Assignment-01-Task-A6-1.png)

**List the registered services. If an expected service is missing, explain why.**

Six services are registered, all UP: admin-server, api-gateway,
customers-service, genai-service, vets-service and visits-service.

config-server and discovery-server are not in the list. config-server
starts first and is not a Eureka client, and discovery-server is Eureka
itself, so it is the registry rather than an entry in it.

---

#### Screenshot A6-2 — Application Health

Open Spring Boot Admin. Take a screenshot showing the application services and their health status.

![alt text](screenshots/Assignment-01-Task-A6-2.png)

**Are the services healthy? Explain any service reporting a problem.**

Yes, all services are healthy. Spring Boot Admin shows "all up" with 6
applications and 6 instances, and each one (admin-server, api-gateway,
customers-service, genai-service, vets-service, visits-service) reports UP.
None reported a problem.

---

#### Screenshot A6-3 — Prometheus Metrics

Generate application traffic by browsing owners, pet details, or veterinarians. Open Prometheus and run a query for an application request metric, such as `http_server_requests_seconds_count`, if available.

Take a screenshot showing the query and its result.

![alt text](screenshots/Assignment-01-Task-A6-3.png)

**What does this metric measure, and what does your result show?**

http_server_requests_seconds_count counts how many HTTP requests a service
has handled, labelled by URI, method, status and outcome. The query
returned 34 series. The rows are from customers-service and show counts
rising per endpoint: the Actuator health scrapes have the highest counts
(/actuator/health 225, /actuator/health/** 745), and the application paths
I browsed also appear, /owners with 9 and /owners/{ownerId} with 4, all
with status 200 and outcome SUCCESS. This confirms the service is receiving
traffic and reporting metrics.

---

#### Screenshot A6-4 — Grafana Dashboard

Open a Grafana dashboard displaying metrics from your cloud deployment. Take a screenshot showing panels with data.

![alt text](screenshots/Assignment-01-Task-A6-4.png)

**Choose one panel and briefly explain what it shows about your application.**

The dashboard is "Petclinic - customers-service". The Request rate (RPS)
panel shows the service handling about 0.3 requests per second while I
browsed, the Error rate (5xx) panel shows "No data", meaning no server
errors, and the Latency p95/p99 panel shows response times, with p99
peaking around 125ms under load and settling afterwards. Taking the Request
rate panel: it confirms Grafana is reading live traffic for this service
from Prometheus.

---

#### Screenshot A6-5 — Zipkin Request Trace

Perform an action in Spring Petclinic, such as searching for owners. Open Zipkin, find a trace from that activity, and open its details.

Take a screenshot showing the trace and the services involved.

![alt text](screenshots/Assignment-01-Task-A6-5.png)

**Which services appear in the trace, and what does it show about the request’s flow?**

The trace is a GET request through the gateway, 49.5ms, 3 services, 26
spans. The services are api-gateway, customers-service and petclinic (the
database layer). The flow is: the request enters at api-gateway, which
routes it to customers-service for GET /owners, which then opens a
connection and runs the database queries (the petclinic query and
result-set spans). So the trace shows one request passing from the gateway
to the backend service and down to the database, with the time each step
took.

---

## Task A7 — Troubleshooting and Validation

### Goal

Describe one issue you investigated during your individual project, how you resolved it, and how you verified the result.

### Issue and Resolution

Briefly answer the following:

1. **What went wrong?** Describe the problem and any error message you received.

 Running helm template with only the per-service values file failed:

  Error: execution error at
  (petclinic-service/templates/deployment.yaml:48:20):
  values: image.registry is required (set it in helm-values/{env}.yaml)

No manifests were rendered. 

2. **How did you investigate it?** Explain which logs, Kubernetes events, or command outputs you checked and what you found.

The error pointed to deployment.yaml line 48, where the template builds the
container image name using the petclinic.image helper. That helper uses
Helm's required function for image.registry. I then checked the values
files and found image.registry is set only in the environment files
(helm-values/dev.yaml and prod.yaml), not in the per-service file I had
passed on its own.

3. **What caused the problem, and how did you fix it?**

The chart is built to take two values files: the per-service file (image
name and tag, port, profiles) and the environment file (namespace,
registry, RDS URL, replicas). I had passed only the service file, so
image.registry was missing. I fixed it by passing both, service first and
environment second:

  helm template api-gateway helm/petclinic-service/ -f helm-values/api-gateway.yaml -f helm-values/dev.yaml

With both files it rendered the four objects: ServiceAccount, ConfigMap,
Service and Deployment.

4. **How did Claude Code help?** Explain its role and how you reviewed its recommendations. If you solved this issue without Claude Code, state that.

I diagnosed this myself by reading the error and the chart's image helper.
Claude Code confirmed that image.registry is an environment-level value
that lives in helm-values/dev.yaml, which matched what I found.

### Evidence

#### Screenshot A7-1 — Problem or Investigation

Add a screenshot showing the error or the logs, events, or command output you used to investigate it.

![alt text](screenshots/Assignment-01-Task-A7-1.png)

---

#### Screenshot A7-2 — Verification After the Fix

Add a screenshot showing that the issue was resolved—for example, a successful pipeline run, application functionality restored, or Kubernetes pods running with all containers ready.

![alt text](screenshots/Assignment-01-Task-A7-2.png)

**Briefly explain how this result confirms the fix worked.**

Passing both values files renders the manifests (ServiceAccount, ConfigMap,
Service, Deployment), confirming the fix worked.

---

If you did not encounter an issue, describe one validation check you performed, what you investigated, and what the result confirmed. Include screenshots of the check and its result.

---

## Task A8 — Cleanup and Cost Control

### Goal

Remove the cloud resources created for your individual project and check for any remaining resources that could incur charges.

### Cleanup

Capture all required deployment screenshots before removing resources.

**What commands or automation did you use to remove your resources?**

```bash
# 1. Delete observability workloads and volumes, then confirm no PVs remain
kubectl delete deployment,daemonset --all -n monitoring
kubectl delete deployment --all -n tracing
kubectl delete pvc --all -n monitoring
kubectl delete pvc --all -n tracing
kubectl get pv

# 2. Delete the Ingress, then wait until the ALB is gone
kubectl delete -f k8s/base/ingress/ingress.yaml
aws elbv2 describe-load-balancers --region eu-central-1 \
  --query 'LoadBalancers[?contains(LoadBalancerName, `petclini`)].LoadBalancerName' \
  --output text

# 3. Targeted destroy of the costly modules only (apply run by me; a hook
#    blocks Claude Code from destroy)
cd terraform/environments/dev
terraform plan -destroy -target=module.eks -target=module.karpenter -target=module.rds -out plan.out
terraform apply plan.out
```

I destroyed only the compute, autoscaler and database modules (EKS, Karpenter, RDS). I deliberately kept module.dns, module.secrets, module.vpc, module.ecr and the Terraform state backend, so I can rebuild without re-issuing the TLS certificate or losing state. The destroy removed 46 resources (EKS 26, Karpenter 14, RDS 6).

### Evidence

#### Screenshot A8-1 — Cleanup Result

Add a screenshot showing successful cleanup—for example, completed `terraform destroy` output or a successful cleanup pipeline run.

![alt text](screenshots/Assignment-01-Task-A8-1.png)

---

#### Screenshot A8-2 — Remaining Resources

Check the AWS or Azure portal for any remaining project resources, including:

- Kubernetes clusters and worker nodes, such as EKS or AKS.

- Load balancers.

- Disks, volumes, and snapshots.

- NAT gateways, if created, and allocated public IP addresses.

- Databases, container registries, and any other resources created for your project.

Add screenshots showing the results of your checks.

![alt text](screenshots/Assignment-01-Task-A8-2a.png)
![alt text](screenshots/Assignment-01-Task-A8-2b.png)
![alt text](screenshots/Assignment-01-Task-A8-2c.png)

![alt text](screenshots/Assignment-01-Task-A8-2d.png)
![alt text](screenshots/Assignment-01-Task-A8-2e.png)

**Did any project resources remain?** If yes, list them, explain why they remain, whether they could incur charges, and when you will remove them. Otherwise, state that no project resources remain.

Yes, a few resources remain on purpose. The costly ones are all gone: no
EKS cluster or worker nodes, no RDS database, no load balancer, no EBS
volumes, and no running EC2 instances. I verified this with the AWS CLI
after the destroy.

What remains, and why:
- VPC, subnets, internet gateway, security groups: kept so the environment
  can be rebuilt. They cost nothing, because there is no NAT Gateway
  (ADR-0001) and no allocated Elastic IPs.
- ECR repositories: kept so I do not have to rebuild and push all images
  again. Cost is only ECR storage, a few cents per month for small images.
- Route 53 hosted zone and ACM certificate: kept so the domain and the TLS
  certificate survive. The hosted zone is about $0.50 per month; the ACM
  certificate is free. Deleting the certificate's validation record would
  stop auto-renewal, so it is left in place.
- Secrets Manager (two secrets) and the S3 state bucket with the DynamoDB
  lock table: kept for state and credentials. These are a few cents per
  month when idle.
- AWS Budgets: kept, free, so I keep getting cost alerts.

I will remove these only when I am finished with the project entirely. They
total well under a dollar a month, and keeping them lets me rebuild the
whole stack from Terraform in about 15 minutes.

---

## Task A9 — Personal Reflection

### Goal

Reflect on your individual project, technical decisions, and experience using Claude Code.

### Reflection Questions

Answer each question briefly in your own words.

#### 1. What was the most challenging part of deploying your platform to your selected cloud platform, and how did you handle it?

The hardest part was understanding how all the pieces connect, since this
was my first microservices deployment. It was not one tool but many working
together: images built in one repo, configuration held in another, Argo CD
deploying from Git, Helm packaging the services, and everything running on
small t4g.small nodes with limited memory. I handled it by going slowly,
reading my own repo and the ADRs, and checking each change against the
acceptance criteria before accepting it, rather than trying to understand
everything at once.

#### 2. What belongs in your platform repository, and how is it different from the application repository?

The application repository holds the Java source code for the 8 services
and the CI that builds images and pushes them to ECR. The platform
repository holds everything about running the app: the Terraform
infrastructure, the Helm chart and values, the Argo CD Applications, and
the CI that only updates the image tag. The split keeps code separate from
deployment, and it keeps cluster credentials out of CI, because the
platform repo only changes a line in Git and Argo CD does the deploying.

#### 3. How did Claude Code help you, and which decisions did you make yourself?

Claude Code helped me write the Terraform modules, the Helm chart and the
Kubernetes manifests, and it ran the security audit. I made the design
decisions myself and recorded them as ADRs: public subnets with no NAT
Gateway to save cost, single-AZ RDS, Helm over plain YAML, and Karpenter
for autoscaling. I reviewed every change before accepting it, rejected
anything beyond the stories and the spec, and did all the commits and
pushes myself.

#### 4. How did you verify that the application worked beyond checking that the Kubernetes pods were running?

I checked the application actually worked end to end. All six services
registered in Eureka and showed UP in Spring Boot Admin. I browsed owners
and vets in the UI, and I added a visit and saw it saved, which proved the
write path to the RDS database. Prometheus showed the request metrics
rising, Grafana showed the request rate and latency, and a Zipkin trace
showed one request flowing from the gateway to customers-service and down
to the database.

#### 5. How did you manage secrets, control network access, and provide configuration to the application?

Secrets: the database password and the OpenAI key live in AWS Secrets
Manager, and the External Secrets Operator syncs them into Kubernetes
Secrets. No secret is ever committed to Git. Network: security groups are
the perimeter, so RDS accepts 3306 only from the EKS nodes and only the ALB
accepts the internet, on 80 and 443, and NetworkPolicies limit pod traffic.
Configuration: each service gets a ConfigMap from its Helm values file, and
shared settings come from the config-server.

#### 6. What would you improve before using this platform for a real production workload, and why?

A few things. I would move the nodes and RDS into private subnets with a
NAT Gateway or VPC endpoints, instead of the public-subnet design I chose
to save cost. I would make RDS multi-AZ for failover, instead of single-AZ.
I would make the observability stack (Loki especially) highly available,
since right now logs are lost if the cluster goes down. I would pin the
GitHub Actions to commit SHAs for supply-chain safety, which is already
noted as a TODO in the build workflow. And I would close the remaining
Medium findings from the security audit.

---

## Task A10 — LinkedIn Post — Individual Cloud Deployment

### Goal

Publish a separate LinkedIn post sharing your individual cloud deployment, what you learned, and how you used Claude Code.

### Post Requirements

Write the post in your own words. Suggested length: **150–300 words**.

Include:

- What you personally built and deployed to AWS or Azure using Kubernetes.
- The main tools used and any architecture decision you want to highlight.
- How you used Claude Code and verified its work.
- A challenge you resolved or a technical lesson you learned.
- A screenshot of your working application.
- Your platform architecture diagram.
- Your individual platform repository link and application URL.
- Tags for Pravin Mishra and your co-mentors.

If you removed the cloud resources after verification, mention that the deployment was cleaned up.

Include these hashtags and add **#AWS** or **#Azure** for your selected cloud platform:

**#DMIByPravinMishra #DevOps #AgenticAI**

### Required Credit Note

Add the following at the end of your post. Replace `YOUR-GITHUB-USERNAME` with your GitHub username and tag Pravin Mishra using LinkedIn’s tagging feature.

**P.S. This post is part of the DevOps Micro Internship (DMI) with Agentic AI — Cohort 3 — by [Pravin Mishra](https://www.linkedin.com/in/pravin-mishra-aws-trainer/). My graded progress is public: https://dmi.pravinmishra.com/s/YOUR-GITHUB-USERNAME.html · Start your DevOps journey: https://dmi.pravinmishra.com/?utm_source=student&utm_medium=ps-linkedin&utm_campaign=cohort3**

**Interested in joining DMI Cohort 4?** Join the waiting list to receive program details and next steps: [https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform](https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform)

### Evidence

#### LinkedIn Post URL

Paste your published LinkedIn post URL here:

https://www.linkedin.com/posts/emmanuel-sunday-210a08323_dmibypravinmishra-devops-agenticai-ugcPost-7541144974952939520-trVV/?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFHXXywBq0IrgBBhbi5ULmCrDuZgCEYc6fQ

---

#### Screenshot A10-1 — Published LinkedIn Post

Add a screenshot showing your published caption, project image, and required credit note. Use additional screenshots if the full post does not fit in one image.

![alt text](screenshots/Assignment-01-Task-A10-1a.png)
![alt text](screenshots/Assignment-01-Task-A10-1b.png)
![alt text](screenshots/Assignment-01-Task-A10-1c.png)

---

## Task A11 — Blog — Individual Cloud Deployment

### Goal

Publish a technical walkthrough explaining your individual cloud deployment, architecture decisions, and experience using Claude Code.

### Blog Requirements

Write the blog in your own words. Suggested length: **700–1,200 words**.

Include:

- An overview of Spring Petclinic and the purpose of your platform repository.
- Your AWS or Azure architecture diagram and the prerequisites for deployment.
- Any significant architecture changes, why you made them, and their trade-offs.
- Infrastructure provisioning and Kubernetes deployment steps, with relevant commands and configuration examples.
- How you used Claude Code, reviewed its recommendations, and verified the results.
- Screenshots of the working application, functionality checks, and monitoring results.
- A challenge you resolved and what you learned.
- How you cleaned up cloud resources and checked for remaining costs.
- Your individual platform repository link and application URL, if publicly accessible.

### Required Credit Note

Add the following at the end of your blog. Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

**P.S. This post is part of the DevOps Micro Internship (DMI) with Agentic AI — Cohort 3 — by [Pravin Mishra](https://www.linkedin.com/in/pravin-mishra-aws-trainer/). My graded progress is public: https://dmi.pravinmishra.com/s/YOUR-GITHUB-USERNAME.html · Start your DevOps journey: https://dmi.pravinmishra.com/?utm_source=student&utm_medium=ps-blog&utm_campaign=cohort3**

**Interested in joining DMI Cohort 4?** Join the waiting list to receive program details and next steps: [https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform](https://docs.google.com/forms/d/e/1FAIpQLSdJTrzJi33PvpccoAiPOaN2RuYpPEk_ltzRQsEqM6YbkYEBCg/viewform)

### Evidence

**Blog platform:** Medium

**Blog title:** Deploying Spring PetClinic on AWS EKS: A GitOps Platform Walkthrough

#### Published Blog URL

Paste your published blog URL here:

https://medium.com/@sundayinibehe75/deploying-spring-petclinic-on-aws-eks-a-gitops-platform-walkthrough-759fc83bec14

Ensure that the published blog and its images can be viewed by the submission reviewer.

---

## Submission Instructions

- Complete Tasks A1–A11.

- Submit one completed Markdown document per student through the assignment submission GitHub repository, following the cohort folder and filename instructions.

- Include all requested screenshots, answers, architecture diagrams, repository links, presentation slides, and presentation recording.

- Include **LinkedIn post URL and blog URL** for the ndividual project.

- Add the required credit note. Replace `YOUR-GITHUB-USERNAME` with your GitHub username.

- Store screenshots in an accessible evidence folder and use working image links.

- Review all screenshots, logs, and files for credentials and sensitive information before submitting.

## Completion Checklist

### Part A — Individual Project

- [ ] My individual platform repository, cloud region, deployment date, cloud services, and application URL are recorded.

- [ ] My architecture diagram, repository structure screenshot, and architecture decisions or no-change statement are included.

- [ ] Claude Code evidence shows my own workflow, review, and verification.

- [ ] Cloud provisioning, application deployment, and Kubernetes pod status screenshots are included.

- [ ] Homepage, owners, pet details, visit history, newly added visit, and veterinarians checks are complete.

- [ ] Service discovery, application health, metrics, dashboard, and tracing evidence and explanations are included.

- [ ] Troubleshooting or validation evidence is included.

- [ ] Cleanup evidence and any remaining resources are documented.

- [ ] All personal reflection questions are answered.

- [ ] My individual-project LinkedIn post is published, with its URL and screenshot included.

- [ ] My individual-project blog is published and linked.

### Document Quality

- [ ] Application code was not modified; platform changes are in the platform repositories.

- [ ] All response placeholders have been replaced.

- [ ] Screenshots are readable, labelled, and accessible.

- [ ] Repository links, presentation links, published posts, and images are accessible to reviewers.

- [ ] Both LinkedIn posts and both blogs include the required credit note.

- [ ] My GitHub username is correctly inserted in each graded-progress URL.

- [ ] No credentials, secrets, or sensitive information are exposed.

- [ ] I have completed the submission requirements and explained significant architecture decisions or changes.

## Student Declaration

I confirm that this submission accurately represents my individual deployment. I have documented my use of Claude Code, reviewed its outputs, and can explain the platform configuration, technical decisions, and verification evidence submitted.

**Full name:** Inibehe Emmanuel Sunday  

**Date:** 22 December 2026

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*
