# Kaabil — Skill, Not College Name

**Incursion 2027 · FINAL HOUR track · PS FH-4 "Proof Over Pedigree"**
Team **abhiyadavj2006** — Abhi Yadav (Leader) · Tejasvi Yadav · Himratna Patel · Piyush Giri
Goel Institute of Technology and Management, Lucknow

## Problem
The college name decides who gets seen — not the skill. 13% of graduates are unemployed (20.4% of graduate women) vs a 3.2% national rate; 83% of engineering students leave college without any job or internship offer; tier-2 vs tier-3 college changed callbacks by −0.22 pp — nothing. No system lets a graduate prove skill blind.

## Solution — prove it, judge it blind, trust it
1. **Prove it** — a real-task assessment from a real job posting (fix a bug, build a feature), on a low-end phone, in Hindi or English. No résumé is uploaded to apply.
2. **Judge it blind** — name, college and marks stay hidden until after scoring. A structured rubric scores the work; the employer sees anonymised evidence, a calibrated score and a reason to shortlist. Reveal only after shortlisting, and every reveal is logged.
3. **Trust it** — authenticity without AI-text detection alone: task-specific validation, a short live walk-through, human review of any flag. A suspicious submission is flagged — never auto-rejected (detectors falsely flag non-native English at 61.3% on average, Stanford).

## Prototype (this repo)
A working web prototype of the full flow — open `index.html` or the live demo: **https://kaabil-mu.vercel.app**

- **Candidate flow** — Hindi/English toggle, real task (fix the double-coupon cart bug), solution runs against 5 hidden tests **live in the browser**, structured rubric score (Correctness /40, Edge cases /30, Explanation /30). Identity fields are kept apart from work.
- **Employer blind shortlist** — anonymised candidates ranked by blind score with evidence and "why shortlist"; identity reveals only on shortlist, with a reveal log.
- **Baseline comparison** — blind shortlist vs the résumé college-name filter, side by side.
- **Bias audit panel** — shortlist composition by college tier, gender, language (pilot targets/precedents, never claimed results).
- **Human-review queue** — authenticity flags with walk-through status; no auto-rejection.

Demo candidates are synthetic; the candidate's own submission is scored by the real rubric run in-browser.

## Architecture (production design from Round 1 deck)
React PWA (Hindi/English, offline-tolerant) → Flask API (auth, blind scoring) → Supabase (Postgres + Auth, identity stored apart from work). LLM only explains scores and translates task text — never scores, never detects. Deployed on Vercel free tier.

## Roadmap
- Dec 2026 — Round 1 deck (submitted 8 Dec, shortlisted 27 Dec)
- 27–31 Dec 2026 — Round 2 working prototype + 3–5 min demo video + this repo
- Jan 2027 — Pilot: 100 candidates + 5 employers, one tier-2 city (Lucknow); measure the shortlist flip
- Beyond — more languages (Bhashini-ready), more roles, published bias audits

## Run locally
```bash
python3 -m http.server 8000   # then open http://localhost:8000
```
No build step, no dependencies.
