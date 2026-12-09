# AI Coding Assistants in 2026: Landscape Research

*Generated using the `web-research` skill with Jina Reader (`r.jina.ai`).*

---

## Key Facts and Data Points

### 1. Claude Code (Anthropic)
- **What it is**: An agentic coding tool that reads codebases, edits files, runs commands, and integrates with development tools.
- **Surfaces**: Available in the Terminal CLI, VS Code, JetBrains IDEs, Desktop app, Web (`claude.ai/code`), Mobile, and Chrome extension.
- **Pricing / Access**: Most surfaces require a Claude subscription or an Anthropic Console account; Terminal CLI, VS Code, and JetBrains also support third-party providers.
- **Key Features**: Codebase understanding, multi-file editing, computer use, PR/code review (`Claude Ship`, `PR Steward`), and an Agent SDK for building custom agents.

### 2. GitHub Copilot
- **What it is**: An AI coding agent built directly into GitHub's software development lifecycle (issues → agent → pull request → review → merge).
- **Surfaces**: VS Code, Visual Studio, JetBrains IDEs, Xcode, Vim, Neovim, Zed, Eclipse, Terminal/CLI, Desktop App, Web, Mobile, Slack, and Teams.
- **Pricing**:
  - **Free**: \$0/month (2,000 completions + entry-level models per month; verified students get Student plan).
  - **Pro**: \$10/user/month (unlimited completions/next-edit suggestions + monthly AI credits for chat/agents).
  - **Pro+**: \$39/user/month (more AI credits + premium models).
  - **Max**: \$100/user/month (sustained, high-volume agent workflows).
- **Key Features**: GitHub AI Credits (`1 credit = $0.01 USD`), security/vulnerability filtering (hardcoded credentials, SQL/path injection), and community-built `Awesome GitHub Copilot` skills/hooks.

### 3. Cursor (now Grok Build)
- **What it is**: An AI coding agent and IDE (originally Anysphere, Inc.; announced as part of SpaceX in Aug 2026 and rebranded/unified with **Grok Build**).
- **Surfaces**: Desktop IDE, Terminal CLI, Cloud Agents, Mobile, Slack, and GitHub PR reviews.
- **Pricing**: Not listed directly on the homepage (linked to `/pricing` and `/enterprise`).
- **Key Features**: Autonomous cloud agents that run in parallel on their own computers to build, test, and demo features end-to-end; Grok 4.7 & Composer 2 models; Voice Chat with Agents; Multiplayer Agents in Slack; Agent SDK.

### 4. Windsurf (now Devin Desktop)
- **What it is**: Windsurf has been rebranded/evolved into **Devin Desktop** by Cognition, serving as an "Agent Command Center" (Spaces, Kanban view, multi-agent management) on top of the Windsurf IDE foundation.
- **Surfaces**: Devin Desktop (macOS/Windows), Devin Cloud, Devin CLI, Mobile, `@Devin`, and Windsurf for JetBrains.
- **Pricing**: Existing Windsurf plans and pricing carry over unchanged to Devin Desktop; exact tier prices are on `/pricing`.
- **Key Features**: Local + cloud multi-agent management, Kanban board for agent sessions, DeepWiki for codebase understanding, automated PR review, and enterprise security/cost controls.

---

## Different Perspectives or Approaches

- **IDE-First vs. Lifecycle-First**:
  - **Cursor (Grok Build)** and **Devin Desktop (Windsurf)** focus heavily on autonomous, parallel **multi-agent command centers** (cloud agents, Kanban boards, Slack/multiplayer bots) where developers supervise agents rather than just autocomplete code.
  - **GitHub Copilot** emphasizes **native GitHub workflow integration**—keeping issues, agent work, PRs, and security scanning in one place.
  - **Claude Code** emphasizes **agentic terminal/CLI-first** flexibility combined with IDE extensions and an Agent SDK.

---

## What's Missing or Contradictory

- **Pricing Transparency on Homepages**: While GitHub Copilot lists exact monthly pricing (\$0, \$10, \$39, \$100) directly on its main feature page, **Claude Code**, **Cursor (Grok Build)**, and **Devin Desktop (Windsurf)** require navigating to separate pricing/docs pages.
- **Major 2026 Rebrands**:
  - `cursor.com` now presents **Grok Build** ("Cursor is now Grok Build") following its Aug 2026 SpaceX announcement.
  - `windsurf.com` redirects to `devin.ai/desktop` ("Windsurf is now Devin Desktop").
  - `docs.anthropic.com/en/docs/claude-code` redirects to `code.claude.com/docs/en/overview`.
- **Developer Sentiment**: Marketing pages highlight testimonials (e.g., Y Combinator, NVIDIA, Stripe on Cursor's page), but independent developer complaints (e.g., from Reddit, X, or Hacker News) are not captured on official product pages.

---

## Sources

1. [Claude Code Docs — Overview](https://code.claude.com/docs/en/overview) (via `https://docs.anthropic.com/en/docs/claude-code`)
2. [GitHub Copilot — Features & Pricing](https://github.com/features/copilot)
3. [Cursor / Grok Build — Homepage](https://cursor.com/)
4. [Devin Desktop (formerly Windsurf) — Homepage](https://devin.ai/desktop) (via `https://windsurf.com/`)

---

## 3 Questions Worth Investigating Further

1. How do the **per-credit / usage-based costs** of GitHub Copilot's AI Credits (\$0.01/credit) compare in real-world monthly spend against Cursor (Grok Build), Devin Desktop, and Claude Code?
2. What are developers on **Reddit, X, and GitHub** saying about the 2026 rebrands (Cursor → Grok Build, Windsurf → Devin Desktop)?
3. Which **free or open-source** alternatives (e.g., Antigravity, Cline, OpenCode) offer comparable multi-file agentic workflows without a \$10–\$100/month subscription?
