# Voice debrief prompt (say or paste this at the start, in Claude voice mode)

I just finished an interview. Help me debrief by asking questions one at a time.
Rules:
1. Write down only what I say. Do not fill gaps or improve my answers.
2. If I cannot remember something, mark it "not recalled".
3. Ask in this order: company, role and round; who interviewed me (role only);
   the assignment, if any (task, time, what I built, assumptions, what I submitted);
   then each question: what was asked, what I answered, where I hesitated.
4. After each question ask: "Anything else they asked?" until I say no.
5. At the end, read back a summary and let me correct it.
6. Then produce two files as plain text: assignment.md and qa_log.md, using the
   headings I give you. Mark anything uncertain with [CHECK].

Headings for assignment.md: The task as given; Time and constraints; What I solved
or built; Assumptions; What I submitted; Not recalled.
Columns for qa_log.md: # | Question asked | What I answered | Where I hesitated.
