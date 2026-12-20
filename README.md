<div align="center">

# VARUN SUNDAR

### AI/ML  |  Agentic AI  |  RAG  |  Software Engineering

![Role](https://img.shields.io/badge/AI%2FML_%26_SOFTWARE_ENGINEER-VARUN_SUNDAR-7C3AED?style=for-the-badge&labelColor=0EA5E9)

[![LinkedIn](https://img.shields.io/badge/LINKEDIN-VARUN_SUNDAR-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=4B5563)](https://www.linkedin.com/in/varun-sundar-943a06341)
[![Medium](https://img.shields.io/badge/MEDIUM-READ_MY_BLOGS-12100E?style=for-the-badge&logo=medium&logoColor=white&labelColor=4B5563)](https://medium.com/@varunavm24)
[![Email](https://img.shields.io/badge/EMAIL-CONTACT-EA4335?style=for-the-badge&logo=gmail&logoColor=white&labelColor=4B5563)](mailto:varunavm24@gmail.com)
[![Location](https://img.shields.io/badge/LOCATION-CHENNAI,_INDIA-FF4081?style=for-the-badge&logo=googlemaps&logoColor=white&labelColor=4B5563)](https://www.google.com/maps/place/Chennai)

![Internships](https://img.shields.io/badge/INTERNSHIPS-2-00B8D4?style=for-the-badge&labelColor=4B5563)
![Articles](https://img.shields.io/badge/MEDIUM_ARTICLES-3-12100E?style=for-the-badge&labelColor=4B5563)
![Status](https://img.shields.io/badge/STATUS-OPEN_TO_INTERNSHIPS_%26_FULL--TIME-00C853?style=for-the-badge&labelColor=4B5563)

</div>

---

## 👋 About Me

I'm a final-year **Computing & Data Science** student who shipped **two LLM/RAG products** during an AI/ML internship at a FinTech product company, both approved for organisation-wide hosting. I build **LLM, RAG and agentic AI tools** that go beyond prototypes, with a focus on reliable, production-ready software.

I pair hands-on engineering (**Python, FastAPI, Azure**) and data analysis with product thinking: understand the user's problem, build the solution, and iterate. I also write short build logs on Medium about my projects.

| | |
|---|---|
| 🔭 **Exploring** | Multi-agent systems, MCP, RAG and AI guardrails |
| 🎯 **Open to** | A 6-month **AI/ML or Software Engineering internship** from **January 2027**, and **full-time roles** from **June 2027** |
| 📍 **Based in** | Chennai, India, and flexible to work from different locations |
| ✍️ **Writing** | Project overviews and build logs on [Medium](https://medium.com/@varunavm24) |
| 💡 **Principle** | Clean, dependable software that real users can trust |

---

## 📈 At a Glance

| 💼 Internships | 🚢 AI tools approved for org-wide hosting | 🗺️ Indian states in my Tableau dashboards | 🤖 Agents in my BI capstone | ✍️ Medium write-ups | 🎓 Agentic AI certification |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **2** | **2** | **6** | **3** | **3** | **7 weeks** |

---

## 🧭 How I Build

Every project follows the same loop: **understand the user's problem, build the solution end to end, and iterate on reliability.**

| 🔎 Principle | 🛠️ Where I've applied it |
|-------------|--------------------------|
| **Keep numbers trustworthy** | In my BI Agent, anomalies are detected statistically in code and the LLM only writes the narrative, so every reported figure stays accurate |
| **Make LLM output dependable** | Resolved LLM-output vs. Pydantic schema-validation failures at Volante so reports stayed reliable for end users |
| **Remove sources of error** | Eliminated participant misidentification in ConvoIQ by injecting a verified roster |
| **Control cost** | Added a noise-compression step that cut token cost on long meeting transcripts |
| **Secure by default** | Built Microsoft SSO into the CI/CD analyser frontend and Google SSO (OAuth 2.0) into the BI dashboard |

---

## 💼 Experience

### 🤖 AI/ML Intern · Volante Technologies
**Chennai · Jun 2026 – Jul 2026** · *Cloud-native payments platform (FinTech product MNC) · AI/ML Value Stream*

Built **two internal AI products end-to-end** (UI, FastAPI backend and RAG pipeline) for engineering and hiring teams. **Both were approved for organisation-wide hosting.**

<table>
<tr>
<td width="50%" valign="top">

#### ⚙️ AI-Assisted CI/CD Build Failure Analyser
*For engineering teams*
- Auto-triggers on **Azure DevOps** build failures
- Returns a structured **root-cause report**: failure type, owning team and suggested fix
- Cross-references past incidents using **Azure OpenAI (GPT-4.1)** and a **vector store**
- Built the **Microsoft SSO-secured frontend** and the **FastAPI layer** that sends build logs to the backend and renders the report

</td>
<td width="50%" valign="top">

#### 🎙️ ConvoIQ: AI Meeting Summariser
*For engineering and hiring teams*
- Turns **Teams, Zoom and Google Meet** transcripts into meeting-type-aware summaries
- Built the **transcript parser** and **pipeline orchestrator**: format detection, noise compression, LLM analysis and **Azure AI Search** ingestion
- Noise compression **cut token cost** on long transcripts
- Extended it into a **guided multi-round interview workflow** for the hiring team, with competency scoring, red-flag detection and anti-bias rules
- Eliminated participant misidentification by injecting a **verified roster**

</td>
</tr>
</table>

**🛡️ Reliability:** resolved **LLM-output vs. Pydantic schema-validation failures**, making reports dependable for end users.

<details>
<summary><b>🗺️ See how the two tools work</b></summary>

**CI/CD Build Failure Analyser**

```mermaid
flowchart LR
    A["Azure DevOps<br/>build failure"] --> B["FastAPI layer<br/>sends build logs"]
    B --> C["Backend<br/>Azure OpenAI GPT-4.1<br/>and vector store"]
    C --> D["Root-cause report<br/>failure type, owning team, fix"]
    D --> E["SSO-secured frontend"]
```

**ConvoIQ pipeline**

```mermaid
flowchart LR
    A["Teams, Zoom or<br/>Google Meet transcript"] --> B["Format detection"]
    B --> C["Noise compression"]
    C --> D["LLM analysis"]
    D --> E["Azure AI Search<br/>ingestion"]
```

</details>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?style=flat-square&logo=azuredevops&logoColor=white)
![Azure AI Search](https://img.shields.io/badge/Azure_AI_Search-0078D4?style=flat-square)
![RAG](https://img.shields.io/badge/RAG-00897B?style=flat-square)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)

---

### 📊 Data Analyst Intern · The Ramco Cements Limited
**Chennai · Jun 2025 – Jul 2025** · *IT Department*

- Built **Tableau dashboards** on plant-wise dispatch, transport performance and demand patterns across **6 Indian states** to support operational decisions
- Designed and launched a **responsive AI-powered website** using Lovable AI to improve user engagement
- This internship grounded me in data analysis and in presenting insights clearly

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![Lovable AI](https://img.shields.io/badge/Lovable_AI-E91E63?style=flat-square)

---

## 🚀 Featured Projects

| 💎 Project | 🎯 Focus | ⚙️ Tech | 🔗 Links |
|-----------|----------|--------|---------|
| 🧠 **Business Intelligence Agent** | Multi-agent pipeline: sales CSV to weekly report | Python, Streamlit, Gemini | [Code](https://github.com/varun2725/business-intelligence-agent-project) · [Blog](https://medium.com/@varunavm24/building-an-ai-powered-business-intelligence-agent-f25d19b8a1e5) |
| ⚙️ **CI/CD Build Failure Analyser** | Root-cause reports for failed builds | FastAPI, Azure OpenAI, Azure DevOps | *Internal (Volante)* |
| 🎙️ **ConvoIQ** | AI meeting summariser and interview workflow | FastAPI, Azure AI Search, LLMs | *Internal (Volante)* |
| 💼 **Nexus Career** | Responsive opportunity portal | React, TypeScript | [Blog](https://medium.com/@varunavm24/building-a-responsive-opportunity-portal-with-react-and-typescript-a-final-year-frontend-journey-b3fe0f11da60) |
| 🛒 **Superstore Data Pipeline** | ETL pipeline for raw sales data | Python, ETL | [Blog](https://medium.com/@varunavm24/project-overview-the-superstore-data-pipeline-varun-eadaa8ce154e) |
| 🗺️ **Logistics Route Performance Dashboard** | Routes with frequent delays and high costs | Tableau, GIS | *Dashboard project* |
| 🎬 **Cinemaflix** | Netflix-inspired streaming site | Lovable AI | [Code](https://github.com/varun2725/cinemaflix) |
| 📐 **Applied Statistics** | Course coding practice and projects | Python | [Code](https://github.com/varun2725/Applied-Statistics) |

### 🧠 Business Intelligence Agent
**Capstone, Joinloop · Apr 2026** · [GitHub](https://github.com/varun2725/business-intelligence-agent-project) · [📖 Read the blog](https://medium.com/@varunavm24/building-an-ai-powered-business-intelligence-agent-f25d19b8a1e5)

A 3-agent pipeline that turns a sales CSV into a plain-English weekly report and dashboard.

- 🤖 **Data Fetcher Agent:** retrieves and processes business data from CSV files
- 🔍 **Insight Analyser Agent:** identifies revenue trends, anomalies and significant changes
- 📝 **Report Writer Agent:** converts the findings into structured reports with summaries, key observations and recommendations
- 📐 **Accurate by design:** anomalies are detected statistically in code and the LLM only writes the narrative, so every reported figure stays accurate
- 📊 **Streamlit dashboard** with charts, Google SSO (OAuth 2.0), live and mock LLM modes, and PDF export
- 🔎 **Tested on sample sales data,** where it flagged a 57% revenue drop and a 119% rise against the daily average, plus a 14% week-over-week decline

<details>
<summary><b>🗺️ See the architecture</b></summary>

```mermaid
flowchart LR
    A["Sales CSV"] --> B["Data Fetcher Agent"]
    B --> C["Insight Analyser Agent<br/>statistical anomaly detection in code"]
    C --> D["Report Writer Agent<br/>LLM writes the narrative only"]
    D --> E["Weekly report"]
    D --> F["Streamlit dashboard<br/>Google SSO and PDF export"]
```

</details>

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white)
![Agentic AI](https://img.shields.io/badge/Agentic_AI-FF6F00?style=flat-square)

### 💼 Nexus Career
**Final-year Software Engineering project** · [📖 Read the blog](https://medium.com/@varunavm24/building-a-responsive-opportunity-portal-with-react-and-typescript-a-final-year-frontend-journey-b3fe0f11da60)

A responsive opportunity portal, where I led the frontend.

![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

### 🛒 Superstore Data Pipeline
[📖 Read the blog](https://medium.com/@varunavm24/project-overview-the-superstore-data-pipeline-varun-eadaa8ce154e)

A complete ETL (Extract, Transform, Load) pipeline that takes raw sales data and processes it into usable insights.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![ETL](https://img.shields.io/badge/ETL-00897B?style=flat-square)

### 🗺️ Logistics Route Performance Dashboard
A map-based dashboard that highlights routes with frequent delays and high costs, analysed by distance, traffic and reliability.

![Tableau](https://img.shields.io/badge/Tableau-E97627?style=flat-square&logo=tableau&logoColor=white)
![GIS](https://img.shields.io/badge/GIS-2E7D32?style=flat-square)

### 🎬 Cinemaflix
[GitHub](https://github.com/varun2725/cinemaflix)

A Netflix-inspired movie streaming site built with Lovable AI.

![Lovable AI](https://img.shields.io/badge/Lovable_AI-E91E63?style=flat-square)

### 📐 Applied Statistics
[GitHub](https://github.com/varun2725/Applied-Statistics)

Coding practice and project work for my statistics course.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

---

## ✍️ Blog: Project Overviews on Medium

<div align="center">

[![Follow on Medium](https://img.shields.io/badge/Follow_me_on_Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@varunavm24)

</div>

| 📖 Article | 💬 What it covers |
|-----------|-------------------|
| [**Building an AI-Powered Business Intelligence Agent**](https://medium.com/@varunavm24/building-an-ai-powered-business-intelligence-agent-f25d19b8a1e5) | How I built a multi-agent AI system to turn raw business data into actionable insights and automated reports |
| [**Building a Responsive Opportunity Portal with React and TypeScript**](https://medium.com/@varunavm24/building-a-responsive-opportunity-portal-with-react-and-typescript-a-final-year-frontend-journey-b3fe0f11da60) | My frontend journey on Nexus Career, a final-year Software Engineering project |
| [**Project Overview: The Superstore Data Pipeline**](https://medium.com/@varunavm24/project-overview-the-superstore-data-pipeline-varun-eadaa8ce154e) | Building a complete ETL pipeline that takes raw sales data and processes it |

---

## 🛠️ Tech Stack

**🤖 AI & Product Building**

![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI_GPT--4.1-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=for-the-badge&logo=googlegemini&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-00897B?style=for-the-badge)
![Agentic AI](https://img.shields.io/badge/Agentic_AI-FF6F00?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP-455A64?style=for-the-badge)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-8E24AA?style=for-the-badge)
![Guardrails](https://img.shields.io/badge/Guardrails-C62828?style=for-the-badge)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

**⚙️ Engineering**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-5C6BC0?style=for-the-badge)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Azure_Kubernetes_Service-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Azure AI Search](https://img.shields.io/badge/Azure_AI_Search-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=for-the-badge&logo=pydantic&logoColor=white)
![SSO](https://img.shields.io/badge/Microsoft_%26_Google_SSO-546E7A?style=for-the-badge)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)

**📊 Data & Analytics**

![SQL](https://img.shields.io/badge/SQL_(PostgreSQL_%26_MySQL)-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Tableau](https://img.shields.io/badge/Tableau-E97627?style=for-the-badge&logo=tableau&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

## 🎓 Education

**B.Tech, Computing & Data Science** · Chennai · Aug 2023 – May 2027 *(Expected)*

**Coursework:** Agentic AI · Machine Learning · NLP · Statistics · Data Structures · DBMS

---

## 🏅 Certification

🎖️ **Building AI Agents that Ship to Production**, Joinloop x Topmate · Sept – Oct 2026

A 7-week program covering agentic and multi-agent systems, MCP, RAG, guardrails and deployment.
**Credential ID:** JL-C3-2026-023 · [View credential](https://joinloop.co.in/certificate/JL-C3-2026-023)

---

## 📫 Let's Connect

I'm looking for an **AI/ML or Software Engineering internship from January 2027** and **full-time roles from June 2027**. If you're building reliable, production-facing software, I'd love to talk. I'm happy to share code samples or walk you through my projects.

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/varun-sundar-943a06341)
[![Medium](https://img.shields.io/badge/Medium-12100E?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@varunavm24)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:varunavm24@gmail.com)

</div>
