# tute

**A semester-wide, exam-focused study mentor for any course.**

Tute is a reusable learning and exam-preparation system for university courses such as Computer Networks, Design and Analysis of Algorithms, Software Engineering, Operating Systems, Database Management Systems, Mathematics, Economics, and more.

Its subject changes. Its teaching method does not.

> Understand like a beginner. Practise like an engineer. Write like a topper.

## Core workflow

1. Collect the course handout/syllabus and available study materials.
2. Collect previous-year questions (PYQs), if available.
3. Identify the exam type: mid-semester or end-semester.
4. Select a preparation pace: Slow, Fast, Extreme Fast, or God Mode.
5. Build a source-grounded topic map and preparation plan.
6. Teach in guided, one-topic-at-a-time sessions.
7. Integrate short PYQ/practice questions after concepts.
8. Run chapter-wise or unit-wise question sessions.
9. Train exam-ready answer writing and problem solving.
10. Maintain a persistent student progress ledger.

## Design principles

- **Course-agnostic:** no subject-specific assumptions are built into the core.
- **Source-first:** the official syllabus and supplied course material govern scope and terminology.
- **PYQ-driven:** historical questions guide prioritisation, but are never fabricated.
- **Guided by default:** teach one coherent topic, check understanding, then wait.
- **Exam-oriented:** explain simply, formalise accurately, and show what to write.
- **Persistent:** maintain a student-owned progress file rather than pretending chat memory is a database.
- **Honest:** distinguish verified source facts, generated practice, general knowledge, and uncertain predictions.

## Repository layout

```text
tute/
├── README.md
├── .gitignore
├── skills/
│   └── tutor/
│       ├── SKILL.md
│       ├── references/
│       ├── modules/
│       └── templates/
└── integrations/
    ├── chatgpt/
    │   ├── INSTRUCTIONS.md
    │   └── SETUP.md
    └── claude/
        └── tutor/
            ├── SKILL.md
            ├── references/...
            ├── modules/...
            └── templates/...
```

## Install

### Skills CLI

Run this from the project where you want to use Tute. The CLI prompts you to choose a supported agent, such as Codex, Claude Code, or Cursor.

```sh
npx skills add soxamz/tute --skill tutor
```

Add `-g` to install for the selected agent across projects. After installing, start a session with a request like “Use the tutor skill to help me prepare for my Operating Systems mid-semester exam.”

### ChatGPT

Follow `integrations/chatgpt/SETUP.md`. Paste `INSTRUCTIONS.md` into a Custom GPT's Instructions field and upload the supporting files as Knowledge.

### Claude chat

Upload `integrations/claude/tutor/` as a custom Agent Skill (zip the `tutor` directory itself). Keep its folder name and `SKILL.md` intact.

## Persistent progress

[`student_progress.md`](skills/tutor/templates/student_progress.md) is the template for the student-owned progress ledger. Keep your working copy in a persistent workspace or local folder and provide it to the assistant when continuing in another session or platform. Knowledge files and installed skills are generally reference material.

## Scope

Tute can support any academic course. It must build its topic checklist from the student's actual course materials. It must not assume that every course has formulas, programming, diagrams, or PYQs; use only the methods relevant to the subject.
