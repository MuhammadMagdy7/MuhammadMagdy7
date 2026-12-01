<div align="center">

# Hi, I'm Mohamed Magdy 👋

### Big Data Engineer · Software Engineer @ Tahlil Alathar

I build batch and streaming data pipelines — from raw market data on Kafka topics to lakehouse gold tables.<br/>
With a commerce background, I read both the cluster **and** the balance sheet.

[![Portfolio](https://img.shields.io/badge/Portfolio-7B1E2B?style=for-the-badge&logo=vercel&logoColor=white)](https://portfolio-orpin-sigma-38.vercel.app/en)
[![CV](https://img.shields.io/badge/Download_CV-C9A227?style=for-the-badge&logo=readdotcv&logoColor=black)](https://portfolio-orpin-sigma-38.vercel.app/Mohamed_Magdy_CV.pdf)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/muhammadmagdy7)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:melhossiny645@gmail.com)
[![Upwork](https://img.shields.io/badge/Upwork-14A800?style=for-the-badge&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~0158c5cf26ee12aca6)
[![Mostaql](https://img.shields.io/badge/Mostaql-2386C8?style=for-the-badge)](https://mostaql.com/u/MohamedMagdy645)

📍 Cairo, Egypt · Working remotely with teams in Egypt, Saudi Arabia & the Gulf

</div>

---

## 🎯 About Me

- 💼 **Software Engineer at [Tahlil Alathar](https://www.tahlilalathar.com)** (Saudi Arabia, remote) — building software for economic and financial data products, and technical lead for **[Marsad Al-Iqtisad](https://www.tahlilalathar.com/marsad)**, an Arabic economic-news impact-analysis platform.
- 🧑‍💻 **Freelance Data & Software Engineer since 2022** — 20+ end-to-end data and backend projects for clients in Egypt and the Gulf, all delivered on time.
- 🎓 **Digilians Big Data Track** graduate and **Huawei HCIA-Big Data** certified.
- 🌱 Building **Fitra (فطرة)** — my own Arabic education platform for students aged 9–15.

---

## 🛠️ Toolbox

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Apache Spark](https://img.shields.io/badge/Apache_Spark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Apache Airflow](https://img.shields.io/badge/Apache_Airflow-017CEE?style=flat-square&logo=apacheairflow&logoColor=white)
![dbt](https://img.shields.io/badge/dbt-FF694B?style=flat-square&logo=dbt&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![BigQuery](https://img.shields.io/badge/BigQuery-669DF6?style=flat-square&logo=googlebigquery&logoColor=white)
![MinIO](https://img.shields.io/badge/MinIO-C72E49?style=flat-square&logo=minio&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

</div>

| Stage | What I use |
|---|---|
| **Ingest** | REST APIs · Telegram · Web scraping · CDC concepts · Incremental loads |
| **Stream** | Apache Kafka (KRaft) · aiokafka · WebSockets · async Python |
| **Process** | Spark / PySpark · Spark on Kubernetes · Hadoop · Hive · Advanced SQL |
| **Store** | Delta Lake · Iceberg · MinIO · Parquet · PostgreSQL / PostGIS · BigQuery · Azure SQL · SQL Server · MongoDB |
| **Orchestrate** | Airflow · dbt · Docker · Kubernetes · Linux · CI/CD |
| **Serve** | FastAPI · Next.js dashboards · Power BI · LLM APIs |
| **AI & ML** | Gemini / OpenAI APIs · RAG (LangChain, FAISS) · Multi-agent systems (CrewAI) · YOLOv8-OBB · Arabic NLP |
| **Software & Web** | Next.js · React · TypeScript · Node.js / Express · Tailwind CSS · Socket.io · RBAC |
| **Automation** | n8n · Telegram bots · Scheduled workflows |

---

## 🚀 Featured Data Projects

### ⭐ Economic News & Market Disclosure Data Platform
> Saudi startup client · 2026 · Flagship

Event-driven pipeline of **6 containerized stages** over Kafka (KRaft) that turns raw economic news and market disclosures into reviewed, enriched content.
- **8 topics × 6 partitions**, dead-letter topic, manual offset commits
- Cost-ordered stages: deduplication and rule-based filtering run **before** LLM enrichment
- PostgreSQL claim-check storage; Telegram delivery behind an operator approval gate
- Deployed on OCI ARM instances

`Kafka (KRaft)` `aiokafka` `Python asyncio` `PostgreSQL` `Docker Compose` `LLM APIs`

### 🛰️ HUDUD — Geospatial Data Lakehouse & Visual Search
> Jan – Jun 2026

Bronze / Silver / Gold lakehouse with **YOLOv8-OBB inference running inside a distributed ELT job** on satellite imagery.

`Spark 3.5.3` `Kubernetes` `MinIO` `PostGIS` `YOLOv8-OBB` `FastAPI`

### 📈 Real-Time Market Data Streaming & Alerting
> Jan 2026

Asyncio queue pipeline with back-pressure, checkpointing and time-partitioned PostgreSQL tables, run as systemd services.

`Python asyncio` `asyncpg` `PostgreSQL` `FastAPI` `systemd`

### 📰 Al Jazeera Telegram News Analytics Pipeline
> Jul 2025

Twice-daily Airflow ingestion, LLM-based classification, BigQuery + dbt modeling, and a Next.js / FastAPI dashboard. Fully Dockerized.

`Airflow` `LLM APIs` `BigQuery` `dbt` `FastAPI` `Next.js` `Docker`

### 🚇 Cairo Transit Women-Safety Prioritization
> Oct 2026

Data platform covering **1,011 transit lines and 2,997 stations**, with a composite priority index combining risk, female ridership and report severity.

`Python` `Pandas` `Azure SQL` `Power BI`

### ▶️ Distributed YouTube Analytics Pipeline
> 2025

PySpark pipeline that processed **200K+ records** into a star schema on SQL Server with enforced referential integrity.

`PySpark` `SQL Server` `Dimensional Modeling`

---

## 🧩 Products & Web

| Project | What it is | Status |
|---|---|---|
| **[Marsad Al-Iqtisad](https://www.tahlilalathar.com/marsad)** | Arabic economic-news impact-analysis platform (Tahlil Alathar) | Live |
| **Smart-Lang (Save Them)** | AI vocabulary app — SM-2 spaced repetition, Gemini-generated content, Telegram review bot, admin analytics | Live |
| **[Version AVI](https://version-eg.com)** | Bilingual site for an event production company in Cairo & Riyadh | Live |
| **Fitra (فطرة)** | Arabic education platform — center/teacher and student apps (founder & product builder) | In development |
| **[Ink Guard](https://ink-guard.com)** | E-commerce store for ink & toner — retail and corporate accounts, payments, admin dashboard | Rebuild in progress |

➡️ Full case studies on my **[portfolio](https://portfolio-orpin-sigma-38.vercel.app/en)**.

---

## 💼 Experience

**Software Engineer — Tahlil Alathar** · Saudi Arabia (remote) · *Jul 2026 – Present*
- Building software for economic and financial data products; technical lead for Marsad Al-Iqtisad.

**Freelance Data & Software Engineer** · Remote · *Nov 2022 – Present*
- Delivered **20+** end-to-end data and backend projects for clients in Egypt and the Gulf, **100% on time**.
- Built Airflow, n8n and Python ingestion pipelines that cut manual operational work by **70%**.
- Containerized Linux services with health checks and alerting — **50% faster** deployments.
- Built event-driven notification pipelines serving **5,000+** monthly active users.

---

## 🎓 Education & Certifications

| Program / Certificate | Issuer · Dates |
|---|---|
| 🎖️ **Digilians — Big Data Track** | Egyptian Military Academy & MCIT · Feb – Jun 2026 |
| 🎓 **Postgraduate Diploma in Computer Science** | Cairo University, FGSSR · 2024 – 2026 |
| 🎓 **B.Sc. Business Administration** | Ain Shams University, Faculty of Commerce · 2020 – 2023 |
| 🔶 **Huawei HCIA-Big Data** | NTI & ETA |
| ☁️ **Huawei Cloud HCCDA — Big Data & Tech Essentials** | Huawei Cloud |
| 📊 **Associate Data Engineer in SQL** | DataCamp |
| 🤖 **Building LLM Applications with Prompt Engineering** | ITI & NVIDIA |

🏆 **Data Science Hackathon — Orange Digital Center Egypt (Oct 2022):** built two projects in 42 hours (NLP question-answering pipeline + global temperature analysis), graded **95%**.

---

## 🤝 Let's Work Together

Open to **Data Engineering** roles and freelance work on:
- 🔹 Streaming & batch pipelines (Kafka, Spark, Airflow, dbt)
- 🔹 Lakehouse design and data modeling
- 🔹 LLM-enriched data products and Arabic NLP
- 🔹 Dashboards and full-stack data apps

<div align="center">

[![Hire me on Upwork](https://img.shields.io/badge/Hire_me_on_Upwork-14A800?style=for-the-badge&logo=upwork&logoColor=white)](https://www.upwork.com/freelancers/~0158c5cf26ee12aca6)
[![Email](https://img.shields.io/badge/Send_an_Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:melhossiny645@gmail.com)

<br/>

![GitHub Streak](https://streak-stats.demolab.com/?user=MuhammadMagdy7&theme=dark&hide_border=true&background=0D1117&ring=C9A227&fire=C9A227&currStreakLabel=C9A227)

![Profile Views](https://komarev.com/ghpvc/?username=MuhammadMagdy7&color=7B1E2B&style=flat-square)

</div>
