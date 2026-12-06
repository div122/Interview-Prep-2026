```
AWS services, Terraform, EKS, security scanning tools, and scenario-based questions:

Part 1: AWS Landing Zone – Core expertise
1. How do you build an AWS Landing Zone?
Interview answer:
I build an AWS Landing Zone using AWS Control Tower or a custom Landing Zone architecture based on AWS Organizations.
My approach is to establish a secure, scalable, multi-account AWS environment with centralized governance, networking, logging, identity management, and security.
Implementation steps:
1. Set up AWS Organizations
•	Create a management account.
•	Organize accounts using Organizational Units (OUs).
•	Separate Production, Non-Production, Security, Infrastructure, and Sandbox accounts.
2. Configure AWS Control Tower
•	Establish Landing Zone.
•	Enable preventive and detective guardrails.
•	Configure account provisioning through Account Factory.
3. Identity and Access Management
•	Integrate IAM Identity Center with corporate identity.
•	Implement role-based access control.
•	Enforce MFA and least-privilege permissions.
4. Networking
•	Create centralized networking using a Network account.
•	Configure VPCs, private and public subnets.
•	Implement Transit Gateway for VPC connectivity.
•	Configure centralized egress and inspection where required.
5. Centralized Logging
•	Configure CloudTrail organization trails.
•	Enable AWS Config.
•	Store logs in a centralized S3 logging account.
•	Enable encryption using KMS.
6. Security
•	Enable Security Hub.
•	Enable GuardDuty.
•	Enable Amazon Inspector.
•	Configure AWS Config rules.
•	Apply Service Control Policies (SCPs).
7. Infrastructure Automation
•	Use Terraform or CloudFormation to provision infrastructure.
•	Maintain reusable modules.
•	Implement CI/CD for infrastructure deployments.
8. Monitoring and Governance
•	Configure CloudWatch alarms.
•	Implement cost allocation tags.
•	Enable AWS Budgets and Cost Explorer.
Architecture you should remember:
aws.amazon.com
2. Why is an AWS Landing Zone needed?
Interview answer:
An AWS Landing Zone provides a standardized, secure, and scalable foundation for deploying workloads across multiple AWS accounts.
The main reasons are:
•	Security: Centralized security controls and policies.
•	Isolation: Separate production and development workloads.
•	Governance: Enforce organizational policies through SCPs.
•	Compliance: Centralized audit logging and compliance monitoring.
•	Networking: Standardized connectivity between accounts.
•	Cost Management: Track spending independently by account.
•	Scalability: Provision new AWS accounts consistently.
•	Operational Efficiency: Automate infrastructure provisioning.
For example, if an organization has 50 AWS accounts, we can centrally manage security policies, logging, identity, and network connectivity instead of configuring each account manually.
3. What is the difference between AWS Control Tower and AWS Organizations?
AWS Organizations	AWS Control Tower
Manages multiple AWS accounts	Establishes a governed multi-account environment
Provides Organizational Units	Provides Landing Zone
Supports SCPs	Provides guardrails
Account management	Account Factory
Centralized billing	Governance and compliance
Remember: AWS Organizations is the foundation, while Control Tower provides automated governance on top of it.
4. What are SCPs and how do you use them?
SCP stands for Service Control Policy.
SCPs define the maximum permissions available to IAM users and roles within member accounts.
Examples:
•	Prevent disabling CloudTrail.
•	Restrict deployment to approved AWS regions.
•	Prevent deletion of centralized logging buckets.
•	Restrict public access to sensitive resources.
Important: SCPs do not grant permissions. They define permission boundaries at the organization level.
Part 2: CI/CD Pipeline and DevSecOps
5. How do you maintain CI/CD pipelines for all environments?
Interview answer:
I maintain a standardized CI/CD pipeline with separate stages for development, testing, staging, and production.
I use tools such as Jenkins, GitHub Actions, GitLab CI, Terraform, Docker, Kubernetes, and AWS services.
My pipeline architecture:
Developer commits code
GitHub / GitLab / Bitbucket
Source Code Analysis
SonarQube · SAST · Secret Scanning
Build and Test
Maven · Unit Tests · Dependency Scanning
Container Build and Scan
Docker · Trivy · ECR
Infrastructure Validation
Terraform · Checkov · tfsec · TFLint
Deploy to Dev → QA → UAT → Production
EKS · Helm · ArgoCD / Jenkins
Post-deployment Monitoring
CloudWatch · Prometheus · Grafana
How I manage multiple environments:
•	Maintain separate AWS accounts for production and non-production.
•	Use reusable Terraform modules.
•	Maintain environment-specific Terraform variable files.
•	Use separate state files and remote state storage.
•	Use S3 backend with DynamoDB locking where supported by the Terraform version and backend configuration.
•	Use IAM roles and OIDC federation instead of static AWS credentials.
•	Implement manual approval before production deployment.
•	Maintain rollback strategies.
For production, I use controlled releases, approval gates, monitoring, and rollback mechanisms.
6. How do you implement security in an AWS CI/CD pipeline?
Interview answer:
I follow a shift-left security approach, integrating security scanning at every stage of the CI/CD pipeline.
Pipeline stage	Security implementation	Tools
Source code	SAST	SonarQube, Checkmarx
Source code	Secret scanning	Gitleaks
Dependencies	SCA	Snyk, OWASP Dependency-Check
Terraform	IaC scanning	Checkov, tfsec
Docker	Image scanning	Trivy
AWS deployment	IAM least privilege	IAM, OIDC
EKS	Kubernetes security	Kubesec, Trivy
Runtime	Threat detection	GuardDuty, Security Hub
Additional security controls:
•	Use encrypted secrets in AWS Secrets Manager.
•	Avoid hardcoded credentials.
•	Enable artifact signing and image provenance verification.
•	Enforce security gates for critical vulnerabilities.
•	Use private ECR repositories.
•	Restrict production deployment permissions.
•	Maintain audit logs using CloudTrail.
Important interview point: Security should be integrated before deployment, not just after an application reaches production.
7. How do you apply security patches?
Interview answer:
I follow a structured patch management process.
1.	Identify vulnerabilities using Amazon Inspector and vulnerability scanning tools.
2.	Prioritize patches based on severity, exploitability, and business impact.
3.	Create a patching schedule based on criticality.
4.	Test patches in development and staging.
5.	Use AWS Systems Manager Patch Manager to automate patching.
6.	Take snapshots or backups before patching critical systems.
7.	Apply patches during approved maintenance windows.
8.	Validate application health after patching.
9.	Monitor compliance through Systems Manager and Security Hub.
For EKS, I also manage:
•	Worker node AMI updates.
•	Kubernetes version upgrades.
•	Container base image updates.
•	Dependency updates.
•	Vulnerability scanning before deployment.
For critical actively exploited vulnerabilities, I follow the emergency change process rather than waiting for the normal patching window.
8. How do you perform cloud migrations?
Interview answer:
I follow a structured migration approach using the AWS 7 Rs migration strategy.
Strategy	Meaning
Rehost	Lift and shift
Replatform	Minor optimization
Refactor	Redesign application architecture
Repurchase	Move to SaaS
Relocate	Move infrastructure with minimal changes
Retain	Keep workloads as they are
Retire	Decommission unused applications
My migration process:
1.	Assess existing infrastructure and application dependencies.
2.	Identify servers, databases, storage, and network requirements.
3.	Perform migration planning and workload classification.
4.	Build target AWS Landing Zone.
5.	Design VPC, subnets, security groups, IAM, and connectivity.
6.	Migrate workloads using AWS Application Migration Service.
7.	Migrate databases using AWS Database Migration Service.
8.	Validate application functionality and data integrity.
9.	Perform performance and security testing.
10.	Execute cutover with rollback planning.
11.	Monitor application performance after migration.
I also define RPO and RTO requirements before migration.
Part 3: AWS Security Scenario-Based Questions
9. Your AWS EC2 instance is compromised. What is your immediate response?
Security incident scenario
Interview answer:
If an EC2 instance is compromised, my first priority is containment, followed by investigation, eradication, and recovery.
I follow the incident response process.
Step 1: Identify and contain
•	Confirm the alert using GuardDuty, Security Hub, or CloudWatch.
•	Identify the affected EC2 instance.
•	Isolate the instance from the network using a dedicated quarantine security group.
•	Preserve access to forensic evidence through approved incident response procedures.
•	Avoid immediately terminating the instance.
Step 2: Investigation
•	Review CloudTrail logs to identify suspicious API activity.
•	Review VPC Flow Logs for unusual network traffic.
•	Check system logs and application logs.
•	Identify potentially compromised IAM roles and credentials.
Step 3: Eradication
•	Revoke compromised credentials and rotate secrets.
•	Remove unauthorized access.
•	Identify the root cause.
•	Rebuild the instance using a trusted, patched AMI rather than trusting the compromised system.
Step 4: Recovery
•	Deploy the replacement instance.
•	Validate security configurations.
•	Restore application functionality.
•	Monitor using GuardDuty, Security Hub, and CloudWatch.
Step 5: Prevention
•	Implement least-privilege IAM.
•	Enable Systems Manager patch management.
•	Improve security monitoring.
•	Update incident response procedures.
Important: Never simply terminate a compromised instance before preserving evidence when an investigation is required.
10. AWS Security Hub reports a Critical vulnerability in an EC2 instance. What should you do?
Interview answer:
First, I investigate the finding and validate its severity and business impact.
My approach:
1.	Open the finding in AWS Security Hub.
2.	Identify the affected EC2 instance and vulnerability.
3.	Check Amazon Inspector findings for CVE details.
4.	Determine whether the vulnerability is exploitable and whether the instance is internet-facing.
5.	Prioritize remediation based on severity, exposure, and exploitability.
6.	Apply the required OS or package security patches through Systems Manager Patch Manager.
7.	Reboot if required.
8.	Validate the application.
9.	Run another vulnerability assessment.
10.	Confirm that Security Hub reflects the remediation.
If immediate patching is not possible, I apply compensating controls such as restricting network access and isolating the affected workload where appropriate.
11. How do you prevent developers from deploying an S3 bucket without encryption using Terraform?
Interview answer:
I use a combination of preventive controls and policy-as-code scanning.
My preferred approach is:
•	Create reusable Terraform modules that enforce encryption by default.
•	Use Checkov or tfsec to scan Terraform code.
•	Configure CI/CD security gates to reject non-compliant code.
•	Use AWS Organizations SCPs or AWS Config controls where appropriate.
•	Enable S3 Block Public Access.
Example Terraform configuration:
hcl
resource "aws_s3_bucket" "secure_bucket" {
  bucket = "company-secure-data"
}

resource "aws_s3_bucket_server_side_encryption_configuration" "encryption" {
  bucket = aws_s3_bucket.secure_bucket.id

  rule {
    apply_server_side_encryption_by_default {
      sse_algorithm = "aws:kms"
      kms_master_key_id = aws_kms_key.s3_key.arn
    }

    bucket_key_enabled = true
  }
}
How the pipeline works:
Developer commits Terraform code → Checkov scans it → security policy validates encryption → pipeline blocks deployment if encryption is missing.
For additional protection, I enforce organization-level controls and AWS Config compliance checks.
12. Which AWS service detects configuration changes and assesses resource compliance?
Answer: AWS Config
AWS Config continuously records supported resource configuration changes and evaluates resources against compliance rules.
Examples:
•	Detect S3 buckets without encryption.
•	Detect publicly accessible security groups.
•	Identify non-compliant resources.
•	Track configuration history.
•	Trigger remediation through Systems Manager Automation.
13. What is the purpose of an AWS VPC Endpoint?
A VPC Endpoint allows resources inside a VPC to privately access supported AWS services without requiring traffic to traverse the public internet.
There are two main types:
•	Gateway Endpoint: Used for Amazon S3 and DynamoDB.
•	Interface Endpoint: Uses AWS PrivateLink and elastic network interfaces to connect to supported services such as Secrets Manager, CloudWatch, and Systems Manager.
Example:
If an EC2 instance in a private subnet needs to access S3, I can configure an S3 Gateway Endpoint.
This allows private communication without requiring a NAT Gateway for that S3 traffic.
14. Which tool can scan Terraform code for security misconfigurations?
Common tools include:
Tool	Purpose
Checkov	Infrastructure-as-Code security scanning
tfsec	Terraform security scanning
Terrascan	IaC policy and security scanning
TFLint	Terraform linting and validation
KICS	Infrastructure-as-Code security scanning
Interview answer: I commonly use Checkov or Trivy for Terraform security scanning in CI/CD pipelines.
Example:
bash
checkov -d .
Or:
bash
trivy config .
These tools help identify issues such as:
•	Publicly exposed resources.
•	Unencrypted storage.
•	Overly permissive security groups.
•	Missing logging.
•	Weak IAM configurations.
15. Which AWS service records API calls made in your AWS account?
Answer: AWS CloudTrail
CloudTrail records AWS API activity, including actions performed by users, roles, and AWS services.
For example:
•	Who created an EC2 instance?
•	Who modified an IAM policy?
•	Who deleted an S3 bucket?
•	Who changed a security group?
I enable organization-wide CloudTrail and centralize logs in a dedicated logging account.
16. Which AWS service provides managed protection against DDoS attacks?
Answer: AWS Shield
AWS Shield provides protection against Distributed Denial of Service attacks.
Two levels:
•	AWS Shield Standard: Automatically provides basic DDoS protection.
•	AWS Shield Advanced: Provides enhanced protection, detection, response support, and additional capabilities.
It integrates with services such as:
•	Amazon CloudFront
•	Route 53
•	Elastic Load Balancing
•	AWS Global Accelerator
17. What is the purpose of an SBOM in DevSecOps?
SBOM stands for Software Bill of Materials.
It is an inventory of the components, libraries, dependencies, and packages used in an application.
Why do we need it?
•	Identify vulnerable dependencies.
•	Track third-party components.
•	Improve software supply-chain security.
•	Support compliance and auditing.
•	Identify whether applications are affected by newly discovered CVEs.
Common SBOM formats:
•	SPDX
•	CycloneDX
Tools:
•	Syft
•	Trivy
•	CycloneDX tools
Example:
During a CI/CD build, I generate an SBOM for the container image and scan its dependencies for known vulnerabilities before publishing it to ECR.
18. Which AWS service scans container images stored in Amazon ECR for vulnerabilities?
Answer: Amazon Inspector
Amazon Inspector integrates with Amazon ECR to scan container images for software vulnerabilities.
It identifies:
•	Operating system package vulnerabilities.
•	Application dependency vulnerabilities.
•	Known CVEs.
I integrate image scanning into CI/CD and use Inspector findings to prioritize remediation.
19. What does mTLS provide?
mTLS stands for Mutual Transport Layer Security.
Normal TLS authenticates the server to the client.
mTLS provides mutual authentication, meaning:
•	The client verifies the server certificate.
•	The server verifies the client certificate.
Benefits:
•	Strong authentication.
•	Secure service-to-service communication.
•	Protection against unauthorized clients.
•	Encrypted communication.
Example: In a microservices architecture running on EKS, mTLS can be used to authenticate communication between services.
20. What is the purpose of Terraform state locking?
Terraform state locking prevents multiple users or CI/CD pipelines from modifying the same Terraform state simultaneously.
Why is it needed?
Without locking, two engineers could run Terraform apply at the same time, potentially causing conflicting state updates and infrastructure inconsistencies.
Example:
Engineer A runs Terraform Apply.
Engineer B also tries Terraform Apply.
Terraform locking prevents Engineer B from modifying the same state until Engineer A completes.
For an S3 Terraform backend, use the supported locking mechanism. Recent Terraform versions support S3 native lockfiles with use_lockfile = true; DynamoDB-based locking is also used in existing configurations.
Part 4: EKS, Terraform and Platform Engineering
21. How do you deploy an application on AWS EKS using Terraform?
Interview answer:
I use Terraform to provision the EKS infrastructure and Helm or Kubernetes manifests to deploy applications.
My implementation has these stages:
1.	Create VPC and subnets.
2.	Configure IAM roles and policies.
3.	Create the EKS cluster.
4.	Configure managed node groups.
5.	Configure EKS access and authentication.
6.	Install required add-ons.
7.	Configure AWS Load Balancer Controller.
8.	Configure ECR integration.
9.	Deploy the application using Helm.
10.	Configure monitoring and logging.
 
docs.aws.amazon.com
Typical Terraform resources:
hcl
resource "aws_eks_cluster" "main" {
  name     = "production-eks"
  role_arn = aws_iam_role.eks_cluster.arn

  vpc_config {
    subnet_ids = aws_subnet.private[*].id
  }
}

resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "production-workers"
  node_role_arn   = aws_iam_role.eks_nodes.arn

  subnet_ids = aws_subnet.private[*].id

  scaling_config {
    desired_size = 2
    max_size     = 4
    min_size     = 2
  }

  instance_types = ["m6i.large"]
}
This is an illustrative core configuration; production deployments also need appropriate IAM policies, networking, encryption, access configuration, and security controls.
How do you deploy the application?
bash
aws eks update-kubeconfig \
  --region ap-south-1 \
  --name production-eks

helm upgrade --install myapp ./helm-chart \
  --namespace production \
  --create-namespace
22. How do you secure an EKS cluster?
I follow a layered security approach.
•	Use private worker nodes where practical.
•	Restrict Kubernetes API access.
•	Implement Kubernetes RBAC.
•	Use IAM Roles for Service Accounts (IRSA) or EKS Pod Identity.
•	Store secrets securely.
•	Scan container images using Trivy.
•	Use admission policies to enforce security requirements.
•	Run containers as non-root.
•	Apply Kubernetes Network Policies.
•	Enable audit logging.
•	Monitor workloads using GuardDuty EKS Protection and CloudWatch.
I also enforce resource requests and limits and regularly upgrade Kubernetes versions and worker node AMIs.
23. How do you manage Terraform across multiple AWS accounts?
Interview answer:
I create reusable Terraform modules and maintain separate environment configurations.
For example:
text
terraform/
│
├── modules/
│   ├── vpc/
│   ├── eks/
│   ├── iam/
│   └── s3/
│
├── environments/
│   ├── dev/
│   ├── qa/
│   ├── uat/
│   └── prod/
│
└── backend/
My approach:
•	Use separate AWS accounts for isolation.
•	Use remote state in encrypted S3.
•	Enable state locking.
•	Use separate state files per environment.
•	Assume environment-specific IAM roles.
•	Use Terraform workspaces only where appropriate.
•	Run Terraform plan and approval before apply.
•	Prevent direct production changes outside controlled pipelines.
Part 5: Security Scanning Tools – Very Important
The interviewer specifically mentioned scanning tools. Prepare these tools and understand exactly where each one fits in the pipeline.
24. What security scanning tools have you used in DevSecOps?
Security area	Tools	What they scan
SAST	SonarQube, Checkmarx, Fortify	Source code
SCA	Snyk, OWASP Dependency-Check	Third-party libraries
Secret scanning	Gitleaks, GitLeaks, GitHub Secret Scanning	Hardcoded credentials
IaC scanning	Checkov, tfsec, Terrascan	Terraform, CloudFormation
Container scanning	Trivy, Snyk	Docker images
Kubernetes scanning	Kubesec, Trivy	Kubernetes manifests
DAST	OWASP ZAP, Burp Suite	Running applications
SBOM	Syft, CycloneDX	Software components
Cloud security	Security Hub, GuardDuty	AWS security posture and threats
Vulnerability management	Amazon Inspector	EC2, ECR and supported workloads
Compliance	AWS Config, Prowler	AWS configuration and compliance
25. Explain the complete security scanning process in CI/CD.
This is one of the most important interview questions.
I implement security scanning at different stages of the software development lifecycle.
DevSecOps security pipeline
1.	Source code scanning
SAST
Tools: SonarQube, Checkmarx
Detect insecure coding practices and vulnerabilities.
2.	Secret scanning
Secrets
Tools: Gitleaks
Detect hardcoded passwords, API keys and tokens.
3.	Dependency scanning
SCA
Tools: Snyk, OWASP Dependency-Check
Identify vulnerable third-party libraries.
4.	Terraform scanning
IaC
Tools: Checkov, Trivy
Detect insecure infrastructure configurations.
5.	Container scanning
Image security
Tools: Trivy, Amazon Inspector
Detect vulnerabilities in Docker images.
6.	Dynamic application scanning
DAST
Tools: OWASP ZAP
Test the running application for security weaknesses.
7.	Deployment security
Tools: IAM, OIDC, Kubernetes RBAC
Ensure only authorized deployments are allowed.
8.	Runtime monitoring
Tools: GuardDuty, Security Hub, CloudWatch
Monitor threats and security findings.
What happens if a critical vulnerability is found?
My pipeline is configured with quality gates. If a critical vulnerability violates the defined security policy, the pipeline fails and deployment is blocked until remediation or an approved exception.
Part 6: Additional Scenario-Based Interview Questions
These questions are particularly relevant to the senior-level JD.
26. A developer accidentally exposes an S3 bucket publicly. What will you do?
Answer:
1.	Identify the affected bucket through Security Hub or AWS Config.
2.	Immediately restrict public access.
3.	Enable S3 Block Public Access.
4.	Review bucket policies and ACLs.
5.	Check CloudTrail and S3 access logs for suspicious access.
6.	Identify whether sensitive data was exposed.
7.	Notify the security and compliance teams.
8.	Implement preventive policies to avoid recurrence.
27. Your Terraform pipeline is trying to delete a production VPC. What will you do?
Answer:
I will stop the deployment and investigate before applying any changes.
•	Review the Terraform plan.
•	Check the resource changes and dependencies.
•	Verify the state file.
•	Check whether any configuration or module changes caused the deletion.
•	Confirm the intended changes with the infrastructure owner.
•	Use Terraform lifecycle protection for critical resources.
Example:
hcl
lifecycle {
  prevent_destroy = true
}
I never blindly approve a destructive Terraform plan in production.
28. Your EKS application is not accessible after deployment. How do you troubleshoot?
Answer:
I troubleshoot layer by layer.
1. Check pod status.
bash
kubectl get pods -n production
2. Check application logs.
bash
kubectl logs <pod-name> -n production
3. Check deployment and events.
bash
kubectl describe deployment <deployment-name> \
  -n production
4. Check service configuration.
bash
kubectl get svc -n production
5. Check ingress or load balancer.
bash
kubectl get ingress -n production
6.	Verify security groups, subnet routing, target group health checks and DNS.
7.	Check application health endpoints and resource utilization.
Finally, fix the issue and validate application accessibility.
29. How do you reduce AWS infrastructure costs?
Answer:
I use AWS Cost Explorer, AWS Compute Optimizer and Trusted Advisor.
My approach includes:
•	Rightsizing EC2 instances.
•	Using Auto Scaling.
•	Identifying idle resources.
•	Using Savings Plans or Reserved Instances where appropriate.
•	Configuring S3 lifecycle policies.
•	Optimizing EKS node utilization.
•	Using Spot Instances for suitable workloads.
•	Monitoring NAT Gateway and data transfer costs.
•	Implementing cost allocation tags and budgets.
30. How do you ensure high availability and disaster recovery?
Answer:
I design infrastructure across multiple Availability Zones.
•	Deploy EC2 and EKS workloads across multiple AZs.
•	Use Application Load Balancers.
•	Configure Auto Scaling.
•	Use Multi-AZ RDS.
•	Enable automated backups.
•	Implement cross-region backup or replication where required.
•	Regularly test disaster recovery procedures.
•	Define and validate RPO and RTO.
RPO defines the maximum acceptable data loss, while RTO defines the maximum acceptable recovery time.
Part 7: Quick-fire Questions – Memorize These
These are common one-line technical questions.
Interview question	Correct answer
AWS audit logging service?	CloudTrail
AWS configuration compliance service?	AWS Config
AWS threat detection service?	GuardDuty
AWS security posture service?	Security Hub
AWS vulnerability scanning?	Amazon Inspector
AWS DDoS protection?	AWS Shield
AWS web application firewall?	AWS WAF
AWS secret management?	Secrets Manager
AWS encryption key management?	AWS KMS
AWS private connectivity to services?	VPC Endpoint
AWS container registry?	ECR
AWS Kubernetes service?	EKS
AWS patch management?	Systems Manager Patch Manager
Terraform IaC scanning?	Checkov / Trivy
Docker image scanning?	Trivy
Source code scanning?	SonarQube
Dependency scanning?	Snyk
Dynamic application scanning?	OWASP ZAP
Secret scanning?	Gitleaks
SBOM generation?	Syft
Terraform state locking?	Prevents concurrent state modifications
Mutual authentication?	mTLS
Infrastructure provisioning?	Terraform
GitOps deployment?	ArgoCD
Kubernetes package management?	Helm
Part 8: What you should prioritize for this interview
Based on the JD, I would prioritize the following topics:

Interview preparation priority
AWS Landing Zone and Organizations
Very high
Terraform and IaC security
Very high
AWS security services and incident response
Very high
EKS architecture and deployment
Very high
CI/CD and DevSecOps scanning
Very high
VPC and AWS networking
High
Migration, DR and HA
High
FinOps and cost optimization
Medium
My recommendation: Prepare these 5 architecture scenarios
1.	Design an AWS Landing Zone from scratch for an enterprise with multiple AWS accounts.
2.	Build a complete DevSecOps pipeline using Jenkins, Terraform, SonarQube, Checkov, Trivy, ECR and EKS.
3.	Deploy a highly available application on EKS using Terraform and Helm.
4.	Handle a production security incident involving a compromised EC2 instance or leaked AWS credentials.
5.	Implement security governance using AWS Organizations, SCPs, Security Hub, GuardDuty and AWS Config.
One important interview tip: For a senior engineer position, don't just explain what a tool does. Explain where you integrate it, why you use it, what happens when it detects an issue, and how you remediate it.
That demonstrates actual implementation knowledge rather than just theoretical knowledge.

```
