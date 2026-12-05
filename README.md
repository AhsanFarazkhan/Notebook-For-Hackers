# Notebook — A Local Workspace for Security Research

A lightweight, browser-based notebook for organizing notes during **authorized penetration tests, red-team engagements, vulnerability research, and security assessments**.

Notebook keeps work in separate pages so you can record observations, testing notes, reproduction steps, and remediation ideas without needing an account or a backend service. It runs as a standalone HTML file and stores its data in the browser on the device where it is opened.

> **Important:** Notebook is a general-purpose note-taking tool. It is not a penetration-testing scanner, exploitation framework, evidence-management platform, or secure vault. Use it only for information you are authorized to collect and store.

## Features

- **Separate pages:** Create, rename, duplicate, and delete notebook pages.
- **Search:** Search page titles and note content from the sidebar.
- **Automatic local saving:** Changes are saved to the browser's `localStorage`.
- **Light and dark themes:** Switch between the two themes; the selected theme is saved locally.
- **Notebook backup:** Export all pages and notebook settings as a JSON file.
- **Import backups:** Import pages from a JSON backup. Imported pages are added to the existing notebook rather than replacing existing pages.
- **Download individual notes:** Save the current page as a plain-text (`.txt`) file.
- **Writing statistics:** See the current page's word and character counts.
- **Responsive layout:** Use the notebook on desktop and smaller screens.
- **No build step:** The app is a self-contained HTML file with inline CSS and JavaScript.

## Suitable security-workflow uses

You can use pages to organize notes for activities such as:

- Engagement scope, rules of engagement, and approved test windows.
- Asset and endpoint observations.
- Web application and API testing notes.
- Authentication and authorization test observations.
- Vulnerability reproduction steps and impact analysis.
- Evidence references and timestamps.
- Remediation suggestions and retest results.
- Research notes, hypotheses, and follow-up tasks.

These are suggested ways to organize your notes; the app does not automatically discover assets, run tests, validate vulnerabilities, capture evidence, or generate formal assessment reports.

## Getting started

### Option 1: Run locally

1. Download or clone this repository.
2. Open `notebook.html` in a modern browser.
3. Select **New page** to create a note.
4. Enter a page heading and write in the editor. Changes are saved locally by the browser.

No package installation, development server, database, or API key is required for the supplied standalone app.

### Option 2: Host as a static site

You can publish the HTML file using a static web host, such as GitHub Pages or another static-hosting provider:

1. Add `notebook.html` to the repository.
2. Configure the host to publish the directory containing the file.
3. Open the published HTML file in your browser.

Use HTTPS when hosting it. Browser storage is associated with the site's origin, so notes saved on one origin are not automatically available on another origin or on another device.

## Using the notebook

| Action | How |
|---|---|
| Create a page | Select **New page** in the sidebar. |
| Edit a page | Select it from the sidebar, then edit its heading or text. |
| Find notes | Type in **Search your notes**. Search checks both titles and body text. |
| Duplicate a page | Use the duplicate-page control in the top bar. |
| Download a page | Use the download control in the top bar to save the current page as `.txt`. |
| Delete a page | Use the delete control and confirm the deletion. |
| Back up the notebook | Select **Export notebook** to download a JSON backup. |
| Import a backup | Select **Import notebook** and choose a previously exported JSON file. Existing pages are kept. |
| Change appearance | Use the theme control in the sidebar to switch between light and dark mode. |

### Keyboard shortcuts

- `Ctrl + Alt + N` (Windows/Linux) or `Cmd + Option + N` (macOS): create a new page.
- `Ctrl + Alt + F` (Windows/Linux) or `Cmd + Option + F` (macOS): focus the note search field.

## Data storage and privacy

Notebook is client-side in the supplied implementation:

- Page content, page metadata, the active page, and the selected theme are stored in the browser's `localStorage` under the key `personal-notebook-v1`.
- The app does not include a server-side database, account system, or synchronization service.
- Export creates a JSON backup of the notebook. Individual page downloads are plain-text files.
- Import validates that each imported page has string `title` and `text` fields, then adds those pages to the current notebook.

**Local storage is not the same as encrypted storage.** Anyone with access to the browser profile or an appropriate script running in the same site context may be able to access locally stored notes. Browser data can also be lost when site data is cleared, storage is unavailable, or the browser profile is removed. Export backups regularly and keep them in an appropriately protected location.

### Operational security guidance

For red-team and pentest work:

- Do not store passwords, API keys, private keys, session cookies, access tokens, or other secrets in the notebook.
- Do not enter client-sensitive data, personal data, or restricted evidence unless the engagement explicitly permits this storage method and your organization's data-handling rules allow it.
- Keep scope, authorization, and rules of engagement separate and clear; notes do not grant permission to test a system.
- Sanitize exported backups before sharing them. JSON and text exports may contain the full contents of your notes.
- Use an approved encrypted storage location for sensitive engagement records and evidence.

## Technical details

- **Frontend:** HTML, CSS, and vanilla JavaScript.
- **Persistence:** Browser `localStorage`.
- **Dependencies:** None in the supplied HTML file.
- **Backend:** None.
- **Data format:** JSON for notebook backups; plain text for individual page downloads.

## Current limitations

- No user authentication, access control, or multi-user collaboration.
- No encryption layer for notes or exported backups.
- No cloud synchronization or server-side storage.
- No markdown renderer, rich-text editor, attachments, or built-in evidence capture.
- No vulnerability scanning, proxy integration, payload execution, or automated report generation.
- No automatic backup scheduling or recovery service.

## Repository contents

```text
.
├── notebook.html   # Standalone notebook application
└── README.md       # Project documentation
```

## Responsible use

Use this tool for lawful security research and assessments that you own or are explicitly authorized to perform. Follow the applicable scope, rules of engagement, disclosure requirements, and data-retention policies. Do not use notes or findings collected outside your authorization.

## License

No license is specified in the supplied project. Add a `LICENSE` file before allowing others to reuse, modify, or redistribute the project. Until then, do not assume that the repository grants a particular open-source license.
