<!-- Animated wave banner -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:7C3AED,50:4F46E5,100:0EA5E9&height=200&section=header&text=Suraj%20Bhan&fontSize=60&fontColor=ffffff&fontAlignY=36&desc=Full-Stack%20%E2%80%A2%20Backend%20%E2%80%A2%20AI%20Systems%20%E2%80%A2%20Low-Latency%20C%2B%2B&descAlignY=58&descSize=18&animation=fadeIn" width="100%" alt="Suraj Bhan">
</p>

<!-- Typing animation -->
<p align="center">
  <a href="https://www.oahelper.in">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=900&color=A78BFA&center=true&vCenter=true&width=720&lines=Building+OA+Helper+%E2%80%94+placement+prep+for+students;Payments%2C+online+judge%2C+data+pipelines+on+AWS;LLM+apps+with+multi-provider+fallbacks;C%2B%2B20+order+books+and+matching+engines;1000%2B+DSA+problems+solved" alt="Typing intro">
  </a>
</p>

<p align="center">
  <a href="https://www.oahelper.in"><img src="https://img.shields.io/badge/OA%20Helper-oahelper.in-7C3AED?style=for-the-badge&logo=googlechrome&logoColor=white" alt="OA Helper"></a>
  <a href="https://www.linkedin.com/in/suraj-bhan-b8402b283"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="mailto:surajbhanjani@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <img src="https://komarev.com/ghpvc/?username=surajbhanjani&label=Profile%20views&color=7C3AED&style=for-the-badge" alt="Profile views">
</p>

---

## 🧑‍💻 About me

<table>
<tr>
<td width="55%" valign="top">

```ts
const suraj = {
  education: "B.Tech CSE @ IIIT Nagpur (2023 – 2027)",
  workingAt: "OA Helper — oahelper.in",
  focus:     ["Backend", "Distributed systems", "AI infra"],
  shipping:  ["Payments", "Online judge", "AWS jobs", "LLM features"],
  sideQuests:["C++ matching engines", "Quant trading"],
  dsa:       "1000+ problems solved",
  askMeAbout:["FastAPI", "Postgres", "Next.js", "System design"],
};
```

</td>
<td width="45%" valign="top">

- 🏗️ I build **end-to-end features in production**: schema, APIs, jobs, emails, payments and the UI on top.
- ⚙️ I care about **systems that hold up under real traffic**: batching, caching, retries, abuse prevention.
- 🤖 I build **LLM features** with multi-provider setups, fallbacks and streaming.
- 📈 On the side: **C++ order books** and quant strategies.

</td>
</tr>
</table>

<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,python,ts,js,java,nextjs,react,nodejs,fastapi,postgres,supabase,mongodb,redis,aws,docker,kubernetes,terraform,githubactions,vercel,tailwind&perline=10" alt="Tech I use">
</p>

---

## 💼 Experience

### Engineer · [OA Helper](https://www.oahelper.in) · 2026 – present
*A placement-prep platform where students practise real Online Assessment (OA) questions from companies, run code against hidden tests and track upcoming OAs.*

**Stack:** Next.js 16 · React 19 · FastAPI · Supabase (PostgreSQL) · AWS (ECS, ALB, Lambda, EC2, S3, SES, CloudWatch) · Terraform · Docker · Razorpay · Vercel

**30+ merged PRs** across the product. Highlights:

- **Payments & subscriptions:** Premium plan queueing (new plans start when current ones end, upgrades replace the credited plan), per-user renewal reminders with **SES fallback** so no email is lost, Razorpay checkout codes, refer-and-earn and a coin-based **OA Store**.
- **Online judge:** Run/Submit flow against the AWS code-runner. Hidden-suite output stays hidden, students can rerun a large failed case, and every run and submit is counted.
- **Data & question quality:** duplicate-question detection and redirects, similar questions tagged by company, real acceptance rates, MCQ rendering and scoring, and company-logo matching via Brandfetch.
- **Scale & reliability:** lightweight activity and user-journey tracking (sampled reads, cached sessions, **bulk-batched request logs**, 7-day retention) and IST-aware tracking views.
- **Trust & safety:** one account per mailbox (blocks `+alias` and case-variant signup farming), one account per college email, hashed real-client-IP device sessions, and referral-abuse handling.
- **Growth & community:** Campus CEO and Primary Contributor programs (jobs running on AWS, weekly digests), college **OA day-before alerts**, one-click Yes/No answers inside OA emails, and a contributions page with helpful votes.
- **Live events:** built *OA Helper Cup* (team coding event), Navratri and Diwali events end to end: lobbies, challenge maps, registration emails and draws.
- **AI Helper:** moved the in-editor AI assistant to a new model with an automatic fallback.

---

## 🚀 Featured projects

| Project | What it is | Stack |
| --- | --- | --- |
| [**Ollive**](https://github.com/surajbhanjani/OLLIVE) | LLM observability platform. Logs and evaluates calls across Claude, GPT and Gemini behind one provider layer, with event-driven ingestion, PII redaction and real-time streaming. Deploys on Kubernetes. | FastAPI · PostgreSQL · Docker · K8s · Next.js |
| [**Low-latency trading engine**](https://github.com/surajbhanjani/low-latency-trading-engine) | C++20 exchange simulator: deterministic limit order book, price-time matching, risk checks, event replay and benchmarks. | C++20 · CMake · GoogleTest |
| [**PrimeMail**](https://github.com/surajbhanjani/primemail-email-platform-main) | AI email client with summaries, smart replies and scheduled sends. Includes JWT auth, role-based access and rate limiting. | Node.js · React · MongoDB · Gemini |
| [**OutfitAI**](https://github.com/surajbhanjani/OUTFIT-AI) | Mobile wardrobe assistant that suggests outfits by occasion and weather. | React Native · Node.js · MongoDB · Cloudinary |
| [**IMC Prosperity 2026**](https://github.com/surajbhanjani/IMC-PROSPERITY-2026) | My strategies for IMC's algorithmic trading competition (reached Round 2). | Python |

**Open source:** contributor to [optics-framework](https://github.com/mozarkai/optics-framework), a cross-platform test automation framework ([my merged PRs](https://github.com/mozarkai/optics-framework/pulls?q=is%3Apr+author%3Asurajbhanjani+is%3Amerged)).

---

## 🏆 Achievements

- 🥈 **National Semifinalist**, GrabHack 2025
- 🏁 **Finalist**, Paytm Hackathon 2026
- 🤖 **Finalist**, Algorithmia ML Challenge, IIIT Nagpur
- 📈 **Round 2**, IMC Prosperity algorithmic trading competition
- 🛒 **Round 2**, Flipkart Gridlock · **Qualified**, Flipkart Grid 7.0 and 8.0
- 💼 **Round 2**, EY Hiring Challenge
- 💻 **1000+** DSA / competitive programming problems solved

---

## 🛠️ Tech stack

**Languages**<br>
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)

**Backend & APIs**<br>
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![Razorpay](https://img.shields.io/badge/Razorpay-0C2451?style=flat-square&logo=razorpay&logoColor=white)

**Databases**<br>
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Frontend & mobile**<br>
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Radix UI](https://img.shields.io/badge/Radix%20UI-161618?style=flat-square&logo=radixui&logoColor=white)
![Framer Motion](https://img.shields.io/badge/Framer%20Motion-0055FF?style=flat-square&logo=framer&logoColor=white)
![GSAP](https://img.shields.io/badge/GSAP-88CE02?style=flat-square&logo=greensock&logoColor=black)
![Three.js](https://img.shields.io/badge/Three.js-000000?style=flat-square&logo=threedotjs&logoColor=white)
![Monaco Editor](https://img.shields.io/badge/Monaco%20Editor-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)

**Cloud & DevOps**<br>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![ECS](https://img.shields.io/badge/ECS-FF9900?style=flat-square&logo=amazonecs&logoColor=white)
![Lambda](https://img.shields.io/badge/Lambda-FF9900?style=flat-square&logo=awslambda&logoColor=white)
![EC2](https://img.shields.io/badge/EC2-FF9900?style=flat-square&logo=amazonec2&logoColor=white)
![S3](https://img.shields.io/badge/S3-569A31?style=flat-square&logo=amazons3&logoColor=white)
![SES](https://img.shields.io/badge/SES-DD344C?style=flat-square&logo=amazonsimpleemailservice&logoColor=white)
![CloudWatch](https://img.shields.io/badge/CloudWatch-FF4F8B?style=flat-square&logo=amazoncloudwatch&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?style=flat-square&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

**AI / LLM**<br>
![Claude](https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=anthropic&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![DeepSeek](https://img.shields.io/badge/DeepSeek-4D6BFE?style=flat-square&logoColor=white)

**Testing & tools**<br>
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)
![GoogleTest](https://img.shields.io/badge/GoogleTest-4285F4?style=flat-square&logo=google&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## 📊 GitHub stats

<!-- Generated daily by .github/workflows/metrics.yml (lowlighter/metrics), so it never hits a rate-limited public server -->
<p align="center">
  <img src="https://raw.githubusercontent.com/surajbhanjani/surajbhanjani/output/metrics.overview.svg" alt="GitHub overview" width="100%">
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=surajbhanjani&theme=tokyonight&hide_border=true&background=0D1117&ring=7C3AED&fire=A78BFA&currStreakLabel=A78BFA" alt="GitHub streak">
</p>

<details>
<summary><b>🗣️ Languages I write most (click to expand)</b></summary>
<br>
<p align="center">
  <img src="https://raw.githubusercontent.com/surajbhanjani/surajbhanjani/output/metrics.languages.svg" alt="Languages" width="100%">
</p>
</details>

<details>
<summary><b>🏅 Achievements & coding habits (click to expand)</b></summary>
<br>
<p align="center">
  <img src="https://raw.githubusercontent.com/surajbhanjani/surajbhanjani/output/metrics.achievements.svg" alt="Achievements and habits" width="100%">
</p>
</details>

<!-- Snake eats your contribution grid; generated by .github/workflows/snake.yml -->
<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/surajbhanjani/surajbhanjani/snake/github-snake-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/surajbhanjani/surajbhanjani/snake/github-snake.svg">
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/surajbhanjani/surajbhanjani/snake/github-snake-dark.svg">
  </picture>
</p>

---

<p align="center">
  <b>Open to backend, platform and AI-infra roles and collaborations.</b><br>
  Email or LinkedIn works best. Let's build something real. 🚀
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0EA5E9,50:4F46E5,100:7C3AED&height=120&section=footer" width="100%" alt="">
</p>
