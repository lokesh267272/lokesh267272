<div align="center">
  <a href="https://no-typing.vercel.app">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
      <img alt="Lokesh Sunkara — AI Product & Full-Stack Systems Engineer" src="./assets/hero-dark.svg" width="100%" />
    </picture>
  </a>

  <br />

  <p>
    <a href="https://no-typing.vercel.app"><img src="https://img.shields.io/badge/NO_TYPING-VOICE_AI-FAA72A?style=flat-square&labelColor=171512" alt="No Typing Live Product" /></a>&nbsp;&nbsp;<a href="mailto:sunkaralokesh0@gmail.com"><img src="https://img.shields.io/badge/CONTACT-sunkaralokesh0%40gmail.com-F5F1E8?style=flat-square&labelColor=171512" alt="Email Lokesh Sunkara" /></a>&nbsp;&nbsp;<a href="https://www.upwork.com/freelancers/~0127427cc8ca306edf"><img src="https://img.shields.io/badge/UPWORK-AVAILABLE_FOR_BUILDS-30D158?style=flat-square&labelColor=171512" alt="Upwork Profile" /></a>
  </p>
</div>

---

### Engineering Focus

I am an **AI Engineer at Lux Hospitals** (Hyderabad) and the creator of **[No Typing](https://no-typing.vercel.app)**—specializing in **real-time voice & LLM products**, **Next.js and React apps on PostgreSQL (`RLS`) with AWS and Supabase**, and **AI automation with validation checks and human review** across **Python, TypeScript, Kotlin, and NativeAOT C#**.

- **Real-Time Voice & Cross-Platform Runtimes:** Built **[No Typing](https://no-typing.vercel.app)** across Windows (`Electron 44` + `React 19` + `NativeAOT C#` Win32 hook over a zero-buffered `fd 3` pipe) and Android (`Kotlin`, `Jetpack Compose`, `Target SDK 37`, `Keystore AES-256-GCM`), backed by **3,000+ automated tests passing in CI**. The first Windows version (Python) measured **192 ms median** (`296 ms` p90) from key release to paste over 45 dictations with LLM polish off.
- **Hospital AI, Cited RAG & Internal Apps:** Built **AskLux** (`Next.js 16` + `TypeScript` + `AWS PostgreSQL (pgvector)` + `Cartesia Voice` SOP RAG in English, Telugu & Hindi with mandatory chunk citations and an `/admin` flagged-answer review queue) and led **LuxFlow** (**231 of 305 commits**, mobile-first hospital task management PWA in `React 19` + `Vite` with Supabase `RLS`, WhatsApp OTP, Realtime, and `Playwright` E2E tests).
- **Guarded Automation Pipelines:** Built the first version of a PageSpeed auditing workflow that opens guarded GitHub repair PRs and never merges them itself (`website-quality-automation`), co-developed `Claude`/`Gemini` pipelines that save Sanity CMS drafts for human review, and built Google Ads and Google Business Profile automation with validation checks.

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/systems-blueprint-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/systems-blueprint-light.svg" />
    <img alt="Three Engineering Lanes Architecture Blueprint" src="./assets/systems-blueprint-dark.svg" width="100%" />
  </picture>
</div>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/benchmark-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/benchmark-light.svg" />
    <img alt="Measured Latency Benchmark and LLM Clean-Up Evaluation" src="./assets/benchmark-dark.svg" width="100%" />
  </picture>
</div>

---

### Selected Production & Open-Source Systems

| System | Domain & Stack | Architectural Highlight & Verifiable Proof |
| :--- | :--- | :--- |
| **[No Typing](https://no-typing.vercel.app)**<br/><sub>Flagship Product</sub> | `Kotlin` · `Jetpack Compose` · `Electron 44` · `TypeScript` · `NativeAOT C#` · `Python` | Runs Win32 `WH_KEYBOARD_LL` capture & clipboard restore in a separate C# helper, with a `300 ms` audio pre-roll; dictation in **10 Indian languages + Indian English**, and **3,000+ tests** passing in CI. In private early access. |
| **AskLux & LuxFlow**<br/><sub>Lux Hospitals (private repos)</sub> | `Next.js 16` · `React 19` · `TypeScript` · `AWS PostgreSQL` · `Supabase RLS` · `Cartesia TTS` · `Playwright E2E` | Cited voice and text RAG over approved hospital SOPs, with an `/admin` review queue for flagged answers (`AskLux`) + hospital task management PWA, **231 of 305 commits** (`LuxFlow`). |
| **[ApplyMatrix](https://github.com/lokesh267272/applymatrix)**<br/><sub>Open Source · **30 ★** · 2 Forks</sub> | `Chrome MV3` · `Node.js` · `Express` · `Gemini API` · `JavaScript` | In-tab Manifest V3 Chrome Extension that parses live job-board DOMs, evaluates resume skill-gap alignment via structured Gemini JSON, and tracks applications in one click. |
| **[RoadMapAI](https://github.com/lokesh267272/RoadMapAi)**<br/><sub>Public Repo · Built with Lovable</sub> | `React` · `TypeScript` · `Supabase` · `Gemini Voice Agent` · `Tailwind` | Replaces ephemeral chat study plans with persistent **Supabase PostgreSQL** curriculum graphs and an interactive voice-agent tutor anchored to saved learner state. |
| **[AWS Atlas](https://github.com/lokesh267272/aws-atlas)**<br/><sub>Public Repo · **175 Commits**</sub> | `TypeScript` · `React 19` · `Three.js` · `Vitest` | Interactive visual AWS course covering cloud foundations and IAM, EC2, S3, VPC, and RDS, with hands-on simulations and **1,300+ test cases**. |
| **[StudyTheSkill](https://github.com/lokesh267272/studytheskill)** & **[Live Audio 3D](https://github.com/lokesh267272/Live-Audio-Interactive-Website)** | `Next.js` · `TypeScript` · `Three.js` · `Web Audio API` | **105-commit** Next.js learning platform for Python, DSA, and DBMS, built with a collaborator & a Gemini live-audio demo with a 3D audio-reactive visualizer. |
| **[Hare Krishna Home Care](https://harekrishnahomecare.netlify.app/)** | `React` · `TypeScript` · `Tailwind CSS` · `Flutter` · `Firebase` | Website for a Hyderabad home care company, plus a mobile app for booking caregivers, nurses, patient attendants, and babysitters, with an integrated payment flow. |

---

### Core Technical Matrix

```text
LANGUAGES   :: TypeScript · Python · Kotlin · C# (NativeAOT / Win32) · SQL (PostgreSQL) · Dart · JavaScript
AI & VOICE  :: OpenAI · Claude · Gemini · Groq · Sarvam WSS STT · Cartesia TTS · pgvector RAG · LLM Eval Harnesses
WEB & SAAS  :: Next.js (App Router, RSC) · React 19 · Node.js / Express · Supabase (Auth, RLS, Realtime) · Sanity CMS
MOBILE/DESK :: Android (Jetpack Compose, SDK 37, Keystore AES-GCM) · Electron · Flutter · React Native · Chrome MV3
QUALITY/OPS :: Playwright E2E · Vitest · pytest · JUnit · AWS (RDS, S3, Lambda) · GitHub Actions · PageSpeed Repair PRs
```

<div align="center">
  <sub><b>Sunkara Lokesh</b> · B.Tech CSE (AI & ML), 2021–2025, Institute Topper · Hyderabad, India · Reach out directly at <a href="mailto:sunkaralokesh0@gmail.com">sunkaralokesh0@gmail.com</a></sub>
</div>
