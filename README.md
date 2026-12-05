<div align="center">

<!-- three.js-inspired README hero — pure GitHub-safe HTML/CSS/SVG -->

<img src="https://capsule-render.vercel.app/api?type=waving&height=250&text=NOTEBOOK%20FOR%20HACKERS&fontSize=48&fontAlignY=38&fontColor=ffffff&desc=LOCAL%20NOTES%20FOR%20AUTHORIZED%20SECURITY%20WORK&descSize=18&descAlignY=58&animation=twinkling&color=0:09090b,50:111827,100:064e3b" width="100%" alt="Notebook for Hackers" />

[![License](https://img.shields.io/badge/license-not%20specified-111827?style=for-the-badge&logo=github&logoColor=white)](.)
[![Platform](https://img.shields.io/badge/platform-browser-065f46?style=for-the-badge&logo=html5&logoColor=white)](.)
[![Storage](https://img.shields.io/badge/storage-localStorage-1d4ed8?style=for-the-badge&logo=googlechrome&logoColor=white)](.)
[![Dependencies](https://img.shields.io/badge/dependencies-zero-8b5cf6?style=for-the-badge&logo=javascript&logoColor=white)](.)

</div>

## <img src="https://media.giphy.com/media/v1.Y2lkPTc5MGI3NjExOHd3cmYycnpzdDMzNzB6cG1lYmt5cGJ1aGJ6Ymd6MHl5cmEwcyZlcD12MV9naWZfYnJvdy8&rid=giphy.gif" width="28"> // The Notebook

> A lightweight, browser-based notebook for organizing notes from authorized penetration tests, red-team engagements, vulnerability research, and security assessments.

<table>
<tr>
<td width="50%" valign="top">

### 01 — Private by design

Your pages, metadata, active page, and theme stay in browser `localStorage`. There is no account system, backend, database, or cloud sync.

</td>
<td width="50%" valign="top">

### 02 — Portable by default

Export the complete notebook as JSON, import an existing backup, or download a single page as plain text.

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 03 — Zero build step

The supplied implementation is a self-contained HTML application with inline CSS and vanilla JavaScript.

</td>
<td width="50%" valign="top">

### 04 — Flexible workspace

Create, rename, duplicate, and delete pages. Search across titles and body text, and switch between light and dark themes.

</td>
</tr>
</table>

---

<div align="center">

## <span style="color:#10b981">◆</span> Quick Start

</div>

```bash
# Clone the repository
git clone https://github.com/AhsanFarazkhan/Notebook-For-Hackers.git
cd Notebook-For-Hackers

# Open README-ready source or the standalone application when present
open notebook.html        # macOS
xdg-open notebook.html    # Linux
start notebook.html       # Windows
```

> [!NOTE]
> No package installation, development server, database, API key, or build command is required for a standalone HTML build.

```mermaid
flowchart LR
    A[Open notebook.html] --> B[Browser UI]
    B --> C[Edit page]
    C --> D[localStorage]
    D --> E[JSON backup]
    D --> F[Plain-text export]
```

---

<div align="center">

## <span style="color:#10b981">◆</span> Core Operations

</div>

| Action | Control |
|:---|:---|
| **Create a page** | Select **New page** |
| **Edit a page** | Select it from the sidebar, then edit heading or text |
| **Find notes** | Type in **Search your notes** |
| **Duplicate a page** | Use the duplicate-page control |
| **Download a page** | Use the download control to save `.txt` |
| **Delete a page** | Use delete and confirm the action |
| **Back up** | Select **Export notebook** |
| **Restore** | Select **Import notebook** and choose a JSON backup |
| **Change appearance** | Switch between light and dark themes |

### Keyboard

| Shortcut | Action |
|:---|:---|
| `Ctrl + Alt + N` / `Cmd + Option + N` | Create a page |
| `Ctrl + Alt + F` / `Cmd + Option + F` | Focus note search |

---

## // Suitable Workflows

- Engagement scope, rules of engagement, and approved test windows
- Asset and endpoint observations
- Web application and API testing notes
- Authentication and authorization observations
- Vulnerability reproduction steps and impact analysis
- Evidence references and timestamps
- Remediation suggestions and retest results
- Research hypotheses and follow-up tasks

> [!IMPORTANT]
> This application does not discover assets, run tests, validate vulnerabilities, capture evidence, or generate formal assessment reports. It is a manual notebook only.

---

## // Data & Privacy

<table>
<tr>
<td>

**Local storage**  
Pages and settings are associated with the browser origin.

</td>
<td>

**No encryption**  
Browser storage is not an encrypted vault.

</td>
<td>

**Backups matter**  
Export regularly and protect backup files.

</td>
</tr>
</table>

Local storage is tied to the site origin. Clearing site data, losing browser storage, removing a browser profile, or changing origins can make data unavailable. Anyone with access to the browser profile or an injected script may access stored notes.

> [!WARNING]
> Do not store passwords, API keys, private keys, session cookies, access tokens, personal data, or restricted evidence unless your engagement explicitly permits that storage and your organization's rules allow it.

---

<div align="center">

## <span style="color:#10b981">◆</span> Technical Profile

</div>

```text
FRONTEND     HTML + CSS + Vanilla JavaScript
PERSISTENCE  Browser localStorage
BACKUP       JSON export / import
EXPORT       Plain-text page download
DEPENDENCIES None
BACKEND      None
BUILD        None
SYNC         None
```

### Repository contents

```text
.
├── README.md        # Project documentation
└── notebook.html    # Standalone application — expected entry point
```

> [!CAUTION]
> `notebook.html` is documented by this project but was not present in the repository at the time this README was generated.

---

<div align="center">

## <span style="color:#10b981">◆</span> Operational Boundaries

</div>

- No authentication or access control
- No encryption layer
- No cloud synchronization or server storage
- No markdown renderer or rich-text editor
- No attachments or evidence capture
- No vulnerability scanning or payload execution
- No automated reporting or retest workflow
- No scheduled backups or recovery service

---

## // Responsible Use

Use this tool only for lawful security research and assessments that you own or are explicitly authorized to perform. Follow the engagement scope, rules of engagement, disclosure requirements, and data-retention policies.

- Keep scope and authorization separate and clear
- Do not store credentials or secrets
- Sanitize exports before sharing them
- Back up sensitive records in approved protected storage

## // License

No license is currently specified in the repository. Add a `LICENSE` file before assuming reuse, modification, or redistribution rights are granted.

<div align="center">

### `ACCESS GRANTED` · `LOCAL FIRST` · `AUTHORIZED ONLY`

<img src="https://capsule-render.vercel.app/api?type=waving&height=120&section=footer&text=NOTEBOOK%20FOR%20HACKERS&fontSize=24&fontColor=a7f3d0&animation=twinkling&color=0:064e3b,50:111827,100:09090b" width="100%" alt="Notebook footer" />

</div>
