# 365 Days of Educational Innovation

A growing collection of free, practical tools for teaching, learning, and school work. Each daily project is designed to run independently in a modern browser, work without a server or paid API, and keep student information on the user's device.

## Day 001: Performance Assessment Rubric Builder

Create and revise assessment criteria, set points for each achievement level, calculate the total possible score, export a UTF-8 CSV file, and print or save the rubric as PDF. The interface is available in Korean and English. An example rubric is included.

Open [`apps/day-001/index.html`](apps/day-001/index.html) directly in a browser. No installation, build step, account, or network connection is required. The project hub is [`index.html`](index.html).

The app saves the current rubric in browser `localStorage` on this device. Do not enter student names, student scores, or other sensitive information. Clearing this browser's site data removes the saved rubric. CSV export creates a local download.

## Project structure

```text
.
├── index.html                 # Project hub and daily project list
├── apps/
│   └── day-001/
│       └── index.html         # Standalone rubric builder
├── docs/
│   └── DAY-001-SHORTS-KO.md   # Korean short-form video script
├── logs/                      # Work and verification records
├── CHANGELOG.md
├── ROADMAP.md                 # 30 follow-up project topics
├── LICENSE
└── README.md
```

## Privacy and accessibility

- All rubric editing, saving, printing, and CSV generation happen in the browser.
- There are no external scripts, fonts, analytics, or API calls.
- The layout adapts to narrow screens; the rubric table can scroll horizontally.
- Inputs have labels, and the language and deletion controls expose accessible names.

## Roadmap

The planned topics for Days 002–031 are listed in [`ROADMAP.md`](ROADMAP.md). Topics may change after classroom use and review.

## Review and operations

- [DAY 001 user review checklist](docs/DAY-001-REVIEW-CHECKLIST.md)
- [Pre-publication security and contribution review](docs/DAY-001-SECURITY-REVIEW.md)
- [Short-form production handoff](docs/DAY-001-VIDEO-PRODUCTION-HANDOFF.md)
- [Daily operations and portfolio database proposal](docs/OPERATIONS.md)

## Author

Wonhyoek Kim · Gyeonggi Provincial Office of Education

- GitHub: <https://github.com/wonhyoek-kim>
- Website: <https://wonhyoek-kim.github.io/>
- LinkedIn: <https://www.linkedin.com/in/wonhyoek-kim/>
- ORCID: <https://orcid.org/0009-0006-7816-3776>
- Existing educational resource: <https://doi.org/10.5281/zenodo.25689735>

## License

Released under the MIT License. See [`LICENSE`](LICENSE).
