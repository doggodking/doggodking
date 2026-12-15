<p align="center">
  <img src="https://raw.githubusercontent.com/doggodking/doggodking/refs/heads/main/run.png" width="500" alt="Motivational Doggodking">
</p>

<h3 align="center">“If you’re not moving forward, you’re falling behind.”</h3>
<p align="center"><i>가만히 있으면 도태된다. 앞으로 나아가지 않으면 뒤처질 뿐이다.</i></p>

<p align="center">
  <img src="https://img.shields.io/badge/Currently-NAVER%20projects-03C75A?logo=naver&logoColor=white" alt="Currently on NAVER projects">
  <img src="https://img.shields.io/badge/Role-Agent%20Harness%20Engineer-CC785C" alt="Agent Harness Engineer">
  <img src="https://img.shields.io/badge/Background-iOS%20%C2%B7%20Flutter-147EFB?logo=swift&logoColor=white" alt="iOS · Flutter">
</p>

---

Hi there! I'm a mobile developer (iOS · Flutter) who now spends most of the day **designing the environment AI agents work in**.  
I currently work on **NAVER** projects as a partner engineer (SocialApps, through NAVER partner 3top), and on the side I run [**doggodking-company**](https://github.com/doggodking-company) — a GitHub org where agents open the issues, write the PRs, review each other, and ship, while I set the direction and the rules.

> iOS · Flutter 기반 모바일 개발자로 시작해, 지금은 **AI 에이전트가 일하는 환경(하네스)을 설계하는 일**에 집중하고 있습니다.  
> 현재 **소셜앱스** 소속으로, NAVER 협력사 **3top**을 통해 **NAVER** 프로젝트를 수행하고 있습니다.  
> 개인 조직 **doggodking-company**에서는 에이전트가 이슈를 만들고, PR을 쓰고, 서로 리뷰하고, 배포까지 하는 체계를 운영합니다. 저는 방향과 규칙을 정합니다.

---

👑 About the Name

DOGGODKING = Dog + God + King

He may look lazy and spaced out, but when it comes to code, he works with divine focus and dignity.
> 평소엔 나태하고 멍청하지만, 일 앞에선 신성하게 임하며 코드의 존엄을 지키는 캐릭터입니다.

---

## 🏗️ doggodking-company — an agent-run engineering org

> 에이전트가 실제로 일하는 조직. 사람은 요구사항과 결정을, 에이전트는 실행을 맡습니다.

### 📊 By the numbers <sub>(as of 2026-12)</sub>

| | |
|---|---|
| **1,080+** issues & PRs opened since the harness went live (2026-10) | **98.5%** of them authored by agent bots |
| **11** repositories set up from one harness repo (8 active) | **3** model families cross-reviewing PRs (Claude · Codex · Gemini) |
| **449** automated tests guarding the harness itself | **1** always-on Mac Studio running runners, MCP servers & sync jobs |

> 2026년 10월 하네스 도입 이후 생성된 이슈·PR 1,080여 건 중 98.5%를 에이전트 봇이 작성했습니다.

### 🐕 The agent crew

Every agent writes under its **own GitHub App identity**, so you can always tell which agent did what.
> 모든 에이전트는 자기 GitHub App 이름으로 글을 남깁니다. 누가 무엇을 했는지 항상 구분됩니다.

| | Bot | Role |
|:---:|---|---|
| <img src="https://avatars.githubusercontent.com/in/5342015?v=4&s=64" width="48" alt="dogclaude"> | **`dogclaude[bot]`** | Claude Code agents (local, desktop & cloud sessions) — main implementer, ~990 issues/PRs |
| <img src="https://avatars.githubusercontent.com/in/5221820?v=4&s=64" width="48" alt="dogcodex"> | **`dogcodex[bot]`** | Codex agents — implementation & cross-model peer review |
| <img src="https://avatars.githubusercontent.com/in/5234490?v=4&s=64" width="48" alt="doggemini"> | **`doggemini[bot]`** | Gemini agents — independent PR reviewer on the self-hosted runner |
| <img src="https://avatars.githubusercontent.com/in/5341800?v=4&s=64" width="48" alt="macstudio-agent"> | **`macstudio-agent[bot]`** | Resident agent on the Mac Studio — operates runners, org settings and real-environment checks |

### 🗺️ How it fits together

```mermaid
flowchart LR
    U(["👤 Me<br/>requirements · decisions"])

    subgraph FB["📘 fetchbook — the harness"]
        direction TB
        G["Guidelines · Skills · Hooks<br/>Output style · Skill notes"]
        R["Reviewer CI · @claude commands<br/>Runner routing · Transfer"]
        D["Distribute"]
    end

    subgraph AG["🤖 Agents"]
        C["Claude Code"]
        X["Codex"]
        GM["Gemini"]
    end

    subgraph DH["🏠 doghouse — Mac Studio"]
        GATE["Gate<br/>scoped GitHub App tokens"]
        RUN["Self-hosted runners<br/>general-1 … general-4"]
    end

    REPOS[("🗂️ Target repos<br/>onyx · socialback · doloc-city · …")]
    ONYX["📚 onyx<br/>doc index + custom MCP"]

    U --> FB
    D -- "sync PR per repo" --> REPOS
    AG -- "read guidelines & skills" --> REPOS
    AG -- "issues · PRs · reviews" --> GATE
    GATE -- "&lt;App&gt;[bot] identity" --> REPOS
    R -. "runs on" .-> RUN
    AG -- "MCP" --> ONYX
```

---

### 📘 fetchbook — the foundation of everything <sub>(private)</sub>

> **에이전트 개발 환경 세팅과 자동화의 핵심.** 지금 조직에서 돌아가는 모든 작업의 근간이 되는 하네스 저장소입니다.  
> “일을 잘하는 방법”을 저장소마다 새로 쓰지 않고, 한 곳에서 관리해 모든 저장소에 동기화합니다.

- **One source of truth for agent setup** — guidelines (`.claude/rules/`), skills, hooks, output style, reviewer CI, and the gate client live here and are synced to every target repo as a **sync PR** (one open PR per repo, repo merges when ready).
- **Situation-scoped context** — guidelines are placed by the situation they act in (ADR 0004): a one-line pointer in the rules, a *situation document* in `docs/agents/`, and *skill notes* injected by a hook only when that skill is invoked — keeping every agent's context small.
- **Goal-first hooks** — `SessionStart` / `UserPromptSubmit` / `PreToolUse` hooks pull in a goal-confirmation brief before work starts (validated in a trial before rollout), inject skill notes on demand, and run an environment check for cloud sessions.
- **Public skills over home-grown ones** — base skills are adopted from maintained public sets and pinned via an upstream tracker; repo-specific knowledge is split out into path rules (ADR 0002/0003). Reviewer skills are pulled from a curated *skill pool* per change type (code · docs · guidelines · CI security · translation).
- **Cross-model review** — PRs get reviews from Claude, Codex and Gemini. The reviewer CI feeds the model a line-annotated diff (`[OLD:n]/[NEW:n]`), takes a schema-checked verdict back and posts inline comments itself; an `@claude 리뷰` / `@claude review` PR comment triggers the final Claude review.
- **Cost-aware runner routing** — after the org burned its 3,000 hosted minutes in November, I measured every run (≈60% was reviewer CI, most jobs ~10 s billed as 1 min) and re-routed jobs **by kind** with **per-run fallback** between GitHub-hosted and the Mac Studio runners (ADR 0005).
- **Decisions on record** — `GLOSSARY.md` for shared vocabulary, ADRs for every org-wide decision, requirements and measured facts kept as pinned issues.

`Node.js` `GitHub Actions` `Claude Code hooks & skills` `Codex` `Gemini` `ADR` · **~410 issues/PRs · 449 tests**

### 🏠 doghouse — gate & runners on the Mac Studio <sub>(private)</sub>

> 에이전트가 쓰는 모든 글을 봇 이름으로 남기게 하는 게이트와, 조직 셀프 호스티드 러너를 관리합니다. Mac Studio 상주 에이전트가 운영합니다.

- **Gate** — agents call a reusable workflow that mints a GitHub App token **narrowed to one repo and only the permissions requested**, checks the triggering actor and app allow-list, then calls the REST API. Posts land as `dogclaude[bot]` / `dogcodex[bot]` / `doggemini[bot]` instead of my personal account.
- **Single-file client** — `gate/send.cjs` needs only Node + `gh`, works identically in local and cloud sessions, and is distributed to every repo by fetchbook.
- **Self-hosted runner pool** — `general-1…4` on the Mac Studio; gate jobs (5–21 s) and short reviewer jobs run here instead of being billed a full hosted minute each.

### 📚 onyx — self-hosted knowledge base for agents <sub>(private)</sub>

> 노션을 대체하는 업무 문서 색인 서버. 에이전트는 커스텀 MCP로 문서를 찾고, 열고, 저장합니다.

- **Custom MCP server** (Python) — search, open originals & attachments, save docs/worklogs with **optimistic versioning** (stale writes are rejected), link-safe moves, and attachment classification.
- **Sync pipeline** — every document in a Git-backed source store is indexed into Onyx within a minute; a read-only viewer (Gitea + Caddy behind Onyx login) and a wiki tab are rebuilt from the same commit.
- **Ops on one Mac** — launchd jobs, Cloudflare Tunnel, daily backups, and a `deploy.py` that rolls `main` onto the box.
- **Claude plugin** — 6 skills (worklog, reply drafts, doc/glossary/wiki saving, MCP onboarding) packaged as one plugin for a shared Claude org account, rewritten from 18 legacy Notion AI instructions.

`Python` `MCP` `Onyx` `Docker` `Gitea` `Caddy` `Cloudflare Tunnel` `launchd` · **~250 issues/PRs in its first month**

### 🧩 Built with the harness

Projects developed mostly by agents on top of fetchbook — I own the requirements, design decisions and acceptance.

| Project | What it is | Stack |
|---|---|---|
| **SocialBack** | Local-first social media backup tool. v1 rewrite from a PyQt6 desktop app to a local server + browser UI, layered `api → services → db` | Python · FastAPI · uv · React · Vite · TS |
| **Doloc City** | Fan guide & community site for the game *Doloc Town*: game tables extracted into a data pipeline, shown in **9 languages**, with a map and farm-layout simulator (beta) | Python build pipeline · vanilla JS static site |
| **ComfyUI-Wildcard-Pipeline-i18n** | Korean localization add-on for a ComfyUI custom node — non-invasive, survives upstream updates, ships a `doctor.py` health check | Python · JS · i18n tooling |
| **character-voice-tts** | Evaluation of local voice-cloning TTS (GPT-SoVITS vs Fish Audio S2-Pro) — zero-shot vs fine-tune, Mac (M4 Max/MPS) for trials, Windows RTX 4090 hand-off | Python · eval & setup docs |
| **voice-collector** | Independent CLI tools to fetch audio and keep only speech segments for TTS datasets; tools share files, never code | Python · source separation |
| **Chatdex** *(archived)* | Extracts customer name/address/phone from KakaoTalk exports with surname dictionaries, admin-region validation and morphological analysis | Python · Flask · kiwipiepy |
| **Prompt Web Manager** *(archived)* | Prompt template manager for image/video generation tools with placeholder fields | React · TypeScript · Vite · Playwright |
| **kennel-web** *(archived)* | Reusable web feature modules & starter kits for rapid project assembly | TypeScript |

---

## 🧠 Tech Stack

### 🤖 Agent Engineering
![Claude Code](https://img.shields.io/badge/Claude%20Code-CLI%20%C2%B7%20Desktop%20%C2%B7%20Cloud-CC785C?logo=anthropic&logoColor=white)
![Claude Cowork](https://img.shields.io/badge/Claude-Cowork%20%C2%B7%20Dispatch-CC785C?logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/OpenAI-Codex-412991?logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-8E75B2?logo=googlegemini&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Custom%20Servers-000000?logo=modelcontextprotocol&logoColor=white)
![Skills](https://img.shields.io/badge/Agent-Skills%20%C2%B7%20Hooks%20%C2%B7%20Plugins-CC785C)
![GitHub Apps](https://img.shields.io/badge/GitHub-Apps%20(bot%20identities)-181717?logo=github&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-Self--hosted%20Runners-2088FF?logo=githubactions&logoColor=white)

### 📱 Mobile & Language
![Swift](https://img.shields.io/badge/Swift-F54A2A?logo=swift&logoColor=white)
![Objective-C](https://img.shields.io/badge/Objective--C-438CFC?logo=apple&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)

### 🧑‍💻 Shipped with AI assistance
> Stacks I haven't formally studied, but have shipped real work on with agents.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![React Native](https://img.shields.io/badge/React%20Native-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?logo=vite&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

### 🖥️ Infra & Self-hosting
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Cloudflare](https://img.shields.io/badge/Cloudflare-Tunnel-F38020?logo=cloudflare&logoColor=white)
![Gitea](https://img.shields.io/badge/Gitea-609926?logo=gitea&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?logo=caddy&logoColor=white)
![macOS](https://img.shields.io/badge/Mac%20Studio-launchd-000000?logo=apple&logoColor=white)

### 🗃️ Database & Storage
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

### 🎨 Generative Media
![ComfyUI](https://img.shields.io/badge/ComfyUI-1C1C1C?logoColor=white)
[![Krita](https://img.shields.io/badge/Krita-203759?logoColor=white)](https://krita.org)
![GPT-SoVITS](https://img.shields.io/badge/TTS-GPT--SoVITS%20%C2%B7%20Fish%20Audio-6E40C9)

---

## ⚙️ Tools I Use

![Xcode](https://img.shields.io/badge/Xcode-147EFB?logo=xcode&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android%20Studio-3DDC84?logo=android-studio&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white)
![FigJam](https://img.shields.io/badge/FigJam-8E44AD?logo=figma&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white)
![Notion AI](https://img.shields.io/badge/Notion%20AI-000000?logo=notion&logoColor=white)

## 🧰 Version Control & Collaboration

![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)
![SVN](https://img.shields.io/badge/Subversion-809CC9?logo=subversion&logoColor=white)
![Redmine](https://img.shields.io/badge/Redmine-B32024?logo=redmine&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?logo=jira&logoColor=white)

## 📦 SDK & Libraries Experience

![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
> Crashlytics, Analytics, Messaging(FCM)

- **Networking:** Alamofire, AFNetworking
- **Marketing & Analytics:** Braze, Airbridge, TMS, Fingerpush

---

## 🚀 Current Focus

- 📘 **Growing fetchbook** — one harness that every repo and every agent (Claude · Codex · Gemini) works from
  > 모든 저장소와 에이전트가 같은 하네스 위에서 일하도록 fetchbook을 키우고 있어요.

- 🔍 **Cross-model review & cost-aware CI** — reviewers from different model families, routed between hosted and self-hosted runners by job kind
  > 서로 다른 모델이 서로를 리뷰하고, 작업 종류에 따라 러너를 배정하는 CI를 다듬고 있어요.

- 📚 **Agent-readable knowledge** — custom MCP servers so agents can find, read and safely write team docs
  > 에이전트가 업무 문서를 찾고 읽고 안전하게 쓰는 MCP 기반 지식 베이스를 운영하고 있어요.

- 🧪 **Local AI on a Mac Studio** — voice cloning TTS evaluation and ComfyUI pipelines
  > Mac Studio에서 로컬 음성 복제 TTS와 ComfyUI 파이프라인을 실험하고 있어요.

- 📱 Still a mobile developer at heart — Flutter architecture & [**RoyalDartBone**](https://github.com/doggodking/royal-dart-bone) Dart snippets
  > 모바일 개발자로서 Flutter 구조 설계와 Dart 코드 모음집도 이어가고 있습니다.

---

## 🧪 Featured Projects (Career)
> Projects I've contributed meaningfully to, both as lead and collaborator.

| Project | Description |
|--------|-------------|
| **NAVER** *(via 3top · SocialApps)* | Current · partner engineer on NAVER projects · details confidential |
| **\*\*\*Log** | Automated log analysis, extraction and report generation *(details confidential)* |
| **r\*\*\*\*-api** | API design for review analysis automation *(details confidential)* |
| **r\*\*\*-youtube** | Architecture design for YouTube review analysis automation *(details confidential)* |
| **Hyundai AutoEver - Used Car App** | Native iOS app for used car listings, API and shared modules integration |
| **ABC-MART / OTS / A-RT Apps / Grand-Stage App** | iOS hybrid app development with extensive web features |
| **Olive Young Global App** | iOS hybrid app with multilingual support and global release workflow |
| **W Shopping App** | Native video player + hybrid integration in shopping app |
| **Home&Shopping App** | Hybrid maintenance and full UI refactor for shopping platform |
| **TTA / Tota Subway App** | Native iOS app for subway complaints and real-time service |
| **RentOK (SKT)** | Internal iOS app for rental management with full native UI/UX |
| **NimblerPad** | Architecture consulting for in-house iOS app |
| **Seoul Metro (Beacon)** | iOS location-based app using subway beacon positioning |
| **Homeplus 4.0 App** | Full redesign of iOS app with hybrid interface rebuild |
| **Homeplus Clickstream** | Custom iOS integration of marketing and tracking scripts |
| **Samsung Card Shopping App** | Native iOS app issue resolution and tech consulting |
| **RemoteCamPlus (SkyMobis)** | Native IP camera viewer app for SkyMobis U.S. branch |
| **EasyNetTouchHD** | IP camera viewer app for U.S. market (legacy) |
| **NVT Client (Durumi)** | iOS Onvif client paired with custom Android/Linux server stack |

---

## 🔗 Repositories

**Public**
- [**royal-dart-bone**](https://github.com/doggodking/royal-dart-bone) — Dart snippets collection
- [**search_image**](https://github.com/doggodking/search_image) — Dart
- [**console-noise-docs**](https://github.com/doggodking/console-noise-docs) — docs

**[doggodking-company](https://github.com/doggodking-company)** *(private org)*
- **fetchbook** · **doghouse** · **onyx** — agent harness, gate & runners, knowledge base
- **socialback** · **doloc-city** · **ComfyUI-Wildcard-Pipeline-i18n** · **character-voice-tts** · **voice-collector** — products built on the harness

---

## 📫 Contact

Feel free to reach me via:
- GitHub Issues or Discussions

<!-- 방문자 수 카운터 -->
![Visitor Count](https://komarev.com/ghpvc/?username=doggodking&color=blue)
