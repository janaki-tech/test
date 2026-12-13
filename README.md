<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=rounded&height=230&color=0:0D1117,60:1F2937,100:F59E0B&text=[YOUR%20NAME]&fontColor=ffffff&fontSize=48&fontAlignY=40&desc=DevOps%20Engineer%20in%20the%20Making&descAlignY=63&descSize=19" alt="Banner">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=16&duration=3000&pause=1000&color=F59E0B&center=true&vCenter=true&width=700&lines=Infrastructure+as+Code.+Pipelines+as+Product.;Automate+the+boring.+Observe+everything.;Learning+in+public.+Shipping+every+week." alt="Typing">

<br><br>

<a href="#-about"><img src="https://img.shields.io/badge/ABOUT-0D1117?style=for-the-badge" alt="About"></a>
<a href="#-roadmap"><img src="https://img.shields.io/badge/ROADMAP-0D1117?style=for-the-badge" alt="Roadmap"></a>
<a href="#-architecture"><img src="https://img.shields.io/badge/ARCHITECTURE-0D1117?style=for-the-badge" alt="Architecture"></a>
<a href="#-toolchain"><img src="https://img.shields.io/badge/TOOLCHAIN-0D1117?style=for-the-badge" alt="Toolchain"></a>
<a href="#-contact"><img src="https://img.shields.io/badge/CONTACT-F59E0B?style=for-the-badge&labelColor=F59E0B&color=F59E0B" alt="Contact"></a>

</div>

<br>

## 🧭 About

<table>
<tr>
<td width="62%" valign="top">

I'm **[YOUR NAME]**, a [Computer Science graduate / student] building a career in **DevOps and Cloud Engineering**. I'm interested in how software gets from a developer's laptop to production safely, quickly and repeatably.

I learn by building: every concept I study becomes a small lab with a README, a pipeline and something I can break and fix.

**Currently focused on**
- 🐳 Containerising applications with Docker
- ⚙️ Building CI/CD pipelines with GitHub Actions
- ☁️ Cloud fundamentals on [AWS / Azure / GCP]

</td>
<td width="38%" valign="top">

```yaml
name:     [YOUR NAME]
location: [CITY, COUNTRY]
role:     [Student / Graduate]
track:    DevOps · Cloud
status:   Learning
goal:     Site Reliability /
          Platform Engineering
```

</td>
</tr>
</table>

> *"If you do something twice, automate it."*

## 🗺️ Roadmap

```mermaid
gantt
    title DevOps Learning Roadmap
    dateFormat  YYYY-MM
    axisFormat  %b %Y
    section Foundations
    Linux & Shell Scripting      :done,    a1, 2026-06, 2026-08
    Git & GitHub Workflows       :done,    a2, 2026-07, 2026-09
    Networking Fundamentals      :active,  a3, 2026-09, 2026-12
    section Delivery
    Docker & Containers          :active,  b1, 2026-10, 2027-01
    CI/CD (Actions, Jenkins)     :         b2, 2027-01, 2027-03
    section Platform
    Cloud (AWS / Azure / GCP)    :         c1, 2027-02, 2027-05
    Terraform & Ansible          :         c2, 2027-04, 2027-06
    Kubernetes                   :         c3, 2027-06, 2027-09
    Monitoring & Observability   :         c4, 2027-08, 2027-10
```

> Adjust the dates and mark only completed items as `done`.

## 🏗️ Architecture

How I think about delivery, the system I'm learning to build and operate:

```mermaid
flowchart TB
    Dev([Developer]) -->|git push| Repo[(GitHub Repo)]
    Repo --> CI{{CI Pipeline<br/>build · test · scan}}
    CI -->|image| Reg[Container Registry]
    Reg --> CD[CD Deploy]
    CD --> K8s[[Kubernetes Cluster]]
    IaC[Terraform / Ansible] -.provisions.-> K8s
    K8s --> Mon[Prometheus + Grafana]
    Mon -.alerts.-> Dev
    classDef core fill:#1F2937,stroke:#F59E0B,color:#fff;
    class Repo,CI,Reg,CD,K8s,IaC,Mon core;
```

## 📂 Portfolio

My DevOps labs and learning projects are organised in one place:

<div align="center">

### [**Open my Portfolio →**](https://github.com/[USERNAME]/Portfolio)

</div>

## 🧰 Toolchain

<table>
<tr>
<td width="50%" valign="top">

**Systems & Scripting**<br>
<img src="https://skillicons.dev/icons?i=linux,ubuntu,bash,python&theme=dark" alt="Linux Ubuntu Bash Python"><br><br>

**Version Control & CI/CD**<br>
<img src="https://skillicons.dev/icons?i=git,github,githubactions,jenkins&theme=dark" alt="Git GitHub Actions Jenkins"><br><br>

**Containers & Orchestration**<br>
<img src="https://skillicons.dev/icons?i=docker,kubernetes&theme=dark" alt="Docker Kubernetes">

</td>
<td width="50%" valign="top">

**Infrastructure as Code**<br>
<img src="https://skillicons.dev/icons?i=terraform,ansible&theme=dark" alt="Terraform Ansible"><br><br>

**Cloud**<br>
<img src="https://skillicons.dev/icons?i=aws,azure,gcp&theme=dark" alt="AWS Azure GCP"><br><br>

**Monitoring**<br>
<img src="https://skillicons.dev/icons?i=prometheus,grafana&theme=dark" alt="Prometheus Grafana">

</td>
</tr>
</table>

> Keep only the tools he has actually used or is learning right now.

## 📊 Activity

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=[USERNAME]&show_icons=true&hide_border=true&theme=github_dark&title_color=F59E0B&icon_color=F59E0B&bg_color=0D1117" alt="Stats">
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=[USERNAME]&layout=compact&hide_border=true&theme=github_dark&title_color=F59E0B&bg_color=0D1117" alt="Top languages">

<img src="https://streak-stats.demolab.com?user=[USERNAME]&theme=github-dark-blue&hide_border=true&ring=F59E0B&fire=F59E0B&currStreakLabel=F59E0B&background=0D1117" alt="Streak">

</div>

> These cards fill in as he commits. Delete this section for now if his profile is still new.

## 🤝 Contact

<div align="center">

<a href="https://www.linkedin.com/in/[LINKEDIN-ID]/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
<a href="https://github.com/[USERNAME]"><img src="https://img.shields.io/badge/GitHub-[USERNAME]-0D1117?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
<a href="mailto:[EMAIL]"><img src="https://img.shields.io/badge/Email-Say%20hello-F59E0B?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>

<img width="100%" src="https://capsule-render.vercel.app/api?type=rounded&section=footer&height=100&color=0:F59E0B,60:1F2937,100:0D1117" alt="">

</div>
