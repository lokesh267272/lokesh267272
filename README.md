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
    <a href="https://no-typing.vercel.app"><img src="https://img.shields.io/badge/LIVE_PRODUCT-NO_TYPING_(192ms_VOICE_AI)-FAA72A?style=for-the-badge&labelColor=171512&logoColor=171512" alt="No Typing Live Product" /></a>
    <a href="mailto:sunkaralokesh0@gmail.com"><img src="https://img.shields.io/badge/EMAIL-sunkaralokesh0%40gmail.com-F5F1E8?style=for-the-badge&labelColor=171512" alt="Email Lokesh Sunkara" /></a>
    <a href="https://www.upwork.com/freelancers/~0127427cc8ca306edf"><img src="https://img.shields.io/badge/UPWORK-ENTERPRISE_%26_SAAS_ENGINEER-30D158?style=for-the-badge&labelColor=171512" alt="Upwork Profile" /></a>
  </p>
</div>

---

### Engineering Focus

I am an **AI Engineer at Lux Hospitals** (Hyderabad) and the creator of **[No Typing](https://no-typing.vercel.app)**—specializing in **sub-second voice & LLM products**, **Next.js App Router + Supabase PostgreSQL (`RLS`) SaaS platforms**, and **deterministic AI evaluation & automation pipelines** across **Python, TypeScript, Kotlin, and NativeAOT C#**.

- **Real-Time Voice & Cross-Platform Runtimes:** Built **[No Typing](https://no-typing.vercel.app)** across Windows (`Electron 41` + `React 19` + `NativeAOT C#` Win32 hook over a zero-buffered `fd 3` pipe) and Android (`Kotlin`, `Jetpack Compose`, `Target SDK 37`, `Keystore AES-256-GCM`), backed by **481 passing unit tests** and **192 ms median** (`296 ms` p90) key-release-to-paste latency.
- **Clinical AI, Cited RAG & Multi-Tenant SaaS:** Architected **AskLux** (`Next.js 16` + `TypeScript` + `Supabase pgvector` + `Cartesia Voice` SOP RAG in English, Telugu & Hindi with mandatory chunk citations and an `/admin` flagged-answer review queue) and **LuxFlow** (**305+ commits**, mobile-first hospital operations PWA with Supabase `RLS`, Phone OTP, Realtime, and `Playwright` E2E tests).
- **Guarded Autonomous Pipelines:** Engineered scheduled AWS PageSpeed & technical SEO engines that open verified GitHub repair PRs (`website-quality-automation`), `Claude`/`Gemini` Sanity CMS publishing pipelines, and Google Ads / GBP automation across **25+ clinical web properties**.

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/systems-blueprint-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/systems-blueprint-light.svg" />
    <img alt="Three Production Engineering Lanes Architecture Blueprint" src="./assets/systems-blueprint-dark.svg" width="100%" />
  </picture>
</div>

<br />

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/benchmark-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/benchmark-light.svg" />
    <img alt="Measured Latency Benchmark and Anti-Hallucination Evaluation Harness" src="./assets/benchmark-dark.svg" width="100%" />
  </picture>
</div>

---

### Selected Production & Open-Source Systems

| System | Domain & Stack | Architectural Highlight & Verifiable Proof |
| :--- | :--- | :--- |
| **[No Typing](https://no-typing.vercel.app)**<br/><sub>Flagship Product</sub> | `Kotlin` · `Jetpack Compose` · `Electron 41` · `TypeScript` · `NativeAOT C#` · `Python` | Splits low-level Win32 `WH_KEYBOARD_LL` capture & clipboard restore (`9 ms` p50) from a `300 ms` `AudioWorklet` pre-roll ring; **192 ms p50** paste across 11 Indian languages + **481 unit tests**. |
| **AskLux & LuxFlow**<br/><sub>Lux Hospitals (`49` org repos)</sub> | `Next.js 16` · `TypeScript` · `Supabase RLS` · `Cartesia TTS` · `Playwright E2E` | Server-only cited clinical SOP Voice/Text RAG with `/admin` human-review circuit breakers (`AskLux`) + **305-commit** hospital task PWA (`LuxFlow`). |
| **[ApplyMatrix](https://github.com/lokesh267272/applymatrix)**<br/><sub>Open Source · **27 ★** · 2 Forks</sub> | `Chrome MV3` · `Node.js` · `Express` · `Gemini API` · `JavaScript` | In-tab Manifest V3 Chrome Extension that parses live job-board DOMs, evaluates resume skill-gap alignment via structured Gemini JSON, and tracks applications in one click. |
| **[RoadMapAI](https://github.com/lokesh267272/RoadMapAi)**<br/><sub>Open Source · **178 Commits**</sub> | `React` · `TypeScript` · `Supabase` · `Gemini Voice Agent` · `Tailwind` | Replaces ephemeral chat study plans with persistent **Supabase PostgreSQL** curriculum graphs and an interactive voice-agent tutor anchored to saved learner state. |
| **[AWS Atlas](https://github.com/lokesh267272/aws-atlas)**<br/><sub>Open Source · **133 Commits**</sub> | `TypeScript` · `React` · `Interactive Systems UI` | Interactive visual explorer for AWS cloud architecture topologies, networking primitives, and service trade-offs. |
| **[StudyTheSkill](https://github.com/lokesh267272/studytheskill)** & **[Live Audio 3D](https://github.com/lokesh267272/Live-Audio-Interactive-Website)** | `Next.js` · `TypeScript` · `WebGL Shaders` · `Web Audio API` | **99-commit** full-stack Next.js learning platform & real-time 60fps 3D WebGL audio-reactive shader interface (`analyser.ts`). |
| **[Hare Krishna Home Care](https://harekrishnahomecare.netlify.app/)** | `Flutter` · `Firebase` · `React` · `Tailwind CSS` · `Google Play` | Dual-surface healthcare platform separating zero-login urgent web intake from authenticated shift scheduling on Android. |

---

### Core Technical Matrix

```text
LANGUAGES   :: TypeScript · Python · Kotlin · C# (NativeAOT / Win32) · SQL (PostgreSQL) · Dart · JavaScript
AI & VOICE  :: OpenAI · Claude · Gemini · Groq · Sarvam WSS STT · Cartesia TTS · pgvector RAG · LLM Eval Harnesses
WEB & SAAS  :: Next.js (App Router, RSC) · React 19 · Node.js / Express · Supabase (Auth, RLS, Realtime) · Sanity CMS
MOBILE/DESK :: Android (Jetpack Compose, SDK 37, Keystore AES-256) · Electron · Flutter · React Native · Chrome MV3
QUALITY/OPS :: Playwright E2E · Vitest / JUnit (481+ tests) · AWS · GitHub Actions · Automated PageSpeed Repair PRs
```

<div align="center">
  <sub><b>Sunkara Lokesh</b> · B.Comp.Sc. (2021–2025, Institute Topper) · Hyderabad, India · Reach out directly at <a href="mailto:sunkaralokesh0@gmail.com">sunkaralokesh0@gmail.com</a></sub>
</div>
