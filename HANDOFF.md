# StudyFlow Phase 2 handoff

## Deliverables

- Project directory: `/home/adam/workspace/studyflow`
- Downloadable source archive: `/home/adam/workspace/studyflow-source.zip` (23,723 bytes; SHA-256 `acc77e48da97b99d3408f392e6508bf31efc8704998c19266ef40c42bf8eba4a`). The ZIP excludes `node_modules`, `dist`, and `.git`. It was extracted to a separate temporary folder and both `npm ci` and `npm run build` succeeded there.
- Durable public preview: https://1b58875f-36fd-4490-89de-38e8fdde0e5d.adam.site
- Exact deployment chat token: @site[6f4a9ba3-ff70-4b51-b7eb-fc9344dbcb8d/1b58875f-36fd-4490-89de-38e8fdde0e5d]

## Source tree

```text
studyflow/
├── .gitignore
├── README.md
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── public/
│   └── favicon.svg
└── src/
    ├── App.jsx
    ├── main.jsx
    ├── styles.css
    ├── components/
    │   ├── Icons.jsx
    │   ├── Navigation.jsx
    │   ├── PageHeader.jsx
    │   └── PlaceholderPage.jsx
    └── pages/
        ├── Dashboard.jsx
        ├── Planner.jsx
        ├── Progress.jsx
        └── Subjects.jsx
```

## Packages and commands

Direct dependencies: `react@18.3.1` and `react-dom@18.3.1`; dev dependency: `vite@6.4.6`. CSS, inline SVG icons, and the hash router use no additional libraries. `package-lock.json` pins the dependency tree. Install with `npm install` or `npm ci`; run `npm run dev`, `npm run build`, or `npm run preview`. For this QA the development server ran loopback-only via `npm run dev -- --host 127.0.0.1 --port 4173 --strictPort`.

## Verification

- Production build passed; `npm audit --audit-level=moderate` reported zero known vulnerabilities in the checked dependency tree.
- The scripted local browser suite passed 58 checks, including desktop and mobile navigation, all dashboard page links, deep links and reload, browser back/forward, keyboard day selection, previous/next/Today, year and DST boundaries, scroll-to-top/focus on navigation, unknown hashes, and layout widths 320, 375, 390, 680, 681, 768, 1024, and 1440 pixels. No browser console errors or uncaught page exceptions were observed.
- At widths 375 and 390, all seven days fit without scrolling; at 320 the calendar strip can scroll horizontally to preserve touch targets.
- The final public preview returned HTTP 200 and passed a separate mobile check of navigation, day selection, week advance, Today, and deep-link reload, with no browser errors.
- Test results and the reproducible browser test are internal QA artifacts: `/home/adam/workspace/studyflow-qa/results.txt`, `/home/adam/workspace/studyflow-qa/check.py`.

## Visual QA evidence

- `/home/adam/workspace/studyflow-qa/desktop-dashboard.png`
- `/home/adam/workspace/studyflow-qa/desktop-planner.png`
- `/home/adam/workspace/studyflow-qa/desktop-subjects.png`
- `/home/adam/workspace/studyflow-qa/mobile-dashboard.png`
- `/home/adam/workspace/studyflow-qa/mobile-planner-year-boundary.png` (date intentionally fixed to test a year boundary)
- `/home/adam/workspace/studyflow-qa/mobile-progress.png`
- `/home/adam/workspace/studyflow-qa/preview-mobile-planner.png` (final published deployment)

## Scope and caveats

This is Phase 2 only: four placeholder pages, responsive navigation, and a real client-side date selector. No tasks, subjects, goals, analytics, persistence, accounts, backend, or database were implemented. The selected date resets when leaving the Planner or refreshing. DM Sans loads from Google Fonts and falls back to system sans-serif if unavailable. The preview is a public static deployment at an unguessable URL, not a production launch. The ambient sandbox npm configuration emitted warnings about `store-dir` and `node-linker`; installs and builds succeeded.
