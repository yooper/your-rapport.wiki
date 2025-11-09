# Your Rapport — Search Dashboard Onboarding

This guide gets you productive on the **Search Dashboard** in a few minutes. It explains what you’re seeing, how to run precise searches, and how to review/export results. Image slots (below) show recommended widths so screenshots render crisply on GitHub Wiki.

---

## 1) Open the Search Dashboard

* From any tab: press **Ctrl + Shift + X** to open the Your Rapport dashboard.
* Or click the extension and select "Dashboard"

**Pin the extension for quick access if desired**

<img width="320" alt="click on the extension pin to see this menu" src="https://github.com/user-attachments/assets/e3afd44f-d0f7-4dfb-a81d-83b1c60b07ec" />

---

## 2) Interface tour

Use this annotated layout as a reference.

### TOP RIGHT FEATURES AND FUNCTIONS (NO RAPPORTS SELECTED)
* **A -- Global search bar:** Type any word/phrase; results update after 3 letters have been typed. Type a natural phrase (e.g., `"bike for sale"`) to match text extracted from screenshots and deep saves.
* **B -- Exporting or Download the entire collection:** Download the entirety of your collection into a JSON file. This file can grow to several gigabytes in size depending upon your collection size. We recommend filtering prior to exporting your collection. Filtering is available when selecting individual rapport records
* **C -- Columns:** Show which columns you want visible.
* **D -- Filters**: Limit by **Tags**, **Selectors**, **Domains**. This helps you break down and search for relevant and important information quicker. 
* **E -- Importing or Uploading:** a new collection can be added using Your Rapports. 


### TOP RIGHT FEATURES AND FUNCTIONS (RAPPORTS SELECTED)
* **A -- Merge Screenshots:** This feature lets you merge multiple screenshots into a single images. The order is the determined by in which the item was checked in the UI. 
* **B -- Delete:** Delete a rapport from your local installation. If you use Discovery Plugins to back your data up, you will need a plugin that removes this rapport from your remote backup. 
* **C -- Exporting or Download:** Download part of your collection into a JSON file. 

<img width="1000" alt="options when rapports are selected" src="https://github.com/user-attachments/assets/8496e556-98ff-4503-a2fb-0494a7b33f4b" />




### A SINGLE RAPPORT ROW

* **C — Selector chips**: Click a keyword/selector to filter to items that contain it.
* **D — Results grid**: Title, timestamp, source URL, and artifact badges.
* **E — Preview panel**: Hover or open a record to view image/MHTML previews.
* **F — Batch actions**: Export JSON, print, tag, or delete selected.


**Screenshot (annotated):**

```html
<p><img src="PUT-URL-OF-SEARCH-DASHBOARD-ANNOTATED" width="1000" alt="Search Dashboard — Key Areas"></p>
```

---

## 3) Quick search patterns

### A) Keyword search

Type a natural phrase (e.g., `"bike for sale"`) to match text extracted from screenshots and deep saves.

**Screenshot (query in place):**

```html
<p><img src="PUT-URL-OF-SEARCH-KEYWORD-EXAMPLE" width="900" alt="Keyword search example"></p>
```

### B) Filter by tag(s)

Use the Tag filter to narrow to a case or topic. Useful for separating workstreams.

**Screenshot (tag filter open):**

```html
<p><img src="PUT-URL-OF-TAG-FILTER" width="900" alt="Filter by tags"></p>
```

### C) Use selectors (emails, phones, usernames, etc.)

Click a selector chip or type into the selector field to show records that contain that pattern.

**Screenshot (selector filter):**

```html
<p><img src="PUT-URL-OF-SELECTOR-FILTER" width="900" alt="Filter by selector"></p>
```

### D) Date range & artifact type

For time‑boxed research, constrain the date window and pick artifacts (Screenshots vs Deep Copy/MHTML).

**Screenshot (date & type filters):**

```html
<p><img src="PUT-URL-OF-DATE-AND-TYPE-FILTERS" width="900" alt="Date range and artifact type filters"></p>
```

---

## 4) Reviewing a record

Click any row to open the **Record Detail** view.

* **Artifacts**: View single or multi‑screenshot captures; open the **Deep Copy (MHTML)** if available.
* **Source metadata**: URL, timestamps, hash, and system info for integrity checks.
* **Tags & notes**: Add tags or a short note that explains context.

**Screenshot (record detail):**

```html
<p><img src="PUT-URL-OF-RECORD-DETAIL" width="1000" alt="Record detail with artifacts and metadata"></p>
```

---

## 5) Exporting & printing

Select one or many results and use **Export JSON** to share a portable evidence bundle. Use **Print** to generate a quick PDF that includes the screenshot and key metadata.

**Screenshot (batch actions):**

```html
<p><img src="PUT-URL-OF-BATCH-ACTIONS" width="900" alt="Batch actions: export, print, tag, delete"></p>
```

---

## 6) Pro tips for precision

* **Search → Filter → Verify**: Start broad, then apply tag/date/selector filters, and open the record to confirm.
* **Name & tag immediately**: During review, add tags/notes so future searches are effortless.
* **Pair layout + source**: Keep both **Screenshots** (visual context) and **Deep Copy/MHTML** (text/source) for defensibility.
* **Retina‑ready screenshots**: Export images at ~2× the embed width (e.g., export 2000px, embed width 1000).

---

## 7) Troubleshooting

* **I don’t see expected results**: Try a simpler term; remove filters; confirm the text exists in the artifact (some images may have limited OCR on very low‑contrast text).
* **Images look blurry**: Re‑capture at a larger browser window, or export the screenshots at **~2000px** width before embedding.
* **Distortion on the wiki**: Ensure the HTML sets only `width` (no fixed `height`).

---

## Copy‑paste image helper

Use this snippet for every image you add to the wiki:

```html
<p><img src="PUT-IMAGE-URL" width="1000" alt="Describe what the image shows"></p>
```

Change `width` to **900** for dialogs or **320** for tall, narrow context menus.
