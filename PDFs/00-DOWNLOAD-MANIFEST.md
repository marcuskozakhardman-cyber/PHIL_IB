# PDF Download Manifest

Generated 2026-04-29.

This folder contains every IB Philosophy resource that could be programmatically downloaded, plus a clear list of the few that **require a logged-in browser** to grab manually.

## Auto-downloaded ✅ (24 source PDFs + 23 note PDFs = 47 total)

### `Official-IB/`
*Empty.* The official IB CDN (`ibo.org`, `cloudflare`) blocks all automated downloads via a JavaScript challenge. **Three IBO PDFs must be downloaded manually** — see "Manual Download Required" below.

### `Specimens-Markschemes/` (2.7 MB — 5 files)
| File | Size | Source |
|---|---|---|
| `papacambridge_paper_1_HLSL_markscheme.pdf` | 1.16 MB | Papacambridge |
| `papacambridge_paper_1_SL_question.pdf` | 697 KB | Papacambridge |
| `papacambridge_paper_2_HLSL_markscheme.pdf` | 515 KB | Papacambridge |
| `xtremepapers_2017_May_HL_p1.pdf` | 222 KB | Xtreme Papers — actual exam paper |
| `xtremepapers_2021_May_p1_HLSL_markscheme.pdf` | 135 KB | Xtreme Papers |

### `BHS-IB-Phil-school-resources/` (14.5 MB — 19 files)
**The Ethics + Political Philosophy curated reading list from a real IB school site.**

| # | File | Theme |
|---|---|---|
| 01 | what-is-morality.pdf | Ethics |
| 02 | kant-moral-rules.pdf | Ethics |
| 03 | kant-and-respect-for-persons.pdf | Ethics |
| 04 | hume-and-kant.pdf | Ethics |
| 05 | feminism-and-ethics.pdf | Ethics |
| 06 | doctor-assisted-suicide.pdf | Ethics (applied) |
| 07 | four-schools-human-rights.pdf | Political Phil |
| 08 | letter-on-toleration-locke.pdf | Political Phil |
| 09 | justice-for-animals.pdf | Both |
| 10 | marx-practical-philosophy.pdf | Political Phil |
| 11 | agency-and-human-rights.pdf | Political Phil |
| 12 | realistic-political-philosophy.pdf | Political Phil |
| 13 | hegel-and-human-rights.pdf | Political Phil |
| 14 | may-2014-paper-1.pdf | Past paper |
| 15 | sample-HL-paper-1-2018.pdf | Past paper |
| 16 | paper-1-rubric-section-A.pdf | Markscheme rubric (Core) |
| 17 | paper-1-rubric-section-B.pdf | **Markscheme rubric — Ethics + Political Phil** ★ |
| 18 | kants-theory-of-justice.docx | Political Phil (Word doc) |
| 19 | human-rights-justice-equality.docx | Political Phil (Word doc) |

### `Notes-as-PDF/` (23 files, all your scraped + synthesized notes converted to PDF)
Mirrors the source folder structure. Drop these into Claude cowork alongside the source PDFs.

Highest-priority files in this folder:
- `04-Study-Notes/theme-ethics.pdf` (262 KB) — your theme #1
- `04-Study-Notes/theme-political-philosophy.pdf` (254 KB) — your theme #2
- `INDEX.pdf` (373 KB) — master prompt + reading order for cowork
- `03-Exam-Strategy/tutorchase-sl-notes.pdf` (126 KB) — Core Theme deep notes
- `03-Exam-Strategy/lanterna-ultimate-guide.pdf` (117 KB) — exam technique
- `04-Study-Notes/topibtutors.pdf` (178 KB) — overall reference

---

## Manual download required 📥

Three sites use anti-bot protection that blocks `curl` / `WebFetch`. Open each in your **logged-in browser** and save into `PDFs/Official-IB/` (or wherever fits).

### IBO Cloudflare-protected PDFs

| URL | Save as |
|---|---|
| https://www.ibo.org/globalassets/new-structure/university-admission/pdfs/dp-philosophy-brief-sl-hl-en.pdf | `Official-IB/dp-philosophy-brief-sl-hl-en.pdf` |
| https://www.ibo.org/globalassets/new-structure/programmes/dp/pdfs/philosophyhl2016englishw.pdf | `Official-IB/philosophy-hl-2016-englishw.pdf` |
| https://www.ibo.org/globalassets/new-structure/programmes/dp/pdfs/philosophysl2016englishw.pdf | `Official-IB/philosophy-sl-2016-englishw.pdf` |

> These are protected by `Cf-Mitigated: challenge` (Cloudflare WAF requiring JS execution). No `curl` flag combination will bypass it. A normal browser visit + Right-click → Save will work.

### Papersdaddy (free login required)

The November 2025 question papers + markschemes are served through a Next.js viewer behind Clerk authentication. **Free account, but must be logged in.**

| URL | Save as |
|---|---|
| https://www.papersdaddy.com/ib/past-papers/individuals-societies/philosophy/2025-november/philosophy-paper-1-hl.pdf | `Past-Papers-Nov-2025/N2025-philosophy-paper-1-HL.pdf` |
| https://www.papersdaddy.com/ib/past-papers/individuals-societies/philosophy/2025-november/philosophy-paper-1-markscheme-hl-sl.pdf | `Past-Papers-Nov-2025/N2025-philosophy-paper-1-markscheme-HLSL.pdf` |
| https://www.papersdaddy.com/ib/past-papers/individuals-societies/philosophy/2025-november/philosophy-paper-2-hl-sl.pdf | `Past-Papers-Nov-2025/N2025-philosophy-paper-2-HLSL.pdf` |
| https://www.papersdaddy.com/ib/past-papers/individuals-societies/philosophy/2025-november/philosophy-paper-2-markscheme-hl-sl.pdf | `Past-Papers-Nov-2025/N2025-philosophy-paper-2-markscheme-HLSL.pdf` |
| https://www.papersdaddy.com/ib/past-papers/individuals-societies/philosophy/2025-november/philosophy-paper-3-hl.pdf | `Past-Papers-Nov-2025/N2025-philosophy-paper-3-HL.pdf` |
| https://www.papersdaddy.com/ib/past-papers/individuals-societies/philosophy/2025-november/philosophy-paper-3-markscheme-hl.pdf | `Past-Papers-Nov-2025/N2025-philosophy-paper-3-markscheme-HL.pdf` |

### Scribd (login wall)

| URL | What it is |
|---|---|
| https://www.scribd.com/document/858149854/Higher-and-Standard-level-Specimen-Papers-with-Markschemes-M2025 | M2025 specimen papers + markschemes |
| https://www.scribd.com/document/718982359/PHILOSOPHY-SPECIMIN-PAPERS-2016 | 2016 specimen papers (older syllabus) |

### docslib (free, no login but DOM-driven)

| URL | What it is |
|---|---|
| https://docslib.org/doc/8254259/ib-philosophy-guide | Philosophy guide mirror |

---

## What to do next

1. **Manual downloads:** Hit the 3 IBO PDFs first (subject briefs are highest-value). Then if time allows, the Nov 2025 papers and the M2025 specimen.
2. **Drop into Claude cowork:** the entire `Philosophy Resources/` folder (PDFs + markdown). Use the master prompt from `INDEX.md` (or `Notes-as-PDF/INDEX.pdf`).
3. **Fill the YAML profile** in INDEX before pasting the prompt — pick your prescribed text, exam session, weak spots, hours/week.

## Total downloaded size

~17.5 MB of source PDFs + ~3 MB of converted notes PDFs = **~20.5 MB** auto-acquired.
