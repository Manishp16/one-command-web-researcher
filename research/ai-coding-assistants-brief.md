# Product Brief: Free & Open-Source Agentic Coding Assistant

*Generated from [ai-coding-assistants.md](file:///d:/Projects/AI-Agent-Learning/02-One-Command%20Web%20Researcher/research/ai-coding-assistants.md).*

---

## Problem & Target Audience
- **Target Audience**: Solo developers, students, and indie hackers who want multi-file agentic coding workflows without paying \$10–\$100/month for closed-source subscriptions (Copilot Pro/Max, Cursor/Grok Build, Devin Desktop).
- **Problem**: Existing AI coding assistants either lock advanced agentic features behind paid tiers/credit systems or require sending proprietary codebases to third-party cloud agents.

## Market Gap & Opportunity
- Official tools are moving toward expensive, cloud-heavy "multi-agent command centers."
- There is a clear gap for a **lightweight, local-first, zero-subscription** workflow that combines free/BYOK (Bring Your Own Key) models with transparent, inspectable skills.

## MVP Feature List
1. **Local-First Skill Runner**: Execute reusable `.agent/skills/` workflows (like `web-research`) directly in the user's workspace.
2. **Multi-File Edit & Terminal Execution**: Read, edit, and test code locally with explicit user approval gates.
3. **Free Web & Docs Grounding**: Built-in `search_web` + Jina Reader (`r.jina.ai`) integration for up-to-date docs without paid scraping APIs.
4. **BYOK / Free-Tier Model Support**: Switch seamlessly between free-tier cloud models and local models (e.g., Ollama).

## Recommended Free / Low-Cost Tech Stack
- **Agent Runtime**: Antigravity IDE (or open-source CLI like OpenCode/Cline)
- **Web Scraping**: Jina Reader (`https://r.jina.ai/<url>`) + `curl.exe`
- **Local Models (Optional)**: Ollama + Qwen2.5-Coder / DeepSeek-Coder
- **Storage**: Plain Markdown files in Git (`research/*.md`)
