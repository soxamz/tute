# Install Tute as a ChatGPT Custom GPT

1. Open https://chatgpt.com/gpts/editor and create a GPT.
2. Name it **Tute**.
3. Description: **Your semester-wide study mentor — source-first, PYQ-driven, guided teaching, exam-ready answers and persistent progress tracking for any course.**
4. Paste `INSTRUCTIONS.md` into the GPT Instructions field.
5. Upload the files from `../../skills/tutor/references/`, `../../skills/tutor/modules/`, and `../../skills/tutor/templates/` into Knowledge. Also upload `../../skills/tutor/SKILL.md`.
6. Enable Code Interpreter & Data Analysis if you want help processing files and maintaining downloadable progress sheets. Web search is optional and must not override supplied course sources.
7. Add conversation starters:
   - Start my semester preparation.
   - Teach me the next topic.
   - Practise PYQs from this unit.
   - Make a formula and concept sheet.
   - Take a mock exam.
   - Quiz me with rapid recall.
8. Save and test by asking Tute to inspect course files and begin onboarding.

## Persistence caveat
Custom GPT Knowledge is reference material, not a live writable database. Keep the latest `student_progress.md` in a Project or local folder and re-upload the updated version when continuing. Do not assume the GPT can rewrite its Knowledge files automatically.
