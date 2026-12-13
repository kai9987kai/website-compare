# SiteCompare

Compare two versions of a web page side by side. SiteCompare shows which words changed, how often key terms appear and what changed in the HTML, including page titles, canonical links and missing image alt attributes.

**Version 3.0** · Single HTML file · Offline text and HTML comparison · [MIT licence](./LICENSE)

## Try it in a minute

1. Open [index.html](./index.html) on GitHub, select **Download raw file**, then open the downloaded file in a modern browser. No installation or build step is required.
2. Select **Try a sample** to compare two versions of a ceramics workshop page.
3. In **Changes**, tick **Changes only**. The workshop moves from Saturday to Sunday, and a £12 materials charge becomes “All materials are included.”
4. Check **HTML structure**. The revised page adds a title suffix and supplies alternative text for the mug image.

The sample runs offline. To compare your own revisions, put the original in **Site 1** and the revision in **Site 2**. Additions and removals follow that direction.

## Choose your inputs

| Mode | Best for | How it works |
| --- | --- | --- |
| **Text & files** | Drafts, saved pages and private copy | Paste content or open `.txt`, `.md`, `.html` or `.htm` files. Select **Text** or **HTML** for each side, then **Compare content**. Processing stays in the browser. |
| **Live URLs** | Two different public pages | Enter the URLs and select **Compare**. The app sends both addresses to `autobackend.dev` and analyses the response. |
| **Try a sample** | Exploring the interface | Loads two built-in HTML examples without contacting the API. |

Local inputs are limited to **250,000 characters per side**. Markdown is treated as plain text. HTML mode reads static source and ignores scripts and styles. It cannot determine CSS visibility or capture content added by JavaScript. For a dynamically rendered page, paste the visible text into **Text** mode.

> [!IMPORTANT]
> Check the source label before using a score. If a live request fails, **Fallback** generates fictional content by default. A **Synthetic demo** score tells you nothing about the requested pages. Turn fallback off to get an error with no score, or compare saved copies offline.

## Read a comparison

| View | What to look for |
| --- | --- |
| **Breakdown** and **Visuals** | Character, word and sentence counts, estimated reading time and an English readability estimate. |
| **Changes** | Ordered additions and removals, searchable keyword frequency changes and HTML checks for imported markup. |
| **Keywords** and **Diff** | Top terms, shared vocabulary, text previews and a compact comparison of the first 260 tokens per side. |
| **Audit** | Heuristic checks for content depth, sentence length and other signals. A manual accessibility review is still needed. |
| **Diagnostics** | Data source, last request error, retry and fallback settings, and browser capabilities. |

### How similarity works

Identical non-empty text scores **100%**. Otherwise, when both sides contain text, the score combines three signals.

| Signal | Weight | Calculation |
| --- | ---: | --- |
| Length similarity | 22% | One minus the absolute character-count difference divided by the larger count. |
| Keyword overlap | 42% | Shared unique terms divided by all distinct terms across both pages, after filtering common words and single-character terms. |
| Fingerprint match | 36% | Shared distinct four-word sequences divided by all distinct four-word sequences across both pages. |

The score measures wording and length. A single change to a date, price or condition can matter even when the score is high. Check **Changes** for the actual edits. Very short passages have fewer four-word sequences, so their scores can vary sharply.

If the API returns only lengths, **Size match** measures length similarity alone. **Confidence** is a text-coverage heuristic, not a statistical probability.

### How the ordered diff works

The comparison preserves case and punctuation and normalises spacing. It skips matching prefixes and suffixes, then uses a longest common subsequence to align the remaining tokens. When the product of the two remaining token counts exceeds 3,000,000, the app marks the middle block as replaced and labels the result approximate. The preview displays up to 4,000 tokens.

## Save and share

- **Export JSON** and **Copy report** include extracted text. Review the contents before sharing.
- **Export CSV** saves metrics, token counts and changed-term frequencies for spreadsheet analysis.
- **Copy share link** puts the two URLs in the query string. The recipient needs access to the same hosted app. Opening the link fills the form without saving a snapshot of the results.
- **History** stores up to ten recent URL pairs and summary metrics in browser storage. **Clear history** removes those entries. Local text and file comparisons stay out of this list.

Use public URLs only in live mode. Avoid addresses containing access tokens, private query parameters or signed download links.

## Run locally and verify

Open `index.html` directly, or serve the repository with Python 3. A local server is useful for testing share links.

```sh
git clone https://github.com/kai9987kai/website-compare.git
cd website-compare
python -m http.server 8000 --bind 127.0.0.1
```

Open [http://127.0.0.1:8000](http://127.0.0.1:8000) and select **Run tests**. Version 3.0 includes 22 browser checks covering URL handling, scoring, repeated tokens, Unicode, HTML extraction, escaping and failure handling. The tests run locally and do not verify the external API.

For a quick manual check, open **Try a sample**. The ordered diff should report **25 unchanged, 9 added and 5 removed**. Select **Swap**, then **Compare content**. The added and removed counts should reverse.

| Shortcut | Action |
| --- | --- |
| Ctrl / Cmd + K | Focus the first input in the current mode |
| Ctrl / Cmd + S | Export the latest report as JSON |

## Licence

[MIT](./LICENSE) © 2026 Kai Piper
