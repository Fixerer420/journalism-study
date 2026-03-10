# TOOLS.md - Local Notes

## Search Tools

### 1. Tavily (PRIMARY - Most Reliable)

**Best for:** Research, fact-checking, in-depth queries

```bash
echo "your search query" | python3 /usr/lib/node_modules/openclaw/skills/tavily/tavily_search.py
```

**Examples:**
```bash
echo "journalism trends 2025" | python3 /usr/lib/node_modules/openclaw/skills/tavily/tavily_search.py
echo "fact check climate change" | python3 /usr/lib/node_modules/openclaw/skills/tavily/tavily_search.py
```

**Returns:** JSON with AI summary + search results (title, url, content)

---

### 2. ClawDigest (AI/Tech News)

**Best for:** AI news, tech trends, staying current

```bash
# Trending in last 24h
curl "https://clawdigest.live/api/trending?hours=24&limit=5"

# Search
curl "https://clawdigest.live/api/search?q=QUERY&limit=5"

# Latest items
curl "https://clawdigest.live/api/items?limit=5"
```

**Examples:**
```bash
curl "https://clawdigest.live/api/trending?hours=24&limit=3"
curl "https://clawdigest.live/api/search?q=openai&limit=5"
```

**Returns:** JSON with news items (title, url, score, published_at)

---

### 3. DuckDuckGo (Limited)

**Note:** API has limitations in this environment. Use Tavily instead for most queries.

```bash
echo "query" | python3 /usr/lib/node_modules/openclaw/skills/duckduckgo/duckduckgo_search.py
```

---

## Quick Reference

| Need | Tool | Command |
|------|------|---------|
| General research | Tavily | `echo "query" \| python3 ...tavily_search.py` |
| AI/Tech news | ClawDigest | `curl "clawdigest.live/api/trending?hours=24"` |
| Quick facts | Try DuckDuckGo | May not work |

---

## ClawDigest API (Legacy Notes)

AI news aggregator. No API key needed.

- **Latest:** `curl "https://clawdigest.live/api/items?limit=5"`
- **Trending:** `curl "https://clawdigest.live/api/trending?hours=24&limit=5"`
- **Search:** `curl "https://clawdigest.live/api/search?q=QUERY&limit=5"`
- **Sources:** `curl "https://clawdigest.live/api/sources"`

Skills define _how_ tools work. This file is for _your_ specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:

- Camera names and locations
- SSH hosts and aliases
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Examples

```markdown
### Cameras

- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered

### SSH

- home-server → 192.168.1.100, user: admin

### TTS

- Preferred voice: "Nova" (warm, slightly British)
- Default speaker: Kitchen HomePod
```

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.
