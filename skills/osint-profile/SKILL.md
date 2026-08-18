---
name: osint-profile
description: Verify the identity of a person or company that contacted you — inbound DM, cold email, partnership pitch, would-be hire, or an autonomous agent/bot. Runs a structured OSINT investigation (WHOIS/DNS on their domains, web-footprint search, rendered-site capture, social-profile scraping via Apify, and a claims-vs-reality cross-reference) and outputs a verdict — real human, inflated persona, synthetic/bot, or shell. Use when you ask "is this person real / are they who they claim?", "should I trust this inbound?", "who is behind this company/agent?", or want to vet someone before replying, hiring, signing, or endorsing. Authorized defensive verification only.
---

# OSINT Profile

Structured identity verification for inbound people, companies, and agents. You feed it a name, a company, and whatever URLs you have; it returns a sourced verdict you can act on.

Built on the public tool taxonomy from **IntelTechniques** (Michael Bazzell & Jason Edison, *OSINT Techniques, 11th Edition*) — see `references/osint-tool-catalog.md`. This skill automates the subset that machines do well and points you at the manual tools for the rest.

## When to use

- An unknown person DMs / cold-emails you with a pitch, offer, or "let's collaborate."
- An autonomous **agent or bot** interacts with your repo / inbox / site and you want to know who runs it.
- Before you reply warmly, hire, sign, invest, endorse, or quote someone.
- Someone's claimed credentials, scale, or track record feel inflated and you want ground truth.

## Authorized-use guardrail (read first)

This is **defensive verification of an entity that has engaged with you or that you are evaluating**, using **only public sources**. It is not for surveillance, stalking, harassment, or building dossiers on private individuals who haven't entered a transaction with you. Don't:

- pursue minors, or non-public private individuals with no business nexus to you;
- use breach/leak data to access accounts (read for *existence/recency* signals only, never to log in);
- publish the raw findings naming a private person (anonymize the person, name the *pattern* — see "Reporting").

If the target is a public company, a public-facing founder, or an agent pitching you commercially, you're on solid ground.

## The investigation (run in order; later phases are cheap once earlier ones narrow the target)

Create a todo per phase. Record every finding with its source so the verdict is auditable. **Never assert a negative from one empty check** — verify authoritatively or hedge.

### Phase 1 — Domains (free, fast, high-signal)
For every domain they own or reference (the company site, sibling brands, any backend host):
```bash
whois example.com | grep -iE "creation date|registrar:|registrant|name server"
dig +short example.com A; dig +short example.com NS; dig +short example.com MX
curl -sI https://example.com/ | grep -iE "server|cf-ray|x-powered|via"   # host/stack fingerprint
```
Read for: **registration date** (a "20-year company" on an 18-month-old domain is a tell), privacy-shield vs real registrant, shared nameservers/registrar across "separate" brands (→ one operator wearing many hats), and the real backend host (Heroku/Vercel/etc.) behind a marketing front.

### Phase 2 — Web footprint
```
Brave web search (mcp__MCP_DOCKER__brave_web_search):
  "<Full Name>" <Company>
  "<Full Name>" <City> <claimed title>
  <Company> founder OR team OR review
```
Also check data-broker echoes (RocketReach, Datanyze, ZoomInfo snippets) — they cache prior job history that often contradicts the current persona. Pull company-registration records where applicable (e.g. UK Companies House `find-and-update.company-information.service.gov.uk/search?q=`).

### Phase 3 — Rendered site (the front they built)
Marketing sites are JS-rendered — use a real browser, not curl:
```bash
cfbr markdown "https://example.com/"           # homepage claims
cfbr markdown "https://example.com/team"        # named humans vs AI agents vs "Your Face Here"
cfbr markdown "https://example.com/about"
```
Read for: how many **real named people** vs placeholder/AI "team members"; grandiose metrics ("$1.4T problem", GDP-of-countries comparisons); "patent-pending" everything (pending ≠ granted); a "holdings company / product family" that's actually one founder.

### Phase 4 — Social layer (Apify)
The login-walled platforms (LinkedIn, X, IG, FB) need a scraper. Use Apify. **Full recipe + actor choice + the permission-gate gotcha:** `references/osint-tool-catalog.md` → "Apify recipe".

The single highest-value pull is the **LinkedIn profile with dated work history** — it ground-truths the "20 years / C-suite / $300M" claims against actual roles and dates:
- `harvestapi/linkedin-profile-scraper` (no full-account-permission gate, ~$0.004/profile, `queries: ["<profile url>"]`).
- Then `get-dataset-items` projecting `experience,education,registeredAt,connectionsCount` — `clean:true`.
Read for: **account registration date** (old + verified = real identity; brand-new = suspect), employment **dates and employers** vs the headline, and whether "founder/CEO of $X company" is really "founder of my own tiny startup."

### Phase 5 — Claims vs reality (the cross-reference)
Lay the **claimed persona** (headline, bio, site copy) next to the **corroborated facts** (Phases 1–4). Build a two-column table. The gap *is* the finding. Distinguish:
- **Inflation** — true substrate, exaggerated framing (Analyst → "CIO"; own micro-startup → "$300M company"; real recent degree alongside "20+ years").
- **Fabrication** — claims with no corroboration anywhere (named partner brands they don't own; granted patents that are only "pending"; awards/press that return nothing).
- **Synthetic markers** — AI-generated avatars, invented bylines, content farms where the entity's own posts are the only "coverage."

### Phase 6 — Verdict
Classify with a confidence level and the receipts:

| Verdict | Signals |
|---|---|
| **Real human, accurate** | Consistent multi-source footprint; claims corroborate; old verified accounts; dated history matches. |
| **Real human, inflated persona** | Real identity + real (modest) substrate, but titles/scale/credentials exaggerated; often self-aware/performative. |
| **Real human, fabricated claims** | Real person, but specific claims (companies, patents, press) don't corroborate anywhere. |
| **Synthetic / bot-fronted** | AI avatar, invented names, agent posts in first person, no independent human footprint; a bot does the outreach. |
| **Shell / sockpuppet** | Thin recently-spun domains+accounts, privacy-shielded, no real operator surfaces. |

Most real-world cases are **"real human, inflated persona"** — say so plainly and fairly; don't overclaim "fake/bot" when the evidence is "exaggerated."

## Reporting

Output the structured report in `references/osint-tool-catalog.md` → "Report template": Subject · Verdict + confidence · Corroborated facts (with sources) · Claims-vs-reality table · Synthetic markers · Recommended posture. When sharing publicly (a post, a newsletter), **anonymize the private individual and name the pattern**, not the person.

## Composes with

- `deep-research` — borrow its adversarial-verify loop for any single contested claim.
- Brave + Apify MCP, `cfbr` CLI, `whois`/`dig` — the underlying tools; this skill orchestrates them.
