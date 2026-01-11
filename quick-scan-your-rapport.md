# Quick Scan (Alt+Q)

## Purpose

**Quick Scan** is Your Rapport’s lightweight data extraction system. It turns the live web page into **structured, searchable, discoverable data** by extracting out selectors, urls, links, images, and script tags. Quick Scan helps you pull out the most useful signals and clustered data from a web page immediately.

<img width="961" height="376" alt="image" src="https://github.com/user-attachments/assets/b72e93f5-5b66-4002-9ac1-7d3e8742c8e1" />

Quick Scan is designed for “first pass” triage. It gives you immediate answers like:

* What existing selectors are on this web page?
* What links are on this page?
* What images, scripts, and embeds does it load?
* What identifiers, usernames, handles, or profile links appear?
* What canonical URL and page-level clues exist?


## What Quick Scan produces

Quick Scan outputs a list of structured extraction records. For each record and its assigned `pluginType` this will provide a set of applicable Discovery Plugins that can be used to find additional pivots and selectors.


## How it works

Quick Scan uses a simple pipeline:

1. **Activate Quick Scan**
   * Either press `Alt+Q` or click the `Quick Scan` button in the Your Rapport's chrome extension icon popup. 

2. **Select an extractor**
   * There is a default set of extractors already set up to utilize for data identification and extraction.
   * Each extractor uses predictable selectors or patterns (for example `a[href]`, `img[src]`, `meta[...]`) rather than complex scraping logic.
4. **Normalize results**
   * Results get trimmed, de-duped, resolved against a base URL where needed, and converted into the common data object schema.
5. **Store or display**
   * Output is shown in the UI and can be downloaded or saved back (TODO) into Your Rapport’s database as extracted data tied to the source artifact.
   * There is the option to dive deeper by using an associated *Discovery Plugin*.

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
