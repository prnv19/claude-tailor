---
type: concept
sources: []
last_updated: 2026-12-03
status: draft
---

# Fit Scoring

How well a posting fits the candidate, scored once at the start of every tailor so the user sees the odds before any drafting effort is spent. Adapted from career-ops' evaluation score (its 1-5 global score and apply bands), cut down to what the JD and the master can prove: no salary or market comparison, no culture research, and no outside lookups such as visa-filing history. Everything is judged from two inputs only, the JD text and `workspace/master-resume.tex` (plus `workspace/profile.md`, written by `/setup`, for blockers).

## The four dimensions

| Dimension | What it measures | Scored |
|---|---|---|
| CV match | How many of the JD's requirements master already evidences | 1-5 |
| Role fit | Whether the job's actual work matches the work master shows, judged from content, never the title | 1-5 |
| Seniority fit | Required years and level vs the candidate's experience | 1-5 |
| Blockers | Hard requirements the candidate cannot meet | None / Soft / Hard |

### CV match

Classify every JD requirement parsed in /tailor step 1 as **direct** (a master bullet, project, or Skills entry shows it), **partial** (adjacent evidence, the "cover indirectly" kind), or **none**. Must-haves weigh double, nice-to-haves single. A partial counts half.

| Score | Weighted coverage |
|---|---|
| 5 | 90% or more |
| 4 | 75-89% |
| 3 | 55-74% |
| 2 | 35-54% |
| 1 | under 35% |

### Role fit (content, not title)

Read the responsibilities, the problem domain, and the day-to-day work the JD describes, then compare them with what master's bullets actually do. The title carries no weight: a "Software Engineer" posting whose duties are training and serving models fits an ML background well, and an "Operations Manager" posting that is really vendor negotiation fits a procurement background better than an operations one.

| Score | The work in the JD |
|---|---|
| 5 | Is the same kind of work master shows most, in a domain master has worked in |
| 4 | Is the same kind of work, in a new domain, or a close neighbor of master's main work |
| 3 | Overlaps about half: some duties match master, others are new territory |
| 2 | Is mostly different work with a few shared tools or methods |
| 1 | Is a different job family altogether |

### Seniority fit

Count professional experience from master's Experience dates (internships and part-time roles count at half). Compare with the JD's stated years, or its level signals (junior, senior, staff, lead, "own the roadmap", "mentor engineers") when it gives no number.

| Score | Gap |
|---|---|
| 5 | Within the stated range, or the JD states none and the level signals match |
| 4 | Up to 1 year short, or modestly overqualified |
| 3 | 1-2 years short |
| 2 | 2-4 years short, or a lead/staff role for an early-career profile |
| 1 | More than 4 years short, or a principal/director role |

### Blockers

Only what the JD text says, checked against `workspace/profile.md`. Never search outside the posting (no visa-filing databases, no company research, no salary data).

- **Hard**: the JD requires something the profile says the candidate cannot meet, such as an explicit "no sponsorship" statement, a required security clearance, a required license or credential master doesn't hold, or the posting is closed.
- **Soft**: the same topics stated as preferred rather than required, or ambiguous wording ("must be authorized to work in <country>" with no mention of sponsorship). Noted, never counted.
- **None**: nothing found.

## Global score and bands

Global = 0.45 × CV match + 0.35 × Role fit + 0.20 × Seniority fit, rounded to one decimal. Blockers never change the number, they change the verdict (as career-ops' hard stops do).

| Band | Global | Verdict |
|---|---|---|
| Strong fit | 4.5-5.0 | Tailor |
| Good fit | 4.0-4.4 | Tailor |
| Stretch | 3.0-3.9 | Tailor, with the gaps in view |
| Weak fit | below 3.0 | Flagged in the Tailor / Skip question |
| Any band with a Hard blocker | | Flagged in the Tailor / Skip question |

## Rules for the tailoring agent

1. Score once per tailor, after /tailor step 2 (selecting from master) and before the step 3 diff, from the JD text, master, and `workspace/profile.md` only.
2. Never research outside the posting for any dimension: no visa-sponsorship history, salary data, company reviews, or news. If the JD is silent on something, it is not a blocker.
3. Never score compensation, and never let pay, location, or company prestige move the number.
4. Judge Role fit from the JD's described work, never its title, and say in the rationale which duties matched and which didn't.
5. Every dimension gets a one-line rationale citing evidence: requirement counts for CV match, matched and unmatched duties for Role fit, the years or level signals for Seniority, and a short quote of the JD's wording for any blocker.
6. Post the score card on its own, before the fact inventory and the step 3 diff, in this shape:
   ```
   Fit score: 3.9 / 5  (Stretch)
   CV match     4  14 of 17 weighted requirements covered, gaps in Tableau and SQL
   Role fit     4  forecasting and reporting match, the vendor management is new
   Seniority    3  asks 3-5 years, master shows about 2
   Blockers     None
   ```
7. Every score stops for one choice question (`Fit` header) before any diff work: **Tailor** (go on to the fact inventory, diff, and gates) / **Skip** (stop here, nothing is written). A Weak fit or a Hard blocker is called out in the question text, but the choice is asked for every band.
8. A score never changes what the resume claims. It informs whether to tailor, and the gaps it finds feed Gate 2 as usual.
9. Record the score card in `resume-diff.md` under `### Fit score`.
10. If `workspace/profile.md` is missing, treat sponsorship and clearance wording as Soft, say the blocker check ran without a profile, and suggest `/setup` to answer its work-authorization questions.
11. Nothing in this page is field-specific: requirements, duties, and level signals are read from whatever field the JD is in.
