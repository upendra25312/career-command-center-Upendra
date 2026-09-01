# Search Queries for Job Scraper

<!-- Populated by /setup 2026-09-01 for Upendra Kumar. Re-run /setup --section search to update. -->

## Installed portal CLIs (primary for `/scrape`)

`/scrape` discovers every portal skill under `.agents/skills/*/SKILL.md` and runs its CLI first. Shipped country-agnostic CLIs include `linkedin-search` and `freehire-search`; the four Danish demos (Jobindex, Jobbank, Jobdanmark, Jobnet) ship **disabled** and are not relevant to an India-based search - leave them disabled.

No Indian job-board CLI ships with the framework, and `/add-portal` could not build one (investigated 2026-09-01):

- **Naukri** and **Foundit/Monster India** — `robots.txt` explicitly disallows Claude's crawlers (`Claude-User`, `claudebot`). Not scraped directly; covered only via Google's index (`site:naukri.com` below).
- **Hirist** and **TimesJobs** — rebuilt as SPAs backed by anti-bot APIs (captcha detection, signed `x-*` headers, credentialed requests). Defeat the zero-dependency `bun + fetch` portal-skill pattern.
- **Instahyre** — has an open JSON API (`/api/v1/job_search`) but, unauthenticated, it supports only job-function browsing + pagination: no free-text keyword search and no job descriptions. Fails the portal-skill contract's `--query` requirement.

So for India the working direct-search path is the **`linkedin-search` CLI**; everything else runs through the `site:` WebSearch fallback below.

**Language scope:** All target roles are English-language. Write queries in English only (Hindi is native but not used in postings for cloud-architect roles).

## Search Sites

Primary:
- **linkedin.com/jobs** - LinkedIn job listings (filter: India / Remote / Delhi NCR); direct-search via the `linkedin-search` CLI
- **naukri.com** - India's largest general job board (Google-index only; see note above)
- **hirist.tech** - India's largest tech-only board; best fit for senior cloud/Azure roles (Google-index only)
- **instahyre.com** - curated senior-tech roles (Google-index only)
- **indeed.co.in** - broad coverage, good for remote filters

Secondary (company career pages via Google):
- Microsoft, Google, AWS careers (Cloud Solution Architect / Customer Engineer / Professional Services)
- Global SIs and Microsoft partners: Accenture, Cognizant, Capgemini, Wipro, Infosys, TCS, Kyndryl, Rackspace Technology, Insight, Avanade, Hexaware, LTIMindtree
- BFSI and regulated enterprises building Azure platforms in-house

## Query Categories

Queries are grouped by priority. Combine each with a location term (`remote India`, `Noida`, `Gurgaon`, `Delhi NCR`) where the site supports it.

### Priority 1: Presales / Solution Architect (Azure)

Strongest and most desired direction: a named presales/solutioning seat with delivery accountability.

```
site:naukri.com "Azure Solution Architect" presales India
site:naukri.com "Cloud Solution Architect" (presales OR pre-sales) India
site:naukri.com "Solutions Architect" Azure (TCO OR "business case") India
site:hirist.tech "Azure Solution Architect" (presales OR "solution architect")
site:linkedin.com/jobs "Azure Presales Architect" India
site:linkedin.com/jobs "Cloud Solution Architect" (Microsoft OR partner) India remote
site:linkedin.com/jobs "Solution Architect" Azure migration presales India
```

### Priority 2: Cloud / Platform Architect (CAF/ALZ, migration, security)

Core delivery strength: Azure landing zones, migration programs, security architecture.

```
site:naukri.com "Azure Architect" ("landing zone" OR CAF OR ALZ) India
site:naukri.com "Cloud Architect" Azure migration India
site:naukri.com "Platform Architect" Azure (Terraform OR IaC) India
site:hirist.tech "Azure Architect" (CAF OR "landing zone" OR migration)
site:linkedin.com/jobs "Azure Landing Zone" architect India
site:linkedin.com/jobs "Cloud Migration Architect" Azure India remote
site:linkedin.com/jobs ("Cloud Security Architect" OR "Cybersecurity Architect") Azure India
```

### Priority 3: Delivery / Engagement Lead

Adjacent: leading architects and engineers, delivery governance, program ownership.

```
site:naukri.com "Delivery Architect" Azure cloud India
site:naukri.com ("Engagement Lead" OR "Practice Lead") Azure cloud India
site:naukri.com "Cloud Delivery Manager" Azure architect India
site:linkedin.com/jobs "Azure Practice Lead" India
site:linkedin.com/jobs ("Cloud Delivery Lead" OR "Cloud Engagement Manager") India
```

### Priority 4: AI Governance / AI Platform, and broader technical

Growth strand plus a wider net.

```
site:naukri.com ("AI Governance" OR "Responsible AI" OR "AI Platform Architect") Azure India
site:naukri.com "Azure AI" architect ("Foundry" OR governance OR compliance) India
site:linkedin.com/jobs "AI Governance" architect India
site:linkedin.com/jobs "Enterprise Architect" Azure (TOGAF) India
site:naukri.com "Principal Architect" Azure India
site:linkedin.com/jobs "technical consultant" Azure cloud India remote
```

## Location Filter

When evaluating results, verify the job location is workable:
- **Remote (India-based):** ideal
- **Delhi NCR - Noida, Gurugram/Gurgaon, Delhi, Ghaziabad, Greater Noida:** acceptable (hybrid/onsite fine)
- **Other Indian metros (Bengaluru, Hyderabad, Pune, Chennai, Mumbai, Kolkata):** borderline - only if remote-friendly or the user flags interest
- **Onsite outside India / relocation abroad:** too far (deal-breaker)

## Language Filter

All target roles are English-language; no language gate concerns. Postings requiring an Indian regional language on the job are rare for these roles - if one appears, apply `04-job-evaluation.md`'s Language Gate against the Languages table (English, Hindi).

## Date Filter

Only include jobs posted within the last 14 days, or with an application deadline that has not yet passed. If a posting date cannot be determined, include it but flag as "date unknown".

## Adapting Queries

If the user specifies a focus area, select queries from the matching category and also generate 2-3 custom queries for that focus. For example:
- "/scrape presales" -> Priority 1 queries + custom presales-specific queries
- "/scrape AI governance" -> Priority 4 AI queries + custom Azure AI Foundry / responsible-AI queries
