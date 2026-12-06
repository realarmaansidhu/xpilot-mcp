# XPilot by Realize Labs (Remote MCP Server & Agent Skill)

Connect **Claude Code, Claude Desktop, Claude.ai, OpenCode, OpenAI Codex CLI, Cursor, Windsurf, or Antigravity** directly to [XPilot by Realize Labs](https://www.tryxpilot.com) (founded by [Armaan Sidhu](https://realarmaansidhu.com/)).

Zero external LLM API keys. Zero X Developer Portal keys. 100% Human-in-the-Loop and 2026 X Terms of Service compliant.

- **Hosted Remote MCP Endpoint:** `https://www.tryxpilot.com/api/mcp`
- **Developer Docs & Personal Token Generator:** `https://www.tryxpilot.com/docs`
- **AI Agent Operating Manual:** `https://www.tryxpilot.com/agents.md`
- **Universal Agent Skill:** `https://www.tryxpilot.com/skill.md`

## 1-Command Universal Auto-Installer (OpenCode, Claude Code, Codex, Cursor)

```bash
# Instant zero-browser setup (mint a free token at https://www.tryxpilot.com/docs)
curl -fsSL https://www.tryxpilot.com/install.sh | bash -s -- --token "xp_live_..."

# Or install skill + register MCP for interactive OAuth 2.1
curl -fsSL https://www.tryxpilot.com/install.sh | bash
```

## Install Skill Only (Claude Code, Codex, OpenCode, Cursor, Antigravity)

```bash
npx skills add realarmaansidhu/xpilot-mcp
```

Or install directly from `tryxpilot.com/skill.md`:

```bash
# Claude Code
mkdir -p ~/.claude/skills/xpilot && curl -fsSL https://www.tryxpilot.com/skill.md -o ~/.claude/skills/xpilot/SKILL.md

# OpenAI Codex CLI
mkdir -p ~/.codex/skills/xpilot && curl -fsSL https://www.tryxpilot.com/skill.md -o ~/.codex/skills/xpilot/SKILL.md

# OpenCode
mkdir -p ~/.config/opencode/skills/xpilot && curl -fsSL https://www.tryxpilot.com/skill.md -o ~/.config/opencode/skills/xpilot/SKILL.md
```

## Connect the Hosted Remote MCP Server (19 Tools, 3 Resources, 4 Prompts)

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

## Available MCP Tools (19)

- **Guide & Account:** `xpilot_get_agent_guide`, `xpilot_get_account`, `xpilot_update_voice_and_watchlist`, `xpilot_clone_voice_dna`, `xpilot_toggle_radar`
- **Replies & Queue:** `xpilot_draft_replies`, `xpilot_scan_radar`, `xpilot_list_queue`, `xpilot_rewrite_draft`, `xpilot_manage_queue_draft`
- **Posts, Threads & Anti-Slop:** `xpilot_suggest_ideas`, `xpilot_suggest_targets`, `xpilot_compose_post`, `xpilot_compose_thread`, `xpilot_save_or_schedule_thread`, `xpilot_list_post_drafts`, `xpilot_check_ai_slop`, `xpilot_save_or_publish_draft`
- **Analytics:** `xpilot_get_analytics`

Built in Montréal, QC, Canada by [Realize Labs](https://www.tryxpilot.com/about) (founded by [Armaan Sidhu](https://realarmaansidhu.com/)).
