# IB Philosophy — Master Study Reference (For Claude Cowork)

> **Personalized for: HL · Ethics + Political Philosophy**
>
> Drop this entire folder into Claude cowork alongside the prompt at the bottom of this file.

**Compiled:** 2026-04-29
**Sources:** Two scrape rounds via WebFetch + synthesized public IB syllabus knowledge + QCC Pecorino textbook (CC-licensed) chapters.
**Target:** IB Philosophy HL — current syllabus (M2025 examination cycle and onward).

---

## ⚠️ Scrape honesty disclaimer

| Source | Result |
|---|---|
| ibo.org pages | ❌ 403 Forbidden — synthesized from public IB syllabus knowledge |
| Save My Exams | ❌ Returned navigation only (gated/JS-rendered) |
| Clastify (deep articles) | ❌ Login-walled — surface metadata only |
| Lanterna | ✅ Full extraction |
| TutorChase SL Notes | ✅ **Rich Core Theme breakdown** |
| TopIBTutors | ✅ **Rich plain-English overview** |
| Knowt | ✅ Index only (notes login-walled) |
| Eunoia | ✅ Full extraction |
| Thinka.ai | ✅ Structure + prescribed text list |
| PapersDaddy index + Nov 2025 directory | ✅ Full file inventory |
| **bhsibphilosophy.weebly.com** | ✅ HL resources hub (Ethics + Political Phil specific) |
| **Pecorino Ch. 8 Ethics (QCC)** | ✅ **7 sub-chapters scraped — Utilitarianism, Kant, Rawls, Natural Law, Relativism, Teleological, Deontological** |
| **Pecorino Ch. 10 Political Phil (QCC)** | ✅ **3 sub-chapters scraped — main, Group vs Individual, Inequality** |
| All PDFs (papers, markschemes, briefs) | ❌ Binary content — manual download required |

---

## Folder structure

```
Philosophy Resources/
├── INDEX.md                          ← you are here
├── README.md
│
├── 01-Official-IB/
│   ├── ibo-philosophy-page.md        ← synthesized syllabus & assessment
│   ├── ibo-curriculum.md             ← DP framework
│   └── subject-briefs-and-pdfs.md    ← manual PDF download list
│
├── 02-Topic-Guides/
│   ├── savemyexams-topics.md         ← gated; pointer only
│   ├── savemyexams-what-is-ib-philosophy.md
│   ├── clastify-paper1.md
│   ├── clastify-paper1-collection.md
│   └── clastify-philosophy-hub.md
│
├── 03-Exam-Strategy/
│   ├── lanterna-ultimate-guide.md    ★ argument structure & exam technique
│   ├── lanterna-top-tips.md
│   ├── tutorchase-philosophy.md
│   └── tutorchase-sl-notes.md        ★ Being Human deep notes
│
├── 04-Study-Notes/
│   ├── knowt-hl.md
│   ├── knowt-hl-notes.md
│   ├── eunoia-study.md
│   ├── topibtutors.md                ★★ best overall reference
│   ├── thinka-philosophy.md          ★ prescribed text list
│   ├── theme-ethics.md               ★★★ ETHICS — your theme
│   └── theme-political-philosophy.md ★★★ POLITICAL PHIL — your theme
│
└── 05-Specimens-Markschemes/
    ├── specimen-and-markscheme-manifest.md
    └── question-bank-ethics-political.md  ★★★ download list for your themes
```

★★★ = files most directly tied to your themes — read these first

---

## Quick-reference: HL exam structure

| Paper | Time | Marks | Content |
|---|---|---|---|
| **Paper 1** | 2h 30m | 60 | 1 Core (Being Human) + 2 Optionals (= **1 Ethics + 1 Political Philosophy**) |
| **Paper 2** | 1h | 25 | 1 question on prescribed text |
| **Paper 3** | 1h 15m | 20 | Unseen text — philosophy as activity |
| **IA** | 25 marks | — | Philosophical analysis of non-philosophical stimulus (~2000 words) |

**External weighting (HL): P1 35% · P2 25% · P3 20% · IA 20%**

---

## ⚙️ Personalize this YAML before sending to cowork

```yaml
my_profile:
  level: HL                                  # ✅ confirmed
  exam_session: M2026 / N2026 / M2027        # ← TODO: pick
  weeks_until_exam: ___                      # ← TODO
  current_grade_estimate: ___                # ← TODO (honest)
  target_grade: 7

my_curriculum:
  core_theme: Being Human                    # required, all candidates
  optional_themes:                           # ✅ confirmed
    - Ethics
    - Political Philosophy
  prescribed_text: "________"                # ← TODO: ONE text from
                                             # Ayer / Beauvoir / Confucius / Descartes /
                                             # Fanon / Mill / Nietzsche / Nussbaum /
                                             # Ortega y Gasset / Plato (Republic IV-IX) /
                                             # Taylor / Lao Tzu
  ia_status: not started / drafted / submitted
  ia_stimulus: ""

my_weak_spots:
  - "________"                               # ← TODO (e.g., "counterargument integration")
  - "________"
  - "________"

available_study_time_per_week_hours: ___     # ← TODO
```

---

## 📋 Master prompt for Claude cowork

Paste this **after** the personalized `my_profile` block.

```
You have access to the Philosophy Resources folder. The student is HL,
sitting Ethics + Political Philosophy as their two optional themes.

PRIORITY READING (in this order):
1. 04-Study-Notes/theme-ethics.md           ← their theme #1, deeply scraped
2. 04-Study-Notes/theme-political-philosophy.md ← their theme #2, deeply scraped
3. 03-Exam-Strategy/tutorchase-sl-notes.md  ← Core Theme (Being Human) deep notes
4. 03-Exam-Strategy/lanterna-ultimate-guide.md  ← argument structure + exam technique
5. 04-Study-Notes/topibtutors.md            ← assessment + papers overview
6. 04-Study-Notes/thinka-philosophy.md      ← prescribed text list
7. 01-Official-IB/ibo-philosophy-page.md    ← weighting + AOs
8. 05-Specimens-Markschemes/question-bank-ethics-political.md ← past-paper inventory

Files marked "gated" or "synthesized" — treat as supporting context, not authority.

Generate a personalized IB Philosophy HL study guide & exam strategy that
INCLUDES ALL OF THE FOLLOWING:

1. WEEK-BY-WEEK SCHEDULE from today through exam day.
   - Front-load Core Theme (Being Human) — every Paper 1 has it.
   - One concentrated 3-week block for Ethics frameworks (utilitarianism,
     deontology/Kant, Rawls, natural law, relativism — see theme-ethics.md
     for the full set).
   - One concentrated 3-week block for Political Philosophy theories
     (the 8 theories of government, Group vs Individual, Inequality —
     see theme-political-philosophy.md).
   - Weave the prescribed text (Paper 2) revision throughout, with a
     2-week intensive in the final stretch.
   - Dedicate ~10% of total time to Paper 3 (unseen text on philosophy
     as activity — HL-specific).
   - Reserve final 2 weeks for timed past-paper practice + markscheme
     review (per Lanterna's "equal time on markschemes" rule).

2. PER-THEME FRAMEWORKS — for Being Human, Ethics, AND Political Philosophy:
   - 5–8 key questions/debates the theme covers
   - 4–6 named philosophers + their core position in one sentence
   - 3 model thesis statements that could be defended in a Paper 1 essay
   - A 4-paragraph essay skeleton adaptable to any stimulus on the theme
   - For Ethics + Political Philosophy: ALSO build a comparison chart
     showing how to use one theme's frameworks as analytical tools when
     answering questions in the other (see theme-political-philosophy.md
     "Cross-theme moves" section)

3. PRESCRIBED-TEXT MASTERY PLAN for the chosen text:
   - Ordered reading plan (chapters/sections in priority order)
   - Top 10 quotations to memorize verbatim
   - Top 5 examiner-style questions with bullet-pointed model answers
   - The 3 most likely Paper 2 question patterns for this specific text

4. EXAM-DAY PROTOCOLS for each paper:
   - Time allocation per question (planning vs writing breakdown)
   - Command term decoder ("evaluate" / "discuss" / "to what extent")
   - Stimulus-reading procedure for Paper 1 (image / quote / scenario)
   - Counterargument insertion template
   - Paper 3 (HL): unseen-text reading procedure with 5-step protocol

5. WEAK-SPOT REMEDIATION — for each item in my_weak_spots, give one
   concrete weekly drill (~30 min) targeting it directly.

6. RUTHLESS CHECKLIST for the week of the exam.

FORMAT: clean Markdown with H2 per section. No filler. Be specific and
concrete; cite which scraped file you draw from when relevant. Where
material is thin (savemyexams, clastify deep articles), fall back on
standard IB Philosophy syllabus knowledge and flag the fallback inline.
```

---

## What's still missing (manual user action required)

Three blockers prevent cowork from generating the optimal guide:

1. **Pick your prescribed text.** This is the single largest unknown. Without it, the Paper 2 study plan is generic. Look at the 12 texts in `04-Study-Notes/thinka-philosophy.md` — your school is teaching exactly one. Ask your teacher today.

2. **Download the official PDFs.** Three IB-hosted PDFs and the Nov 2025 question paper + markscheme are blocked from auto-scraping. URLs are in:
   - `01-Official-IB/subject-briefs-and-pdfs.md`
   - `05-Specimens-Markschemes/specimen-and-markscheme-manifest.md`
   - `05-Specimens-Markschemes/question-bank-ethics-political.md`
   Drop them into the cowork conversation alongside this folder.

3. **Fill in the YAML profile** above (exam session, weeks remaining, weak spots, study hours).

---

## Final note on rigor

The **Pecorino chapters** scraped from QCC are the strongest substantive content in this folder — full-textbook-quality treatments of Utilitarianism, Kantian ethics, Rawls, Natural Law, the 8 government theories, and contemporary inequality. They map directly onto the IB Ethics and Political Philosophy syllabuses.

The **bhsibphilosophy.weebly.com** site is essentially a school's curated reading list for the same two themes — the supplementary PDFs (Hume vs Kant, Four Schools of Human Rights, Locke on Toleration, Marx, Hegel) are exactly what your IB teacher would assign.

Combined with the scraped Lanterna exam-technique guide and the past-paper PDFs you'll download manually, this folder gives cowork enough material to generate a guide that's *actually formulaic about your themes*, not generic.
