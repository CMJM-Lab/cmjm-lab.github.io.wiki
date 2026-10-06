Welcome to the wiki for the **CMJM Lab** (Computational Multidata Junction in Medicine) website. The lab is led by **Dr. Mei-Ju May Chen (陳玫如)** at the Master's Program in Smart Medicine and Health Informatics, International College, National Taiwan University.

| | |
|---|---|
| 🌐 **Live site** | https://cmjm-lab.github.io/ |
| 📦 **Repository** | https://github.com/CMJM-Lab/cmjm-lab.github.io |
| 🛠 **Stack** | [Hugo](https://gohugo.io/) (custom theme) + GitHub Pages |
| 🚀 **Deploys from** | `main` branch, via GitHub Actions |


> 👋 **New lab member?** You don't need to read this whole page. Follow **[Add Yourself to the Lab Website](Add-Yourself-to-the-Lab-Website)**. It takes about 5 minutes and you only need a web browser.

---

## 📑 Contents

- **[Add Yourself to the Lab Website](Add-Yourself-to-the-Lab-Website)**: step-by-step guide for new members
- [Quick Start](#-quick-start)
- [Repository Layout](#-repository-layout)
- [Common Tasks](#-common-tasks)
  - [Add a team member](#add-a-team-member)
  - [Move a member to alumni](#move-a-member-to-alumni)
  - [Post a news item](#post-a-news-item)
  - [Add a publication](#add-a-publication)
  - [Update research areas, software, or open positions](#update-research-areas-software-or-open-positions)
- [Deployment](#-deployment)
- [Design Guidelines](#-design-guidelines)
- [Contributing Workflow](#-contributing-workflow)

---

## ⚡ Quick Start

1. Install **Hugo extended v0.139.0**. CI uses this version, so use the same one locally.
2. Clone the repo and start the dev server:

   ```bash
   git clone git@github.com:CMJM-Lab/cmjm-lab.github.io.git
   cd cmjm-lab.github.io
   hugo server -D
   ```

3. Open http://localhost:1313/. The page reloads by itself when you save a change.

---

## 🗂 Repository Layout

```
content/        Page content (Markdown + YAML front matter)
  people/         Current members, one .md file per person
  alumni/         Former members
  news/           News posts, one .md file per post
  research/ publications/ software/ join/ contact/   Section index pages
data/           Structured data (YAML) that the templates render
  research.yml                Research areas
  software.yml                Software/tools
  positions.yml               Open positions (Join Us page)
  publications_leading.yml    First/co-first-author papers
  publications_coauthor.yml   Co-authored papers
  publications_books.yml      Book chapters
  publications_theses.yml     Theses
layouts/        Hugo templates (custom theme)
static/img/     Images (people/, research/, home/)
assets/         Stylesheets
hugo.toml       Site config: title, PI info, navigation menu
.github/workflows/hugo.yml   Build & deploy pipeline
```

> ⚠️ `public/` is Hugo's build output. Don't edit it by hand.

---

## 🧰 Common Tasks

### Add a team member

> 💡 New members can add themselves through the browser by following **[Add Yourself to the Lab Website](Add-Yourself-to-the-Lab-Website)**. The steps below are for maintainers who add someone directly.

1. Put their photo in `static/img/people/`. A square image works best.
2. Create `content/people/firstname-lastname.md`:

   ```yaml
   ---
   title: "Full Name (中文名)"
   role: "Master's Student"
   affiliation: "Master's Program in Smart Medicine and Health Informatics, National Taiwan University"
   image: "/img/people/filename.png"
   intro: "One or two sentences about their research."
   weight: 10          # lower = appears first
   links:
     - title: "GitHub"
       url: "https://github.com/username"
     - title: "Google Scholar"
       url: "https://scholar.google.com/..."
   ---
   ```

> ⚠️ **The `role` text decides which section the person shows up in.**
> - `Principal Investigator` → featured PI card
> - contains `Student` (e.g. `PhD Student`, `Master's Student`) → Students
> - contains `Assistant` or `Staff` (e.g. `Research Assistant`, `Project Assistant`) → Staff
>
> A role that matches none of these (e.g. `Postdoc`) **will not appear** on the People page unless you update `layouts/people/list.html`.

### Move a member to alumni

Move their file from `content/people/` to `content/alumni/`. You can also add these fields:

```yaml
years: "2024–2026"
current_position: "Data Scientist at Company X"
```

### Post a news item

Create `content/news/YYYY-MM-short-slug.md`:

```markdown
---
title: "News Title"
date: 2025-12-03
tags: ["Funding", "AI"]
featured_image: "/img/news/optional.png"   # optional
---

News content in Markdown. Links, lists, and images all work.
```

### Add a publication

Add an entry to the matching YAML file in `data/`:

```yaml
# data/publications_leading.yml  or  data/publications_coauthor.yml
- title: "Paper Title"
  authors: "Chen MJM#, Author B, Liang H*"
  journal: "Journal Name"
  year: 2025
  volume_issue: "11 (8), e1234"
  doi: "10.xxxx/xxxxx"
```

- Book chapters go in `publications_books.yml` (use `book:` and `pages:` instead of `journal:`).
- Theses go in `publications_theses.yml`.
- `#` = co-first author, `*` = corresponding author.

### Update research areas, software, or open positions

Edit the matching YAML file. You don't need to touch any templates.

| Page | File |
|---|---|
| Research | `data/research.yml` |
| Software | `data/software.yml` |
| Join Us | `data/positions.yml` |
| Navigation menu | `hugo.toml` → `[menus]` |

---

## 🚀 Deployment

Every push to **`main`** starts the **Deploy Hugo site to GitHub Pages** workflow (`.github/workflows/hugo.yml`). It builds the site with Hugo 0.139.0 and publishes it to GitHub Pages. You can also start it by hand from the **Actions** tab (`workflow_dispatch`).

To check a deploy, go to **Actions** → latest run. Both the `build` and `deploy` jobs should be green, and the live site updates within about a minute.

---

## 🎨 Design Guidelines

| Token | Hex | Usage |
|---|---|---|
| Teal | `#2d9fa1` | Primary: nav, links, tags |
| Teal Dark | `#1f7e80` | Hover states |
| Teal Light | `#e8f6f6` | Card backgrounds, badges |
| Orange | `#e8852f` | Accent: stats, highlights |
| Orange Light | `#fdf0e6` | Accent backgrounds |
| Red | `#d42027` | **Only** the C, M, J, M letters of the logo |
| Dark | `#2c2c2c` | Navbar, footer, body text |

- Font: system UI stack (`'Segoe UI', system-ui, -apple-system, sans-serif`)
- Clean, modern academic style. Teal is the main color and orange the accent.
- Mobile-first and responsive. Check any change at phone width.

---

## 🤝 Contributing Workflow

1. Create a branch from `main` (e.g. `feat-add-new-member`).
2. Make your changes and preview them locally with `hugo server -D`.
3. Open a pull request into `main`.
4. When it's merged, the site deploys automatically.

**Questions?** Contact Dr. Mei-Ju May Chen at mjmchen@g.ntu.edu.tw.