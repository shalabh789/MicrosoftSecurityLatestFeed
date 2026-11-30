<p align="center">
  <img src="assets/banner.png" alt="Microsoft Security Latest Feed: a weekly Microsoft security intelligence brief" width="100%">
</p>

<p align="center">
  <a href="https://shalabh789.github.io/MicrosoftSecurityLatestFeed/v3/"><b>Open the live feed →</b></a>
</p>

<p align="center">
  <img alt="Updated weekly" src="https://img.shields.io/badge/updated-every%20Tuesday-00b4d8?style=flat-square">
  <img alt="Sources" src="https://img.shields.io/badge/sources-official%20Microsoft-0b5cad?style=flat-square">
  <img alt="Built with AI agents" src="https://img.shields.io/badge/built%20with-AI%20agents%20%2B%20GitHub%20Copilot-8957e5?style=flat-square">
  <img alt="Hosted on GitHub Pages" src="https://img.shields.io/badge/hosted%20on-GitHub%20Pages-222?style=flat-square">
  <img alt="MIT licence" src="https://img.shields.io/badge/licence-MIT-555?style=flat-square">
</p>

---

## Why this exists

Keeping up with Microsoft Security is a job in itself. In one week there are Patch Tuesday CVEs, product blogs, Microsoft Learn "what's new" pages, threat research, videos, roadmap changes and retirement notices, all in different places.

**Microsoft Security Latest Feed** brings it together. Every week, AI agents read the official sources, write up what changed in plain English and publish it as a single page. A human reviews and approves each edition before it goes live.

## What you get each week

| | Section | What it tells you |
|---|---|---|
| 🧭 | **For security leaders** | A short summary of what matters this week and the key dates ahead |
| 🧩 | **Themes of the week** | The bigger stories, each explained in a short paragraph and linked to its sources |
| 🛡️ | **CVE spotlight** | The top 5 CVEs in plain English (what happened, why it matters, what to do) plus the full month's list with CVSS, severity and exploitation status |
| 🔬 | **Threat intelligence** | New research from Microsoft Threat Intelligence |
| 🆕 | **What's new** | Product updates across Sentinel, Defender XDR, Intune, Purview, Entra, Defender for Cloud, Security Copilot, Agent 365 and more, with GA and Preview status |
| 🗓️ | **Coming soon and changing soon** | Roadmap rollouts, retirements and deprecations with their dates |
| 🎬 | **Videos, blogs and posts** | The most-watched Microsoft Security videos, new blog posts and notable posts from official accounts |

Every item links back to its original source.

## A look inside

<p align="center">
  <img src="assets/preview-overview.png" alt="Overview: key dates and this week's numbers" width="100%">
</p>

<table>
  <tr>
    <td width="50%" valign="top"><img src="assets/preview-cves.png" alt="CVE tracker with the top 5 spotlight"></td>
    <td width="50%" valign="top"><img src="assets/preview-whats-new.png" alt="What's new, grouped by product"></td>
  </tr>
  <tr>
    <td align="center"><sub>CVE tracker and top 5 spotlight</sub></td>
    <td align="center"><sub>What's new, grouped by product</sub></td>
  </tr>
</table>

<details>
<summary><b>See a CVE spotlight opened up</b></summary>
<br>
<p align="center"><img src="assets/preview-cve-detail.png" alt="CVE spotlight detail: story, why it is important, what to do" width="80%"></p>
</details>

## How it works

```
   OFFICIAL MICROSOFT SOURCES
   MSRC · Threat Intelligence · Microsoft Learn · Product blogs
   Tech Community · YouTube · X · Roadmap  (+ community signals)
                │
                │  every Tuesday
                ▼
   ┌──────────────────────────┐        ┌──────────────────────────┐
   │  Research agent          │        │  Validation agent        │
   │  collects, de-duplicates │ ─────> │  checks the week against │
   │  and writes the week up  │        │  the data rules          │
   └──────────────────────────┘        └─────────────┬────────────┘
                                                     │
                                                     ▼
                                       ┌──────────────────────────┐
                                       │  Human review            │
                                       │  approves the edition    │
                                       └─────────────┬────────────┘
                                                     │
                                                     ▼
   ┌──────────────────────────┐        ┌──────────────────────────┐
   │  Live feed               │        │  Weekly data + write-up  │
   │  GitHub Pages            │ <───── │  published as a release  │
   └──────────────────────────┘        └──────────────────────────┘
                ▲
                │  only when the page itself changes
   ┌──────────────────────────┐
   │  GitHub Copilot          │
   │  builds and updates UI   │
   └──────────────────────────┘
```

- **AI does the heavy lifting.** Agents built on Grok do the weekly research, and GitHub Copilot writes the page code.
- **A human stays in the loop.** Nothing is published until the week has been reviewed and approved.
- **Official sources only.** Content comes from Microsoft's own channels, and community discussion is clearly labelled as such.

## What's in this repo

| Path | Contents |
|---|---|
| `docs/` | The static site served by GitHub Pages (plain HTML, CSS and JavaScript, no framework) |
| `data/` | One JSON file per week, plus `index.json` listing every edition |
| `research/` | The weekly write-up in Markdown, with its screenshots |

Each edition is also published as a [GitHub Release](https://github.com/shalabh789/MicrosoftSecurityLatestFeed/releases), with a summary of what was collected that week.

## Using the data

The weekly data is open JSON, so you can build on it. Start from the index:

```
https://raw.githubusercontent.com/shalabh789/MicrosoftSecurityLatestFeed/main/data/index.json
```

It lists each week with its date range and item counts, and points to that week's file in `data/`. Each item carries a `type` (cve, learn, blog, video, threat, roadmap and so on), `title`, `url`, `date`, `product` and a plain-English `summary`. CVE items also include `severity`, `cvss` and `exploited`.

## Feedback

Spotted something wrong, or want a source or section added? [Open an issue](https://github.com/shalabh789/MicrosoftSecurityLatestFeed/issues/new) or reach out on [LinkedIn](https://www.linkedin.com/in/shalabhpr/).

## Disclaimer

This is a personal project and is not an official Microsoft product or publication. It summarises publicly available information, and summaries are written by AI and reviewed by a human. Always check the linked source before acting on anything here, especially CVE details and dates.

---

<p align="center">
  Built by <a href="https://www.linkedin.com/in/shalabhpr/"><b>Shalabh</b></a> · Licensed under <a href="LICENSE">MIT</a>
</p>
