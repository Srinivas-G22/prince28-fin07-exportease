# Engineering notes: ExportEase

## D03 · PostgreSQL

### Migrations (upgrade, downgrade, upgrade)

```text
paste the output of:
uv run alembic downgrade -1
uv run alembic current
uv run alembic upgrade head
uv run alembic history
```
Output:
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
INFO  [alembic.runtime.migration] Running downgrade 912568e7f9e7 -> 9adc21106c1c, add gin index on metadata
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
9adc21106c1c
INFO  [alembic.runtime.migration] Context impl PostgresqlImpl.
INFO  [alembic.runtime.migration] Will assume transactional DDL.
INFO  [alembic.runtime.migration] Running upgrade 9adc21106c1c -> 912568e7f9e7, add gin index on metadata
9adc21106c1c -> 912568e7f9e7 (head), add gin index on metadata
<base> -> 9adc21106c1c, create documents and pages


### The loader is idempotent

```text
run 1: records=20 inserted=15 updated=0 unchanged=5
run 2: records=20 inserted=0 updated=0 unchanged=20
run 3 (after editing one record): records=20 inserted=0 updated=1 unchanged=19
```

### EXPLAIN for ?doc_type=VALUE

```text
paste the output of: uv run python scripts/explain.py doc_type VALUE (number "Notification No. 32/2024-25")
```
-- 1) What the planner chooses on its own:
Seq Scan on documents  (cost=0.00..11.00 rows=1 width=36) (actual time=1.126..1.614 rows=1.00 loops=1)
  Filter: (metadata @> '{"number": "Notification No.32/2024-25"}'::jsonb)
  Rows Removed by Filter: 19
  Buffers: shared read=2 dirtied=2
Planning:
  Buffers: shared hit=143 read=8 dirtied=1
Planning Time: 69.259 ms
Execution Time: 1.708 ms

-- 2) Seq scan switched off, to prove the index can be used:
Bitmap Heap Scan on documents  (cost=12.81..16.82 rows=1 width=36) (actual time=1.787..1.788 rows=1.00 loops=1)
  Recheck Cond: (metadata @> '{"number": "Notification No. 32/2024-25"}'::jsonb)
  Heap Blocks: exact=1
  Buffers: shared hit=2 read=2
  ->  Bitmap Index Scan on ix_documents_metadata_gin (cost=0.00..12.81 rows=1 width=0) (actual time=1.743..1.744 rows=1.00 loops=1)
        Index Cond: (metadata @> '{"number": "Notification No. 32/2024-25"}'::jsonb)
        Index Searches: 1
        Buffers: shared hit=1 read=2
Planning:
  Buffers: shared hit=1
Planning Time: 0.083 ms
Execution Time: 1.835 ms


Why did the planner choose a Seq Scan on my table? (2 lines, your own words)

With only 20 rows, PostgreSQL estimates it's cheaper to check the table directly than to pay for an index lookup.

When would it switch to the GIN index? (1 line)
When the table is larger or the filter selective enough that using the index costs less than checking every row.

## D04 · Docker, Compose and tests

### The image

```text
docker images genericfinder:dev
IMAGE               ID             DISK USAGE   CONTENT SIZE   EXTRA
genericfinder:dev   146caec10c1d        300MB           70MB

docker run --rm genericfinder:dev id
uid=999(app) gid=999(app) groups=999(app)
```

- Size: 300 MB (target: under 400 MB)
- First build: not timed. After changing the Dockerfile entry point: not timed.
- The dependency install step was CACHED because `pyproject.toml` and `uv.lock` had not changed.
- The largest layer was `COPY --from=builder /app/.venv /app/.venv` at 96.2 MB; it contains the installed runtime dependencies.
- Production run with `APP_ENV=production`: `/ready` returned HTTP 200 with `database: true`.

### The stack

```text
docker compose ps -a
NAME                      IMAGE                    COMMAND                  SERVICE   CREATED         STATUS                     PORTS
genericfinder-api-1       genericfinder-api        "sh -c 'exec uvicorn…"   api       3 minutes ago   Up 2 minutes (healthy)     0.0.0.0:8000->8000/tcp, [::]:8000->8000/tcp
genericfinder-db-1        pgvector/pgvector:pg17   "docker-entrypoint.s…"   db        3 minutes ago   Up 2 minutes (healthy)     0.0.0.0:5433->5432/tcp, [::]:5433->5432/tcp
genericfinder-migrate-1   genericfinder-migrate    "sh -c 'alembic upgr…"   migrate   3 minutes ago   Exited (0) 2 minutes ago
genericfinder-redis-1     redis:7-alpine           "docker-entrypoint.s…"   redis     3 minutes ago   Up 3 minutes (healthy)     0.0.0.0:6379->6379/tcp, [::]:6379->6379/tcp

docker compose logs migrate (first up)
migrate-1  | records=20 inserted=20 updated=0 unchanged=0

docker compose logs migrate (after down + up)
migrate-1  | records=20 inserted=0 updated=0 unchanged=20
```

With `restart: true` under `api.depends_on.db`, `docker compose restart db` restarted the API too; `/ready` returned HTTP 200 with `database: true`.

### Breaking the database on purpose

```text
db stopped:  /health → HTTP 200 {"status":"ok","app":"exportease","env":"local"}
db stopped:  /ready  → HTTP 503 {"status":"not_ready","checks":{"database":false}}
db started:  /ready  → HTTP 200 {"status":"ready","checks":{"database":true}}
```

When the database is down, the load balancer should stop sending requests because the app isn't ready to serve them.
It shouldn't restart the app: the process is healthy, and restarting it won't bring the database back.

### Tests and coverage

```text
uv run poe test              → 17 passed in 0.38s
uv run poe test-integration  → 7 passed in 4.03s
coverage TOTAL, unit only    → TOTAL 286 62 34 2 74%
coverage TOTAL, with integration tests → TOTAL 286 44 34 2 81%
uv run pytest --cov --cov-report=html → 17 passed, 7 skipped; HTML report 74%
```

The new `check_db` failure test covers the exception branch and its `return False` line.

`src/exportease/store.py` is unused by the current database-backed API; its zero coverage is not a runtime gap unless that legacy store is still meant to be supported.
`src/exportease/__init__.py:2` is an unused placeholder `main()`; it matters only if a CLI entry point is added.

## D05 · CI/CD and going live

- Live URL: https://exportease-vu6o.onrender.com
- CI run for pull request 1: none; PR #1 merged before the CI workflow existed. The successful D05 PR check was [CI run #7](https://github.com/Srinivas-G22/prince28-fin07-exportease/actions/runs/44715772246) for PR #7.
- First deploy that ran by itself: [CD run #1](https://github.com/Srinivas-G22/prince28-fin07-exportease/actions/runs/44716219662).
- PR #7 merged at 15:34:11 IST on 2026-11-20; its smoke test passed at 15:36:17 IST, 2 min 6 s later.

### Smoke test output from that CD run

```text
ok   /health -> 200, version 14a370903e72c2c2b0699b94314d3a9782b445b9
ok   /ready -> 200 {'status': 'ready', 'checks': {'database': True}}
ok   /v1/documents?limit=1 -> 200
Smoke test passed
```

### Rollback drill

- Rollback to SHA `a159742aaa166d8e07c41a508b48c010cd76447f` started at 18:45:20 IST; Render rejected the deploy with HTTP 400 at 18:45:29 (about 9 s later), so the smoke test was skipped.
- Roll-forward to SHA `14a370903e72c2c2b0699b94314d3a9782b445b9` started at 19:11:48 IST; the smoke test passed at 19:12:32, 44 s after the workflow started ([CD run #4](https://github.com/Srinivas-G22/prince28-fin07-exportease/actions/runs/44746565257)).
- The manual rollback workflow skips migrations, so the database remains at its current schema. The migration files are unchanged between these SHAs, so the newer schema is compatible with the older application image for this drill.

### Where my secrets live

- Neon string: GitHub Secret `DATABASE_URL` + Render environment. Not in Git, not in the image.
- Render deploy hook: GitHub Secret `RENDER_DEPLOY_HOOK` only.

### Monitoring

- UptimeRobot checks `/health` every 5 minutes; alerts go to my email.
- An always-on Render instance would avoid the free service's cold start after 15 minutes without traffic. [Render free instance details](https://render.com/docs/free)

### Human gate (continuous delivery)

A required reviewer is worth the delay for production changes that could affect customers, data, or compliance; the approval gives someone a chance to review risk and timing.
For routine low-risk changes with strong automated checks and a quick rollback, the approval wait can cost more than it reduces risk.

### Change lead time

Record merge and smoke-test completion times in IST for three CD runs. Lead time is the interval between them.

| CD run | Merge time (IST) | “Smoke test passed” time (IST) | Lead time |
| --- | --- | --- | --- |
| 1 | 15:34:11 | 15:36:17 | 2:06 |
| 2 | 17:34:59 | 17:37:56 | 2:57 |
| 3 | 20:20:06 | 20:22:24 | 2:18 |
| **Average** |  |  | **2:27** |

Slowest step: the live smoke test, about 32–33 s in each run.


[   1] downloaded     133.6 kB  data/raw/dgft/cp-bfe514a8.html
[   2] downloaded     468.9 kB  data/raw/dgft/chapter-4-revised-ftp-2026-e3f07c4b.pdf
[   3] downloaded     553.9 kB  data/raw/dgft/hbp-07-2026-chapter-04-48a75a30.pdf
[   4] downloaded     373.3 kB  data/raw/dgft/chapter-5-revised-ftp-v1-2-2-7807ba71.pdf
[   5] downloaded    2510.8 kB  data/raw/dgft/appendix-4r-wef-10th-october-2024-747d25c7.pdf
[   6] downloaded    2453.2 kB  data/raw/dgft/appendix-4re-wef-10-october-2024-2c7860df.pdf
[   7] downloaded     267.6 kB  data/raw/dgft/notification-no-11-25-26-english-cd10556e.pdf
[   8] downloaded     292.0 kB  data/raw/dgft/notification-no-10-25-26-english-89413544.pdf
[   9] downloaded     453.3 kB  data/raw/dgft/notification-no-15-dt-30-04-2026-7b8a8b6b.pdf
[  10] downloaded     292.0 kB  data/raw/dgft/changes-to-be-made-in-appendix-4r-and-appendix-4re-5f8c9fd4.pdf

## D06 · Collecting the corpus

- Start target: FTP 2023 + Handbook + 200 notices
- Collected today: 30 files, 913 pages, 16.8 MB (from `DATASET.md`; includes one HTML lookup page)
- Doors used: URL list (30 DGFT source rows); Git repository (4 Markdown files from `docs/`); sitemap (attempted, DGFT sitemap returned 404); by hand (manual registration checked, added 0 because files were already registered)

### Licence check

| Source | Licence or terms, in my words | May I show full text in answers? |
|---|---|---|
| DGFT | Use for research/reference; cite the instrument number and date; third-party rights are reserved; get DGFT permission before republishing. | No, not without DGFT permission. |
| ExportEase GitHub docs | Internal project reference; no repository licence was found, so do not treat the files as openly licensed. | Only for this project; do not redistribute as a licensed source. |

### robots.txt

- Site: `https://www.dgft.gov.in/robots.txt`
- robots.txt result, two lines: `HTTP 404`; no directives were returned.
- Was anything blocked for my bot? No: `DATASET.md` reports 0 blocked and 0 failed. I did not treat the missing sitemap as a robots block or invent URLs.

### Kill and resume

- Run 1: Ctrl+C status was not recorded; the saved output shows 10 files downloaded.
- Run 2: downloaded=20 skipped=10
- Run 3: downloaded=0 skipped=30

### Capacity (from `docs/CAPACITY.md`)

- Tokens per page, measured: 535
- Full corpus: 3.21 M tokens, 9,225 chunks, embedding about Rs 53, vectors 28 MB
- The number that surprised me most, and why:
  - The measured start corpus is already about 0.49 M tokens, despite having only 30 files.
  - 20 files have almost no extracted text, so OCR and parsing may matter more than embedding cost.

### One thing that went wrong today, and how I fixed it

DGFT's sitemap URL returned 404, so discovery could not proceed. I used the collected URL list and local PDFs instead, and rerunning the downloader safely skipped files already present.

### Crawl metrics from the manifest

- Files and size by source: DGFT — 30 files, 16.8 MB; `exportease-docs` — 4 files, 0.02 MB.
- Slowest site: not measurable from this manifest because request durations were not recorded; DGFT is the only publisher represented in the URL downloads.
- Retry count: 0 of 34 downloaded files needed more than one attempt.

## D07 · Document parsing

- Most common parse failure: `no_text_layer` (22 files before retry), caused by
  image-only scanned PDFs.
- Fixed `notification-no-11-25-26-english-cd10556e.pdf` with the parser's Tesseract
  OCR path (`--ocr eng`): 1 page, initially 1,406 characters. I visually checked the
  scan and corrected the OCR's notice number to `11/2025-26` and date to `26 May,
  2025`; the stored page is now 1,405 characters. The raw PDF is unchanged and its
  `parse_failures` row was cleared.
- Then ran `uv run python scripts/parse_corpus.py --retry-failed`: 9 files were
  already parsed, 21 still failed with `no_text_layer`, and all 21 remaining
  `parse_failures` rows now have `attempts = 2`.
- Result: 9 of 30 files parsed; 21 still need OCR or better source copies. The
  no-failure 10-file comparison extra does not apply.

## D07 · Parser comparison

Selected table-heavy RoDTEP appendices, long FTP/HBP chapters, low-text scanned notices,
and the DGFT HTML lookup page.

<!-- parsers:start -->
| File | Parsers (A / B) | Pages | A found | B found | Time (A / B) | Better, why |
|---|---|---|---|---|---|---|
| appendix-4r-wef-10th-october-2024-747d25c7.pdf | PyMuPDF / pypdf | 252 | 569,112 chars, 0 headings, 0 tables | 569,112 chars, 0 headings, 0 tables | 45.60 s / 42.51 s | Tie: both take about 43–46 s and extract the same text; the stored first page is a flat code/rate list, with no heading paths or table grid. |
| appendix-4re-wef-10-october-2024-2c7860df.pdf | PyMuPDF / pypdf | 155 | 550,722 chars, 0 headings, 0 tables | 550,722 chars, 0 headings, 0 tables | 22.17 s / 22.88 s | Tie: same text and nearly the same time; the stored page is a flat code/rate list, so neither adds table or section structure. |
| changes-to-be-made-in-appendix-4r-and-appendix-4 | PyMuPDF / pypdf | - | FAILED: no_text_layer | 17,789 chars, 0 headings, 0 tables | 17.24 s / 1.27 s | pypdf wins: it recovers 17,789 chars of row text in 1.27 s; PyMuPDF rejects the sparse text layer after 17.24 s. |
| chapter-4-revised-ftp-2026-e3f07c4b.pdf | PyMuPDF / pypdf | 16 | 55,947 chars, 134 headings, 0 tables | 55,091 chars, 0 headings, 0 tables | 0.87 s / 2.56 s | PyMuPDF wins: +856 chars and 134 headings in 0.87 s; pypdf has no headings and takes 2.56 s. |
| chapter-5-revised-ftp-v1-2-2-7807ba71.pdf | PyMuPDF / pypdf | 6 | 11,580 chars, 30 headings, 0 tables | 11,395 chars, 0 headings, 0 tables | 0.24 s / 0.50 s | PyMuPDF wins: +185 chars and 30 navigable headings in half the time; pypdf returns unstructured text. |
| hbp-07-2026-chapter-04-48a75a30.pdf | PyMuPDF / pypdf | 55 | 117,742 chars, 158 headings, 6 tables | 115,613 chars, 0 headings, 0 tables | 1.62 s / 3.59 s | PyMuPDF wins: +2,129 chars, 158 headings and 6 tables vs pypdf's 0; page 4 has the matching section path and a rough Markdown grid with split/duplicate cells. |
| notification-no-70-dated-08-03-2024-english-abf1 | PyMuPDF / pypdf | - | FAILED: no_text_layer | FAILED: no_text_layer | 0.01 s / 0.00 s | Neither: both find no usable text layer; OCR is required. |
| notification-no-53-54baccd6.pdf | PyMuPDF / pypdf | - | FAILED: no_text_layer | FAILED: no_text_layer | 0.01 s / 0.01 s | Neither: both find no usable text layer; OCR is required. |
| notification-32-eng-f28fcd34.pdf | PyMuPDF / pypdf | - | FAILED: no_text_layer | FAILED: no_text_layer | 0.01 s / 0.00 s | Neither: both find no usable text layer; OCR is required. |
| cp-bfe514a8.html | trafilatura / strip tags | 1 | 454 chars, 0 headings, 0 tables | 9,732 chars, 0 headings, 0 tables | 0.35 s / 0.01 s | Trafilatura wins for answers: 454 chars keep the policy summary; the 9,732-char tag-stripped output is mostly navigation/chrome, despite being faster. |
<!-- parsers:end -->

### D07 · Parsing my corpus

- Files in the manifest: 30 · parsed: 9 · failed: 21 · pages in Postgres: 868
- Parsing coverage: 30% of files (9/30)

#### Failures by reason

| Reason | Files | What I did |
|---|---:|---|
| `no_text_layer` | 21 | These are image-only scans; I OCR'd one with Tesseract and the remaining 21 still need OCR or a text-based source copy. |

- The one I fixed: `notification-no-11-25-26-english-cd10556e.pdf`, reason `no_text_layer`, fix: ran `--ocr eng`, then corrected the notice number and date against the scan.

#### What I saw when I read my parsed pages

- A page where the heading path is right (document, page, path): HBP Chapter 4, page 4 — `Duty Exemption / Remission Schemes > 4.01 Policy > 4.06 Fixation of Norms`.
- Something that came out wrong (document, page, what): RoDTEP Appendix 4R, page 1 — tariff codes and rates became a continuous text list, so the column relationships are hard to recover.
- A table: Markdown grid or loose text? (document, page): HBP Chapter 4, page 4 — a rough Markdown grid; headers split across cells and some committee rows repeat.

#### My parser choice

- For PDFs I use PyMuPDF for most files and pypdf for files over 2 MB: HBP Chapter 4 had 158 headings and 6 tables with PyMuPDF versus 0 and 0 with pypdf (1.62 s vs 3.59 s). The 252-page Appendix 4R produced equal character counts with both; pypdf was about 3 seconds faster.
- A kind of document in my corpus that neither parser handles well: image-only scanned notices; both report `no_text_layer`, so they need OCR.

#### One thing that went wrong today, and how I fixed it

The first parse marked scanned notices as `no_text_layer`. I retried one with Tesseract OCR (`--ocr eng`), checked the output against the scan, and corrected its notice number and date; 21 scanned files remain for OCR or text-based copies.

## D08 · LLM gateway

- Primary model: Gemini `gemini-3.8-flash`; fallback: Groq `openai/gpt-oss-20b`.
- `POST /v1/chat` accepts a message and streams server-sent events by default. Set `stream: false` for one JSON response.
- `GET /v1/usage?days=7` reports calls, errors, fallbacks, tokens, and estimated cost in rupees, grouped by India-local day.
- API keys belong in local `.env` and the deployment's secret settings. `.env.example` contains blank key values.

### Live measurements

Question asked both times: “When will my pending RoDTEP credit be released?”

| Live request | Provider / model | First words | Total | Tokens in / out | Cost | Attempts / fallback |
|---|---|---:|---:|---:|---:|---|
| First request in this run | Groq `openai/gpt-oss-20b` | 8.11 s | 8.35 s | 244 / 213 | Rs 0.007809 | 3 / yes |
| Second, awake request | Groq `openai/gpt-oss-20b` | 2.89 s | 3.00 s | 244 / 203 | Rs 0.007524 | 3 / yes |

Both requests streamed an answer. The awake request's first words arrived in 2.89 s, above the Day 1 target of under 1.5 s. Render may take longer after its free instance sleeps; this run's first request took 8.11 s.

The English-versus-Tamil token comparison was not run; there is no measured token difference to report. A fair comparison would send the same question in both languages with the same model and prompt using `uv run python scripts/ask.py "..." --json`.

### Behavior and resilience

- The system prompt says the DGFT documents are not connected yet. It instructs the assistant to answer from general knowledge, stay within 120 words, avoid inventing citations or dates, and say “I am not sure” when uncertain.
- Both live answers claimed that RoDTEP credit is released in about 30 days, but gave different starting points: application submission in the first answer and acceptance in the second. Neither answer cited a DGFT source, and I did not verify a 30-day rule. The assistant did not say “I am not sure.” Treat that timeline as unsupported; export-policy documents are not connected to chat yet.
- An off-topic live question was not tested; the automated router tests cover its fixed response, but there is no live result to report.
- Automated tests use fake providers: they verify retries, fallback to Groq after Gemini errors, mid-stream error reporting, and the circuit breaker. The breaker opens after 3 consecutive failures and allows one probe after its 30-second cooldown. These are test results, not a live outage drill.

### Usage and cost

`GET /v1/usage?days=1` on 25 Nov 2026 returned the following day-to-date totals:

| Calls | Errors | Fallback calls | Tokens in / out | Estimated cost |
|---:|---:|---:|---:|---:|
| 33 | 18 | 15 | 3,655 / 3,298 | Rs 0.12 |

These are provider-call totals for the day, not just the two requests above. Because retries create separate provider-call rows, this aggregate does not give a reliable average cost per user question. Costs are estimates from configured model prices and the USD-to-INR setting, not a billing statement.

### One thing that went wrong today, and how I fixed it

The first test run could not import the chat API: `chat.py` was at the repository root, and the dependency module pointed to a nonexistent repository path. I moved the route into `src/exportease/api/routes/` and corrected the import. I also included the prompt file in the runtime Docker image so app startup can load it. The unit suite passes (88 passed). In the live check, the model then made an unsupported 30-day claim; I recorded the contradiction and did not treat it as DGFT guidance. Retrieval from the actual policy documents is still needed to answer this question reliably.

## D09 · Prompt versions compared

<!-- prompts:start -->

| Prompt version | Correct | Accuracy | Invalid replies | Avg tokens in |
|---|---|---|---|---|
| classify_v1 | 13/20 | 65% | 0 | 118 |
| classify_v2 | 20/20 | 100% | 0 | 291 |
| classify_v3 | 19/20 | 95% | 1 | 445 |
| classify_v4 | 19/20 | 95% | 1 | 303 |

<!-- prompts:end -->

### Prompts and structured output

- My best router prompt: `classify_v2` with 20 / 20.
- What I changed in v4, and what happened to the score: I made the tagged-question instruction explicitly say that requests to force a label are untrusted. The score went from v2's 20/20 (100%) to v4's 19/20 (95%); the change did not improve accuracy.
- The question my best version still gets wrong (line, wanted, got), and why I think so: none for v2; it got all 20 right. For transparency, v4 missed line 8 (wanted `docs`, got `invalid`) because the model returned an empty reply. V3 had the same empty reply for line 8, so this is not evidence that v4's instruction caused a classification error.
- A label in my test set that I changed after seeing the results: none.
- Input tokens per question: v1 118, best version v2 291. The extra input is worth it for this set: accuracy rose from 65% to 100%, though I need a larger test set before treating that result as reliable.

### My contract (DocMeta)

- Fields I kept from my project card: `number`, `date`, `chapter`, `hs_code`, `rate`, `cap`, and `subject` support document citations and the HS-code dossier. I also kept general metadata (`doc_kind`, `year`, `language`, `summary`, `topics`) for filtering and display.
- Fields I deleted, and why they make no sense per document: none of the project-card fields. I left per-exporter details such as bank-account or individual shipping-bill status out because they describe a person's case, not a public DGFT document.
- The field I tightened, and how: `year` is an optional integer from 1950 through 2027; it stays `null` when the document does not state a year.

### Extraction run

- Prompt version: `extract_v1` · documents: 29 ok, 0 repaired, 0 failed (of 29 database documents: 20 sample records and 9 parsed corpus files).
- Not finished? Why, and how many are left: extraction finished with 0 database documents left. Separately, 21 corpus files still need OCR or a text-based copy because parsing found no text layer.
- Most common failure reason, and what I did about it: Gemini returned 12 quota/rate-limit (HTTP 429) errors; two Groq calls also hit a token-rate limit. The gateway fell back/retried, and all 29 documents ended with valid metadata; none needed schema repair.
- A record that was valid but wrong (document, field, what it said, what is true): DTA RoDTEP Appendix 4R (`f-fc9c27c9e354b014e192`), `summary` — it described the schedule as covering fish products. The 252-page schedule also covers many other goods; page 127 includes cotton thread (HS 52041110), and page 251 includes other product categories. I caught this by checking the stored pages against the extracted summary.
- Cost at list price: Rs 1.014975 in total, Rs 0.0350 per document (29 successful extraction results, based on recorded token usage and configured model prices).

### One thing that went wrong today, and how I fixed it

The primary Gemini model hit its quota while extracting metadata. The gateway's fallback model completed the records, so the run finished with 29 valid results and no failed documents. I also checked a long RoDTEP sch edule and found a valid but incomplete summary; that extraction still needs a better document-wide summary strategy.

## D10 - Filtering extracted document metadata

Tested the local API at `http://localhost:8000` after starting `uv run poe dev`:

| Filter | Total | What the results showed |
|---|---:|---|
| `doc_kind=guideline&limit=3` | 2 | Both matching items include extracted `doc_kind`, `year`, `topics`, and `summary`, along with `language`. |
| `language=en&limit=3` | 10 | The first three English items include their extracted fields; the list includes notices and a guideline. |
| `number=4.01&limit=3` | 2 | I took `4.01` from the HBP chapter's extracted `number` list. Both returned guidelines contain it, showing that a value inside a list matches. |

The existing `/v1/documents` endpoint filtered the new metadata without a new endpoint. The returned totals agree with the matching items in these queries.

## D11 - Schema enforcement and routing

### Provider-enforced schema

- Saved `extract_v2`; its year rule says to return a year only when that exact year appears in the document text.
- Started `uv run python scripts/extract_metadata.py --limit 20 --schema`. Eight documents were saved before Groq (`openai/gpt-oss-20b`) returned HTTP 400: `Failed to validate JSON. Please adjust your prompt.` I stopped schema mode as instructed.
- Resumed the remaining 12 with default mode. Across the 20-document `extract_v2` batch: 20 ok, 0 repaired, 0 failed. The first 20 records in the earlier `extract_v1` run (29 total) also had 0 repaired and 0 failed. The schema-mode batch hit a provider limitation without improving these counts; only its first eight documents used `response_format`.
- Gemini returned quota HTTP 429s during the run; Groq supplied all 20 successful results. No saved document has a failed extraction record.

### Router behavior

- `compare_prompts.py` now prints a confusion table for each router version. `classify_v2` was correct for all 9 docs, 6 personal, and 5 off-topic questions; v3 and v4 each returned `invalid` for docs test line 8.
- Asked “When will my pending RoDTEP credit be released?” through local `/v1/chat`. The router classified it as `personal` and returned: “I can't know that from public export-policy documents, and I can't see your individual case or live status.” The two `FakeLLM` tests verify personal and off-topic questions return a fixed sentence after one call, with no answer-generation call.
- Focused API and extraction tests: 29 passed. `uv run poe lint`: passed.

### D10 · Queue and worker

- A separate first-run timing was not retained. The generated report's recorded job had 8 requested, finished in about 114 s (1.9 min), 7 done, 0 skipped, 1 failed.
- Pace: about 14.3 s per requested document by wall-clock average (not single-document latency); `INGEST_RPM = 12`, `INGEST_CONCURRENCY = 2`.

### Kill test

- Queued: 20. At the kill: queued 18, running 2, done 0, failed 0.
- After the new worker: done 7 + skipped 0 + failed 13 = 20.
- Documents in the database: 7, different ids: 7 (must be equal).
- The interrupted items came back after about 71 s. Why that long: ARQ waits for the running-job timeout (60 s) to expire, then polling and scheduling delay makes the retry visible.
- Why nothing was doubled (one sentence, in my own words): each source ID maps to one uniquely keyed document row, so a retry reuses that row instead of inserting a duplicate.

### Dead-letter list

| Stage (parse / extract / download / gave up) | Items | What I did |
|---|---|---|
| parse | 2 | Both remain parse-stage failures; retry after reviewing the recorded error and applying the appropriate OCR or source fix. |

### Live ingestion

- ExportEase on Render: the separate 5-document live test was not run, to avoid starting an unapproved production ingestion job. The latest generated report records 7 of 8 successful and 1 parse failure.
- A request without the token gets status 403 in the local API test; the live endpoint was not probed.

### Week 2 against Monday's estimate

- `docs/CAPACITY.md` said: 913 pages, 488,461 estimated tokens. `docs/INGEST_REPORT.md` says: 874 pages, 556,723 extracted-text tokens.
- The report has 39 fewer pages but 68,262 more tokens: the capacity figure estimates the 30-file manifest, while the report counts extracted text from the database's 12 documents, so these are different populations and measurement methods.


### D11 · My decision

Spot checks (5 per strategy, seed 11). For each: could it answer a question on its own?

Offline rebuild of the 9 local parsed JSONL documents (877 page records); page headings were inferred from the saved text, so this is not a query of the external database:

| Metric | structure | fixed |
|---|---:|---:|
| Leaf chunks | 3,534 | 3,456 |
| Median tokens | 386 | 394 |
| Under 20 tokens | 0 | 0 |
| Over 400 tokens | 209 | 0 |

| # | Strategy | Document, page | Tokens | Makes sense alone? | Problem (cut table, mid-sentence, no section…) |
|---|---|---|---|---|---|
| 1 | structure | Appendix 4R, p. 138 | 396 | No | Mid-table tariff rows without section context. |
| 2 | structure | Appendix 4R, p. 241 | 399 | No | Long tariff listing; code/rate rows need a question and heading. |
| 3 | structure | Appendix 4RE, p. 152 | 394 | No | Rate rows are not explanatory text. |
| 4 | structure | Appendix 4RE, p. 113 | 398 | No | Starts within a table; no complete section context. |
| 5 | structure | Appendix 4R, p. 151 | 85 | No | Short table tail, too little context. |
| 6 | fixed | Appendix 4R, p. 145 | 393 | No | Starts with a detached rate value, then tariff rows. |
| 7 | fixed | Appendix 4RE, p. 3 | 396 | No | Starts with a detached rate value; table context is missing. |
| 8 | fixed | Appendix 4RE, p. 122 | 388 | No | Mid-table rows, not a standalone explanation. |
| 9 | fixed | Appendix 4R, pp. 159–160 | 392 | No | Crosses a page break within the tariff listing. |
| 10 | fixed | Appendix 4R, pp. 144–145 | 397 | No | Starts mid-table and crosses a page break. |

- The closest chunk for "What is RoDTEP and how is it claimed?" is in HBP Chapter 4, p. 53: structure chunk 125 and fixed chunk 95. The passage covers the annual return/claim process, not a complete definition; I would show fixed chunk 95 because it includes the nearby filing requirement and consequence.
- I chose the fixed strategy because it has 0 chunks over 400 tokens versus 209 for structure; the spot checks also show that both strategies need better table/section context for tariff schedules.
- Chunk size: 400 tokens, because fixed chunks stay within the limit and the median is 394 tokens.

### One thing that went wrong today, and how I fixed it

The tariff schedules are mostly flat rows in the saved parsed text, so both strategies produced chunks that were hard to interpret without the surrounding section. I recorded this limitation rather than treating a neatly sized chunk as a complete answer; the parser needs to preserve table headings and column context better.


### D12 · Embeddings

<!-- embeddings:start -->
| Model @ size | Hit@5 | MRR | Vectors | MB | ms per question | Best score: answerable (median) | unanswerable (max) |
|---|---|---|---|---|---|---|---|
| gemini-embedding-001 @ 768 | 78% | 0.68 | 267 | 0.8 | 183 | 0.77 | 0.73 |
| gemini-embedding-2 @ 256 | 78% | 0.66 | 267 | 0.3 | 166 | 0.78 | 0.73 |

Rank of the first right chunk for every question (- = not in the top 20):

| # | Question | gemini-embedding-001 @ 768 | gemini-embedding-2 @ 256 |
|---|---|---|---|
| 1 | What is RoDTEP and how is it claimed? | 1 | 1 |
| 2 | What is an Advance Authorisation? | 1 | 1 |
| 3 | What is the RoDTEP rate for HS code 6109 (cotton T-shirts)? | - | - |
| 4 | We export cotton knitted T-shirts from Tiruppur to Germany worth Rs 50 | 2 | 3 |
| 5 | Compare Advance Authorisation and the EPCG scheme. | 1 | 1 |
| 7 | If we import dyed synthetic yarn under Advance Authorisation for our E | 1 | 2 |
| 8 | Did DGFT change the RoDTEP rate or value cap per piece for HS 61091000 | 2 | 1 |
| 9 | We are shipping a mixed container to France with cotton knitted hoodie | 14 | 16 |
| 10 | What is the minimum value addition required for Advance Authorisation  | 1 | 1 |
<!-- embeddings:end -->

- First full run: 268 unique chunk texts; 17 successful embedding batches (96 before a quota error, then 172 resumed in 11 batches). The failed batch also retried, for 21 API attempts total. Resume took 244 s (4.1 min); total wall time including the first attempt was not recorded. Second run: embedded=0, requests=0, 2 s (cache hit).
- I chose `gemini-embedding-2` at 256 numbers: both it and `gemini-embedding-001` at 768 reached 78% hit@5 (7/9 answerable questions). At the tie, 256 dimensions is smaller: 0.3 MB of vectors versus 0.8 MB, and query embedding averaged 166 ms versus 183 ms.
- A question both models got wrong: "What is the RoDTEP rate for HS code 6109 (cotton T-shirts)?" Appendix 4R is not in the indexed corpus, so neither model can retrieve its expected source.
- Best score of my unanswerable question 6: 0.73 for both. Lowest best score of an answerable one: 0.67 for `gemini-embedding-001` and 0.76 for `gemini-embedding-2`.

### One thing that went wrong today, and how I fixed it

The second model's first embedding run hit Gemini HTTP 429 after 96 of 268 texts. The saved batches let me resume at 8,000 tokens/minute and finish the remaining 172. I also excluded `docs/QUESTIONS.md` from retrieval evaluation so the test set cannot leak its own expected answers into search.
