<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <img alt="Mayank / मयंक, CTO, Ur Next Door · Bengaluru. Rotating lines: safe browsers for AI agents; MCP servers that never hand over the keys; retrieval that understands Hinglish." src="assets/header-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://urnextdoor.com"><img alt="urnextdoor.com" src="https://img.shields.io/badge/urnextdoor.com-24292f?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/mayank-urnextdoor"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-24292f?style=for-the-badge"></a>
  <a href="https://x.com/MayankQnAPe"><img alt="X: @MayankQnAPe" src="https://img.shields.io/badge/@MayankQnAPe-24292f?style=for-the-badge&logo=x&logoColor=white"></a>
</p>

I build the plumbing that makes LLMs useful in production: browsers that let agents read the web without being hijacked by it, MCP servers that hand agents tools without handing them the keys, and retrieval that understands how India actually types, Hinglish included.

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/stats-dark.svg">
    <img alt="At a glance: 6 open-source AI projects; 1,400+ tests across them (und-agentic-browser 626, karya-ai 510, 310 across the other three); 20 of 20 prompt-injection test pages labelled by und-agentic-browser; 3 languages bharat-rag understands: Hindi, English and Hinglish." src="assets/stats-light.svg" width="100%">
  </picture>
</p>

<p>
  <a href="https://urnextdoor.com"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/now-dark.svg">
    <img alt="Now building: Ur Next Door, a community platform for Indian neighbourhoods and interest groups. On the side: open-source tools for AI agents that browse the web and serve customers, with a person approving anything risky." src="assets/now-light.svg" width="100%">
  </picture></a>
</p>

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
  <img alt="TypeScript, Python, Node.js, PHP, MySQL, FastAPI, Docker, Linux, GitHub Actions" src="https://skillicons.dev/icons?i=ts,py,nodejs,php,mysql,fastapi,docker,linux,githubactions&perline=9" height="40">
</p>

Day to day: the stack above, plus the Claude API and Model Context Protocol on the AI side.

## Get in touch

If you work on agent safety, MCP servers or Indian-language NLP, I'd like to compare notes or collaborate. Open an issue on any repo above, or message me on [LinkedIn](https://www.linkedin.com/in/mayank-urnextdoor) or [X](https://x.com/MayankQnAPe).

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mayank-urnextdoor/mayank-urnextdoor/output/github-snake-dark.svg">
    <img alt="A snake eating the mayank-urnextdoor contribution graph, regenerated daily" src="https://raw.githubusercontent.com/mayank-urnextdoor/mayank-urnextdoor/output/github-snake.svg" width="100%">
  </picture>
</p>
