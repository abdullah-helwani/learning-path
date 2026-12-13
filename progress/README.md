# Progress Tracker

Your study plan in one place: **where you are**, **what each phase needs to finish**, and **a log for every week**.
Schedule: every day 4:00–6:00 PM (Damascus time), 14 h/week, Mon 14 Dec 2026 → Sat 26 Aug 2028. Full schedule: [docs/10-study-schedule.md](../docs/10-study-schedule.md).

## How to track (every Friday, in your review hour)

1. **Weekly log:** fill in `progress/week-NN.md` (what you did, learned, got stuck on).
2. **Skills:** tick what you can now do in [06-skills-checklist.md](../docs/06-skills-checklist.md). Use the sections listed for your phase below.
3. **This page:** mark the week ✅ in the [tracker](#week-by-week-tracker) and update the DSA count. When you pass a phase's exit test, mark the phase ✅.
4. **Next week:** create `week-NN.md` for next week from the [template](weekly-log-template.md) and write its daily plan.
5. **Commit it all through a pull request** (Git practice every week):

```bash
git switch main && git pull
git switch -c log/week-NN
cp progress/weekly-log-template.md progress/week-NN.md   # next week's log
# edit this week's log, next week's plan, this page and the skills checklist
git add progress/ docs/06-skills-checklist.md
git commit -m "docs: week NN review"
git push -u origin log/week-NN
# open a Pull Request on GitHub → review → merge
git switch main && git pull && git branch -d log/week-NN
```

Weeks 1–3 are already created with a day-by-day plan: [week-01.md](week-01.md) · [week-02.md](week-02.md) · [week-03.md](week-03.md). In Weeks 1–2 you only save the files; you commit them in Week 3, once you know Git.

## Current status

- **Current week:** 1 (Mon 14 Dec – Sat 19 Dec 2026) · **Phase:** P0 · **Status:** on track
- **DSA problems solved:** 0 (target: ~150 NeetCode by the end of Phase 5)
- **Projects shipped:** 0 / 9
- **Pull requests merged in this repo:** 0

## Phase overview

Status: ⬜ not started · 🟡 in progress · ✅ exit test passed

| Phase | Schedule weeks | Planned dates | Status | Exit test | Skills checklist sections | Project |
|---|---|---|---|---|---|---|
| **P0** Git & tooling | 1–3 | 14 Dec 2026 – 2 Jan 2027 | 🟡 | [P0 exit test](../docs/02-roadmap-timeline.md#phase-0--developer-tooling-git-terminal-setup-weeks-12) ☐ | [§1 Tools](../docs/06-skills-checklist.md#1-tools-and-workflow), [§2 Git](../docs/06-skills-checklist.md#2-git-and-github) | [P0](../docs/04-projects.md#p0--learning-log--github-profile) ☐ |
| **P1** SWE fundamentals | 4–13 | 3 Jan – 13 Mar 2027 | ⬜ | [P1 exit test](../docs/02-roadmap-timeline.md#phase-1--software-engineering-fundamentals-weeks-38) ☐ | [§3 Python](../docs/06-skills-checklist.md#3-python-engineering-level), [§4 CS & DSA](../docs/06-skills-checklist.md#4-cs-fundamentals-and-dsa), [§5 Databases](../docs/06-skills-checklist.md#5-databases) (SQL) | [P1](../docs/04-projects.md#p1--paper-radar-cli-tested-python-tool) ☐ |
| **P2** Back-end | 14–27 | 14 Mar – 19 Jun 2027 | ⬜ | [P2 exit test](../docs/02-roadmap-timeline.md#phase-2--back-end-engineering-weeks-916) ☐ | [§5 Databases](../docs/06-skills-checklist.md#5-databases), [§6 Back-end](../docs/06-skills-checklist.md#6-back-end) | [P2](../docs/04-projects.md#p2--docvault-api-production-style-rest-api) ☐ |
| **P3** AI engineering | 28–41 | 20 Jun – 25 Sep 2027 | ⬜ | [P3 exit test](../docs/02-roadmap-timeline.md#phase-3--ai-engineering-llms-rag-evals-agents-mcp-weeks-1724) ☐ | [§8 AI engineering](../docs/06-skills-checklist.md#8-ai-engineering) | [P3](../docs/04-projects.md#p3--askmydocs-production-rag-with-evals) ☐ [P4](../docs/04-projects.md#p4--devscout-agent--mcp-server) ☐ |
| **P4** Front-end | 42–53 | 26 Sep – 18 Dec 2027 | ⬜ | [P4 exit test](../docs/02-roadmap-timeline.md#phase-4--front-end-engineering-weeks-2531) ☐ | [§7 Front-end](../docs/06-skills-checklist.md#7-front-end) | [P5](../docs/04-projects.md#p5--full-stack-ai-app-nextjs-front-end-for-p3p4) ☐ |
| **P5** Cloud & MLOps | 54–65 | 19 Dec 2027 – 11 Mar 2028 | ⬜ | [P5 exit test](../docs/02-roadmap-timeline.md#phase-5--cloud-devops-and-mlopsllmops-weeks-3238) ☐ | [§9 Cloud, DevOps, MLOps](../docs/06-skills-checklist.md#9-cloud-devops-and-mlops) | [P6](../docs/04-projects.md#p6--fine-tune-vs-prompt-train-serve-and-compare) ☐ |
| **P6** System design | 66–75 | 12 Mar – 20 May 2028 | ⬜ | [P6 exit test](../docs/02-roadmap-timeline.md#phase-6--system-design-weeks-3944) ☐ | [§10 System design](../docs/06-skills-checklist.md#10-system-design) | [P7](../docs/04-projects.md#p7--snaplink-scalable-url-shortener-with-load-tests) ☐ |
| **P7** Capstone & job hunt | 76–89 | 21 May – 26 Aug 2028 | ⬜ | [Final exit test](../docs/02-roadmap-timeline.md#phase-7--capstone-interviews-and-getting-hired-weeks-4552) ☐ | [§11 Professional](../docs/06-skills-checklist.md#11-professional-skills), [§12 Portfolio](../docs/06-skills-checklist.md#12-portfolio) | [P8](../docs/04-projects.md#p8--capstone-a-real-ai-product-with-real-users) ☐ |

**Milestones:** start applying lightly after schedule week 41 (end of Sep 2027) · full-volume applications after week 65 (Mar 2028) · first open-source PR by week 45.

## Week-by-week tracker

Mark ✅ when the week's log is written and its goals are mostly done. Topic = the [roadmap](../docs/02-roadmap-timeline.md) week you're on.

| Week | Dates | Phase | Roadmap week: topic | Log | Done |
|---|---|---|---|---|---|
| 1 | 14 Dec 2026 – 19 Dec 2026 | P0 | 1: Terminal & environment | `week-01.md` | ☐ |
| 2 | 20 Dec 2026 – 26 Dec 2026 | P0 | 1: Terminal & environment | `week-02.md` | ☐ |
| 3 | 27 Dec 2026 – 2 Jan 2027 | P0 | 2: Git & GitHub (P0 project) | `week-03.md` | ☐ |
| 4 | 3 Jan 2027 – 9 Jan 2027 | P1 | 3: Professional Python project setup | `week-04.md` | ☐ |
| 5 | 10 Jan 2027 – 16 Jan 2027 | P1 | 3: Professional Python project setup | `week-05.md` | ☐ |
| 6 | 17 Jan 2027 – 23 Jan 2027 | P1 | 4: Testing & code quality | `week-06.md` | ☐ |
| 7 | 24 Jan 2027 – 30 Jan 2027 | P1 | 4: Testing & code quality | `week-07.md` | ☐ |
| 8 | 31 Jan 2027 – 6 Feb 2027 | P1 | 5: SQL & databases | `week-08.md` | ☐ |
| 9 | 7 Feb 2027 – 13 Feb 2027 | P1 | 6: How the web works (HTTP, networking, concurrency) | `week-09.md` | ☐ |
| 10 | 14 Feb 2027 – 20 Feb 2027 | P1 | 6: How the web works (HTTP, networking, concurrency) | `week-10.md` | ☐ |
| 11 | 21 Feb 2027 – 27 Feb 2027 | P1 | 7: Ship P1 Paper Radar (part 1) | `week-11.md` | ☐ |
| 12 | 28 Feb 2027 – 6 Mar 2027 | P1 | 7: Ship P1 Paper Radar (part 1) | `week-12.md` | ☐ |
| 13 | 7 Mar 2027 – 13 Mar 2027 | P1 | 8: Ship P1 Paper Radar (part 2, CI) | `week-13.md` | ☐ |
| 14 | 14 Mar 2027 – 20 Mar 2027 | P2 | 9: APIs & FastAPI | `week-14.md` | ☐ |
| 15 | 21 Mar 2027 – 27 Mar 2027 | P2 | 9: APIs & FastAPI | `week-15.md` | ☐ |
| 16 | 28 Mar 2027 – 3 Apr 2027 | P2 | 10: PostgreSQL for real | `week-16.md` | ☐ |
| 17 | 4 Apr 2027 – 10 Apr 2027 | P2 | 10: PostgreSQL for real | `week-17.md` | ☐ |
| 18 | 11 Apr 2027 – 17 Apr 2027 | P2 | 11: Auth & security | `week-18.md` | ☐ |
| 19 | 18 Apr 2027 – 24 Apr 2027 | P2 | 11: Auth & security | `week-19.md` | ☐ |
| 20 | 25 Apr 2027 – 1 May 2027 | P2 | 12: Docker & Docker Compose | `week-20.md` | ☐ |
| 21 | 2 May 2027 – 8 May 2027 | P2 | 13: Async, caching, background jobs, files | `week-21.md` | ☐ |
| 22 | 9 May 2027 – 15 May 2027 | P2 | 13: Async, caching, background jobs, files | `week-22.md` | ☐ |
| 23 | 16 May 2027 – 22 May 2027 | P2 | 14: Back-end testing & observability | `week-23.md` | ☐ |
| 24 | 23 May 2027 – 29 May 2027 | P2 | 14: Back-end testing & observability | `week-24.md` | ☐ |
| 25 | 30 May 2027 – 5 Jun 2027 | P2 | 15: Ship P2 DocVault (deploy) | `week-25.md` | ☐ |
| 26 | 6 Jun 2027 – 12 Jun 2027 | P2 | 15: Ship P2 DocVault (deploy) | `week-26.md` | ☐ |
| 27 | 13 Jun 2027 – 19 Jun 2027 | P2 | 16: Ship P2 DocVault (finish) | `week-27.md` | ☐ |
| 28 | 20 Jun 2027 – 26 Jun 2027 | P3 | 17: LLM foundations | `week-28.md` | ☐ |
| 29 | 27 Jun 2027 – 3 Jul 2027 | P3 | 17: LLM foundations | `week-29.md` | ☐ |
| 30 | 4 Jul 2027 – 10 Jul 2027 | P3 | 18: LLM APIs like a professional | `week-30.md` | ☐ |
| 31 | 11 Jul 2027 – 17 Jul 2027 | P3 | 18: LLM APIs like a professional | `week-31.md` | ☐ |
| 32 | 18 Jul 2027 – 24 Jul 2027 | P3 | 19: Embeddings & vector search | `week-32.md` | ☐ |
| 33 | 25 Jul 2027 – 31 Jul 2027 | P3 | 19: Embeddings & vector search | `week-33.md` | ☐ |
| 34 | 1 Aug 2027 – 7 Aug 2027 | P3 | 20: Build RAG end to end (P3 core) | `week-34.md` | ☐ |
| 35 | 8 Aug 2027 – 14 Aug 2027 | P3 | 21: Evals & observability | `week-35.md` | ☐ |
| 36 | 15 Aug 2027 – 21 Aug 2027 | P3 | 21: Evals & observability | `week-36.md` | ☐ |
| 37 | 22 Aug 2027 – 28 Aug 2027 | P3 | 22: Agents | `week-37.md` | ☐ |
| 38 | 29 Aug 2027 – 4 Sep 2027 | P3 | 22: Agents | `week-38.md` | ☐ |
| 39 | 5 Sep 2027 – 11 Sep 2027 | P3 | 23: MCP & AI security | `week-39.md` | ☐ |
| 40 | 12 Sep 2027 – 18 Sep 2027 | P3 | 23: MCP & AI security | `week-40.md` | ☐ |
| 41 | 19 Sep 2027 – 25 Sep 2027 | P3 | 24: Ship P3 + P4, start applying | `week-41.md` | ☐ |
| 42 | 26 Sep 2027 – 2 Oct 2027 | P4 | 25: HTML & CSS | `week-42.md` | ☐ |
| 43 | 3 Oct 2027 – 9 Oct 2027 | P4 | 25: HTML & CSS | `week-43.md` | ☐ |
| 44 | 10 Oct 2027 – 16 Oct 2027 | P4 | 26: JavaScript | `week-44.md` | ☐ |
| 45 | 17 Oct 2027 – 23 Oct 2027 | P4 | 26: JavaScript | `week-45.md` | ☐ |
| 46 | 24 Oct 2027 – 30 Oct 2027 | P4 | 27: TypeScript | `week-46.md` | ☐ |
| 47 | 31 Oct 2027 – 6 Nov 2027 | P4 | 27: TypeScript | `week-47.md` | ☐ |
| 48 | 7 Nov 2027 – 13 Nov 2027 | P4 | 28: React | `week-48.md` | ☐ |
| 49 | 14 Nov 2027 – 20 Nov 2027 | P4 | 29: Next.js & modern UI | `week-49.md` | ☐ |
| 50 | 21 Nov 2027 – 27 Nov 2027 | P4 | 29: Next.js & modern UI | `week-50.md` | ☐ |
| 51 | 28 Nov 2027 – 4 Dec 2027 | P4 | 30: Ship P5 (part 1) | `week-51.md` | ☐ |
| 52 | 5 Dec 2027 – 11 Dec 2027 | P4 | 30: Ship P5 (part 1) | `week-52.md` | ☐ |
| 53 | 12 Dec 2027 – 18 Dec 2027 | P4 | 31: Ship P5 (part 2) | `week-53.md` | ☐ |
| 54 | 19 Dec 2027 – 25 Dec 2027 | P5 | 32: Cloud fundamentals (AWS) | `week-54.md` | ☐ |
| 55 | 26 Dec 2027 – 1 Jan 2028 | P5 | 32: Cloud fundamentals (AWS) | `week-55.md` | ☐ |
| 56 | 2 Jan 2028 – 8 Jan 2028 | P5 | 33: Infrastructure as Code (Terraform) | `week-56.md` | ☐ |
| 57 | 9 Jan 2028 – 15 Jan 2028 | P5 | 33: Infrastructure as Code (Terraform) | `week-57.md` | ☐ |
| 58 | 16 Jan 2028 – 22 Jan 2028 | P5 | 34: CI/CD & Kubernetes basics | `week-58.md` | ☐ |
| 59 | 23 Jan 2028 – 29 Jan 2028 | P5 | 34: CI/CD & Kubernetes basics | `week-59.md` | ☐ |
| 60 | 30 Jan 2028 – 5 Feb 2028 | P5 | 35: Fine-tuning | `week-60.md` | ☐ |
| 61 | 6 Feb 2028 – 12 Feb 2028 | P5 | 36: Model serving & inference optimization | `week-61.md` | ☐ |
| 62 | 13 Feb 2028 – 19 Feb 2028 | P5 | 36: Model serving & inference optimization | `week-62.md` | ☐ |
| 63 | 20 Feb 2028 – 26 Feb 2028 | P5 | 37: Monitoring & LLMOps | `week-63.md` | ☐ |
| 64 | 27 Feb 2028 – 4 Mar 2028 | P5 | 37: Monitoring & LLMOps | `week-64.md` | ☐ |
| 65 | 5 Mar 2028 – 11 Mar 2028 | P5 | 38: Ship P6, apply at full volume | `week-65.md` | ☐ |
| 66 | 12 Mar 2028 – 18 Mar 2028 | P6 | 39: System design building blocks | `week-66.md` | ☐ |
| 67 | 19 Mar 2028 – 25 Mar 2028 | P6 | 39: System design building blocks | `week-67.md` | ☐ |
| 68 | 26 Mar 2028 – 1 Apr 2028 | P6 | 40: Interview framework & the classics | `week-68.md` | ☐ |
| 69 | 2 Apr 2028 – 8 Apr 2028 | P6 | 40: Interview framework & the classics | `week-69.md` | ☐ |
| 70 | 9 Apr 2028 – 15 Apr 2028 | P6 | 41: Practice + build P7 SnapLink | `week-70.md` | ☐ |
| 71 | 16 Apr 2028 – 22 Apr 2028 | P6 | 42: ML system design | `week-71.md` | ☐ |
| 72 | 23 Apr 2028 – 29 Apr 2028 | P6 | 42: ML system design | `week-72.md` | ☐ |
| 73 | 30 Apr 2028 – 6 May 2028 | P6 | 43: GenAI / LLM system design | `week-73.md` | ☐ |
| 74 | 7 May 2028 – 13 May 2028 | P6 | 43: GenAI / LLM system design | `week-74.md` | ☐ |
| 75 | 14 May 2028 – 20 May 2028 | P6 | 44: Mock interviews | `week-75.md` | ☐ |
| 76 | 21 May 2028 – 27 May 2028 | P7 | 45: Capstone P8 (1/5) | `week-76.md` | ☐ |
| 77 | 28 May 2028 – 3 Jun 2028 | P7 | 45: Capstone P8 (1/5) | `week-77.md` | ☐ |
| 78 | 4 Jun 2028 – 10 Jun 2028 | P7 | 46: Capstone P8 (2/5) | `week-78.md` | ☐ |
| 79 | 11 Jun 2028 – 17 Jun 2028 | P7 | 46: Capstone P8 (2/5) | `week-79.md` | ☐ |
| 80 | 18 Jun 2028 – 24 Jun 2028 | P7 | 47: Capstone P8 (3/5) | `week-80.md` | ☐ |
| 81 | 25 Jun 2028 – 1 Jul 2028 | P7 | 47: Capstone P8 (3/5) | `week-81.md` | ☐ |
| 82 | 2 Jul 2028 – 8 Jul 2028 | P7 | 48: Capstone P8 (4/5) | `week-82.md` | ☐ |
| 83 | 9 Jul 2028 – 15 Jul 2028 | P7 | 49: Capstone P8 (5/5) | `week-83.md` | ☐ |
| 84 | 16 Jul 2028 – 22 Jul 2028 | P7 | 49: Capstone P8 (5/5) | `week-84.md` | ☐ |
| 85 | 23 Jul 2028 – 29 Jul 2028 | P7 | 50: Interview sprint & buffer (1/3) | `week-85.md` | ☐ |
| 86 | 30 Jul 2028 – 5 Aug 2028 | P7 | 50: Interview sprint & buffer (1/3) | `week-86.md` | ☐ |
| 87 | 6 Aug 2028 – 12 Aug 2028 | P7 | 51: Interview sprint & buffer (2/3) | `week-87.md` | ☐ |
| 88 | 13 Aug 2028 – 19 Aug 2028 | P7 | 51: Interview sprint & buffer (2/3) | `week-88.md` | ☐ |
| 89 | 20 Aug 2028 – 26 Aug 2028 | P7 | 52: Interview sprint & buffer (3/3) | `week-89.md` | ☐ |

## Other files that belong here
- `job-ad-analysis.md`: your count of skills from 25 real job ads ([how to do it](../docs/09-job-search-strategy.md#job-ad-analysis))
- `applications.md` (or a spreadsheet): every job application you send and its status
- `system-design/`: one Markdown write-up per system design you practise
- `dsa-notes.md`: patterns and tricks from the problems you solve
