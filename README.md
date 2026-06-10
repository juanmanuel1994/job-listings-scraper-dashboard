# Job Listings Scraper

Extracts job listings from any website and exports the data as **CSV**, **Excel (.xlsx)**, and an **interactive HTML dashboard** with live filters.

---

## Features

- Scrapes job title, company, location, salary, date, and link
- Multi-page pagination support
- Dedicated parsers for known sites + generic heuristic parser for unknown sites
- Cleans and normalises dates automatically
- Exports to CSV, Excel (with a Summary sheet), and a self-contained HTML dashboard
- HTML dashboard includes:
  - Keyword search across title, company, and location
  - Filter by company and location (dropdown)
  - Filter by salary presence
  - Sortable columns
  - Live result count

---

## Requirements

```
requests
beautifulsoup4
pandas
openpyxl
```

Install all dependencies:

```bash
pip install requests beautifulsoup4 pandas openpyxl
```

---

## Usage

### Interactive menu (no arguments)

```bash
python job_scraper.py
```

You will be prompted to choose between built-in demo data or a real URL.

### Scrape a specific URL

```bash
python job_scraper.py <URL>
```

Examples:

```bash
python job_scraper.py https://www.python.org/jobs/
python job_scraper.py https://weworkremotely.com/remote-jobs
python job_scraper.py https://remoteok.com
```

### Limit the number of pages

```bash
python job_scraper.py <URL> <max_pages>
```

Example — scrape up to 5 pages:

```bash
python job_scraper.py https://www.python.org/jobs/ 5
```

---

## Output files

Each run creates three timestamped files in the working directory:

| File | Description |
|---|---|
| `jobs_YYYYMMDD_HHMMSS.csv` | Flat CSV, UTF-8 with BOM (Excel-safe) |
| `jobs_YYYYMMDD_HHMMSS.xlsx` | Excel with auto-widths + Summary sheet |
| `jobs_YYYYMMDD_HHMMSS_dashboard.html` | Self-contained interactive dashboard |

Open the `.html` file in any browser — no server required.

---

## Supported sites (dedicated parsers)

| Site | URL |
|---|---|
| python.org/jobs | `https://www.python.org/jobs/` |
| WeWorkRemotely | `https://weworkremotely.com/remote-jobs` |
| RemoteOK | `https://remoteok.com` |

Any other URL falls back to the **generic heuristic parser**, which tries common CSS patterns to locate job cards automatically. Results may vary depending on the site's structure.

---

## Adding a new site parser

1. Write a function `parse_mysite(soup, base_url) -> list[dict]`.
2. Each dict must have keys: `title`, `company`, `location`, `salary`, `date`, `url`.
3. Register it in the `SITE_PARSERS` dict near the top of the script:

```python
SITE_PARSERS = {
    ...
    "mysite.com": (parse_mysite, "https://mysite.com"),
}
```

---

## Project structure

```
kit-web-scraping-data-extraction-analysis/
├── job_scraper.py          # Main script
├── README_job_scraper.md   # This file
└── jobs_output/            # Suggested output folder (optional)
```
