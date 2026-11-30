# Job search, automated.

**Agents for the volume. A human for the judgment. Evals for the trust.**

[![evals](https://github.com/YOUR-USERNAME/agentic-job-search/actions/workflows/evals.yml/badge.svg)](.github/workflows/evals.yml)
&nbsp;**[See the visual overview →](https://claude.ai/artifact/CicsEXU3vYzh6SpPnPYay7)**

| 6.35% | 2–5 min | 2–4 → 1 |
|:---:|:---:|:---:|
| interview rate from cold applications<br><sub>8 recruiter screens from 126 applications, in about three weeks</sub> | hands-on time per application, down from an hour or more | fix rounds per resume, before and after the evals |

![System platform stack](docs/img/platform-stack.png)

---

## How it works

**1** data foundation · **4** agents · **1** human. Runs on Claude Opus and Meta's Muse, in under 10 minutes of agent time per job.

| # | Owner | Step | What happens |
|---|---|---|---|
| 01 | Human | Data layer | Tracker, master resume, 3 source resumes, templates, preferences |
| 02 | Claude | Discover | ~1,000 roles a month that clear the fit criteria, from job boards, career sites and LinkedIn connections |
| 03 | Human | Decide | Referral first, apply now, or hold |
| 04 | Muse · Claude | Tailor resume | Muse (Meta's AI agent) for cold applications, Claude for referrals |
| 05 | Evals | Gate | Every check runs on the actual .docx, not the builder's report |
| 06 | Muse · Claude | Apply | Only approved answers; referrals through the referrer's exact link |
| 07 | Claude | Close the loop | Gmail confirmations matched back to the tracker |

Step-by-step diagrams for each run: [docs/architecture.md](docs/architecture.md).

## What's in this repo

```
evals/EVALS.md             48 evals, each written from a real defect (human-readable)
evals/catalog.yaml         the same evals, machine-readable
muse_evals/                the eval runner (python -m muse_evals)
tests/                     a golden resume + one mutation per defect, so every eval is itself tested
skills/                    the two Muse skills: Resume Builder V7, Auto Apply v2 (redacted)
instructions/              the cleaned Claude project instructions + the cleanup changelog
docs/                      architecture, resume builder, apply-from-tracker, diagrams
examples/                  run-report and run-manifest schemas
SETUP.md                   adapt it to your own search: every placeholder, explained
```

## Run the evals

```bash
pip install -r requirements.txt
cp profile.example.yaml profile.local.yaml     # your name, banned strings, fact source
python -m muse_evals resume.docx --master master_resume.txt --profile profile.local.yaml
python -m pytest                               # 40 tests: the evals for the evals
```

A real resume that had already passed the builder's own checks:

```
✗ E31  Blocker  1 figure not in Master  ($5M pilot)
✗ E33  Major    13 numbered-list bullets
✗ E39  Major    stale eBay role line
✓ E35  Blocker  0 hidden equation fragments
✓ E15  Blocker  no unsupported AI claims
…
26 pass · 7 fail · 11 skipped · 4 manual
BLOCKED
```

**Design principles:** check the file, not the agent's story · SKIP is never PASS · facts live in a profile file, not the code · every eval is tested by a mutation that must fail it.

## Why evals

Agents ship defects that look right. Facts drifted ("saved billions" became "saved millions"), a batch "passed 44 checks" with every bullet in the wrong font, a status report claimed eight files were regenerated when none were, and a job post tried prompt injection. Each became an eval. The full stories are on the [visual overview](https://claude.ai/artifact/CicsEXU3vYzh6SpPnPYay7) and in [EVALS.md](evals/EVALS.md).

## Lessons

- **Evals are the spec.** Rewritten around the evals, the instructions got 91% shorter ([changelog](instructions/CLEANUP_CHANGELOG.md)).
- **Don't let the builder grade itself.** Generator and checker shared blind spots; the fix was an independent check on the file.
- **Keep open questions open.** One eval passes only while a discrepancy stays flagged.

## Roadmap

- [ ] Make `muse-evals` a hard gate in both skills (pre-delivery in the builder, pre-upload in auto-apply) — in progress
- [ ] Emit `run_manifest.json` / `run_report.json` on every run so the provenance evals run automatically
- [ ] Render-based checks for orphan lines and summary line counts
- [ ] LLM-judged versions of the 4 manual evals, calibrated against human ratings

---

Built by **Shruti Gautam** · [LinkedIn](https://www.linkedin.com/in/shrutigautam6) · MIT licensed. Personal data is redacted; company names in eval examples are real. Scores are internal simulated estimates, not employer evaluations.
