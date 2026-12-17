<h1 align="center">Hi, I'm Dhivya 👋</h1>
<h3 align="center">Java Backend Engineer · Event-Driven Microservices · Applied AI</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/dhivya-asokan-7945a1282"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="mailto:dhivya.kalpana2003@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" /></a>
  <a href="https://leetcode.com/u/devadhiviii"><img src="https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black" /></a>
</p>

---

## 🧭 About

I design and ship **cloud-native Spring Boot 3 microservices** with ~2 years of industry experience. I care about the parts of backend engineering that matter in production: **resilience, consistency, security and performance**.

- 🏗️ Event-driven design over **Kafka**: saga-style orchestration, idempotent consumers
- 🛡️ Resilient services: timeouts, retries, fallbacks, optimistic locking
- 🔐 Secure by default: JWT, RBAC, OAuth 2.0, OWASP Top 10
- 🤖 Applied AI with guardrails: RAG + LLMs where **business rules decide and AI explains**
- 📍 Chennai, India

---

## 📊 Impact at a Glance

| Area | Result |
|---|---|
| API latency | **↓ ~35%** via caching and removing redundant service calls |
| SQL query time | **↓ ~40%** via indexing and query tuning (PostgreSQL) |
| React dashboard load time | **↓ ~45%** via lazy loading and code splitting |
| Service-layer test coverage | **~80%** (JUnit + Mockito) |

---

## 🛠️ Tech Stack

![Java](https://img.shields.io/badge/Java_17/21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Hibernate](https://img.shields.io/badge/Hibernate/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Redux](https://img.shields.io/badge/Redux-764ABC?style=flat-square&logo=redux&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini_API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

<details>
<summary><b>Full skill map</b></summary>

| Domain | Skills |
|---|---|
| Architecture & Integration | Microservices, Saga, Orchestration, Idempotent Consumer, Event-Driven, HLD/LLD, SSE, WebSocket |
| Resilience & Security | Timeouts, Retries, Fallbacks, Optimistic Locking, JWT, RBAC, OAuth 2.0, OWASP Top 10 |
| Data & Messaging | PostgreSQL (indexing, tuning), pgvector, MySQL, MongoDB, Redis, Kafka |
| DevOps & Tools | Docker, Git, Maven, JUnit, Mockito, Postman, Agile/Scrum, ServiceNow, AWS/Azure fundamentals |
| AI | Gemini API, LLM integration, RAG |

</details>

---

## 🚀 Featured Projects

### 🧾 ClaimPilot: Agentic Insurance Claims Platform
> Event-driven claims processing where **rules make the final decision** and AI extracts facts and writes explanations.

`Java 17` `Spring Boot 3` `Kafka` `PostgreSQL + pgvector` `Redis` `React` `Docker` `Gemini API`

```mermaid
flowchart LR
    UI[React Dashboard] -- SSE --> ORCH
    ORCH[Orchestrator<br/>Saga] <--> K{{Kafka}}
    K <--> INT[Intake]
    K <--> COV[Coverage<br/>RAG + Rules]
    K <--> FRD[Fraud]
    K <--> VAL[Valuation]
    K <--> DEC[Decision<br/>Human-in-the-loop]
    COV --> PG[(PostgreSQL<br/>+ pgvector)]
    ORCH --> RD[(Redis)]
```

- **HLD:** six Spring Boot microservices (orchestrator, intake, coverage, fraud, valuation, decision) with saga-style orchestration over Kafka
- **LLD:** defined event contracts, **idempotent event handlers** and service-level data models
- **RAG** over policy clauses in pgvector for coverage checks, with **rule-based fallbacks**
- Human-in-the-loop approval, audit trail, JWT/RBAC, fully containerized with Docker

### ⏱️ SmartQueue AI: Queue & Appointment Management
> Real-time queue tracking with concurrency-safe booking and AI slot recommendations.

`Java 21` `Spring Boot` `PostgreSQL` `React` `WebSocket` `Gemini API` `Docker`

- WebSocket-based real-time queue tracking
- **Concurrency-safe** appointment booking logic
- Gemini-powered slot recommendations with a **rule-based fallback**

---

## 💼 Experience

**Java Full Stack Developer, Accenture** · *Sep 2024 – Jul 2026*
AI-Powered Credit Score Analysis Tool
- Built Spring Boot 3 REST microservices; cut API latency ~35%
- Tuned PostgreSQL queries (~40% faster); secured APIs with JWT + RBAC (Customer, Loan Officer, Admin)
- Prevented lost updates with optimistic locking (`@Version`)
- Integrated Gemini credit insights with timeouts, retries and fallbacks for graceful degradation

**MERN Stack Developer Intern, Uniq Technology** · *Sep 2023 – Feb 2024*
- Built React + Node/Express ticket workflows; integrated LLM-based ticket classification

---

## 🧠 Engineering Principles

1. **Design for failure.** Every downstream call gets a timeout, retry policy and fallback.
2. **Idempotency over hope.** Event handlers must be safe to replay.
3. **AI proposes, rules decide.** LLMs assist; deterministic logic owns critical decisions.
4. **Measure, then optimize.** Indexes, caches and lazy loading are driven by profiling.
5. **Test the service layer.** Behaviour is protected by JUnit and Mockito tests.

---

## 🎓 Education & Certifications

- B.E. Biomedical Engineering, VSB Engineering College (CGPA 8.88)
- ☁️ AWS Certified Cloud Practitioner (CLF-C02) · Azure Fundamentals (AZ-900) · Oracle Financial Cloud
- 🧩 300+ LeetCode problems solved (50-day and 100-day streak badges)

---

## 📈 GitHub Stats

<p align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=dhivyakalpana&show_icons=true&theme=tokyonight&hide_border=true" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=dhivyakalpana&layout=compact&theme=tokyonight&hide_border=true" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=dhivyakalpana&theme=tokyonight&hide_border=true" />
</p>

---

## 📫 Let's Connect

Open to **Java backend / microservices** roles. Reach me at [dhivya.kalpana2003@gmail.com](mailto:dhivya.kalpana2003@gmail.com) or on [LinkedIn](https://www.linkedin.com/in/dhivya-asokan-7945a1282).
