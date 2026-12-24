<div align="center">

<!-- TODO: Confirm display name & role title if different -->
# Hi, I'm Mohd.Aslam Rizwan 👋

**Senior DevSecOps & Cloud Platform Engineer · 6+ Years of Experience**

<p>
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=21&pause=1200&color=0078D4&center=true&vCenter=true&width=780&lines=Cloud+Architecture+%C2%B7+DevSecOps+Automation+%C2%B7+Applied+AI+Systems;Enterprise+Azure+CAF+%C2%B7+Zero-Trust+Security+%C2%B7+FinOps+Governance;Terraform+IaC+%C2%B7+Shift-Left+Pipelines+%C2%B7+MCP+%26+RAG+Workflows" alt="Typing SVG" />
</p>

<p>
  <img src="https://img.shields.io/badge/Experience-6%2B%20Years-0078D4?style=flat-square&logo=clockify&logoColor=white" alt="6+ Years Experience" />
  <img src="https://img.shields.io/badge/Focus-DevSecOps%20%26%20Cloud%20Architecture-0A66C2?style=flat-square&logo=microsoftazure&logoColor=white" alt="DevSecOps and Cloud Architecture" />
  <img src="https://img.shields.io/badge/FinOps-Cost%20Governance-107C10?style=flat-square" alt="FinOps Governance" />
  <img src="https://img.shields.io/badge/Applied%20AI-MCP%20%7C%20RAG%20%7C%20Agents-6E40C9?style=flat-square&logo=openai&logoColor=white" alt="Applied AI" />
  <img src="https://komarev.com/ghpvc/?username=Aslam-Rizwan&label=Profile%20Views&color=0078D4&style=flat-square" alt="Profile Views" />
</p>

<p>
  <code>Enterprise Infrastructure</code> ·
  <code>Zero-Trust Security</code> ·
  <code>FinOps Governance</code> ·
  <code>Agentic Workflows</code>
</p>

</div>

---

## 👨‍💻 Engineering Overview

With **6+ years of hands-on experience in DevSecOps and Cloud Engineering**, I focus on designing, securing, and automating production-grade cloud platforms—turning complex infrastructure requirements into repeatable, compliant, and cost-optimized systems while building at the intersection of **Cloud Automation** and **Applied AI** (`MCP`, `RAG`, and AI Agents).

- ☁️ **Cloud & Enterprise Scale:** Designing Hub-and-Spoke network topologies, Microsoft Azure Cloud Adoption Framework (CAF) landing zones, and structured multi-workload migrations.
- 🛡️ **DevSecOps & Supply Chain:** Embedding shift-left security gates (`tflint`, `Checkov`, `tfsec`, `Trivy`, `GitLeaks`) and policy-as-code directly into Azure DevOps and GitHub Actions pipelines.
- 🤖 **Applied AI & Agentic Workflows:** Building Model Context Protocol (`MCP`) integrations, `RAG` pipelines grounded in runbooks/ADRs, and AI Agents for operational automation and incident triage.
- 💰 **FinOps & Resilience:** Driving cloud cost optimization through automated rightsizing, `Infracost` PR gates, non-prod scheduling, and resilient multi-AZ/multi-region DR strategies.

---

## 🧭 Architecture & Delivery Blueprint

```mermaid
flowchart LR
    subgraph Dev["1. Plan & Code"]
        A["Modular Terraform IaC"]
        B["PR & CODEOWNERS"]
    end

    subgraph Sec["2. Shift-Left CI/CD"]
        C["tflint / Checkov / tfsec"]
        D["GitLeaks / Trivy"]
        E["Infracost PR Gate"]
    end

    subgraph Cloud["3. Azure CAF Landing Zone"]
        F["Hub VNet: Firewall / VPN / ExpressRoute"]
        G["Spoke VNets: Private Endpoints / DNS"]
        H["Zero-Trust: Entra ID / PIM / CMK"]
    end

    subgraph Ops["4. Observe, Optimize & AI Ops"]
        I["AMA + DCR + Log Analytics"]
        J["FinOps: RI / Rightsizing / Schedules"]
        K["MCP + RAG Runbook Agents"]
    end

    A --> B --> C --> D --> E --> F
    F --> G --> H --> I
    I --> J
    I --> K
    K -.->|"Triage & Feedback"| B
```

---

## 🧰 Technology Stack

<div align="center">

![Microsoft Azure](https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-0078D7?style=for-the-badge&logo=azuredevops&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?style=for-the-badge&logo=aquasecurity&logoColor=white)

</div>

<br/>

| Domain | Skills, Frameworks & Enterprise Tooling |
| :--- | :--- |
| ☁️ **Cloud & Architecture** | Microsoft Azure, Cloud Adoption Framework (CAF), Hub-and-Spoke VNets, ExpressRoute / S2S VPN, Azure Firewall / NVA, Private Endpoints, Private DNS Zones, Azure Site Recovery (ASR) |
| 🏗️ **Infrastructure as Code** | Terraform, modular reusable design, semantic versioning, remote state lease-locking in Azure Blob Storage, automated nightly drift detection |
| 🔄 **CI/CD & Automation** | GitHub Actions, Azure DevOps Pipelines, trunk-based development, `CODEOWNERS` & PR approval gates, multi-stage YAML, automated rollbacks |
| 🔐 **DevSecOps & Security** | Shift-Left security, `tflint`, `Checkov`, `tfsec`, `Trivy`, `GitLeaks`, Microsoft Entra ID, PIM (Just-in-Time access), Conditional Access, CMK encryption, Defender for Cloud |
| 🤖 **Applied AI & Agents** | Model Context Protocol (MCP), Retrieval-Augmented Generation (RAG), AI Agents for operational triage, log analysis, and developer workflows |
| 📦 **Containers & Scripting** | Docker, Kubernetes, Python, PowerShell, Bash, Cloud-Init / VM custom data bootstrapping |
| 📊 **Observability & SRE** | Azure Monitor, Log Analytics Workspace, Azure Monitor Agent (AMA), Data Collection Rules (DCR), Action Groups (Teams / Slack / PagerDuty), RTO/RPO design |
| 💰 **FinOps & Governance** | `Infracost` pre-merge cost estimation, Azure Policy Initiatives (CIS / MCSB), VM rightsizing, Reserved Instances (RI), Savings Plans, non-prod auto-scheduling |

---

## 🔒 How I Approach DevSecOps

- **Shift-Left Security:** Embed automated linting, secret scanning, and IaC policy checks directly into developer PR workflows before code ever reaches production.
- **Zero-Trust Identity:** Eliminate standing privileged access using Microsoft Entra ID, group-based RBAC, Conditional Access, and Privileged Identity Management (PIM).
- **Immutable Infrastructure as Code:** Enforce modular, versioned Terraform with locked remote state and scheduled drift detection to prevent manual console drift.
- **Predictive FinOps Gates:** Surface cost impact in pull requests via `Infracost` and filter noisy telemetry at the source using Data Collection Rules (DCR).
- **AI-Augmented Operations:** Leverage MCP servers, RAG over internal runbooks, and AI agents to accelerate incident triage and reduce operational toil.

<!--
## 🚀 Featured Repositories

Uncomment and replace with your actual repository URLs and descriptions:

1. 🏗️ **[repo-name](https://github.com/Aslam-Rizwan/repo-name)**
   Short description of your Terraform / Azure Landing Zone project.

2. 🛡️ **[repo-name](https://github.com/Aslam-Rizwan/repo-name)**
   Short description of your DevSecOps pipeline templates project.

3. 💰 **[repo-name](https://github.com/Aslam-Rizwan/repo-name)**
   Short description of your Cloud FinOps governance / automation project.

4. 🤖 **[repo-name](https://github.com/Aslam-Rizwan/repo-name)**
   Short description of your Applied AI / MCP / RAG project.

5. 🚀 **[repo-name](https://github.com/Aslam-Rizwan/repo-name)**
   Short description of your Cloud Migration / HA-DR playbook project.
-->

---

## 🎯 Current Focus

- Expanding **Model Context Protocol (MCP)** integrations and **RAG** workflows for infrastructure visibility and automated operational triage.
- Refining reusable **Terraform Landing Zone** modules with built-in CIS compliance and `Infracost` guardrails.
- Designing resilient **High Availability & Disaster Recovery** architectures with well-defined RTO/RPO targets and automated failover validation.
- Optimizing **Azure Monitor Agent (AMA)** ingestion pipelines with **Data Collection Rules (DCR)** to maximize signal while controlling log spend.

---

## 📈 Engineering Telemetry

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Aslam-Rizwan&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="Aslam-Rizwan GitHub Stats" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Aslam-Rizwan&layout=compact&theme=tokyonight&hide_border=true" alt="Top Languages" />

<br/><br/>

<img src="https://streak-stats.demolab.com?user=Aslam-Rizwan&theme=tokyonight&hide_border=true" alt="GitHub Streak" />

</div>

---

## 🤝 Connect

Open to collaborating on **Cloud Architecture**, **DevSecOps Automation**, **FinOps Tooling**, and **MCP / RAG / AI Agent** projects.

<div align="center">

[![GitHub](https://img.shields.io/badge/GitHub-Aslam--Rizwan-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Aslam-Rizwan)
<!--
Uncomment and fill in your personal contact links:
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/YOUR-LINKEDIN-HANDLE)
[![Email](https://img.shields.io/badge/Email-Contact%20Me-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:YOUR-EMAIL@example.com)
-->

</div>
