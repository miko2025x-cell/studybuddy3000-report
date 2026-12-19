# Assistant changelog

## 2026-12-16
- File: assistant/how-i-learn.md
- Changed: "Under 150 words unless I ask for more." → "Under 150 words in total, counting the example, notes and the check question, unless I ask for more."
- Why: the /explain answer on context window was about 210 words, because the example, the glossary note and the check question were treated as extras on top of the limit.

## 2026-12-16
- File: assistant/how-i-learn.md
- Changed: "Under 150 words in total, counting the example, notes and the check question, unless I ask for more." → "Under 150 words in total, counting the example, notes, code blocks and the check question, unless I ask for more. Count the words before you send and cut if over."
- Why: the next /explain answer on context window was still 166 words, because the words were not counted before sending and the code block was treated as extra.

## 2026-12-16
- File: assistant/how-i-learn.md
- Changed: "Under 150 words in total, ... End with one question that checks I understood, then wait." → "Under 100 words in total, ... End with one question that checks I understood, then wait. When I answer that question, say if I was right, correct what was wrong, and ask no new question."
- Why: the answer on skill vs CLAUDE.md was still too long, and every follow-up reply ended with a new check question, so the exchange looped.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "List every open todo, grouped by stage." → "List every open todo, grouped by stage, and write the same list to `Projects/01. studybuddy3000/Report Plan.md`: for each todo, the steps to finish it and the note or file where the evidence will go. Do not link this file from the report, so it stays out of the PDF."
- Why: missing stages and evidence were only listed in the chat, so the plan to finish them was lost after the session.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "today's date and a short list of the 7 stages." → "today's date and a table of contents: one heading link per stage, like `[[#1. Learning habits|1. Learning habits]]`, so it is clickable."
- Changed: "then `...` menu > Export to PDF (A4, include file name off)." → "then export with the Better Export PDF plugin (A4, outline bookmarks on), which keeps the table of contents clickable."
- Why: the table of contents at the top of the report was plain text, not clickable like in Word or Notion, and the built-in PDF export does not keep in-note links.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "current text in a ```text block." → "current text in a ```text block; for a long file such as the changelog, one block per `##` section."
- Also: .obsidian/snippets/report-pdf.css (outside /improve's search, changed with my approval): "img { max-width: 100% !important; break-inside: avoid; }" → "img { width: auto !important; max-width: 100% !important; max-height: 170mm; break-inside: avoid; }" plus "pre { break-inside: auto !important; }".
- Why: the PDF had big empty spaces: tall screenshots and the long changelog block could not fit on the rest of a page and jumped to the next one.

## 2026-12-17
- File: .claude/skills/report/SKILL.md (new script: .claude/skills/report/scripts/split_tall.py)
- Changed: added under Screenshots: "Very tall screenshots (height over 1.4 × width) may be split in two. Three checks, all must pass: 1. Script ... 2. You ... 3. Me ..." (script finds a cut only in plain page background; Claude judges the preview; I approve before `--write`; the original is never changed).
- Why: big empty spaces in the PDF come from tall screenshots, but an automatic split could cut through text, a dialog or a question and its answer. Tests showed a pixel check alone cut through a dialog and separated "File:" from its box, so Claude's visual review and my yes are required too.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: Study Buddy 3000 skill with a hardcoded stage map and paths → universal skill: project file from $ARGUMENTS (ask if empty), stages and deliverables read from the project file, related notes = tagged PR or linked to the project file; output `<project> Report.md` (only what each stage's Deliverables ask for), `<project> Report - Concise.md` (one page, key idea + one piece of evidence per stage) and `<project> Report Plan.md`. "`> [!todo] My judgment`. Do not write my judgments" → "a draft from my evidence only, in a callout `> [!todo] Draft judgment by Claude - rewrite in my words`, listed in the Report Plan".
- Why: the report was too long and too general to see what the project teaches, and the skill only worked for one project. Drafts save time, and the todo callout stops me from exporting them unchecked.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: added "Order in each stage: `### What I did` ... then the evidence, then the judgment. Every piece of evidence has one short lead-in sentence above it."
- Changed: "paste the current text in a ```text block; for a long file such as a changelog, one block per `##` section" → up to ~15 lines in the stage; longer files as 2-3 sentences + max 6 key lines + link to `## Appendix` (`### A<n> <file name>`); in a stage only the changelog entries it is about; table of contents gets an Appendix link.
- Changed: added "Code blocks only for real file text or commands. A log with one line per entry becomes a table."
- Changed: "Every screenshot has a one-line caption in italics under it." → "Open and look at each one before you write about it. ... If it already shows what the deliverable asks, no todo; if not, the todo names exactly what is missing."
- Changed: "Missing evidence: a line `> [!todo] ...` that says exactly what to add." → "short, concrete, first person, about my vault ... Never copy wording from the project file. Steps go only to the Report Plan."
- Changed: added own task stage: draft task sentence and why skill/rule/file in the Draft judgment callout, never invent a test.
- Changed (concise): "Then one piece of evidence" → "Then one short line on what the evidence shows, and one piece of evidence".
- Why: the report was cut too far (Stage 2 was only a screenshot, no context), long file texts in the middle made it hard to read, the Learning Log as a code block did not wrap in the PDF, and todos copied the project file's wording and a todo was added for a screenshot that already showed what was asked.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "Order in each stage: `### What I did` (1-3 sentences in first person, ...), then the evidence, then the judgment." → "Order in each stage: `### In plain words` (2-3 simple sentences: what this is and why it matters, for a friend with no IT background; no jargon, or explain the term in the same sentence; built from the stage's key idea in the concise version, in a callout that starts with `> [!todo] Draft plain words by Claude - rewrite in my words`), then `### What I did` (...), then the evidence, then the judgment."
- Why: the expanded report jumped straight into what I did, so a reader without IT background could not tell what an assistant, CLAUDE.md or a skill is and why it matters. The key idea lines in the concise version already worked well for that.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "Changes to this /report skill go to the stage about my own task or tool, if the project has one." → "Changes to this /report skill get no section in the report (no "Changes to /report" in any stage); only the full changelog in the appendix lists them."
- Changed: "and a link like `[[#A1 CLAUDE.md|full text: Appendix A1]]`." → "and a link like `[[#A1 CLAUDE.md|full text: Appendix A1]]` on the first line under the file's heading, before the sentences."
- Why: the "Changes to /report" section made Stage 6 long and was not a deliverable, and the appendix link sat under the excerpt, where I saw it only after reading; it belongs right under the heading.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "built from the stage's key idea in the concise version, in a callout that starts with `> [!todo] Draft plain words by Claude - rewrite in my words`), then" → "built from the stage's key idea in the concise version, as plain text with no callout; I review it myself), then"
- Why: the todo callout around the In plain words text broke the formatting later; I review those drafts myself. Todo lines for missing evidence stay.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: added under Names: "Every later run writes a new version, `<project> Report_01.md`, then `_02` and so on: start from a copy of the highest version, change only what this run needs (new evidence, my extra wish), and keep every text I wrote or edited exactly as it is. Never change an older version."
- Changed: "Run it again later: update the existing reports, ... Before a big rewrite, save the old report to `zz Archive/` with the date in its name." → "Run it again later: write the next version of the expanded report (see Names), update the concise report and the plan, keep everything I wrote myself ..., and show me the changes before you save them."
- Changed: "A one-line caption in italics goes under it." → "A caption in italics goes under it, at most ~12 words, so it fits on one line."
- Changed: "Code blocks only for real file text or commands." → "... In pasted file text, drop empty lines and leading spaces, so a short file fits on one page."
- Changed: added under Finish: "Layout check: when I give you the exported PDF, read it page by page and list each problem with its page number ... Fix in this order: shorter caption, fewer empty lines, smaller screenshot (`|500` or less), cut text the stage does not need. A smaller font means changing `.obsidian/snippets/report-pdf.css`: ask me first."
- Why: a rerun overwrote the report, so my own edits were at risk; a long caption broke onto the next page and left it almost empty; empty lines in how-i-learn.md split the code block over two pages; and nothing checked the real PDF layout.

## 2026-12-17
- File: .claude/skills/report/SKILL.md (new script: .claude/skills/report/scripts/md_to_pdf.py)
- Changed: "If it names more than a project file, the rest is an extra wish from me." → "If the first word is `PDF`, drop it and also make a PDF (see Finish); without `PDF`, write only the .md files. If it names more than a project file, the rest is an extra wish from me."
- Changed: added under Finish: "PDF (only with `PDF`): after saving the new report version, run `py -3 .claude/skills/report/scripts/md_to_pdf.py "<report>.md"`. It writes `<report>.pdf` next to it and prints the page count. Then do the layout check on it, looking at every page in the browser pane." and "Layout check: when I give you the exported PDF" → "Layout check: on that PDF, or when I give you an exported PDF".
- Why: exporting by hand with Better Export PDF and then sending the PDF back was slow, and the layout was only checked when I remembered. The script uses Python and Edge, already on this PC, and keeps a lead-in, its screenshot and caption on one page.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "1. Script: `python .claude/skills/report/scripts/split_tall.py" → "1. Script: `py -3 .claude/skills/report/scripts/split_tall.py"
- Why: on this PC `python` only opens the Microsoft Store, so the split step would fail; `py -3` starts the installed Python 3.13.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "Put it inside a callout that starts with `> [!todo] Draft judgment by Claude - rewrite in my words`." → "Write it as plain text with no callout; I review it myself."
- Changed: "in the same Draft judgment callout" → "with the judgment draft"
- Changed (concise): "inside a callout that starts with `> [!todo] Draft key idea by Claude - rewrite in my words`." → "as plain text with no callout; I review it myself."
- Why: the Draft judgment and Draft key idea todo callouts were still in Report_02 after I had reviewed the text; I review drafts myself, like the In plain words text. The Report Plan still lists them as "check and rewrite".

## 2026-12-17
- File: CLAUDE.md
- Changed: (no Trust section) → added after When unsure: "## Trust / - Name the file an answer comes from. If it comes from none of my files, say so, as When unsure says. / - If you are not sure, say "I am not sure" instead of guessing. / - Tell me what to check and where. / - If I push back with a wrong claim, keep the correct answer and show why."
- Why: my assistant had no rules for trust, so it could sound sure and be wrong, without a source or a way for me to check. The rule for answers not from my files stays in When unsure; Trust points to it instead of copying it.

## 2026-12-17
- File: CLAUDE.md
- Changed: (no When I do not trust it) → added under Trust: "### When I do not trust it / - Prices, versions and limits of tools: I check the maker's own page or docs. / - Laws, money and health: I read the official source or ask a qualified person. / - Numbers and dates: I check them against the slides, pre-classes or my notes. / - My grades or deadlines: I check the course platform or ask my teacher. / - Quotes and sources: I open the source and find the quote myself."
- Why: Trust said how the assistant should show its sources, but not when I check before I rely on it. These five situations are where a wrong answer costs most; the "instead" lines were drafted by Claude and approved by me.

## 2026-12-17
- File: .claude/skills/report/scripts/md_to_pdf.py (outside /improve's search, changed with my approval)
- Changed: "h1, h2, h3 { break-after: avoid; page-break-after: avoid; }" → same line plus "h3 + p { break-after: avoid; page-break-after: avoid; }" and "pre.short { break-inside: avoid !important; page-break-inside: avoid !important; }"
- Changed: code blocks of 40 lines or fewer get class="short", so they are not split over two pages; longer blocks still split.
- Why: in the Report_03 PDF the "Test results" heading and its lead-in sat alone at the bottom of page 14 with the table on page 15, and the A2 heading and the first lines of the explain skill sat at the bottom of page 16 with the rest on page 17.

## 2026-12-17
- File: .obsidian/snippets/report-pdf.css (outside /improve's search, changed with my approval)
- Changed: added "h1 + .figure img { max-height: 100mm !important; }" before "pre { break-inside: auto !important; }"
- Why: Report_05 got a title picture under the title, but "img { width: auto !important; ... }" ignores the |380 size, so the picture printed full width and the last Contents lines spilled onto an almost empty page 2. Only the title picture gets the limit; screenshots stay as they were.

## 2026-12-17
- File: .obsidian/snippets/report-pdf.css (changed with my approval)
- Changed: "h1 + .figure img { max-height: 100mm !important; }" → "h1 + .figure img { max-height: 145mm !important; margin-left: auto; margin-right: auto; }"
- Why: the title picture sat on the left and left free space under the Contents. Centered and at 145mm, the Contents end on the last free line of page 1; 150mm pushed the last line to page 2.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "today's date and a table of contents: one heading link per stage, ..." → "today's date, the picture the project file embeds (if any) as `![[name.png|600]]` right under the date, then `### Overview` with 2-3 plain sentences on what I built and how I tested it (from the concise key ideas; I review it myself), then a table of contents: one heading link per stage, ... All of it stays on page 1; the PDF CSS centers and sizes the picture."
- Why: the title page had only the title and the contents and looked empty. In Report_05 I added the project picture and an overview by hand; this makes every future report start the same way. The picture must sit right under the date, because the CSS rule "h1 + .figure img" only sizes it there.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "If the first word is `PDF`, drop it and also make a PDF (see Finish); without `PDF`, write only the .md files. If it names more than a project file, the rest is an extra wish from me." → "Flags come first, in any order: `PDF` also makes a PDF (see Finish); without it, write only the .md files. `FINAL` finishes the report (see Finish). Drop the flags; if the rest names more than a project file, it is an extra wish from me."
- Changed: added under Finish: "FINAL (only with `FINAL`): if the plan has no changes, write no new version. List every older version next to the project file (`<project> Report.md`, `Report_NN.md` and their .pdf, not the Concise report or the plan) and wait for my yes. Then move them to the Recycle Bin, and rename the newest .md and .pdf to `<project> Report_FINAL.md` and `.pdf`. A later run starts from `Report_FINAL.md`."
- Changed: added under Finish: "After the first run on a project (it wrote `<project> Report.md`), end with a reminder: `/report PDF <project>` also makes the PDF, and `/report PDF FINAL <project>` keeps only the final version."
- Why: at the end I had five report versions and five PDFs next to the project file, and only the newest one matters for the hand-in. FINAL keeps one clear file; the Recycle Bin and my yes keep the delete safe. The reminder tells me about both flags on a new project.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "notes tagged `PR`, and notes that link to the project file or that it links to. If it is unclear whether a note belongs to this project, ask me." → "notes tagged `PR`, and notes that link to the project file or that it links to. Also search the exercise notes (where the course map files them) for each stage's key terms, and list the ones with no tag and no link in the plan as "maybe related"; use them only after my yes. If it is unclear whether a note belongs to this project, ask me."
- Why: an exercise I forgot to tag `PR` and did not link was invisible to /report, so its evidence could be missing from the report without anyone noticing.

## 2026-12-17
- File: .claude/skills/report/SKILL.md
- Changed: "`![[name.png|600]]` right under the date, then `### Overview` with" → "`![[name.png|600]]` right under the date (if it embeds none, warn me in the plan and in the Report Plan: add an official or generated project picture to the project file), then `### Overview` with"
- Why: without a picture in the project file the title page stays empty, and nothing told me. The warning is not a todo in the report, because a picture is not a deliverable and should not block the export.

## 2026-12-18
- File: .claude/skills/report/SKILL.md
- Changed: flags line: added "`GITHUB` puts the long file texts on GitHub (see 7)."
- Changed: long files: added "With `GITHUB`: links instead of full texts (see 7)."
- Changed: first-run reminder: added "and `/report GITHUB <project>` puts the long file texts on GitHub."
- Changed: added "## 7. GitHub (only with `GITHUB`)": check `gh auth status` (if missing: 3 setup steps, full Appendix, GitHub skipped); one repo per project, name `<project-slug>-report` or mine, public or private, reused from the Report Plan; only the Appendix files plus a README, in a fresh clone with a noreply author; safety scan and file list before every push, my yes required, never private/, zz Archive/ or .bak; links to the commit, not main; stage links "full text on GitHub" and a short Appendix list; a later run pushes a new commit and updates the links.
- Why: the Appendix made the report long (A3 alone was four pages), and links to a fixed commit show exactly the version I handed in. Students use this skill too, so it must work, or fall back safely, for someone who never used GitHub.

## 2026-12-19
- File: .claude/skills/report/SKILL.md
- Changed: "per file, its name, what it does and its link. No full file texts." → "per file, the file name as the link, then what it does, like `[CLAUDE.md](<link>): the assistant's standing rules ...`. No full file texts."
- Why: each Appendix line ended with a separate "full text on GitHub" link; I want the file name itself to be the link.

## 2026-12-19
- File: .claude/skills/report/SKILL.md
- Changed: "Do this after my yes on the plan, before writing the report." → "Do this after my yes on the plan: steps 1-2 before writing the report, steps 3-7 after it, because README.md is a copy of the report."
- Changed (step 3): "plus a short `README.md`: the project title and one line per file on what it does." → "and `README.md`: a copy of the expanded report, so it opens on the repo page, with a last section `## Files` ... Convert only this copy, never my vault notes: screenshots copied into `images/` with names without spaces or brackets (`images/pasted-image-20261215112549.png`); `![[name.png|600]]` → `![caption](images/<new name>)` with the caption again in italics; `[[#Heading|text]]` → `[text](#anchor)`; callouts → plain text; long-file links relative; the line `Project files on GitHub` left out."
- Changed (step 4): added "Also open and look at every screenshot in `images/` and list anything private: names other than mine, emails, paths with my user name, other apps or tabs, notifications. If a screenshot is not safe, ask me whether to leave it out."
- Changed (step 6): added "on page 1, under the date, one line `Project files on GitHub: <repo link>`. In my vault report and the PDF, every file link points to the commit."
- Why: the repo held only the long files, so a reader on GitHub did not see the report itself. Obsidian syntax does not render on GitHub and spaces in image names break links. Screenshots going public need a visual check, not only a text scan.

## 2026-12-19
- File: .claude/skills/report/SKILL.md
- Changed (step 3): "`## Files`: one line per file on what it does. Convert only this copy, never my vault notes: each embedded screenshot is copied into" → "`## Files`: one line per file on what it does, and `TLDR.md`: a copy of the concise report, listed in `## Files` with no other link to it. Convert only these copies, never my vault notes: each embedded screenshot is copied into"
- Changed (step 3): "the line `Project files on GitHub: <repo link>` is left out." → "... is left out; a blank line goes between lines that would otherwise join into one paragraph on GitHub, such as the name line and the date line."
- Changed (step 6): "`Project files on GitHub: <repo link>`." → "`Project files on GitHub: [<repo name>](<repo url>)`, so it is a real link in the PDF."
- Why: the concise report was not on GitHub; on GitHub the name and date lines joined into one line; and the repo line on page 1 of the PDF was plain text, not a link.
