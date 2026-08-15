# uTPro SEO Audit for Umbraco

Site-wide SEO & content audit for **Umbraco 16, 17 and 18**. Crawls every Content and Media URL, checks for broken links/images/resources, and audits each page — producing a **composite SEO score**, a **health score**, prioritised **issues**, per-page details and **CSV export**, all in a dedicated backoffice section.

[![NuGet](https://img.shields.io/nuget/v/uTPro.Feature.SEOAudit.svg)](https://www.nuget.org/packages/uTPro.Feature.SEOAudit)
[![NuGet Downloads](https://img.shields.io/nuget/dt/uTPro.Feature.SEOAudit.svg)](https://www.nuget.org/packages/uTPro.Feature.SEOAudit)
[![Umbraco Marketplace](https://img.shields.io/badge/Umbraco-Marketplace-blue)](https://marketplace.umbraco.com/package/utpro.feature.seoaudit)
[![Umbraco 16+](https://img.shields.io/badge/Umbraco-16%2B-3544B1)](https://umbraco.com)
[![License: Free (proprietary)](https://img.shields.io/badge/License-Free%20(proprietary)-green.svg)](LICENSE.txt)

![uTPro SEO Audit — Site Audit view](https://raw.githubusercontent.com/T4VN/uTPro.Feature.SEOAudit/refs/heads/main/Images/Screenshots/SiteScan.png)

---

## Features

- **Site Audit** dashboard — full site crawl, health score, SEO score, issues, CSV export
- **Error URLs** dashboard — standing list of failing URLs with re-scan
- **Per-node SEO Audit tab** — auto-scans on open, warns on issues
- Broken links, images & resources detection
- Orphaned pages and duplicate content detection
- Incremental scans, respects `robots.txt`, sitemap discovery
- Core Web Vitals (optional, via Google PageSpeed Insights)
- Extensible issue checks via `IUrlScanIssue`

---

## Quick Start

```bash
dotnet add package uTPro.Feature.SEOAudit
```

| Umbraco | .NET | Target |
|---|---|---|
| 16 | .NET 9 | `net9.0` |
| 17 & 18 | .NET 10 | `net10.0` |

---

## Configuration

Under `uTPro:Feature:SEOAudit` in `appsettings.json` (all keys optional):

| Key | Default | Description |
|-----|---------|-------------|
| `Enabled` | `true` | Master switch |
| `Period` | `24:00:00` | How often the audit runs |
| `MaxConcurrency` | `4` | Concurrent fetches (1–20) |
| `UseIncrementalScan` | `true` | Skip unchanged pages |
| `CollectCoreWebVitals` | `false` | PageSpeed Insights (requires API key) |

---

## 📖 Full Documentation

**[docs.utpro.dev/uTPro.Feature.SEOAudit](https://docs.utpro.dev/uTPro.Feature.SEOAudit/)**

---

## License

Free to use (including commercially) under a proprietary [End User License Agreement](LICENSE.txt).

---

> 📦 [NuGet](https://www.nuget.org/packages/uTPro.Feature.SEOAudit) · [GitHub](https://github.com/T4VN/uTPro.Feature.SEOAudit) · [Umbraco Marketplace](https://marketplace.umbraco.com/package/utpro.feature.seoaudit)
