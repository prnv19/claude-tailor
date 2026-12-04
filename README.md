# Resume Tailorer

A **Claude Code plugin** that tailors a one-page, ATS-friendly LaTeX resume (and, on request, a cover letter) to any job description: three commands (`/setup`, `/tailor`, `/cover`), a compiled **knowledge base** of resume-writing rules, and an **engine** that scaffolds, compiles, and mechanically checks every tailored resume. Run `/tailor` with a link to a job posting. The agent fetches the job description (JD), scores how well you fit it, works out the company and role, proposes a diff against your master resume, asks its questions as multiple-choice gates, and only after you approve writes a tailored `.tex`, a changelog, and a compiled PDF.

It works for any field. Tailoring selects the most relevant content from your own master resume for each JD, so there are no role playbooks to match.

**Full walkthrough:** [docs/guide.md](./docs/guide.md).

---

## Quick start

1. **Install** [Claude Code](https://claude.com/claude-code), Python 3, and a LaTeX distribution: [MacTeX](https://www.tug.org/mactex/) on macOS (`brew install --cask mactex-no-gui`), [TeX Live](https://www.tug.org/texlive/) on Linux, [MiKTeX](https://miktex.org/) on Windows. `/setup` checks every package the template needs and gives the exact install command for anything missing.
2. **Install the plugin** from inside Claude Code:

   ```
   /plugin marketplace add prnv19/claude-tailor
   /plugin install resume-tailorer@resume-tailorer
   ```

   (From a local clone: `claude --plugin-dir /path/to/claude-tailor`.)
3. **Start Claude Code in a folder for your job search** and build your master from your current resume (pass its path, or save it in that folder and run `/setup` on its own):

   ```bash
   mkdir ~/job-search && cd ~/job-search && claude
   ```

   ```
   /setup ~/Documents/my-resume.pdf
   ```

   `/setup` asks which template you want (see [Templates](#templates)), shows everything it read from your resume for you to confirm, and ends with two questions (do you need visa sponsorship, can you hold a security clearance) that the fit score uses.
4. **Tailor:** run `/tailor <jd-link>` with the job posting's URL. Review the fit score and the diff, and answer the choice gates. Nothing is written until you pick **Proceed to tailor**. See [How /tailor works](#how-tailor-works).
5. **Get the PDF** at `workspace/applications/<Company>/<Role>/resume.pdf`. Optionally run `/cover` for a matching letter.

Your data never lives in the plugin. It goes in a `workspace/` folder inside whatever directory you run Claude Code from:

```
~/job-search/workspace/
├── master-resume.tex             ← your master (built by /setup)
├── profile.md                    ← your sponsorship and clearance answers, for the fit score
├── inbox/                        ← resumes and JD files waiting to be read (processed/ once used)
├── applications/<Company>/<Role>/    ← resume.tex, resume-diff.md, jd.md, resume.pdf (+ cover-letter.tex/.pdf)
└── build/                        ← pdflatex scratch, safe to delete
```

> **Privacy:** keep `workspace/` out of git (`/setup` offers to add it to `.gitignore`). That also means git does **not** back up your master. Keep your own copy.

---

## Commands

| Command | What it does |
|---------|--------------|
| `/setup [resume file]` | Checks the toolchain, creates `workspace/`, imports your resume (PDF/DOCX/.tex/text) into the master, compiles it, and asks the two work-authorization questions. Re-run it to re-import, recompile, or update those answers |
| `/tailor <jd-link>`, `/tailor <JD>`, or `/tailor file: <path>` | Fetches the posting → fit score → selects from master → diff → choice gates → writes files → compile + check |
| `/cover [Company] [role-slug]` | Cover letter for an existing tailored application (on request only) |

If another plugin or command already uses one of these names, use the namespaced form, e.g. `/resume-tailorer:tailor`.

---

## How /tailor works

1. **Fetch the posting.** In the Claude desktop app, the agent opens the link in the built-in browser (sign in there first for sites like LinkedIn). From a terminal, `engine/scripts/fetch_jd.py` reads Greenhouse, Lever, Ashby, and Workday postings through their public APIs, then the page's schema.org JobPosting data, then renders the page with Playwright, offering the install commands if Playwright is missing. Only the URL is sent to the site. A closed posting is reported instead of tailored. You can also paste the JD or use `/tailor file: <path>`. The posting is saved verbatim as `jd.md`, with its source URL and fetch date, because postings get taken down.
2. **Company and role.** Read from the posting (asked if missing or ambiguous) and turned into the folder `applications/<Company>/<role-slug>/`. If that folder already has a resume, you choose overwrite, a new slug, or abort.
3. **Fit score.** Before any drafting, a score card shows how well the job fits your master:
   ```
   Fit score: 3.9 / 5  (Stretch)
   CV match     4  14 of 17 weighted requirements covered, gaps in Tableau and SQL
   Role fit     4  forecasting and reporting match, the vendor management is new
   Seniority    3  asks 3-5 years, master shows about 2
   Blockers     None
   ```
   CV match counts the JD requirements your master already evidences. Role fit compares the job's described duties with what your bullets actually do, ignoring the title. Seniority compares the years or level asked for with yours. Blockers are hard requirements you can't meet, such as "no visa sponsorship" when your `/setup` answers say you need it, a required clearance, or a missing license. Everything comes from the posting text and your master: no outside research and no salary comparison. Every tailor then asks **Tailor** / **Skip** before any diff, flagging a score under 3.0 or a blocker. Anything else carries on. Rubric: [`fit-scoring.md`](./knowledge/wiki/concepts/fit-scoring.md).
4. **Diff.** The agent selects the master content that best evidences the JD, rewrites each bullet fresh in the JD's vocabulary, and shows every change as BEFORE → AFTER with a reason, plus what was dropped, the JD requirements with no evidence (gaps), and a projection of how many lines it fills on the page.
5. **Choice gates**, all multiple choice: **clarifiers** (only questions whose answer changes the draft), **gaps** (add a truthful bullet, cover indirectly, leave as a gap, or drop the keyword), and **confirm**, which shows the company, role, output folder, and planned changes. Nothing is written before **Proceed to tailor**.
6. **Write, compile, check.** The master is copied in so the template is byte-identical, the bullets are regenerated, and `compile.sh` builds the PDF and runs `check_resume.py` against the hard rules below. An overflow is cut in one batch, then short last lines are fixed.
7. **Changelog.** `resume-diff.md` records what shipped: the fit score, the keyword map, every change, and the open gaps.

---

## Templates

`/setup` asks which look you want, and every tailored resume copies the master's preamble exactly.

- **Career-ops (default).** Helvetica, teal headline and section headings, purple company and project names, a gradient rule under your name. Each tailored resume gets a **headline** (the target job title), a 2-3 sentence **Professional Summary** written fresh for that JD (the master's stays blank on purpose), and **one bold proof** per bullet, its strongest metric or result.
- **Classic.** Navy Computer Modern with contact icons, no summary.
- **Your own layout.** A `.tex` resume can keep its look. `/setup` adds a small block of the commands the engine reads, styled like the rest of your file, and measures how many lines fit on your page.

---

## Hard rules (full list in [`hard-constraints.md`](./engine/rules/hard-constraints.md))

- **One page.** Cut content, never fonts (≥10pt) or margins (≥0.4in) or spacing.
- **Truthful.** Rephrase and reorder only. No invented employers, schools, projects, tools, or metrics: every entry heading and every number must match master byte-for-byte (machine-checked).
- **Diff first, choices not typing.** You see BEFORE → AFTER and answer multiple-choice gates before any file is written.
- **Compose fresh.** Tailored bullets are rewritten from master's facts, not lightly reworded (machine-checked).
- **Recruiter-scan format** (career-ops template). A headline, a fresh summary, and at most one bold span per bullet, with every summary number taken from master (machine-checked).
- **Layout-strict.** Single column, the master's preamble verbatim, template spacing untouched (machine-checked).
- **Bullet caps.** Internships 1 bullet, other roles 2-3, projects 1 (max 2) (machine-checked).
- **Every experience entry stays**, in reverse-chronological order (machine-checked).
- **No em dashes, semicolons, or colons** as connectors in bullets, diffs, or letters (machine-checked in the `.tex` files).
- **Past applications are write-once.** The agent never browses `workspace/applications/` (hook-enforced).

---

## Prerequisites

| Tool | Required? | Purpose |
|------|-----------|---------|
| [Claude Code](https://claude.com/claude-code) | Yes | Runs the plugin |
| `pdflatex` (MacTeX, TeX Live, or MiKTeX) | Yes, for PDFs | Compiles resumes and letters. The default career-ops template uses `helvet`, `microtype`, `geometry`, `xcolor`, and `tikz`. The classic template's contact icons use `fontawesome7` when installed and fall back to `fontawesome5` |
| Python 3 (standard library only) | Yes | `check_resume.py` and the guard hook |
| Playwright for Python | Optional | Lets `/tailor <jd-link>` read JavaScript-rendered job pages from a terminal (`python3 -m pip install playwright && python3 -m playwright install chromium`). The Claude desktop app's built-in browser does this without it, and Greenhouse, Lever, Ashby, and Workday links are read through their public APIs either way |
| `pdftotext` (poppler) | Optional | Overflow line counts and the plain-text ATS check. Without it, the agent reads PDFs directly |

Tested on macOS. The engine scripts are bash, so on Windows Claude Code needs Git Bash (untested).

---

## Repository layout

```
claude-tailor/                the plugin root
├── .claude-plugin/           plugin.json, marketplace.json
├── skills/
│   ├── setup/                /setup: toolchain check, import your resume into the master
│   ├── tailor/               /tailor: JD link → fit score → diff → choice gates → one-page PDF
│   │   └── references/       sizing.md (content budget), diff-format.md
│   └── cover/                /cover: cover letter for a tailored application
├── hooks/                    guard that blocks browsing past applications
├── engine/
│   ├── rules/                hard-constraints.md: the 13 non-negotiable rules
│   ├── scripts/              workspace.sh, scaffold.sh, compile.sh, check_resume.py, fetch_jd.py
│   └── templates/            master-resume.tex (career-ops), master-resume-classic.tex
├── knowledge/                what makes a good resume, no personal data (see knowledge/README.md)
│   ├── raw/                  research notes per source
│   └── wiki/                 rulebook.md, concepts/, sources/, index.md, log.md
├── docs/guide.md             full usage guide
└── .claude/                  maintainer schema (CLAUDE.md) and dev settings, unused by the installed plugin
```

---

## Knowledge base

`knowledge/wiki/rulebook.md` is the compiled rulebook: 10 highlights, then the rules in the order the tailoring workflow uses them, each cited to one of 10 concept pages that cite their sources. The rules are **field-agnostic**: there are no role playbooks. Tailoring scores your master's content against the JD and selects the most relevant (`concepts/content-selection.md`), so it works for any field. `concepts/fit-scoring.md` holds the fit-score rubric. The wiki holds **no personal data**: your evidence comes only from your master at tailoring time.

See [`knowledge/wiki/index.md`](./knowledge/wiki/index.md) for the full catalog. `ingest <file>` and `lint` maintain the wiki, in a Claude Code session opened in this repo (see [`.claude/CLAUDE.md`](./.claude/CLAUDE.md)).

---

## Upgrading from an earlier version

- **Before 0.5.0** there was no fit score. Re-run `/setup` and pick **Update work authorization** to answer the sponsorship and clearance questions. Until then, `/tailor` still scores, but treats that wording as a note rather than a blocker.
- **Before 0.4.0** `/tailor` took only a pasted JD. Links now work, and pasting still does.
- An existing master keeps its template. Nothing is converted unless you re-import with `/setup`.

---

## Credits and sources

- The default template's visual design is adapted from the default CV template of [career-ops](https://github.com/santifer/career-ops) (MIT), recreated in LaTeX.
- The classic template's macro layer descends from [Jake's Resume](https://github.com/jakegut/resume) (MIT). Its styling and spacing are this project's own.
- `knowledge/raw/` holds research notes on each source (key claims and short quotes), not copies of the articles. Provenance and any full copies stay local in `knowledge/raw/originals/`, which is gitignored.

## License

[MIT](./LICENSE). The template's Jake's Resume notice is included in the same file.
