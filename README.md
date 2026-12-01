<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&height=230&color=0:0d1117,100:1f6feb&text=Usman%20Farooq&fontSize=56&fontColor=e6edf3&fontAlignY=40&section=header" width="100%" alt="Usman Farooq"/>

<h3>Software Engineer &nbsp;·&nbsp; API &amp; Integration Developer &nbsp;·&nbsp; WSO2 Certified</h3>

<a href="mailto:usmanfarooq317@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=58a6ff"/></a>
<a href="https://linkedin.com/in/usmanfarooq317"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=58a6ff"/></a>
<a href="https://usman-portfolio-liard.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0d1117?style=for-the-badge&logo=vercel&logoColor=58a6ff"/></a>
<img src="https://komarev.com/ghpvc/?username=usmanfarooq317&label=Profile%20Views&color=1f6feb&labelColor=0d1117&style=for-the-badge"/>

</div>

<br/>

```bash
usman@integration-lab:~$ whoami
usman_farooq

usman@integration-lab:~$ cat role.json
{
  "title":    "Integration Engineer @ ArcanaInfo",
  "domains":  ["Telecom", "FinTech"],
  "platform": "WSO2 API Manager | Micro Integrator | Enterprise Integrator | Identity Server",
  "delivery": "Docker | Kubernetes | Jenkins | GitHub Actions | AWS EC2",
  "base":     "Rawalpindi, Pakistan",
  "status":   "open to interesting integration problems"
}

usman@integration-lab:~$ _
```

---

## 🔌 &nbsp;What happens when a request hits my APIs

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant G as WSO2 API Manager
    participant M as Micro Integrator
    participant B as Backend Service

    C->>G: API request
    G->>G: Authenticate · Authorize · Throttle
    G->>M: Forward to integration layer
    M->>M: Validate · Transform payload
    M->>B: REST / SOAP call
    B-->>M: Backend response
    M-->>G: Mapped response
    G-->>C: Final response + analytics event
```

---

## 🚀 &nbsp;How it ships

```mermaid
flowchart LR
    A["git push"] --> B["GitHub Actions<br/>Jenkins"]
    B --> C["Build & Test"]
    C --> D["Docker Image"]
    D --> E["AWS EC2<br/>NGINX"]
    E --> F["Kafka · Elasticsearch<br/>Kibana"]

    classDef n fill:#0d1117,stroke:#1f6feb,color:#e6edf3,stroke-width:2px;
    class A,B,C,D,E,F n;
```

---

## 🧬 &nbsp;Career `git log`

```mermaid
%%{init: {'theme':'base','themeVariables':{'git0':'#1f6feb','git1':'#58a6ff','git2':'#3fb950','gitBranchLabel0':'#ffffff','gitBranchLabel1':'#ffffff','gitBranchLabel2':'#ffffff'}}}%%
gitGraph
    commit id: "BS Computer Science · NUML" tag: "2021"
    branch internship
    checkout internship
    commit id: "Backend Intern · NestJS · AG Infotech" tag: "2024"
    checkout main
    merge internship
    commit id: "Graduated BSCS" tag: "2025"
    branch integration
    checkout integration
    commit id: "Integration Engineer · ArcanaInfo" tag: "Sep 2025"
    commit id: "WSO2 · APIM · MI · Identity Server"
```

---

## 🏅 &nbsp;Certifications

<div align="center">

<img src="https://img.shields.io/badge/WSO2_Certified-Micro_Integrator_Developer_V4-0d1117?style=for-the-badge&labelColor=1f6feb"/>
<img src="https://img.shields.io/badge/WSO2_Certified-API_Manager_Developer_V4-0d1117?style=for-the-badge&labelColor=1f6feb"/>
<img src="https://img.shields.io/badge/Choreo_Certified-Identity_Server_Developer_V7-0d1117?style=for-the-badge&labelColor=1f6feb"/>

</div>

---

## 🧰 &nbsp;Tech Stack

<table>
<tr>
<td width="50%" valign="top">

**Integration & Middleware**

![WSO2 API Manager](https://img.shields.io/badge/WSO2_API_Manager-1f6feb?style=flat-square)
![Micro Integrator](https://img.shields.io/badge/Micro_Integrator-1f6feb?style=flat-square)
![Enterprise Integrator](https://img.shields.io/badge/Enterprise_Integrator-1f6feb?style=flat-square)
![Identity Server](https://img.shields.io/badge/Identity_Server-1f6feb?style=flat-square)
![Ballerina](https://img.shields.io/badge/Ballerina-1f6feb?style=flat-square)
![REST](https://img.shields.io/badge/REST-30363d?style=flat-square)
![SOAP](https://img.shields.io/badge/SOAP-30363d?style=flat-square)
![XML](https://img.shields.io/badge/XML-30363d?style=flat-square)

**Languages**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-121011?style=flat-square&logo=gnu-bash&logoColor=white)

**Backend & Data**

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=node.js&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white)

</td>
<td width="50%" valign="top">

**DevOps & Cloud**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![OpenShift](https://img.shields.io/badge/OpenShift-EE0000?style=flat-square&logo=redhatopenshift&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=github-actions&logoColor=white)
![AWS EC2](https://img.shields.io/badge/AWS_EC2-FF9900?style=flat-square&logo=amazonaws&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat-square&logo=nginx&logoColor=white)

**Observability & Messaging**

![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apache-kafka&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-005571?style=flat-square&logo=kibana&logoColor=white)

**Tools**

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=flat-square&logo=gitlab&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Apidog](https://img.shields.io/badge/Apidog-30363d?style=flat-square)

</td>
</tr>
</table>

---

## 💼 &nbsp;Experience

<details open>
<summary><b>Integration Engineer</b> · ArcanaInfo &nbsp;<code>Sep 2025 → Present</code> &nbsp;·&nbsp; Islamabad</summary>

<br/>

Building and supporting enterprise integrations for Telecom and FinTech platforms on WSO2.

| Area | What I do |
|:--|:--|
| **API lifecycle** | Publish and maintain APIs in WSO2 API Manager: endpoints, security policies, throttling, Developer Portal |
| **Integration** | Request/response handling, payload transformation and backend integration over REST and SOAP |
| **Environments** | Configure and maintain integration environments; support deployments, testing and monitoring |
| **Production** | Troubleshoot incidents and run root cause analysis with senior engineers and cross-functional teams |

`WSO2 API Manager` `Micro Integrator` `Enterprise Integrator` `Identity Server` `REST` `SOAP` `XML` `Docker` `Linux` `CI/CD`

</details>

<details>
<summary><b>Backend Developer Intern</b> · AG Infotech &nbsp;<code>Jun 2024 → Aug 2024</code> &nbsp;·&nbsp; Islamabad</summary>

<br/>

| Area | What I did |
|:--|:--|
| **APIs** | Built REST APIs with NestJS following clean architecture principles |
| **Data** | Designed PostgreSQL schemas with Prisma ORM |
| **Security** | Implemented JWT-based authentication and authorization |

`NestJS` `Node.js` `TypeScript` `JavaScript` `PostgreSQL` `Prisma` `JWT`

</details>

---

## 🛠️ &nbsp;Featured Projects

| Project | What it does | Stack |
|:--|:--|:--|
| **Automated CI/CD Pipeline** | Builds, tests, containerizes and deploys from GitHub to AWS EC2 | `GitHub Actions` `Docker` `AWS EC2` `NGINX` |
| **Kafka Real-Time Dashboard** | Event-driven monitoring with live log streaming | `Kafka` `Flask` `Elasticsearch` `Kibana` `WebSocket` |
| **NGINX Proxy & ELK Monitoring** | Multi-service setup with centralized logging | `NGINX` `Docker` `Fluent-Bit` `Elasticsearch` `Kibana` |
| **Dockerized Auth Hub** | Secure JWT authentication platform | `NestJS` `PostgreSQL` `Docker` `NGINX` |
| **E-Commerce Backend APIs** | Product and order management with Swagger docs | `NestJS` `Prisma` `PostgreSQL` |
| **Jenkins CI/CD Flask APIs** | Flask APIs with an automated build and deploy pipeline | `Flask` `Jenkins` `Docker` `AWS EC2` |
| **Kidney Stone Prediction** | ML-based prediction with patient management (academic) | `Django` `SQLite` `ML` |

---

## 🎓 &nbsp;Education

**BS Computer Science** — National University of Modern Languages (NUML) · 2021 – 2025
CTF Participation Certificate — Military College of Signals

---

## 📡 &nbsp;Currently

```text
$ tail -f currently.log
[ACTIVE]   building enterprise integrations for Telecom & FinTech
[LEARNING] WSO2 API Manager, Micro Integrator & Identity Server in depth
[EXPLORE]  Kubernetes, OpenShift & CI/CD automation
[STUDY]    distributed systems & event-driven architecture
```

<div align="center">

<br/>

**Let's build something reliable.**

<a href="mailto:usmanfarooq317@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=58a6ff"/></a>
<a href="https://linkedin.com/in/usmanfarooq317"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=58a6ff"/></a>
<a href="https://usman-portfolio-liard.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0d1117?style=for-the-badge&logo=vercel&logoColor=58a6ff"/></a>

<img src="https://capsule-render.vercel.app/api?type=waving&height=100&color=0:0d1117,100:1f6feb&section=footer" width="100%" alt=""/>

</div>
