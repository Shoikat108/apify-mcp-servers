# Apify Standby MCP Servers

Five remote Model Context Protocol (MCP) servers hosted on Apify Standby over stateless Streamable HTTP (`/mcp`). You can connect them directly to Cursor, Claude Desktop, Claude Code, Windsurf, or n8n AI Agent workflows using a single Apify API token.

Four of the five servers require zero third-party API keys. They run on native Node.js HTTP, DNS, and TLS sockets with pure-JavaScript parsers instead of headless browsers, so tool calls return in 1 to 3 seconds inside 256 MB to 512 MB containers. The fifth server connects to Google Blogger API v3 using your own per-request Google API key or OAuth 2.0 access token header.

## Server Comparison

| MCP Server | External API Keys | Tools | What It Does | Apify Store |
| :--- | :--- | :---: | :--- | :--- |
| **Website Lead, Contact & Tech-Stack Auditor** | None | 6 | Extracts verified business emails, phones, and social links; detects CMS, frameworks, analytics, and hosting; scores technical SEO (0-100); converts pages to clean Markdown. | [Store Page](https://apify.com/shoikat108/website-lead-tech-auditor-mcp) |
| **Email Deliverability, DNS & Domain Security** | None | 6 | Verifies email deliverability and MX providers; audits SPF, DKIM, DMARC, MTA-STS, and BIMI; inspects live TLS certificates and HTTP security headers; queries DNS and RDAP. | [Store Page](https://apify.com/shoikat108/email-deliverability-dns-security-mcp) |
| **RSS, Sitemap & Live News Feed Intelligence** | None | 6 | Discovers hidden RSS, Atom, JSON Feed, and XML sitemap URLs; aggregates up to 15 feeds into one deduplicated digest; tracks sitemap updates; searches Google News RSS; extracts article Markdown. | [Store Page](https://apify.com/shoikat108/rss-sitemap-feed-intelligence-mcp) |
| **AI Privacy Guard, PII Redactor & Data Sanitizer** | None | 6 | Redacts PII and leaked developer secrets (OpenAI, Anthropic, AWS, GitHub, Stripe, JWT, PEM); scans for prompt injection and invisible Unicode; repairs malformed LLM JSON; cleans CSVs and HTML tables. | [Store Page](https://apify.com/shoikat108/ai-privacy-pii-data-sanitizer-mcp) |
| **Google Blogger MCP Server** | Per-request Google API key or OAuth token | 36 | Reads public blogs, searches posts, drafts and schedules Markdown/HTML posts, lints Blogger HTML for SEO issues, manages static pages and labels, and exports full blog backups. | [Store Page](https://apify.com/shoikat108/google-blogger-mcp-server) |

## Standby MCP Endpoints

Pass `Authorization: Bearer <YOUR_APIFY_API_TOKEN>` in your MCP client headers to connect to any endpoint below:

```text
https://shoikat108--website-lead-tech-auditor-mcp.apify.actor/mcp
https://shoikat108--email-deliverability-dns-security-mcp.apify.actor/mcp
https://shoikat108--rss-sitemap-feed-intelligence-mcp.apify.actor/mcp
https://shoikat108--ai-privacy-pii-data-sanitizer-mcp.apify.actor/mcp
https://shoikat108--google-blogger-mcp-server.apify.actor/mcp
```

You can generate a free Apify API token from [Apify Console > Settings > Integrations](https://console.apify.com/settings/integrations). Apify includes free monthly platform usage credits on its starter tier.

---

## Quick Setup Snippets

Replace `YOUR_APIFY_API_TOKEN` with your Apify token. Ready-to-copy config files are also available in the [`examples/`](./examples) directory.

### Cursor and Windsurf (`~/.cursor/mcp.json`)

This configuration connects all 4 zero-API-key servers at once:

```json
{
  "mcpServers": {
    "website-lead-auditor": {
      "url": "https://shoikat108--website-lead-tech-auditor-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    },
    "domain-security": {
      "url": "https://shoikat108--email-deliverability-dns-security-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    },
    "feed-intelligence": {
      "url": "https://shoikat108--rss-sitemap-feed-intelligence-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    },
    "privacy-sanitizer": {
      "url": "https://shoikat108--ai-privacy-pii-data-sanitizer-mcp.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN"
      }
    }
  }
}
```

### Claude Desktop (`claude_desktop_config.json`)

Claude Desktop connects to remote Streamable HTTP MCP endpoints through `mcp-remote`:

```json
{
  "mcpServers": {
    "website-lead-auditor": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://shoikat108--website-lead-tech-auditor-mcp.apify.actor/mcp",
        "--header",
        "Authorization: Bearer YOUR_APIFY_API_TOKEN"
      ]
    },
    "domain-security": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://shoikat108--email-deliverability-dns-security-mcp.apify.actor/mcp",
        "--header",
        "Authorization: Bearer YOUR_APIFY_API_TOKEN"
      ]
    },
    "feed-intelligence": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://shoikat108--rss-sitemap-feed-intelligence-mcp.apify.actor/mcp",
        "--header",
        "Authorization: Bearer YOUR_APIFY_API_TOKEN"
      ]
    },
    "privacy-sanitizer": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://shoikat108--ai-privacy-pii-data-sanitizer-mcp.apify.actor/mcp",
        "--header",
        "Authorization: Bearer YOUR_APIFY_API_TOKEN"
      ]
    }
  }
}
```

### Claude Code CLI

Run any of these commands in your terminal to register the servers over HTTP transport:

```bash
claude mcp add --transport http website-lead-auditor \
  https://shoikat108--website-lead-tech-auditor-mcp.apify.actor/mcp \
  --header "Authorization: Bearer YOUR_APIFY_API_TOKEN"

claude mcp add --transport http domain-security \
  https://shoikat108--email-deliverability-dns-security-mcp.apify.actor/mcp \
  --header "Authorization: Bearer YOUR_APIFY_API_TOKEN"

claude mcp add --transport http feed-intelligence \
  https://shoikat108--rss-sitemap-feed-intelligence-mcp.apify.actor/mcp \
  --header "Authorization: Bearer YOUR_APIFY_API_TOKEN"

claude mcp add --transport http privacy-sanitizer \
  https://shoikat108--ai-privacy-pii-data-sanitizer-mcp.apify.actor/mcp \
  --header "Authorization: Bearer YOUR_APIFY_API_TOKEN"
```

### n8n AI Agent (`MCP Client Tool` Node)

Attach an **MCP Client Tool** node to your n8n **AI Agent** node with these settings:

```json
{
  "endpointUrl": "https://shoikat108--website-lead-tech-auditor-mcp.apify.actor/mcp",
  "serverTransport": "httpStreamable",
  "authentication": "headerAuth",
  "headerAuth": {
    "name": "Authorization",
    "value": "Bearer YOUR_APIFY_API_TOKEN"
  }
}
```

Swap `endpointUrl` for any of the other Standby `/mcp` URLs depending on which tools your n8n agent needs.

---

## The 4 Zero-API-Key MCP Servers

Most hosted agent tools wrap paid third-party SaaS APIs, which forces you to juggle separate accounts, rate limits, and monthly subscriptions before running a workflow. These four servers avoid external API dependencies by querying public protocols directly (HTTP, DNS, TLS handshakes, RDAP, RSS/Atom/XML sitemaps) or running deterministic in-memory parsers.

### 1. Website Lead, Contact & Tech-Stack Auditor MCP

- **Apify Store:** [https://apify.com/shoikat108/website-lead-tech-auditor-mcp](https://apify.com/shoikat108/website-lead-tech-auditor-mcp)
- **Standby Endpoint:** `https://shoikat108--website-lead-tech-auditor-mcp.apify.actor/mcp`
- **Pay-Per-Event Pricing:** `$0.005` per single tool call / `$0.015` per full domain audit

**Tools (6):**
- `extract_website_contacts`: Crawls the homepage and up to 3 discovered contact or about pages to pull deduplicated business emails, phone numbers, social links (LinkedIn, X, GitHub, YouTube, Facebook, Instagram), and contact page URLs.
- `detect_tech_stack`: Inspects HTTP headers, cookies, meta generator tags, script URLs, and DOM markers to detect CMS platforms, frontend frameworks, CSS libraries, analytics pixels, payment processors, CRM widgets, and CDN/hosting providers.
- `audit_seo_and_health`: Checks HTTP status, redirect chains, HTTPS, title and meta description lengths, H1 count, canonical tags, OpenGraph tags, `robots.txt`, and `sitemap.xml`, returning a 0 to 100 score.
- `extract_clean_markdown`: Strips navigation, scripts, styles, cookie banners, and footers into clean Markdown with heading outlines and word counts.
- `full_website_lead_audit`: Runs contact discovery, tech-stack detection, and SEO checks in parallel, plus 3 site-specific outreach findings.
- `batch_audit_domains`: Audits up to 10 domains concurrently and returns per-domain reports with a batch summary.

### 2. Email Deliverability, DNS & Domain Security MCP

- **Apify Store:** [https://apify.com/shoikat108/email-deliverability-dns-security-mcp](https://apify.com/shoikat108/email-deliverability-dns-security-mcp)
- **Standby Endpoint:** `https://shoikat108--email-deliverability-dns-security-mcp.apify.actor/mcp`
- **Pay-Per-Event Pricing:** `$0.003` per single check / `$0.012` per full domain security audit

**Tools (6):**
- `verify_email_deliverability`: Checks email syntax, role-based prefixes (`info@`, `admin@`), disposable and free provider lists, MX routability, mail host identity (Google Workspace, Microsoft 365, Zoho, Proton, Cloudflare, Fastmail), and SPF/DMARC presence without sending intrusive port-25 SMTP probes.
- `audit_email_auth`: Audits SPF, DMARC, MTA-STS, BIMI, and DKIM across 10 common selectors plus custom selectors, outputting a 0 to 100 score and copy-ready TXT fix records.
- `inspect_ssl_and_headers`: Performs a direct TLS handshake on port 443 to check certificate issuer, SANs, protocol, and days until expiry, then grades HSTS, CSP, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, and `Permissions-Policy` from `A+` to `F`.
- `lookup_dns_and_rdap`: Resolves `A`, `AAAA`, `MX`, `TXT`, `NS`, `CNAME`, `CAA`, and `SOA` records alongside public RDAP registrar, domain age, and DNSSEC status.
- `full_domain_security_audit`: Combines DNS, RDAP, email authentication, TLS inspection, and HTTP header grading into one 0 to 100 trust report with top 5 prioritized fixes.
- `batch_verify_emails`: Verifies up to 25 email addresses concurrently with per-domain DNS caching.

### 3. RSS, Sitemap & Live News Feed Intelligence MCP

- **Apify Store:** [https://apify.com/shoikat108/rss-sitemap-feed-intelligence-mcp](https://apify.com/shoikat108/rss-sitemap-feed-intelligence-mcp)
- **Standby Endpoint:** `https://shoikat108--rss-sitemap-feed-intelligence-mcp.apify.actor/mcp`
- **Pay-Per-Event Pricing:** `$0.003` per single feed or article call / `$0.010` per multi-feed digest or sitemap scan

**Tools (6):**
- `discover_site_feeds`: Checks HTML `<link rel="alternate">` tags, visible feed anchors, `/robots.txt` sitemap directives, and fallback paths (`/feed`, `/rss.xml`, `/atom.xml`, `/feed.json`, `/sitemap.xml`), verifying live payloads to filter out soft-404 pages.
- `fetch_and_parse_feed`: Parses RSS 2.0, RSS 1.0, Atom, and JSON Feed (`jsonfeed.org`) documents into normalized items with recency and keyword filters.
- `search_live_topic_news`: Queries public Google News RSS by keyword, company, or topic with language and country parameters, returning deduplicated newest-first headlines.
- `extract_article_markdown`: Pulls JSON-LD and meta authorship/date fields from public articles and strips page clutter into clean Markdown.
- `aggregate_multi_feeds`: Fetches up to 15 feeds concurrently, deduplicates by canonical URL and normalized title, and builds a newest-first briefing digest.
- `parse_sitemap_updates`: Reads XML `<urlset>` sitemaps (including `.xml.gz`) and nested `<sitemapindex>` files to spot newly published competitor or documentation URLs by path or `lastmod` timestamp.

### 4. AI Privacy Guard, PII Redactor & Data Sanitizer MCP

- **Apify Store:** [https://apify.com/shoikat108/ai-privacy-pii-data-sanitizer-mcp](https://apify.com/shoikat108/ai-privacy-pii-data-sanitizer-mcp)
- **Standby Endpoint:** `https://shoikat108--ai-privacy-pii-data-sanitizer-mcp.apify.actor/mcp`
- **Pay-Per-Event Pricing:** `$0.002` per single redact, scan, or JSON repair / `$0.008` per full guard pipeline or table clean

**Tools (6):**
- `redact_pii_and_secrets`: Tokenizes (`[EMAIL_1]`, `[SECRET_1]`), masks, or audits emails, phone numbers, Luhn-checked payment cards, SSNs/tax IDs, Mod-97 IBANs, IPv4 addresses, and leaked API credentials (OpenAI, Anthropic, GitHub, AWS, Google, Stripe, Slack, Bearer JWTs, PEM keys).
- `scan_prompt_injection_and_hidden_text`: Flags instruction overrides, system prompt extraction attempts, role-hijack tokens, hidden HTML/Markdown exfiltration patterns, and strips zero-width characters, RTL overrides (`U+202E`), and Unicode tag smuggling.
- `repair_and_normalize_json`: Strips Markdown code fences and JS comments, quotes bare keys, fixes single quotes and trailing commas, converts Python literals (`True`, `False`, `None`), and closes truncated brackets on broken LLM or webhook outputs.
- `clean_and_dedupe_tabular_data`: Parses messy CSV, TSV, semicolon/pipe exports, Markdown tables, or JSON arrays; normalizes headers to `snake_case`; drops duplicates; infers column types; and optionally redacts PII across cells.
- `extract_clean_tables_from_url`: Pulls HTML `<table>` elements (handling `colspan` and `rowspan`) from any public URL into structured JSON and GitHub-Flavored Markdown tables.
- `full_ai_input_guard_and_clean`: Runs Unicode scrubbing, prompt-injection scoring, whitespace cleanup, and PII/secret redaction in one step before untrusted text reaches an LLM.

---

## Bring-Your-Own-Token CMS Server

### 5. Google Blogger MCP Server (36 Tools)

- **Apify Store:** [https://apify.com/shoikat108/google-blogger-mcp-server](https://apify.com/shoikat108/google-blogger-mcp-server)
- **Standby Endpoint:** `https://shoikat108--google-blogger-mcp-server.apify.actor/mcp`
- **Pay-Per-Event Pricing:** `$0.002` per read or SEO lint call / `$0.005` per write or publish call

Connects AI agents to Google Blogger API v3 using per-request credential headers that are never stored on disk:
- Pass `x-blogger-api-key` for public read-only research (`get_blog_info`, `list_posts`, `search_posts`, `get_post`, `list_pages`, `list_comments`).
- Pass `x-google-access-token` (OAuth 2.0 scope `https://www.googleapis.com/auth/blogger`) and optional `x-blogger-blog-id` to draft Markdown or HTML posts (`is_draft: true` by default), run HTML SEO audits (`audit_post_html`), schedule publications, bulk-edit labels or broken links with `dry_run` previews, manage static pages, and export full Markdown + YAML frontmatter backups.

**Cursor config example for Google Blogger:**

```json
{
  "mcpServers": {
    "google-blogger": {
      "url": "https://shoikat108--google-blogger-mcp-server.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_API_TOKEN",
        "x-google-access-token": "YOUR_GOOGLE_OAUTH_ACCESS_TOKEN",
        "x-blogger-blog-id": "YOUR_NUMERIC_BLOG_ID"
      }
    }
  }
}
```

---

## Security & Runtime Notes

- **Stateless per-request isolation:** Each `/mcp` request spins up an isolated `@modelcontextprotocol/sdk` `StreamableHTTPServerTransport` instance. Credentials and payloads are handled in memory and are never logged or shared across requests.
- **SSRF protection on all network tools:** URL and domain inputs reject `localhost`, private IPv4/IPv6 ranges (`10.x`, `172.16-31.x`, `192.168.x`, `fc00::/7`), loopback addresses, and cloud metadata endpoints (`169.254.x.x`) across initial requests and redirect hops.
- **Static HTTP vs headless browsers:** The web and feed servers fetch raw HTTP responses and parse HTML/XML directly rather than booting Chromium. Pages that render 100% of their content client-side behind JavaScript bot challenges will return partial DOM content, while standard marketing sites, blogs, docs, sitemaps, and DNS/TLS endpoints finish in a couple of seconds at a fraction of browser compute cost.

## License

MIT. See [LICENSE](./LICENSE).
