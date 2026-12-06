# XPilot by Realize Labs (Remote MCP Server & Agent Skill)

[![mcptry](https://mcptry.com/badge/io.github.realarmaansidhu/xpilot-mcp)](https://mcptry.com/servers/io.github.realarmaansidhu/xpilot-mcp)

Connect **Claude Code, Claude Desktop, Claude.ai, OpenCode, OpenAI Codex CLI, Cursor, Windsurf, or Antigravity** directly to [XPilot by Realize Labs](https://www.tryxpilot.com) (founded by [Armaan Sidhu](https://realarmaansidhu.com/)).

Zero external LLM API keys. Zero X Developer Portal keys. 100% Human-in-the-Loop and 2026 X Terms of Service compliant.

- **Hosted Remote MCP Endpoint:** `https://www.tryxpilot.com/api/mcp`
- **Developer Docs & Personal Token Generator:** `https://www.tryxpilot.com/docs`
- **AI Agent Operating Manual:** `https://www.tryxpilot.com/agents.md`
- **Universal Agent Skill:** `https://www.tryxpilot.com/skill.md`

## Install Skill (Claude Code, Codex, OpenCode, Cursor, Antigravity)

```bash
npx skills add realarmaansidhu/xpilot-mcp
```

Or review full client setup guides (including personal revocable Bearer tokens and automatic OAuth 2.1 browser sign-in) at [tryxpilot.com/docs](https://www.tryxpilot.com/docs).

## Connect the Hosted Remote MCP Server (32 Tools, 4 Resources, 7 Prompts)

```bash
# Claude Code Plugin Marketplace (installs BOTH the Skill + Remote MCP Server)
/plugin marketplace add realarmaansidhu/xpilot-mcp
/plugin install xpilot@realize-labs

# Claude Code CLI (OAuth 2.1)
claude mcp add --transport http xpilot https://www.tryxpilot.com/api/mcp

# OpenCode (OAuth 2.1)
opencode mcp add xpilot --url https://www.tryxpilot.com/api/mcp
opencode mcp auth xpilot
```

## Available MCP Tools (32)

- **Saved Prompts & Scheduled Missions:** `xpilot_list_prompts`, `xpilot_save_prompt`, `xpilot_list_missions`, `xpilot_save_mission`, `xpilot_run_mission_now`
- **Guide, Account & Power Mode:** `xpilot_get_agent_guide`, `xpilot_get_account`, `xpilot_update_voice_and_watchlist`, `xpilot_clone_voice_dna`, `xpilot_toggle_radar`
- **Live Pulse, Markets, GitHub, Audit & Visuals:** `xpilot_get_trending_pulse`, `xpilot_market_pulse`, `xpilot_github_launch`, `xpilot_audit_x_account`, `xpilot_create_meme_or_card`
- **Live Web Search, Fact-Check & URL Repurposing:** `xpilot_fact_check`, `xpilot_web_research`, `xpilot_repurpose_url`
- **Replies & Queue:** `xpilot_draft_replies`, `xpilot_scan_radar`, `xpilot_list_queue`, `xpilot_rewrite_draft`, `xpilot_manage_queue_draft`
- **Posts, Threads & Anti-Slop:** `xpilot_suggest_ideas`, `xpilot_suggest_targets`, `xpilot_compose_post`, `xpilot_compose_thread`, `xpilot_save_or_schedule_thread`, `xpilot_list_post_drafts`, `xpilot_check_ai_slop`, `xpilot_save_or_publish_draft`
- **Analytics:** `xpilot_get_analytics`

Built in Montréal, QC, Canada by [Realize Labs](https://www.tryxpilot.com/about) (founded by [Armaan Sidhu](https://realarmaansidhu.com/)).
