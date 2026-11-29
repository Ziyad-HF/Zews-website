# Zews

A responsive news website that fetches articles from a public news API and lets users browse by category or search by keyword.

[Explanatory video of Zews, showing how it works and its features](https://drive.google.com/drive/folders/1aQBCwZbEnLFgq4GbyAQEMe5bTdQdpmKN?usp=sharing)

## Overview

Zews is a front-end only project. The page loads a default set of articles and renders each one as a card with an image, title, source, publication date and description. The data comes directly from the browser through the NewsAPI `everything` endpoint (`https://newsapi.org/v2/everything`), so no back-end is needed.

## Key features

- Responsive layout built on Bootstrap, with a collapsible navigation bar.
- Category navigation: Sports, Finance, Politics, Technology and Economy.
- Keyword search that sends the entered text as the query to the API.
- Default feed loaded on page load (query: "Egypt").
- News cards generated from an HTML `<template>`; articles without an image are skipped.
- Clicking a card opens the original article in a new tab.

## Tech stack

- HTML, CSS and vanilla JavaScript (`fetch` API for requests)
- Bootstrap (bundled locally in `bootstrap/`)
- NewsAPI (https://newsapi.org) as the data source
- Jekyll theme setting in `_config.yml` (for GitHub Pages)

## Repository structure

```
.
├── index.html       Page markup, navigation, card template and footer
├── script.js        API calls, card rendering, category and search handlers
├── config.example.js  Template for the local config.js that holds your NewsAPI key
├── style.css        Site styles
├── assets/          Logos
├── bootstrap/       Local copy of Bootstrap CSS and JS
├── _config.yml      Jekyll configuration
├── LICENSE          MIT License
└── README.md
```

## Installation

No build step or package installation is required.

```bash
git clone https://github.com/Ziyad-HF/Zews-website.git
cd Zews-website
```

The NewsAPI key is not stored in the repository. To run your own copy, create a free key at https://newsapi.org, then copy `config.example.js` to `config.js` and put your key in it. `config.js` is listed in `.gitignore`, so it is never committed.

```bash
cp config.example.js config.js
```

## Usage

Open `index.html` in a web browser, or serve the folder locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Choose a category from the navigation bar, or type a topic in the search box and press Search. Click a card to read the full article.

## Data

Articles are retrieved at runtime from NewsAPI. No data is stored in the repository. Use of the API is subject to NewsAPI's terms of service (https://newsapi.org/terms).

## Possible improvements

- Error handling for failed API requests
- Pagination and sorting options
- Advanced search filters (date range, source, author)
- Social sharing and bookmarking
- User accounts

## Team / credits

- Ziyad ElFayoumy ([@Ziyad-HF](https://github.com/Ziyad-HF))

## License

The code is released under the MIT License. See [LICENSE](LICENSE).

## Contact

LinkedIn: https://www.linkedin.com/in/ziyad-el-fayoumy
