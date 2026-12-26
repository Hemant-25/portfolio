# Hemant Bansal — Technical Portfolio

Personal technical portfolio for **Hemant Bansal** (Software Engineer, previously at Commvault; IIT Jodhpur B.Tech CSE '24), deployed on Vercel at **[portfolio-hemban.vercel.app](https://portfolio-hemban.vercel.app)**.

Single-file site: everything lives in `index.html` (Tailwind via CDN, no build step).

## Theming

The site ships with **light and dark themes** and a toggle in both the sticky header and the floating dock (keyboard shortcut: <kbd>T</kbd>).

- Every colour is a CSS custom property (`--c-base`, `--c-surface`, `--c-ink`, `--p500`, …) registered as a Tailwind colour, so markup uses semantic classes — `bg-surface`, `text-ink3`, `border-line` — instead of hardcoded shades.
- The accent purple scale is remapped per theme so it keeps contrast on paper as well as on obsidian.
- Theme choice is stored in `localStorage` and resolved by an inline script before first paint, so there is no flash. With no stored choice the site follows `prefers-color-scheme` and keeps following it until the visitor picks one.
- The interactive shell stays a dark console in both themes, as a deliberate anchor.

## Highlights

- **Aesthetic & Typography**: Dual-theme editorial palette (warm paper `#faf9f7` / obsidian `#09090b`) with a purple accent, `Instrument Serif` italic headings, `Plus Jakarta Sans` body text, `JetBrains Mono` labels, and `Caveat` annotations.
- **Motion & Depth**: Drifting aurora backdrop, film-grain overlay, scroll-progress bar, section scroll-reveal, cursor-tracking spotlight on cards, animated gradient wordmark, and count-up impact stats — all disabled under `prefers-reduced-motion`.
- **Indexing Mechanisms Spotlight**: Highlights the Commvault Solr → C-Tree DBengine indexing & playback migration (**50% faster restore/browse across 70K+ enterprise laptops**).
- **Continuous Tech Stack Marquee**: Bi-directional infinite pill marquee covering C/C++, Python, Java, Go, C-Tree DBengine, Azure, AWS, Docker, React, FastAPI, Django, and OpenCV/Dlib — each pill carries a brand-coloured logo. Logos are inline SVG `<symbol>`s in a single sprite near the top of `<body>`, referenced by `<use>` from both the marquee and the Tools row, so each mark is defined once.
- **Projects Grid & List Toggle**: Category filters plus grid/list views, linked to live deployments and GitHub repositories (`rager`, `Xequity`, `CPU-Scheduler-Visualizer`, `Income-Expense-Tracker`, `Attendance-system-using-face-recognition`, and B.Tech Fairness thesis).
- **Open Source**: Merged upstream contributions, each linking to its pull request.
- **Experience, Achievements, Education & Shell**: Expandable experience timeline (Commvault & Microsoft Engage), JEE Mains/Advanced & CodeChef rankings, IIT Jodhpur coursework & leadership, interactive `hemant.sh` terminal, and a floating bottom navigation dock with scroll-spy and hover labels (Home, Resume, Tech Stack, Projects, Experience, Terminal, Theme, Connect).
- **Resume**: `resume.pdf` is served from the repo root and linked from the dock.

## Local Preview

```bash
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).
