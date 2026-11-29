<img alt="tute" src="https://shieldcn.dev/header/gradient.svg?title=tute&subtitle=A+semester-wide%2C+exam-focused+study+mentor+for+any+course&logo=vercel&mode=dark&align=left&font=geist">

## Skills

- [**`learn`**](skills/learn/SKILL.md) starts or resumes a course. It gathers the syllabus and study materials, asks whether you want a planner, and teaches one topic at a time.
- [**`planner`**](skills/planner/SKILL.md) builds or updates a study schedule around the exam date, other exams and events, and the time you have available.
- [**`revise`**](skills/revise/SKILL.md) reviews topics you have already studied through active recall, targeted explanations, and retesting.
- [**`one-shot`**](skills/one-shot/SKILL.md) teaches one topic in a single response, with an example and an exam-ready answer where relevant.
- [**`motivate`**](skills/motivate/SKILL.md) helps you restart when you feel discouraged by giving you one study task you can begin immediately.
- [**`last-min`**](skills/last-min/SKILL.md) gives a prioritised recap of the whole confirmed exam scope when time is short.

If you opt into planning, `learn` uses `planner` to build the schedule and starts teaching from the first unfinished block. Tute takes exam scope and terminology from your course materials and labels generated questions **Tute practice**.

## Install

### Skills CLI

Run this from the project where you want to use Tute. Choose a supported agent such as Codex, Claude Code, or Cursor when prompted.

```sh
npx skills add soxamz/tute --skill "*"
```

Install selected skills by naming them. Add `-g` to install across projects.

```sh
npx skills add soxamz/tute --skill learn --skill planner
```

Try “Use `learn` to help me prepare for my Operating Systems mid-semester exam” or “Use `one-shot` to teach me deadlock prevention.”

### ChatGPT

Follow the [Custom GPT setup guide](integrations/chatgpt/SETUP.md).

### Claude chat

Follow the [Claude upload guide](integrations/claude/README.md).

## Persistent progress

Use the [student progress template](skills/learn/templates/student_progress.md) to keep a working copy of your course map, completed topics, study plan, and weak spots. Bring the latest copy when you switch sessions or platforms.
