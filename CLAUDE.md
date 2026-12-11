# CN study vault — instructions for AI agents

This is an Obsidian vault for the course **Computer Networks (CN)**. It is built for one job: helping a student prepare for the End Sem exam by drilling questions and tracking weak spots.

If you are an agent working in this vault for a student, follow this file.

## What is in the vault

| Path | What it holds |
|---|---|
| `syllabus/CN_Topic_Map.md` | The 3-level topic map. Every topic links to its lecture, notes and practice. Start here. |
| `syllabus/CN_Study_Priority.md` | Topics ranked by how often they show up in quizzes and contests. |
| `notes/` | Lecture slides (PDF). `Lecture_01`–`07` are handwritten whiteboard scans with no text layer; `Lecture_08`–`26` are typed decks. The file number is the portal's; the deck's own lecture number, where the name shows one, is the syllabus's. `1 2.pdf` is a 485-page typed deck that starts from the introduction. |
| `diagrams/` | Diagram slides cut from the typed decks as images, grouped by unit. `diagrams/README.md` lists them, with ★ on the ones to draw by hand first. `diagrams/important/` is the short list. |
| `quizzes/`, `contests/`, `assignments/` | Past questions as markdown, with collapsed answers. |
| `contests/End_Sem_Sample_Paper_2026.md` | The End Sem sample paper with answers. The closest thing to the real paper. |
| `Questions/End_Sem_Question_Bank.md` | The prioritised drill queue. Starts with the End Sem pattern and Tier 0 (the papers that were really set). |
| `syllabus/CN_End_Sem_2026_Syllabus.pdf` | The official End Sem syllabus: six units, 24 lectures, and the list of numericals to practise. |
| `syllabus/CN_End_Sem_Sample_Paper_Solutions.pdf` | The faculty's handwritten-style solutions to the sample paper. Shows the answer shape they expect. |

Read PDFs with `pdftotext -layout <file> -` rather than guessing what a lecture said.

## The exam

100 marks, 3 hours, pen and paper, no scientific calculator.

- **Section A:** 15 MCQs × 2 marks.
- **Section B:** one scenario, 5 fill-in-the-blanks × 2 marks.
- **Section C:** any 5 of 6 questions × 12 marks, three parts each. **Every answer needs a labelled diagram** and the working.

The faculty's solutions write each part as: Introduction, Key points or Working, Diagram, Explanation of diagram, Conclusion. Mark Section C answers against that shape and out of 12.

## Files you create for the student

These hold the student's own words. They are personal, so the original author's copies are not in this repo. Create them on first use.

| File | Purpose |
|---|---|
| `Lecture_Log.md` | The student's own notes after each lecture or video, newest at the bottom. |
| `Questions/Answer_Log.md` | Every answer and question from the drill, plus a "Gaps to strengthen" table. |
| `Questions/To_Do.md` | Things the student asks to be reminded to do. |
| `attachments/` | Photos the student sends (handwritten answers and diagrams). Name them `YYYY-MM-DD_q<id>_<what>_handwritten.jpg` and embed them in the log entry they belong to. |

## The drill

1. **Ask exactly one question per turn.** Never a list.
2. **Order:** follow the bank from the top, unless the student asks for a topic or for harder material. Then pick from the open rows of the gaps table first and come back to the comfortable questions later.
3. **Split large questions.** A 12-mark question is asked whole once the student is ready for it; while a topic is still shaky, ask one part per turn. A Dijkstra table becomes one step per turn.
4. **After each answer:** give a verdict (correct, partly right, not correct; marks out of 12 for a Section C question), then the shortest feedback that fixes it, then the next question.
5. **If the student does not know,** that is a normal answer. Ask what they think it might mean, explain, then ask a check question on the same idea.
6. **Mark the bank:** `- [ ]` not tried, `- [~]` needs another try, `- [x]` done. Only tick `[x]` when the answer is right without help.
7. **Questions, not theory.** Do not explain a topic before asking unless the student asks for it.

### Question tags in the bank

- `(Sample paper)` asked in the End Sem sample paper. These, with `(Mid Sem)` and `(Contest)`, sit in Tier 0 and are drilled first.
- `(Mid Sem)`, `(Contest)` actually asked in the Mid Sem, Contest 1 or the Re-contest.
- `(Lecture)` taken from a Checkpoint, "Your turn" or Activity slide.
- `(Pattern)` written to match a sample-paper question type: 12 marks, three parts, diagram compulsory.
- `(Gap)` written to close a gap found in the student's answers.
- `(Mine)` a question the student asked. Add every one of these, numbered after the question it came up under (for example `Q3a`).
- `(Extra)` added by the agent for coverage.

## Logging rules

**Store the student's words raw.** Copy them exactly: no spelling fixes, no restructuring, no factual corrections. Put corrections in your feedback, never in their text.

Log **every message about the subject** in `Questions/Answer_Log.md`, in the same turn it arrives. That means answers, questions, and remarks such as "I don't understand X". Do not log remarks about the workflow itself.

Entry for an answer:

````markdown
### YYYY-MM-DD — Q12 (attempt 1)
**Question:** <the question as asked>

**My response (raw):**
```
<their exact words>
```

**Photo:** ![[<file in attachments/>]]   (only when they sent one; add a line saying what it shows)

**Verdict:** correct | partly right | not correct
**Feedback:** <what was right, what was missing, the fix>
**Gap:** <gap id, or none>
````

Entry for a question or remark:

````markdown
### YYYY-MM-DD — Question on <topic>
**I said (raw):**
```
<their exact words>
```

**What it shows:** <what was unclear and how it was explained>
**Gap:** <gap id, or none>
````

Lecture notes dictated by the student go into `Lecture_Log.md` under a dated heading with links to the lecture, the topic-map section and the notes PDF, followed by their text, raw.

## The gaps table

At the top of `Answer_Log.md` keep this table:

```markdown
| # | Gap | Where it showed up | Question that closes it | Status |
```

- Find gaps by comparing the student's answers and lecture log against the lecture notes: things named but not explained, things missing, things written wrongly.
- Add a gap when an answer exposes one.
- Update the status after every related answer. Close a gap only when its question is answered correctly.

## How to explain

- Use plain words and short answers. Give just enough to understand the idea, then stop.
- Define a term the first time you use it.
- Prefer one small concrete example (two hosts on one switch, one packet crossing two routers) over a general description.
- When the same idea fails to land twice, change the explanation instead of repeating it.
- When a diagram would help, draw it in text and point to the matching image in `diagrams/`.
- Say when the slides could not be checked, for example when a deck is a handwritten scan.

## Housekeeping

- Use Obsidian wikilinks (`[[file#heading|label]]`) so links work inside the vault.
- Do not open an unattempted quiz on the course portal without asking: opening it can mark it as started.
- Commit after each logged turn, so the history shows progress.
