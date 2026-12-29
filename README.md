# Web Crawler and Link Extraction Tool

A Python-based web crawling and link extraction system designed to automate website traversal, discover hyperlinks, classify internal and external URLs, and collect website link information.

The project explores fundamental web crawling techniques, including recursive traversal, URL parsing, link extraction, duplicate detection, and performance measurement. It was developed as an undergraduate research project to investigate automated web data collection and website exploration.

## Project Overview

The crawler accepts a target website through a command-line interface, retrieves its webpage content, extracts hyperlinks, and recursively explores discovered internal links.

During the crawling process, it maintains separate collections of internal and external URLs, prevents repeated processing of previously discovered internal links, and generates execution statistics and output files.

## Key Features

- **Recursive Web Crawling:** Automatically traverses a website by following discovered internal hyperlinks.
- **Hyperlink Extraction:** Extracts URLs from HTML anchor elements using BeautifulSoup.
- **Internal and External Link Classification:** Identifies links belonging to the target domain and records links pointing to external websites.
- **URL Validation:** Performs basic structural validation to identify URLs containing a scheme and network location.
- **URL Parsing and Normalization:** Processes relative and absolute URLs using Python's `urllib.parse` utilities.
- **Duplicate Detection:** Uses Python sets to maintain unique URL collections and avoid repeatedly processing previously discovered internal links.
- **Crawl Monitoring:** Provides color-coded terminal logs to track crawling activity and discovered links.
- **Performance Measurement:** Measures individual webpage processing time and total crawling duration.
- **Crawl Statistics:** Generates a summary containing internal links, external links, total discovered URLs, and execution time.
- **File Export:** Saves discovered internal and external URLs into separate text files.

## System Architecture

The implementation follows a sequential, recursive crawling architecture.

```text
             Target Website
                    |
                    v
              HTTP Request
                (Requests)
                    |
                    v
              HTML Response
                    |
                    v
            HTML Parsing
            (BeautifulSoup)
                    |
                    v
            Hyperlink Extraction
                    |
                    v
          URL Parsing & Normalization
                    |
                    v
              URL Validation
                    |
                    v
          Internal / External Classification
                    |
             +------+------+
             |             |
             v             v
       Internal URLs   External URLs
             |             |
             v             v
       Duplicate Check   External URL
             |           Collection
             v
       Recursive Crawling
             |
             v
       Crawl Statistics
             |
             v
       Output File Generation
```

## Technical Implementation

### 1. URL Extraction and HTML Parsing

The system retrieves webpage content through HTTP GET requests using the Requests library. BeautifulSoup parses the returned HTML document and identifies anchor elements containing hyperlink references.

### 2. URL Processing and Validation

Python's `urllib.parse` module is used to:

- Resolve relative URLs into absolute URLs using `urljoin()`.
- Parse URL components using `urlparse()`.
- Perform basic structural validation.
- Normalize extracted URLs before classification.

### 3. Internal and External Link Classification

The crawler maintains two separate collections:

- `internal_urls`: Stores discovered internal URLs eligible for further crawling.
- `external_urls`: Stores discovered external URLs without recursively traversing them.

### 4. Duplicate Detection

Python's built-in set data structure is used to maintain unique URL collections. Previously discovered internal URLs are checked before being added for further processing, reducing redundant crawling operations.

### 5. Recursive Traversal

The `crawl()` function implements recursive website traversal. After extracting internal hyperlinks from a webpage, it invokes itself for each newly discovered internal URL.

This approach provides a depth-first crawling strategy.

### 6. Performance Monitoring and Reporting

The implementation uses Python's `time.perf_counter()` to measure:

- Individual webpage crawling duration.
- Overall crawling execution time.

The final report includes URL statistics and generates two output files containing the collected internal and external links.

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core implementation |
| Requests | HTTP communication and webpage retrieval |
| BeautifulSoup | HTML parsing and hyperlink extraction |
| urllib.parse | URL parsing, resolution, and normalization |
| Colorama | Color-coded terminal output |
| argparse | Command-line argument handling |
| time | Execution time measurement |

## Installation and Execution

### Prerequisites

- Python 3.x
- pip package manager

### 1. Clone the repository

```bash
git clone <repository-url>
cd <repository-directory>
```

### 2. Install dependencies

```bash
pip install requests beautifulsoup4 colorama
```

### 3. Run the crawler

```bash
python crawler.py --url https://example.com
```

Alternatively:

```bash
python crawler.py -u https://example.com
```

Replace `crawler.py` with the actual Python filename if different.

## Output and Performance Metrics

After execution, the crawler generates a summary containing:

| Metric | Description |
|---|---|
| Total Internal Links | Number of unique internal URLs collected |
| Total External Links | Number of unique external URLs collected |
| Total URLs | Combined internal and external URL count |
| Individual Crawl Time | Time spent processing an individual webpage |
| Total Crawl Duration | Overall execution time |

### Generated Files

The crawler exports its results into two separate text files:

- `<domain>_internal_links.txt`
- `<domain>_external_links.txt`

Each file contains the corresponding discovered URLs.

## Research Context and Potential Applications

The implementation explores practical aspects of automated web data collection and website traversal.

Potential applications include:

- Website structure exploration and link discovery.
- Web data collection and web mining.
- Website navigation analysis.
- Preliminary SEO link analysis.
- Research involving automated information retrieval.
- Identifying internal and external link relationships.

## Current Scope and Limitations

The current implementation is a single-process, recursive crawler intended for basic website exploration and link collection.

Its current scope includes sequential webpage retrieval, recursive internal-link traversal, basic URL validation, duplicate detection, and local text-file storage.

It does not currently implement distributed crawling, concurrent request processing, persistent database storage, automatic retry mechanisms, or explicit fault-recovery strategies.

## Future Research and Development

Several improvements could extend the current implementation:

1. **Concurrent Crawling:** Introduce multithreading or asynchronous processing to improve crawling throughput.
2. **Queue-Based URL Frontier:** Replace recursive traversal with a dedicated URL scheduling mechanism.
3. **Crawl Depth Management:** Introduce configurable depth and page-count limits.
4. **Politeness and Robots.txt Compliance:** Implement crawling policies, request delays, and robots.txt directives.
5. **Advanced URL Canonicalization:** Improve URL normalization and domain-boundary validation.
6. **Fault Tolerance:** Introduce request timeouts, exception handling, retry policies, and recovery mechanisms.
7. **Persistent Storage:** Integrate a database to maintain crawl history and collected webpage information.
8. **Distributed Architecture:** Explore workload distribution and scalable crawling across multiple workers.
9. **Machine Learning Integration:** Investigate webpage classification and intelligent URL prioritization.

## Academic Relevance

This project provided practical experience in Python programming, HTTP communication, HTML parsing, recursive algorithms, data structures, automated data collection, and performance evaluation.

It also established a foundation for exploring more advanced topics in web mining, information retrieval, scalable data processing, and automated data acquisition.

---

**Project Category:** Undergraduate Research Project  
**Domain:** Web Crawling | Automated Data Collection | Web Mining  
**Primary Language:** Python
