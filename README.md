<div align="center">

# 🔎 OSINT Tools & Investigation Dashboard

**1,100+ curated OSINT tools across 27 categories, searchable in one clean dashboard.**

![Tools](https://img.shields.io/badge/tools-1100%2B-3b82f6)
![Categories](https://img.shields.io/badge/categories-27-8b5cf6)
![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![No backend](https://img.shields.io/badge/backend-none-success)

[**Live demo**](https://gen-z-code.github.io/osint-tool/) · [Features](#features) · [Categories](#categories) · [Run locally](#run-locally) · [Contributing](#adding-a-tool)

<br>

<img src="docs/dashboard.png" alt="OSINT dashboard: search bar, category filters, quick target launcher and tool cards" width="900">

</div>

## Overview

A fast, static OSINT (Open Source Intelligence) directory. Instead of keeping dozens of bookmarks, you search once and jump straight to the right tool for an email, username, phone number, domain, crypto address, image and more.

It is plain HTML, CSS and JavaScript: no build step, no framework, no server, no tracking.

## Features

| | |
|---|---|
| 🔍 **Live search** | Instant autocomplete across tool names, categories and tags. Press `/` to focus the search box. |
| 🗂️ **27 categories** | Filter by category pills, or browse everything at once. |
| ⭐ **Top 100 & Favorites** | A curated Top 100 filter, plus star any tool to save it to your own favorites. |
| 🎯 **Quick target launcher** | Type a target and run it on Google, DuckDuckGo, Yandex, Shodan, Intelligence X, Etherscan or Google Dorks (GHDB) in one click. |
| 📝 **Investigator scratchpad** | A notes widget that auto-saves as you type. |
| 🌙 **Dark, responsive UI** | Works on desktop and mobile. |
| 🔒 **Private by design** | There is no backend. Favorites and notes are stored only in your browser's `localStorage`. |

## Categories

27 categories, 1,100+ tools. The largest ones:

| Category | Tools | Category | Tools |
|---|---:|---|---:|
| Maps & Satellites | 115 | Website Security | 70 |
| Network & Infrastructure | 97 | Image & Visual Verification | 68 |
| Blockchain Investigation | 87 | Phone Intelligence | 64 |
| Email Intelligence | 82 | Corporate & Public Records | 63 |
| Username Investigation | 77 | Threat Intelligence | 46 |

Plus search engines, OSINT frameworks, documents & files, forums & social, web archives, messaging, news & media, breaches & leaks, darknet & Tor, cloud hosting, webcams, mobile & emulators, banking, biometrics and more.

## Run locally

No install needed. Open `index.html` in any browser, or serve the folder:

```bash
git clone https://github.com/Gen-z-code/osint-tool.git
cd osint-tool

# Python
python -m http.server 8000

# or Node
npx serve
```

Then open <http://localhost:8000>.

## Deploy

It is a static site, so it deploys as-is on **GitHub Pages**, **Vercel** or **Netlify**.

## Project structure

```text
index.html   page layout
style.css    dark theme and responsive styles
app.js       tool database (OSINT_DATA) and all dashboard logic
```

## Adding a tool

Each tool is one entry in the `OSINT_DATA` array in `app.js`:

```js
{
  name: "Example Tool",
  category: "Email Intelligence",
  url: "https://example.com",
  desc: "One-line description of what it does",
  tags: ["Email", "Free"],
  top100: false
}
```

## Notes

- Tools listed here are third-party websites. Links can change or go offline, and this project does not operate them.
- Use OSINT responsibly and lawfully. Respect privacy laws and each service's terms.
