# Large-Scale-Twitter-Sentiment-and-Temporal-Analysis
End-to-end data exploration, sentiment analysis, and temporal visualization of 1.5M+ compressed tweets using streaming Unix Shell pipelines (awk, grep, sed/tr) and R.

## Overview
This project explores and analyzes a compressed subset of the **Sentiment140 Twitter dataset** (~77.55 MB `.gz`, **1,505,735 tweets** from **635,394 unique users**). All data extraction, cleaning, and aggregation are performed on-the-fly via **Unix Shell pipelines** without permanently decompressing the raw file, followed by statistical analysis and visualization in **R**.

## Key Tasks & Findings
- **Streaming Data Inspection:** Verified file size, comma-delimited structure, and total record count directly from `.gz` archives using `gunzip` pipes. Discovered that the dataset is not strictly ordered chronologically (actual range: `Apr 6, 2009` – `Jun 25, 2009 PDT`).
- **Regex & Substring Precision:** Demonstrated the pitfalls of naive substring matching (e.g., matching `"Spain"` falsely captured usernames/words like `MSPaint` and `@PoetsPain`), and implemented boundary-aware regular expressions (`grep -aiE`) to isolate standalone country mentions.
- **Sentiment & Keyword Analysis:**
  - Compared polarity distributions for whole-word keywords: `"music"` skews positive (**5,370 positive** vs. **2,727 negative**), while `"sick"` skews heavily negative (**13,187 negative** vs. **1,293 positive**).
  - Extracted the top 10 most frequent words per sentiment class using `tr`, `awk`, `sort`, and `uniq -c`, applying custom stopword filtering to remove URL/HTML noise (`http`, `quot`, `amp`, etc.).
- **Temporal Visualization (R):** Extracted **613** timestamps for standalone `"Spain"` mentions, parsed PDT date-time strings via `strptime()`, and plotted daily tweet frequencies. The distribution is right-skewed (mean: **16.13**, median: **11.50**, max: **56** tweets/day).

## Tech Stack
- **Unix Shell:** `gunzip`, `awk`, `cut`, `grep` (ERE), `tr`, `sort`, `uniq`, `wc`
- **R:** Base R (`read.table`, `readLines`, `strptime`, `barplot`, `hist`)
```[cite: 6, 7, 8, 9, 10, 12, 13]

建议在 GitHub 的 **Topics（标签）** 里顺手加上：`data-science`、`unix-shell`、`bash`、`r`、`sentiment-analysis`、`data-visualization`，方便别人检索到你的仓库。
