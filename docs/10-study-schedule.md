# 10 — Study Schedule (part-time, 14 h/week)

> **When:** every day, **4:00–6:00 PM Damascus time**, 2 hours a day, **14 hours a week**.
> **Start:** Monday 14 December 2026. **Planned finish:** Saturday 26 August 2028 (89 weeks).
> **Order:** the same as [02-roadmap-timeline.md](02-roadmap-timeline.md). That roadmap assumes 30 h/week, so at 14 h/week **each phase takes about 1.7× as long**.
>
> 📅 **Calendar:** the 4–6 PM sessions are already on your Google Calendar as recurring events, with a phone reminder 15 minutes before (3:45 PM). When the reminder goes off, open this repo and check today's line in your weekly log.

Track your progress in [`progress/README.md`](../progress/README.md): the phase overview, the week-by-week tracker, and your weekly logs.

---

## 1. The weekly rhythm (Sunday → Saturday)

Every week has the same shape, so you never have to decide what to do. You only look at *which topic* this week is about.

| Day | 4:00–6:00 PM | Hours |
|---|---|---|
| **Sun** | 📘 **Learn**: start this week's topic (course, docs, lectures) | 2 h learn |
| **Mon** | 🧩 **DSA** (1 problem, 30 min) + 📘 **Learn** | 0.5 h DSA + 1.5 h learn |
| **Tue** | 🔨 **Build**: work on the phase project | 2 h build |
| **Wed** | 🧩 **DSA** (1 problem, 30 min) + 📘 **Learn** | 0.5 h DSA + 1.5 h learn |
| **Thu** | 🔨 **Build**: work on the phase project | 2 h build |
| **Fri** | 📖 **Read** the reading-track book (1 h) + 📝 **Weekly review** (1 h) | 1 h read + 1 h review |
| **Sat** | 🧩 **DSA** (1 problem, 30 min) + 🔨 **Build** | 0.5 h DSA + 1.5 h build |

**Per week:** 5 h learn · 5.5 h build · 1.5 h DSA (3 problems) · 1 h reading · 1 h review = **14 h**.

### Friday weekly review (1 hour)
1. Fill in this week's log in `progress/week-NN.md` (what you did, what you learned, where you got stuck).
2. Tick what you can now do in [06-skills-checklist.md](06-skills-checklist.md).
3. Update the tracker in [`progress/README.md`](../progress/README.md): mark the week ✅ and update the DSA count.
4. Create next week's log from the [template](../progress/weekly-log-template.md) and write next week's plan in it.
5. Commit everything on a branch, open a pull request, and merge it. (From Week 3 on, once you know Git.)

### Rules for this pace
- **A missed day is fine; a missed week is not.** If you miss a session, do the most important part (usually Build) on the next day. Don't try to do two sessions in one day.
- **Behind by more than 2 weeks?** Cut scope in the current project (skip stretch goals) instead of skipping a topic. Note it in your log.
- **Ahead of schedule?** Do a project stretch goal, not the next phase. Depth matters more than speed.
- **In the first 3 weeks the DSA slot is a warm-up** (easy problems in Python). The real NeetCode roadmap starts in Phase 1, as in the roadmap.
- **Start applying for jobs at schedule week 41** (end of Phase 3, about 25 Sep 2027) lightly, and at full volume after Phase 5 (about 11 Mar 2028), as in [09-job-search-strategy.md](09-job-search-strategy.md).

---

## 2. Phases on the calendar

| Phase | Focus | Roadmap weeks | Schedule weeks (count) | Starts | Ends |
|---|---|---|---|---|---|
| **P0** | Git & tooling | 1–2 | 1–3 (3) | 14 Dec 2026 | 2 Jan 2027 |
| **P1** | SWE fundamentals | 3–8 | 4–13 (10) | 3 Jan 2027 | 13 Mar 2027 |
| **P2** | Back-end | 9–16 | 14–27 (14) | 14 Mar 2027 | 19 Jun 2027 |
| **P3** | AI engineering | 17–24 | 28–41 (14) | 20 Jun 2027 | 25 Sep 2027 |
| **P4** | Front-end | 25–31 | 42–53 (12) | 26 Sep 2027 | 18 Dec 2027 |
| **P5** | Cloud & MLOps | 32–38 | 54–65 (12) | 19 Dec 2027 | 11 Mar 2028 |
| **P6** | System design | 39–44 | 66–75 (10) | 12 Mar 2028 | 20 May 2028 |
| **P7** | Capstone & job hunt | 45–52 | 76–89 (14) | 21 May 2028 | 26 Aug 2028 |

*Schedule week 1 is short: it runs Monday 14 Dec to Saturday 19 Dec. Every later week runs Sunday to Saturday.*

---

## 3. Every roadmap week on the calendar

Each row is one week of [02-roadmap-timeline.md](02-roadmap-timeline.md). "Schedule weeks" are the weeks of this part-time plan, the same numbers as in the [progress tracker](../progress/README.md#week-by-week-tracker). Most roadmap weeks take 2 schedule weeks; a few take 1.

| Roadmap week | Phase | Topic | Schedule weeks | Dates |
|---|---|---|---|---|
| 1 | P0 | Terminal & environment | 1–2 | 14 Dec 2026 → 26 Dec 2026 |
| 2 | P0 | Git & GitHub (P0 project) | 3 | 27 Dec 2026 → 2 Jan 2027 |
| 3 | P1 | Professional Python project setup | 4–5 | 3 Jan 2027 → 16 Jan 2027 |
| 4 | P1 | Testing & code quality | 6–7 | 17 Jan 2027 → 30 Jan 2027 |
| 5 | P1 | SQL & databases | 8 | 31 Jan 2027 → 6 Feb 2027 |
| 6 | P1 | How the web works (HTTP, networking, concurrency) | 9–10 | 7 Feb 2027 → 20 Feb 2027 |
| 7 | P1 | Ship P1 Paper Radar (part 1) | 11–12 | 21 Feb 2027 → 6 Mar 2027 |
| 8 | P1 | Ship P1 Paper Radar (part 2, CI) | 13 | 7 Mar 2027 → 13 Mar 2027 |
| 9 | P2 | APIs & FastAPI | 14–15 | 14 Mar 2027 → 27 Mar 2027 |
| 10 | P2 | PostgreSQL for real | 16–17 | 28 Mar 2027 → 10 Apr 2027 |
| 11 | P2 | Auth & security | 18–19 | 11 Apr 2027 → 24 Apr 2027 |
| 12 | P2 | Docker & Docker Compose | 20 | 25 Apr 2027 → 1 May 2027 |
| 13 | P2 | Async, caching, background jobs, files | 21–22 | 2 May 2027 → 15 May 2027 |
| 14 | P2 | Back-end testing & observability | 23–24 | 16 May 2027 → 29 May 2027 |
| 15 | P2 | Ship P2 DocVault (deploy) | 25–26 | 30 May 2027 → 12 Jun 2027 |
| 16 | P2 | Ship P2 DocVault (finish) | 27 | 13 Jun 2027 → 19 Jun 2027 |
| 17 | P3 | LLM foundations | 28–29 | 20 Jun 2027 → 3 Jul 2027 |
| 18 | P3 | LLM APIs like a professional | 30–31 | 4 Jul 2027 → 17 Jul 2027 |
| 19 | P3 | Embeddings & vector search | 32–33 | 18 Jul 2027 → 31 Jul 2027 |
| 20 | P3 | Build RAG end to end (P3 core) | 34 | 1 Aug 2027 → 7 Aug 2027 |
| 21 | P3 | Evals & observability | 35–36 | 8 Aug 2027 → 21 Aug 2027 |
| 22 | P3 | Agents | 37–38 | 22 Aug 2027 → 4 Sep 2027 |
| 23 | P3 | MCP & AI security | 39–40 | 5 Sep 2027 → 18 Sep 2027 |
| 24 | P3 | Ship P3 + P4, start applying | 41 | 19 Sep 2027 → 25 Sep 2027 |
| 25 | P4 | HTML & CSS | 42–43 | 26 Sep 2027 → 9 Oct 2027 |
| 26 | P4 | JavaScript | 44–45 | 10 Oct 2027 → 23 Oct 2027 |
| 27 | P4 | TypeScript | 46–47 | 24 Oct 2027 → 6 Nov 2027 |
| 28 | P4 | React | 48 | 7 Nov 2027 → 13 Nov 2027 |
| 29 | P4 | Next.js & modern UI | 49–50 | 14 Nov 2027 → 27 Nov 2027 |
| 30 | P4 | Ship P5 (part 1) | 51–52 | 28 Nov 2027 → 11 Dec 2027 |
| 31 | P4 | Ship P5 (part 2) | 53 | 12 Dec 2027 → 18 Dec 2027 |
| 32 | P5 | Cloud fundamentals (AWS) | 54–55 | 19 Dec 2027 → 1 Jan 2028 |
| 33 | P5 | Infrastructure as Code (Terraform) | 56–57 | 2 Jan 2028 → 15 Jan 2028 |
| 34 | P5 | CI/CD & Kubernetes basics | 58–59 | 16 Jan 2028 → 29 Jan 2028 |
| 35 | P5 | Fine-tuning | 60 | 30 Jan 2028 → 5 Feb 2028 |
| 36 | P5 | Model serving & inference optimization | 61–62 | 6 Feb 2028 → 19 Feb 2028 |
| 37 | P5 | Monitoring & LLMOps | 63–64 | 20 Feb 2028 → 4 Mar 2028 |
| 38 | P5 | Ship P6, apply at full volume | 65 | 5 Mar 2028 → 11 Mar 2028 |
| 39 | P6 | System design building blocks | 66–67 | 12 Mar 2028 → 25 Mar 2028 |
| 40 | P6 | Interview framework & the classics | 68–69 | 26 Mar 2028 → 8 Apr 2028 |
| 41 | P6 | Practice + build P7 SnapLink | 70 | 9 Apr 2028 → 15 Apr 2028 |
| 42 | P6 | ML system design | 71–72 | 16 Apr 2028 → 29 Apr 2028 |
| 43 | P6 | GenAI / LLM system design | 73–74 | 30 Apr 2028 → 13 May 2028 |
| 44 | P6 | Mock interviews | 75 | 14 May 2028 → 20 May 2028 |
| 45 | P7 | Capstone P8 (1/5) | 76–77 | 21 May 2028 → 3 Jun 2028 |
| 46 | P7 | Capstone P8 (2/5) | 78–79 | 4 Jun 2028 → 17 Jun 2028 |
| 47 | P7 | Capstone P8 (3/5) | 80–81 | 18 Jun 2028 → 1 Jul 2028 |
| 48 | P7 | Capstone P8 (4/5) | 82 | 2 Jul 2028 → 8 Jul 2028 |
| 49 | P7 | Capstone P8 (5/5) | 83–84 | 9 Jul 2028 → 22 Jul 2028 |
| 50 | P7 | Interview sprint & buffer (1/3) | 85–86 | 23 Jul 2028 → 5 Aug 2028 |
| 51 | P7 | Interview sprint & buffer (2/3) | 87–88 | 6 Aug 2028 → 19 Aug 2028 |
| 52 | P7 | Interview sprint & buffer (3/3) | 89 | 20 Aug 2028 → 26 Aug 2028 |

---

## 4. Phase 0, day by day (14 Dec 2026 – 2 Jan 2027)

Goal of these 3 weeks: a working setup, comfort in the terminal, and everyday Git and GitHub. Details and links are in [Phase 0 of the roadmap](02-roadmap-timeline.md#phase-0--developer-tooling-git-terminal-setup-weeks-12), [08-tools-and-setup.md](08-tools-and-setup.md) and [07-git-github-guide.md](07-git-github-guide.md). The same plan, with checkboxes, is in [`progress/week-01.md`](../progress/week-01.md), [`week-02.md`](../progress/week-02.md) and [`week-03.md`](../progress/week-03.md).

### Week 1 — Mon 14 Dec → Sat 19 Dec 2026 · Machine setup and the terminal

| Day | Slot | Plan |
|---|---|---|
| **Mon 14 Dec** | Setup (whole session) | **Machine setup.** Install **WSL2 + Ubuntu** ([08 §1](08-tools-and-setup.md#1-operating-system)). Install **VS Code** and tick **Add to PATH** during setup. Install the VS Code **WSL** extension. In Ubuntu: `sudo apt update && sudo apt install git`, then `git config --global user.name` / `user.email` ([07 §2](07-git-github-guide.md#2-one-time-setup)). ✅ Done when `code .` opens a folder from the Ubuntu terminal. |
| **Tue 15 Dec** | Build | Finish setup: create an **SSH key** and add it to GitHub ([07 §2](07-git-github-guide.md#2-one-time-setup)). **Clone this repo inside Ubuntu** (`~/learning-path`) and open it with `code .`. Install **uv** ([docs.astral.sh/uv](https://docs.astral.sh/uv/)). |
| **Wed 16 Dec** | DSA + Learn | DSA warm-up: create a LeetCode account and solve *Two Sum* in Python. Learn: [Missing Semester](https://missing.csail.mit.edu/), lecture 1 *Introduction to the Shell*, with its exercises. |
| **Thu 17 Dec** | Build | Make a `~/playground` folder and practise `cd ls pwd mkdir cp mv rm cat less head tail grep find`. Play [OverTheWire Bandit](https://overthewire.org/wargames/bandit/) levels 0–5. |
| **Fri 18 Dec** | Read + Review | Read: *The Linux Command Line* (free online), Part 1, chapters 1–5. Review: fill in `progress/week-01.md` (just save the file; you'll commit it in Week 3), tick what you can do in [skills checklist §1](06-skills-checklist.md#1-tools-and-workflow). |
| **Sat 19 Dec** | DSA + Build | DSA warm-up: *Contains Duplicate*. Build: Bandit levels 6–10. |

### Week 2 — Sun 20 Dec → Sat 26 Dec 2026 · Terminal and first steps with Git

| Day | Slot | Plan |
|---|---|---|
| **Sun 20 Dec** | Learn | Missing Semester: *Command-line Environment* (job control, environment variables, SSH, dotfiles). |
| **Mon 21 Dec** | DSA + Learn | DSA warm-up: *Valid Anagram*. Learn: Missing Semester *Development Environment and Tools*; basic `nano` and enough `vim` to edit and quit. |
| **Tue 22 Dec** | Build | Write your first Bash script, e.g. `today.sh` that creates a dated notes file. `chmod +x`, put it on your `PATH`. Bandit levels 11–13. |
| **Wed 23 Dec** | DSA + Learn | DSA warm-up: *Valid Palindrome*. Learn: read [07-git-github-guide.md](07-git-github-guide.md) §1–4 (mental model, setup, daily workflow, commit messages). |
| **Thu 24 Dec** | Build | Bandit levels 14–15. Create your **`dotfiles` repo** on GitHub: `git init`, add your `.bashrc`/`.gitconfig`, commit, `git remote add`, push. Your first real repo. |
| **Fri 25 Dec** | Read + Review | Read: *Pro Git* chapters 1–2. Review: fill in `progress/week-02.md` (save it locally), tick [checklist §1](06-skills-checklist.md#1-tools-and-workflow). |
| **Sat 26 Dec** | DSA + Build | DSA warm-up: *Best Time to Buy and Sell Stock*. Build: [Learn Git Branching](https://learngitbranching.js.org/), the *Introduction Sequence*. |

### Week 3 — Sun 27 Dec 2026 → Sat 2 Jan 2027 · Git and GitHub, Project P0

| Day | Slot | Plan |
|---|---|---|
| **Sun 27 Dec** | Learn | Missing Semester: *Version Control (Git)*. *Pro Git* chapter 3 (branching). |
| **Mon 28 Dec** | DSA + Learn | DSA warm-up: *Merge Two Sorted Lists*. Learn: Learn Git Branching, the rest of *Main* and the *Remote* levels. |
| **Tue 29 Dec** | Build | Git guide [exercises 1–2](07-git-github-guide.md#10-exercises-using-this-repository): your **first pull request**, committing your Week 1 and Week 2 logs. Then exercise 3: tick the Git skills you've learned. |
| **Wed 30 Dec** | DSA + Learn | DSA warm-up: *Maximum Subarray*. Learn: Git guide §5–7 (branches and PRs, merge conflicts, undoing things). GitHub Skills: *Resolve merge conflicts*. |
| **Thu 31 Dec** | Build | Git guide exercises 4–6 (conflict on purpose, undo safely, interactive rebase). Create your **GitHub profile README** (Project P0). |
| **Fri 1 Jan** | Read + Review | Read: *Pro Git* chapter 6 (GitHub). Review: take the **[Phase 0 exit test](02-roadmap-timeline.md#phase-0--developer-tooling-git-terminal-setup-weeks-12)**, fill in `week-03.md`, tick [checklist §2](06-skills-checklist.md#2-git-and-github), mark P0 in the [progress overview](../progress/README.md#phase-overview), and create `week-04.md` from the template. Commit it all through a PR. *(New Year's Day: if you take it off, do this on Saturday.)* |
| **Sat 2 Jan** | DSA + Build | DSA warm-up: *Climbing Stairs*. Build: Git guide exercise 7 (your first GitHub Actions workflow). Check P0's ["done when"](04-projects.md#p0--learning-log--github-profile). |

**From Week 4 (Sun 3 Jan 2027):** Phase 1 begins. Plan each week on Friday: open the roadmap week shown in [section 3](#3-every-roadmap-week-on-the-calendar), spread its items over the Learn and Build slots, and write them into next week's log.
