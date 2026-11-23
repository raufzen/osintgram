<div align="center">

![Osintgram Banner](assets/banner.svg)

# Osintgram 🔎📸

> **The Definitive Instagram OSINT & Reconnaissance Analysis Suite**

[![version](https://img.shields.io/badge/version-2.0-green.svg)](doc/CHANGELOG.md)
[![GPLv3](https://img.shields.io/badge/license-GPLv3-blue.svg)](LICENSE)
[![Python3](https://img.shields.io/badge/python-3.10%2B-red.svg)](https://www.python.org/)
[![tests](https://github.com/raufzen/osintgram/actions/workflows/tests.yml/badge.svg)](https://github.com/raufzen/osintgram/actions/workflows/tests.yml)
[![local-first](https://img.shields.io/badge/runs-100%25%20locally-8b5cf6.svg)](#quick-start)

Curated and maintained by **[Rauf Zen](https://github.com/raufzen)**.

</div>

---

**Point it at an Instagram account and discover actionable intelligence.** Osintgram collects, cross-references, and visualizes everything a public profile reveals — followers, captions, hashtags, geotagged locations, posting habits, and public contact details — within a clean, local web UI running directly on your machine.

Ask in plain language and a **local AI model** (via Ollama or LM Studio) determines which lookups to execute. Or switch to **Base mode** to manually choose from 29 distinct reconnaissance tools with no AI required.

<p align="center">
<img src=".img/web-app.png" width="900" alt="The Osintgram web interface: request form with limits and cost, written answer, and numbered result exhibits with profile details and hashtags">
</p>

---

## ⚡ Key Highlights

- **Natural Language Intelligence**: Ask *"How many followers do they have and which hashtags do they use most?"* and local AI executes the corresponding queries, returning structured analysis alongside raw data.
- **100% Local & Privacy-First**: Runs locally on `127.0.0.1`. The AI operates via local models ([Ollama](https://ollama.com) / [LM Studio](https://lmstudio.ai)) — zero external API keys required for AI, and no prompt data ever leaves your device.
- **Predictive Cost & Quota Management**: Upfront pricing estimations for lookups, remaining credit trackers, and server-side query caching to ensure you never pay twice for the same lookup.
- **Rich Interactive Visualizations**: Filterable post thumbnail grids, geotagged map coordinates, weekly & hourly posting heatmaps, and side-by-side account comparisons.
- **Standalone Dossier Reports**: Export complete investigations into self-contained HTML dossiers that open in any browser without needing an active server.

---

## 🎯 Dual Operation Modes

<p align="center">
<img src=".img/web-commands.png" width="860" alt="Base mode: 28 commands grouped by colour and collapsible with search box and run sheet">
</p>

* **AI mode**: Describe your intelligence objective in natural language. A local model analyzes the prompt, coordinates reconnaissance commands, and synthesizes findings.
* **Base mode**: 29 standalone reconnaissance commands categorized into intuitive groups. Filter, configure limits, and execute sequentially.

---

## 🔍 Intelligence Scope

| Category | Capabilities & Data Points |
|---|---|
| **Profile Recon** | Bio links, follower/following/media counts, account category, public email, phone, business address with GPS coordinates, linked Facebook ID, registration country, join date, and username change history. |
| **Network Graph** | Followers, followings, suggested related accounts, user tags, tagged in photos, top commenters, and **mutual connection discovery** between two targets. |
| **Content Forensics** | Top hashtags ranked by frequency, captions, complete comment threads, engagement analytics, carousel/video breakdowns, **posting schedule heatmap**, and **geotagged locations on interactive maps**. |
| **Contact Discovery** | Harvest public emails and phone numbers from a target's followers or followings. |
| **Target-Free Lookups** | Explore trending/recent posts by **hashtag** or **geographical location**, plus extract all **comments on any post/reel** via URL, shortcode, or ID. |

---

## 🚀 Quick Start

### 1. Installation

```bash
git clone https://github.com/raufzen/osintgram.git
cd osintgram
pip install -r requirements.txt
```

### 2. Launch Local Web Application

```bash
uvicorn src.web.app:app --host 127.0.0.1 --port 8000 --reload
# or: make run
```

Access the UI at **<http://127.0.0.1:8000>**.

### 3. Connect Data Backend

The interface opens with a setup panel to configure your preferred data provider:
- **[HikerAPI](https://hikerapi.com)**: Token-based fast scraping with automated verification.
- **[instagrapi](https://github.com/subzeroid/instagrapi)**: Direct login using a dedicated secondary Instagram account.

### 4. Optional: Enable Local AI Mode

Install [Ollama](https://ollama.com/download) and download a tool-calling capable model:

```bash
ollama pull llama3.1:8b     # Default model
```

*Base mode operates immediately without Ollama.*

### 🐳 Docker Deployment

```bash
docker compose up --build
```

Runs securely bounded to `127.0.0.1`. Configuration and cache directories (`config/`, `cache/`, `dossier/`) persist on your host machine.

---

### 📖 [Read the Full Documentation → `doc/web-ui.md`](doc/web-ui.md)

Detailed setup guides for both backends, parameter specifications for all 29 commands, cost optimization strategies, and full troubleshooting steps.

---

## ⚠️ Responsible Usage Notice

**FOR EDUCATIONAL & AUTHORIZED SECURITY AUDITING ONLY.**
- Do **not** use your primary personal Instagram account with scraping backends.
- **Never commit `config/credentials.ini`** — API keys and credentials belong only on your local machine.
- Respect privacy regulations (GDPR and international equivalents) and platform Terms of Service.
- Private accounts cannot be bypassed; tools claiming otherwise are fraudulent.

---

## 👥 Credits & Licensing

- **Original Author**: Giuseppe Criscione ([Datalux](https://github.com/Datalux)).
- **Curated & Maintained**: **[Rauf Zen](https://github.com/raufzen)**.
- **Data & Recon Backends**: [HikerAPI](https://hikerapi.com) and [instagrapi](https://github.com/subzeroid/instagrapi).
- **Geocoding & Maps**: [Nominatim](https://nominatim.org) / [OpenStreetMap](https://www.openstreetmap.org/copyright) & [Leaflet](https://leafletjs.com).
- **Local AI Engine**: [Ollama](https://ollama.com) & [LM Studio](https://lmstudio.ai).

Licensed under the **[GNU General Public License v3.0 (GPLv3)](LICENSE)**.
