# Awesome Safe Developer Repositories

> **Multi-AI curated, safety-verified collection of the Top 20+ open-source GitHub repositories for building web apps, mobile/desktop software, UI/UX designs, developer tools, and creative projects.**

Most "awesome" lists suffer from dead links, archived tools, restrictive licenses, or unvetted hype. This repository cross-referenced **100 recommendations across 5 AI platforms** (**ChatGPT**, **DeepSeek**, **Claude Haiku 5.5**, **Perplexity**, and **Gemini**) and verified every candidate directly against live GitHub repository metrics, commit activity, licensing, and security advisories (verified **December 11, 2026**).

Every repository included here is **actively maintained**, **non-archived**, and **safe to use as a building block or reference**.

---

## Table of Contents

- [Master Top 20 Consensus Ranking](#master-top-20-consensus-ranking)
- [Deep-Dive by Category (What It Is & Why It Helps)](#deep-dive-by-category-what-it-is--why-it-helps)
  - [1. Website & UI/UX Design](#1-website--uiux-design)
  - [2. Software & App Development](#2-software--app-development)
  - [3. Developer Tools & Adding Capabilities](#3-developer-tools--adding-capabilities)
  - [4. Ideas, Creativity & Prototyping](#4-ideas-creativity--prototyping)
- [Recommended Project Starter Stacks](#recommended-project-starter-stacks)
- [Extended Safe Catalog (Ranks #21–45 + Active Successor)](#extended-safe-catalog-ranks-2145--active-successor)
- [Safety Audit: Removed Red-Flag Repos & Caveats](#safety-audit-removed-red-flag-repos--caveats)
- [How to Use This Repo](#how-to-use-this-repo)

---

## Master Top 20 Consensus Ranking

Ranked by **how many AIs independently recommended each repository** (ties broken by GitHub stars and active maintenance).

| Rank | Repository | AI Consensus | Category | Stars | License | Quick Summary |
| :---: | :--- | :---: | :--- | :---: | :--- | :--- |
| **1** | [`shadcn-ui/ui`](https://github.com/shadcn-ui/ui) | **5/5 AIs** | Design | 130.5k | MIT | Copy-paste accessible React + Tailwind UI components you own directly. |
| **2** | [`tailwindlabs/tailwindcss`](https://github.com/tailwindlabs/tailwindcss) | **5/5 AIs** | Design | 99.2k | MIT | Utility-first CSS framework for fast, consistent UI and design systems. |
| **3** | [`flutter/flutter`](https://github.com/flutter/flutter) | **4/5 AIs** | App Dev | 181.6k | BSD-3-Clause | Google's cross-platform Dart UI toolkit for mobile, web, and desktop. |
| **4** | [`vercel/next.js`](https://github.com/vercel/next.js) | **4/5 AIs** | App Dev | 144.1k | MIT | Full-stack React framework with App Router, SSR/SSG, and API routes. |
| **5** | [`tauri-apps/tauri`](https://github.com/tauri-apps/tauri) | **4/5 AIs** | App Dev | 113.6k | Apache-2.0 | Build small, fast desktop and mobile apps using web UIs + Rust core. |
| **6** | [`sindresorhus/awesome`](https://github.com/sindresorhus/awesome) | **3/5 AIs** | Ideas & Creativity | 551.0k | CC0-1.0 | Curated meta-directory of awesome lists across software and design. |
| **7** | [`public-apis/public-apis`](https://github.com/public-apis/public-apis) | **3/5 AIs** | Ideas & Creativity | 504.3k | MIT | Collective directory of free public APIs *(vet third-party endpoints first)*. |
| **8** | [`excalidraw/excalidraw`](https://github.com/excalidraw/excalidraw) | **3/5 AIs** | Ideas & Creativity | 137.3k | MIT | Infinite virtual whiteboard for wireframing, diagrams, and ideation. |
| **9** | [`supabase/supabase`](https://github.com/supabase/supabase) | **3/5 AIs** | App Dev | 116.0k | Apache-2.0 | Open-source Postgres backend with Auth, Storage, and Realtime APIs. |
| **10** | [`microsoft/playwright`](https://github.com/microsoft/playwright) | **3/5 AIs** | Dev Tools | 102.3k | Apache-2.0 | Reliable cross-browser E2E testing, automation, and UI screenshots. |
| **11** | [`storybookjs/storybook`](https://github.com/storybookjs/storybook) | **3/5 AIs** | Design | 92.0k | MIT | Isolated workshop for developing, documenting, and testing UI components. |
| **12** | [`vitejs/vite`](https://github.com/vitejs/vite) | **3/5 AIs** | Dev Tools | 84.6k | MIT | Fast frontend dev server and bundler for React, Vue, Svelte, and TS. |
| **13** | [`penpot/penpot`](https://github.com/penpot/penpot) | **3/5 AIs** | Design | 63.4k | MPL-2.0 | Open-source Figma alternative built natively on CSS, SVG, and Grid. |
| **14** | [`expo/expo`](https://github.com/expo/expo) | **3/5 AIs** | App Dev | 54.1k | MIT | React Native platform and build workflow for iOS, Android, and web. |
| **15** | [`processing/p5.js`](https://github.com/processing/p5.js) | **3/5 AIs** | Ideas & Creativity | 24.5k | LGPL-2.1 | Creative coding JavaScript library for generative visuals and sketches. |
| **16** | [`microsoft/vscode`](https://github.com/microsoft/vscode) | **2/5 AIs** | Dev Tools | 195.6k | MIT | Open-source IDE codebase and platform for building editor extensions. |
| **17** | [`mrdoob/three.js`](https://github.com/mrdoob/three.js) | **2/5 AIs** | Ideas & Creativity | 120.9k | MIT | Premier WebGL/WebGPU 3D graphics engine for interactive web experiences. |
| **18** | [`oven-sh/bun`](https://github.com/oven-sh/bun) | **2/5 AIs** | Dev Tools | 97.4k | MIT *(JSC LGPL-2)* | High-speed all-in-one JS/TS runtime, package manager, bundler, and test runner. |
| **19** | [`mermaid-js/mermaid`](https://github.com/mermaid-js/mermaid) | **2/5 AIs** | Ideas & Creativity | 91.4k | MIT | Text-to-diagram engine for flowcharts, ERDs, and sequence diagrams in Markdown. |
| **20** | [`junegunn/fzf`](https://github.com/junegunn/fzf) | **2/5 AIs** | Dev Tools | 85.0k | MIT | Ultra-fast CLI fuzzy finder for files, Git history, and terminal commands. |

---

## Deep-Dive by Category (What It Is & Why It Helps)

### 1. Website & UI/UX Design

1. **[`shadcn-ui/ui`](https://github.com/shadcn-ui/ui)** — *5/5 Consensus (ChatGPT, DeepSeek, Claude Haiku 5.5, Perplexity, Gemini)* · MIT
   - **What it is:** A collection of accessible, composable React components built on Radix UI and Tailwind CSS that copy directly into your codebase.
   - **Why it helps:** You own 100% of the component source code without fighting rigid third-party CSS overrides, letting you ship polished dashboards, SaaS interfaces, and landing pages rapidly.

2. **[`tailwindlabs/tailwindcss`](https://github.com/tailwindlabs/tailwindcss)** — *5/5 Consensus (ChatGPT, DeepSeek, Claude Haiku 5.5, Perplexity, Gemini)* · MIT
   - **What it is:** A utility-first CSS framework that compiles only the classes you actually use into minimal production CSS.
   - **Why it helps:** Keeps spacing, color palettes, typography, and responsive breakpoints consistent across your whole app while drastically speeding up UI iteration.

3. **[`storybookjs/storybook`](https://github.com/storybookjs/storybook)** — *3/5 Consensus (ChatGPT, DeepSeek, Perplexity)* · MIT
   - **What it is:** A frontend workshop for building, previewing, documenting, and visually testing UI components in isolation.
   - **Why it helps:** Prevents UI regressions across states (loading, empty, error, mobile, dark mode) and turns your components into a living design system. *(Keep updated to latest patched releases.)*

4. **[`penpot/penpot`](https://github.com/penpot/penpot)** — *3/5 Consensus (ChatGPT, Perplexity, Gemini)* · MPL-2.0
   - **What it is:** An open-source, self-hostable UI/UX design and interactive prototyping platform built around open web standards (SVG, CSS Grid/Flex).
   - **Why it helps:** Gives developers and designers a real open-source Figma alternative where design layouts and CSS tokens translate cleanly into frontend code.

---

### 2. Software & App Development

5. **[`flutter/flutter`](https://github.com/flutter/flutter)** — *4/5 Consensus (ChatGPT, DeepSeek, Claude Haiku 5.5, Perplexity)* · BSD-3-Clause
   - **What it is:** Google's open-source UI framework for building natively compiled iOS, Android, web, and desktop apps from a single Dart codebase.
   - **Why it helps:** Delivers pixel-consistent, 60/120fps custom interfaces across every screen size without maintaining separate native UI teams.

6. **[`vercel/next.js`](https://github.com/vercel/next.js)** — *4/5 Consensus (ChatGPT, Claude Haiku 5.5, Perplexity, Gemini)* · MIT
   - **What it is:** A full-stack React framework supporting App Router, Server Components, SSR/SSG, middleware, and API endpoints.
   - **Why it helps:** Handles routing, SEO, data mutations, and bundling out of the box—ideal for production websites, SaaS dashboards, and full-stack web apps.

7. **[`tauri-apps/tauri`](https://github.com/tauri-apps/tauri)** — *4/5 Consensus (ChatGPT, Claude Haiku 5.5, Perplexity, Gemini)* · Apache-2.0
   - **What it is:** A framework for packaging any web frontend (React, Svelte, Vue, Vite) into native Windows, macOS, Linux, iOS, and Android apps with a Rust backend.
   - **Why it helps:** Produces tiny, memory-efficient binaries compared to shipping a bundled browser runtime, with strong OS-level security permissions.

8. **[`supabase/supabase`](https://github.com/supabase/supabase)** — *3/5 Consensus (DeepSeek, Perplexity, Gemini)* · Apache-2.0
   - **What it is:** An open-source Firebase alternative built on PostgreSQL, bundling authentication, row-level security, file storage, edge functions, and realtime sync.
   - **Why it helps:** Eliminates weeks of backend boilerplate so you can launch production-ready user accounts, databases, and APIs quickly—cloud-hosted or self-hosted.

9. **[`expo/expo`](https://github.com/expo/expo)** — *3/5 Consensus (ChatGPT, DeepSeek, Gemini)* · MIT
   - **What it is:** A comprehensive React Native ecosystem, SDK, router, and cloud/local build toolchain for cross-platform mobile and web apps.
   - **Why it helps:** Lets React/TypeScript developers ship native iOS and Android apps using one language and unified navigation/device APIs.

---

### 3. Developer Tools & Adding Capabilities

10. **[`microsoft/playwright`](https://github.com/microsoft/playwright)** — *3/5 Consensus (ChatGPT, DeepSeek, Gemini)* · Apache-2.0
    - **What it is:** A cross-browser end-to-end testing and automation framework for Chromium, Firefox, and WebKit.
    - **Why it helps:** Catches broken flows, console errors, and layout bugs automatically before shipping, and doubles as a reliable browser automation toolkit.

11. **[`vitejs/vite`](https://github.com/vitejs/vite)** — *3/5 Consensus (ChatGPT, Perplexity, Gemini)* · MIT
    - **What it is:** Next-generation frontend build tool with instant hot-module replacement (HMR) and optimized production bundling.
    - **Why it helps:** Makes local frontend feedback near-instant and serves as the standard starter foundation for React, TypeScript, Svelte, and Vue projects.

12. **[`microsoft/vscode`](https://github.com/microsoft/vscode)** — *2/5 Consensus (Claude Haiku 5.5, Perplexity)* · MIT
    - **What it is:** The open-source core of Visual Studio Code, including extension APIs and language-server architecture.
    - **Why it helps:** Serves as both a reference blueprint for large-scale TypeScript/UI architecture and the platform for building custom developer extensions.

13. **[`oven-sh/bun`](https://github.com/oven-sh/bun)** — *2/5 Consensus (Perplexity, Gemini)* · MIT *(links LGPL-2 JavaScriptCore)*
    - **What it is:** An all-in-one JavaScript/TypeScript runtime, fast npm-compatible package manager, bundler, and built-in test runner.
    - **Why it helps:** Cuts install, test, and build times dramatically compared to legacy Node tooling while maintaining high ecosystem compatibility.

14. **[`junegunn/fzf`](https://github.com/junegunn/fzf)** — *2/5 Consensus (ChatGPT, Claude Haiku 5.5)* · MIT
    - **What it is:** A general-purpose command-line fuzzy finder written in Go.
    - **Why it helps:** Speeds up everyday terminal productivity—jump to files, search Git commits, pick branches, and recall shell history in keystrokes.

---

### 4. Ideas, Creativity & Prototyping

15. **[`sindresorhus/awesome`](https://github.com/sindresorhus/awesome)** — *3/5 Consensus (Claude Haiku 5.5, Perplexity, Gemini)* · CC0-1.0
    - **What it is:** The canonical index of curated "awesome" lists covering every programming language, UI pattern, dataset, and creative domain.
    - **Why it helps:** One of the fastest, highest-signal starting points whenever you need new project ideas, niche libraries, or inspiration in an unfamiliar field.

16. **[`public-apis/public-apis`](https://github.com/public-apis/public-apis)** — *3/5 Consensus (ChatGPT, Claude Haiku 5.5, Perplexity)* · MIT
    - **What it is:** A huge categorized directory of free public APIs across weather, finance, AI, media, games, health, and developer utilities.
    - **Why it helps:** Sparks side-project, SaaS, and hackathon mashup ideas immediately. *(Safety note: the GitHub list itself is safe, but always inspect each third-party API's HTTPS, auth, uptime, and pricing terms before integrating.)*

17. **[`excalidraw/excalidraw`](https://github.com/excalidraw/excalidraw)** — *3/5 Consensus (ChatGPT, Perplexity, Gemini)* · MIT
    - **What it is:** A collaborative virtual whiteboard with a clean hand-drawn aesthetic, plus an embeddable React component package.
    - **Why it helps:** Perfect for sketching website wireframes, user flows, and system architectures before writing a single line of code.

18. **[`processing/p5.js`](https://github.com/processing/p5.js)** — *3/5 Consensus (DeepSeek, Claude Haiku 5.5, Gemini)* · LGPL-2.1
    - **What it is:** A beginner-friendly yet expressive JavaScript creative coding library built around HTML5 Canvas.
    - **Why it helps:** Makes experimenting with generative backgrounds, interactive art, particles, and unconventional UI effects fast and fun.

19. **[`mrdoob/three.js`](https://github.com/mrdoob/three.js)** — *2/5 Consensus (Claude Haiku 5.5, Gemini)* · MIT
    - **What it is:** The standard JavaScript 3D library supporting WebGL and WebGPU rendering, shaders, lighting, and 3D model loaders.
    - **Why it helps:** Lets you elevate websites and apps with interactive 3D product viewers, data worlds, and memorable landing-page hero scenes.

20. **[`mermaid-js/mermaid`](https://github.com/mermaid-js/mermaid)** — *2/5 Consensus (ChatGPT, Gemini)* · MIT
    - **What it is:** A JavaScript tool that renders flowcharts, sequence diagrams, ERDs, and state graphs directly from Markdown-style text definitions.
    - **Why it helps:** Keeps architecture plans and README documentation version-controlled, readable in GitHub, and effortless to update.

---

## Recommended Project Starter Stacks

- **Modern Web App / SaaS:** Sketch in `excalidraw/excalidraw` or `penpot/penpot` -> Build with `vercel/next.js` + `tailwindlabs/tailwindcss` + `shadcn-ui/ui` -> Add `supabase/supabase` for auth & Postgres -> Verify with `microsoft/playwright`.
- **Interactive Creative Website / Portfolio:** Build with `vitejs/vite` + `tailwindlabs/tailwindcss` + `mrdoob/three.js` or `processing/p5.js` + `motiondivision/motion` + `lucide-icons/lucide`.
- **Cross-Platform Mobile App:** Choose `expo/expo` (React/TypeScript) or `flutter/flutter` (Dart) + `supabase/supabase`.
- **Lightweight Desktop App:** Pair `tauri-apps/tauri` + `vitejs/vite` + `shadcn-ui/ui`.

---

## Extended Safe Catalog (Ranks #21–45 + Active Successor)

All 26 additional repositories below also passed live GitHub verification on **2026-12-11** (active, non-archived, clear licensing):

### Honorable Mentions (2/5 AI Consensus)

| Rank | Repository | Category | Stars | License | What It Is & Why It Helps |
| :---: | :--- | :--- | :---: | :--- | :--- |
| **21** | [`withastro/astro`](https://github.com/withastro/astro) | App Dev | 64.7k | MIT | Content-first web framework shipping zero JS by default—great for ultra-fast landing pages, blogs, and docs. |
| **22** | [`usebruno/bruno`](https://github.com/usebruno/bruno) | Dev Tools | 48.8k | MIT | Offline-first, Git-friendly API testing client—stores collections as plain files right in your repo. |
| **23** | [`motiondivision/motion`](https://github.com/motiondivision/motion) | Design | 36.3k | MIT | Production animation library for React & JS—adds fluid layout transitions, gestures, and micro-interactions. |
| **24** | [`lucide-icons/lucide`](https://github.com/lucide-icons/lucide) | Design | 26.4k | ISC / MIT | Crisp, tree-shakable open-source icon set with consistent stroke styling across web frameworks. |

### Safe Single-AI Picks (#25–45 + Active OpenCode Successor)

- **Design:**
  - [`ant-design/ant-design`](https://github.com/ant-design/ant-design) (100.5k★ · MIT) — Enterprise-grade React UI component suite with dense tables, forms, and admin patterns.
  - [`chakra-ui/chakra-ui`](https://github.com/chakra-ui/chakra-ui) (40.8k★ · MIT) — Accessible, modular React UI system with style-prop ergonomics.
  - [`magicuidesign/magicui`](https://github.com/magicuidesign/magicui) (24.2k★ · MIT core) — Animated React/Tailwind landing-page components compatible with the shadcn registry.
  - [`radix-ui/primitives`](https://github.com/radix-ui/primitives) (19.8k★ · MIT) — Unstyled, WAI-ARIA compliant UI primitives for building your own custom design system.
- **App & Web Development:**
  - [`react/react-native`](https://github.com/react/react-native) (127.1k★ · MIT; moved from `facebook/react-native`) — Core framework for building native iOS & Android apps with React.
  - [`electron/electron`](https://github.com/electron/electron) (124.4k★ · MIT) — Mature cross-platform desktop framework for JavaScript, HTML, and CSS apps.
  - [`sveltejs/svelte`](https://github.com/sveltejs/svelte) (90.3k★ · MIT) — Compiler-first web UI framework producing lean runtime bundles.
- **Developer Tools & AI Coding:**
  - [`anomalyco/opencode`](https://github.com/anomalyco/opencode) (232.5k★ · MIT) — Active open-source terminal AI coding agent replacing archived `opencode-ai/opencode` *(run inside a sandbox/container and keep updated)*.
  - [`neovim/neovim`](https://github.com/neovim/neovim) (104.4k★ · Apache-2.0 / Vim) — Hyper-extensible Lua-scriptable modal code editor.
  - [`puppeteer/puppeteer`](https://github.com/puppeteer/puppeteer) (96.0k★ · Apache-2.0) — Headless Chrome/Firefox automation for scraping, PDF generation, and UI checks.
  - [`jesseduffield/lazygit`](https://github.com/jesseduffield/lazygit) (84.5k★ · MIT) — Interactive terminal UI for staging, rebasing, and inspecting Git diffs fast.
  - [`hoppscotch/hoppscotch`](https://github.com/hoppscotch/hoppscotch) (81.1k★ · MIT repo) — Open-source web & self-hostable API development workspace.
  - [`coder/code-server`](https://github.com/coder/code-server) (80.1k★ · MIT) — Run VS Code on a remote server and access it securely from any browser.
  - [`BurntSushi/ripgrep`](https://github.com/BurntSushi/ripgrep) (71.1k★ · Unlicense / MIT) — Blazing-fast recursive text search CLI for large codebases.
  - [`prettier/prettier`](https://github.com/prettier/prettier) (52.8k★ · MIT) — Opinionated multi-language code formatter for consistent style.
  - [`TanStack/query`](https://github.com/TanStack/query) (50.9k★ · MIT) — Async server-state caching, retries, and request deduplication for React & TS apps.
  - [`Aider-AI/aider`](https://github.com/Aider-AI/aider) (50.4k★ · Apache-2.0; last push `2026-05-22`) — Git-native terminal AI pair programmer (bring-your-own API key).
  - [`sharkdp/fd`](https://github.com/sharkdp/fd) (45.5k★ · Apache-2.0) — Fast, ergonomic CLI file finder alternative to `find`.
  - [`biomejs/biome`](https://github.com/biomejs/biome) (26.4k★ · MIT / Apache-2.0) — Ultra-fast Rust-based linter and formatter replacing ESLint + Prettier setups.
- **Ideas, Learning & Design Assets:**
  - [`EbookFoundation/free-programming-books`](https://github.com/EbookFoundation/free-programming-books) (403.6k★ · CC-BY-4.0) — Massive multi-language index of free programming books and courses.
  - [`trekhleb/javascript-algorithms`](https://github.com/trekhleb/javascript-algorithms) (196.8k★ · MIT) — Illustrated JavaScript algorithms and data structures reference.
  - [`bradtraversy/design-resources-for-developers`](https://github.com/bradtraversy/design-resources-for-developers) (67.6k★ · MIT) — Curated directory of free stock photos, fonts, icons, color tools, and UI assets.

---

## Safety Audit: Removed Red-Flag Repos & Caveats

To keep this toolkit reliable and safe, the following nominated repositories were **excluded** during live verification on **2026-12-11**:

### Removed Red Flags (Do Not Use)
- **`joaorrios/awesome-ai-design`** — Only 1 star, single author, **no open-source license**.
- **`SpaceZephyr/awesome-design-for-agents`** — Created 2 days prior (`2026-12-09`) with only 71 stars; unvetted AI agent skill/prompt pack (unreviewed prompt packs carry prompt-injection risk).
- **`GoogleChromeLabs/ProjectVisBug`** — **Archived** (`archived: true`), discontinued.
- **`opencode-ai/opencode`** — **Archived** since September 2025 (replaced by [`anomalyco/opencode`](https://github.com/anomalyco/opencode)).
- **`goabstract/Awesome-Design-Tools`** — **Unmaintained** (no pushes since `2024-07-28`, high link-rot risk).

### License / Redirect Caveats (Read Before Using Commercially)
- **`tldraw/tldraw`** — Source-available SDK license: free in local dev or hobby apps with visible watermark; commercial production apps require a paid license key (`excalidraw/excalidraw` is MIT and ranked above).
- **`DavidHDev/react-bits`** — Uses **MIT + Commons Clause**, restricting commercial resale/redistribution of component collections.
- **`nilbuild/developer-roadmap`** *(redirected from `kamranahmedse/developer-roadmap`)* — Custom restrictive license for personal learning only; redistributing files or graphics is prohibited.
- **`Chalarangelo/30-seconds-of-code`** *(redirected from `30-seconds/30-seconds-of-code`)* — Prior `30-seconds` organization repos were archived; reference the `Chalarangelo` repo directly.

---

## How to Use This Repo

1. **Star or Bookmark** this repository as your starting index whenever kicking off a new app, website, or design project.
2. **Pick one stack** from [Recommended Project Starter Stacks](#recommended-project-starter-stacks) rather than mixing overlapping frameworks.
3. **Follow standard supply-chain hygiene:** pin versions in lockfiles, keep self-hosted tools (`penpot`, `supabase`) and CLI runtimes (`bun`, `playwright`) updated against `SECURITY.md` advisories, and vet third-party APIs found via `public-apis`.

---

*Curated by Ankit Kumar (`@Madryon`) · Verified December 11, 2026 · MIT Licensed.*
