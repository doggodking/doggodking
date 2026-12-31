<p align="center">
  <img src="assets/walk-alone.svg" width="100%" alt="doggodking: a crowned Shiba in a red cape keeps walking through the dawn">
</p>

<h3 align="center">"If you're not moving forward, you're falling behind."</h3>
<p align="center"><i>가만히 있으면 도태된다. 앞으로 나아가지 않으면 뒤처질 뿐이다.</i></p>

<p align="center">
  <img src="https://img.shields.io/badge/Focus-AI%20Agent%20Workflows-CC785C" alt="AI Agent Workflows">
  <img src="https://img.shields.io/badge/Currently-NAVER%20projects-03C75A?logo=naver&logoColor=white" alt="Currently on NAVER projects">
  <img src="https://img.shields.io/badge/Background-iOS%2C%20Flutter-147EFB?logo=swift&logoColor=white" alt="iOS, Flutter">
</p>

Hi there! I build **development workflows where AI agents do the hands-on work**, and use them to make web services and tools. My focus is keeping that work consistent, reviewable and safe. I come from iOS and Flutter app development, and I'm currently working on **NAVER** projects.
> 안녕하세요! **AI 에이전트가 실제 개발을 맡는 작업 환경**을 만들고, 그 환경으로 웹 서비스와 도구를 만듭니다. 에이전트의 작업이 일관되고, 검토할 수 있고, 안전하도록 하는 데 집중합니다. iOS와 Flutter 앱 개발을 해 왔으며, 현재 **NAVER** 프로젝트를 수행하고 있습니다.

## 👑 About the Name

<img src="run.png" align="right" width="170" alt="doggodking walking at his own pace while others run">

**DOGGODKING = Dog + God + King**

He may look lazy and spaced out, but when it comes to code, he works with divine focus and dignity.
> 평소엔 나태하고 멍청하지만, 일 앞에선 신성하게 임하며 코드의 존엄을 지키는 캐릭터입니다.

<br clear="both">

---

## 🤖 Working with AI Agents

Getting one AI agent to write code is easy. But once there are **many projects and several agents (Claude, Codex, Gemini) working together**, each project ends up with different rules, and it gets hard to tell who changed what.
> AI 에이전트 하나에게 코드를 쓰게 하는 것은 쉽습니다. 하지만 **프로젝트가 많아지고 여러 에이전트**(Claude, Codex, Gemini)를 함께 쓰기 시작하면 규칙이 제각각이 되고, 누가 무엇을 바꿨는지 파악하기 어려워집니다.

To solve this, I built a system in my own GitHub organization, [**doggodking-company**](https://github.com/doggodking-company), that manages many projects under one standard. I set the goals and make the final calls. Agents do the planning, implementation, code review and testing.
> 이를 해결하려고 개인 GitHub 조직 **doggodking-company**에 여러 프로젝트를 하나의 기준으로 관리하는 시스템을 직접 만들었습니다. 저는 목표 설정과 최종 판단을 맡고, 에이전트는 계획, 구현, 코드 리뷰, 테스트를 맡습니다.

```mermaid
flowchart LR
    ME(["👤 Me"])
    FB["📘 fetchbook<br/>shared rules, skills and review"]
    AG["🤖 Agents<br/>Claude, Codex, Gemini"]
    PJ[("🗂️ Projects")]
    DH["🏠 doghouse<br/>own bot identity, scoped access"]
    OX["📚 onyx<br/>document store and search index"]

    ME -- "sets the rules" --> FB
    ME -- "gives goals" --> AG
    FB -- "kept in sync" --> PJ
    AG -- "work in" --> PJ
    AG -- "write to GitHub through" --> DH
    DH --> PJ
    AG -- "search, open and save documents" --> OX
```

### 📘 fetchbook: one agent setup for every project

**Problem:** Every project kept its own agent instructions. They drifted apart, a fix made in one project didn't carry over to the others, and each new project started from zero.
> **문제:** 프로젝트마다 에이전트 지침을 따로 관리했습니다. 지침은 서로 어긋났고, 한 프로젝트에서 고친 것이 다른 프로젝트에 이어지지 않았으며, 새 프로젝트는 매번 처음부터 시작했습니다.

**What I built:** A central repository that defines how agents work, from rules and skills to automatic hooks, PR review and CI. When something changes, it automatically opens an update PR in each project to keep them all up to date.
> **만든 것:** 규칙, 스킬, 자동 훅, PR 리뷰, CI까지 에이전트가 일하는 방식을 한곳에서 정의하는 저장소입니다. 내용이 바뀌면 프로젝트마다 자동으로 업데이트 PR을 열어 모든 프로젝트를 최신 상태로 맞춥니다.

<details>
<summary><b>How it works</b> · 자세히 보기</summary>

- **Right guidance at the right time:** agents load only what applies to the task at hand, instead of one giant instruction file.
  > **필요한 때 필요한 지침만:** 거대한 지침 파일 하나 대신, 에이전트는 지금 하는 작업에 해당하는 지침만 불러옵니다.
- **Goal first:** before starting, an agent restates the goal and confirms it with me, so work doesn't drift.
  > **목표 먼저:** 작업을 시작하기 전에 에이전트가 목표를 다시 정리해 저와 확인하므로, 작업이 엇나가지 않습니다.
- **Proven skills over home-made ones:** general know-how comes from well-maintained public skills, and each project keeps only its own domain knowledge.
  > **검증된 스킬 우선:** 일반적인 작업 방법은 잘 관리되는 공개 스킬을 쓰고, 각 프로젝트에는 그 프로젝트만의 지식만 둡니다.
- **Cross-model review:** PRs are reviewed automatically by other AI models too, not only by the one that wrote them.
  > **교차 모델 리뷰:** PR은 작성한 모델뿐 아니라 다른 AI 모델도 자동으로 리뷰합니다.
- **Decisions written down:** important decisions are recorded with their reasons, so agents don't reopen settled questions.
  > **결정 기록:** 중요한 결정마다 이유를 함께 기록해, 에이전트가 이미 끝난 논의를 다시 꺼내지 않게 합니다.

**Result:** A new project gets the same working setup on day one, and an improvement made once reaches every project.
> **결과:** 새 프로젝트도 첫날부터 같은 작업 환경을 갖추고, 한 번 개선한 것이 모든 프로젝트에 반영됩니다.

</details>

### 🏠 doghouse: agent identity, permissions and CI runners

<img src="https://avatars.githubusercontent.com/in/5342015?v=4&s=40" width="20" alt=""> dogclaude &nbsp; <img src="https://avatars.githubusercontent.com/in/5221820?v=4&s=40" width="20" alt=""> dogcodex &nbsp; <img src="https://avatars.githubusercontent.com/in/5234490?v=4&s=40" width="20" alt=""> doggemini

**Problem:** When agents write to GitHub through my personal account, their work is indistinguishable from mine, and each agent holds all of my access.
> **문제:** 에이전트가 제 개인 계정으로 GitHub에 쓰면, 에이전트가 한 일과 제가 한 일이 구분되지 않고 에이전트마다 제 권한 전체를 갖게 됩니다.

**What I built:** A gateway that agents go through to write to GitHub, together with the setup for the organization's CI runners.
> **만든 것:** 에이전트가 GitHub에 쓸 때 거치는 게이트웨이와, 조직의 CI 러너 구성입니다.

<details>
<summary><b>How it works</b> · 자세히 보기</summary>

- **Every agent has its own bot identity:** issues, PRs and reviews show exactly which agent did what.
  > **에이전트마다 자기 봇 계정:** 이슈, PR, 리뷰마다 어느 에이전트가 무엇을 했는지 정확히 드러납니다.
- **Least privilege:** each write gets a short-lived permission limited to one project and only the access it asked for.
  > **최소 권한:** 쓰기 작업마다 한 프로젝트, 요청한 권한으로만 제한된 단기 권한을 발급합니다.
- **CI that doesn't stall:** jobs run on both self-hosted and GitHub-hosted runners. Each job is assigned by kind, and most can fall back to the other side when one is unavailable.
  > **멈추지 않는 CI:** 작업은 자체 러너와 GitHub 호스팅 러너 양쪽에서 돕니다. 작업 종류에 따라 러너를 배정하고, 한쪽을 쓸 수 없으면 대부분의 작업이 다른 쪽으로 넘어갑니다.

</details>

### 📚 onyx: a document store and search index, customized for agents

**Problem:** A team's knowledge is scattered across wikis, chat threads and documents. Each person's agent starts without it, and whatever one agent figures out is lost when the session ends.
> **문제:** 팀의 지식은 위키, 대화, 문서 곳곳에 흩어져 있습니다. 팀원 각자의 에이전트는 그 지식 없이 일을 시작하고, 한 에이전트가 알아낸 것은 세션이 끝나면 사라집니다.

**What I built:** [Onyx](https://github.com/onyx-dot-app/onyx) is an open-source document store that connects many sources through connectors and finds documents quickly through its search index. I run it myself and extended it with a custom MCP server that covers what the connectors can't do.
> **만든 것:** Onyx는 여러 소스를 커넥터로 연결하고 검색 인덱스로 문서를 빠르게 찾아 주는 오픈소스 문서 보관소입니다. 이를 직접 운영하면서, 커넥터만으로는 안 되는 부분을 커스텀 MCP 서버로 확장했습니다.

<details>
<summary><b>How it works</b> · 자세히 보기</summary>

- **Search index:** agents use Onyx's own search and indexing as it is to find the documents they need, quickly and accurately.
  > **검색 색인 활용:** Onyx의 검색과 색인 기능을 그대로 써서, 에이전트가 필요한 문서를 빠르고 정확하게 찾습니다.
- **Original documents and attachments:** connectors alone can't open images or the original document. The custom server keeps the documents as files of its own, so agents can open not only search results but also the original document, its images and its attachments.
  > **원본 문서와 첨부파일 열람:** 커넥터만으로는 이미지나 원본 문서를 열 수 없습니다. 커스텀 서버가 문서를 자체 파일로 관리해, 에이전트가 검색 결과뿐 아니라 원본 문서, 이미지, 첨부파일까지 직접 엽니다.
- **Write back:** what an agent learns while working is saved back as a document in one shared format, so the knowledge keeps building up when a session ends or another teammate's agent takes over.
  > **지식 재기록:** 에이전트가 일하며 새로 알게 된 것을 통일된 양식의 문서로 다시 저장해, 세션이 끝나거나 다른 팀원의 에이전트가 이어받아도 지식이 그대로 쌓입니다.

</details>

---

## 🌾 Doloc City

<a href="https://doloccity.com"><img src="assets/doloc-city.webp" width="100%" alt="Doloc City home page with search, calendar, items, recipes, monsters and residents"></a>

A fan guide and community site for the game *Doloc Town*, live at [doloccity.com](https://doloccity.com). Game data is extracted automatically and shown in 9 languages, with a map and a farm-layout simulator.
> 게임 *Doloc Town*의 팬 가이드 겸 커뮤니티 사이트입니다. [doloccity.com](https://doloccity.com)에서 바로 볼 수 있습니다. 게임 자료를 자동으로 추출해 9개 언어로 제공하며, 지도와 농장 배치 시뮬레이터가 있습니다.

<sub>Unofficial fan site. Game artwork belongs to its developer. · 비공식 팬 사이트이며, 게임 그림의 권리는 개발사에 있습니다.</sub>

## 🧪 Recent Projects (private repositories)
> 최근 프로젝트 (비공개 저장소)

Beyond mobile (iOS, Flutter), where I started, I used this agent system to finish real projects in web, backend and data processing, areas I never formally studied.
> 모바일(iOS, Flutter)에서 쌓은 경험을 바탕으로, 정식으로 배우지 않은 웹, 백엔드, 데이터 처리 영역까지 이 에이전트 시스템으로 실제 결과물을 완성했습니다.

| Project | Description | Stack |
|--------|-------------|-------|
| **fetchbook, doghouse** | Shared agent setup for every project: rules, review, bot identities and CI (see above)<br><sub>모든 프로젝트가 함께 쓰는 에이전트 작업 환경: 규칙, 리뷰, 봇 계정, CI (위 설명 참고)</sub> | Node.js, GitHub Actions, Claude Code |
| **onyx** | Document store and search index for agents, extended with a custom MCP server (see above)<br><sub>에이전트용 문서 보관소와 검색 인덱스, 커스텀 MCP 서버로 확장 (위 설명 참고)</sub> | Python, MCP, Onyx |
| **SocialBack** | Backs up social media posts and media to your own PC<br><sub>소셜 미디어 게시물과 미디어를 내 PC에 백업하는 도구</sub> | Python, FastAPI, React |
| **Doloc City** | Fan guide and community site for the game *Doloc Town*. Game data is extracted automatically and shown in 9 languages, with a map and a farm-layout simulator<br><sub>게임 *Doloc Town*의 팬 가이드 겸 커뮤니티 사이트. 게임 자료를 자동으로 추출해 9개 언어로 제공하며, 지도와 농장 배치 시뮬레이터 포함</sub> | Python, JavaScript |
| **ComfyUI Workflows** | Image and video generation workflows built from Python code and verified by actually running them<br><sub>Python 코드로 만들고 실제 실행으로 검증하는 이미지와 영상 생성 워크플로</sub> | Python |
| **Member Point System** | Membership point management with an admin dashboard, automatic point expiration and Excel data migration<br><sub>관리자 대시보드, 포인트 자동 소멸, 엑셀 데이터 이전을 갖춘 멤버십 포인트 관리 시스템</sub> | Next.js, TypeScript, PostgreSQL |

---

## 📱 Apps I've Worked On

<p align="center">
  <a href="https://apps.apple.com/kr/app/id1622149150"><img src="assets/apps/abc.webp" width="62" alt="ABC-MART" title="ABC-MART"></a>
  <a href="https://apps.apple.com/kr/app/id1472679606"><img src="assets/apps/art.webp" width="62" alt="A-RT" title="A-RT"></a>
  <a href="https://apps.apple.com/kr/app/id1622144454"><img src="assets/apps/gs.webp" width="62" alt="GRAND STAGE" title="GRAND STAGE"></a>
  <a href="https://apps.apple.com/kr/app/id1480466201"><img src="assets/apps/ots.webp" width="62" alt="ON THE SPOT" title="ON THE SPOT"></a>
  <a href="https://apps.apple.com/kr/app/id1466755724"><img src="assets/apps/oy.webp" width="62" alt="OLIVE YOUNG Global" title="OLIVE YOUNG Global"></a>
  <a href="https://apps.apple.com/kr/app/id1027284576"><img src="assets/apps/w-ko.webp" width="62" alt="W Shopping" title="W Shopping"></a>
  <a href="https://apps.apple.com/kr/app/id429151787"><img src="assets/apps/hp.webp" width="62" alt="Homeplus" title="Homeplus"></a>
  <a href="https://apps.apple.com/kr/app/id687619460"><img src="assets/apps/hns.webp" width="62" alt="Home&amp;Shopping" title="Home&amp;Shopping"></a>
  <a href="https://apps.apple.com/kr/app/id1037957914"><img src="assets/apps/sc.webp" width="62" alt="Samsung Card Shopping" title="Samsung Card Shopping"></a>
  <a href="https://apps.apple.com/kr/app/id1599229682"><img src="assets/apps/hc.webp" width="62" alt="Hyundai/Genesis Certified" title="Hyundai/Genesis Certified"></a>
  <a href="https://apps.apple.com/kr/app/id1174757125"><img src="assets/apps/tota.webp" width="62" alt="Tota Subway" title="Tota Subway"></a>
</p>

Client apps I have built, maintained or advised on, all on the App Store today. Tap an icon to open its store page. What I did on each one is in [Career](#career).
> 개발, 유지보수, 기술 자문으로 참여한 고객사 앱 가운데 지금 App Store에 있는 것들입니다. 아이콘을 누르면 스토어 페이지가 열립니다. 앱마다 맡은 일은 [경력](#career)에 있습니다.

## Career
> 경력

| Project | Description |
|--------|-------------|
| **NAVER** *(SocialApps, 3top)* | Ongoing *(project details confidential)*<br><sub>진행 중 (프로젝트 세부 내용 비공개)</sub> |
| **\*\*\*Log** | Automated log analysis, extraction and report generation *(details confidential)*<br><sub>로그 분석, 추출, 보고서 생성 자동화 (세부 내용 비공개)</sub> |
| **r\*\*\*\*-api** | API design for review analysis automation *(details confidential)*<br><sub>리뷰 분석 자동화 API 설계 (세부 내용 비공개)</sub> |
| **r\*\*\*-youtube** | Architecture design for YouTube review analysis automation *(details confidential)*<br><sub>YouTube 리뷰 분석 자동화 구조 설계 (세부 내용 비공개)</sub> |
| **Hyundai AutoEver - Used Car App** | Native iOS app for used car listings, API and shared modules integration<br><sub>중고차 매물 네이티브 iOS 앱, API 및 공통 모듈 연동</sub> |
| **ABC-MART / OTS / A-RT Apps / Grand-Stage App** | iOS hybrid app development with extensive web features<br><sub>웹 기능 비중이 큰 iOS 하이브리드 앱 개발</sub> |
| **Olive Young Global App** | iOS hybrid app with multilingual support and global release workflow<br><sub>다국어를 지원하는 iOS 하이브리드 앱, 글로벌 출시 프로세스</sub> |
| **W Shopping App** | Native video player + hybrid integration in shopping app<br><sub>쇼핑 앱의 네이티브 동영상 플레이어와 하이브리드 연동</sub> |
| **Home&Shopping App** | Hybrid maintenance and full UI refactor for shopping platform<br><sub>쇼핑 플랫폼 하이브리드 유지보수 및 UI 전면 개편</sub> |
| **TTA / Tota Subway App** | Native iOS app for subway complaints and real-time service<br><sub>지하철 민원 및 실시간 서비스 네이티브 iOS 앱</sub> |
| **RentOK (SKT)** | Internal iOS app for rental management with full native UI/UX<br><sub>렌탈 관리용 사내 iOS 앱, 전체 네이티브 UI/UX</sub> |
| **NimblerPad** | Architecture consulting for in-house iOS app<br><sub>사내 iOS 앱 구조 컨설팅</sub> |
| **Seoul Metro (Beacon)** | iOS location-based app using subway beacon positioning<br><sub>지하철 비콘 측위를 이용한 iOS 위치 기반 앱</sub> |
| **Homeplus 4.0 App** | Full redesign of iOS app with hybrid interface rebuild<br><sub>iOS 앱 전면 개편, 하이브리드 인터페이스 재구축</sub> |
| **Homeplus Clickstream** | Custom iOS integration of marketing and tracking scripts<br><sub>마케팅 및 트래킹 스크립트의 iOS 맞춤 연동</sub> |
| **Samsung Card Shopping App** | Native iOS app issue resolution and tech consulting<br><sub>네이티브 iOS 앱 이슈 해결 및 기술 컨설팅</sub> |
| **RemoteCamPlus (SkyMobis)** | Native IP camera viewer app for SkyMobis U.S. branch<br><sub>SkyMobis 미국 지사용 네이티브 IP 카메라 뷰어 앱</sub> |
| **EasyNetTouchHD** | IP camera viewer app for U.S. market (legacy)<br><sub>미국 시장용 IP 카메라 뷰어 앱 (레거시)</sub> |
| **NVT Client (Durumi)** | iOS Onvif client paired with custom Android/Linux server stack<br><sub>자체 Android/Linux 서버와 연동하는 iOS Onvif 클라이언트</sub> |

---

## 🚀 Current Focus

- 🤖 Making multi-agent development dependable through shared rules, cross-model review and clear accountability
  > 여러 에이전트가 함께 개발해도 믿을 수 있도록 공통 규칙, 교차 모델 리뷰, 책임 구분을 다듬고 있습니다.

- 📚 Building a document store that agents search, open and write back to
  > 에이전트가 검색하고, 열어 보고, 다시 기록하는 문서 보관소를 만들고 있습니다.

- 🧪 Experimenting with local AI: voice-cloning TTS and ComfyUI image workflows
  > 로컬 AI(음성 복제 TTS, ComfyUI 이미지 워크플로)를 실험하고 있습니다.

---

## 🧠 Tech Stack

### 🤖 AI Agents & Automation
![Claude Code](https://img.shields.io/badge/Claude%20Code-CLI%2C%20Desktop%2C%20Cloud-CC785C?logo=anthropic&logoColor=white)
![Claude Cowork](https://img.shields.io/badge/Claude-Cowork%2C%20Dispatch-CC785C?logo=anthropic&logoColor=white)
![Codex](https://img.shields.io/badge/OpenAI-Codex-412991?logo=openai&logoColor=white)
![Gemini](https://img.shields.io/badge/Google-Gemini-8E75B2?logo=googlegemini&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-Custom%20Servers-000000?logo=modelcontextprotocol&logoColor=white)
![Skills](https://img.shields.io/badge/Agent-Skills%2C%20Hooks%2C%20Plugins-CC785C)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2C%20Self--hosted-2088FF?logo=githubactions&logoColor=white)

### 🧑‍💻 Shipped with AI assistance
Stacks I haven't formally studied, but have shipped real work on with agents.
> 정식으로 배우지는 않았지만, 에이전트와 함께 실제 결과물을 만들어 낸 스택입니다.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-5FA04E?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-20232A?logo=react&logoColor=61DAFB)
![Android](https://img.shields.io/badge/Android-3DDC84?logo=android&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

### 📱 Mobile & Language
![Swift](https://img.shields.io/badge/Swift-F54A2A?logo=swift&logoColor=white)
![Objective-C](https://img.shields.io/badge/Objective--C-438CFC?logo=apple&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)

### 🗃️ Database & Storage
![SQLite](https://img.shields.io/badge/SQLite-003B57?logo=sqlite&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)

### 🎨 Generative Media
![ComfyUI](https://img.shields.io/badge/ComfyUI-1C1C1C?logoColor=white)
[![Krita](https://img.shields.io/badge/Krita-203759?logoColor=white)](https://krita.org)

<details>
<summary><b>Tools, collaboration and SDKs · 도구, 협업, SDK</b></summary>

### ⚙️ Tools I Use

![Xcode](https://img.shields.io/badge/Xcode-147EFB?logo=xcode&logoColor=white)
![Android Studio](https://img.shields.io/badge/Android%20Studio-3DDC84?logo=android-studio&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?logo=figma&logoColor=white)
![FigJam](https://img.shields.io/badge/FigJam-8E44AD?logo=figma&logoColor=white)
![Notion](https://img.shields.io/badge/Notion-000000?logo=notion&logoColor=white)
![Notion AI](https://img.shields.io/badge/Notion%20AI-000000?logo=notion&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

### 🧰 Version Control & Collaboration

![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white)
![SVN](https://img.shields.io/badge/Subversion-809CC9?logo=subversion&logoColor=white)
![Redmine](https://img.shields.io/badge/Redmine-B32024?logo=redmine&logoColor=white)
![Jira](https://img.shields.io/badge/Jira-0052CC?logo=jira&logoColor=white)

### 📦 SDK & Libraries Experience

![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
> Crashlytics, Analytics, Messaging(FCM)

- **Networking:** Alamofire, AFNetworking
- **Marketing & Analytics:** Braze, Airbridge, TMS, Fingerpush

</details>

---

## 🔗 Repositories

**Public**
- [**royal-dart-bone**](https://github.com/doggodking/royal-dart-bone): reusable Dart snippets
  > 다시 쓸 수 있는 Dart 코드 모음
- [**search_image**](https://github.com/doggodking/search_image): Flutter image search app built with MVVM and Clean Architecture
  > MVVM과 Clean Architecture로 만든 Flutter 이미지 검색 앱

The agent setup and recent projects above are in private repositories, mostly in the organization [**doggodking-company**](https://github.com/doggodking-company).
> 위의 에이전트 작업 환경과 최근 프로젝트는 비공개 저장소에 있으며, 대부분 **doggodking-company** 조직에 있습니다.

---

## 📫 Contact

Feel free to reach me via:
- GitHub Issues or Discussions
> GitHub Issues나 Discussions로 편하게 연락 주세요.

<!-- 방문자 수 카운터 -->
![Visitor Count](https://komarev.com/ghpvc/?username=doggodking&color=blue)
