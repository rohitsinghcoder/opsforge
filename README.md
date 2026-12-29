<div align="center">

# OpsForge

**Interactive 3D creative studio & developer playground for Echo Studio — built with React 19, Three.js (R3F), Convex, Clerk, Sandpack, and Gemini 2.5 Flash.**

<p>
  <a href="https://gem-one-iota.vercel.app">
    <img src="https://img.shields.io/badge/Live_Demo-gem--one--iota.vercel.app-c4ff0e?style=flat-square&logo=vercel&logoColor=000000" alt="Live Demo" />
  </a>
  <a href="LICENSE">
    <img src="https://img.shields.io/badge/License-MIT-blue?style=flat-square" alt="MIT License" />
  </a>
  <img src="https://img.shields.io/badge/React-19-61dafb?style=flat-square&logo=react&logoColor=000000" alt="React 19" />
  <img src="https://img.shields.io/badge/Three.js-R3F-000000?style=flat-square&logo=threedotjs&logoColor=ffffff" alt="Three.js R3F" />
  <img src="https://img.shields.io/badge/Backend-Convex_+_Clerk-6c47ff?style=flat-square" alt="Convex and Clerk" />
  <img src="https://img.shields.io/badge/AI-Gemini_2.5_Flash-4285f4?style=flat-square&logo=googlegemini&logoColor=ffffff" alt="Gemini 2.5 Flash" />
</p>

<p>
  <a href="#overview">Overview</a> ·
  <a href="#interface-tour">Interface Tour</a> ·
  <a href="#highlights">Highlights</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#routes--commands">Routes &amp; Commands</a> ·
  <a href="#getting-started">Getting Started</a>
</p>

<a href="docs/screens/cover.webp">
  <img src="docs/screens/cover.webp" width="100%" alt="OpsForge showcase preview displaying The Forge 3D particle nebula scene inside Echo Studio" />
</a>

<sub>
  Local previews of the 3D interface with sample backend state ·
  <a href="https://gem-one-iota.vercel.app">Launch Live Demo ↗</a> ·
  <a href="https://rohit-singh-dev.vercel.app/#project/opsforge">View OpsForge in Portfolio ↗</a>
</sub>

</div>

---

## Overview

**OpsForge** (branded in-app as **Echo Studio**) is a full-stack interactive portfolio and creative engineering workspace. It pairs real-time WebGL scenes—a pointer-reactive morphing core, a 6-planet 3D orbital navigator, and a 10,000-particle interactive nebula—with live Blueprint diagnostics, an AI-powered Sandpack React code playground, a voice-enabled `Echo-1` command terminal, and a Clerk-authenticated project builder and GitHub repository analyzer backed by Convex.

## Interface Tour

<table>
  <tr>
    <td colspan="2" align="center" valign="top">
      <a href="docs/screens/ops-home.webp">
        <img src="docs/screens/ops-home.webp" width="100%" alt="Echo Studio home landing page with morphing 3D background sphere, navigation header, live FPS telemetry pill, and magnetic Explore button" />
      </a>
      <br />
      <sub><b>Studio Home</b> — Landing interface featuring the pointer-reactive morphing 3D sphere, live FPS/frame-time telemetry HUD, mode toggles, and magnetic Explore trigger.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="docs/screens/ops-navigate.webp">
        <img src="docs/screens/ops-navigate.webp" width="100%" alt="3D Solar System orbital navigator mapping Works, Archive, Ideas, Playground, Contact, and Vault as clickable orbiting planets with an Orbital Registry legend" />
      </a>
      <br />
      <sub><b>3D Solar System Navigation</b> — Orbital map rendering each route as a distinct geometric planet with cubic-eased camera fly-to navigation and an Orbital Registry legend.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="docs/screens/ops-forge.webp">
        <img src="docs/screens/ops-forge.webp" width="100%" alt="The Forge 3D particle nebula with 10,000 spiral galaxy particles, drag-to-rotate, and scroll-to-zoom controls" />
      </a>
      <br />
      <sub><b>The Forge</b> — 10,000-particle 4-arm spiral nebula with real-time pointer black-hole swirl/repulsion physics, drag-to-rotate, and scroll-to-zoom controls.</sub>
    </td>
  </tr>
</table>

## Highlights

- **Interactive 3D WebGL Scenes (React Three Fiber & Drei)**
  - **Morphing Background Core**: Pointer-reactive `MeshDistortMaterial` sphere with subtle parallax that flips to a `#c4ff0e` wireframe in Blueprint mode; includes a header **Low Power Mode** toggle to unmount the background canvas on demand.
  - **3D Solar System Navigator (`/navigate`)**: Six orbiting planets (`Works`, `Archive`, `Ideas`, `Playground`, `Contact`, `Vault`) around a distorting sun inside a 1,200-star starfield, with adaptive DPR, lock-state indicator for `/vault`, and eased camera fly-to transitions.
  - **The Forge (`/forge`)**: 10,000 additive-blended vertices distributed across a 4-arm spiral galaxy (`#ff6030` core to `#1b3984` rim) responding to pointer proximity with tangential swirl, radial deflection, and anchor spring-back.
- **Blueprint Diagnostics & Session Telemetry**
  - Toggle Blueprint mode via `/blueprint` or the header switch to activate wireframe renders, a hovering component metadata HUD with SVG tether lines (`BlueprintMetadata`), live 3D pointer coordinates and an SVG velocity sparkline (`useVelocityTracker`), plus a 10×10 Canvas session interaction heatmap (`HeatmapOverlay`).
  - Always-on `requestAnimationFrame` FPS, rolling average, and frame-time overlay (`FpsCounter`).
- **Echo-1 Command Palette & Voice Chat (`Cmd/Ctrl + K`)**
  - Focus-trapped terminal overlay with `Tab` autocomplete, arrow-key navigation, 14 slash commands, a 3-stage `/override` breach sequence (`STATUS_RESYNC`), and multi-turn `/ask` queries powered by `gemini-2.5-flash` grounded in live Convex project records.
  - Optional voice mode using browser Web Speech Recognition (`SpeechRecognition` / `webkitSpeechRecognition`) paired with server-side ElevenLabs TTS (`eleven_multilingual_v2`) and automatic fallback to browser `speechSynthesis`.
- **Live AI Code Playground (`/playground`)**
  - In-browser React + Tailwind CSS editor and live preview powered by Sandpack (`@codesandbox/sandpack-react`), paired with quick-start component presets and iterative natural-language edits via `Echo-1`.
  - Validates generated JSX before mounting and automatically reverts to the last working snapshot if AI output is malformed.
- **Project Workflows & GitHub Repository Analysis**
  - **AI Idea Generator (`/ideas`)**: Generates structured project concepts (stack, file tree, implementation steps) by skills, complexity (`beginner`, `intermediate`, `advanced`), and category, with one-click prefill into `/builder`.
  - **Project Builder (`/builder`) & Shareable Pages (`/p/:slug`)**: 4-step creator (`IDENTITY_MATRIX`, `STACK_CONFIG`, `VISUAL_ASSETS`, `COMPILE_&_DEPLOY`) with live preview card, visibility modes (`public`, `unlisted`, `private`), and session-deduplicated view counting.
  - **My Projects (`/my-projects`) & Vault (`/vault`)**: Authenticated workspace combining user-built showcase cards, Clerk-linked GitHub public repositories with Gemini architecture analysis (`analyzeGitHubRepo`), and an edge-scrolled horizontal case-study vault.
- **Server-Side Secrets, Auth & Rate Limiting**
  - All Gemini and ElevenLabs requests execute exclusively in Convex actions—no third-party AI keys reach the browser.
  - Enforces Clerk JWT validation (`convex/auth.config.ts`), ownership checks on user projects, admin-only mutations/queries for seeding and logs, and fixed-window Convex rate limits (`api_rate_limits`) across AI, speech, analytics, and logging actions.

## Architecture

```mermaid
flowchart LR
    subgraph Client["Frontend (React 19 + TypeScript + Vite)"]
        UI["Router & Lazy-Loaded Pages"]
        R3F["3D Scenes (Morphing Core / Solar Nav / Forge)"]
        HUD["Blueprint HUD (Metadata / FPS / Heatmap)"]
        SP["Sandpack Editor (React + Tailwind)"]
        CMD["Echo-1 Terminal (Cmd+K & Web Speech API)"]
    end

    subgraph Auth["Identity"]
        CLERK["Clerk Auth (JWT: convex + GitHub OAuth)"]
    end

    subgraph Backend["Convex Backend"]
        DB[("Convex DB (projects, users, user_projects, interactions, logs)")]
        RL["Fixed-Window Rate Limiter"]
        ACT["Server Actions (convex/ai.ts)"]
    end

    subgraph External["External APIs"]
        GEMINI["Google Gemini (gemini-2.5-flash)"]
        ELEVEN["ElevenLabs TTS (eleven_multilingual_v2)"]
        GH["GitHub REST API"]
    end

    UI --> R3F
    UI --> HUD
    UI --> SP
    UI --> CMD
    Client <-->|"Session & JWT"| CLERK
    Client <-->|"Queries & Mutations"| DB
    Client -->|"AI & TTS Actions"| ACT
    ACT --> RL
    RL --> DB
    ACT --> GEMINI
    ACT --> ELEVEN
    ACT --> GH
    CLERK -.->|"JWT Issuer Verify"| Backend
```

### Data & Performance Notes

- **Code Splitting**: Heavy views (`Playground`, `SolarNavigator`, `IdeaForge`, `IdeaGenerator`, `MyProjects`, `ProjectBuilder`, `SharedProject`) are lazy-loaded via `React.lazy`, and `vite.config.ts` splits `three` / `@react-three` and `@codesandbox/sandpack-react` into dedicated manual chunks.
- **Session Analytics**: `useConvexSync` syncs signed-in Clerk profiles into `users` and tracks route views (`page_views`). `useHeatmapTracking` throttles pointer movement (`1000ms`), buffers up to `20` moves per flush, and persists clicks/moves to Convex `interactions` capped at `500` interactions per session.
- **Portfolio Catalog**: Showcase items in `/works`, `/archive`, and `/vault` are read from the Convex `projects` table (reference seed dataset lives in `src/data/projects.ts` and can be loaded via the admin-guarded `projects:seed` mutation).

## Routes & Commands

### Application Routes

| Route | View | Access |
| :--- | :--- | :--- |
| `/` | Studio Home landing with boot transition into `/navigate` | Public |
| `/navigate` | 3D Solar System orbital navigator | Public |
| `/forge` | The Forge 3D particle nebula | Public |
| `/works` | Selected projects grid with Blueprint wireframe overlays | Public |
| `/works/:slug` | Case study detail view with schematic toggle | Public |
| `/archive` | Chronological index of portfolio entries | Public |
| `/ideas` | AI project idea generator with `/builder` handoff | Public |
| `/playground` | Live Sandpack React editor + `Echo-1` code assistant | Public |
| `/contact` | Studio details & client-validated inquiry form | Public |
| `/p/:slug` | Shared user-created project page with view counter | Public / Unlisted |
| `/vault` | Horizontal edge-scrolled Project Vault explorer | Signed-in |
| `/my-projects` | Saved creations + GitHub repos with AI repo analysis | Signed-in |
| `/builder`, `/builder/:id` | 4-step Project Builder (create & edit) | Signed-in |

### Command Palette (`Cmd/Ctrl + K`)

Supports `Tab` completion, `↑`/`↓` command browsing, and `Esc` to dismiss.

| Category | Commands |
| :--- | :--- |
| **Navigation** | `/home`, `/works`, `/archive`, `/ideas`, `/playground`, `/navigate`, `/forge`, `/contact`, `/vault`, `/github` *(routes to `/my-projects`)*, `/builder` |
| **Diagnostics & AI** | `/blueprint` *(toggle debug HUD)*, `/ask <query>` *(chat with Echo-1)*, `/override` *(initiate breach/resync sequence)* |

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, TypeScript 5.9, Vite 7, React Router 7, Tailwind CSS v4, Framer Motion, Lucide Icons |
| **3D Graphics** | Three.js, React Three Fiber (`@react-three/fiber`), Drei (`@react-three/drei`) |
| **Code Sandbox** | Sandpack (`@codesandbox/sandpack-react`) |
| **Backend & Auth** | Convex (reactive DB, actions, rate limiting), Clerk (`@clerk/clerk-react`) |
| **AI & Voice** | Google Gemini API (`gemini-2.5-flash`), ElevenLabs TTS (`eleven_multilingual_v2`), Web Speech API |
| **Testing & Tooling** | Vitest, Testing Library (`@testing-library/react`, `jest-dom`), jsdom, ESLint 9 |

## Getting Started

### Prerequisites

- **Node.js 18+** and npm
- A **[Clerk](https://clerk.com)** application (for authentication & optional GitHub OAuth)
- A **[Convex](https://www.convex.dev)** deployment
- A **[Google AI Studio](https://aistudio.google.com)** `GEMINI_API_KEY` (required for AI features)
- Optional: An **[ElevenLabs](https://elevenlabs.io)** `ELEVENLABS_API_KEY` for neural voice synthesis

### 1. Clone & Install

```bash
git clone https://github.com/rohitsinghcoder/opsforge.git
cd opsforge
npm install
```

### 2. Configure Client Environment

Copy `.env.example` to `.env.local` and supply your Clerk publishable key and Convex deployment URL:

```bash
cp .env.example .env.local
```

```env
VITE_CLERK_PUBLISHABLE_KEY=pk_test_...
CONVEX_DEPLOYMENT=dev:your-deployment-slug
VITE_CONVEX_URL=https://your-deployment.convex.cloud
```

### 3. Configure Clerk & Convex Server Variables

1. In the **Clerk Dashboard**, create a JWT template named **`convex`** (using the Convex preset) and copy your **Clerk Frontend API URL** (Issuer domain).
2. Enable **GitHub** as a social connection in Clerk if you want repository listing on `/my-projects`.
3. Set the required server-side environment variables on your Convex deployment:

```bash
npx convex env set CLERK_JWT_ISSUER_DOMAIN "https://your-instance.clerk.accounts.dev"
npx convex env set GEMINI_API_KEY "your_gemini_api_key"
# Optional — falls back to browser speechSynthesis if omitted
npx convex env set ELEVENLABS_API_KEY "your_elevenlabs_api_key"
```

### 4. Start Local Development

Run the Convex dev backend and Vite dev server in separate terminals:

```bash
# Terminal 1 — sync Convex schema & functions
npx convex dev

# Terminal 2 — start Vite frontend
npm run dev
```

> [!NOTE]
> - **`/my-projects` GitHub tab** requires a Clerk account signed in with GitHub OAuth connected.
> - **Convex auth** requires `CLERK_JWT_ISSUER_DOMAIN` in your Convex environment to match your Clerk Frontend API URL (`convex/auth.config.ts`).
> - **Seeding sample works**: New Convex deployments start with an empty `projects` table. To populate the sample showcase entries defined in `src/data/projects.ts`, promote your user's `role` to `"admin"` in the Convex dashboard and invoke `projects:seed`.
> - **Contact form**: `/contact` performs client-side validation and displays a simulated confirmation state rather than dispatching outbound email.

## Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Run TypeScript project build (`tsc -b`) and Vite production bundle |
| `npm run preview` | Preview the production bundle locally |
| `npm run lint` | Run ESLint across the repository |
| `npm run test` | Execute unit tests with Vitest (`vitest run`) |

## Project Structure

<details>
<summary>Expand directory layout</summary>

```text
opsforge/
├── convex/                     # Convex schema, auth, rate limits & AI actions
│   ├── ai.ts                   # askEcho, generateProjectIdea, generatePlaygroundCode, analyzeGitHubRepo, synthesizeSpeech
│   ├── auth.config.ts          # Clerk JWT provider config
│   ├── heatmap.ts              # Batched interaction storage & 10x10 heatmap aggregation
│   ├── logs.ts                 # Rate-limited system logs & breach counter
│   ├── projects.ts             # Portfolio projects queries & admin-gated seed mutation
│   ├── schema.ts               # 10 Convex tables and indexes
│   ├── user_projects.ts        # User-built project CRUD, validation & view tracking
│   ├── users.ts                # Clerk profile sync, favorites & page view tracking
│   └── lib/                    # Auth helpers, Gemini client, GitHub fetch utils, rate limiter
├── docs/screens/               # Curated WebP showcase screenshots
├── src/
│   ├── components/
│   │   ├── 3d/                 # MorphingObject, SolarSystem, Planet, OrbitRing, ParticleForge
│   │   ├── builder/            # 4-step Project Builder steps & live PreviewCard
│   │   ├── layout/             # Layout, Header, CommandPaletteOverlay, SystemBackground, SystemBreach, ProtectedRoute
│   │   └── ui/                 # BlueprintMetadata, HeatmapOverlay, FpsCounter, CustomCursor, MagneticButton, TechSelector
│   ├── contexts/               # BlueprintContext, SessionHeatmapContext, ToastContext
│   ├── data/projects.ts        # Reference portfolio project seed data
│   ├── hooks/                  # useCommandPalette, usePlaygroundAI, useVoiceChat, useHeatmapTracking, useConvexSync, ...
│   ├── pages/                  # Route views (Home, SolarNavigator, IdeaForge, Works, Playground, ProjectBuilder, ...)
│   ├── services/voice.ts       # Web Speech Recognition & audio/TTS playback
│   └── utils/                  # Client/session ID helpers & Sandpack starter templates
├── .env.example                # Client & Convex env var reference
├── vite.config.ts              # Path aliases & manual chunks (three, sandpack)
└── vitest.config.ts            # Vitest + jsdom test configuration
```

</details>

## License

MIT — see [LICENSE](LICENSE).
