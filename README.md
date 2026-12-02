# NAU Course Catalog Scraper

This project scrapes course information from the Northern Arizona University (NAU) academic catalog website. It uses Python and Selenium to automate a web browser, navigate to the course listings, and extract details for each course.

The project was completed in collaboration with NAU’s Institute of Advanced Applications of Artificial Intelligence (IAAAI), which is why the curriculum focus centers on AI and ethics.

The primary goal of this project is to gather a comprehensive dataset of all courses offered at NAU for specific academic terms, including details like course prefix, number, title, description, and units.

## Features

- Scrapes course data for specified terms (e.g., Fall 2025, Spring 2026).
- Extracts a comprehensive list of course prefixes from a PDF document.
- Saves scraped course data to a CSV file (`outputs/nau_courses.csv`).
- Keeps a log of course prefixes that did not return any results (`outputs/nau_empty_prefixes.csv`).
- Supports both headless and headed browser operation for debugging.
- Can overwrite existing data or incrementally scrape only new courses.
- Flags AI-related and ethics-related courses with keyword, context-gated and fuzzy matching (see [AI Curriculum Analysis](#ai-curriculum-analysis)).
- R Markdown reports (`report.Rmd`, `ai_candidates_report.Rmd`) with the rendered PDFs committed.

## Data Snapshot

The committed CSVs in `outputs/` are a one-time snapshot. They cover the **Fall 2025** and
**Spring 2026** terms (catalog year 2025-2026) and were scraped and committed between
late January and early February 2026. The NAU catalog site may have changed since then, so
course details, term codes, and the page structure that `scrape.py` relies on may no longer match. Expect to update
`TERM_CODES` (and possibly the CSS/XPath selectors) in `scrape.py` before scraping again.

## Project Structure

```
.
├── course_prefix.py          # Extracts course prefixes from the PDF into data/prefixes.json.
├── scrape.py                 # The main web scraping script.
├── ai_analysis.py            # High-precision AI + ethics flags and summary CSVs.
├── ai_analysis_broad.py      # Broad (recall-first) AI candidate search.
├── ethics_analysis.py        # Ethics-only subset (also imported by ai_analysis.py).
├── data/                     # Input data (PDF + prefixes list).
│   ├── Course-Numbering-and-Prefixes.pdf
│   └── prefixes.json
├── outputs/                  # Scraper + analysis CSVs (see Output Files below).
│   ├── nau_courses.csv        # Scraped course data.
│   ├── nau_empty_prefixes.csv # Log of prefixes with no courses.
│   └── ...                    # Analysis outputs.
├── tests/
│   └── test_ai_analysis.py   # Small tests for the analysis scripts.
├── report.Rmd / report.pdf   # Main AI & ethics analysis report.
├── ai_candidates_report.Rmd / ai_candidates_report.pdf  # Appendix listing broad AI candidates.
├── ai_candidates_for_rmd.csv # Course list (prefix, number, title, description); not read by any script.
├── LICENSE
└── README.md                 # This file.
```

## Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/kalebcoleman/nau-course-scraping.git
    cd nau-course-scraping
    ```

2.  **Install dependencies:**
    This project requires Python 3 and the following libraries: `selenium`, `pdfplumber` (scraping),
    plus `pandas` and `thefuzz` (analysis). You will also need to have Google Chrome and the corresponding
    ChromeDriver installed (recent Selenium versions can download a matching driver automatically).

    You can install the Python libraries using pip:
    ```bash
    pip install selenium pdfplumber pandas "thefuzz[speedup]"
    ```

Run all scripts from the repository root; they use relative paths such as `data/` and `outputs/`.

## How to Run

There are two main scripts in this project.

### 1. `course_prefix.py` (Optional)

This script extracts the list of course prefixes from the NAU
`data/Course-Numbering-and-Prefixes.pdf` file and writes them to `data/prefixes.json`.
`scrape.py` reads that JSON file when scraping. If NAU adds/removes prefixes in the future,
you can re-run this script to refresh the prefix list.

```bash
python3 course_prefix.py
```

This will write `data/prefixes.json`.

> **Note:** this overwrites `data/prefixes.json`. The committed file also contains three prefixes
> that are not in the PDF and were added by hand (`MRE`, `BAN`, `STAT`). If you re-run this
> script, add them back (or any other missing prefixes) before scraping.

### 2. `scrape.py`

This is the main script that performs the web scraping.

**Basic Usage:**
```bash
python3 scrape.py
```

This will run the scraper in headless mode and will not overwrite existing data in `outputs/nau_courses.csv`. It will pick up where it left off if the script was stopped.

**Command-line Arguments:**

-   `--overwrite`: If included, the script will re-scrape all courses and overwrite `outputs/nau_courses.csv` and `outputs/nau_empty_prefixes.csv`.
    ```bash
    python3 scrape.py --overwrite
    ```

-   `--no-headless`: If included, the script will run the Chrome browser in a visible window, which is useful for debugging.
    ```bash
    python3 scrape.py --no-headless
    ```

-   `--prefixes PATH`: Use a different JSON file of course prefixes (default: `data/prefixes.json`).
    ```bash
    python3 scrape.py --prefixes path/to/prefixes.json
    ```

The terms to scrape are set in the `TERM_CODES` dictionary at the top of `scrape.py`
(currently Fall 2025 and Spring 2026).

## Output Files

-   `outputs/nau_courses.csv`: This file contains the scraped course data with the following columns:
    -   `term`: The academic term (e.g., "Fall 2025").
    -   `catalog_year`: The catalog year for the course.
    -   `prefix`: The course prefix (e.g., "ACC").
    -   `number`: The course number (e.g., "255").
    -   `title`: The course title.
    -   `description`: The course description.
    -   `units`: The number of units for the course.
    -   `sections_offered`: A semicolon-separated list of offered sections.
    -   `url`: The URL of the course page.

-   `outputs/nau_empty_prefixes.csv`: This file logs any course prefixes that were queried but returned no results for a given term. This is useful for tracking which parts of the catalog might be empty.
    -   `term`: The academic term.
    -   `term_code`: The internal term code used by the NAU website.
    -   `prefix`: The course prefix that was empty.
    -   `error`: The reason it was logged (e.g., `empty`, `timeout`, `error`).

## AI Curriculum Analysis

To identify AI-related courses and summarize the curriculum coverage, use the analysis script:

```bash
python3 ai_analysis.py
```

Both analysis scripts read `outputs/nau_courses.csv` by default (`--input-courses` changes it), and
`ai_analysis.py` also accepts `--output-dir`, `--fuzzy-threshold`, `--disable-fuzzy`, and column-name
overrides (run with `--help` for the full list).

This produces (in `outputs/`):

-   `nau_courses_with_flag.csv`: Full term-level course rows with `is_ai_related` and `is_ethics_related` boolean columns.
-   `nau_unique_courses_with_flag.csv`: Unique course list (deduped by `prefix + number`) with aggregated AI + ethics flags.
-   `nau_courses_ai_subset.csv`: AI-related course subset (deduped by prefix + number).
-   `nau_prefix_totals.csv`: Prefix | Total Courses (deduped by prefix + number).
-   `nau_summary.csv`: Summary metrics (includes total unique course count).

### Broad AI Candidate Search

If you want to maximize recall and review later, run:

```bash
python3 ai_analysis_broad.py
```

This produces:

-   `nau_courses_ai_candidates.csv`: Broad AI candidate list (may include false positives).

### Why These Keywords

Based on the whiteboard session, the keywords focus on the core AI curriculum and current industry language:

-   Agent, Agentic
-   Ethics
-   LLM, GPT, ChatGPT
-   Deep Learning
-   Generative AI
-   Autonomous Systems
-   Artificial Intelligence
-   Machine Learning

The script also applies fuzzy matching (via `thefuzz`) to catch typos or small variations in titles/descriptions.
For higher precision, it uses word-boundary regex patterns and only treats `ethics`/`agent` as AI-related
when the same course also includes an explicit AI context term.

### Matching Logic (Short Version)

1. **Primary match:** explicit AI terms such as "artificial intelligence", "machine learning",
   "deep learning", "LLM", "GPT", "computer vision", "NLP", etc.
2. **Secondary + context match:** ambiguous terms like "ethics" or "agent" only count
   if the course also contains a primary AI context term.
3. **Fuzzy match (optional):** catches small typos/variations in explicit AI phrases.
4. **Context-gated terms:** ambiguous phrases (including "autonomous systems") only count when
   an explicit AI context term is also present in the title/description for the AI flag.

### Ethics Subset (Separate Script)

For a dedicated ethics list, run:

```bash
python3 ethics_analysis.py
```

This produces:

-   `nau_courses_ethics_subset.csv`: Ethics-related course subset (deduped by prefix + number).

The matching rules live in `ethics_analysis.py`, and the description is always included.

### Expanding Coverage (Still High Relevance)

If you want *more* courses without losing relevance:

- **Add AI-adjacent terms** to `PRIMARY_PATTERNS` and `FUZZY_PHRASES` such as
  `robotics`, `autonomous systems`, `pattern recognition`, `data mining`,
  `knowledge representation`, or `expert systems`.
- **Use context gating** for broader terms (e.g., require "robotics" + "learning" or
  "intelligent systems") to avoid unrelated matches.
- **Tune fuzzy thresholds** if you are missing obvious AI phrasing.
  `ai_analysis.py` defaults to `95` for precision, while `ai_analysis_broad.py` defaults to `85`
  to maximize recall.
- Fuzzy thresholds are on a **0–100** scale.

### Known Gaps / Catalog Limits

Some course numbers (e.g., special topics or “contemporary developments” like `499`) can represent
multiple rotating topics across semesters. The catalog often only exposes one generic entry for these
numbers, so the scrape cannot capture the full set of rotating topics offered each semester (this can
also apply to many `599` and `699` level special topics courses).

### Dependencies

```bash
pip install pandas "thefuzz[speedup]"
```

## Reports (R Markdown)

`report.Rmd` (main analysis) and `ai_candidates_report.Rmd` (appendix of broad AI candidates)
read the CSVs in `outputs/`. The rendered `report.pdf` and `ai_candidates_report.pdf` are committed.
To re-render them you need R with `rmarkdown`, `knitr`, and `dplyr`, plus a LaTeX install, then run
from the repository root:

```bash
Rscript -e 'rmarkdown::render("report.Rmd")'
Rscript -e 'rmarkdown::render("ai_candidates_report.Rmd")'
```

## Running Tests

The repo includes a small test file that checks normalization, context gating, and
dedup/flag behavior on a tiny synthetic CSV. Run it from the repository root (the tests are
skipped if `pandas`/`thefuzz` are not installed). It does not touch the network or the scraper.

```bash
python3 tests/test_ai_analysis.py
```

## Committed Data

This repository tracks the `outputs/` folder in git so the deliverable CSVs are included alongside the code.
If you re-run the scraper/analysis scripts, the CSVs in `outputs/` will be regenerated.

## License

The code is released under the [MIT License](LICENSE). The NAU prefix PDF and the scraped catalog data belong to Northern Arizona University and are included for reference only.
