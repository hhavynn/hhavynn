<div align="center">

[![Header](https://capsule-render.vercel.app/api?type=waving&color=0:7c3aed,50:6d28d9,100:4f46e5&height=210&section=header&text=Havyn%20Nguyen&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Software%20Engineer%20%7C%20Math-CS%20%40%20UC%20San%20Diego&descAlignY=56&descSize=17)](https://github.com/hhavynn)

[![Typing SVG](https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=18&pause=1200&color=7C3AED&center=true&vCenter=true&width=760&lines=SDE+Intern+%40+Amazon+Lab126+%7C+Fire+TV;Previously+%40+Kyocera+International+%26+AutomatiqGPT;Building+Fantasy+Intel+%26+data-driven+video+tools;VSA+Co-President+%7C+UC+San+Diego+%2727)](https://github.com/hhavynn)

![School](https://img.shields.io/badge/UC%20San%20Diego-Math--CS-1261A0?style=flat-square)
![Grad](https://img.shields.io/badge/Class%20of-2027-7c3aed?style=flat-square)
![Focus](https://img.shields.io/badge/Focus-Full--Stack%20%7C%20Backend%20%7C%20Data-4f46e5?style=flat-square)

[![Portfolio](https://img.shields.io/badge/Portfolio-7c3aed?style=for-the-badge&logo=githubpages&logoColor=white)](https://hhavynn.github.io)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-4f46e5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/havynnguyen)
[![Email](https://img.shields.io/badge/Email-6d28d9?style=for-the-badge&logo=gmail&logoColor=white)](mailto:havynnguyen9@gmail.com)

</div>

---

## 👋 About Me

I'm a **Mathematics–Computer Science student at UC San Diego** and a **Software Development Engineer Intern at Amazon Lab126**, working with the **Fire TV** team in Fall 2026.

Previously, I worked on **manufacturing traceability and scanner automation at Kyocera International** and **AI workflow infrastructure at AutomatiqGPT**. Outside of internships, I build full-stack products, analytics systems, and tools that solve problems I actually run into.

I'm also **Co-President of UCSD's Vietnamese Student Association (2026–27)**. I enjoy the intersection of engineering, product thinking, and building communities.

**Currently interested in:** software engineering opportunities for 2027, especially backend, full-stack, and data-intensive systems.

---

## 💼 Experience

### 🟠 Software Development Engineer Intern — Amazon Lab126
**Fire TV** · Sunnyvale, CA · **Sep 2026 – Dec 2026 (Current)**

- Engineered **ArgusLens**, a Python framework that automates **Perfetto** trace analysis on Fire TV, deciding whether app launch, UI scrolling, and video playback performance **regressed or only varied**, and pinpointing the cause in the trace.
- Developed app-agnostic **Perfetto SQL latency KPIs**, validated on the test app and the production Fire TV launcher, with checks that reject incomplete traces.
- Built a deterministic **attribution engine** that splits regression time across thread states, Binder IPC, lock contention, and GC, plus a **Strands agent on AWS Bedrock** that posts trace-backed root-cause reports to Jira.

### 🔵 Software Engineering Intern — Kyocera International
**Manufacturing Systems / MES Traceability** · San Diego, CA · **Jun 2026 – Sep 2026**

- Built a barcode scan capture pipeline for cleanroom manufacturing: **parse → validate → deduplicate → persist → audit**.
- Developed a hardware-independent scanner simulator and automated validation workflows, including **30,000+ stress-test runs** and **518 passing tests**.
- Worked with physical scanner integration, Django/DRF, Celery, Redis, SQL Server, Docker, Azure Blob Storage, and operational dashboards.

### 🟣 Full-Stack Software Engineering Intern — AutomatiqGPT
**AI Workflow SaaS** · San Diego, CA (Remote) · **Apr 2026 – Jun 2026**

- Developed features across an AI workflow platform's frontend, APIs, and backend service layers.
- Moved bot-description logic into a **Supabase-backed dynamic service** with caching and contributed to agentic workflow tooling.

---

## 🧩 Open Source

### [Taskdesk](https://github.com/taskdeskdev/taskdesk) — reminder scheduling fix
**TypeScript · node:test** · **Dec 2026**

- Found and fixed calendar bugs in Taskdesk's reminders: "in 1 month" from the 31st skipped a month, and "tomorrow" times landed an hour off or a day late on daylight saving nights.
- Added regression tests that run each case in its own time zone (Berlin, Los Angeles, Nuuk, Santiago, UTC), and reported a separate browser/server time zone mismatch for the maintainers.

**[Pull request →](https://github.com/taskdeskdev/taskdesk/pull/950)** · **[Issue #948 →](https://github.com/taskdeskdev/taskdesk/issues/948)** · **[Issue #949 →](https://github.com/taskdeskdev/taskdesk/issues/949)**

---

## 🚀 Featured Projects

### 🏈 [Fantasy Intel — Fantasy Football Analytics & Decision Support](https://github.com/hhavynn/fantasy)
**Next.js · React · TypeScript · FastAPI · Python · DuckDB · nflverse**

A full-stack fantasy football research platform built to go beyond box scores and surface the data behind decisions.

- Built **player research, matchup analysis, waiver intelligence, start/sit tools, trade evaluation and discovery**, and league analytics.
- Developed context-aware forecasting research around **usage, opportunity, injuries, teammates, and defensive matchups**.
- Added model evaluation workflows that compare recorded pregame projections against actual results and ESPN baselines, with explicit coverage and evidence thresholds.
- Designed a responsive dashboard with mobile navigation, searchable player data, and explainable recommendations.

**[Explore repository →](https://github.com/hhavynn/fantasy)**

### 🎬 [NFL Video Studio & Social Trend Engine](https://github.com/hhavynn/fantasy/tree/main/fantasy-intel/studio)
**Python · DuckDB · Kokoro TTS · Pillow · FFmpeg · Local LLMs**

A local-first content pipeline that turns football data and public sports conversations into short-form video concepts and rendered clips.

- Collects public social/news signals, groups related discussions, and scores trend momentum with an **explainable 0–100 ranking**.
- Generates **vertical, data-backed football Shorts** with narration, motion graphics, subtitles, and review artifacts.
- Uses **source-backed claim checks and automated quality gates** to catch unsupported statistics and presentation issues before release.
- Supports optional locally generated long-form scripts; rendering and publishing are separate steps.

**[Video studio →](https://github.com/hhavynn/fantasy/tree/main/fantasy-intel/studio)** · **[Trend engine →](https://github.com/hhavynn/fantasy/tree/main/fantasy-intel/social)**

### 🏛️ [VSA Website — UCSD Student Organization Platform](https://github.com/hhavynn/vsa-website)
**React · TypeScript · Tailwind CSS · Supabase · PostgreSQL · Vercel**

A production website and administration platform supporting **UCSD VSA's 600+ member community**.

- Built public experiences for **events, galleries, House competitions, ACE, historical archives, and points lookups**.
- Developed admin workflows for **content publishing, applications, member records, attendance imports, and analytics**.
- Integrated **Ask VSA**, a Gemini-backed assistant grounded in admin-curated knowledge, with feedback workflows.
- Implemented database access controls using **PostgreSQL row-level security**, plus testing and deployment automation.

**[Repository →](https://github.com/hhavynn/vsa-website)** · **[Live site →](https://vsa-website-psi.vercel.app)**

### 🍵 [Matcha Scout — Personalized Matcha Discovery](https://github.com/hhavynn/matcha-scout)
**Next.js · React · TypeScript · FastAPI · Python · PostgreSQL · Vercel**

A matcha discovery app that maps review text to taste dimensions and produces explainable recommendations.

- Built a **five-dimension preference quiz** and transparent drink-ranking system with match explanations.
- Designed review parsing with an **optional Gemini structured-output mode** and a safe mock-mode default.
- Built cafe/drink/review data models, curation workflows, and San Diego / Orange County browsing.
- Developed a serverless web/API architecture and local Docker-based development workflows.

**[Repository →](https://github.com/hhavynn/matcha-scout)** · **[Live app →](https://matcha-scout.vercel.app)**

### 🎙️ [Triton Fetch — UCSD Lecture Downloader](https://github.com/hhavynn/ucsd-podcast-downloader)
**JavaScript · Chrome Extension APIs**

A browser extension that helps UCSD students save lecture recordings for offline study.

**[Repository →](https://github.com/hhavynn/ucsd-podcast-downloader)**

---

## 🛠️ Tech Stack

<div align="center">

**Languages**

![Languages](https://skillicons.dev/icons?i=python,typescript,javascript,java,cpp,html,css&theme=dark)

**Frontend & Backend**

![Frameworks](https://skillicons.dev/icons?i=react,nextjs,tailwind,fastapi,django,nodejs&theme=dark)

**Data & Infrastructure**

![Infrastructure](https://skillicons.dev/icons?i=postgres,redis,docker,aws,azure,vercel,git,github&theme=dark)

</div>

| Area | Tools & Technologies |
|:--|:--|
| **Core languages** | Python, TypeScript, JavaScript, Java, C++, SQL |
| **Web & APIs** | React, Next.js, FastAPI, Django REST Framework, Tailwind CSS, Node.js |
| **Data** | PostgreSQL, Supabase, DuckDB, Microsoft SQL Server, DynamoDB, Redis |
| **Cloud / DevOps** | AWS, Azure, Docker, Vercel, GitHub Actions, Terraform, Kubernetes (local workflows) |
| **AI / Analytics** | LLM integrations, recommendation systems, statistical modeling, data pipelines, automated evaluation |

---

## 🌱 Beyond the Code

- **VSA Co-President (2026–27)** — leading a UCSD student organization and building its digital infrastructure.
- **ACM AI Social Lead** — helping organize technical and community events.
- **UC San Diego Provost Honors** — Fall 2023, Winter 2024, Winter 2025.
- **Currently building:** Fantasy Intel, data-backed sports media tooling, and experimental game systems.

---

## 📊 GitHub Activity

<div align="center">

<img height="170" alt="Havyn's GitHub statistics" src="https://github-readme-stats.vercel.app/api?username=hhavynn&show_icons=true&theme=midnight-purple&hide_border=true&bg_color=0D1117&title_color=7c3aed&icon_color=a78bfa&text_color=c9d1d9" />
<img height="170" alt="Havyn's most used GitHub languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=hhavynn&layout=compact&theme=midnight-purple&hide_border=true&bg_color=0D1117&title_color=7c3aed&text_color=c9d1d9&langs_count=8" />

</div>

---

<div align="center">

**Let's build something useful.**

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-4f46e5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/havynnguyen)

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:4f46e5,50:6d28d9,100:7c3aed&height=100&section=footer)

</div>
