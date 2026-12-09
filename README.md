# One-Command Web Researcher

> Type `research [topic]` in Antigravity to scrape, clean, and synthesize any set of websites into a structured research report and product brief—with zero paid API keys.

![Antigravity Skill](https://img.shields.io/badge/Antigravity-Skill-blue)
![License](https://img.shields.io/badge/License-MIT-green)
![Cost](https://img.shields.io/badge/Cost-%240%20Free%20Tier-brightgreen)

<!-- Replace with your 45-60s demo GIF or live link -->
> **Demo:** `research AI coding assistants in 2026` → generates `research/ai-coding-assistants.md` + `research/ai-coding-assistants-brief.md`

---

## Architecture

```mermaid
flowchart LR
    U["User Prompt: research [topic]"] --> A["Antigravity Agent"]
    A --> S[".agent/skills/web-research/SKILL.md"]
    S --> SW["search_web (URL Discovery)"]
    S --> JR["Jina Reader (r.jina.ai via curl.exe)"]
    SW --> G["Guardrails: Cite Sources & Flag Conflicts"]
    JR --> G
    G --> R["research/[topic].md (Report)"]
    R --> B["research/[topic]-brief.md (Product Brief)"]
```

---

## Engineering Trade-offs

- **Why Jina Reader (`curl.exe https://r.jina.ai/<URL>`) over Firecrawl MCP?**
  Calling a CLI/HTTP endpoint on demand keeps the agent's context window clean—no MCP tool schemas loaded into every turn, and \$0 cost with no API key required.
- **Why `.agent/skills/web-research/SKILL.md` over ad-hoc prompts?**
  Packaging the workflow as an Antigravity Skill enforces a repeatable output schema (key facts, perspectives, contradictions, sources, 3 follow-up questions, and product brief) from a single command.
- **Why plain Markdown in `research/` over a vector database?**
  Research reports are human-readable, version-controlled in Git, and directly linkable without running external database infrastructure.
- **Why Antigravity `/schedule` vs. GitHub Actions?**
  `/schedule` works locally with zero setup while your PC is on; for unattended cloud execution when your PC is off, the same workflow ports cleanly to a GitHub Actions cron job.

---

## Eval Scorecard

| Metric | Result | Notes |
| --- | --- | --- |
| **Paid API Keys Required** | `0` | Uses built-in `search_web` + free `r.jina.ai` |
| **URL Scrape Success Rate** | `4 / 4 (100%)` | Tested on Claude Code, GitHub Copilot, Cursor, Windsurf |
| **Output Artifacts per Run** | `2 files` | Structured report + actionable product brief |
| **Setup Time** | `< 2 min` | Create `research/` + `.agent/skills/web-research/SKILL.md` |

---

## 1-Command Local Setup

Clone the repo and open it in **Antigravity**:

```powershell
git clone https://github.com/<YOUR_USERNAME>/<YOUR_REPO_NAME>.git; cd <YOUR_REPO_NAME>
```

**Test it** by typing in Antigravity chat:

```text
research "agentic workflows" — focus on practical implementations, not theory
```
