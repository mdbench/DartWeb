# DartWeb

DartWeb is a lightweight, zero-dependency, deployable single-file web application that lets users import or clone coding projects and edit them offline directly in the browser with IndexedDB persistence.

---

![DartWeb](https://raw.githubusercontent.com/mdbench/DartWeb/master/demo.png)

---

## Key Features

* **Offline-First Persistence & Session Recovery**
  * Stores project files, folders, recent history, and snapshots locally in IndexedDB (`OfflineIDEDB`) with chunked/batched reads and writes so larger projects load smoothly without freezing the UI.
  * Automatically saves file edits on a debounce timer and writes periodic full-project snapshots.
  * Restores open tabs, active file state, theme selection (`dark` / `light`), and recent file history across reloads.
* **Project Import, Repository Cloning & ZIP Export**
  * Import local directories via folder selection or clone public **GitHub** and **GitLab** repositories (with optional branch/ref selection) when served over `http://` or `https://`.
  * Export any folder or the full workspace as a downloadable `.zip` archive built client-side with zero external dependencies.
  * Includes a bottom storage meter with quota estimation and warning indicators when usage approaches limits.
* **Syntax Highlighting, Smart Editing & Line Linter**
  * Color-codes source code, HTML tags/attributes, CSS rules/properties/values/units, and Markdown in a synchronized line overlay.
  * Supports `Tab` indentation and context-aware auto-indentation on `Enter` for HTML elements and bracketed blocks.
  * Runs a line-by-line linter that checks bracket/parenthesis/brace pairing (ignoring matches inside strings, regex literals, and comments), trailing whitespace, JSON syntax, and Markdown headings/fences, complete with hover popovers and one-click fixes.
* **Previews, Media Viewing & File Organization**
  * Provides a live split-preview pane for HTML and Markdown files, plus a view-only viewer for common image formats and PDFs.
  * Supports instant search, custom item tags with tag filtering, collapsible sidebar navigation, and right-click context menus to create, rename, tag, or delete files and folders.
* **Cloud Sync, Cronjobs & Studio-Style Plugins (Settings)**
  * **On-Click Folder Sync:** Bind local project folders to Google Drive folder IDs or Dropbox paths (via OAuth popup or access token) to sync newer cloud files when the folder is clicked in the tree.
  * **Startup Cronjobs:** Define startup and scheduled tasks (such as storage checks, lint scans, snapshots, or status notices) and run them on load or manually.
  * **Plugin Integrator:** Add custom lint keyword flags, new-file header snippets, or external plugin scripts.

## Due-Outs
- Add cell merge/split support and column/row manual resize handles

## Want to contribute?
Send me a pull request.