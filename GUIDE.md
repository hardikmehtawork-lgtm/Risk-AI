# Risk & AI Daily — edition guide

This repo is a static site (GitHub Pages). `index.html` reads `editions/index.json` (the list of dates) and renders `editions/YYYY-MM-DD.json`. A new edition is just a new JSON file plus its date added to the index. Never edit or delete past editions; they make up the archive the calendar shows.

## Daily run (target: live by 06:00 IST)

1. Use today's IST date: `TZ=Asia/Kolkata date +%F`.
2. Research the **last 24–48 hours** of news. Anything older than 7 days is out, unless it's a developing story with new facts in the last 48 hours (then say so in the date field). Never use stories that are months old.
3. Use reputable sources only: regulators (RBI, SEBI, Fed, FCA, PRA, SEC filings), Reuters, Bloomberg, FT, WSJ, Economic Times, Business Standard, Mint, Moneycontrol, PTI/IANS, TechCrunch, BleepingComputer, SecurityWeek, The Record, Help Net Security, Insurance Journal, company press releases and official blogs. Avoid content farms, anonymous blogs and forums. Every item needs at least one working source link.
4. Don't repeat a story that appeared in the last 3 editions unless there are significant new facts.
5. Write everything in your own words. No copying sentences, and quotes must be under 15 words.
6. Write `editions/<date>.json` following the schema below. Prepend the date to `editions/index.json`.
7. Validate: `python3 -c "import json;json.load(open('editions/<date>.json'));json.load(open('editions/index.json'))"`.
8. Commit `Edition <date>` and push to `main`.

## Sections (fixed order and ids)

| id | title | content |
|---|---|---|
| `oprisk` | Operational Risk Incidents | four `subsections`, in this order: `india-bfsi`, `india-other` (both `group: "india"`), `globe-bfsi`, `globe-other` (both `group: "globe"`). BFSI = banks, NBFCs, insurers, payments, fintech, markets; other = all other sectors |
| `regulatory` | Regulatory Changes for Banks | four `subsections`, in this order: `in-oprisk`, `in-credit` (both `group: "india-reg"`), `uae-oprisk`, `uae-credit` (both `group: "cbuae"`). Major rule changes for banks, focused on operational and credit risk |
| `airisk` | AI-Related Emerging Risks | AI misuse, agent incidents, deepfakes, model failures, AI regulation and litigation |
| `fraud` | Frauds & Financial Crime | scams, fraud rings, mule networks, AML enforcement; India coverage welcome |
| `aiupdates` | Latest in AI | models, products, research, funding, policy; be thorough, aim for 10–15 briefs |

### India and Globe (Operational Risk, from 22 Dec 2026)

- **India**: incidents in India, or at an Indian institution's overseas unit. **Globe**: everywhere else. Globe never contains India stories, and no story appears in both.
- Research India separately every day: banks, NBFCs, insurers, RBI/SEBI/IRDAI/NPCI action, CERT-In, exchange filings (Regulation 30), and other sectors such as transport, factories, telecom, healthcare and government systems.
- Include at least one India bullet in `at_a_glance` when there is India news. If India has nothing fresh, keep its two subsections with empty `deep` and `briefs` lists; the page then says so.
- Editions before 22 Dec 2026 use plain `bfsi` and `other` with no `group`. Leave them as they are.

### Regulatory (from 28 Dec 2026)

- **Indian regulators**: RBI first, then SEBI, CERT-In, NPCI, IRDAI, FIU-IND, MCA/IBBI and Finance Ministry rules where they bind banks. **CBUAE**: Central Bank of the UAE rules, notices, standards and sanctions policy for banks. Where group-level rules matter, write "Indian banks with a UAE parent" in general terms.
- Focus on **operational risk** (governance, resilience, outsourcing, cyber, fraud, payments, model/AI risk, incident reporting) and **credit risk** (provisioning, classification, exposure limits, underwriting, capital, defaulters). Skip monetary policy, tax and routine notices.
- Put each item in one subsection only; use `oprisk_impact` and `credit_impact` to cover the other angle.
- Freshness: new rules, drafts and final directions from the last 7 days. Also allowed: a deadline or effective date falling within the next 30 days, or a major rule from the last 30 days the section has not covered yet. State the real date and status. Never pass off an old rule as new, and don't repeat an item unless something changed or its deadline is within 7 days.
- CBUAE often has nothing new. Then leave its lists empty; the page says so. Never pad.
- Check primary text where possible (rbi.org.in, rulebook.centralbank.ae, centralbank.ae). Say so when a detail is only from press coverage or sources disagree. Mark drafts as drafts.
- Up to 3 `deep` and about 4 `briefs` per subsection. Regulatory `deep` items use the REG schema below, not DEEP. Regulator fines on a bank stay in `oprisk` or `fraud`.
- Add one India and one UAE bullet to `at_a_glance` when there is news. Editions before 28 Dec 2026 have no such section.

Each block (each subsection for `oprisk`): **3 `deep`** items (the biggest stories) and **about 7 `briefs`**. If there aren't enough fresh, well-sourced items, include fewer rather than padding with old news.

## Schema

```json
{
  "date": "YYYY-MM-DD",
  "title": "One-line headline for the day",
  "coverage": "news from D Mon–D Mon YYYY",
  "at_a_glance": ["5–8 one-sentence bullets across all sections"],
  "sections": [
    {"id":"oprisk","title":"Operational Risk Incidents","short":"Op Risk","intro":"...",
     "subsections":[{"id":"india-bfsi","group":"india","title":"BFSI","deep":[DEEP],"briefs":[BRIEF]},
                    {"id":"india-other","group":"india","title":"Other sectors","deep":[DEEP],"briefs":[BRIEF]},
                    {"id":"globe-bfsi","group":"globe","title":"BFSI","deep":[DEEP],"briefs":[BRIEF]},
                    {"id":"globe-other","group":"globe","title":"Other sectors","deep":[DEEP],"briefs":[BRIEF]}]},
    {"id":"regulatory","title":"Regulatory Changes for Banks","short":"Regulatory","intro":"...",
     "subsections":[{"id":"in-oprisk","group":"india-reg","title":"Operational risk","deep":[REG],"briefs":[BRIEF]},
                    {"id":"in-credit","group":"india-reg","title":"Credit risk","deep":[REG],"briefs":[BRIEF]},
                    {"id":"uae-oprisk","group":"cbuae","title":"Operational risk","deep":[REG],"briefs":[BRIEF]},
                    {"id":"uae-credit","group":"cbuae","title":"Credit risk","deep":[REG],"briefs":[BRIEF]}]},
    {"id":"airisk","title":"AI-Related Emerging Risks","short":"AI Risks","intro":"...","deep":[DEEP],"briefs":[BRIEF]},
    {"id":"fraud","title":"Frauds & Financial Crime","short":"Frauds","intro":"...","deep":[DEEP],"briefs":[BRIEF]},
    {"id":"aiupdates","title":"Latest in AI","short":"AI Updates","intro":"...","deep":[DEEP],"briefs":[BRIEF]}
  ],
  "note": "Short disclaimer"
}
```

DEEP:
```json
{"title":"","date":"17 Dec 2026","region":"India","summary":"2–3 sentences",
 "what_happened":"","why":"root cause (say if not confirmed)","how":"mechanism / attack path / failure chain",
 "risk":{"category":"Basel event type + risk taxonomy","severity":"High|Medium|Low","impact":""},
 "controls":["4–6 specific preventive/detective controls"],
 "ai_prevention":["2–4 ways AI could prevent or detect it"],
 "takeaway":"one line for a bank ORM / AI transformation professional",
 "sources":[{"name":"Outlet","url":"https://..."}]}
```

REG (regulatory deep items; `what_changed` is required, it switches the page to the regulatory layout):
```json
{"title":"","date":"22 Dec 2026","region":"RBI|SEBI|CERT-In|CBUAE|...","status":"Final|Draft|In force|Deadline","effective":"1 April 2027",
 "summary":"2 sentences","what_changed":"","who":"who it applies to","oprisk_impact":"","credit_impact":"",
 "actions":["4-5 things a bank should do"],"ai_help":["2 ways AI can help comply"],
 "takeaway":"one line","sources":[{"name":"","url":""}]}
```

BRIEF:
```json
{"title":"","date":"","region":"","summary":"1–2 sentences","so_what":"why it matters to a risk professional",
 "sources":[{"name":"","url":""}]}
```

The reader is a Senior Manager in Operational Risk Management at an Indian bank who works on AI transformation. Keep the analysis practical: name the Basel event type, the failed control, and concrete controls (RCSA, KRIs, change management, third-party risk, BCP, fraud monitoring). Mention Indian regulatory angles (RBI, CERT-In, SEBI) where relevant.
