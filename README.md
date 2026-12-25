<div align="center">

<p align="center">
  <img src="assets/profile/banner.svg" alt="Mayur Patil — DevOps &amp; Cloud Engineer" width="100%" />
</p>

<p align="center">
  <img src="assets/profile/specialisations.svg" alt="Specialisations: AWS Infrastructure &amp; Terraform, CI/CD Automation &amp; GitOps, Kubernetes &amp; DevSecOps" width="356" height="30" />
</p>

<p align="center">
  <a href="https://linkedin.com/in/mayur-patil-a0bb5125a"><img src="assets/profile/btn-linkedin.svg" alt="LinkedIn — Mayur Patil" width="109" height="34" /></a>
  <a href="mailto:themayurbhagwatpatil@gmail.com"><img src="assets/profile/btn-gmail.svg" alt="Gmail — themayurbhagwatpatil@gmail.com" width="92" height="34" /></a>
  <a href="https://github.com/mayurpatil0708"><img src="assets/profile/btn-github.svg" alt="GitHub — mayurpatil0708" width="99" height="34" /></a>
</p>

<p align="center">
  <img src="assets/profile/metric-deploy-time.svg" alt="~75% shorter deployment time (~20 min to 5 min)" width="188" height="74" />
  <img src="assets/profile/metric-manual-effort.svg" alt="70% less manual deployment effort (DevSecOps pipeline)" width="188" height="74" />
  <img src="assets/profile/metric-credentials.svg" alt="3 credentials (Oracle, AWS, Postman)" width="188" height="74" />
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=mayurpatil0708&amp;label=Profile+Views&amp;color=24364B&amp;style=flat" alt="Profile views counter for mayurpatil0708" />
</p>

</div>

---

## 01 · About Me

I build and automate cloud infrastructure on **AWS**. I use **Terraform** to provision infrastructure, **Kubernetes** to orchestrate containers, and **Jenkins and Argo CD** to automate application delivery.

My projects focus on multi-AZ architectures, secure CI/CD pipelines, GitOps deployments, and infrastructure monitoring with **Prometheus and Grafana**.

I graduated in 2026 with a **B.E. in Information Technology** from Sinhgad College of Engineering, Pune, with a CGPA of **7.45/10**.

> **Engineering philosophy**
>
> Automate everything. Monitor aggressively. Deploy fearlessly.

```bash
$ cat profile.yaml
name: Mayur Patil
role: DevOps Engineer
cloud: AWS, OCI
iac: Terraform, Ansible
cicd: Jenkins, ArgoCD

$ ./deploy.sh --env=prod
⚡ Connecting to EKS cluster...
✔ Terraform plan: 0 to destroy
✔ SonarQube: Quality gate passed
✔ Trivy: 0 critical vulnerabilities
✔ Deployed in 4m 52s — 0 downtime
```

- 🔭 Currently building production-grade AWS infrastructure with full DevSecOps pipelines
- 🌱 Leveling up in Kubernetes, GitOps & Observability (Prometheus/Grafana)
- 🤝 Open to DevOps / Cloud Engineering opportunities
- 📫 Reach me at **themayurbhagwatpatil@gmail.com**

---

## 02 · Tech Stack

**☁️ Cloud Platforms**

![AWS](https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)

`EC2` `VPC` `IAM` `ALB` `Auto Scaling` `EKS` `RDS` `S3` `CloudWatch` `SSM` `CodePipeline`

**🐳 Containers & Orchestration**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white) ![Helm](https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white)

`Argo CD` `kubectl` `Amazon EKS`

**⚙️ CI/CD & DevSecOps**

![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white) ![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white)

`Trivy` `OWASP` `GitOps` `AWS CodeBuild`

**🏗️ Infrastructure as Code**

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white) ![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white)

`AWS CloudFormation` `S3 Remote Backend`

**🐧 Linux Administration**

![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black) ![GNU Bash](https://img.shields.io/badge/GNU%20Bash-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white)

`systemd` `SSH Hardening` `iptables` `DNS` `Log Analysis`

**💻 Programming**

![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white) ![React](https://img.shields.io/badge/React-000000?style=for-the-badge&logo=react&logoColor=61DAFB) ![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)

`Data Structures & Algorithms`

**Proficiency**

| Skill | Level |
|---|---|
| AWS Cloud Infrastructure | 92% |
| Jenkins CI/CD Pipelines | 87% |
| Docker & Kubernetes | 88% |
| Terraform (IaC) | 85% |
| Linux System Administration | 80% |

---

## 03 · Projects

### 🎬 Netflix Clone — End-to-End DevSecOps CI/CD on AWS EKS
**💥 Impact:** 70% less manual deployment effort

- Provisioned an AWS EKS cluster with Terraform, secured with IAM RBAC
- Jenkins pipeline integrating SonarQube, Trivy & OWASP security gates
- Docker containerization with automated registry push via the CI pipeline
- Real-time monitoring via Prometheus & Grafana dashboards
- Email notification system for pipeline status and failure events

`AWS EKS` `Terraform` `Jenkins` `Docker` `SonarQube` `Trivy` `Prometheus` `Grafana`

### 🕹️ Tetris Game — DevSecOps CI/CD with Versioned Kubernetes Rollouts
**💥 Impact:** Deploys in 5 minutes (previously ~20 minutes)

- Production-ready EKS cluster via Terraform with an S3 remote state backend
- Semantic Docker versioning (v1 → v2) with automated registry push
- GitOps deployment: Argo CD syncing Kubernetes manifests to the EKS cluster
- Zero-downtime rolling updates using Kubernetes' RollingUpdate strategy
- Readiness/liveness probes and resource limits for stability

`AWS EKS` `Argo CD` `Terraform` `Jenkins` `SonarQube` `Trivy` `Kubernetes`

### 🏗️ Production-Grade 3-Tier Web App on AWS with Full CI/CD
**💥 Impact:** 99.9% high-availability target

- Multi-AZ, 3-tier architecture spanning 8 subnets in a custom VPC
- External & internal ALBs with Auto Scaling on 50% CPU target tracking
- Node.js backend + NGINX web tier — zero public database exposure
- Secrets managed via SSM Parameter Store — no hardcoded credentials anywhere
- Full CodePipeline automation from GitHub webhooks to production

`EC2` `ALB` `Auto Scaling` `RDS` `SSM` `CodePipeline` `CloudWatch` `NAT Gateway`

---

## 04 · Experience & Education

**Web Development Intern** — Right Shift Infotech, Pune, Maharashtra
*Dec 2024 – Jan 2025*
- Built responsive UI components with HTML, CSS & JavaScript
- Contributed to frontend feature implementation & UI improvements

**B.E., Information Technology** — Sinhgad College of Engineering, Pune, Maharashtra
*2022 – 2026 · Graduated*
- CGPA: 7.45 / 10
- Focus: Cloud Computing, DevOps, System Design
- Capstone: Production-grade cloud infrastructure

---

## 05 · Certifications

| Certification | Issuer | Status |
|---|---|---|
| Oracle Cloud Infrastructure 2025 Certified Developer Professional | Oracle | ✅ Sep 2025 |
| AWS Cloud Practitioner Essentials | Amazon Web Services | ✅ Jan 2026 |
| API Fundamentals — Student Expert | Postman | ✅ Verified |

---

## 06 · GitHub Analytics

<div align="center">

<table>
<tr>
<td><img src="https://github-readme-stats.vercel.app/api?username=mayurpatil0708&show_icons=true&count_private=true&hide_border=true&bg_color=030B12&title_color=00E5FF&icon_color=7C3AED&text_color=CDD9E5" alt="GitHub Stats" /></td>
<td><img src="https://github-readme-stats.vercel.app/api/top-langs/?username=mayurpatil0708&layout=compact&hide_border=true&bg_color=030B12&title_color=00E5FF&text_color=CDD9E5&langs_count=8" alt="Top Languages" /></td>
</tr>
</table>

<img src="https://github-readme-streak-stats.herokuapp.com/?user=mayurpatil0708&hide_border=true&background=030B12&ring=00E5FF&fire=FF6B35&currStreakLabel=00E5FF&sideLabels=CDD9E5&currStreakNum=FFFFFF&sideNums=CDD9E5&dates=8899AA&stroke=091520" alt="GitHub Streak"/>

<img src="https://github-profile-trophy.vercel.app/?username=mayurpatil0708&theme=dracula&no-frame=true&no-bg=true&row=1&column=6" alt="GitHub Trophies"/>

</div>

---

## 07 · Let's Connect

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/mayur-patil-a0bb5125a) [![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:themayurbhagwatpatil@gmail.com)

*deploying fearlessly · monitoring aggressively · automating everything* ⚡

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00E5FF,50:7C3AED,100:030B12&height=120&section=footer" width="100%" alt="footer"/>

</div>
