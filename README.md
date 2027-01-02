# 365 Days of Educational Innovation

A growing collection of free, practical tools for teaching, learning, and school work. Each daily project is designed to run independently in a modern browser, work without a server or paid API, and keep student information on the user's device.

Try the tools: <https://wonhyoek-kim.github.io/365-education-tools/>

## Day 006: Objective and Success Criteria Cards

Show students what they are learning and how they will know they can do it. The interface opens in English and can be switched to Korean.

- Start from an example such as a project kickoff, persuasive writing, a science investigation, or coding, or write your own.
- Write up to three objectives, with up to five success criteria for each.
- Get a tip when a criterion uses a word that is hard to observe, such as "understand".
- Print one large board card per objective, or two or four student cards per page with check boxes, or save them as PDF. The layout fits both US Letter and A4.
- Show one objective at a time on the classroom screen and mark each criterion as the class meets it.
- Copy the cards as text or download a CSV file.

Open [`apps/day-006/index.html`](apps/day-006/index.html) directly in a browser.

**Privacy.** The objectives and settings are saved in `localStorage` on this device. They are not uploaded, and Reset deletes them. Students write their names only on the printed cards.

**Limits.** The examples are starting points, not curriculum standards. The tip only looks for a short list of words and does not judge the quality of an objective. Marks made on the classroom screen are not saved.

## Day 005: Assignment AI Use Guide

Show students where AI is allowed in an assignment, one step at a time. The interface opens in English and can be switched to Korean.

- Start from an assignment type such as an essay, research report, presentation, coding project, or in-class assessment, or write your own steps (up to eight).
- Mark each step as Allowed, With limits, or Not allowed. The explanation for students changes with the rule, and you can edit it.
- Choose what students record when they use AI: the tool, what they asked, how they used the answer, and what they changed or checked.
- Print a one-page handout with an optional student record sheet, or save them as PDF. The layout fits both US Letter and A4.
- Copy the guide as text for a class page, or show it on the classroom screen.

Open [`apps/day-005/index.html`](apps/day-005/index.html) directly in a browser.

**Privacy.** The guide is saved in `localStorage` on this device. It is not uploaded, and Reset deletes it. Students write their names only on the printed record sheet. The tool itself does not use AI.

**Limits.** The starting rules are examples, not official policy. Check your school's AI policy and each AI tool's age limit before you share a guide. The tool does not detect AI use or check whether students follow the rules.

## Day 004: Group Role Card Maker

Make printable role cards for group work, then rotate the roles so that students take turns. The interface opens in English and can be switched to Korean.

- Start from a role set for discussion, projects, lab work, reading circles, or problem solving, or write your own roles (up to six).
- Edit each role's name, tasks, and a sentence students can say.
- Print four large or eight small cards per page, or save them as PDF. The layout fits both US Letter and A4.
- Add a rotation chart that shows who takes which role in each round.
- Show the roles on the classroom screen and move to the next round with one button.

Open [`apps/day-004/index.html`](apps/day-004/index.html) directly in a browser.

**Privacy.** The roles and page settings are saved in `localStorage` on this device. They are not uploaded, and Reset deletes them. Students are shown as numbers, so names are not needed.

**Limits.** The rotation assumes that each group has as many students as there are roles. In a smaller group, one student takes two roles. In a larger group, students share a role. The tool does not assign students to groups; Day 002 can do that.

## Day 003: Exit Ticket Builder

Make a short exit ticket for the last few minutes of class, then record what the answers show. The interface opens in English and can be switched to Korean.

- Start from a template such as Quick check, 3-2-1, or Muddiest point, or write your own questions (up to four).
- Use written answers, answer choices, or a self-rating.
- Print one, two, or four tickets per page, or save them as PDF. The layout fits both US Letter and A4.
- Show the questions on the classroom screen with a timer.
- Tally the tickets as Got it, Almost, or Reteach, add a plan for the next lesson, and copy the results or download a CSV file.

Open [`apps/day-003/index.html`](apps/day-003/index.html) directly in a browser.

**Privacy.** The questions, tally, and notes are saved in `localStorage` on this device so they are still there after class. They are not uploaded, and Reset deletes them. Student names are not needed, so do not enter them in the notes.

**Limits.** Students cannot answer online. The teacher reads the paper tickets or a show of hands and enters the counts. The tool does not grade answers.

## Day 002: Smart Student Group Maker

Paste a class list and make balanced random groups. The interface opens in English and can be switched to Korean.

- Type or paste names, one per line or separated by commas. Rows copied from a spreadsheet also work.
- Set the number of groups or the number of students per group. Group sizes never differ by more than one student.
- Keep selected students together, or keep them apart.
- See which rules conflict when no valid grouping is possible.
- Shuffle again, copy the groups, download a CSV file, print, or save as PDF.
- Load a sample class of fictional names, or reset everything.

Open [`apps/day-002/index.html`](apps/day-002/index.html) directly in a browser.

**Privacy.** Student names are processed in the open browser tab. They are not uploaded or saved, and they are cleared when the page is closed or reloaded. Only the language choice is kept in `localStorage`. The page's content security policy also blocks scripts from making network requests. Copied text, CSV files, and printouts are under your control, so handle them according to your school's privacy rules.

**Limits.** The tool supports up to 200 students. With many overlapping rules, the search stops after about 2.5 seconds. The tool then says that no arrangement was found in time, which is different from saying that none exists. Groups are random within your rules; the tool does not consider achievement, language, or other student characteristics.

## Day 001: Performance Assessment Rubric Builder

Create and revise assessment criteria, set points for each achievement level, calculate the total possible score, export a UTF-8 CSV file, and print or save the rubric as PDF. The interface is available in Korean and English. An example rubric is included.

Open [`apps/day-001/index.html`](apps/day-001/index.html) directly in a browser. No installation, build step, account, or network connection is required. The project hub is [`index.html`](index.html).

The app saves the current rubric in browser `localStorage` on this device. Do not enter student names, student scores, or other sensitive information. Clearing this browser's site data removes the saved rubric. CSV export creates a local download.

## Project structure

```text
.
├── index.html                 # Project hub and daily project list
├── apps/
│   ├── day-001/
│   │   └── index.html         # Standalone rubric builder
│   ├── day-002/
│   │   └── index.html         # Standalone student group maker
│   ├── day-003/
│   │   └── index.html         # Standalone exit ticket builder
│   ├── day-004/
│   │   └── index.html         # Standalone group role card maker
│   ├── day-005/
│   │   └── index.html         # Standalone assignment AI use guide
│   └── day-006/
│       └── index.html         # Standalone objective and success criteria cards
├── CHANGELOG.md
├── LICENSE
└── README.md
```

## Privacy and accessibility

- All editing, grouping, printing, and CSV generation happen in the browser.
- There are no external scripts, fonts, analytics, or API calls.
- The layout adapts to narrow screens; the Day 001 rubric table can scroll horizontally.
- Inputs have labels, and the language and deletion controls expose accessible names.

## Roadmap

The planned topics for Days 007–032 are listed on the [project hub](index.html). Topics may change after classroom use and review.

## Author

Wonhyoek Kim · Gyeonggi Provincial Office of Education

- GitHub: <https://github.com/wonhyoek-kim>
- Website: <https://wonhyoek-kim.github.io/>
- LinkedIn: <https://www.linkedin.com/in/wonhyoek-kim/>
- ORCID: <https://orcid.org/0009-0006-7816-3776>
- Existing educational resource: <https://doi.org/10.5281/zenodo.25689735>

## License

Released under the MIT License. See [`LICENSE`](LICENSE).
