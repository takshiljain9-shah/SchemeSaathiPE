# SchemeSaathi

> Clear guidance on government schemes in India: find the scholarships, loans and programs you actually qualify for, with plain-language reasons and direct links to official portals.

![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-utility--first-38BDF8?logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-ready-646CFF?logo=vite&logoColor=white)
![Status](https://img.shields.io/badge/status-prototype-D97757)

<!-- Add screenshots here once you have them, e.g.
![Home page](docs/screenshots/home.png)
![Results page](docs/screenshots/results.png)
-->

## Table of contents

- [Why SchemeSaathi?](#why-schemesaathi)
- [Features](#features)
- [How matching works](#how-matching-works)
- [Three-tier data architecture](#three-tier-data-architecture)
- [Getting started](#getting-started)
- [Configuration](#configuration)
- [Presenter Mode](#presenter-mode)
- [Self-tests](#self-tests)
- [Project structure](#project-structure)
- [Working with the scheme data](#working-with-the-scheme-data)
- [Accessibility and privacy](#accessibility-and-privacy)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Disclaimer](#disclaimer)
- [License](#license)

## Why SchemeSaathi?

Many students and families miss government schemes they qualify for because the information is spread across dozens of scattered PDFs and portals. SchemeSaathi asks a few simple questions and checks every active scheme **rule by rule**. It explains both *why* a scheme matches and *why another one does not*, then points you to the official source to apply.

## Features

- **3-step eligibility form**: basic details, household and category, then education and goals. Sensitive questions can be answered with "Prefer not to say".
- **Transparent matching**: results are grouped into **Strong matches**, **Possible matches** (one detail to confirm) and **Why some schemes didn't match**, each with plain-language reasons.
- **Scheme detail pages**: benefits, eligibility checklist (met / needs confirmation / not met), required documents, step-by-step application guide, and official source links.
- **Students section**: search plus dynamic category chips for scholarships, education loans and internships.
- **Browse all schemes**: search, filter by Central or State level and by category, with pagination.
- **Saved schemes**: bookmark schemes locally in your browser (`localStorage`).
- **Ask about a scheme**: a question box that talks to an n8n webhook when configured, and shows a friendly "not connected yet" notice otherwise.
- **Resilient data layer**: live n8n, then a Supabase database, then a bundled CSV backup, so the app always works, even offline.
- **Presenter Mode**: a hidden 9-step guided demo with animated autofill and a what-if simulation.
- **Built-in self-tests**: run the matching-engine assertions live in the browser.
- **Accessible, mobile-first UI**: large tap targets, icons paired with text, ARIA labels, and reduced-motion support.
- **i18n-ready**: UI strings live in a single `EN_STRINGS` object, structured for future Hindi support.

## How matching works

The engine (`runMatchEngine`) is a **pure, deterministic function**. It loops over every scheme whose `status` is `active` and applies the rules below.

A rule is **skipped** (never failed) when the scheme leaves that column empty **or** the user answered "Prefer not to say".

| # | Rule | Scheme column | User answer |
|---|------|---------------|-------------|
| 1 | Gender | `gender` | `gender` |
| 2 | Age range | `min_age` / `max_age` | `age` |
| 3 | Income cap (`<=`) | `max_income` | `annual_income` |
| 4 | Social category | `social_categories` | `social_category` |
| 5 | Occupation | `occupations` | `occupation` |
| 6 | Education level | `education_levels` | `education` |
| 7 | State | `states` | `state` |
| 8 | Rural only | `rural_only` | `area` |
| 9 | Disability (40%+) | `disability_required` | `disability` |
| 10 | Notified minority | `minority_required` | `minority` |
| 11 | Final-year only | `final_year_only` (override) | `year_of_study` |

**Outcome**

- Any failed rule puts the scheme in **not matched**, with every failed reason listed.
- No failed rules and no confirmation note gives a **strong** match.
- No failed rules but a `confirm_note` in the overrides gives a **possible** match, and the note tells the user exactly what to verify (for example "confirm your college is on the PM-Vidyalaxmi QHEI list").
- Results are sorted strong first, then possible, then alphabetically.

## Three-tier data architecture

`matchSchemes(answers, forcedSource)` tries each tier in order and falls through cleanly on any error:

| Tier | Source | When it is used |
|------|--------|-----------------|
| 1 | **Live n8n** webhook | `N8N_MATCH_WEBHOOK_URL` is set, responds within 12 seconds, and returns a valid payload |
| 2 | **Supabase** (`schemes` table) | `SUPABASE_URL` and `SUPABASE_ANON_KEY` are set; schemes are fetched via REST and matched locally |
| 3 | **Bundled CSV** | Always available; zero network and zero configuration |

The results page shows a badge (**Live n8n**, **Database fallback** or **CSV backup**) so users can see where their results came from.

### n8n match webhook contract

`POST` the user's answers as JSON. The response must look like this (it is strictly validated, and anything else falls through to the next tier):

```json
{
  "matches": [
    {
      "scheme_id": "S001",
      "scheme_name": "AICTE Pragati Scholarship Scheme for Girl Students",
      "match_level": "strong",
      "reason": "Matched on your profile (female, income ₹2,40,000).",
      "criteria_met": ["Gender matches (female)"],
      "criteria_unmet": [],
      "sources": ["https://scholarships.gov.in"]
    }
  ],
  "not_matched": [
    {
      "scheme_id": "S006",
      "scheme_name": "PM Internship Scheme",
      "reason": "Requires age 24 or younger, you entered 30",
      "criteria_met": [],
      "criteria_unmet": ["Requires age 24 or younger, you entered 30"],
      "sources": []
    }
  ]
}
```

`match_level` must be `"strong"` or `"possible"`.

### n8n ask webhook contract

`POST { "question": "...", "scheme": "Scheme name or null" }` and respond with `{ "answer": "..." }`.

## Getting started

### Prerequisites

- Node.js 18 or newer
- npm, pnpm or yarn

### Quick start (Vite + React + Tailwind v4)

```bash
# 1. Create a Vite React project
npm create vite@latest schemesaathi -- --template react
cd schemesaathi

# 2. Install dependencies
npm install
npm install lucide-react
npm install tailwindcss @tailwindcss/vite
```

Add the Tailwind plugin to `vite.config.js`:

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

export default defineConfig({
  plugins: [react(), tailwindcss()],
})
```

Replace the contents of `src/index.css` with:

```css
@import "tailwindcss";
```

Copy this project's `App.jsx` into `src/App.jsx`, make sure `src/main.jsx` imports it and `./index.css`, then run:

```bash
npm run dev
```

Open the URL shown in your terminal (usually http://localhost:5173).

> **Note:** the UI uses Tailwind arbitrary values (such as `bg-[#FAF9F5]`) and the `backdrop-blur-xs` utility, which is part of Tailwind v4. If you use Tailwind v3, swap that class for `backdrop-blur-sm`.

### Build for production

```bash
npm run build
npm run preview
```

## Configuration

The app runs end to end with **no configuration**, using the bundled CSV. To enable the live tiers, fill in `ENV_CONFIG` near the top of `App.jsx`:

```js
const ENV_CONFIG = {
  SUPABASE_URL: '',            // e.g. https://your-project.supabase.co
  SUPABASE_ANON_KEY: '',       // public anon key only
  N8N_MATCH_WEBHOOK_URL: '',   // POST endpoint for matching
  N8N_ASK_WEBHOOK_URL: '',     // POST endpoint for "Ask about a scheme"
};
```

To keep keys out of source control, read them from Vite environment variables instead:

```js
const ENV_CONFIG = {
  SUPABASE_URL: import.meta.env.VITE_SUPABASE_URL ?? '',
  SUPABASE_ANON_KEY: import.meta.env.VITE_SUPABASE_ANON_KEY ?? '',
  N8N_MATCH_WEBHOOK_URL: import.meta.env.VITE_N8N_MATCH_WEBHOOK_URL ?? '',
  N8N_ASK_WEBHOOK_URL: import.meta.env.VITE_N8N_ASK_WEBHOOK_URL ?? '',
};
```

Then create a `.env.local` file (and add it to `.gitignore`):

```env
VITE_SUPABASE_URL=https://your-project.supabase.co
VITE_SUPABASE_ANON_KEY=your-anon-key
VITE_N8N_MATCH_WEBHOOK_URL=https://your-n8n-host/webhook/match
VITE_N8N_ASK_WEBHOOK_URL=https://your-n8n-host/webhook/ask
```

For the Supabase tier, create a `schemes` table whose columns match the CSV schema in [Working with the scheme data](#working-with-the-scheme-data), and allow public read access (for example with a row-level-security `select` policy).

## Presenter Mode

A hidden demo mode for walkthroughs and presentations, built around a showcase profile ("Priya", an 18-year-old first-year B.Tech student from rural Rajasthan).

- Press **`P`** (when not typing in a field) or use the **Presenter** button in the footer to toggle it.
- **← / →** step backward and forward; **Esc** closes it.
- 9 reversible steps: problem, meet Priya, three animated form steps, submission, results walkthrough, a scheme detail page, and a what-if simulation (switching category from OBC to General).
- Controls for **autofill speed** (Slow, Normal, Instant) and **data source** (Auto, n8n, Database, CSV).
- A **Check results** panel compares live output against the expected classification for Priya.

Expected results for Priya:

| Classification | Schemes |
|----------------|---------|
| Strong | S001 (AICTE Pragati), S002 (PM-YASASVI) |
| Possible | S003 (PM-USP CSSS), S004 (CSIS), S005 (PM-Vidyalaxmi) |
| Not matched | S006 to S010 |

Priya's profile is used **only** by Presenter Mode and the tests. It is never prefilled for normal users.

## Self-tests

Open **About → Run unit tests** (or **Self-Tests** in the footer) to run the matching-engine assertions live in the browser:

1. Priya's strong, possible and not-matched sets are exactly as expected.
2. What-if: changing category to General moves S002 to not matched, with a clear reason.
3. "Prefer not to say" skips category, disability and minority rules instead of failing them.
4. Boundary: income exactly at the cap (₹2,50,000) still passes.

## Project structure

The app is currently a single file, `App.jsx`, organized into numbered sections:

| Section | Contents |
|---------|----------|
| 1 | Configuration (`ENV_CONFIG`) and i18n strings (`EN_STRINGS`), form option lists |
| 2 | Bundled CSV data (schemes and overrides) |
| 3 | Demo data (Priya profile and expected results) |
| 4 | CSV parser (RFC-4180 style) and helpers |
| 5 | Pure matching engine (`runMatchEngine`) |
| 6 | Three-tier data source API (`matchSchemes`) |
| 7 | Live unit test suite |
| 8 | Error boundary |
| 9 | Reusable UI components (`BrandMark`, `SourceBadge`, `AskSchemeBox`) |
| 10 to 15 | Main `App` component: state, Presenter Mode engine, form validation, page renderers, layout and modals |

Suggested layout if you split it up later:

```
src/
├── App.jsx
├── data/          # schemes.csv, demo_overrides.csv
├── lib/           # matchEngine, api, csv helpers
├── demo/          # Priya profile and expected results
├── components/    # BrandMark, SourceBadge, AskSchemeBox, ...
└── i18n/          # en.js (and hi.js in the future)
```

## Working with the scheme data

The bundled dataset contains 10 central schemes (S001 to S010) covering scholarships, education loans, an internship program, and disability and minority support.

### `schemes.csv` columns

```
id, name, department, level, category, summary, benefits, eligibility_text,
documents_required, how_to_apply, official_url, source_url, status, last_updated,
min_age, max_age, gender, max_income, social_categories, occupations,
education_levels, states, rural_only, disability_required, minority_required,
verified_by
```

- Multi-value fields (`documents_required`, `how_to_apply`, `social_categories`, `occupations`, `education_levels`, `states`) are **pipe-separated** (`a|b|c`).
- Leave a rule column **empty** to skip that rule for the scheme.
- Only rows with `status = active` are matched.
- `rural_only`, `disability_required` and `minority_required` are `true` or `false`.

### `demo_overrides.csv` columns

```
id, final_year_only, confirm_note
```

A non-empty `confirm_note` turns an otherwise passing scheme into a **Possible match** and is shown to the user as "Confirm before applying".

### Adding a scheme

1. Append a row to `SCHEMES_CSV_TEXT` (or your Supabase `schemes` table) with a unique `id`.
2. Fill the eligibility columns that apply and leave the rest empty.
3. Optionally add an override row for a confirmation note or final-year rule.
4. Verify the details against the official source, set `verified_by`, and update `last_updated`.

## Accessibility and privacy

- Large touch targets (44 px and up), strong contrast, and visible focus rings.
- Status is always shown with an icon **and** text, never colour alone.
- Labels, `fieldset`/`legend` groups, `aria-expanded`, `role="alert"` and `role="status"` are used throughout.
- Animations respect `prefers-reduced-motion`.
- Users can skip any sensitive question with "Prefer not to say".
- **No form answers are stored.** Only bookmarked scheme IDs are saved locally in the browser under the `schemesaathi_saved_v1` key.
- If you configure the n8n webhook, the user's answers are sent to that endpoint, so host it securely and mention this in your own privacy policy.

## Known limitations

- Scheme data is a small bundled sample and **may be out of date**. Always verify against official sources before relying on it.
- The local engine does not use the free-text "what support are you looking for" field; it is collected for future use.
- Sign-in is a placeholder notice until a database and auth are connected.
- The "Ask about a scheme" assistant needs a configured n8n backend.
- The English UI only; Hindi is planned.

## Roadmap

- [ ] Hindi (and other regional language) support via the i18n strings
- [ ] Supabase authentication and cloud-synced saved schemes
- [ ] Live "Ask about a scheme" assistant
- [ ] More central and state-level schemes
- [ ] Use the free-text field to rank or suggest relevant schemes
- [ ] Split `App.jsx` into modules and add Vitest tests to CI
- [ ] Deadline reminders and application tracking

## Contributing

Contributions are welcome.

1. Fork the repository and create a feature branch (`git checkout -b feature/your-feature`).
2. Make your changes and run the in-app self-tests to confirm the matching engine still passes.
3. Commit with a clear message and open a pull request describing what changed and why.

When adding or editing scheme data, please include the official source URL.

## Disclaimer

SchemeSaathi gives guidance, not a guarantee of eligibility. Always confirm on the official website before applying. This project is not affiliated with, endorsed by, or operated by any government body.

## License

<!-- Choose a license (for example MIT), add a LICENSE file, and update this line. -->
Add your chosen license here.

---

Built by **[Your Name]** · [GitHub](https://github.com/your-username) · [LinkedIn](https://www.linkedin.com/in/your-profile)
