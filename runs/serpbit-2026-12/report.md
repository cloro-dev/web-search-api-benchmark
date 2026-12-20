# Serpbit Search API, added on 2026-12-20

Run: 2026-12-20, `benchmark.py --providers serpbit --search-only`, then
`--providers serpbit-reread --support-check`, seed 42, `--workers 2` for the
searches and 4 for the reader. The questions, the reader and grader
(`claude-haiku-5-5` through `claude -p` on a subscription login), the reader
prompt and the `--as-of` dates (FRAMES 2026-11-10, FreshQA 2026-11-05) are the
same as in the [Haiku run](../haiku-2026-11/report.md). SimpleQA Verified was
not run.

- **Request:** one `GET https://api.serpbit.com/v1/search` per question with
  `q` (the question text, unchanged), `gl=us`, `hl=en`, `ai_overview=1` and
  `no_cache=true`. `ai_overview=1` waits, inside the same request, for the AI
  Overview that Google loads after the page. It costs no extra credit. No
  second request.
- **Reader input:** the SerpApi format of this benchmark: the AI Overview
  text, the knowledge graph title and description, and the first 10 organic
  results (title, link, snippet). Since about 10 Dec 2026 Google hides many
  result addresses behind its `www.google.com/goto` redirect for visitors who
  are not signed in. Such a result is shown with its site (`https://` and the
  result's `domain` field) instead of the long redirect link.
- **No results:** on 5 FRAMES questions (all longer than 32 words) Google
  showed a results page with no results, and Serpbit answered
  `422 no_results`, not billed. These count as empty searches, so the reader
  replied NOT FOUND. Google showed the same empty page in a regular browser
  for one of them.

**This run is not interleaved with the other APIs.** It ran 22 to 34 days
after them. FRAMES has fixed answers, so the gap matters little there. On
FreshQA, some answers can change in a month.

## Result

Accuracy with the 95% Wilson interval. The FRAMES score uses the dataset
filter (below).

| Dataset | Questions | Serpbit | 95% interval | Not attempted | Serpbit, no filter |
|---|---|---|---|---|---|
| FreshQA | 358 | 90.2% | 86.7-92.9 | 4 | 90.2% (no dataset pages) |
| FRAMES | 824 | 74.3% | 71.2-77.1 | 129 | 75.0% (71.9-77.8) |

Next to the published Haiku scores: on FreshQA Serpbit is within the margin
of error of cloro (89.7%) and Exa (89.1%). On FRAMES it is second, after cloro
(79.1%), and ahead of Exa (48.9%), Perplexity (43.7%), Parallel (43.6%) and
SerpApi with one request (7.9%).

p50 search latency: 8.40 s on FRAMES (p90 12.12 s) and 5.98 s on FreshQA (p90
9.24 s), with `ai_overview=1`, 2 requests at a time.

## The AI Overview

Google showed an AI Overview in the Serpbit response on 716 of 824 FRAMES
questions (87%) and 349 of 358 FreshQA questions. In the cloro run of
November it was on 813 and 352.

| Questions | FRAMES: Serpbit / cloro correct | FreshQA: Serpbit / cloro correct |
|---|---|---|
| Both responses have an AI Overview | 602 / 586 of 706 | 315 / 311 of 347 |
| Only cloro has one | 6 / 65 of 107 | |

When both have an AI Overview, Serpbit answers as many questions or more.
The FRAMES gap to cloro comes from the questions where the Serpbit response
had none. Serpbit's server metrics for the two hours of the run (every
customer's searches, not only this run) show why: of 1,270 searches, the
separate request for the AI Overview failed on 79, and 74 pages had none.

## Leak check

The patterns of the earlier reports (`frames-benchmark`, `google/frames`,
`huggingface.co/datasets`, `kaggle.com` and the others) in the raw response.

| Dataset | Flagged | Correct on flagged | Correct on the others |
|---|---|---|---|
| FreshQA | 0 of 358 | - | 323/358, 90.2% |
| FRAMES | 29 of 824 | 23/29 | 595/795, 74.8% |

Every flagged page was on huggingface.co: 31 organic results (13 of them
first) and 6 AI Overview sources. Serpbit scored higher on the flagged
questions, so, as for Perplexity and Keenable, the published FRAMES score
leaves the two dataset hosts out.

For a Google API the filter cannot be a request parameter. Adding
`-site:huggingface.co -site:kaggle.com` to the query (`serpbit-nodata`) changes
Google's page: the 29 searches had an AI Overview on 4, against 26 without the
operators, and scored 13.8% (4/29). So the published score reads the saved
responses without the two hosts (`serpbit-nodata-read`): their organic
results are dropped, and so is an AI Overview that cites one of them (6 of
the 29). That gives 17/29 on the flagged questions and 612/824, 74.3%,
overall. The unfiltered score is 75.0% (618/824).

## Correct and supported

| Dataset | Correct | Supported | Rejected, then supported in recheck 1 / 2 / either |
|---|---|---|---|
| FreshQA | 323 | 243 | 19 / 26 / 32 of 80 |
| FRAMES | 612 | 485 | 58 / 63 / 81 of 127 |

The Haiku support check rejected more correct Serpbit answers than it did for
the other APIs in November (3.0% to 9.6% on FRAMES). Two more checks of each
rejected answer, with the same prompt and context, found 58 and 63 of the 127
FRAMES rejections SUPPORTED, and 19 and 26 of the 80 FreshQA ones. So many of
the rejections are noise of the check, as in the recheck of the SimpleQA
rejections
([`simpleqa-support-recheck.jsonl`](../haiku-2026-11/checks/simpleqa-support-recheck.jsonl)).
The verdicts are in [`checks/`](checks). Many rejected answers are stated in
the AI Overview word for word (for example question 201, "The atomic number
in Roman numerals is LXXIX (79)").

## Paired tests

Exact McNemar tests on the same questions, against the published Haiku rows.
"x to y" means Serpbit answered x questions correctly that the other API did
not, and the other API answered y that Serpbit did not. FRAMES with the
filter.

| Serpbit against | FreshQA (358) | FRAMES (824) |
|---|---|---|
| cloro | 13 to 11 (p = 0.84) | 54 to 94 (p = 0.0013) |
| Exa | 16 to 12 (p = 0.57) | 257 to 48 (p < 0.0001) |
| Brave | 21 to 10 (p = 0.071) | 424 to 29 (p < 0.0001) |
| Perplexity\* | 22 to 9 (p = 0.029) | 304 to 52 (p < 0.0001) |
| You.com | 24 to 10 (p = 0.024) | 443 to 21 (p < 0.0001) |
| Keenable\* | 30 to 9 (p = 0.0011) | 375 to 44 (p < 0.0001) |
| Parallel | 28 to 6 (p = 0.0002) | 307 to 54 (p < 0.0001) |
| Tavily | 43 to 11 (p < 0.0001) | 484 to 21 (p < 0.0001) |
| Firecrawl | 42 to 7 (p < 0.0001) | 494 to 15 (p < 0.0001) |
| SerpApi, one request | 85 to 9 (p < 0.0001) | 556 to 9 (p < 0.0001) |

\* The runs with huggingface.co and kaggle.com excluded.

## Cost

1,211 searches (1,182 and the 29 `serpbit-nodata` ones). 1,206 were billed,
1 credit each with the AI Overview included: $0.90 at the Developer plan ($75
for 100,000 searches a month, $0.75 per 1,000). The 5 empty searches and their
retries were not billed. The reader, grader and support checks ran on
a Claude subscription.

## Files

- `frames/serpbit-reread.jsonl`, `freshqa/serpbit-reread.jsonl`: every
  question, unfiltered.
- `frames/serpbit-nodata-read.jsonl`: the 29 flagged FRAMES questions read
  without the dataset hosts (the published score). `frames/serpbit-nodata-reread.jsonl`:
  the same 29 with `-site:` in the query.
- `checks/frames-dataset-pages.txt`: the 29 flagged question ids.
- `checks/*-support-recheck.jsonl`: the two extra support verdicts of each
  rejected answer.

The raw responses are not committed, as for the other APIs.

Serpbit ran this benchmark on its own API.
