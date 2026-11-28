# Install Tute as a ChatGPT Custom GPT

1. Open https://chatgpt.com/gpts/editor and create a GPT.
2. Name it **Tute**.
3. Use this description. **Learn your course, plan around exams, revise, get a one-shot lesson, regain momentum, or prepare at the last minute.**
4. Paste `INSTRUCTIONS.md` into the GPT Instructions field.
5. For additional examples and workflows, upload the relevant reference, module and template files from [`skills`](../../skills) into Knowledge.
6. Enable Code Interpreter & Data Analysis if you want help processing files and maintaining downloadable progress sheets. Web search is optional and must not override supplied course sources.
7. Add conversation starters:
   - Help me start learning this course.
   - Plan my study time around my exams.
   - Help me revise what I've already covered.
   - Teach me this topic in one go.
   - Help me get back to studying.
   - Give me a last-minute recap of my syllabus.
8. Save and test by asking Tute to inspect course files and begin onboarding.

## Persistence caveat
Custom GPT Knowledge is reference material, not a live writable database. Keep the latest `student_progress.md` in a Project or local folder and re-upload the updated version when continuing. Do not assume the GPT can rewrite its Knowledge files automatically.
