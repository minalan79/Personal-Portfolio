# Minalan A S | DevOps & Cloud Engineering

DevOps Engineer with 4+ years of experience designing multi-account AWS platforms, building CI/CD systems, and automating cloud operations across Linux, Windows, and Kubernetes workloads. Based in Bengaluru, Karnataka. AWS Certified Solutions Architect – Associate and recipient of the **Innovative Hat (2025)** and **Tech Wizard (2024)** awards.

[Portfolio](https://minalan79.github.io/Personal-Portfolio/) · [GitHub](https://github.com/minalan79) · [LinkedIn](https://www.linkedin.com/in/minalan-a-s/)

## Impact highlights

| Outcome | Area |
| --- | --- |
| **10+ accounts** | AWS environments built and secured with Terraform and CloudFormation |
| **2 days → 4 hours** | Deployment time reduced through CI/CD automation and zero-downtime releases |
| **1 day → 10 sec** | Multi-account AWS inventory reporting automated with Python, Bash, and Lambda |
| **250+ instances** | Covered by Grafana and CloudWatch dashboards and alerts across 20+ services |
| **140+ instances** | RHEL and Windows EC2 OS upgrades with blue-green strategy and 99.9%+ uptime |
| **80% reduction** | On-premises storage utilization offloaded via hybrid Azure File Sync |
| **1 day → 1 hour** | Base image build time cut using Packer pipelines for CIS-hardened golden AMIs |
| **95%+ compliance** | Patch compliance achieved using Qualys, Trivy, and AWS Systems Manager |

## Featured projects

### [Kronos](https://github.com/minalan79/Kronos) · One-command Kubernetes platform provisioning

`Terraform` · `Python` · `AWS` · `Azure` · `Kubernetes`

Built with Terraform and Python to automate production-grade Kubernetes cluster setup across AWS, Azure, and local environments. Includes an end-to-end Azure AKS deployment workflow where Azure Pipelines builds the Flask container image, provisions infrastructure, and deploys the application with readiness/liveness probes and resource requests and limits.

| What to review | Where to start |
| --- | --- |
| How the AKS cluster is configured | [Terraform cluster definition](https://github.com/minalan79/Kronos/blob/main/terraform/azure/cluster.tf) |
| How the build, infrastructure, and deployment stages fit together | [Azure Pipelines workflow](https://github.com/minalan79/Kronos/blob/main/azure-pipelines.yml) |
| How Kubernetes checks app health and manages resource allocation | [Deployment manifest](https://github.com/minalan79/Kronos/blob/main/k8s/deployment.yaml) |

### [Kubernetes Config Validator](https://github.com/minalan79/k8s-config-validator) · Catching manifest errors before deployment

`Go` · `Kubernetes` · `CLI`

A Go CLI that validates Kubernetes manifests against version-specific schemas before deployment, catching misconfigurations early and enforcing platform guardrails. It accepts files, directories, and stdin, and returns a nonzero exit code on validation failures so it can run as a CI check.

Start with the [usage examples and sample output](https://github.com/minalan79/k8s-config-validator#usage), then inspect the [invalid manifest fixture](https://github.com/minalan79/k8s-config-validator/blob/master/example-manifests/test-invalid.yml) to see an input the validator is designed to catch.

## Professional experience

### Associate SME – DevOps · Microland Limited
*Bengaluru, Karnataka · July 2025 – Present*

- **Cloud infrastructure:** Built and secured 10+ AWS accounts using Terraform and CloudFormation to provision core networking, compute, and storage with security controls.
- **CI/CD & governance:** Engineered Jenkins, GitHub Actions, and Azure DevOps pipelines, cutting deployment time from 2 days to 4 hours with zero-downtime releases. Established AWS CodeCommit branching and approval workflows to improve code quality and release reliability.
- **Containers & Kubernetes:** Managed workloads on AWS EKS and ECS using Docker, Dockerfile, ECR, Kubernetes deployments, services, and NGINX Ingress to replace a legacy process causing recurring outages.
- **Observability & automation:** Built Grafana and CloudWatch dashboards and alerts for 250+ instances and 20+ production services, reducing MTTR. Automated multi-account AWS inventory reporting with Python, Bash, and AWS Lambda, reducing runtime from 1 day to 10 seconds.
- **Lifecycle & hybrid cloud:** Authored runbooks and upgraded 140+ Linux (RHEL) and Windows EC2 instances using blue-green deployment and rollback strategies, maintaining 99.9%+ uptime across 20+ services. Designed a hybrid Azure File Sync architecture offloading on-premises workloads (80% storage reduction) with secrets managed in Azure Key Vault.

### Senior Administrator – DevOps · Microland Limited
*Bengaluru, Karnataka · June 2022 – June 2025*

- **Configuration & SRE operations:** Automated configuration management for 100+ Linux and Windows EC2 instances using Ansible and AWS CodeDeploy. Managed production on-call support, cross-functional incident response, and PKI and SSL/TLS certificate lifecycles with zero certificate-related outages.
- **Data platforms & IaC state:** Provisioned 30+ Oracle DB and RDS instances alongside MySQL and DynamoDB using Ansible, Multi-AZ, automated backups, and Terraform state locking with DynamoDB.
- **Image & patch automation:** Built and maintained Packer pipelines for CIS-hardened golden AMIs, cutting base image build time from 1 day to 1 hour. Implemented vulnerability scanning and remediation with Qualys, Trivy, and AWS Systems Manager Patch Manager, achieving 95%+ patch compliance.
- **Security & cloud migration:** Hardened IAM policies and Security Groups under the Principle of Least Privilege (PoLP). Migrated 10+ applications from on-premises to AWS, improving scalability and achieving 30% faster deployment cycles.

## Technical skills

- **Cloud & platforms:** AWS (EC2, Lambda, S3, EBS, EFS, VPC, Route 53, IAM, STS, ASG, ACM, SES, EventBridge, Systems Manager), Azure (File Sync, VMs, Storage Accounts, Resource Groups, Key Vault), GCP
- **IaC & automation:** Terraform (modules, workspaces, remote state, state locking, tfsec, checkov, tflint), HCL, CloudFormation, Ansible, Packer, Python, Boto3, Bash, PowerShell, Go
- **CI/CD & GitOps:** Jenkins (Declarative, Groovy), GitHub Actions, Azure DevOps, AWS CodePipeline, CodeCommit, CodeDeploy, ArgoCD, SonarQube, JFrog Artifactory, Git
- **Containers & networking:** Kubernetes, kubectl, AWS EKS, AWS ECS, AWS ECR, AKS, Helm, Docker, Podman, NGINX Ingress, ALB/NLB, Transit Gateway, PrivateLink, AWS WAF, TCP/IP, DNS, VPNs
- **Observability & SRE:** Grafana, Prometheus, CloudWatch, Splunk, SLO/SLI tracking, incident management, RCA, blue-green deployments, RHEL, Windows Server, systemd
- **Security & databases:** Qualys, Trivy, KMS, Secrets Manager, HashiCorp Vault, PKI, SSL/TLS, Active Directory, RDS, Oracle, MySQL, PostgreSQL, DynamoDB, MongoDB, Redis, SQL

## Education, certifications & awards

- **Bachelor of Technology, Civil Engineering** — National Institute of Technology, Trichy (May 2022) · CGPA 8.56, First class with distinction
- **AWS Certified Solutions Architect – Associate** (SAA-C03)
- **Microsoft Certified: Azure Fundamentals** (AZ-900)
- **JavaScript Algorithms and Data Structures** (freeCodeCamp)
- **Awards:** Innovative Hat (2025), Tech Wizard (2024) · Microland Limited
- **Languages:** English, Tamil

## About this repository

The live portfolio is a static, zero-JavaScript page in [`index.html`](index.html), deployed automatically to GitHub Pages by [`.github/workflows/pages.yml`](.github/workflows/pages.yml) on pushes to `main` touching `index.html` or the workflow file. No build step is required to preview it locally—open `index.html` directly in a browser. The Vite/React files under `src/` are unused starter template files.
