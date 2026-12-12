# Khoa Nguyen (Daniel)

**Full Stack Developer (.NET, React, AWS)** at **FPT Software** (Cox Automotive Program - C99)·

Building scalable full-stack web applications, high-throughput serverless pipelines, and AI-assisted developer workflows. Focused on **data-intensive systems, cloud architecture, and applied AI engineering**.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/khoa-nguyen-ly/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:daniel.ld.nguyen@gmail.com)

---

## Enterprise Engineering Highlights *(Private Repositories)*

Production engineering work on the **Cox Automotive (CMS – Advertising & Marketing)** program at **FPT Software**:

- **Serverless Event Ingestion:** Designed a core FullPath-to-Cox **AWS Lambda** event-ingestion pipeline processing up to **39.6M records/month**.
- **Backend Optimization & Observability:** Engineered dealer-grouped SMS batching (chunks of up to 50 IDs), cutting outbound retrieval calls by **26.8%+** across 1.4M weekly records (**~57%** during peak 30-minute bursts); instrumented **OpenTelemetry**, **New Relic**, and **Pendo** telemetry handling **12,000 records/minute** peak loads.
- **Web Architecture & Refactoring:** Architected .NET backend endpoints and React UI features for VinSolutions vehicle/lease search (delivered for NADA 2026) and led a core refactoring initiative removing **~2,900 net lines** of redundant code.
- **AI-Assisted Engineering:** Introduced shared team AI workflows for spec-driven development, log triage, and automated PR reviews.

---

## Featured Open-Source Projects

### [elearning-platform-dotnet](https://github.com/JesseCN1024/elearning-platform-dotnet)
*Full-stack learning management platform built with .NET 9 Clean Architecture (`ASP.NET Core Web API` + `ASP.NET Core MVC`).*
- **Architecture & Scope:** 4-layer Clean Architecture (`Domain`, `Application`, `Infrastructure`, `WebAPI`) exposing **17 REST API controllers** and **75 HTTP endpoint actions**, paired with a **16-controller** MVC web app (learner portal + admin dashboard).
- **Quality & Performance:** **740 passing unit tests** (**89.2% line coverage**, 80.6% branch coverage) using xUnit, Moq, and FluentAssertions; hybrid L1/L2 caching via **FusionCache + Redis**, **JWT + Refresh Tokens**, **FluentValidation**, **Serilog**, **Cloudinary**, and **Docker Compose**.

### [DeepRead](https://github.com/JesseCN1024/DeepRead)
*Cross-platform AI reading companion turning dense books into an interactive 4-level progressive reading path.*
- **AI Pipeline:** Powered by **Google Gemini (`gemini-2.0-flash`)** with structured JSON prompting, retry/backoff handling, and typed error classification for personalized recommendations, lazy-loaded **TOC → Parts → Chapters → Key Points → Markdown Deep-Dives**, and a bounded 10-message contextual book chat.
- **Mobile Engineering:** Built with **React Native (Expo Router)**, **TypeScript**, **Redux Toolkit / RTK Query** (Open Library paginated cache merging), **NativeWind**, reading streak tracking, BYOK `AsyncStorage` key management, and **English / Vietnamese** localization (`i18next`).

### Earlier Projects
- **[DeploymentBookingSystemV3](https://github.com/JesseCN1024/DeploymentBookingSystemV3)** — Full-stack booking and deployment management web application.
- **[MiniMarket3](https://github.com/Team-DVGs/MiniMarket3)** — Retail and mini-market management system built in a student engineering team.

---

## Tech Stack

**Backend & Languages**  
![C#](https://img.shields.io/badge/C%23-239120?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET_9-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Frontend & Mobile**  
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=flat-square&logo=expo&logoColor=white)
![Redux Toolkit](https://img.shields.io/badge/Redux_Toolkit-764ABC?style=flat-square&logo=redux&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

**Cloud, Data & Observability**  
![AWS](https://img.shields.io/badge/AWS-CDK_|_Lambda_|_SQS/SNS_|_DynamoDB-232F3E?style=flat-square)
![SQL Server](https://img.shields.io/badge/SQL_Server-CC2927?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white)
![New Relic](https://img.shields.io/badge/New_Relic-008C99?style=flat-square&logo=newrelic&logoColor=white)

---

## Certifications

- **GitHub Copilot Certification** (`GH-300`)
- **Microsoft Certified: AI Business Professional** (`AB-730`)
- **Microsoft Certified: AI Transformation Leader** (`AB-731`)
