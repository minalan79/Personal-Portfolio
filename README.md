# Minalan A S | DevOps & Cloud Engineering

DevOps Engineer with 4+ years of experience designing multi-account AWS platforms, building CI/CD systems, and automating cloud operations across Linux, Windows, and Kubernetes workloads. AWS Certified Solutions Architect – Associate and recipient of the Innovative Hat (2025) and Tech Wizard (2024) awards.

## Featured projects

### [Kronos](https://github.com/minalan79/Kronos) · One-command Kubernetes platform provisioning

Built with Terraform and Python to automate production-grade Kubernetes cluster setup across AWS, Azure, and local environments. Includes an end-to-end Azure AKS deployment workflow where Azure Pipelines builds the Flask container image, provisions infrastructure, and deploys the application with readiness/liveness probes and resource requests and limits.

| What to review | Where to start |
| --- | --- |
| How the AKS cluster is configured | [Terraform cluster definition](https://github.com/minalan79/Kronos/blob/main/terraform/azure/cluster.tf) |
| How the build, infrastructure, and deployment stages fit together | [Azure Pipelines workflow](https://github.com/minalan79/Kronos/blob/main/azure-pipelines.yml) |
| How Kubernetes checks app health and manages resource allocation | [Deployment manifest](https://github.com/minalan79/Kronos/blob/main/k8s/deployment.yaml) |

### [Kubernetes Config Validator](https://github.com/minalan79/k8s-config-validator) · Catching manifest errors before deployment

A Go CLI that validates Kubernetes manifests against version-specific schemas before deployment, catching misconfigurations early and enforcing platform guardrails. It accepts files, directories, and stdin, and returns a nonzero exit code on validation failures so it can run as a CI check.

Start with the [usage examples and sample output](https://github.com/minalan79/k8s-config-validator#usage), then inspect the [invalid manifest fixture](https://github.com/minalan79/k8s-config-validator/blob/master/example-manifests/test-invalid.yml) to see an input the validator is designed to catch.

## Experience & focus

- **Associate SME – DevOps, Microland Limited (July 2025–present)** — multi-account AWS provisioning (Terraform, CloudFormation), CI/CD pipelines (Jenkins, GitHub Actions, Azure DevOps), AWS EKS/ECS with NGINX Ingress, Grafana/CloudWatch observability, Lambda inventory automation, blue-green OS upgrades, AWS CodeCommit workflows, and hybrid Azure File Sync with Key Vault.
- **Senior Administrator – DevOps, Microland Limited (June 2022–June 2025)** — Ansible/CodeDeploy configuration management, on-call SRE operations, PKI/SSL lifecycle management, Oracle/RDS/MySQL/DynamoDB provisioning, CIS-hardened Packer golden AMIs, PoLP security hardening, Qualys/Trivy/SSM patching, and on-premises-to-AWS migrations.
- **Certifications** — AWS Certified Solutions Architect – Associate (SAA-C03), Microsoft Certified: Azure Fundamentals (AZ-900), JavaScript Algorithms and Data Structures (freeCodeCamp).

[Portfolio](https://minalan79.github.io/Personal-Portfolio/) · [GitHub](https://github.com/minalan79) · [LinkedIn](https://www.linkedin.com/in/minalan-a-s/)
