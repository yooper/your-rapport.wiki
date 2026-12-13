---
## 0.32.0 - Unreleased
* (experimental) Add case management including selecting an active case for captures.
* (experimental) Add "Capture All" for comments and replies across Facebook, YouTube, Reddit, TikTok, X, Instagram, LinkedIn, Telegram, and Discord.
* (experimental) Expand comment threads and handle scrolling within nested or modal containers.
* Add a Job Queue view for monitoring automation jobs.
* Stop active capture when a shortcut is pressed or the extension popup opens.

---
## 0.31.0 - Unreleased
* fixes quick scan not working

## 0.30.0 - 2026-03-12
* improved integration within "who am i" chrome extension

## 0.29.0 - 2026-03-08
* significantly improved bulk and scheduled automation algorithms

## 0.28.0 - 2026-03-08
* working on fixing multiple saves

## 0.27.0 - 2026-03-02
* remove excessive setIcon calls

* pageinfo scripting works

* automation blocked pages now get a tag

* adding more debug and error handling

* fix spinner color

* add remote debug support to content script logging

* bulk automation shows reason for failure

* add logic to auto refresh bulk automation page

* fix user log out error

* added deep-save tag automatically to captures


## 0.26.0 - 2026-02-16
* Add multiple tags to multiple records on the dashboard page
* Making UI colors consistent

## 0.24.0 - 2026-02-04
* Removed Editor tooling 

## 0.23.0 — 2026-01-25
* Re-worked scheduling algorithm

## 0.22.0 — 2026-01-16
* Improved scheduled automations algorithm
* Add Change Detection algorithms:
  * Detect Image Change
  * Detect Selectors Change / Appear
  * Detect Text Change
* Added context menu item for monitoring user specified links
* Added integration call for Who Am I to setup monitoring
* multiple file uploads supported when authenticated
* partial fix for bulk automation failing
* fixed issue with restarting automated job
* Converted mhtml to html to improve viewability of artifacts
* mhtml to html on the fly added
* fixing render issues 
* added hash to attachment data structure
* removed unused file
* removed more dead code
* fixed deep save issue when using the context menu
* working on improving badge updates
* add timestamp to debug statement
* timestamp the last time the scheduled automation ran


## 0.20.0 — 2026-01-12
* Scheduled Automations using a crontab syntax now available

## 0.19.0 — 2026-01-05
* Alt+Q now opens the side panel with a variety of metrics pulled from the page
* initial data extraction algorithms functioning
* more improvements to data extraction
* close side panel when collecting data
* sync icon reflects when sync is on
* fixed issue with non-urls opening in side panel
* queuing the url works in the slide panel
* create new tab works
* working on refactor of data attributes with mustache and discovery plugins
* added more static field mappings for discovery plugins
* fixing bug with event type in discovery plugins
* update event handling code
* automations now support deep save

## 0.17.0 — 2025-12-30
* Fixed duplicating data bug
* Added Pro Feature - Sync to Local Vault
* Improved MHTML algorithm
* Fixed bug when importing a single record
* Improved Discovery Plugin sync algorithm


## 0.16.0 — 2025-12-16
* User subscription and authentication work
* Removed manually installing packages and now auto install packages
* Rapports are now stored in indexeddb
* Fixed numerous bugs
* Text search works smoothly at +1,200 auto collects
* Fixed bug with persisting configuration values
* Introduced cache mechanism for installing packages
* There are over +140 packages that are installed for improving search space
* Fixed bug with reloading the rapports on the search page
* A new option for outputting collected rapports / text data in a format that is easy for AI systems to process is available 

## 0.15.2 — 2025-12-13
* Remapped Short Cut keys to the following:
  * Alt+S collects a single screenshot and deep copy which is an mhtml file
  * Alt+A autoscroll and collect multiple screenshots, or stop the autoscroll.
  * Alt+X opens up the dashboard where you can search, print, share, or delete your collection.
  * Alt+Q quick scan the web page for selectors and show the counts on the extension pin.


## 0.15.1 — 2025-11-24

* **Discovery Plugin** you can now create, edit, and share discovery plugins
* **Discovery Plugin** now supports background, foreground runners and utilizing API keys
* **Automation** was rebuilt using a scheduler vs previous event driven architecture. It is now more robust.
* **Quick Scan** fixed bug with quick scan that looks at the current page for selectors.
* **Improved Search Engine** implemented a better tokenization algorithm for searching through the screenshots.
* **Improved Integration** improved integration with "Who Am I" chrome extension for doing user name enumeration.

## 0.14.0 — 2025-10-10

* **Image merging** for combining multiple screenshots into a single, continuous image. 

## 0.13.0 — 2025-10-08

* **Automation debugging** improvements (added API page; single-automation returns; release-ready fixes). 

## 0.12.0 — 2025-10-06

* **Single image collect**: quick one-shot capture flow added. 

## 0.11.0 — 2025-10-04

* **MHTML (deep copy) capture**: save an MHTML alongside screenshots.
* Delete MHTML artifact when a record is removed.
* UI improvements; proxy URL/link detection; search fix on deep save; temporarily disabled “find selector” hotkeys; ongoing bulk-automation fixes. 

## 0.10.0 — 2025-09-23

* **TypeScript conversion** (core port + tagging confirmed working). 

## 0.9.0 — 2025-07-24

* **Improved search performance.**
* **“Last Collected”** time now shows in the extension pop-up. 

## 0.8.0 — 2025-07-08

* **Bulk automation robustness** improvements and better handling of unavailable sites.

### Earlier patch releases (for completeness)

* **0.7.2 — 2025-06-07**
  Small fixes: package list visibility, “built-with” domain lookup; 
* **0.7.1 — 2025-06-02**
  Added more domain plugins; raised automation limit to **100 screenshots per automation**. 
* **0.7.0 — 2025-05-31**
  Bulk & single-collect automation working; autoscroll restored; many bug fixes and UI cleanups. [1])

---
