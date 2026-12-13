# ShopFlow Project - Kubernetes Application Industrialization

## 1. Project objective

Build a realistic DevOps project to develop the skills needed to deploy, automate, and operate an application on Kubernetes.

The goal is to take on the role of a DevOps / Platform Engineer working in a company and carry out the main stages of application platform engineering:

- Containerizing and deploying applications.
- Creating and maintaining Helm charts.
- Managing multiple environments.
- Automating deployments with a CI/CD pipeline.
- Implementing a GitOps architecture.
- Securing and monitoring the application.
- Managing upgrades, incidents, and rollbacks.

The final result should be a professional project hosted on GitHub and suitable for inclusion in a portfolio.

## 2. Application

**Google Online Boutique (Microservices Demo)**

An open-source e-commerce application developed by Google. It consists of 11 microservices built with different technologies that communicate with one another.

The application includes, among other components:

- A frontend.
- A product catalog.
- A cart service.
- A payment service.
- An order service.
- A shipping service.
- Several other microservices.

Using an existing application makes it possible to focus on infrastructure and platform engineering rather than building a business application from scratch.

The main focus will be on the application's infrastructure and industrialization.

Resources:

- Repository: [https://github.com/GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)
- Official Helm chart: [https://github.com/GoogleCloudPlatform/microservices-demo/tree/main/helm-chart](https://github.com/GoogleCloudPlatform/microservices-demo/tree/main/helm-chart)
- Kubernetes manifests: [https://github.com/GoogleCloudPlatform/microservices-demo/tree/main/kubernetes-manifests](https://github.com/GoogleCloudPlatform/microservices-demo/tree/main/kubernetes-manifests)

The official Helm chart will be used as a reference for understanding best practices. The next step will be to create custom charts in a separate repository.

## 3. Technology stack

### Core tools — install at the beginning

| Tool | Purpose |
| --- | --- |
| GitHub | Source code and repository management |
| Git | Branches, commits, and pull requests |
| Docker | Containerization |
| Kubernetes | Application orchestration |
| Kind | Local Kubernetes cluster |
| kubectl | Kubernetes cluster administration |
| Helm | Application packaging and deployment |

### Platform engineering tools — introduce progressively

| Tool | Purpose |
| --- | --- |
| GitLab CI/CD | Automating tests and deployments |
| Argo CD | GitOps and Kubernetes synchronization |
| Trivy | Security scanning for images and configurations |
| Prometheus | Metrics collection |
| Grafana | Dashboards and visualization |
| Vault | Secrets management |
| Terraform | Cloud infrastructure automation |

There is no need to install everything at the start. Add tools as the project requires them.

## 4. Overall architecture

The project will be organized into three main areas.

**Application**

- Google Online Boutique.
- Its 11 microservices.
- Redis for cart management.

**Kubernetes platform**

- Kind.
- Kubernetes.
- Helm charts.
- Ingress.
- Namespaces.
- Environment-specific configurations.

**Platform engineering and automation**

- GitHub.
- GitLab CI/CD.
- Argo CD.
- Security.
- Monitoring.
- Documentation and operational procedures.

The final goal is to deploy and maintain the application in an automated and reproducible way.

## 5. Project roadmap

The project will be divided into five main phases.

### Phase 1 — Set up the environment and explore the application

Objective: create a working environment before starting the Helm work.

Tasks:

- Install Docker, Kind, kubectl, and Helm.
- Create a local Kubernetes cluster.
- Clone or download Google Online Boutique.
- Deploy the application using its existing manifests.
- Verify that the microservices are working.
- Review the Kubernetes resources used by the application.

Deliverable: a working application running on a local Kubernetes cluster, along with an initial understanding of its architecture.

### Phase 2 — Create and standardize Helm charts

Objective: replace standard Kubernetes manifests with reusable Helm charts.

Tasks:

- Create an initial chart for the frontend.
- Learn Helm templates and values.yaml files.
- Make images, ports, replicas, and resource settings configurable.
- Create shared templates.
- Use helpers (_helpers.tpl).
- Standardize Deployments, Services, probes, and labels.
- Gradually extend the charts to the other microservices.
- Manage dependencies, especially Redis.

Deliverable: functional, reusable, and standardized Helm charts.

### Phase 3 — Manage environments and automate deployments

Objective: deploy the application to multiple environments without changing the templates.

Target environments:

- DEV
- QA
- STAGING
- PROD

Tasks:

- Create environment-specific values files.
- Adjust resource settings and replica counts.
- Manage image versions.
- Separate application configuration from secrets.
- Build a GitLab CI/CD pipeline.
- Automate Helm chart tests.
- Automate image builds and publishing.
- Set up Argo CD.
- Connect Argo CD to the Git repository.
- Automate deployments using GitOps.

Deliverable: a CI/CD and GitOps workflow that deploys applications and promotes them between environments.

### Phase 4 — Secure and monitor the platform

Objective: apply security best practices and gain visibility into the application's health and behavior.

Tasks:

- Configure security contexts.
- Prevent containers from running as root.
- Configure RBAC permissions.
- Implement NetworkPolicies.
- Manage secrets with Vault or an equivalent solution.
- Scan images and configurations with Trivy.
- Install Prometheus and Grafana.
- Configure metrics and dashboards.
- Set up alerts.

Deliverable: a secure and monitored platform.

### Phase 5 — Operations and maintenance

Objective: maintain the platform and troubleshoot problems that may occur in production.

Tasks:

- Test Helm upgrades.
- Manage release versions.
- Perform rollbacks.
- Simulate Kubernetes incidents.
- Diagnose pod, service, and deployment issues.
- Fix configuration errors.
- Test migrations.
- Write operational procedures.
- Document the architecture and operational tasks.

Examples of incidents to simulate:

- Pod in CrashLoopBackOff.
- ImagePullBackOff.
- Pod stuck in Pending.
- Unreachable service.
- Failed Helm upgrade.
- Argo CD application OutOfSync.
- Failed rollback.

Deliverable: documented maintenance procedures, runbooks, and troubleshooting scenarios.

## 6. Project backlog

Tasks will be tracked as Jira tickets or GitHub Projects issues.

| ID | Task | Priority |
| --- | --- | --- |
| SF-001 | Set up the local Kubernetes environment | High |
| SF-002 | Deploy the existing application | High |
| SF-003 | Review the Kubernetes manifests | High |
| SF-004 | Create the first frontend Helm chart | High |
| SF-005 | Configure charts using values.yaml | High |
| SF-006 | Manage multiple environments | High |
| SF-007 | Create reusable charts | High |
| SF-008 | Manage Helm dependencies | Medium |
| SF-009 | Automate chart testing | High |
| SF-010 | Build the CI/CD pipeline | High |
| SF-011 | Deploy with Argo CD | High |
| SF-012 | Secure deployments | Medium |
| SF-013 | Set up monitoring | Medium |
| SF-014 | Test upgrades and rollbacks | High |
| SF-015 | Document operations | High |

Each ticket should include:

- Context.
- Objective.
- Technical tasks.
- Expected deliverables.
- Acceptance criteria.
- Tests to perform.

## 7. Git repository structure

The main repository will be organized as follows:

```text
shopflow-platform/
│
├── application/
│   └── online-boutique/
│
├── helm-charts/
│   ├── frontend/
│   ├── cartservice/
│   ├── checkoutservice/
│   ├── paymentservice/
│   ├── productcatalogservice/
│   └── redis/
│
├── environments/
│   ├── dev/
│   ├── qa/
│   ├── staging/
│   └── production/
│
├── gitops/
│   ├── applications/
│   └── projects/
│
├── .gitlab/
│   └── ci/
│
├── security/
├── observability/
├── tests/
│
└── docs/
    ├── architecture.md
    ├── deployment.md
    ├── rollback.md
    └── runbooks/
```

## 8. Expected outcome

By the end of the project, I should be able to demonstrate that I can:

- Deploy a distributed application on Kubernetes.
- Create and maintain Helm charts.
- Standardize deployments across multiple microservices.
- Manage multiple environments.
- Automate tests and deployments.
- Use Argo CD and GitOps.
- Secure deployments.
- Monitor an application with Prometheus and Grafana.
- Manage upgrades and rollbacks.
- Diagnose and resolve incidents.
- Document infrastructure and operational procedures.

The GitHub repository should contain the charts, pipelines, configurations, tests, and documentation needed to present the project in a DevOps, SRE, or Platform Engineer interview.

## 9. Working method

The project will be delivered progressively, as it would be in a company.

For each ticket:

1. Understand the requirement and its context.
2. Identify the technical work required.
3. Implement the changes in the development environment.
4. Test the result.
5. Version the work with Git.
6. Document important details.
7. Complete a technical review before moving to the next ticket.

The goal is to follow a professional workflow: understand, implement, test, deliver, and maintain.

## 10. First step

Start with ticket **SF-001: Set up the local Kubernetes environment**.

Recommended tools:

- Docker.
- Kind.
- kubectl.
- Helm.
- GitHub.

Next, deploy Google Online Boutique before starting to create the Helm charts.

**Important principle: do not try to build everything at once. Each stage must work and be validated before moving on to the next one.**
