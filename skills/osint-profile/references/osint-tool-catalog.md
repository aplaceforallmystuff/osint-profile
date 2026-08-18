# OSINT Tool Catalog

The automatable stack this skill drives, plus the manual tool index for deeper digs. The manual taxonomy is from **IntelTechniques** (Bazzell & Edison, *OSINT Techniques, 11th Edition*) — <https://inteltechniques.com/tools/>. Buy the book; it funds the free tools.

## Automatable subset (what this skill runs)

| Layer | Tool | Notes |
|---|---|---|
| Domain registration | `whois <domain>` | Creation date, registrar, registrant/privacy, nameservers. Run on every sibling brand — shared NS/registrar = one operator. |
| DNS / hosting | `dig +short <domain> A/NS/MX`, `curl -sI` | Real backend host behind the marketing front; MX reveals email provider. |
| Web footprint | Brave MCP (`mcp__MCP_DOCKER__brave_web_search`) | Name+company, name+city+title, company+founder/team/review. Free, broad. |
| Data-broker echo | Brave snippets → RocketReach / Datanyze / ZoomInfo | Cached *prior* job history that contradicts the current persona. |
| Company registry | Companies House (UK), OpenCorporates, SEC EDGAR (US) | Is the "Ltd/Inc" real? Who are the officers? |
| Rendered site | `cfbr markdown <url>` (Cloudflare Browser Rendering) | JS-rendered marketing sites; capture `/team`, `/about`, founder pages. |
| Social profiles | **Apify** (see recipe below) | LinkedIn/X/IG/FB behind login walls. |
| App-store presence | `itunes.apple.com/lookup?id=<id>`, Play Store listing | Seller name, real release date (vs claimed launch), rating count (traction). |

## Apify recipe (the social layer)

Discover actors with `mcp__apify__search-actors` (broad keyword, e.g. `LinkedIn profile`). Pick by success rate + simple input + **no "requires full access to your account" gate**.

**Gotcha:** some actors (e.g. `dev_fusion/Linkedin-Profile-Scraper`) demand full-account-permission approval in the Apify console before they'll run headless. Don't approve a third-party actor asking for account-level access just to read one profile — prefer one that doesn't.

**Recommended — LinkedIn profile (dated work history):**
- Actor: `harvestapi/linkedin-profile-scraper` (no permission gate, ~$0.004/profile).
- Call: `{"profileScraperMode": "Profile details no email ($4 per 1k)", "queries": ["https://www.linkedin.com/in/<slug>/"]}`
- Then `mcp__apify__get-dataset-items` with `clean: true`, `fields: "experience,education,registeredAt,connectionsCount,followerCount,verified,headline,about,location.linkedinText"`.

**Other useful harvestapi actors:** `linkedin-profile-posts` (post history / engagement authenticity), `linkedin-profile-search-by-name` (find the right profile when you only have a name + company). For X/IG/FB, search the store per platform.

Budget note: Apify free tier is capped (~$5/mo here). One profile pull is fractions of a cent; bulk post-scrapes add up — bound them.

## Manual tool index (IntelTechniques categories)

For anything the automated stack doesn't cover, the IntelTechniques tool pages each hold many query tools. Categories (each is a page at `inteltechniques.com/tools/<Category>.html`):

`Search Engines · Facebook · X (Twitter) · Instagram · LinkedIn · Communities · Email Addresses · Usernames · Names · Addresses · Telephone Numbers · Maps · Documents · Pastes · Images · Videos · Domains · IP Addresses · Business & Government · Vehicles · Virtual Currencies · Breaches & Leaks · Live Audio/Video Streams · APIs`

High-value manual checks to add by hand:
- **Usernames** — pivot a handle across platforms (Sherlock/WhatsMyName-style enumeration).
- **Email** — existence + breach exposure (HaveIBeenPwned for *recency/existence* signal only — never to access accounts).
- **Images** — reverse-search the avatar (Google Lens / Yandex / TinEye); AI-generated or stock = synthetic marker.
- **Breaches & Leaks** — corroborate an identity's age/history; treat as read-only signal.
- **Business & Government** — company registries, trademark/patent offices (verify "patent-pending" claims).

## Report template

```
SUBJECT: <name> / <company>
VERDICT: <real+accurate | real+inflated | real+fabricated | synthetic/bot | shell> (confidence: low/med/high)

CORROBORATED FACTS (with source)
- <fact> — <source>

CLAIMS vs REALITY
| Claim | Reality |
|-------|---------|
| ...   | ...     |

SYNTHETIC / INFLATION MARKERS
- <marker>

RECOMMENDED POSTURE
- <how to engage / not engage>
```
