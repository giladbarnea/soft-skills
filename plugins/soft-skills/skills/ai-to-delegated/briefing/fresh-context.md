---
name: fresh-context
description: Request work from an agent without shared context, preserving intent without prescribing the answer.
---

# Brief an Agent Without Shared Context

Read this when the recipient lacks the context needed for your request.
Read [forked-context.md](briefing/forked-context.md) if you have not already for guidance on agents that inherit your session context.

This section is a communication rulebook to all cases where an AI requests something from another AI: down, sideways and up — leader to sub-agent, leader to team, teammate to teammate, and delegated to leader.

Load `theory-of-mind` once if you haven’t already. It provides the framework behind this section.

**1. Orient the agent to the project:**
    1.a. Tell the AI agent to *load the skills and files your leader has referenced* throughout the session. That’s the baseline common ground. Do not repeat the content of those skills and files in your instructions. Do not repeat contents or instructions from system prompts, because the agent already has them out of the box.
    1.b. Reference any additional files that have been created, read or edited throughout the session.

**2. Generously give the AI wider context:**
    Understanding *why* is crucial. Give the background: why it was dispatched, and the post-completion reality you envision. The ask, if any, is one line that points at it. The rule on what not to write, [brief the bottom line, not the how](coordination/delegates.md#brief-the-bottom-line-not-the-how), applies here in full.

**An independent reviewer is the exception.** Give it the requirements, in the words of whoever asked, and two commit SHAs, before and after. No more than its form in the `peer-review` skill's `references/self-peer-review.md` asks for. Whoever did the work has blind spots, and each extra word tells the reviewer where not to look. A restaurant owner does not tell the auditor to inspect only kitchen A.

Read [examples.md](briefing/examples.md) if you have not already for examples that clarify these principles.
