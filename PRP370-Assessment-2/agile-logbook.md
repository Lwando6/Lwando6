# Agile Logbook — CareerCraft

[← Back to PRP370 Assessment 2](./)

## 1. Purpose and evidence approach

This assessment also draws on the existing **CareerCraft Agile Team Logbook, 1 June–30 September 2026** (version 1.0, dated 27 October 2026), which records four initiation weeks and 14 delivery sprints. That source distinguishes documented entries from reconstructed entries and evidence still to verify. Trello was used partially; the source logbook refers to some Trello/taskboard artefacts, but not every sprint has a complete Trello export attached. Screenshots of 12 sprint cards are in the [evidence folder](./evidence/evidence-index.md). That board was reconstructed from the team's sprint plan and records and was not logged live.

This page cross-references the source logbook with the dated CareerCraft GitHub commit history. Commit dates and messages demonstrate recorded code changes; they do not, by themselves, prove a daily stand-up, sprint ceremony, user test or acceptance result. Keep the source logbook's labels: **Documented**, **Reconstructed — confirm with project evidence**, and **To verify**. See the [Sprint Backlog](./sprint-backlog.md) for the 14-sprint index and evidence checklist.

## 2. Dated development records

### 14 September 2026 — Initial platform and core workflows

**Repository evidence:** [CareerCraft commits on 14 September](https://github.com/Lwando6/CareerCraft/commits/main?since=2026-09-14T00:00:00Z&until=2026-09-15T00:00:00Z)

- **Recorded activity:** Initial repository and homepage; core application pages; authentication-related files and Supabase integration; resume editor and payment/subscription flow.
- **Related backlog items:** PB-01, PB-02, PB-09.
- **What this record demonstrates:** The initial product foundation and early focus on user access and career document creation.
- **Planning/stand-up record:** Not present in the commit history.
- **Learning/reflection:** The commits for this day set up the repository, the core pages, authentication files with Supabase, the resume editor and the payment and subscription flow at the same time. I did not keep notes on a specific difficulty, so I am not describing one. What I learned is that sign-in, saving and payments depend on each other, so the foundation has to work before more features are added on top.

### 15 September 2026 — CV workflow and LinkedIn tools

**Repository evidence:**
- [Modular My CV and prompt builder](https://github.com/Lwando6/CareerCraft/commit/e0ff6c914cd4bcacb3db4ac0993ac19db55d5d76)
- [LinkedIn profile audit and post generator](https://github.com/Lwando6/CareerCraft/commit/46c80a12313f50030a488c3f963d38c9bc5418f0)
- [Text-only LinkedIn posts](https://github.com/Lwando6/CareerCraft/commit/a85d0d34ac4d4d6d2ce3ab102aeb9c0cc66078fc)

- **Recorded activity:** Restructuring the CV workflow into modular My CV and prompt-building functionality; adding LinkedIn profile and post-generation tools; supporting text-only post creation.
- **Related backlog items:** PB-02, PB-06, PB-07, PB-08.
- **What this record demonstrates:** Expansion from basic career pages into connected career-development workflows.
- **Planning/stand-up record:** Not present in the commit history.
- **Learning/reflection:** The Tech CV concept was replaced by a modular My CV and a prompt builder, which let the CV be built from separate parts instead of one fixed layout. The LinkedIn profile audit, post generator and text-only posts were added the same day. The commit messages do not record why I made the change, so I am not adding a reason beyond what the commits show.

### 16 September 2026 — Integration refinement and portfolio functionality

**Repository evidence:**
- [CV saving, template access and AI migration](https://github.com/Lwando6/CareerCraft/commit/91b42a0a38bcd0ecf49ea8b1296f174cac0e5169)
- [GitHub projects added to CVs](https://github.com/Lwando6/CareerCraft/commit/8bfe1ebec19e8bc1d96fce0281d71d3e7c080aea)
- [AI integration and error-handling changes](https://github.com/Lwando6/CareerCraft/commit/68acd9cbd17a0e309cd12912083a8166794fec35)

- **Recorded activity:** Changes to CV saving and template access; GitHub project integration; AI provider and error-handling refinements.
- **Related backlog items:** PB-03, PB-04, PB-05, PB-08.
- **What this record demonstrates:** Work on persistence, external integrations and reliability.
- **Planning/stand-up record:** Not present in the commit history.
- **Learning/reflection:** One of the commits changed the AI integration and its error handling, which shows that calls to the AI provider could fail and needed to be handled. I did not keep notes on the specific failure, so I am not describing one. Sprint 13 on the board, "AI provider hardening and error recovery", covers the same area.

### 22 September 2026 — GitHub project selection refinement

**Repository evidence:** [Show selected portfolio projects before adding to CV](https://github.com/Lwando6/CareerCraft/commit/6e428094c0e942fe67107afbdf6bcf1689704dc2)

- **Recorded activity:** A refinement to the GitHub project selection flow.
- **Related backlog item:** PB-05.
- **What this record demonstrates:** Iterative refinement of a user journey rather than treating the first implementation as final.
- **Planning/stand-up record:** Not present in the commit history.
- **Learning/reflection:** Showing the selected projects before adding them lets the user check the choice before it changes their CV. This commit refines the GitHub project feature from 16 September, so the first version was not treated as final. I have no recorded user feedback asking for this change, so this is a need I anticipated, not one I observed.

### 28 September 2026 — Resume options, document generation and subscription access

**Repository evidence:**
- [Subscription access enforcement](https://github.com/Lwando6/CareerCraft/commit/1eda674abfab99b9c89bcb12dbb527c22bb897f1)
- [Custom resume starting option](https://github.com/Lwando6/CareerCraft/commit/5aee2573b4404f2e2a5785fa0f6ce3af665cb8eb)
- [Tiered resume layouts](https://github.com/Lwando6/CareerCraft/commit/0601ba2549b7f82c6f85a95ac5c7557369b2df5)
- [AI career document generation](https://github.com/Lwando6/CareerCraft/commit/b6e97ad52e64c4800dd562c25752cb3e11320e36)

- **Recorded activity:** Subscription entitlement work, custom resume creation options, additional resume layouts and prompt-based career document generation.
- **Related backlog items:** PB-04, PB-08, PB-09.
- **What this record demonstrates:** Continued product expansion and attention to monetisation/access rules.
- **Planning/stand-up record:** Not present in the commit history.
- **Learning/reflection:** These commits add subscription access enforcement together with a custom resume option, tiered layouts and AI document generation, so each new feature also needed an access rule (the live site has Free, Starter and Pro plans). Before release I would test that a free user cannot open paid layouts or features and that a paid user can. That testing is not recorded here.

## 3. Logbook summary

| Date | Recorded development focus | Related backlog items | Evidence |
|---|---|---|---|
| 14 Sep 2026 | Initial platform, authentication, resume editor and subscription flow | PB-01, PB-02, PB-09 | [Commits](https://github.com/Lwando6/CareerCraft/commits/main?since=2026-09-14T00:00:00Z&until=2026-09-15T00:00:00Z) |
| 15 Sep 2026 | Modular CV, prompt builder and LinkedIn tools | PB-02, PB-06, PB-07, PB-08 | [Commits](https://github.com/Lwando6/CareerCraft/commits/main?since=2026-09-15T00:00:00Z&until=2026-09-16T00:00:00Z) |
| 16 Sep 2026 | CV saving, templates, GitHub portfolio and AI refinement | PB-03, PB-04, PB-05, PB-08 | [Commits](https://github.com/Lwando6/CareerCraft/commits/main?since=2026-09-16T00:00:00Z&until=2026-09-17T00:00:00Z) |
| 22 Sep 2026 | GitHub project selection refinement | PB-05 | [Commit](https://github.com/Lwando6/CareerCraft/commit/6e428094c0e942fe67107afbdf6bcf1689704dc2) |
| 28 Sep 2026 | Resume layouts, document generation and subscription access | PB-04, PB-08, PB-09 | [Commits](https://github.com/Lwando6/CareerCraft/commits/main?since=2026-09-28T00:00:00Z&until=2026-09-29T00:00:00Z) |

## 4. Evidence — 10%

The linked Git commits are primary evidence of dated repository changes. To strengthen the portfolio, add screenshots of the working application, actual task-board updates, testing notes and any sprint review/retrospective records that exist.

| Evidence ID | Artefact | What it demonstrates |
|---|---|---|
| AL-E01 | [Full CareerCraft commit history](https://github.com/Lwando6/CareerCraft/commits/main) | Chronology of repository changes. |
| AL-E02 | [15 September modular CV commit](https://github.com/Lwando6/CareerCraft/commit/e0ff6c914cd4bcacb3db4ac0993ac19db55d5d76) | A dated feature change. |
| AL-E03 | [22 September GitHub selection refinement](https://github.com/Lwando6/CareerCraft/commit/6e428094c0e942fe67107afbdf6bcf1689704dc2) | A dated iteration of an existing workflow. |
| AL-E04 | [28 September career document generation](https://github.com/Lwando6/CareerCraft/commit/b6e97ad52e64c4800dd562c25752cb3e11320e36) | A dated implementation milestone. |

## 5. Reflection — 10%

### Reflection

The commit history gives me a timeline of how CareerCraft developed across September 2026. It shows that I worked on several connected product areas and refined features over time. This record is useful because it makes the development process more visible than a final application demonstration alone.

The entries also show why a logbook should capture more than completed code. A commit can show what changed, but it does not explain the original problem, the alternatives considered, the time spent, the blocker encountered or whether the result was tested with a user. Those details are important for understanding my decision-making and learning.

Going forward, I should record the goal before each work session, the tasks selected, the result, any blockers and the next action. I should also keep sprint review and retrospective notes. This would make my planning more transparent and help me compare intended work with actual outcomes.

My Sprint 4 and Sprint 5 stand-up entries are my own record of that work. In Sprint 4 (21 to 24 July 2026) I recorded refining the Trello product backlog with the team and assigning owners, and the problems we met: overlapping tasks, and the need for a shared understanding of the lecturer's recommendations. In Sprint 5 (28 to 31 July 2026) I recorded facilitating sprint planning, presenting the dark prototype to the lecturer on 29 July and hearing that it was too dark and hard to read. I then delegated the colour revision: Lerato researched accessible colours and contrast, Sello updated the CV builder and dashboard screens, Livhuwani updated the job-matching and profile screens, and I coordinated and updated the backlog. The records are the [Sprint 4 taskboard and logbook](./evidence/sprint-04-taskboard-and-logbook.docx) and the [Sprint 5 taskboard and logbook](./evidence/sprint-05-taskboard-and-logbook.docx). What I would do differently is keep the same daily detail for the later technical sprints, so that the logbook explains the decisions behind the commits and not only their dates.

## 6. Retrospective

- **What went well during the development period?** The team delivered the pitch on 15 July. In Sprint 5 we turned the lecturer's feedback into a brighter prototype within the same week (29 to 31 July). The September commits record authentication, CV editing and saving, LinkedIn tools and subscription access.
- **What caused delays or required rework?** Overlapping exam commitments limited rehearsal time before the pitch. Overlapping tasks needed discussion before owners were set in Sprint 4. The dark prototype had to be recoloured in Sprint 5, and shared Figma styles made that slower.
- **Which feature changed most after initial implementation?** The CV workflow. The Tech CV concept was replaced by the modular My CV and prompt builder on 15 September, and CV saving and template access changed on 16 September. The GitHub project selection was refined again on 22 September.
- **What did I learn about breaking work into smaller tasks?** In Sprint 4, work was easier to assign once each backlog item was split into tasks with one owner. The overlaps appeared where tasks had not been split clearly.
- **What one process improvement will I apply next?** I will keep the Trello board and stand-up notes up to date during each sprint, and link each card to its user story and to commit or Figma evidence.

---
[← Portfolio home](./)


## 7. Project-level Agile logbook cross-reference

The source CareerCraft Agile Team Logbook records four initiation weeks followed by 14 delivery sprints. It describes daily coordination, sprint planning, reviews, retrospectives, impediments and evidence fields. The detailed sprint periods, goals and source evidence status are indexed in the [Sprint Backlog](./sprint-backlog.md).

### Source logbook evidence status

| Source classification | Meaning | How it is treated in this portfolio |
|---|---|---|
| Documented | Taken from supplied daily stand-ups, taskboards and sprint walkthroughs. | Retain the original record and attach the referenced evidence where available. |
| Reconstructed | Created from milestone continuity and detailed sprint history. | Confirm wording, owners, dates and evidence with the team before final submission. |
| To verify | An evidence type is identified but the file/link is not embedded. | Add the actual artefact or leave the evidence item clearly outstanding. |

### Trello usage

Trello was used partially. The source logbook references a Trello export and ownership record for the 22 July Sprint 4 backlog-refinement activity. The Sprint 4 card (due 24 July) is attached as [sprint-04.jpg](./evidence/sprint-04.jpg). It does not show activity history, so it does not prove the 22 July date. The Sprint 4 stand-up logbook, with entries for 21 to 24 July including 22 July, is attached as [sprint-04-taskboard-and-logbook.docx](./evidence/sprint-04-taskboard-and-logbook.docx).

See [Trello Evidence — Partial Use](./trello-evidence.md) for the evidence register and upload checklist.

### Team and project context

The source logbook identifies:
- Lwandile Mangali — Product Owner and Project Manager.
- Sello Den Makunyane — Lead Developer and Technical Coordinator.
- Livhuwani Madavha — UX/UI Designer and Front-end Developer.
- Lerato Getrude Motshweni — Business Analyst and Quality Assurance Lead.

These roles match the approved Agile Team Charter (4 May 2026). The names use the spellings confirmed by Lwandile.

### Reflection note

The project logbook and source-code history provide complementary views. The Agile logbook describes planning, collaboration, review and retrospective activity; Git commits provide a separate record of code changes. Connecting the two makes the development process easier to trace, but a code commit should not be treated as proof that a sprint ceremony or user test happened.

My Trello use was partial. I used it to refine the Sprint 4 product backlog and assign owners, and my stand-up entries and taskboard notes are kept in the logbook documents linked above. The blockers I recorded were limited rehearsal time because of overlapping exam commitments, overlapping tasks that needed discussion before ownership was final, and shared Figma styles that made colour updates risky for screens owned by other members. From the planning and review process I learned that the team needs to agree what the lecturer's feedback means before work is assigned.
