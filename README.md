<p align="center">
  <img src="https://raw.githubusercontent.com/doggodking/doggodking/refs/heads/main/run.png" width="500" alt="Motivational Doggodking">
</p>

<h3 align="center">“If you’re not moving forward, you’re falling behind.”</h3>
<p align="center"><i>가만히 있으면 도태된다. 앞으로 나아가지 않으면 뒤처질 뿐이다.</i></p>

<p align="center">
  <img src="https://img.shields.io/badge/Currently-NAVER%20projects-03C75A?logo=naver&logoColor=white" alt="Currently on NAVER projects">
  <img src="https://img.shields.io/badge/Background-iOS%20%C2%B7%20Flutter-147EFB?logo=swift&logoColor=white" alt="iOS · Flutter">
  <img src="https://img.shields.io/badge/Focus-AI%20Agent%20Workflows-CC785C" alt="AI Agent Workflows">
</p>

---

Hi there! I'm a mobile developer (iOS · Flutter) who builds **development workflows where AI agents do the hands-on work** — and where that work stays consistent, reviewable and safe.  
I'm currently working on **NAVER** projects.

> iOS · Flutter 모바일 개발자로 일해 왔고, 지금은 **AI 에이전트가 실제 개발을 맡는 작업 환경**을 만들고 있습니다. 에이전트가 일관되게, 검토 가능하게, 안전하게 일하도록 하는 것이 목표입니다.  
> 현재 **NAVER** 프로젝트를 수행하고 있습니다.

---

👑 About the Name

DOGGODKING = Dog + God + King

He may look lazy and spaced out, but when it comes to code, he works with divine focus and dignity.
> 평소엔 나태하고 멍청하지만, 일 앞에선 신성하게 임하며 코드의 존엄을 지키는 캐릭터입니다.

---

## 🤖 Working with AI Agents

Getting one AI agent to write code is easy. Getting **several agents (Claude · Codex · Gemini) to work across many projects** — following the same rules, checking each other's work, and never stepping outside their permissions — is an engineering problem.  
In my own GitHub organization, [**doggodking-company**](https://github.com/doggodking-company), I built the setup that solves it. I set goals and make the decisions; agents plan, implement, open PRs and review.

> 에이전트 하나에게 코드를 쓰게 하는 것은 쉽습니다. 여러 에이전트가 여러 프로젝트에서 같은 규칙을 따르고, 서로의 작업을 검토하고, 권한 밖으로 나가지 않게 하는 것은 설계가 필요한 문제입니다.  
> 개인 조직 doggodking-company에서 이 문제를 푸는 환경을 직접 만들어 운영하고 있습니다. 저는 목표와 결정을, 에이전트는 구현·PR·리뷰를 맡습니다.

```mermaid
flowchart LR
    ME(["👤 Me"])
    FB["📘 fetchbook<br/>shared rules, skills & review"]
    AG["🤖 Agents<br/>Claude · Codex · Gemini"]
    PJ[("🗂️ Projects")]
    DH["🏠 doghouse<br/>own bot identity · scoped access"]
    OX["📚 onyx<br/>team knowledge base"]

    ME -- "sets the rules" --> FB
    ME -- "gives goals" --> AG
    FB -- "kept in sync" --> PJ
    AG -- "work in" --> PJ
    AG -- "write to GitHub through" --> DH
    DH --> PJ
    AG -- "read & record knowledge" --> OX
```

### 📘 fetchbook — one agent setup for every project

**Problem.** Every project kept its own agent instructions. They drifted apart, a fix made in one project didn't carry over to the others, and each new project started from zero.  
**What I built.** A central repository that defines *how agents work* — rules, skills, automatic hooks, PR review and CI — and keeps every project up to date by opening an update PR in each one.

- **Right guidance at the right time** — instead of one giant instruction file, agents load only what applies to the task in front of them.
- **Goal first** — before starting, an agent restates the goal and confirms it with me, so work doesn't drift.
- **Proven skills over home-made ones** — general know-how comes from well-maintained public skills; each project keeps only its own domain knowledge.
- **Cross-model review** — PRs are reviewed automatically by other AI models too, not only by the one that wrote them.
- **Decisions written down** — each decision is recorded with its reason, so agents don't reopen settled questions.

**Result.** A new project gets the same working setup on day one, and an improvement made once reaches every project.

> 프로젝트마다 따로 관리하던 에이전트 지침이 서로 어긋나고, 한 곳의 개선이 다른 곳에 전해지지 않던 문제를 풀었습니다. 규칙·스킬·자동 훅·PR 리뷰·CI를 한 곳에서 정의하고 모든 프로젝트에 업데이트 PR로 맞춥니다. 새 프로젝트도 첫날부터 같은 환경에서 시작하고, 한 번 고친 것이 모든 프로젝트에 반영됩니다.

### 🏠 doghouse — agent identity, permissions and CI runners
> 에이전트마다 자기 봇 이름과 필요한 만큼의 권한으로 GitHub에 기록을 남기게 하고, CI 러너를 운영합니다.

- **Every agent has its own bot identity** — issues, PRs and reviews show exactly which agent did what, instead of everything appearing under my account.  
  <img src="https://avatars.githubusercontent.com/in/5342015?v=4&s=40" width="20" alt=""> dogclaude &nbsp; <img src="https://avatars.githubusercontent.com/in/5221820?v=4&s=40" width="20" alt=""> dogcodex &nbsp; <img src="https://avatars.githubusercontent.com/in/5234490?v=4&s=40" width="20" alt=""> doggemini &nbsp; <img src="https://avatars.githubusercontent.com/in/5341800?v=4&s=40" width="20" alt=""> macstudio-agent
- **Least privilege** — each write gets a short-lived permission limited to one project and only the access it asked for.
- **CI that doesn't stall** — jobs run on an always-on Mac Studio as well as GitHub's hosted runners. Each job is assigned by kind, and most can fall back to the other side when one is unavailable.

### 📚 onyx — a team knowledge base that agents read and write
> 팀원 각자의 에이전트가 함께 쓰는 업무 지식 저장소입니다. 에이전트는 여기서 근거를 찾아 답하고, 처리한 일을 다시 기록해 다음 에이전트가 이어받게 합니다.

Built on the open-source [Onyx](https://github.com/onyx-dot-app/onyx) search platform and connected to each teammate's agent through a custom MCP server.

- **Answers grounded in team documents** — asked about an internal topic, the agent searches procedures, wiki pages, past tickets and team notes, answers with the source, and says so when nothing is found instead of guessing.
- **Each inquiry leaves a worklog** — while handling a support inquiry, the agent records the related tickets, the documents it referred to, what it checked and asked, and what is left. The next agent that picks up the inquiry, or a similar one, continues from that one document.
- **Past cases are reused** — before handling a new inquiry, the agent looks up the procedure and similar past inquiries, and can trace an ID or error message through attachments of earlier inquiries.
- **Same way of working for everyone** — instructions and task skills (worklogs, reply drafts, notices, glossary) are distributed as one Claude plugin, so every teammate's agent records knowledge in the same form.

---

## 🧩 Built This Way

Side projects where agents did most of the implementation on top of this setup, while I owned requirements, design decisions and final acceptance.
> 위 환경에서 에이전트가 구현을 맡고, 제가 요구사항·설계 결정·최종 확인을 맡은 프로젝트입니다.

| Project | What it is | Stack |
|---|---|---|
| **SocialBack** | Backs up social media posts and media to your own PC | Python · FastAPI · React · TypeScript |
| **Doloc City** | Fan guide & community site for the game *Doloc Town* — game data extracted automatically and shown in 9 languages, with a map and a farm-layout simulator | Python · JavaScript |
| **ComfyUI-Wildcard-Pipeline-i18n** | Korean translation add-on for a ComfyUI extension that keeps working when the original is updated | Python · JavaScript |
| **character-voice-tts** | Hands-on comparison of local voice-cloning TTS models for recreating a character's voice | Python · GPT-SoVITS · Fish Audio |
| **voice-collector** | Collects clean voice samples from videos to build TTS training data | Python |

---

## 🧠 Tech Stack

### 🤖 AI Agents & Automation
![Claude Code](https://img.shields.io/badge/Claude%20Code-CLI%20%C2%B7%20Desktop%20%C2%B7%20Cloud-CC785C?logo=anthropic&logoColor=white)
![Claude Cowork](https://img.shields.io/badge/Claude-Cowork%20%C2%B7%20Dispatch-CC785C?logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/OpenAI-Codex-412991?logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-8E75B2?logo=googlegemini&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Custom%20Servers-000000?logo=modelcontextprotocol&logoColor=white)
![Skills](https://img.shields.io/badge/Agent-Skills%20%C2%B7%20Hooks%20%C2%B7%20Plugins-CC785C)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%20%C2%B7%20Self--hosted-2088FF?logo=githubactions&logoColor=white)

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
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

### 🗃️ Database & Storage
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)

### 🎨 Generative Media
![ComfyUI](https://img.shields.io/badge/ComfyUI-1C1C1C?logoColor=white)
[![Krita](https://img.shields.io/badge/Krita-203759?logoColor=white)](https://krita.org)

---

## ⚙️ Tools I Use

![Xcode](https://img.shields.io/badge/Xcode-147EFB?logo=xcode&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android%20Studio-3DDC84?logo=android-studio&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white)
![FigJam](https://img.shields.io/badge/FigJam-8E44AD?logo=figma&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white)
![Notion AI](https://img.shields.io/badge/Notion%20AI-000000?logo=notion&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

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

- 🤖 Making multi-agent development dependable — shared rules, cross-model review and clear accountability
  > 여러 에이전트가 함께 개발해도 믿을 수 있도록 공통 규칙, 교차 리뷰, 책임 구분을 다듬고 있어요.

- 📚 Building a team knowledge base that agents both read from and write to
  > 에이전트가 근거로 읽고, 처리한 일을 다시 기록하는 팀 지식 저장소를 만들고 있어요.

- 🧪 Experimenting with local AI — voice-cloning TTS and ComfyUI image workflows
  > 로컬 AI(음성 복제 TTS, ComfyUI 이미지 워크플로)를 실험하고 있어요.

---

## 🧪 Featured Projects (Career)
> Projects I've contributed meaningfully to, both as lead and collaborator.

| Project | Description |
|--------|-------------|
| **NAVER** *(SocialApps · 3top)* | Ongoing · project details confidential |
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

The agent setup and side projects above live in the private organization [**doggodking-company**](https://github.com/doggodking-company).

---

## 📫 Contact

Feel free to reach me via:
- GitHub Issues or Discussions

<!-- 방문자 수 카운터 -->
![Visitor Count](https://komarev.com/ghpvc/?username=doggodking&color=blue)
