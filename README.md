# Gem - Echo Studio Portfolio

A futuristic, interactive portfolio site for Echo Studio with 3D visuals, blueprint diagnostics, an AI command palette, a live code playground, and Convex-backed analytics.

**Live Demo:** [gem-one-iota.vercel.app](https://gem-one-iota.vercel.app)

<p align="center">
  <a href="docs/screens/cover.webp">
    <img src="docs/screens/cover.webp" width="720" alt="OpsForge showcase preview displaying The Forge 3D particle nebula scene inside Echo Studio" />
  </a>
</p>

Local previews of the 3D interface with sample backend state. The navigation view shows the project areas as planets. [View OpsForge in the portfolio ↗](https://rohit-singh-dev.vercel.app/#project/opsforge)

<table>
  <tr>
    <td width="50%" align="center" valign="top">
      <a href="docs/screens/ops-home.webp">
        <img src="docs/screens/ops-home.webp" width="100%" alt="Echo Studio home landing page with interactive 3D background sphere, navigation header, FPS telemetry bar, and Explore button" />
      </a>
      <br />
      <sub><strong>Studio Home</strong> — Landing view with the morphing 3D sphere, top navigation, and live FPS HUD.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <a href="docs/screens/ops-navigate.webp">
        <img src="docs/screens/ops-navigate.webp" width="100%" alt="3D Solar System orbital navigator mapping Works, Archive, Ideas, Playground, Contact, and Vault as clickable planets" />
      </a>
      <br />
      <sub><strong>3D Solar System Navigation</strong> — Orbital map presenting each project area as an interactive planet with an Orbital Registry legend.</sub>
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center" valign="top">
      <a href="docs/screens/ops-forge.webp">
        <img src="docs/screens/ops-forge.webp" width="440" alt="The Forge 3D particle nebula workspace with drag-to-rotate and scroll-to-zoom controls" />
      </a>
      <br />
      <sub><strong>The Forge</strong> — Interactive React Three Fiber particle nebula with drag-to-rotate and scroll-to-zoom exploration.</sub>
    </td>
  </tr>
</table>

## Highlights
- 3D morphing background sphere, Solar System navigator, and Particle Idea Forge built with React Three Fiber and Framer Motion.
- Blueprint mode with grid overlay, component metadata HUD, and interaction heatmap.
- Command palette (Cmd/Ctrl+K) with route navigation, `/ask` AI assistant, and `/override` breach sequence.
- Interactive AI Code Playground powered by Sandpack, plus AI Idea Generator and voice chat support.
- Project Vault with horizontal scroll explorer, detailed case studies, Project Builder, and shareable project links.
- Clerk authentication with protected routes and GitHub-linked "My Projects" with AI repository analysis.
- Convex backend for project data, user tracking, system logs, rate limiting, and heatmap interactions.

## Routes
- `/` Home landing.
- `/vault` Project Vault (signed-in only).
- `/works` Works grid of projects.
- `/works/:slug` Project detail.
- `/archive` Timeline-style project list.
- `/contact` Contact form.
- `/ideas` AI Idea Generator.
- `/navigate` 3D Solar System navigator.
- `/forge` 3D Particle Idea Forge.
- `/playground` Live Sandpack code playground with AI assistant.
- `/my-projects` GitHub repositories + AI analysis (signed-in only).
- `/builder` and `/builder/:id` Project Builder (signed-in only).
- `/p/:slug` Shared project page.

## Command palette
Open with Cmd/Ctrl+K.
Commands: `/home`, `/vault`, `/works`, `/archive`, `/contact`, `/github`, `/ideas`, `/builder`, `/playground`, `/navigate`, `/forge`, `/blueprint`, `/ask`, `/override`.

## Data flow
- Projects are seeded from `src/data/projects` into Convex on first load if empty.
- Page views and heatmap interactions are tracked per session.
- System events like breaches and AI queries are logged.

## Tech stack
- React 19 + TypeScript + Vite
- React Router
- Tailwind CSS v4
- React Three Fiber + Drei + Three.js
- Framer Motion
- Sandpack (`@codesandbox/sandpack-react`)
- Clerk (auth)
- Convex (database + analytics)
- Google Gemini (AI assistant, playground & repo analysis)
- Vitest (unit tests)

## Local development
1. Install dependencies:
   `npm install`
2. Create a `.env.local` (see `.env.example`) with:
   ```
   VITE_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
   VITE_CONVEX_URL=your_convex_deployment_url
   ```
3. Start the dev server:
   `npm run dev`

4. Configure Convex server env vars:
   ```
   CLERK_JWT_ISSUER_DOMAIN=https://your-clerk-frontend-api
   GEMINI_API_KEY=your_gemini_api_key
   ELEVENLABS_API_KEY=your_elevenlabs_api_key
   ```
   Set them with `npx convex env set ...` on the deployment you are using.

5. In Clerk, create a JWT template named `convex`.

## Scripts
- `npm run dev` - start Vite
- `npm run build` - typecheck + build
- `npm run preview` - preview build
- `npm run lint` - lint code
- `npm run test` - run Vitest unit tests

## Notes
- `/my-projects` requires a Clerk user with GitHub OAuth connected.
- Convex auth requires `convex/auth.config.ts` to match your Clerk Frontend API URL.

## License
MIT — see [LICENSE](LICENSE).
