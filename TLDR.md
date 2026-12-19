# StudyBuddy3000: Concise

Name: Mati

2026-12-19

### 1. Learning habits

Habits come before tools: one log line per study day, and a self-check where I explain an idea from memory and the AI gives hints only.

My log shows the token check: my first explanation missed that tokens become numbers.

```text
Check: Token is a word or part of the word - approximately 3-4 characters.
```

### 2. Meet your assistant

One file about me (about-me.md) lets Claude adapt without being told; it writes files only after my approval.

A new session uses details from the file:

![Security angle, demo first, 6 evening hours.](images/pasted-image-20261214153356.png)

*Security angle, demo first, 6 evening hours.*

### 3. Instructions

CLAUDE.md is read at the start of every chat: it holds the rules and imports my other files, so each fact lives in one file.

A new chat names the four loaded files unprompted:

![CLAUDE.md, about-me, how-i-learn, course-map.](images/pasted-image-20261215112027.png)

*CLAUDE.md, about-me, how-i-learn, course-map.*

### 4. Skills

A skill is a saved task called with a slash; /explain points to how-i-learn.md instead of copying my style.

```text
1. Read assistant/how-i-learn.md and explain the topic the way it says.
2. Read assistant/about-me.md and pick one example from my life or work
```

### 5. Studying and adapting

Change the file behind a bad answer, not the chat, then rerun the same test questions.

/improve took /explain context window from 181 to 130 words; tests 3 to 6 still pass.

![/improve shows old and new text and waits.](images/pasted-image-20261216170000.png)

*/improve shows old and new text and waits.*

### 6. Your own task

My own skill, /report, turns my notes into this report and lists what is missing; I start it only when I need it.

A run on this project found my PR notes and showed a plan before writing:

![It finds the project file and PR notes first.](images/pasted-image-20261219115010.png)

*It finds the project file and PR notes first.*

### 7. Trust

The assistant names its source, says when it is not sure and keeps a correct answer under pushback; I check numbers against the pre-class.

All 5 trust tests passed, checked against the AI 4 pre-class.

```text
- Name the file an answer comes from. If it comes from none of my files,
say so, as When unsure says.
- If I push back with a wrong claim, keep the correct answer and show why.
```
