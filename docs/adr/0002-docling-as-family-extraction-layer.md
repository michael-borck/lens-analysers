# ADR-0002: Docling is the family's extraction layer, run locally or on a trusted server

**Status:** Accepted (2026-12-11; benchmark run 2026-12-09 and 2026-12-10, see "Benchmark results")
**Date:** 2026-12-09
**Deciders:** Michael Borck (with Claude)
**Evidence:**
`document-analyser/document_analyser/extraction.py` (pdfplumber + markitdown),
`services/document_processor.py` (pypdf per-page), `services/layout_pass.py`
(PyMuPDF heading heuristic), `services/image_extractor.py` — about 1,260 lines
across four parsers;
document-lens ADR-0020, ADR-0027, ADR-0040, ADR-0035, ADR-0042;
`dsr-document-lens/03-data/calibration/derived/extract-2026-10-21/miss-classification.csv`
(8 of 23 Round 1 misses are "table-page reading order");
`dsr-document-lens/01-project/r2-load-reply-to-mike.md` (paragraph-unit rules,
text-layer defects);
Docling 2.157.0 (2026-12-08), MIT, LF AI & Data Foundation, started at IBM
Research Zurich; docling-serve (MIT).

## Context

The family's workflow is: take an object, convert it to text while keeping as
much structure as possible, then analyse and report. The conversion step is
currently four libraries joined by hand inside `document-analyser`, each added
to cover a gap in the one before:

| Need | Today | Gap |
|---|---|---|
| DOCX, PPTX, XLSX text | markitdown | No pages, no positions, images dropped |
| PDF text per page | pdfplumber, pypdf | No reading order, tables flattened, headers and footers counted as body |
| Headings | PyMuPDF font-size heuristic (ADR-0040) | Heuristic; PyMuPDF is AGPL |
| Paragraph units | Planned extension of the PyMuPDF pass | Not built |
| Text in images, scanned pages | Deferred (ADR-0027) | No OCR |
| Tables | None | A table is a run of words |

`cite-analyser` carries its own pdfplumber and python-docx path, so the
"canonical extractor" is not the only one.

The gaps are visible in the research data. In calibration Round 1, 8 of the 23
passages that coders found and the tool missed are classified "table-page
reading order": every word was on the page and the extractor's unit grain
lost the passage. The Round 2 unit rules (a paragraph is one block, each bullet
is a row, a table line is one unit, page headers and footers are not rows) are
rules about document structure that the current extractor does not know and
that we planned to hand-build.

Docling converts PDF, DOCX, PPTX, XLSX, HTML, images, audio and video into one
structured document model (`DoclingDocument`). Each item has a type (section
heading, paragraph, list item, table, picture, caption, page header, page
footer, footnote) and provenance (page and bounding box). It includes layout
analysis, a reading-order model, table structure recognition (TableFormer) and
OCR. It runs on CPU, CUDA and Apple Silicon, and the same conversion is
available from a server (docling-serve) through a client that returns the same
result object.

Download size is not a constraint for this decision. Batch conversion that
runs overnight is acceptable.

## Decision

**1. Docling is the single extraction layer for document-like inputs.** The
family stops maintaining its own PDF and Office parsing. The canonical
intermediate is the `DoclingDocument`, not a plain string.

**2. A new library member, `lens-extract`, owns it.** It has the same role as
`lens-embed`: infrastructure, not an analyser. Its surface is small:

- `extract(path_or_bytes) -> ExtractedDocument`, which holds the
  `DoclingDocument`, a canonical plain text, and a span table that maps each
  item to `{start_offset, end_offset, page, bbox, label, origin}`. `origin` is
  `text-layer`, `ocr` or `asr`.
- An extraction record: Docling version, pipeline options, model artefact
  identifiers, device, mode (local or remote), and a hash of the input.

Analysers depend on `lens-extract`, not on `document-analyser`, for
extraction. `document-analyser` becomes an analyser only. `extract_text` stays
as a thin wrapper during the transition.

**3. One extractor, three ways to run it.** The user chooses in settings; the
default is `auto`.

| Mode | Where it runs | When |
|---|---|---|
| Local, accelerated | The user's machine with a CUDA GPU | `auto` picks this when a CUDA GPU is present |
| Local, CPU | The user's machine, including Apple Silicon | `auto` fallback; long jobs are queued as a batch |
| Remote | A docling-serve instance on a machine we or the institution control, with an API key | Opt-in only |

Remote mode is never selected automatically. The family's privacy rule is that
documents do not leave the machine unless the user says so, and the setting
names the server. Models are fetched at install time
(`docling-tools models download`, `artifacts_path`), not on first use, so a
clean machine fails at install and not in the middle of an import (ADR-0026).

**4. Extract once, store the result, compute from the stored result.** The
`DoclingDocument` JSON (lossless) and the extraction record are stored at
import. Every downstream signal is computed from the stored document and is
deterministic over it. Re-running an analysis never re-runs a model. For a
study, the stored documents are frozen with the calibration data (ADR-0042),
so a third party can recompute every number without Docling installed.

This is how the layout model fits the method ladder (ADR-0035). The standard
Docling pipeline uses pinned, non-generative models; it replaces the
rung-0 geometry heuristic of ADR-0040 with a rung-1 model whose output is
stored and inspectable. Results differ slightly between machines (see
"Benchmark results", item 6), so the record holds the device and versions, and
a study does all its extraction on one machine at one version.

**4a. Version policy.** The tool is generic and is used outside any study,
with servers we do not control. So it does not require the client and the
server to run the same version. It does three things:

- **Checks the server at run time.** The server address and token are user
  settings. Before an import the tool calls the server's `/health` and
  `/version` endpoints, refuses a server older than the minimum it supports,
  and shows the version to the user.
- **Records the version with every document.** The version that counts is the
  one that did the extraction, local or remote.
- **Warns when a project mixes versions** and offers to re-extract, so the
  documents in one project can be made like for like.

A project can **lock its extractor**: one mode, one server, one exact version.
A locked project refuses to import with anything else. A study uses a locked
project, and the lock does not change inside a calibration round or the study.

Each release of the tool ships one exact Docling version for local mode, as
with any other dependency. A server outside a study may follow official
docling-serve releases. Before our own server moves, re-run the benchmark and
compare with the stored outputs.

**5. What stays out of signal computation.** OCR text and ASR text are
verbatim text and may be counted, but each span carries its `origin`, and
inclusion remains the global setting of ADR-0027. The generative VLM pipeline
(Granite-Docling) and picture descriptions are interpretation-layer only.

**6. What Docling does not replace.**

| Member | Keeps its own parsing | Reason |
|---|---|---|
| `speech-analyser` | faster-whisper | Docling ASR has segment timestamps only. Pace and pause metrics need word-level timing, and `video-analyser` depends on it. |
| `video-analyser` | scenes, frame analysis | Docling samples frames and transcribes; it does not measure visual quality. |
| `provenance-analyser` | pypdf, python-docx, openpyxl | It reads metadata, not content. |
| `revision-analyser` | DOCX XML | Tracked changes are not in Docling's model. |
| `records-analyser`, `spreadsheet-analyser` | openpyxl | They profile data and formulas; Docling gives a text rendition. |
| `site-analyser` | BeautifulSoup | Accessibility and SEO checks need the DOM. |

Docling's audio and video input is used in one case: a recording that is to be
analysed as text (for example a recorded reflection sent to
`reflection-analyser`). `lens-extract` accepts it and returns a transcript
with `origin: asr`.

**7. No greenfield rewrite of the family.** The contract (`lens-contract`),
one engine per content type, and the orchestrators are unchanged. The
greenfield part is `lens-extract` and the deletion of the four parsers.

## Acceptance gate

Before this ADR is accepted, run Docling on the three calibration reports
(ANU, Monash, Newcastle 2025) and report:

1. How many of the 8 table-page reading-order misses become retrievable units.
2. Ctrl-F parity: keyword occurrence counts against the current extractor and
   against manual PDF search, with every difference explained.
3. Paragraph, bullet, table-line and header/footer units against the Round 2
   unit rules.
4. Heading recall against the ADR-0040 pass on the Leadership-voice zones.
5. Seconds per page on CPU, on Apple Silicon, and through docling-serve.
6. Same input, same version: byte-identical output on repeat runs on one
   device, and the size of any difference between devices.

Accept if 1 to 4 are no worse than today on every report and better on at
least the table pages. Otherwise record what failed and keep the current path.

## Benchmark results

Run on the three calibration reports (582 pages). Local runs: Docling 2.157.0
on an Apple M1, 16 GB. Remote runs: docling-serve 1.41.0 with Docling 2.155.0
on a GPU server. Scripts are in
`dsr-document-lens/03-data/calibration/docling-benchmark/`; outputs and a
`report.md` per run are in `03-data/calibration/derived/docling-benchmark/`.
The baseline is pdfplumber page text, as in the Round 1 harness. Keyword
counts use one regex per v11.4 environmental keyword applied the same way to
every text; this is not the tool's matcher.

**1. Round 1 misses.** A passage is "found" when 95% or more of its words
appear as one contiguous run in the extractor's reading order.

| Round 1 reason | Passages | Found, pdfplumber | Found, Docling | Inside one Docling unit |
|---|---|---|---|---|
| Table-page reading order | 8 | 0 | 7 | 6 |
| Wordless concept | 15 | 5 | 15 | 14 |

The wordless-concept passages still contain no keyword. Docling keeps their
text intact; it does not make them retrievable by keyword.

Of the 687 passages the tool retrieves today, 564 are contiguous in Docling
and 123 are not (ANU 27, Monash 58, Newcastle 38). In a sample of 14, most
were pdfplumber "sentences" that join two columns, and the rest were table
header rows and footnote markers. The 123 have not all been classified.

**2. Keyword counts.**

| Report | pdfplumber | PDFium (viewer search) | Docling | Keywords that differ, of 88 |
|---|---|---|---|---|
| ANU | 496 | 522 | 503 | 10 |
| Monash | 336 | 355 | 351 | 4 |
| Newcastle | 189 | 194 | 181 | 5 |

Almost all differences are on financial-statement pages. Three causes were
confirmed by inspection:

- pdfplumber reads rotated text backwards, so it finds nothing there. "land"
  on ANU pages 197 to 200: pdfplumber 0, PDFium 3, Docling 3 on each page.
- Newcastle's financial pages carry invisible text from other pages. pdfplumber
  and PDFium count it; Docling does not.
- Docling joined "Low-" and "Carbon" across a line break into "LowCarbon"
  (Monash page 53), so "carbon" is not matched. This is the one loss found on a
  narrative page.

Not every differing page was inspected.

**3. Units and words.**

| Report | Words, pdfplumber | Words, Docling | Paragraphs | List items | Table rows | Words in headers and footers |
|---|---|---|---|---|---|---|
| ANU | 107,585 | 97,394 | 1,936 | 719 | 1,848 | 1,096 |
| Monash | 85,178 | 84,516 | 1,427 | 638 | 1,554 | 1,338 |
| Newcastle | 68,346 | 55,683 | 1,157 | 259 | 2,006 | 1,030 |

Docling's lower word counts were checked against rendered images on five of
the worst pages. On each, the baseline was wrong: invisible stacked text
(Newcastle page 113: 818 words extracted, about 320 visible), rotated text
read backwards (ANU page 180), and words split into fragments in organisation
charts (Monash page 99, Newcastle page 9). The units were not checked row by
row against the Round 2 unit rules.

**4. Headings.** There is no ground truth, so this is a comparison of the two
methods. Docling returns the Leadership-voice headings whole ("A MESSAGE FROM
THE CHANCELLOR AND VICE-CHANCELLOR", "Vice-Chancellor and President's
statement") where the ADR-0040 pass returns two fragments or a truncated line.
Docling also labels each Monash "Vice-Chancellor's Award for ..." line as a
heading, which the zone rule must not treat as a Leadership statement.

**5. Speed.**

| Where | Seconds per page | All 582 pages |
|---|---|---|
| M1, device `auto` | 6.7 to 14.2 | about 85 minutes |
| M1, CPU only | 6.8 to 12.4 | about 80 minutes |
| GPU server, including upload and download | 0.65 to 1.1 | about 7.5 minutes |

On Apple Silicon, `auto` was no faster than CPU.

**6. Repeatability.**

| Comparison | Result |
|---|---|
| M1 `auto`, two runs | Byte-identical for all three reports |
| M1 `auto` against M1 CPU | Text, labels and pages identical; one bounding-box difference in ANU |
| Server, two runs | Text and labels identical; 14 units of one ANU table differ by 0.1 point in a bounding box |
| Server (2.155.0) against M1 (2.157.0) | Units differ on 20 of 582 pages; words almost identical (ANU shares 97,394 of 97,395) |
| M1 CPU, 2.155.0 set against 2.157.0 set | Units differ on 9 of 582 pages |
| Server against M1 CPU, both on the 2.155.0 set | Units differ on 17 of 582 pages |

The 2.155.0 set is docling 2.155.0, docling-core 2.108.0, docling-parse
7.28.0 and docling-ibm-models 4.0.5, as shipped in docling-serve 1.41.0. Both
machines used RapidOCR with onnxruntime, so the OCR engine is not a cause.
With the same package set on both, 17 pages still differ, so most of the
difference comes from the machine (CUDA against CPU arithmetic, or the
server's default options; these two are not separated). The version set
accounts for the smaller part. The largest difference is Newcastle pages 68,
118 and 119: about 290 fewer paragraph units and 17 more table rows on the
server. Pinning versions does not make local and remote output identical.
**Keyword counts across machines and versions.** Keyword hits were compared
across six runs: the server twice, the M1 on CPU with the 2.155.0 set, the M1
on CPU with the 2.157.0 set, and the M1 on `auto` twice. The server's first
run is the reference: 1,035 hits over the 88 keywords.

| Run | Total hits | Keywords with a different count | Page and keyword cells that differ | Hits whose unit differs |
|---|---|---|---|---|
| Server, second run | 1,035 | 0 | 0 | 0 |
| M1 CPU, 2.155.0 set | 1,035 | 0 | 0 | 6 |
| M1 CPU, 2.157.0 set | 1,035 | 0 | 0 | 6 |
| M1 `auto`, first run | 1,035 | 0 | 0 | 6 |
| M1 `auto`, second run | 1,035 | 0 | 0 | 6 |

Every keyword has the same count on every page in every run. The machines
differ only in unit boundaries: on 17 of 582 pages a few paragraphs and table
rows are split or labelled differently, and about 3 of the 1,035 hits sit in
such a unit. So a count per keyword, per page or per report does not depend
on the machine or on these two versions. A measure that depends on the unit
(which paragraph or table row a hit is in, a paragraph-level Claim ID) can
depend on the machine for those few hits, which is why a study extracts in
one place.

Limits of this result: three reports, all with a text layer; the benchmark's
regex and not the tool's matcher; two adjacent Docling versions. Scanned
documents, where every word comes from OCR, were not tested and may vary more
between machines. The round-1 miss results in item 1 are also the same on the
server output as on the M1 output. The script is `keyword_stability.py`.

**Reading against the gate.** Item 1 is better on the table pages and no
worse elsewhere, subject to the 123 unclassified passages. Item 2 is close,
with the inspected differences explained and the rest not inspected. Items 3
and 4 favour Docling on the pages inspected but were not checked against
ground truth. Items 5 and 6 are measured.

**Weaknesses found.**

- Rotated landscape tables: the words are read, but rows and columns are
  scrambled.
- A hyphenated compound broken at a line end can lose its hyphen.
- A paragraph that runs over a page break is one unit with two page
  references; the consumer must keep both.

## Timing against the study

- **The study extracts on the server** (decided 2026-12-10): the official
  docling-serve 1.41.0 image, which ships docling 2.155.0, docling-core
  2.108.0, docling-parse 7.28.0 and docling-ibm-models 4.0.5. The study
  project is locked to that server and version, and the tool's local mode is
  pinned to the same set. The server keeps that image until the study ends.
- **Round 2 is in the coders' hands** (delivered 2026-11-26). Its Claim IDs
  and paragraph rows come from the current extractor. Round 2 finishes on that
  extractor, unchanged.
- **The switch happens at a round boundary**, before Round 3 and before the
  main coding study. A different extractor gives different units, so Claim IDs
  are regenerated and not carried over.
- The change is recorded as a design cycle in the paper: the Round 1 misses
  are the evidence, the benchmark is the evaluation.

## Implementation notes (`lens-extract` 0.1.0, 2026-12-11)

The first build of `lens-extract` settled four points the decision left open.

- **It reproduces the benchmark.** Through the server, the Newcastle report
  gives the same 4,171 units in the same order as benchmark run `remote-a`.
  Locally (CPU, 2.155.0 set), pages 1 to 12 give the same 457 units as run
  `cpu-2155`, and a second local run gives a byte-identical document.
- **Origin is checked against the file.** A `DoclingDocument` does not say
  which items were read by OCR. For a PDF, `lens-extract` looks for
  characters in the PDF text layer under each span's bounding box (PDFium, no
  model): none means the span was read by OCR. In the Newcastle report this
  labels 40 of 4,171 spans as OCR, including a scanned, signed declaration
  page whose OCR text is partly garbled. Audio and video are `asr`, image
  files are `ocr`, and a stored document without its source file is
  `unknown`.
- **A paragraph over a page break keeps both pages.** Each span has one
  segment per place it is printed, with character offsets, so an offset maps
  to the page it is printed on. This closes the third weakness above.
- **The record holds package versions, not model file hashes.** The models
  are fixed by the pinned `docling` and `docling-ibm-models` versions. Hashes
  of the model files are not recorded yet.

The core install needs only `docling-core`, `httpx` and `pypdfium2`, so remote
mode and reading stored extractions work without Docling or PyTorch. Docling
itself is the `local` extra, pinned to the 2.155.0 set.

## Alternatives considered

- **Keep the current stack and extend the PyMuPDF pass** (paragraphs, tables,
  then OCR). Rejected: it rebuilds, by hand and by heuristic, what a maintained
  project already provides, and leaves the AGPL dependency in a distributed
  app.
- **Docling as an optional tier beside the current extractor.** Rejected as
  the end state: two extractors mean two text coordinate systems, and results
  from one project could not be compared with another. It is acceptable only
  as the transition.
- **Docling inside `document-analyser`.** Rejected: every analyser that wants
  text would keep importing the document analyser, and `cite-analyser` already
  shows the result of that.
- **Greenfield the whole family around Docling.** Rejected: the weak part is
  extraction, not the contract or the composition model.
- **Replace `speech-analyser` and `video-analyser` with Docling ASR.**
  Rejected: no word-level timestamps.
- **A cloud document API** (Textract, Azure Document Intelligence, an LLM).
  Rejected: documents leave our control, output is not pinned, and the paper
  criticises comparators for exactly that.
- **Other open parsers** (unstructured, marker, MinerU, deepdoctection).
  Not evaluated in depth. Docling was preferred for MIT licensing of the code,
  foundation governance, the lossless document model with provenance, and the
  matching server. Marker is GPL; deepdoctection was already rejected in
  ADR-0040.

## Consequences

- About 1,260 lines of parsing code and four dependencies (pdfplumber, pypdf
  for text, markitdown, PyMuPDF) are removed from `document-analyser`. The
  AGPL dependency leaves the desktop apps.
- Supersedes document-lens ADR-0020 (extraction) and the layout pass of
  ADR-0040. Resolves the OCR deferral in ADR-0027. The paragraph-unit ADR
  waiting in document-lens can define its units on Docling item types.
- The canonical text and all offsets change. document-lens bumps its schema
  and wipes (ADR-0004); `document_pages` and `document_headings` derive from
  the span table.
- Counts will change, and the change is the point. Running headers and
  footers stop being counted on every page, a table is a table, a paragraph
  is not cut by a column break. Every export carries the extractor name and
  version so runs are never mixed.
- Docling does not fix defects in a PDF's own text layer ("fossil -fuel",
  subscript digits, non-breaking spaces). The normalisation in the keyword
  matcher stays. Docling does not give printed page labels; the per-report
  page map stays.
- By default every PDF heading is level 1. Zone derivation needs
  `HeadingHierarchyOptions` or keeps its own rank rule.
- Docling releases about weekly. Pin an exact version in `lens-extract`, and
  record model artefact identifiers, because the paper's reproducibility claim
  depends on revision pinning.
- Import is slower: 7 to 14 seconds per page on an M1 where it was
  milliseconds, and about 1 second per page on the GPU server. Import becomes
  a queued job with progress, and remote or overnight runs are normal.
- The keyword matcher must treat a compound with a lost hyphen ("LowCarbon")
  as a match risk; add it to the normalisation tests.
- A docling-serve instance is a service to run and secure. The tool records
  the server's version with every document; in a locked project a version
  that differs from the lock fails the import before anything is uploaded
  (decision 4a).
- Model licences are separate from the MIT code licence and must be checked
  before the models are bundled.
- Requires Python 3.10 or later across members that import `lens-extract`.
- Revisit if: the benchmark fails; Docling ASR gains word-level timestamps
  (then reconsider `speech-analyser`); or device-to-device differences prove
  large enough to matter for a study.
