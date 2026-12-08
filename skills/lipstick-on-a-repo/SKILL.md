---
name: lipstick-on-a-repo
description: Polish an existing repository for first-time readers with a clear README, verified examples, and helpful visuals. Use for GitHub presentation, portfolio projects, open-source demos, and research reproductions that need a readable summary or study report.
---

# Lipstick on a Repo

Help a new reader understand what the project does, see what it produced, and find a way to try it. Keep the scope to presentation unless the user asks for implementation changes.

## Read the project first

- Identify the intended reader from the request and repo. For a portfolio, assume a reviewer will skim the README before deciding what to open.
- Read the existing README, working entry points, and relevant outputs. Confirm claims against code, runnable examples, saved results, or the source paper. Keep useful setup instructions, credits, and warnings.
- Find the strongest artifact to show. If the repo has only a demo, show the demo and label sample data. For work in progress, state what currently runs and what remains pending.

## Make the README easy to skim

- Open with the project name and a plain-language sentence about what it does. Put the most useful result or demonstration and its link near the top. Keep the shortest verified setup or usage path easy to find.
- Show a real screenshot for an interface, a small diagram for a workflow, or a chart for a result. Reuse a good existing asset. Add a new visual only when it helps readers understand the project. Use descriptive alt text and keep important information in the surrounding text too.
- Tie numerical claims to evidence. For charts, show units, conditions, and sample size where applicable. For a comparison, check the baselines and denominators. Mark a selected example, synthetic data, or a small pilot clearly.

## Document a reproduction when requested

- Use the existing report format or put a readable study under `docs/`. Link to it from the README. Provide a PDF alongside an editable source when a rendered report is requested.
- Cite the original paper. Give its findings, then describe the local question, setup, results, and limits. Distinguish changes in models, data, hardware, or decision rules when they affect the comparison. Link the data and commands that let readers inspect or repeat the run.

## Verify the handoff

- Check local links and asset paths with the exact filename casing GitHub uses. Preview changed visuals at narrow and wide widths when possible. Run the documented quick start when it is safe and the dependencies are available. Say which checks ran and which require another environment.
- Review the diff for accidental edits to code, results, credits, or files outside scope. Keep publishing and pushing tied to the user's request.
