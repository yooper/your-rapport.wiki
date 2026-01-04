# Quick Scan

## Purpose

**Quick Scan** is Your Rapport’s lightweight extraction system. It turns the live web page into **structured, searchable data** without requiring manual copy and paste.

The goal is speed and consistency. Quick Scan helps you pull out the most useful signals from a page in seconds.

<img width="961" height="376" alt="image" src="https://github.com/user-attachments/assets/b72e93f5-5b66-4002-9ac1-7d3e8742c8e1" />


Then store them as normalized records you can search, tag, compare, and reuse across investigations or research workflows.

Quick Scan is designed for “first pass” triage. It gives you immediate answers like:

* What existing selectors are on this web page?
* What links are on this page?
* What images, scripts, and embeds does it load?
* What metadata does it declare (title, description, OpenGraph, Twitter cards)?
* What identifiers, usernames, handles, or profile links appear?
* What canonical URL and page-level clues exist?

## What Quick Scan operates on

Quick Scan runs against the live pages, it helps your determine quickly if the web page is worth preserving.


## What Quick Scan produces

Quick Scan outputs a list of structured extraction records. For each record and its assigned `pluginType` will provide a set of applicable Discovery Plugins that can be used to find additional pivots, if you are doing research.


## How it works

Quick Scan uses a simple pipeline:

1. **Activate Quick Scan**
   * Either press `Alt+Q` or click the `Quick Scan` button in the Your Rapport's chrome extension icon popup. 

1. **Load HTML into a parser**

   * The extractor code loads the HTML string into a DOM-like interface (Cheerio).
2. **Select an extractor**

   * A user chooses a “Quick Scan” option (also called a filter), or Quick Scan runs a default set.
3. **Run targeted selectors**

   * Each extractor uses predictable selectors or patterns (for example `a[href]`, `img[src]`, `meta[...]`) rather than complex scraping logic.
4. **Normalize results**

   * Results get trimmed, de-duped, resolved against a base URL where needed, and converted into the common `IExtractedData` shape.
5. **Store or display**

   * Output is shown in the UI and can be downloaded or saved back (TODO) into Your Rapport’s database as extracted data tied to the source artifact. There is also an option to dive deeper by using an associated *Discovery Plugin*.

## Built-in extractor types

Quick Scan includes “pre-existing filters” that cover common preservation needs. Examples:

### Link and asset collection

* **Links**: collects `a[href]` values
* **Images**: collects `img[src]` values
* **Scripts**: collects `script[src]` values
* (often expanded to include CSS, iframes, video/audio sources, and other embedded assets)

### Metadata collection

* **Meta Tags**: collects `meta` tags (standard, OpenGraph, Twitter cards, robots directives, etc.)

  * This helps preserve page intent, preview data, canonical hints, and descriptors that often matter later.

### Site-specific extraction (where applicable)

Quick Scan can also include focused extractors for major sites (social platforms, profile pages, directory listings) that pull:

* profile URLs
* handles/usernames
* display names
* post or content IDs
* outbound links in bios or posts
* timestamps when they exist in HTML

These are written as separate extractors so they remain maintainable and do not break the generic extractors.

## Why this matters for digital preservation

Quick Scan strengthens preservation workflows by turning a pile of collected pages into a **usable library**:

* It improves **searchability** (find a name/handle/URL across many collected pages).
* It improves **repeatability** (same extraction logic across every artifact).
* It supports **triage** (quickly see what a page contains without opening it).
* It supports **downstream steps** like:

  * queuing discovery plugins based on extracted values
  * creating automation jobs from extracted URLs
  * generating structured reports from consistent fields

## Design principles and Technical Details

Quick Scan’s extractor code is written with a few key principles:

* **Fast by default**: quick selectors, minimal overhead, early exits.
* **Maintainable**: each extractor stays small and focused.
* **Deterministic**: the same input artifact yields the same output.
* **Safe**: extracts from stored content; avoids executing page scripts.
* **Extensible**: new extractors can be added without changing the core pipeline.

## Adding a new extractor

A new extractor typically requires:

* a unique `filterId` (or equivalent identifier)
* a short name + description for the UI
* an implementation function that:

  * validates inputs (html, baseUrl)
  * selects elements or patterns
  * normalizes values (dedupe, trim, absolute URLs)
  * returns `IExtractedData[]`

New extractors should stay narrow and predictable. If an extractor becomes complex, it should be split or upgraded to a more advanced workflow (for example, a discovery plugin or a dedicated analysis tool).

## Known limitations

Quick Scan is intentionally not a full crawler or a full scraping engine.

* It only sees what exists in the collected artifact.
* It may miss content that was loaded dynamically after capture, depending on how the page was collected.
* It favors reliable, general signals over fragile “one site, one layout” scraping.

## Related features

Quick Scan is commonly used alongside:

* **Deep Save** collection workflows (to collect richer artifacts)
* **Discovery Plugins** (to take extracted values and run lookups)
* **Bulk Automation** (to queue URLs discovered during scanning)
* **Reporting** (to transform extracted data into shareable outputs)

