# Oluwaseyi Michael Falode · Cybersecurity & Cloud Security Engineer

> SOC Investigation · Incident Response · Detection Engineering · Cloud Security on AWS & Azure

📍 Toronto, ON, Canada · [LinkedIn](https://www.linkedin.com/in/oluwaseyi-falode-bb3b1651) · **[View Full Project Portfolio →](https://github.com/seyifalode-cmd/portfolio)**

I investigate threats, respond to incidents and build detections across AWS and Azure. My work covers SOC alert triage and investigation, the full incident response lifecycle (detection, containment, eradication, recovery and lessons learned), detection engineering mapped to MITRE ATT&CK, and securing cloud identity and infrastructure. Every project is hands-on and evidence-based: built from scratch, validated with measurable results, and honest about what was and wasn't demonstrated.

---

## What I Work With

**SOC Investigation & Threat Hunting**
Alert-to-Incident Triage · Log Analysis · Timeline Reconstruction · Threat Hunting · KQL · SPL · XQL · jq · Sysmon · Windows Event Logs · PowerShell (Get-WinEvent) · Sysinternals · Jira Case Management

**Incident Response**
NIST SP 800-61 IR Lifecycle · Cloud Incident Response (AWS & Azure) · Compromised Credential Response · Containment, Eradication & Recovery Verification · Evidence Preservation · Root Cause Analysis · IR Playbooks · SOAR Automation · Automated EC2 Isolation

**Detection Engineering**
MITRE ATT&CK · Sigma Rules · Detection-as-Code · Behavioural Detections · Microsoft Sentinel · Splunk · Elastic SIEM · Palo Alto Cortex XSIAM / XDR · CrowdStrike Falcon · EDR · Python

**Cloud Security (AWS & Azure)**
AWS CloudTrail · GuardDuty · IAM · EventBridge · Microsoft Entra ID · Conditional Access · Zero Trust · Defender for Cloud · Azure Activity Logs · Key Vault · Wiz CNAPP · Container Security (Trivy · OPA Gatekeeper · Falco)

**Cloud Infrastructure**
AWS (EC2 · S3 · Lambda · VPC · ALB · Auto Scaling · RDS · Route 53) · Azure · Terraform · Ansible · Docker · Kubernetes · Jenkins CI/CD · Bash

---

## Featured Projects

| Project | What It Is |
|---------|-----------|
| [**AWS CloudTrail Breach Investigation**](https://github.com/seyifalode-cmd/aws-cloudtrail-breach-investigation) | Real AWS breach investigated for $0 with the AWS CLI and jq: timeline from raw CloudTrail JSON, IP-to-identity pivot, proof that a Lambda role's temporary key was stolen and reused from an external Mac 102 seconds later, response playbook, and an XQL detection |
| [**WAF & Web Attack Detection Lab**](https://github.com/seyifalode-cmd/waf-web-attack-detection-lab) | One target behind two doors (unguarded vs a ModSecurity WAF): the WAF blocks SQL injection but misses a 50-password brute force, which is then caught from the logs (MITRE T1110) and stopped with an nginx rate limit — three layers, three jobs |
| [**SIEM Detection Noise Ranker**](https://github.com/seyifalode-cmd/siem-detection-noise-ranker) | A detection review meeting in a Python script: ranks noisy SIEM rules by false-positive rate from a CSV of past alerts, names safe tuning candidates (exclude the verified source, or raise the threshold, with a review date), and guards against a tiny rule topping the list — reproducible synthetic data, 14 offline checks |
| [**SOC Identity Investigation Lab**](https://github.com/seyifalode-cmd/soc-identity-investigation-lab) | Suspicious login to verified recovery: KQL timeline reconstruction, Jira case ownership, a sequence-based Python detector (10/10 scenarios passed), duplicate-safe alert replay, and verified containment (401/403) and recovery |
| [**SOC Endpoint Investigation Lab**](https://github.com/seyifalode-cmd/soc-endpoint-investigation-lab) | Windows 11 endpoint instrumented with Sysmon: process lineage, file/network/DNS telemetry, a found-and-fixed collection gap, scoped timelines, and 3 ATT&CK-mapped Sigma rules checked against 24 synthetic test cases |
| [**Azure Activity Sentinel Detection Lab**](https://github.com/seyifalode-cmd/azure-activity-sentinel-detection-lab) | Microsoft Sentinel scheduled analytics rule on Azure Activity Logs: KQL hunting, event timeline reconstruction, two alert-to-incident investigations closed with documented benign-positive rationale, cost-guarded lab |
| [**Operation FORAGER — Detection Engineering Lab**](https://github.com/seyifalode-cmd/operation-forager-detection-lab) | End-to-end detection lab around a malware-free intrusion: 51,225 labelled synthetic log events, 4 behavioural detections in 3 structural shapes, scored 4/4 with zero false positives — plus a human-in-the-loop AI triage validation exercise |
| [**AWS GuardDuty Automated Threat Detection Pipeline**](https://github.com/seyifalode-cmd/aws-guardduty-threat-detection-pipeline) | 8-service AWS-native pipeline built from scratch: GuardDuty → EventBridge → SNS + Lambda → CloudTrail + S3 → CloudWatch. Automated EC2 isolation on HIGH severity findings. 391 sample findings processed, 8 alert emails delivered in seconds |
| [**Entra ID Conditional Access Lab**](https://github.com/seyifalode-cmd/entra-conditional-access-lab) | Enterprise identity security framework on Microsoft Entra ID Premium P2: 5 Conditional Access policies (MFA, geo-blocking, compliant device, privileged access, vendor restriction) with Graph API JSON, PowerShell deployment scripts, and What If validation |
| [**Sigma Detection Rules — 15-Rule ATT&CK Library**](https://github.com/seyifalode-cmd/sigma-detection-rules) | Production-grade detection-as-code library: 15 MITRE ATT&CK-mapped Sigma rules spanning credential access, lateral movement, exfiltration, persistence, defense evasion, and impact — each with Splunk SPL, Sentinel KQL, and Elastic translations |
| [**SOAR Playbooks — SOC Automation Library**](https://github.com/seyifalode-cmd/soar-playbooks) | 4 vendor-neutral SOAR playbooks (phishing response, suspicious login, malware/endpoint isolation, cloud misconfiguration) with Python enrichment scripts, VirusTotal/MISP/IP geo integration, and mandatory human-in-the-loop approval gates |
| [Kubernetes Container Security Pipeline](https://github.com/seyifalode-cmd/k8s-container-security-pipeline) | Three-layer DevSecOps pipeline: Trivy image scanning + OPA Gatekeeper admission control + Falco runtime threat detection on a live Minikube cluster |
| [CrowdStrike Threat Hunt — SCATTERED SPIDER](https://github.com/seyifalode-cmd/crowdstrike-threat-hunt-portfolio) | Hypothesis-driven threat hunt against a real-world eCrime group using CrowdStrike Falcon CQL, mapped to MITRE ATT&CK v14 |
| [Wiz + Palo Alto Cloud IR Playbook](https://github.com/seyifalode-cmd/wiz-paloalto-cloud-ir-playbook) | End-to-end cloud incident response — Wiz Toxic Combination detection (Log4Shell + public S3 + IAM escalation) with Palo Alto Cortex XDR automated containment |
| [Splunk SOC Monitoring Lab](https://github.com/seyifalode-cmd/splunk-soc-monitoring-lab) | End-to-end SOC monitoring environment built in Splunk with SPL queries, detection rules, scheduled alerts, and dashboards |

---

## Project Categories

### SOC Investigation & Incident Triage
- [aws-cloudtrail-breach-investigation](https://github.com/seyifalode-cmd/aws-cloudtrail-breach-investigation) — AWS CloudTrail · AWS CLI · jq · IP-to-identity pivot · stolen STS key proof · XQL detection · response playbook
- [soc-identity-investigation-lab](https://github.com/seyifalode-cmd/soc-identity-investigation-lab) — Suspicious login investigation · KQL · Jira case management · Python detector · alert replay · containment & recovery verified
- [soc-endpoint-investigation-lab](https://github.com/seyifalode-cmd/soc-endpoint-investigation-lab) — Windows 11 · Sysmon Event IDs 1/3/11/22 · PowerShell timelines · 3 Sigma rules · T1033 · T1016 · T1059.001
- [azure-activity-sentinel-detection-lab](https://github.com/seyifalode-cmd/azure-activity-sentinel-detection-lab) — Microsoft Sentinel · Azure Activity Logs · KQL query library · scheduled analytics rule · incident triage

### Incident Response
- [aws-cloudtrail-breach-investigation](https://github.com/seyifalode-cmd/aws-cloudtrail-breach-investigation) — Stolen AWS credential investigation · containment, eradication and recovery playbook
- [wiz-paloalto-cloud-ir-playbook](https://github.com/seyifalode-cmd/wiz-paloalto-cloud-ir-playbook) — 5-phase cloud IR: detection → containment (T+9 min) → investigation → eradication → recovery
- [soc-identity-investigation-lab](https://github.com/seyifalode-cmd/soc-identity-investigation-lab) — Suspicious login response · session revocation · verified containment (401/403) and recovery
- [aws-guardduty-threat-detection-pipeline](https://github.com/seyifalode-cmd/aws-guardduty-threat-detection-pipeline) — Automated EC2 isolation on HIGH-severity GuardDuty findings
- [soar-playbooks](https://github.com/seyifalode-cmd/soar-playbooks) — Phishing, suspicious login, malware isolation and cloud misconfiguration response playbooks

### Detection Engineering & Threat Detection
- [siem-detection-noise-ranker](https://github.com/seyifalode-cmd/siem-detection-noise-ranker) — SIEM rule noise ranking · false-positive-rate triage · tuning candidates with review dates · low-volume guard · MITRE ATT&CK · Python standard library · 14 offline checks
- [waf-web-attack-detection-lab](https://github.com/seyifalode-cmd/waf-web-attack-detection-lab) — WAF (ModSecurity + OWASP CRS) · SQL injection · brute-force detection · nginx rate limiting · MITRE T1110
- [process-injection-detection-lab](https://github.com/seyifalode-cmd/process-injection-detection-lab) — Windows process injection (T1055) · Sysinternals · Sysmon Event IDs 8/10 · Splunk SPL and KQL detections
- [operation-forager-detection-lab](https://github.com/seyifalode-cmd/operation-forager-detection-lab) — Malware-free intrusion simulation · 51,225 synthetic log events · 4 behavioural detections · 3 structural shapes · 4/4 validated · zero false positives · Python standard library only
- [aws-guardduty-threat-detection-pipeline](https://github.com/seyifalode-cmd/aws-guardduty-threat-detection-pipeline) — GuardDuty · EventBridge · SNS · Lambda · CloudTrail · S3 · CloudWatch · automated EC2 isolation · severity triage · forensic audit chain
- [sigma-detection-rules](https://github.com/seyifalode-cmd/sigma-detection-rules) — 15 MITRE ATT&CK-mapped Sigma rules · Splunk SPL · Sentinel KQL · Elastic · detection-as-code
- [soar-playbooks](https://github.com/seyifalode-cmd/soar-playbooks) — 4 SOAR playbooks · phishing · suspicious login · malware · cloud misconfiguration · Python enrichment · MITRE ATT&CK · human-in-the-loop
- [crowdstrike-threat-hunt-portfolio](https://github.com/seyifalode-cmd/crowdstrike-threat-hunt-portfolio) — CrowdStrike Falcon threat hunt · SCATTERED SPIDER · MITRE ATT&CK
- [splunk-soc-monitoring-lab](https://github.com/seyifalode-cmd/splunk-soc-monitoring-lab) — Splunk SOC monitoring and detection

### Identity Security & Zero Trust
- [entra-conditional-access-lab](https://github.com/seyifalode-cmd/entra-conditional-access-lab) — Microsoft Entra ID Premium P2 · 5 Conditional Access policies · MFA · geo-blocking · Intune device compliance · vendor restriction · Graph API JSON · PowerShell deployment
- [azure-cloud-security-lab](https://github.com/seyifalode-cmd/azure-cloud-security-lab) — Entra ID · RBAC · Defender for Cloud · Microsoft Sentinel · KQL

### Cloud Security
- [wiz-paloalto-cloud-ir-playbook](https://github.com/seyifalode-cmd/wiz-paloalto-cloud-ir-playbook) — Wiz Toxic Combination detection · Palo Alto Cortex XDR · cloud incident response
- [k8s-container-security-pipeline](https://github.com/seyifalode-cmd/k8s-container-security-pipeline) — Trivy · OPA Gatekeeper · Falco · three-layer Kubernetes security pipeline
- [azure-key-vault-lab](https://github.com/seyifalode-cmd/azure-key-vault-lab) — Azure Key Vault access models · RBAC vs access policy · purge protection · secrets management

### Cloud Infrastructure (AWS & Azure)
- [aws-terraform-ec2-iac](https://github.com/seyifalode-cmd/aws-terraform-ec2-iac) — EC2 provisioning with Terraform IaC
- [aws-serverless-web-lambda](https://github.com/seyifalode-cmd/aws-serverless-web-lambda) — Serverless web application on AWS Lambda
- [disaster-recovery-strategy-aws](https://github.com/seyifalode-cmd/disaster-recovery-strategy-aws) — AWS multi-region DR strategy
- [load-balanced-autoscaling-webservers](https://github.com/seyifalode-cmd/load-balanced-autoscaling-webservers) — ALB + ASG with Terraform
- [terraform-remote-state-s3](https://github.com/seyifalode-cmd/terraform-remote-state-s3) — Remote Terraform state in S3
- [modular-webserver-infrastructure](https://github.com/seyifalode-cmd/modular-webserver-infrastructure) — Modular Terraform web infrastructure
- [python-appserver-provisioner](https://github.com/seyifalode-cmd/python-appserver-provisioner) — EC2 Python app server via Terraform + Ansible

### DevOps & Automation

<details>
<summary>Containers, Kubernetes, CI/CD and configuration management projects (click to expand)</summary>

#### Kubernetes & Containers
- [spring-boot-k8s-vulnerability-remediation](https://github.com/seyifalode-cmd/spring-boot-k8s-vulnerability-remediation) — Hardened Spring Boot container (non-root, JRE-only) on Kubernetes
- [kubernetes-rolling-deployment-demo](https://github.com/seyifalode-cmd/kubernetes-rolling-deployment-demo) — Zero-downtime K8s rolling deployments
- [kubernetes-core-namespaces-demo](https://github.com/seyifalode-cmd/kubernetes-core-namespaces-demo) — Kubernetes namespace architecture
- [kubernetes-mysql-persistent-volume-demo](https://github.com/seyifalode-cmd/kubernetes-mysql-persistent-volume-demo) — MySQL with persistent volumes on K8s
- [kubernetes-cluster-ec2-infrastructure](https://github.com/seyifalode-cmd/kubernetes-cluster-ec2-infrastructure) — K8s cluster on EC2 with Terraform
- [docker-swarm-ec2-provisioner](https://github.com/seyifalode-cmd/docker-swarm-ec2-provisioner) — Docker Swarm on EC2 with Terraform + Ansible
- [ghost-blog-docker-compose](https://github.com/seyifalode-cmd/ghost-blog-docker-compose) — Ghost + MySQL via Docker Compose
- [docker-springboot-container-build](https://github.com/seyifalode-cmd/docker-springboot-container-build) — Spring Boot Docker container build

#### CI/CD & Jenkins
- [jenkins-groovy-reporting-library](https://github.com/seyifalode-cmd/jenkins-groovy-reporting-library) — Jenkins Shared Library in Groovy for standardised build reports
- [jenkins-ci-cd-springboot-docker](https://github.com/seyifalode-cmd/jenkins-ci-cd-springboot-docker) — Jenkins pipeline for Spring Boot + Docker
- [jenkins-docker-springboot-ci](https://github.com/seyifalode-cmd/jenkins-docker-springboot-ci) — Jenkins + Docker + Maven CI for Spring Boot
- [jenkins-multi-node-infrastructure](https://github.com/seyifalode-cmd/jenkins-multi-node-infrastructure) — Multi-node Jenkins master setup on EC2
- [python-ci-cd-pipeline](https://github.com/seyifalode-cmd/python-ci-cd-pipeline) — Jenkins + Ansible CD pipeline for Python apps

#### Ansible & Configuration Management
- [ansible-control-node-provisioner](https://github.com/seyifalode-cmd/ansible-control-node-provisioner) — Provision Ansible control node on EC2
- [ansible-managed-nodes-provisioner](https://github.com/seyifalode-cmd/ansible-managed-nodes-provisioner) — Provision managed nodes for Ansible
- [ansible-control-node-setup](https://github.com/seyifalode-cmd/ansible-control-node-setup) — SSH key generation and control node config
- [ansible-sandbox-ec2](https://github.com/seyifalode-cmd/ansible-sandbox-ec2) — EC2 sandbox with Ansible pre-installed
- [mariadb-ansible-setup](https://github.com/seyifalode-cmd/mariadb-ansible-setup) — MariaDB install and config via Ansible
- [httpd-static-web-deployment](https://github.com/seyifalode-cmd/httpd-static-web-deployment) — Apache HTTP static site deployment via Ansible

#### Terraform & IaC Testing
- [terratest-infrastructure](https://github.com/seyifalode-cmd/terratest-infrastructure) — Infrastructure testing with Terratest

#### Lab Environment
- [ubuntu-24.04-on-apple-silicon-using-utm](https://github.com/seyifalode-cmd/ubuntu-24.04-on-apple-silicon-using-utm) — Ubuntu 24.04 VM on Apple Silicon with UTM

</details>

---

<p align="center">
  <a href="https://github.com/seyifalode-cmd?tab=repositories">View All Repositories</a>
</p>
