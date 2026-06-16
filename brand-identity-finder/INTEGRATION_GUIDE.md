# Brand Identity Finder — Integration Guide

Complete setup guide for the **Brand Identity Finder** n8n workflow.  
The workflow takes a brand brief, discovers available domain names and social handles, scores them with an LLM, and delivers a report via Google Sheets and email.

---

## Architecture at a Glance

```
Form Input
  └─► LLM Keyword Extraction (OpenRouter)
        └─► 3 Keyword Sets [Loop]
              ├─► DomScan Suggest API   ─┐
              └─► WhoisFreaks Suggest   ─┴─► Merge → Store
                                                          │
                                               Collect All Domains
                                                          │
                                        For each domain [Loop]
                                          ├─► Check Instagram (HTTP 404 probe)
                                          ├─► Check Twitter / X
                                          ├─► Check TikTok
                                          ├─► Check YouTube
                                          ├─► Check LinkedIn
                                          └─► Check Reddit
                                                          │
                                             LLM Scoring (OpenRouter)
                                                          │
                                        Filter ≥ threshold → Sort → Limit N
                                                          │
                                          ┌───────────────┴──────────────┐
                                      Google Sheets                  Gmail Report
```

---

## Prerequisites

| Requirement | Notes |
|---|---|
| n8n v1.0+ (self-hosted or cloud) | [Install docs](https://docs.n8n.io/hosting/) |
| OpenRouter account | [openrouter.ai](https://openrouter.ai) |
| DomScan API key | [domscan.io](https://domscan.io) — 10,000 free credits/month |
| WhoisFreaks API key | [whoisfreaks.com](https://whoisfreaks.com) — 500 free credits |
| Google account (Sheets + Gmail) | For OAuth2 credentials |

---

## Step 1 — Import the Workflow

1. Open n8n → **Workflows** → **Import from file**
2. Select `brand-identity-finder.json`
3. The workflow opens with 38 nodes — you'll see yellow warning icons on nodes that need credentials; that's expected.

---

## Step 2 — Set Workflow Variables

Go to **Settings → Variables** (top-right gear icon inside the workflow) and add:

| Variable Name | Value | Required |
|---|---|---|
| `OPENROUTER_API_KEY` | `sk-or-v1-xxxxxxx` | Yes |
| `DOMSCAN_API_KEY` | Your DomScan API key | Yes |
| `WHOISFREAKS_API_KEY` | Your WhoisFreaks API key | Yes |
| `GOOGLE_SHEETS_ID` | The spreadsheet ID from the Sheets URL | Yes |
| `REPORT_EMAIL` | Email address to receive the HTML report | Yes |

**How to find your Google Sheets ID:**  
Open the sheet → copy the long string between `/d/` and `/edit` in the URL.  
Example: `https://docs.google.com/spreadsheets/d/`**`1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms`**`/edit`

---

## Step 3 — Configure Google Sheets Credential

1. Click the **Google Sheets Export** node
2. Click the **Credential** dropdown → **Create new credential**
3. Choose **Google Sheets OAuth2 API**
4. Follow the OAuth2 flow (sign in with your Google account)
5. Click **Save**

**Prepare the spreadsheet:**  
Create a new Google Sheet named anything you like, then add a sheet tab named exactly **`Brand Discovery Results`** with these headers in Row 1:

```
Timestamp | Domain | TLD | Username | Score | Instagram | Twitter / X | TikTok | YouTube | LinkedIn | Reddit | Available Social Count | Reasoning | Source API
```

Or simply run the workflow once — the "autoMapInputData" mode will create columns automatically if the headers match.

---

## Step 4 — Configure Gmail Credential

1. Click the **Send Email Report** node
2. Click the **Credential** dropdown → **Create new credential**
3. Choose **Gmail OAuth2**
4. Sign in with your Gmail account and grant send permission
5. Click **Save**

---

## Step 5 — Configure OpenRouter Model (Optional)

The workflow uses `openai/gpt-4o-mini` by default (cost-effective and fast).  
To change the model, open **Build Keywords Request** and **Build Scoring Request** code nodes and change the `model` field:

```js
model: 'anthropic/claude-3-haiku',  // cheaper
model: 'openai/gpt-4o',             // more creative keywords
model: 'google/gemini-flash-1.5',   // very fast
```

Browse all available models at [openrouter.ai/models](https://openrouter.ai/models).

---

## Step 6 — Tune the Scoring Threshold

Inside the **Set Config** node, the default threshold is `60` (out of 100).

| `scoreThreshold` | Effect |
|---|---|
| `70–80` | Only high-quality, well-branded names pass |
| `60` | Balanced (recommended default) |
| `40–50` | More permissive, useful for niche industries |

Candidates that score below the threshold are silently dropped before the report.

---

## Step 7 — Activate and Test

1. Click **Activate** (top-right toggle) — required for the form to be publicly accessible
2. Click **Test workflow** → **Execute workflow** to open the form
3. Fill in a sample brand brief and submit
4. Watch the execution log — the workflow takes **2–10 minutes** depending on how many domains are discovered (each domain requires 5× 1-second waits for social checks)

---

## How Each Part Works

### Keyword Extraction (LLM)
The LLM receives the brand brief and returns **3 keyword sets** with different creative angles (literal, abstract, compound). These are raw ingredients — not finished brand names. Each set feeds the domain APIs independently, maximising domain variety.

### Domain Discovery (DomScan + WhoisFreaks)
Both APIs run **in parallel** for each keyword set. They return domains that are **already confirmed available** — no separate availability check needed. DomScan returns up to 30 suggestions; WhoisFreaks returns up to 10. Results are merged, deduplicated, and stored in-memory.

### Social Handle Checking (HTTP Probe)
For each discovered domain, the workflow probes 6 social platforms using the domain's root word as the username:

| Platform | URL probed | Available if |
|---|---|---|
| Instagram | `instagram.com/{username}/` | HTTP 404 |
| Twitter / X | `x.com/{username}` | HTTP 404 |
| TikTok | `tiktok.com/@{username}` | HTTP 404 |
| YouTube | `youtube.com/@{username}` | HTTP 404 |
| LinkedIn | `linkedin.com/in/{username}/` | HTTP 404* |
| Reddit | `reddit.com/user/{username}/about.json` | HTTP 404 |

A **1-second delay** is inserted between each platform check to reduce the risk of rate-limiting. Total time per domain: ~6 seconds.

> **LinkedIn note:** LinkedIn aggressively redirects unauthenticated requests to the login page (HTTP 302/200), so LinkedIn availability results may show `unknown` more often than other platforms. This is a platform limitation, not a bug.

> **Twitter/X note:** X sometimes blocks bot-like requests. If you see many `unknown` results for Twitter, this is normal — treat them as "needs manual verification."

### LLM Scoring
All surviving candidates are sent to the LLM **in a single batch** (cost-efficient). The scoring prompt includes the original brand brief and evaluates:

- Domain quality (.com = +25 pts, .io/.co/.app = +15 pts)
- Brand-industry fit (0–30 pts)
- Memorability (0–25 pts)  
- Social platform consistency (5 pts per available platform, max 20 pts)

### Iterative Loop Logic
n8n's **SplitInBatches** node drives two loops:
1. **Outer loop** — one iteration per keyword set (3 sets by default)
2. **Inner loop** — one iteration per domain (all discovered domains)

State is accumulated using n8n's `$getWorkflowStaticData('global')`. If you need more domain variety, change the LLM prompt in **Build Keywords Request** to request `5` keyword sets instead of `3`.

---

## Adjusting Target Count

The form includes a **Target Results Count** field (default: 20). This controls how many top-scoring candidates appear in the final report. The workflow scores ALL candidates and then takes the top N by score.

If you consistently get fewer results than expected:
- Lower `scoreThreshold` to 50
- Request more keyword sets in the LLM prompt (change `3` to `5`)
- Add broader seed keywords in the form

---

## Cost Estimate

| Component | Approximate Cost |
|---|---|
| OpenRouter (gpt-4o-mini, 2 calls) | ~$0.002–$0.01 per run |
| DomScan API | Free (10,000/month) |
| WhoisFreaks API | Free (500/month) |
| Social checks | Free (no API keys) |
| Google Sheets API | Free |
| Gmail API | Free |
| **Total per run** | **< $0.02** |

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `No available domains found` error | API key wrong or credits exhausted | Check DomScan + WhoisFreaks keys in workflow variables |
| LLM returns invalid JSON | Model context overloaded | Switch to a more capable model like `gpt-4o` |
| All social checks show `unknown` | Platform blocking requests | Normal for some platforms; reduce frequency or add delays |
| Google Sheets export fails | Credential not configured | Re-authenticate in Google Sheets Export node |
| Workflow times out | Too many domains × 6 platforms × 1s delays | Reduce delay to 0.5s in all Wait nodes, or reduce domain limit in DomScan (`limit=15`) |
| Email not received | Gmail credential or wrong email | Check `REPORT_EMAIL` variable and Gmail node credential |

---

## Customisation Options

### Change scoring model to Claude
In **Build Keywords Request** and **Build Scoring Request** code nodes:
```js
model: 'anthropic/claude-3.5-haiku',
```

### Add more social platforms
1. Duplicate any social Check node (e.g., "Check Reddit")
2. Change the URL pattern to the new platform
3. Add another Wait node after it
4. Connect it before **Aggregate Social Results**
5. In **Aggregate Social Results** code node, add the new platform:
```js
threads: classify('Check Threads'),
```
6. Update **Prepare Sheets Rows** and **Build Email HTML** to include the new column/badge

### Increase keyword iteration depth
In **Build Keywords Request** code node, change the LLM prompt from `3` to `5` keyword sets:
```js
Generate exactly 5 keyword sets...
```
This adds 2 more DomScan + WhoisFreaks API calls but yields significantly more domain candidates.

### Use a webhook trigger instead of a form
1. Replace **Brand Brief Form** node with a **Webhook** node
2. POST to the webhook URL with JSON body:
```json
{
  "Industry / Niche": "SaaS",
  "Brand Description": "AI-powered project management tool",
  "Brand Tone": "Professional",
  "Target Audience": "B2B tech teams",
  "Target Results Count": 25
}
```

---

## File Reference

```
n8n-workflows/
├── brand-identity-finder.json   ← Import this into n8n
└── INTEGRATION_GUIDE.md         ← This file
```

---

## Node Map (38 nodes)

| # | Node | Type | Purpose |
|---|---|---|---|
| 1 | Brand Brief Form | Form Trigger | User input |
| 2 | Set Config | Set | Load API keys + config from variables |
| 3 | Clear Run State | Code | Reset static data between runs |
| 4 | Build Keywords Request | Code | Assemble OpenRouter prompt |
| 5 | LLM – Extract Keywords | HTTP Request | Call OpenRouter |
| 6 | Parse Keywords Response | Code | Extract keyword sets from LLM JSON |
| 7 | Split Keyword Sets | SplitInBatches | Loop over 3 keyword sets |
| 8 | Build API Query | Code | Format keywords for API query strings |
| 9 | DomScan Suggest | HTTP Request | Domain suggestions + availability |
| 10 | WhoisFreaks Suggest | HTTP Request | Domain suggestions + availability |
| 11 | Merge Domain APIs | Merge | Combine both API responses |
| 12 | Store Domains from Batch | Code | Accumulate domains in static data |
| 13 | Collect All Domains | Code | Read all domains after keyword loop ends |
| 14 | Deduplicate Domains | Code | Remove duplicates |
| 15 | Split Domain Items | SplitInBatches | Loop over each domain |
| 16 | Extract Social Username | Code | Strip TLD, sanitise to alphanumeric |
| 17 | Check Instagram | HTTP Request | Probe instagram.com/{username} |
| 18 | Wait After Instagram | Wait | 1-second delay |
| 19 | Check Twitter X | HTTP Request | Probe x.com/{username} |
| 20 | Wait After Twitter | Wait | 1-second delay |
| 21 | Check TikTok | HTTP Request | Probe tiktok.com/@{username} |
| 22 | Wait After TikTok | Wait | 1-second delay |
| 23 | Check YouTube | HTTP Request | Probe youtube.com/@{username} |
| 24 | Wait After YouTube | Wait | 1-second delay |
| 25 | Check LinkedIn | HTTP Request | Probe linkedin.com/in/{username} |
| 26 | Wait After LinkedIn | Wait | 1-second delay |
| 27 | Check Reddit | HTTP Request | Probe reddit.com/user/{username}/about.json |
| 28 | Aggregate Social Results | Code | Classify all 6 platform statuses |
| 29 | Store Domain Result | Code | Save complete domain record to static data |
| 30 | Collect All Results | Code | Read all records after domain loop ends |
| 31 | Build Scoring Request | Code | Assemble scoring prompt for OpenRouter |
| 32 | LLM Score Candidates | HTTP Request | Batch-score all candidates |
| 33 | Parse and Filter Scores | Code | Filter out sub-threshold candidates |
| 34 | Sort and Limit Results | Code | Sort by score, take top N |
| 35 | Prepare Sheets Rows | Code | Shape data for Google Sheets columns |
| 36 | Google Sheets Export | Google Sheets | Append rows to spreadsheet |
| 37 | Build Email HTML | Code | Render branded HTML report |
| 38 | Send Email Report | Gmail | Send email with HTML body |
