<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img alt="Mayank / मयंक, CTO, Ur Next Door · Bengaluru. Rotating lines: one UI library for web and native apps; safe browsers for AI agents; MCP servers that never hand over the keys; retrieval that understands Hinglish." src="assets/header-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://urnextdoor.com"><img alt="urnextdoor.com" src="https://img.shields.io/badge/urnextdoor.com-24292f?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/mayank-urnextdoor"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-24292f?style=for-the-badge"></a>
  <a href="https://x.com/MayankQnAPe"><img alt="X: @MayankQnAPe" src="https://img.shields.io/badge/@MayankQnAPe-24292f?style=for-the-badge&logo=x&logoColor=white"></a>
</p>

I build open-source infrastructure that has to hold up in production: a design system that gives web and native apps the same components from one set of tokens, browsers that let agents read the web without being hijacked by it, MCP servers that hand agents tools without handing them the keys, and retrieval that understands how India actually types, Hinglish included.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
    <img alt="At a glance: 7 open-source projects, all public on GitHub; 1,400+ tests in the six AI tools (und-agentic-browser 626, karya-ai 510, 310 across slop-score, bharat-rag and mcp-kit); 20 of 20 prompt-injection test pages labelled by und-agentic-browser; 3 languages bharat-rag understands: Hindi, English and Hinglish." src="assets/stats-light.svg" width="100%">
  </picture>
</p>

<p>
  <a href="https://urnextdoor.com"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/now-dark.svg">
    <img alt="Now building: Ur Next Door, a community platform for Indian neighbourhoods and interest groups. On the side, in the open: UND UI, one design system for web and native apps, and tools for AI agents that ask a person before anything risky." src="assets/now-light.svg" width="100%">
  </picture></a>
</p>

## Just shipped: UND UI v0.2.0

<p>
  <a href="https://github.com/mayank-urnextdoor/und-ui"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-und-ui-dark.svg"><img alt="UND UI: one design system for web and native apps, from one set of design tokens. 118 web components, loaded only where a page uses them, React, Vue, Angular, Svelte and Solid wrappers, a no-JS CSS layer, Flutter, SwiftUI, Compose and React Native packages, six themes, WCAG 2.2 AA contrast checked in CI, Indic scripts first-class. v0.2.0, 12 packages on npm." src="assets/card-und-ui-light.svg" width="100%"></picture></a>
</p>

<p>
  <a href="https://github.com/mayank-urnextdoor/und-ui/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/mayank-urnextdoor/und-ui/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://www.npmjs.com/package/@und-ui/core"><img alt="npm @und-ui/core" src="https://img.shields.io/npm/v/@und-ui/core?label=%40und-ui%2Fcore"></a>
  <a href="https://www.npmjs.com/org/und-ui"><img alt="12 packages on npm under @und-ui" src="https://img.shields.io/badge/npm-12%20packages-cb3837"></a>
  <a href="https://github.com/mayank-urnextdoor/und-ui/blob/main/LICENSE"><img alt="Licence: MIT" src="https://img.shields.io/badge/licence-MIT-blue"></a>
</p>

Most UI libraries pick one platform and one framework. [UND UI](https://github.com/mayank-urnextdoor/und-ui) starts from a shared contract, design tokens plus a YAML spec per component, and builds every platform from it. v0.2.0, released on 2 December 2026, grows the web set from 41 to 118 components and lets a page load only the components it uses.

- **118 web components** (Lit 3) that work in any framework or none, with React, Vue, Angular, Svelte and Solid wrappers generated from one manifest, so they cannot drift apart. New in v0.2.0: layout primitives, content and typography, more inputs, overlays including a command palette, date and time (a calendar that reads and writes dd/mm/yyyy for `en-IN` and shows Hindi month names for `hi-IN`), navigation, data (tokenizer, multi-select, table row selection and column resize) and an AI chat kit whose Markdown renderer builds DOM nodes, never HTML strings.
- **Load only what you use:** a CDN autoloader under 2 kB gzip loads only the `<und-*>` tags on the page, every framework wrapper has per-component imports (`@und-ui/react/button`), and CSS and tokens come one file per component and per theme. CI bundles a one-component app for each wrapper and fails if it pulls in any other element ([how it works](https://github.com/mayank-urnextdoor/und-ui/blob/main/docs/performance.md)).
- **A no-JavaScript route** for PHP, Django, Rails and static sites (`@und-ui/css`), a Tailwind v4 preset and email-safe snippets.
- **One token source** in DTCG format, six themes, exported to CSS, Swift, Kotlin, Dart and React Native. Native packages for Flutter, SwiftUI, Jetpack Compose and React Native are real widgets, not web views (previews for now).
- **Checked, not claimed:** every documented colour pair in all 22 theme, mode and contrast combinations passes WCAG 2.2 AA in CI; axe and keyboard tests run in Chromium, Firefox and WebKit; a strict CSP with Trusted Types is tested in all three; the shared runtime has a 10.65 kB gzip budget.
- **Indic scripts are first-class:** self-hosted Noto fonts for nine Indic scripts, with line height and letter spacing set from the `lang` attribute.

Ships as 12 packages on [npm under `@und-ui`](https://www.npmjs.com/org/und-ui), from jsDelivr, through SwiftPM and JitPack, and as [GitHub releases](https://github.com/mayank-urnextdoor/und-ui/releases). It is an early 0.x release: APIs may still change, and there has been no manual screen reader pass yet.

## Projects at a glance

| Project | What it does | Status |
| --- | --- | --- |
| [**und-ui**](https://github.com/mayank-urnextdoor/und-ui) | One design system for web and native apps from one set of tokens | [v0.2.0](https://github.com/mayank-urnextdoor/und-ui/releases), on npm, early 0.x |
| [**und-agentic-browser**](https://github.com/mayank-urnextdoor/und-agentic-browser) | Browser layer for AI agents: cheapest engine per page, safety rules enforced outside the model | [v0.1.0](https://github.com/mayank-urnextdoor/und-agentic-browser/releases/tag/v0.1.0), early, release package (not on npm yet) |
| [**karya-ai**](https://github.com/mayank-urnextdoor/karya-ai) | AI agents for Indian small-business customer messages that ask the owner before anything risky | [v0.1.0](https://github.com/mayank-urnextdoor/karya-ai/releases/tag/v0.1.0), alpha; live connectors tested against mocks only |
| [**ai-pr-reviewer**](https://github.com/mayank-urnextdoor/ai-pr-reviewer) | GitHub Action that reviews pull requests with Claude and posts inline suggested fixes | [v1.0.1](https://github.com/mayank-urnextdoor/ai-pr-reviewer/releases/tag/v1.0.1), use as `@v1` |
| [**slop-score**](https://github.com/mayank-urnextdoor/slop-score) | Explainable, offline linter for AI-sounding prose: library, CLI, pre-commit hook and CI check | [v0.1.0](https://github.com/mayank-urnextdoor/slop-score/releases/tag/v0.1.0) |
| [**mcp-kit**](https://github.com/mayank-urnextdoor/mcp-kit) | TypeScript starter kit for MCP servers: scoped tokens, rate limits, typed tools, audit logs | No release yet; clone and build |
| [**bharat-rag**](https://github.com/mayank-urnextdoor/bharat-rag) | Q&A with citations over Indian public documents, asked in Hindi, English or Hinglish | No release yet; runs from source |

## What I build

- **Agent infrastructure.** Tools that let AI agents browse, call APIs and talk to customers, with the safety rules in code instead of in the prompt.
- **Open-source AI tooling.** Small, readable projects that run offline in tests and are honest about their limits.
- **Design systems.** One contract for every platform a product ships on, from server-rendered PHP to SwiftUI.
- **Indian languages first.** Devanagari, Hinglish and Indian scripts are a starting requirement, not an edge case.

## Open source

### Agents that act safely

Agents should be able to browse the web and answer a shop's customers without anyone having to trust the prompt.

<p>
  <a href="https://github.com/mayank-urnextdoor/und-agentic-browser"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-und-agentic-browser-dark.svg"><img alt="und-agentic-browser: a browser layer for AI agents that is cheap per page and hard to hijack, with an MCP server, library and CLI" src="assets/card-und-agentic-browser-light.svg" width="100%"></picture></a>
</p>

<p>
  <a href="https://github.com/mayank-urnextdoor/karya-ai"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-karya-ai-dark.svg"><img alt="karya-ai: AI agents that run customer messaging for Indian small businesses and ask the owner before anything risky" src="assets/card-karya-ai-light.svg" width="100%"></picture></a>
</p>

### Tools for builders

A starting point for MCP servers, and a reviewer that reads every pull request.

<p>
  <a href="https://github.com/mayank-urnextdoor/mcp-kit"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-mcp-kit-dark.svg"><img alt="mcp-kit: production starter kit for MCP servers" src="assets/card-mcp-kit-light.svg" width="50%"></picture></a><a href="https://github.com/mayank-urnextdoor/ai-pr-reviewer"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-ai-pr-reviewer-dark.svg"><img alt="ai-pr-reviewer: GitHub Action that reviews pull requests with Claude" src="assets/card-ai-pr-reviewer-light.svg" width="50%"></picture></a>
</p>

### Language and retrieval

One answers questions over Hindi and English documents, typed in any mix of the two; the other flags prose that reads like it came out of a model.

<p>
  <a href="https://github.com/mayank-urnextdoor/bharat-rag"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-bharat-rag-dark.svg"><img alt="bharat-rag: Hindi, English and Hinglish Q&A over Indian public documents" src="assets/card-bharat-rag-light.svg" width="50%"></picture></a><a href="https://github.com/mayank-urnextdoor/slop-score"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/card-slop-score-dark.svg"><img alt="slop-score: explainable linter for AI-sounding prose" src="assets/card-slop-score-light.svg" width="50%"></picture></a>
</p>

## See it run

An agent asks und-agentic-browser to type a password. It refuses until the user approves, then fills the field and keeps the value out of the snapshot:

<p align="center">
  <img alt="und-agentic-browser: CONFIRMATION REQUIRED with a summary and a single-use token; after approval the field is filled, the engine switches from lite to chromium, and the snapshot shows value=[REDACTED]" src="assets/demo-und-agentic-browser.svg" width="640">
</p>

<details>
<summary><b>bharat-rag</b>: a Hinglish question finds the right scheme in both English and Hindi documents</summary>
<p align="center">
  <img alt="bharat-rag answering a Hinglish question with sources from English and Hindi documents" src="assets/demo-bharat-rag.svg" width="640">
</p>
</details>

<details>
<summary><b>slop-score</b>: a launch post full of stock phrases scores 96 out of 100, with every hit explained</summary>
<p align="center">
  <img alt="slop-score report on an AI-styled launch post" src="assets/demo-slop-score.svg" width="640">
</p>
</details>

## Try one in a minute

Put UND UI on any HTML page, no install or build step:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@und-ui/tokens@0.1.0/dist/css/tokens.css" />
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@und-ui/css@0.1.0/dist/und.css" />
<script type="module" src="https://cdn.jsdelivr.net/npm/@und-ui/core@0.1.0/dist/all.js/+esm"></script>

<und-button variant="solid" tone="primary">Hello</und-button>
```

Score a Markdown file for AI-sounding phrases:

```bash
pip install git+https://github.com/mayank-urnextdoor/slop-score@v0.1.0
slop-score README.md
```

Fetch a page the way an agent sees it, from the prebuilt release package. The first run downloads dependencies, so it takes longer:

```bash
npx -y https://github.com/mayank-urnextdoor/und-agentic-browser/releases/download/v0.1.0/und-agentic-browser-0.1.0.tgz fetch https://example.com
```

## How I build

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/principles-dark.svg">
    <img alt="How I build: measured, not estimated; rules in code, not in prompts; secure by default; India is not an edge case." src="assets/principles-light.svg" width="100%">
  </picture>
</p>

Small beats clever. mcp-kit's core is under 1,000 lines, and you can read it in one sitting.

<p>
  <img alt="TypeScript, Python, Node.js, React, Vue, Angular, Svelte, Tailwind CSS, Flutter, Swift, Kotlin, PHP, MySQL, FastAPI, Docker, Linux, GitHub Actions" src="https://skillicons.dev/icons?i=ts,py,nodejs,react,vue,angular,svelte,tailwind,flutter,swift,kotlin,php,mysql,fastapi,docker,linux,githubactions&perline=9" height="88">
</p>

Day to day: the stack above, plus Lit web components and Jetpack Compose on the UI side, and the Claude API and Model Context Protocol on the AI side.

## Get in touch

If you work on agent safety, MCP servers, design systems or Indian-language NLP, I'd like to compare notes or collaborate. Open an issue on any repo above, or message me on [LinkedIn](https://www.linkedin.com/in/mayank-urnextdoor) or [X](https://x.com/MayankQnAPe).

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mayank-urnextdoor/mayank-urnextdoor/output/github-snake-dark.svg">
    <img alt="A snake eating the mayank-urnextdoor contribution graph, regenerated daily" src="https://raw.githubusercontent.com/mayank-urnextdoor/mayank-urnextdoor/output/github-snake.svg" width="100%">
  </picture>
</p>
