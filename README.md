# OSINT Profile

*Verify the identity of a person or company that contacted you.*

![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)
![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-6C5CE7)

![OSINT Profile](docs/images/architecture-diagram.png)

A Claude Code (Agent Skill) for **verifying the identity of a person or company that contacted you** — an inbound DM, a cold email, a partnership pitch, a would-be hire, or an autonomous agent/bot.

You give it a name, a company, and whatever URLs you have. It runs a structured OSINT pass and returns a sourced verdict: **real human, inflated persona, synthetic/bot, or shell.**

## Why

Agentic tooling now lets bots slide into your repos, issues, and inboxes — and lets anyone spin up a polished multi-brand "founder" persona in a weekend. The trust rails shipped without a distrust layer. This skill is a small distrust layer: a repeatable way to check *who you're actually dealing with* before you reply, hire, sign, or endorse.

## Install

```bash
# In Claude Code:
/plugin marketplace add aplaceforallmystuff/marketplace
/plugin install osint-profile@jim-christian
```

<details>
<summary>Manual install (without the marketplace)</summary>

```bash
git clone https://github.com/aplaceforallmystuff/osint-profile.git ~/.claude/skills/osint-profile
```
</details>

## Use cases

- An unknown person DMs or cold-emails you with a pitch, offer, or "let's collaborate."
- An autonomous **agent or bot** interacts with your repo, inbox, or site and you want to know who runs it.
- Before you reply warmly, hire, sign, invest, endorse, or quote someone.
- Someone's claimed credentials, scale, or track record feel inflated and you want ground truth.
- A "holdings company" or "product family" pitching you looks like it might be one operator wearing many hats.

## What it does

1. **Domains** — WHOIS/DNS/host fingerprint on every domain and sibling brand (registration age, shared infra, the real backend behind the marketing front).
2. **Web footprint** — search + data-broker echoes + company registries.
3. **Rendered site** — captures `/team` and `/about` (real humans vs AI "team members" vs placeholders).
4. **Social** — LinkedIn/X/IG/FB profile + post scraping via Apify (dated work history vs the headline claims).
5. **Claims vs reality** — a two-column cross-reference; the gap is the finding.
6. **Verdict** — classified, with confidence and receipts.

## Example

Invoke it by describing the task in Claude Code:

```
Verify this person who DM'd me — "Jordan Vale, founder & CEO of Vale Holdings,
20 years in fintech." Site: valeholdings.io
```

It works the phases in order and returns a sourced verdict. *Illustrative output:*

```
Subject: Jordan Vale / Vale Holdings (valeholdings.io)
Verdict: Real human, inflated persona (confidence: high)

Corroborated:
- Domain registered 14 months ago (WHOIS), privacy-shielded — not a "20-year" firm.
- LinkedIn registered 2023, 3 dated roles; most recent "founder, own startup."
- /team lists 6 "members"; only 1 has an independent footprint.

Claims vs reality:
  "20 years in fintech"      → LinkedIn shows ~4, one prior analyst role.
  "$300M holdings company"   → single founder, one product, no filings found.

Recommended posture: engage cautiously; treat scale claims as unverified.
```

## Tools it composes

- `whois` / `dig` / `curl`
- Brave Search (MCP) for web footprint
- [Cloudflare Browser Rendering](https://developers.cloudflare.com/browser-rendering/) (`cfbr`) for JS-rendered sites
- [Apify](https://apify.com) actors for login-walled social platforms

See [`references/osint-tool-catalog.md`](references/osint-tool-catalog.md) for the full catalog and the Apify recipe.

## Authorized use only

Defensive verification of an entity that has engaged with you or that you are evaluating, using **public sources only**. Not for surveillance, harassment, or dossiers on private individuals with no business nexus. When sharing findings publicly, **anonymize the private individual and name the pattern**, not the person.

## Credits

Built on the public tool taxonomy from **IntelTechniques** — Michael Bazzell & Jason Edison, *OSINT Techniques, 11th Edition* (<https://inteltechniques.com/tools/>). If this is useful, buy the book; it funds the free tools.

## License

MIT — see [LICENSE](LICENSE).
