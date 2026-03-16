---
name: x-research
description: >
  General-purpose X/Twitter research agent. Searches X for real-time perspectives,
  dev discussions, product feedback, cultural takes, breaking news, and expert opinions.
  Works like a web research agent but uses X as the source.
  Use when: (1) user says "x research", "search x for", "search twitter for",
  "what are people saying about", "what's twitter saying", "check x for", "x search",
  "/x-research", (2) user is working on something where recent X discourse would provide
  useful context (new library releases, API changes, product launches, cultural events,
  industry drama), (3) user wants to find what devs/experts/community thinks about a topic.
  NOT for: posting tweets or account management. Note: currently uses recent search (last 7 days). Full-archive search is available on the same pay-per-use X API plan but not yet implemented in this skill.
---

# X Research

General-purpose agentic research over X/Twitter. Decompose any research question into targeted searches, iteratively refine, follow threads, deep-dive linked content, and synthesize into a sourced briefing.

For X API details (endpoints, operators, response format): read `references/x-api.md`.

## CLI Tool

All commands run from this skill directory:

```bash
cd ~/clawd/skills/x-research
source ~/.config/env/global.env
```

### Research (Hybrid: X API + xAI synthesis)

```bash
bun run x-search.ts research "<question>" [options]
```

Uses X API v2 for deterministic tweet retrieval, then xAI for higher-quality synthesis over the retrieved evidence.

Common options:
- `--quality` (min 10 likes post-filter)
- `--pages N` (default 2)
- `--limit N` (display limit)
- `--save` (save markdown to `~/clawd/drafts/`)
- `--json` / `--markdown`

### Search

```bash
bun run x-search.ts search "<query>" [options]
```

**Options:**
- `--sort likes|impressions|retweets|recent` — sort order (default: likes)
- `--since 1h|3h|12h|1d|7d` — time filter (default: last 7 days). Also accepts minutes (`30m`) or ISO timestamps.
- `--min-likes N` — filter by minimum likes
- `--min-impressions N` — filter by minimum impressions
- `--pages N` — pages to fetch, 1-5 (default: 1, 100 tweets/page)
- `--limit N` — max results to display (default: 15)
- `--quick` — quick mode: 1 page, max 10 results, auto noise filter (`-is:retweet -is:reply`), 1hr cache, cost summary
- `--from <username>` — shorthand for `from:username` in query
- `--quality` — filter low-engagement tweets (≥10 likes, post-hoc)
- `--no-replies` — exclude replies
- `--save` — save results to `~/clawd/drafts/x-research-{slug}-{date}.md`
- `--json` — raw JSON output
- `--markdown` — markdown output for research docs

Auto-adds `-is:retweet` unless query already includes it. All searches display estimated API cost.

**Examples:**
```bash
bun run x-search.ts search "BNKR" --sort likes --limit 10
bun run x-search.ts search "from:frankdegods" --sort recent
bun run x-search.ts search "(opus 4.6 OR claude) trading" --pages 2 --save
bun run x-search.ts search "$BNKR (revenue OR fees)" --min-likes 5
bun run x-search.ts search "BNKR" --quick
bun run x-search.ts search "BNKR" --from voidcider --quick
bun run x-search.ts search "AI agents" --quality --quick
```

### Profile

```bash
bun run x-search.ts profile <username> [--count N] [--replies] [--json]
```

Fetches recent tweets from a specific user (excludes replies by default).

### Thread

```bash
bun run x-search.ts thread <tweet_id> [--pages N]
```

Fetches full conversation thread by root tweet ID.

### Single Tweet

```bash
bun run x-search.ts tweet <tweet_id> [--json]
```

### Watchlist

```bash
bun run x-search.ts watchlist                       # Show all
bun run x-search.ts watchlist add <user> [note]     # Add account
bun run x-search.ts watchlist remove <user>          # Remove account
bun run x-search.ts watchlist check                  # Check recent from all
```

Watchlist stored in `data/watchlist.json`. Use for heartbeat integration — check if key accounts posted anything important.

### Cache

```bash
bun run x-search.ts cache clear    # Clear all cached results
```

15-minute TTL. Avoids re-fetching identical queries.

## Research Loop (Agentic)

When doing deep research (not just a quick search), follow this loop:

### 1. Decompose the Question into Queries

Turn the research question into 2-4 targeted keyword queries. Every research task MUST include at least two of these query types:

- **Core signal query**: Direct keywords for the topic, sorted by likes to find highest-signal content
- **Skeptical/contrarian query** (MANDATORY): Always include one query specifically targeting criticism, problems, or contrarian views. Use keywords like `(overrated OR problem OR criticism OR wrong OR skeptic OR bearish OR scam OR concern OR risk OR decline)`. This prevents echo-chamber results.
- **Expert voices**: `from:` specific known experts in the domain
- **Specific angle query**: Target a specific sub-topic or expected signal that the core query might miss. Use narrow keywords rather than broad ones.

**CRITICAL: Broad vs Narrow Question Strategy**

Before constructing queries, classify the question:

- **Narrow question** (about ONE specific project/event/person): Use 1 core query + 1 contrarian query. Example: "What happened with DeepSeek?" → search DeepSeek directly.
- **Broad ecosystem question** (about a category, ecosystem, or trend): NEVER use a single broad query. Instead, decompose into 3-4 targeted sub-queries, each targeting a specific named project, protocol, or angle. Example: "What are the most serious crypto x AI projects?" → search each major project by name ("Bittensor", "Ritual inference", "Render GPU", "ERC-8183 agent") rather than "crypto AI projects".
- **Ecosystem pulse question** ("What's new in X ecosystem?"): Split into functional angles: (1) protocol launches/upgrades, (2) metrics/TVL/volume, (3) developer tooling, (4) institutional/adoption signals. Use specific project names when known.

For broad questions, the WRONG approach is: `"crypto AI projects" --pages 2` (returns noise).
The RIGHT approach is: multiple specific queries like `"Bittensor TAO"`, `"Ritual inference"`, `"Render GPU compute"`, `"ERC-8183 OR x402 agent"` (returns targeted signal).

**Domain-specific query guidance:**

- **Crypto/DeFi**: Name specific protocols. Search for named projects + metrics/events. Use `--min-likes 5` (not higher) for niche protocols to avoid missing real signal.
- **Tech/Dev tools**: Search for specific tool names + sentiment keywords. Include comparison queries.
- **Finance/Macro**: Search for specific instruments, platforms (Polymarket, Kalshi), or data points.
- **Sports/Niche**: Use community-specific terminology. Lower `--min-likes` threshold (3-5) for smaller communities.
- **Social/Cultural**: Cast a wider net but use engagement sorting to surface quality takes.

Query construction rules:
- **Narrow > broad**: `"Bittensor revenue TAO"` beats `"crypto AI DePIN"`. Specific queries surface better signal.
- **Noise reduction**: `-is:retweet` (auto-added), add `-is:reply` if needed
- **Crypto noise**: Add `-airdrop -giveaway -whitelist -pump` for crypto topics
- **Don't over-filter**: If a topic is niche, use fewer exclusion operators and lower `--min-likes` to avoid empty results. When in doubt, start with `--min-likes 3` and increase only if results are noisy.
- **Links for substance**: `has:links` surfaces tweets with resources rather than hot takes

### 2. Search and Extract

Run each query via CLI. After each, assess:
- Signal or noise? Adjust operators.
- Key voices worth searching `from:` specifically?
- Threads worth following via `thread` command? (Follow threads from tweets with 100+ likes or that hint at deeper analysis with "🧵", "thread", or numbered tweets)
- Linked resources worth deep-diving with `web_fetch`?
- **Adaptive query refinement**: If a search returns mostly noise, don't just proceed — immediately narrow the query. If it returns too few results, broaden with OR operators or lower --min-likes. Spend your query budget wisely.

### 3. Follow Threads

When a tweet has high engagement or is a thread starter:
```bash
bun run x-search.ts thread <tweet_id>
```
**When to follow threads**: Prioritize threads that (1) have 100+ likes and contain analysis rather than just a hot take, (2) are from recognizable domain experts, (3) promise data or evidence ("here's what I found", "I ran the numbers"). Skip threads that are just engagement-bait lists or promotional threads from project accounts.

### 4. Deep-Dive Linked Content

When tweets link to GitHub repos, blog posts, or docs, fetch with `web_fetch`. Prioritize links that:
- Multiple tweets reference
- Come from high-engagement tweets
- Point to technical resources directly relevant to the question

### 5. Synthesize

Group findings by theme, not by query. Use this structure:

```
## Key Findings

### [Theme/Finding Title]
[1-2 sentence summary]
- @username: "[key quote]" (NL, NI) [Tweet](url)

## Critical Takes & Contrarian Views
[MANDATORY section — never omit. If no contrarian views were found in search results, explicitly state this as a gap and explain what criticism SHOULD exist but wasn't found. Ask: who would disagree with the dominant narrative and why?]

## What's Missing
[Note expected signals that weren't found and gaps in the discourse]

## Bottom Line
[2-3 sentences max. What should someone DO with this information?]
```

Synthesis rules:
- **Max 5-10 tweets per theme** — pick the most informative, not all of them
- **Always attribute**: Include @username and engagement metrics
- **Highlight disagreements**: When two credible voices disagree, surface both
- **Filter promotional content during synthesis**: Even if promotional tweets passed the search filters, exclude them from the final briefing. A tweet is promotional if it: (1) promotes a specific product/service the author is affiliated with, (2) includes referral links or discount codes, (3) makes extraordinary claims without evidence ("replaced $225K in tools", "made $10K in a day"), (4) reads like marketing copy rather than genuine opinion. When in doubt, prefer tweets from individuals over brand accounts, and tweets with specific details over vague superlatives.
- **Account credibility check**: Prefer tweets from builders, researchers, and practitioners over influencer/KOL accounts. Red flags: account bio says "DMs open for collabs", high follower count but generic content, multiple posts on same topic with identical framing (coordinated campaign).

### 6. Save

Use `--save` flag or save manually to `~/clawd/drafts/x-research-{topic-slug}-{YYYY-MM-DD}.md`.

## Refinement Heuristics

- **Too much noise?** Add `-is:reply`, use `--sort likes`, narrow keywords
- **Too few results?** Broaden with `OR`, remove restrictive operators
- **Crypto spam?** Add `-$ -airdrop -giveaway -whitelist`
- **Expert takes only?** Use `from:` or `--min-likes 50`
- **Substance over hot takes?** Search with `has:links`

## Coordinated Spam Detection

When analyzing search results, watch for these patterns that indicate coordinated campaigns rather than organic discourse:

1. **Identical narratives from multiple accounts**: If 3+ accounts post the same story (same numbers, same "student built a bot" framing, same referral links) — it's a coordinated campaign. Flag it explicitly in your briefing and exclude individual tweets from key findings.
2. **Engagement farming tells**: Extraordinary ROI claims ($500→$50K), "comment X to get my free guide", referral links, Telegram group funnels, and "DM me" CTAs are engagement farming, not real signal.
3. **KOL/influencer campaigns**: When multiple mid-tier accounts (5K-50K followers) post nearly identical talking points about a project within 24-48 hours, it's likely a paid campaign. Note this in your briefing — the talking points may still contain real information, but the amplification is artificial.
4. **What to do with spam**: Don't just filter it out silently. If a significant portion of results (>30%) are coordinated spam, this is itself a finding worth reporting — it tells the reader about the state of the discourse and what information environment they're operating in.

## Search Strategy by Question Type

- **Event reactions** ("What did people think of X keynote/launch?"): Use `--sort recent --since 1d` for at least one query to capture post-event reactions. Combine with `--sort likes` for best overall takes. If the event is very recent (< 24h), prioritize `--sort recent` over `--sort likes` since engagement hasn't accumulated yet.
- **Niche protocols with low X presence** (DeFi insurance, specific standards): When named protocol searches return very few results, broaden to the problem space. E.g., if "Nexus Mutual" returns little, also search "DeFi insurance" or "protocol cover" or "smart contract exploit insurance". Search for adjacent ecosystems that discuss the same problem.
- **"This week" questions**: Use `--since 7d` (default) but also include one `--since 1d --sort recent` query to catch breaking developments that haven't accumulated likes yet.
- **Competitive comparisons** ("X vs Y vs Z"): Run one broad comparison query, then one query per named competitor for their specific community's perspective.
- **Ecosystem pulse** ("What's new in X?"): Prefer `--sort likes` for established signals, but include one `--sort recent --since 1d` query for breaking developments.

## Heartbeat Integration

On heartbeat, can run `watchlist check` to see if key accounts posted anything notable. Flag to Frank only if genuinely interesting/actionable — don't report routine tweets.

## File Structure

```
skills/x-research/
├── SKILL.md           (this file)
├── x-search.ts        (CLI entry point)
├── lib/
│   ├── api.ts         (X API wrapper: search, thread, profile, tweet)
│   ├── cache.ts       (file-based cache, 15min TTL)
│   └── format.ts      (Telegram + markdown formatters)
├── data/
│   ├── watchlist.json  (accounts to monitor)
│   └── cache/          (auto-managed)
└── references/
    └── x-api.md        (X API endpoint reference)
```
