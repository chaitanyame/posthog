# MetricHive

> Open-Source Product Analytics · Self-hosted, privacy-first, zero vendor lock-in

![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)
![Platform: Web](https://img.shields.io/badge/platform-web-4FC08D.svg)
![Static: single-file](https://img.shields.io/badge/landing%20page-single--file-blue.svg)

**MetricHive** is an open-source product analytics platform that gives teams full ownership of their data. Track user behavior, measure feature adoption, and visualize product metrics — self-hosted or cloud, with no vendor lock-in.

This repository is the **marketing + landing page** for the MetricHive product, plus the asset-fetching pipeline that supplies the page's visuals.

## 📊 Features

- **Event Tracking** — Auto-capture and custom event tracking with a lightweight SDK
- **Funnels & Flows** — Visual funnel builder and user journey analysis
- **Cohort Analysis** — Retention, churn, and engagement cohorts out of the box
- **Feature Flags** — Built-in feature flagging with A/B experiment support
- **Dashboards** — Customizable dashboards with drag-and-drop widgets
- **SQL Access** — Direct SQL query access to your raw event data
- **Privacy-First** — GDPR-compliant, data never leaves your infrastructure

## 🛠 Tech Stack

- **Backend:** Go, ClickHouse (analytics DB), PostgreSQL
- **Frontend:** React, TypeScript, D3.js
- **SDKs:** JavaScript, Python, Ruby, Go, iOS, Android
- **Infra:** Docker, Kubernetes, Helm charts

## 📦 Getting Started

```bash
# Clone the repository
git clone https://github.com/chaitanyame/metrichive-landing-page-designmd.git
cd metrichive-landing-page-designmd

# Open the landing page
open index.html
```

No build step, no dependencies — the landing page is a single self-contained `index.html`.

## 🖼 Asset Pipeline (`fetch_images.py`)

The page's imagery is pulled from **Wikimedia Commons** using only the Python standard library (no third-party packages). The script searches a set of hard-coded analytics/data-visualization topics and prints the direct thumbnail URLs for embedding into the HTML.

```bash
# Fetch fresh CC-licensed analytics imagery (list of image URLs to stdout)
python3 fetch_images.py
```

**How it works**

1. For each query (e.g. `analytics dashboard chart`, `funnel chart conversion`), it searches the Commons `File:` namespace via the MediaWiki API.
2. It requests an 800 px-wide thumbnail URL for each hit (`iiurlwidth=800`).
3. It prints the usable `https://` URLs — drop them into `index.html` `src` attributes.

Useful when you want to regenerate or rotate the landing-page images without hand-hunting for licenses.

## 📁 Project Structure

```
├── index.html          # Single-file landing page (self-contained, no deps)
├── fetch_images.py     # Stdlib-only Wikimedia Commons image fetcher
└── README.md
```

## 📄 License

MIT © Chaitanya Mehandru

---

*Landing page design for the MetricHive analytics platform.*