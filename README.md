# PostSpan skills

Five ready-to-use skills that let your AI assistant plan, write, review and report on social posts with [PostSpan](https://postspan.io).

| Skill | What it does | Try saying |
| --- | --- | --- |
| [changelog-to-social](skills/changelog-to-social/SKILL.md) | Turns release notes into a LinkedIn post and an X post | "Turn the 2.4 release notes into a LinkedIn post and an X post" |
| [plan-the-week](skills/plan-the-week/SKILL.md) | Plans and drafts a week from what worked before | "Plan next week's posts" |
| [review-queue](skills/review-queue/SKILL.md) | Checks posts waiting for approval, then approves the ones you pick | "What's waiting for my approval?" |
| [weekly-social-report](skills/weekly-social-report/SKILL.md) | Writes a short report from your real numbers | "Write this week's social report" |
| [answer-comments](skills/answer-comments/SKILL.md) | Drafts replies to new comments and sends the ones you approve | "Any new comments I should answer?" |

The skills show you the text and wait for your OK before anything is scheduled, approved or sent.

## Set up

You need a PostSpan account. Every plan starts with a 7-day trial: see [pricing](https://postspan.io/pricing).

**1. Connect PostSpan to your assistant.** Follow the page for the one you use:

- [Claude](https://postspan.io/agents/claude)
- [Claude Code](https://postspan.io/agents/claude-code)
- [ChatGPT](https://postspan.io/agents/chatgpt)
- [Codex](https://postspan.io/agents/codex)
- [Cursor](https://postspan.io/agents/cursor)
- [Gemini](https://postspan.io/agents/gemini)
- [Any other MCP client](https://postspan.io/agents/mcp)

The server address is `https://mcp.postspan.io/mcp`. You sign in with your PostSpan account, so there is no key to copy.

**2. Add the skills.**

In Claude Code, this installs the skills and the MCP server together:

```
/plugin marketplace add Agent-X-AI/postspan-skills
/plugin install postspan@postspan
```

In another assistant that supports `SKILL.md` files, copy the folders you want from `skills/` into its skills folder.

## Make them yours

Each skill is one Markdown file. Change the steps, the tone or the number of posts to suit how you work.

## Help

[Documentation](https://postspan.io/docs/claude) · [Support](https://postspan.io/support) · [Privacy](https://postspan.io/privacy)

Released under the [MIT License](LICENSE).
