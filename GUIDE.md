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
| `airisk` | AI-Related Emerging Risks | AI misuse, agent incidents, deepfakes, model failures, AI regulation and litigation |
| `fraud` | Frauds & Financial Crime | scams, fraud rings, mule networks, AML enforcement; India coverage welcome |
| `aiupdates` | Latest in AI | models, products, research, funding, policy; be thorough, aim for 10–15 briefs |

### India and Globe (Operational Risk, from 22 Dec 2026)

- **India**: incidents in India, or at an Indian institution's overseas unit. **Globe**: everywhere else. Globe never contains India stories, and no story appears in both.
- Research India separately every day: banks, NBFCs, insurers, RBI/SEBI/IRDAI/NPCI action, CERT-In, exchange filings (Regulation 30), and other sectors such as transport, factories, telecom, healthcare and government systems.
- Include at least one India bullet in `at_a_glance` when there is India news. If India has nothing fresh, keep its two subsections with empty `deep` and `briefs` lists; the page then says so.
- Editions before 22 Dec 2026 use plain `bfsi` and `other` with no `group`. Leave them as they are.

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

BRIEF:
```json
{"title":"","date":"","region":"","summary":"1–2 sentences","so_what":"why it matters to a risk professional",
 "sources":[{"name":"","url":""}]}
```

The reader is a Senior Manager in Operational Risk Management at an Indian bank who works on AI transformation. Keep the analysis practical: name the Basel event type, the failed control, and concrete controls (RCSA, KRIs, change management, third-party risk, BCP, fraud monitoring). Mention Indian regulatory angles (RBI, CERT-In, SEBI) where relevant.
