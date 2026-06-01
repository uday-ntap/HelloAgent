---
name: news-report
description: 'Fetch the latest headlines from blocksandfiles.com (or another news site) and generate a nice visual HTML report with an AI summary. Use when the user asks to summarize news headlines, build a news digest, get a storage industry briefing, or create a visual news report from a website.'
argument-hint: '[optional URL — defaults to https://www.blocksandfiles.com/]'
---

# News Headline Report

## When to Use

Trigger this skill when the user asks to:
- Summarize the headlines of a news website
- Build a news digest / briefing / report
- Get a storage industry update from Blocks & Files
- Produce a "nice visual report" of news from a URL

## Defaults

- **Default source URL**: `https://www.blocksandfiles.com/`
- **Default output path**: `news-report.html` in the current workspace root (or `~/news-report.html` if no workspace is open)
- **Default headline count**: top 12–15 articles

## Procedure

Follow these steps in order. Do not skip steps.

### 1. Fetch the page

Use the `fetch_webpage` tool to retrieve the source URL. Query: "latest article headlines and links on the homepage". If `fetch_webpage` is unavailable, fall back to running `curl -sL <url>` in a terminal.

### 2. Extract headlines

From the fetched content, extract the **12–15 most recent article headlines** along with their links. On Blocks & Files (a WordPress site), headlines appear in `<h2 class="entry-title">` or `<h3 class="entry-title">` elements with anchor children. Ignore navigation, ads, sidebar widgets, "popular posts", and footer links — only main feed articles.

For each headline, capture:
- `title` (string, trimmed, single-spaced)
- `url` (absolute URL)

### 3. Summarize

Write a concise summary YOURSELF (you are the LLM — no external API call needed) of 3–5 short paragraphs that:
1. Identifies the main themes and trends across the headlines.
2. Highlights the most newsworthy items.
3. Notes patterns: recurring vendors, technologies, market moves (M&A, funding, product launches).

Keep the summary in plain prose. No markdown headings inside the summary text.

### 4. Compute basic stats

From the extracted headlines, count mentions of known vendors. Use this list as a starting point and add any others you notice:

`Dell, HPE, NetApp, Pure Storage, VAST, IBM, Nutanix, Cohesity, Veeam, Rubrik, Western Digital, Seagate, Micron, Samsung, Kioxia, Hitachi, Huawei, Cisco, AWS, Azure, Google Cloud, Nvidia, DDN, Weka, Hammerspace, Qumulo, MinIO`

Produce a list of the **top 5 vendors** by mention count (omit any with zero mentions).

### 5. Generate the HTML report

Read the template at [report-template.html](./assets/report-template.html). Replace the following placeholders with real content:

| Placeholder | Replace with |
|---|---|
| `{{SOURCE_URL}}` | The URL you fetched |
| `{{SOURCE_HOST}}` | Host portion of the URL (e.g. `blocksandfiles.com`) |
| `{{GENERATED_AT}}` | Current date/time as a human-readable string |
| `{{HEADLINE_COUNT}}` | Number of headlines extracted |
| `{{VENDOR_MENTION_COUNT}}` | Total vendor mentions across all headlines |
| `{{DISTINCT_VENDORS}}` | Number of distinct vendors mentioned |
| `{{SUMMARY_HTML}}` | The summary from step 3, with paragraphs wrapped in `<p>...</p>` and any user-supplied text HTML-escaped |
| `{{TOP_VENDORS_HTML}}` | Series of `<div class="headline-card"><strong>VendorName</strong> — N mentions</div>` items. If empty, replace with `<p class="muted">No tracked vendors mentioned.</p>` |
| `{{HEADLINES_HTML}}` | Series of headline cards in this exact format (one per headline, 1-indexed): `<div class="headline-card"><span class="num">N</span><a href="ESCAPED_URL" target="_blank" rel="noopener">ESCAPED_TITLE</a></div>` |

**HTML-escape** any text you insert from headlines or summary (`&` → `&amp;`, `<` → `&lt;`, `>` → `&gt;`, `"` → `&quot;`). Never inject raw user/site text into HTML.

Write the result to the output path (see Defaults).

### 6. Open the report

Run `open <output-path>` in a terminal (macOS) so it launches in the default browser. On Linux use `xdg-open`, on Windows use `start`.

### 7. Final message

Reply with a one-sentence confirmation including the output path and a link, plus the headline count and top vendor mentioned. Do NOT repeat the full summary in chat — it's in the report.

## Notes

- The summary is produced by you, the agent. No API keys, no external LLM calls, no local Ollama required.
- If the user passes a different URL as an argument, use that instead of the default and adjust the vendor list if it's clearly outside the storage industry domain.
- If `fetch_webpage` returns no recognizable headlines, tell the user the site structure may have changed and stop — do not fabricate headlines.
