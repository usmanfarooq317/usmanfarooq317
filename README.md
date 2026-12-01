<div align="center">

<img src="assets/banner.svg" alt="Usman Farooq – Software Engineer, API & Integration Developer" width="100%"/>

<br/>

<a href="mailto:usmanfarooq317@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=58a6ff"/></a>
<a href="https://linkedin.com/in/usmanfarooq317"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=58a6ff"/></a>
<a href="https://usman-portfolio-liard.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0d1117?style=for-the-badge&logo=vercel&logoColor=58a6ff"/></a>
<img src="https://komarev.com/ghpvc/?username=usmanfarooq317&label=Profile%20Views&color=0d1117&labelColor=161b22&style=for-the-badge"/>

</div>

<br/>

## `01` &nbsp;System Overview

> I design, build and operate the integration layer that connects business systems — APIs, mediation flows, security and the pipelines that ship them.

| Property | Value |
|:--|:--|
| **Role** | Integration Engineer — ArcanaInfo (Sep 2025 – present) |
| **Domains** | Telecom · FinTech |
| **Platform** | WSO2 API Manager · Micro Integrator · Enterprise Integrator · Identity Server |
| **Backend** | NestJS · TypeScript · Node.js · Python · PostgreSQL · Prisma |
| **Delivery** | Docker · Kubernetes · OpenShift · Jenkins · GitHub Actions · AWS EC2 |
| **Base** | Rawalpindi, Pakistan |

<br/>

## `02` &nbsp;How a Request Flows Through My Work

```mermaid
flowchart LR
    A["Client / Channel"] <--> B["WSO2 API Manager<br/>Gateway · Security · Throttling"]
    B <--> C["Micro Integrator<br/>Mediation · Transformation"]
    C <--> D["Backend Services<br/>REST · SOAP · XML"]
    B -.-> E["Monitoring<br/>Logs · Analytics"]
    C -.-> E

    classDef edge fill:#161b22,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px;
    classDef core fill:#0b2a4a,stroke:#58a6ff,color:#e6edf3,stroke-width:2px;
    class A,D,E edge;
    class B,C core;
```

And how it gets shipped:

```mermaid
flowchart LR
    G["git push"] --> CI["GitHub Actions<br/>Jenkins"]
    CI --> T["Build & Test"]
    T --> I["Docker Image"]
    I --> R["AWS EC2<br/>NGINX"]
    R --> M["Kafka · Elasticsearch<br/>Kibana"]

    classDef step fill:#161b22,stroke:#58a6ff,color:#e6edf3,stroke-width:1.5px;
    class G,CI,T,I,R,M step;
```

<br/>

## `03` &nbsp;Certifications

<div align="center">

<img src="https://img.shields.io/badge/WSO2_Certified-Micro_Integrator_Developer_V4-0d1117?style=for-the-badge&labelColor=0A66C2"/>
<img src="https://img.shields.io/badge/WSO2_Certified-API_Manager_Developer_V4-0d1117?style=for-the-badge&labelColor=0A66C2"/>
<img src="https://img.shields.io/badge/Choreo_Certified-Identity_Server_Developer_V7-0d1117?style=for-the-badge&labelColor=0A66C2"/>

</div>

<br/>

## `04` &nbsp;Tech Stack

<table>
<tr>
<td width="50%" valign="top">

**Integration & Middleware**

![WSO2 API Manager](https://img.shields.io/badge/WSO2_API_Manager-0A66C2?style=flat-square)
![Micro Integrator](https://img.shields.io/badge/Micro_Integrator-0A66C2?style=flat-square)
![Enterprise Integrator](https://img.shields.io/badge/Enterprise_Integrator-0A66C2?style=flat-square)
![Identity Server](https://img.shields.io/badge/Identity_Server-0A66C2?style=flat-square)
![Ballerina](https://img.shields.io/badge/Ballerina-0A66C2?style=flat-square)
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

<br/>

## `05` &nbsp;Experience

<details open>
<summary><b>Integration Engineer</b> · ArcanaInfo &nbsp;<code>Sep 2025 → Present</code> &nbsp;·&nbsp; Islamabad</summary>

<br/>

Building and supporting enterprise integrations for Telecom and FinTech platforms on WSO2.

| Area | What I do |
|:--|:--|
| **API lifecycle** | Publish and maintain APIs in WSO2 API Manager — endpoints, security policies, throttling, Developer Portal |
| **Integration** | Request/response handling, payload transformation and backend service integration over REST and SOAP |
| **Environments** | Configure and maintain integration environments; support deployments, testing and monitoring |
| **Production** | Troubleshoot incidents and run root cause analysis alongside senior engineers and cross-functional teams |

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

<br/>

## `06` &nbsp;Featured Projects

| Project | What it does | Stack |
|:--|:--|:--|
| **Automated CI/CD Pipeline** | Builds, tests, containerizes and deploys from GitHub to AWS EC2 | `GitHub Actions` `Docker` `AWS EC2` `NGINX` |
| **Kafka Real-Time Dashboard** | Event-driven monitoring with live log streaming | `Kafka` `Flask` `Elasticsearch` `Kibana` `WebSocket` |
| **NGINX Proxy & ELK Monitoring** | Multi-service setup with centralized logging | `NGINX` `Docker` `Fluent-Bit` `Elasticsearch` `Kibana` |
| **Dockerized Auth Hub** | Secure JWT authentication platform | `NestJS` `PostgreSQL` `Docker` `NGINX` |
| **E-Commerce Backend APIs** | Product and order management with Swagger docs | `NestJS` `Prisma` `PostgreSQL` |
| **Jenkins CI/CD Flask APIs** | Flask APIs with an automated build and deploy pipeline | `Flask` `Jenkins` `Docker` `AWS EC2` |
| **Kidney Stone Prediction** | ML-based prediction with patient management (academic) | `Django` `SQLite` `ML` |

<br/>

## `07` &nbsp;Education

**BS Computer Science** — National University of Modern Languages (NUML) · 2021 – 2025
CTF Participation Certificate — Military College of Signals

<br/>

## `08` &nbsp;Currently

```text
$ cat currently.txt
  ▸ building enterprise integrations for Telecom & FinTech
  ▸ going deeper on WSO2 API Manager, Micro Integrator & Identity Server
  ▸ exploring Kubernetes, OpenShift & CI/CD automation
  ▸ studying distributed systems & event-driven architecture
```

<br/>

<div align="center">

### Let's build something reliable.

<a href="mailto:usmanfarooq317@gmail.com"><img src="https://img.shields.io/badge/Email-0d1117?style=for-the-badge&logo=gmail&logoColor=58a6ff"/></a>
<a href="https://linkedin.com/in/usmanfarooq317"><img src="https://img.shields.io/badge/LinkedIn-0d1117?style=for-the-badge&logo=linkedin&logoColor=58a6ff"/></a>
<a href="https://usman-portfolio-liard.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-0d1117?style=for-the-badge&logo=vercel&logoColor=58a6ff"/></a>

</div>
