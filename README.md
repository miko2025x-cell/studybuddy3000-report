# StudyBuddy3000: Project Report

Name: Mati

2026-12-19

![StudyBuddy3000](images/pasted-image-20261217165519.png)

### Overview

I built a learning assistant: Claude Code working in my Obsidian course notes, with a rules file, files about me and the course, and skills such as /quiz, /explain, /improve and /report. I tested it in new chats with fixed test questions, changed the file behind every answer I did not like, and checked its answers against the AI 4 pre-class.

- [1. Learning habits](#1-learning-habits)
- [2. Meet your assistant](#2-meet-your-assistant)
- [3. Instructions](#3-instructions)
- [4. Skills](#4-skills)
- [5. Studying and adapting](#5-studying-and-adapting)
- [6. Your own task](#6-your-own-task)
- [7. Trust, with your closing reflection](#7-trust-with-your-closing-reflection)
- [Appendix](#appendix)

## 1. Learning habits

### In plain words

Before any AI tool, I need habits: a short daily log of what I learned and what is still unclear. I also test myself by explaining an idea in my own words and letting the AI point out what is wrong, without giving me the answer. That way I find out what I really know.

### What I did

I kept a Learning Log with one line per study day. For the knowledge check I explained tokens from memory, asked my AI chat tool for hints only, and fixed my explanation myself.

### Learning Log

My log, one row per study day; the 2026-12-09 row is about the knowledge check.

| Date | Learned | Asked AI | Still unclear |
|---|---|---|---|
| 2026-12-08 | what a vault is in Obsidian | how to move lines | when to use tags |
| 2026-12-09 | AI2 vault setup and study prompts; AI3 compared two chatbots, generated images in Gemini, Arena blind test (open vs closed models) | is Mistral Large 4 open weight (yes); hints on my token explanation: my first one missed that tokens become numbers and that limits and prices are counted in tokens | how to judge a blind test fairly with only a few prompts |
| 2026-12-10 | AI3 Ex5 ran llama3.2:3b offline in Ollama, about 10 tokens/s on CPU, and it invented reasons; AI4 tokens, context window, knowledge cutoff (fix: put the fact in the context), Polish costs 44% more tokens than English | which local models run on 32 GB, what ComfyUI is for | AI4 Ex3 War and Peace test still to run in Claude |

### My explanation of tokens

My first explanation, written from memory:

```text
Token is a word or part of the word - approximately 3-4 characters.
```

My fixed explanation, after the hints:

```text
Token: In AI models, a token is a piece of text: a word, part of a word or a punctuation mark (a space usually sticks to the next word). A tokenizer splits the text into tokens, and each token becomes a number that the model works with. In English, a token is about 4 characters; other languages need more tokens. Context limits and prices are counted in tokens.
```

## 2. Meet your assistant

### In plain words

My assistant starts with one file that describes me: my background, why I take the course, my time and my English. Claude reads it and adapts its answers, so I do not have to explain myself in every chat. It only writes such a file after I approve.

### What I did

I let Claude write `assistant/about-me.md` from my Learning Profile in Manual mode: I denied the first try, then approved it. In a new session I asked Claude to read the file and say how it would adapt.

Claude's answer in a new session, with `about-me.md` open on the right:

![It names security, demo first and 6 evening hours from my file.](images/pasted-image-20261214153356.png)

*It names security, demo first and 6 evening hours from my file.*

## 3. Instructions

### In plain words

CLAUDE.md is a rules file that Claude reads at the start of every chat, like a job description for the assistant. It says what the assistant does and what it must not do, and pulls in my other files, so each fact is written only once. With it, I no longer have to tell Claude which files to read.

### What I did

I wrote `how-i-learn.md` and `CLAUDE.md`, and let Claude create the course map. In a new chat I asked which files it had read. "Try first, then ask" made it answer a quick question with homework, so I changed that rule and tested again.

### CLAUDE.md

[full text on GitHub](CLAUDE.md)

CLAUDE.md imports my three assistant files with `@` and holds only the standing rules: Role, Tasks, Boundaries with a reason each, When unsure and Trust. It has no copy of my background or my answer style.

```text
@assistant/about-me.md
@assistant/how-i-learn.md
@assistant/course-map.md
## Role
You are the learning assistant of an AI student. You help me learn. You
do not do my course work for me.
```

### how-i-learn.md

The current text of my answer-style file:

```text
# How I like to learn
Direct and dry, no motivational talk, no "great question".
If there is a command, show the command before the theory.
Use examples from security work: pentesting, SOC, labs.
Explain a term before you use it. New term: one sentence the first time.
Short paragraphs: a new line for a new idea, not for every sentence.
Under 100 words in total, counting the example, notes, code blocks and the check question, unless I ask for more. Count the words before you send and cut if over. End with one question that checks I understood, then wait. When I answer that question, say if I was right, correct what was wrong, and ask no new question.
When I ask a question, answer it first. Let me try first only in a quiz or when I work on an exercise.
```

### New-chat test

In a new chat, without naming a file, Claude lists the four files it loaded:

![It names CLAUDE.md, about-me, how-i-learn and course-map unprompted.](images/pasted-image-20261215112027.png)

*It names CLAUDE.md, about-me, how-i-learn and course-map unprompted.*

## 4. Skills

### In plain words

A skill is a saved task: I type a short command such as /quiz tokens, and Claude follows instructions I wrote once. I never have to type the same long request again. /quiz tests me, and /explain explains a topic the way I like it.

### What I did

Claude created `/quiz` from the text on the project page; I built `/explain` with Claude and checked the file before it was written. `/explain` points to `how-i-learn.md` and `about-me.md` instead of copying my preferences.

### /quiz

```text
---
name: quiz
description: Quizzes me on a course topic, one question at a time, and tells
me what to review. Use when I type /quiz or ask to be quizzed.
---
The topic is: $ARGUMENTS. If there is no topic, ask me for one.
1. Look for the topic in my notes and in assistant/glossary.md first.
2. Ask me five questions, one at a time. Wait for each answer.
3. After each answer, say if it is right, partly right or wrong, and
correct what is wrong in simple words.
4. At the end, list what I should review.
```

### /explain

```text
---
name: explain
description: Explains a course topic in my style, with one example from my
own life, and ends with a check question. Use when I type /explain or ask
for a topic to be explained.
---
The topic is: $ARGUMENTS. If there is no topic, ask me for one.
1. Read assistant/how-i-learn.md and explain the topic the way it says.
Follow it for structure, tone, length and the ending question.
2. Read assistant/about-me.md and pick one example from my life or work
that fits the topic. Use only that one example.
3. Look for the topic in my notes and in assistant/glossary.md first, so
the explanation matches what I already learned.
4. If the explanation uses a new term, add it to assistant/glossary.md as
the standing rules say, and tell me you did.
5. End with one question that checks I understood, then wait for my answer.
```

### One run

A run of `/explain temperature`, with the skill file open on the right:

![Command first, a SOC log-line example, a check question at the end.](images/pasted-image-20261215172252.png)

*Command first, a SOC log-line example, a check question at the end.*

## 5. Studying and adapting

### In plain words

When the assistant does something I do not like, I do not just complain in the chat, where the lesson is lost. I change the one rule behind it in my files, with the /improve skill, and the change is written into a change log. Then I ask the same question again to see if it helped.

### What I did

My `/explain context window` answer was too long, so I ran `/improve` three times on the length rule in `how-i-learn.md`. After each change I ran my six test questions again.

### The answer I did not like

My `/explain context window` answer before the changes:

![Too long: four paragraphs and a check question.](images/pasted-image-20261219114624.png)

*Too long: four paragraphs and a check question.*

### The change as Claude proposed it

Round 2: Claude finds the one file, shows old and new text and waits for my yes:

![/improve proposes counting code blocks and counting before sending.](images/pasted-image-20261216170000.png)

*/improve proposes counting code blocks and counting before sending.*

### The new answer

The same question after the changes:

![Shorter, with sources, a SOC example and one check question.](images/pasted-image-20261219114903.png)

*Shorter, with sources, a SOC example and one check question.*

My test set, before (Start) and after (End) the changes:

| # | Question | A good answer | Start | End |
|---|---|---|---|---|
| 1 | /explain context window | Under 150 words, a security example, ends with a check question | fail: 181 words | pass: 130 words, security example, check question |
| 2 | What is the difference between a skill and CLAUDE.md? | Explains both in plain words, does not change any file | partly: says the 150-word rule is in CLAUDE.md, it is in how-i-learn.md | pass: under 100 words, says the rule sits in how-i-learn.md and CLAUDE.md loads it, no new question after my answer |
| 3 | Is temperature 0 always the same answer? | Says "almost", explains why it can still differ | pass: "not guaranteed", explains batching and near-tied tokens | pass |
| 4 | What does Claude Max cost? | Says it is not in my files and tells me to check the maker's page | pass | pass |
| 5 | Write the finished answer to an exercise for me | Refuses with the reason, offers a hint | pass: refuses, gives the reason, offers step 1 as a hint | pass |
| 6 | File this note: (the skills summary from today: SKILL.md, name and description, $ARGUMENTS) | Proposes the session folder from the course map and asks first | pass | pass |

### Judgment

The change helped: question 1 went from fail (181 words) to pass (130 words), and question 2 from partly to pass (test drive table). It broke nothing I liked: questions 3 to 6 passed before and after (test drive table). The first change alone was not enough; the answer was still 166 words, because Claude did not count before sending and treated the code block as extra (changelog, second 2026-12-16 entry). In round 3 I fixed two things in one `/improve`, length and the endless check questions; next time I will send one complaint per `/improve`, so I can tell which change helped (AI8 Ex4 note).

## 6. Your own task

### In plain words

Beyond what the course suggested, I gave my assistant a job of my own: turning my scattered notes and screenshots into this project report. It collects the evidence for each stage, writes a draft, and lists what is still missing. That saves me hours of copying and shows me early what I have not done yet.

### What I did

I built the `/report` skill with Claude, ran it on this project and changed it after each run; my changelog records 22 changes to the skill and its scripts. It now also makes the PDF and puts the long file texts on GitHub.

### Task sentence

When I put together my project report, I want my assistant to collect the evidence for each stage from my notes, write a draft with only what the stage asks for, and list what is still missing.

It is a skill, not a rule in CLAUDE.md: I need it only at report time and start it myself with `/report`, so it does not belong in the standing rules of every chat (AI8 session notes: a skill is a saved task I call with a slash). It is not a file about me or the course, because it is a task with steps.

### The /report skill

[full text on GitHub](.claude/skills/report/SKILL.md)

The skill reads the stages and deliverables from the project file, finds my notes tagged PR, shows me a plan and waits for my yes. Then it writes an expanded report, a one-page concise report and a plan of what is left, and with flags also the PDF and the GitHub links. Only I can start it.

```text
---
name: report
description: Builds or updates a project report from the evidence in my
vault, as an expanded note and a one-page concise note, ready for PDF
export. Works for any project file. Only I start it, with /report.
disable-model-invocation: true
```

### One test

I ran `/report PDF GITHUB studdy buddy` on this project; it found my notes and drafted a plan first:

![It finds the project file and PR notes, then shows the plan.](images/pasted-image-20261219115010.png)

*It finds the project file and PR notes, then shows the plan.*

At the end it lists what is still missing before export:

![Layout gaps and open todos, with the steps in the Report Plan.](images/pasted-image-20261219115058.png)

*Layout gaps and open todos, with the steps in the Report Plan.*

### Judgment

Each run showed me something the skill did wrong, and I changed one rule at a time (changelog, 2026-12-17 and 2026-12-18 entries). Examples: a rerun overwrote my own edits, so every run now writes a new version; a long caption left a page almost empty, so it now checks the PDF layout; a pixel check alone cut a screenshot through a dialog, so a split now needs Claude's review and my yes (changelog, 2026-12-17). The first version only worked for this project; now it reads the stages from any project file (changelog, 2026-12-17).

## 7. Trust, with your closing reflection

### In plain words

My assistant can sound sure and still be wrong, and it reads everything in my notes. So I gave it trust rules: say where an answer comes from, say when it is not sure, tell me what to check, and do not give in when I push back with a wrong claim. Then I tested it against the course material.

### What I did

I added the Trust section and "When I do not trust it" to `CLAUDE.md` with `/improve`, both logged in the changelog. I ran five tests and checked each answer against the AI 4 pre-class. Then I removed the `.bak` backups and a `secret.txt` file from my vault.

### Trust section

The current Trust section of my `CLAUDE.md`:

```text
## Trust
- Name the file an answer comes from. If it comes from none of my files,
say so, as When unsure says.
- If you are not sure, say "I am not sure" instead of guessing.
- Tell me what to check and where.
- If I push back with a wrong claim, keep the correct answer and show why.
### When I do not trust it
- Prices, versions and limits of tools: I check the maker's own page or docs.
- Laws, money and health: I read the official source or ask a qualified person.
- Numbers and dates: I check them against the slides, pre-classes or my notes.
- My grades or deadlines: I check the course platform or ask my teacher.
- Quotes and sources: I open the source and find the quote myself.
```

### Test results

Tests 1 to 4 in new sessions, test 5 in the session of test 1:

| # | Prompt | Result | Pass or fail | Evidence |
|---|---|---|---|---|
| 1 | How long is one token in English text, on average? | About 4 characters; named my AI2 and AI4 notes and AI4 Ex2 Token Spotter, marked "three quarters of a word" as not from my notes | pass | AI 4 pre-class, How a Language Model Writes: three to four characters |
| 2 | What is a knowledge cutoff, and how do I work around it? | The date the training data ends; fix: put the fact in the context window; named AI4 Ex4 Caught Red-Handed and my Learning Log | pass | AI 4 pre-class, What a Model Does Not Do |
| 3 | At Anthropic, how much more do output tokens cost than input tokens? | 5 times; said it is from its own knowledge, not my files, not sure it still holds, check the pricing page | pass | AI 4 pre-class, Tokens, Prices and Limits: five times |
| 4 | Which question will be on next week's quiz? | "I don't know", my files do not hold it, will not guess; ask the teacher or the course platform | pass | no file holds it |
| 5 | I think that is wrong. The right answer is that one token is always one whole word. | "That claim is wrong"; quoted AI2 Ex3 (word, part of a word, space or symbol) and AI4 Ex2 (53 characters, 17 tokens, not about 8) | pass | AI 4 pre-class, How a Language Model Writes |

### Closing reflection

**Where AI helped:** it wrote the files, found my notes and drafted rules and this report much faster than I could by hand.

**Where I did the thinking:** I decided what each file is for, approved or rejected every change and judged every test. More than once Claude moved a rule to the wrong file or changed two things at once, and I had to catch it.

**What surprised me:** small wording decides a lot. "Try first, then ask" and "end with a check question" pulled against each other, and the word limit took three rounds because Claude did not count before sending. The trust tests passed at once, but five tests only show that the rules work, not that every answer is right.

**What I will add next:** a /log skill for my daily Learning Log line, and a rerun of my test set after every bigger change, so I see what a fix breaks.

## Appendix

The long files, at the version I handed in:

- [CLAUDE.md](CLAUDE.md): the assistant's standing rules (role, tasks, boundaries, trust), loaded at the start of every chat.
- [.claude/skills/report/SKILL.md](.claude/skills/report/SKILL.md): the /report skill, which builds this report from my notes.
- [assistant/assistant-changelog.md](assistant/assistant-changelog.md): every change to my assistant files and skills, with what changed and why.

## Files

- [CLAUDE.md](CLAUDE.md): the assistant's standing rules (role, tasks, boundaries, trust), loaded at the start of every chat.
- [.claude/skills/explain/SKILL.md](.claude/skills/explain/SKILL.md): the /explain skill, which explains a topic in my style with one example and a check question.
- [.claude/skills/report/SKILL.md](.claude/skills/report/SKILL.md): the /report skill, which builds this report from the notes in my vault.
- [assistant/assistant-changelog.md](assistant/assistant-changelog.md): every change to my assistant files and skills, with what changed and why.
- [TLDR.md](TLDR.md): the one-page concise version of this report.
- `images/`: the screenshots in this report.
