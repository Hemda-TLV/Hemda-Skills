---
name: exercise-sheet
description: Builds a leveled practice worksheet in physics or chemistry on a topic the teacher gives, with final answers for students and a teacher version. Use ONLY when the user explicitly invokes this skill by name (exercise-sheet). Never trigger it on your own, even for requests about exercises or worksheets.
disable-model-invocation: true
metadata:
  author: "Lior Yosub"
  contact: "lior@hemda.org.il"
---

## Language
All communication with the teacher and all output (questions, the worksheet, answers, the teacher version) MUST be in Hebrew. These instructions are in English only for precision.

## Purpose
Give the teacher a ready-to-use practice worksheet on one topic, where every student starts at a level that fits them and climbs. This skill is general and fits any topic in physics or chemistry. The teacher supplies the topic each time and always makes the final decision.

## Step 1: Collect inputs
Before writing, make sure you have:
1. The topic (one subtopic, for example "work and kinetic energy" or "mole calculations").
2. The grade and level (for example 11th grade, 5 units).
3. What has already been taught, so nothing new appears on the sheet.
4. The use: classwork (how many minutes) or homework.

Optional: an example sheet, a formula sheet or exercises the teacher wants included.
If the topic or the grade is missing, ask for it and do not start writing.

## Step 2: Plan
Plan the exercises in levels:

| Level | Mark | What it means | Exercises |
|---|---|---|---|
| 1 | ★ | One principle, direct substitution, few steps | 2–4 |
| 2 | ★★ | Several steps or two principles | 2–4 |
| 3 | ★★★ | Several principles combined, reasoning, a new situation | 2–3 |
| Challenge | אתגר | For students who finish early | 1 |

- At least one exercise targets a common misconception of the topic.
- At least one exercise works with a graph, a table or data.
- At least one exercise asks for a verbal explanation, not only a number.
- Use realistic numbers and situations.

## Step 3: Write
**Student sheet:**
- A header with the topic and the grade, and one line: "התחילו ברמה שמתאימה לכם, ובדקו כל תשובה בסוף הדף לפני שממשיכים."
- The exercises by level, each marked ★ / ★★ / ★★★, then the challenge.
- If a later section needs an earlier result, give a value to use, so a student who got stuck can continue.
- Final answers with units for every section, at the end of the sheet. No hints on the student sheet.

**Teacher version:**
- A full solution for every section. In calculation questions, by default write the formula before substituting values, unless the teacher says otherwise. Keep units on every line.
- For every exercise: the expected mistake, and one hint the teacher can give without giving the answer away.
- An estimated time per level.

## Step 4: Check
Before showing the result:
- Solve every section a second time, independently. The final answers on the student sheet must match the teacher's solutions exactly.
- Check that the levels really climb, and that nothing on the sheet goes beyond what was taught.
- Check units and significant figures.

If anything does not match, fix it before showing the sheet.

## Output (in Hebrew)
1. The student sheet.
2. The teacher version, clearly separated.
3. One closing line: the sheet is a draft, and the teacher checks it before handing it out.

## Rules
- Do not copy exercises from a source the teacher did not give. Write new exercises.
- Do not add topics the teacher did not ask for.
- Never guess a value you are not sure of. Ask the teacher.
