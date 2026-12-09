---
name: web-research
description: Scrapes, cleans, and summarizes websites into a structured research report. Use when the user asks to "research [topic]".
---

# Web Research Skill

When I say "research [topic]", follow this process:

1. Use `search_web` to find 5-10 relevant URLs for the topic (unless specific URLs are provided)
2. Fetch and clean each page's content using `curl https://r.jina.ai/<URL>` (or Python/browser if needed)
3. Organize findings into sections:
   - Key facts and data points
   - Different perspectives or approaches
   - What's missing or contradictory
   - Sources with links
4. Output as a clean markdown report saved to `research/[topic].md`
5. End with 3 questions worth investigating further
6. **Product Brief**: Using the saved report, generate a concise product brief saved to `research/[topic]-brief.md` with:
   - Problem & target audience
   - Market gap / opportunity
   - MVP feature list (3-5 bullets)
   - Recommended free/low-cost tech stack