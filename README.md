# SerpAPI Skill for OpenClaw

Google Search API via SerpAPI for OpenClaw - Real-time search results with high freshness for tracking latest LLM versions, tech trends, and competitive research.

## About

This skill enables OpenClaw agents to access real-time Google search results via SerpAPI. Unlike traditional search APIs, SerpAPI provides immediate access to Google's freshest results, making it perfect for tracking rapidly changing information like LLM versions, API changes, tech trends, and competitive intelligence.

## Why SerpAPI?

**Real-Time Information Freshness**
- Google search results are always fresh
- No stale cached data
- Perfect for tracking fast-changing tech landscape

**Key Use Cases:**
- 🤖 **LLM Version Tracking** - Latest Claude, GPT, Gemini versions and pricing
- 📚 **Tech Trends** - New libraries, frameworks, and tools
- 🔄 **API Changes** - Breaking changes, deprecations, new features
- 📰 **News Monitoring** - Recent developments (past hour/day/week)
- 🏢 **Competitive Research** - What competitors are launching
- 🐛 **Problem Solving** - Find recent solutions to technical issues

## Installation

1. Copy this skill directory to your OpenClaw workspace:
   ```bash
   cp -r serpapi ~/.openclaw/workspace/skills/
   ```

2. Create the API configuration file:
   ```bash
   mkdir -p ~/.clawdbot
   cat > ~/.clawdbot/serpapi-config.json << 'EOF'
   {
     "apiKey": "your_serpapi_key_here"
   }
   EOF
   ```

3. Replace `your_serpapi_key_here` with your SerpAPI key from https://serpapi.com/

## Usage

The skill provides Bash helper scripts for common operations:

### Basic Search
```bash
~/.openclaw/workspace/skills/serpapi/scripts/search.sh "your query"
```

### Recent News (Past 24h)
```bash
~/.openclaw/workspace/skills/serpapi/scripts/search_news_24h.sh "your topic"
```

### Japanese Search
```bash
~/.openclaw/workspace/skills/serpapi/scripts/search_ja.sh "検索クエリ"
```

### Latest LLM Info
```bash
~/.openclaw/workspace/skills/serpapi/scripts/search_llm.sh "Claude 4"
```

## Real-World Examples

### Track Latest LLM Versions
```bash
# Check Claude 4 latest version
~/.openclaw/workspace/skills/serpapi/scripts/search_llm.sh "Claude 4 latest version 2026"

# Check GPT-5 release
~/.openclaw/workspace/skills/serpapi/scripts/search.sh "GPT-5 release date"

# Check Gemini updates
~/.openclaw/workspace/skills/serpapi/scripts/search_news_24h.sh "Gemini 2 Pro updates"
```

### Monitor Tech Changes
```bash
# Python 3.14 new features
~/.openclaw/workspace/skills/serpapi/scripts/search.sh "Python 3.14 new features"

# React 19 breaking changes
~/.openclaw/workspace/skills/serpapi/scripts/search.sh "React 19 breaking changes"

# Node.js latest version
~/.openclaw/workspace/skills/serpapi/scripts/search.sh "Node.js latest version 2026"
```

### Competitive Intelligence
```bash
# Latest AI startup funding
~/.openclaw/workspace/skills/serpapi/scripts/search_news_24h.sh "AI startup funding"

# New AI tools launched this week
~/.openclaw/workspace/skills/serpapi/scripts/search.sh "new AI tool launch 2026"

# Competitor product updates
~/.openclaw/workspace/skills/serpapi/scripts/search_news_24h.sh "OpenAI new features"
```

### Technical Problem Solving
```bash
# Find recent solutions
~/.openclaw/workspace/skills/serpapi/scripts/search.sh "Node.js memory leak fix 2026"

# Check if others have similar issues
~/.openclaw/workspace/skills/serpapi/scripts/search.sh "error 0x80070005 Windows 11 fix"

# Find latest best practices
~/.openclaw/workspace/skills/serpapi/scripts/search.sh "Next.js 15 best practices"
```

## API Examples

### Basic Search
```bash
curl -s "https://serpapi.com/search?q=AI+agents&api_key={apiKey}&num=10" \
  | jq '.organic_results[] | {title, link, snippet}'
```

### News (Past 24 Hours)
```bash
curl -s "https://serpapi.com/search?q=OpenAI&api_key={apiKey}&tbm=nws&tbs=qdr:d" \
  | jq '.organic_results[] | {title, link, date}'
```

### Japanese Results
```bash
curl -s "https://serpapi.com/search?q=AIエージェント&api_key={apiKey}&gl=jp&hl=ja" \
  | jq '.organic_results[] | {title, link}'
```

### Date Range Search
```bash
# Custom date range
curl -s "https://serpapi.com/search?q=AI+trends&api_key={apiKey}&tbs=cdr:1,cd_min:2025-01-01,cd_max:2025-12-31" \
  | jq '.organic_results[]'
```

## Configuration

API credentials are stored in `~/.clawdbot/serpapi-config.json`:

```json
{
  "apiKey": "your_api_key_here"
}
```

## Query Parameters

| Parameter | Description | Example |
|-----------|-------------|---------|
| `q` | Search query (required) | `Claude 4` |
| `type` | Search type | `search` (default), `news` |
| `engine` | Search engine | `google` (default), `bing`, `duckduckgo` |
| `google_domain` | Google domain | `google.com`, `google.co.jp` |
| `gl` | Country code | `us`, `jp`, `uk`, `de` |
| `hl` | Language code | `en`, `ja`, `de`, `fr` |
| `num` | Number of results | `10` (default), `20` |
| `tbm` | Time filter | `nws` (news), `isch` (images), `vid` (videos) |
| `tbs` | Advanced operators | `qdr:d` (past day), `cdr:1,cd_min:...,cd_max:...` |

## Time-Based Search (tbs)

- `qdr:h` - Past hour
- `qdr:d` - Past 24 hours
- `qdr:w` - Past week
- `qdr:m` - Past month
- `qdr:y` - Past year
- `cdr:1,cd_min:YYYY-MM-DD,cd_max:YYYY-MM-DD` - Custom date range

## Country & Language Codes

### Google Domains
- `google.com` - US (default)
- `google.co.jp` - Japan
- `google.co.uk` - UK
- `google.de` - Germany

### Country Codes (gl)
- `us` - United States
- `jp` - Japan
- `uk` - United Kingdom
- `de` - Germany

### Language Codes (hl)
- `en` - English
- `ja` - Japanese
- `de` - German
- `fr` - French

## SerpAPI vs Brave Search API

Both APIs complement each other:

| Feature | SerpAPI | Brave Search API |
|---------|---------|------------------|
| **Source** | Google results | Brave's independent index |
| **Freshness** | Real-time Google | Real-time Brave |
| **Coverage** | Google's massive index | Brave's privacy-focused index |
| **Privacy** | Standard Google | Privacy-focused |
| **Cost** | 100 searches/month (free) | 2,000 requests/month (free) |
| **Best For** | Latest trends, Google-specific results | Privacy-focused alternative search |

**Recommendation:** Use both APIs for comprehensive search:
- SerpAPI for Google results and maximum freshness
- Brave Search API for privacy-focused alternative results

## Requirements

- OpenClaw workspace
- SerpAPI key from https://serpapi.com/
- `curl` and `jq` for scripts

## Rate Limits

- Free plan: 100 searches/month
- Paid plans: Higher limits available
- Check https://serpapi.com/ for current pricing

## License

MIT

## Author

Created for OpenClaw by Jun Suzuki

---

For more information about SerpAPI, visit: https://serpapi.com/
