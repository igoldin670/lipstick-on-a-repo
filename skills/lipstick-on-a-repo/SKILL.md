---
name: lipstick-on-a-repo
description: Polish an existing repository for first-time readers with a clear README, verified examples, and helpful visuals. Use for GitHub presentation, portfolio projects, open-source demos, and research reproductions that need a readable summary or study report.
---

# Lipstick on a Repo

Help a new reader understand what the project does, see what it produced, and find a way to try it. Keep the scope to presentation unless the user asks for implementation changes.

## Read the project first

- Identify the intended reader from the request and repo. For a portfolio, assume a reviewer will skim the README before deciding what to open.
- Read the existing README, working entry points, and relevant outputs. Confirm claims against code, runnable examples, saved results, or the source paper. Keep useful setup instructions, credits, and warnings.
- Choose one example a reader can retell, such as a user action and its output or a matched comparison and its outcome. Label sample data and unfinished work. For reproductions and adaptations, say what came from the source and what the project author implemented, tested, or learned.

## Make the README easy to skim

- Open with the project name and a plain-language sentence about what it does. Put the most useful result or demonstration and its link near the top. Keep the shortest verified setup or usage path easy to find.
- For a visual polish pass, create or reuse a wide, short header image near the title. Pair the project name with a project-specific illustration, schematic, or screenshot and keep small text to a minimum. Save it with the repo, use descriptive alt text, and keep the Markdown heading and introduction readable on their own.
- Make the first example visual support the opening claim. Show the actual user action, the key step in a workflow, or what changed in an experiment. Keep evidence and its context easy to find in the surrounding text.
- For a selected research example, say why it is shown and put the wider result and its limits nearby when available. Tie numerical claims to evidence. For charts, show units, conditions, and sample size where applicable. Check baselines and denominators before comparing results.

## Document a reproduction when requested

- Use the existing report format or put a readable study under `docs/`. Link to it from the README. Provide a PDF alongside an editable source when a rendered report is requested.
- Cite the original paper. Give its findings, then describe the local question, setup, results, and limits. Distinguish changes in models, data, hardware, or decision rules when they affect the comparison. Link the data and commands that let readers inspect or repeat the run.

## Verify the handoff

- Check local links and asset paths with the exact filename casing GitHub uses. Preview changed visuals at narrow and wide widths when possible. Run the documented quick start when it is safe and the dependencies are available. Say which checks ran and which require another environment.
- Review the diff for accidental edits to code, results, credits, or files outside scope. Keep publishing and pushing tied to the user's request.
