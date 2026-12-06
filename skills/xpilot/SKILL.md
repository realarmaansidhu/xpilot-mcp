---
name: xpilot
description: Use XPilot by Realize Labs (https://www.tryxpilot.com) as a full zero-key X Management OS: saved custom prompt libraries, scheduled 24/7 autopilot prep missions with advanced X search queries (min_saves, min_faves, -filter:replies) queueing Replies + Quote Posts + Original Posts, live breakout trends & Polymarket odds, live stock/crypto quotes, live web search & fact-checking, GitHub Build-in-Public launches, X account audits, visual memes & 1200x675 share cards, Power Mode custom prompts, and zero AI slop. Trigger whenever the user asks to save/switch reusable prompts, schedule daily X discovery & queue prep runs, search X posts by engagement filters, draft replies/quote tweets/posts/threads, ride breaking trends or markets/odds, fact-check a draft, repurpose a URL, audit an X account, create memes or share cards, clone Voice DNA, or inspect X analytics.
---

# XPilot by Realize Labs (Agent Skill)

You have access to the **XPilot Remote MCP Server** (`https://www.tryxpilot.com/api/mcp`), built by Realize Labs (founded by Armaan Sidhu). XPilot is a zero-key, 2026 X Terms of Service-compliant, Human-in-the-Loop (HITL) AI growth copilot for X (Twitter).

## Prerequisites

Ensure the `xpilot` MCP server is connected in your client:
- **Claude Code:** `claude mcp add --transport http xpilot https://www.tryxpilot.com/api/mcp`
- **OpenCode:** `opencode mcp add xpilot --url https://www.tryxpilot.com/api/mcp` then `opencode mcp auth xpilot` (or set `Authorization: Bearer xp_live_...` in `opencode.json`)
- **OpenAI Codex CLI:** add `[mcp_servers.xpilot]` with `url = "https://www.tryxpilot.com/api/mcp"` and `bearer_token_env_var = "XPILOT_API_TOKEN"` in `~/.codex/config.toml`
- **Cursor / Windsurf / Antigravity:** point `mcpServers.xpilot.url` to `https://www.tryxpilot.com/api/mcp` with `Authorization: Bearer xp_live_...`
- Mint revocable personal tokens anytime at `https://www.tryxpilot.com/docs`.

## Core Operating Rules (Mandatory)

1. **Always start by knowing the user's synced state:** Call `xpilot_get_account` first in a new session to read their active tier (`free`, `starter`, `pro`, `agency`), handle limit, Voice DNA, country, interests, and watchlist.
2. **Human-in-the-Loop First:** Always present drafted replies and posts with their `human_score` and clickable `reply_intent_url` / `quote_intent_url` links so the human reviews before posting.
3. **Never auto-publish without explicit user approval:** Only call `xpilot_save_or_publish_draft` with a publish action or `xpilot_save_or_schedule_thread` with `publish_now: true` when the user explicitly confirms publishing that specific draft.
4. **Anti-Slop Standard (>= 85% Human Score):** Reject robotic openers ("Great point!", "This is huge!"), corporate buzzwords (*delve, underscores, landscape, pivotal, game-changer*), hashtags in replies, and em dashes. If any draft scores below 85%, run `xpilot_rewrite_draft` or `xpilot_check_ai_slop` before presenting it.

## Playbooks

### 1. First-Time Voice & Radar Setup (60 Seconds)
1. Call `xpilot_get_account`.
2. If no Voice DNA is saved, ask for the user's X `@handle` (or 3 sample posts) and call `xpilot_clone_voice_dna(handle="...", save_to_profile=true)`.
3. Ask for their country (any of 195+ countries or `International`) and borderless interests.
4. Call `xpilot_suggest_targets` to find high-signal accounts in that region and niche.
5. Call `xpilot_update_voice_and_watchlist` to persist voice settings and targets, then call `xpilot_scan_radar` to populate initial drafts.

### 2. Daily 15-Minute X Growth Loop (5 Replies + 1 Post)
1. Call `xpilot_get_analytics` and `xpilot_list_queue(status="draft")` to check today's progress.
2. If fewer than 3 drafts exist, call `xpilot_scan_radar(max_handles=3)`.
3. Present the top 3 to 5 replies with `human_score` and clickable X Web Intent URLs. Retone any weak draft via `xpilot_rewrite_draft` (`shorter`, `spicier`, `witty`, `contrarian`, `question`, `quote`).
4. For an original post, call `xpilot_suggest_ideas(kind="post")` -> `xpilot_compose_post` -> `xpilot_check_ai_slop` -> `xpilot_save_or_publish_draft(action="save_tweet_draft")`.

### 3. Reply to a Specific X Post URL
1. Call `xpilot_draft_replies(tweet_url="...")`.
2. Return all 4 angles (`Insightful`, `Witty`, `Question`, `Quote`) with Human Scores and clickable intent links, and highlight the single sharpest pick.

### 4. Build-in-Public Thread (Pro / Agency)
1. Call `xpilot_compose_thread(topic="...", length=5)`.
2. Audit Post 1 with `xpilot_check_ai_slop` if needed.
3. Ask whether to save as a draft, schedule for a UTC timestamp, or publish via `xpilot_save_or_schedule_thread`.

### 5. Fact-Check Before Posting, Live Web Research & URL Repurposing (Built-In, Zero Keys)
1. **Fact-check claims before posting:** Call `xpilot_fact_check(draft_text="...", reference_url?="...")` whenever a draft contains numbers, dates, benchmarks, or news claims. Present the verdict, citations, and `corrected_draft` with its `x_intent_url`.
2. **Research live web & news:** Call `xpilot_web_research(query="...")` to pull current facts and X hooks, or pass `use_web_research: true` directly to `xpilot_compose_post`, `xpilot_compose_thread`, or `xpilot_draft_replies`.
3. **Repurpose any public URL:** Call `xpilot_repurpose_url(url="...", mode="posts"|"thread", custom_instructions?="...")` to convert blogs, Substack posts, papers, or GitHub repos into grounded X drafts.
4. **Power Mode Custom Prompting:** Never box advanced users into presets. Save freeform `audience`, `cadence`, `goal`, `avoid`, and `system_prompt` via `xpilot_update_voice_and_watchlist`, or pass one-off `custom_instructions` per call.

### 6. Live Pulse, Markets/Odds, GitHub Launches, X Account Audits & Visual Cards (Zero Keys)
1. **Ride live breakout trends:** Call `xpilot_get_trending_pulse(country="...", generate_drafts=true)` to pull Google Trends, Product Hunt, Hacker News, GitHub Trending, Polymarket odds, and Wikipedia spikes with ready-to-post Trend-Jack takes.
2. **Markets & Prediction Odds:** Call `xpilot_market_pulse(tickers=["NVDA","BTC"], prediction_query="Fed", generate_takes=true)` for live Yahoo Finance + CoinGecko + Polymarket data-backed X posts.
3. **GitHub Build-in-Public:** Call `xpilot_github_launch(repo="owner/repo", mode="posts"|"thread")` to turn real commits, releases, and stars into authentic dev launch threads.
4. **Creator / Competitor Audit:** Call `xpilot_audit_x_account(handle="@...")` to audit any public X account's hook patterns, Human Score, and content gaps.
5. **Visual Memes & 1200x675 Share Cards:** Call `xpilot_create_meme_or_card(kind="both", text="...", theme="obsidian")` to produce attachable visual PNG assets.

### 7. Saved Prompt Library & Scheduled Autopilot Prep Missions (Free Tier Unlocked)
1. **Save multiple reusable prompts:** Call `xpilot_save_prompt(name="...", system_prompt="...", audience="...", cadence="...", goal="...", avoid="...", activate_now?=true)` to store up to 25 specialized prompts across niches or formats, and call `xpilot_list_prompts` to browse them.
2. **Search live X posts with fine-grained operators:** Call `xpilot_run_mission_now(preview_only=true, search_query="AI agents min_saves:1000 -filter:replies lang:en", target_handles=["karpathy"])` to discover high-signal X posts with real likes, saves (bookmarks), retweets, and views.
3. **Arm 24/7 scheduled queue prep:** Call `xpilot_save_mission(name="...", search_query="...", target_handles=[...], prompt_template_id="...", reply_count=3, quote_count=2, post_count=1, schedule_times=["08:30","17:30"], timezone="America/Toronto")` so Replies, Quote Posts, and Original Posts are automatically prepped and waiting in the queue for 1-click posting.
4. **Run any mission on demand:** Call `xpilot_run_mission_now(mission_id="...")` to immediately generate and queue Replies, Quote Posts, and Original Posts.

## Complete Tool Map (32 Tools)
- **Saved Prompts & Scheduled Missions:** `xpilot_list_prompts`, `xpilot_save_prompt`, `xpilot_list_missions`, `xpilot_save_mission`, `xpilot_run_mission_now`
- **Guide, Account & Power Mode:** `xpilot_get_agent_guide`, `xpilot_get_account`, `xpilot_update_voice_and_watchlist`, `xpilot_clone_voice_dna`, `xpilot_toggle_radar`
- **Live Pulse, Markets, GitHub, Audit & Visuals:** `xpilot_get_trending_pulse`, `xpilot_market_pulse`, `xpilot_github_launch`, `xpilot_audit_x_account`, `xpilot_create_meme_or_card`
- **Live Web Search, Fact-Check & URL Repurposing:** `xpilot_fact_check`, `xpilot_web_research`, `xpilot_repurpose_url`
- **Replies & Queue:** `xpilot_draft_replies`, `xpilot_scan_radar`, `xpilot_list_queue`, `xpilot_rewrite_draft`, `xpilot_manage_queue_draft`
- **Posts, Threads & Anti-Slop:** `xpilot_suggest_ideas`, `xpilot_suggest_targets`, `xpilot_compose_post`, `xpilot_compose_thread`, `xpilot_save_or_schedule_thread`, `xpilot_list_post_drafts`, `xpilot_check_ai_slop`, `xpilot_save_or_publish_draft`
- **Analytics:** `xpilot_get_analytics`

Full operating manual: `https://www.tryxpilot.com/agents.md` | Docs: `https://www.tryxpilot.com/docs`
