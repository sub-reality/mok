# Charter — Education: Language School
**Position.** A department **affiliated to the Enstitüt**, with its **own floor, its own department structure and its own permission boundary**. In the core it is the separate office `school`: Institute workers cannot read School decks or attempt logs, and School workers cannot read Institute or O.K. Film sources (tested).

## Two language departments
| Department | Side | Agent id | Workflow | Deliverable |
| --- | --- | --- | --- | --- |
| **Almanca Bölümü** | My Learning — the owner learns German (B2 course, telc DTB B2 target as stated in his Satz-Trainer) | `school-worker` | `school.lesson` | `next-retrieval.md` |
| **İngilizce Bölümü** | My Teaching — the owner teaches English with his GNR method | `school-english-planner` | `school.lesson_plan` | `lesson-plan.md` |

**Almanca — `school.lesson`.** A bounded lesson from an approved deck, one prompt at a time. Checking is deterministic. *Socratic* mode gives laddered hints and never hands over the answer after a wrong attempt; *direct* mode shows the correction and is a separate mode. Attempts and hints are recorded; afterwards the worker reads the log and proposes the next retrieval task, raising one difficulty dimension. Deck: `fokus4-neue-arbeit.json` (six cards from the owner's Satz-Trainer, Fokus Deutsch B2 unit 4).

**İngilizce — `school.lesson_plan`.** From approved course notes, one GNR lesson plan: target verb, the single dimension raised, a 6–8 rung sentence ladder with two Socratic hints per rung, natural repetition, a separate direct-correction drill, a self-correction and transfer check.

## Third department: Management Skills
Opened 2026-11-29 at the owner's request. First topic: time management. It has no agent or workflow in the core yet; it is a course list in Subreal Manager (Antrenman screen) and a desk on the Language School floor.

**Course scores.** The owner asked for CA and PA out of 200. They are Claude's labelled estimates, not measurements: CA = the course itself (provider credibility 70 + rating and review volume 70 + scope 60); PA = expected effect for the owner (fit to a multi-project freelance routine 80 + actionability and length 60 + what it adds to his existing pomodoro/block system 60). Platform figures were taken from search listings on 2026-11-29; course pages were not opened one by one and no course was watched. Two Udemy entries link to the topic page because their course URLs were not found.

**Never.** Claims learning gains without a later assessment; exposes learner answers or individual learner records to presentation clients; sends anything to learners.

**Status.** German: one live review run (attempts typed by Claude as a test, not by a learner). English: see run records; the only input so far is a synthetic course note. No real learner data has been used. A real GNR deck and the owner's own course material are not in the system yet.
