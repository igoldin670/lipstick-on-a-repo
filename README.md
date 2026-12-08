# Lipstick on a Repo

![Illustration of a lipstick tube beside a project README](assets/cover.png)

A skill for making your GitHub project easier to understand. It helps a first-time reader see what you built, find a demo or result, and get to the code or evidence behind it. Use it on a portfolio project, an open-source tool, or a paper reproduction.

[See the before and after](#lost-in-the-middle-before-and-after) · [Install](#install) · [Copy a prompt](#prompts-to-try)

## Lost in the Middle before and after

I built this skill from the documentation pass on my **Lost in the Middle** reproduction. I wanted someone opening the repo to understand the research question and see one real result before reading the full experiment history.

[![Side-by-side README excerpts. Before, the opening leads with the research question and a list of findings. After, it adds a study link, a highlighted result, and a diagram of the three answer positions.](assets/lost-in-the-middle-before-after.png)](assets/lost-in-the-middle-before-after.png)

*Rendered excerpts from two commits in the same repository. Open the image to zoom in.*

| Part of the README | What changed and why |
| --- | --- |
| Opening | The first paragraph puts the question, model, and laptop in one place, with a direct link to the study PDF. |
| Main finding | A result that was first in a list now gets its own paragraph and a diagram. Readers can see which part of the prompt moved and how the answer changed. |
| Evidence | The highlighted result links directly to the three saved responses. The PDF gives readers a single place to find the original paper's result, the local setup, and the limits of the comparison. |

In the selected test, each prompt was exactly **7,818 tokens**. Qwen answered “Lady Gaga” with the evidence at the start or end. With the evidence in the middle, it said the information was missing. I chose that question after an earlier failure, so the example documents one case. The study reports the other questions as well.

[Before README](https://github.com/igoldin670/lost-in-the-middle/blob/6fb2703e3d7de1d27f42f9bb5a540f251602b5a8/README.md) · [After README](https://github.com/igoldin670/lost-in-the-middle/blob/956f7a652dfcead52631a2b8a063b412f721d9e4/README.md) · [Study PDF](https://github.com/igoldin670/lost-in-the-middle/blob/956f7a652dfcead52631a2b8a063b412f721d9e4/docs/Lost_in_the_Middle_Laptop_Study.pdf) · [Raw responses](https://github.com/igoldin670/lost-in-the-middle/blob/956f7a652dfcead52631a2b8a063b412f721d9e4/results/wikipedia-halftime-positions.jsonl)

## How it works

1. **Read the project.** Start with the existing README, the command people actually run, and whatever the repo has to show. That might be a working demo, an example output, or a saved experiment.
2. **Give the reader a route through it.** Open with the project's purpose and put the best example near the top. Keep the shortest verified setup easy to find.
3. **Give the project a recognizable cover.** For a visual refresh, a short banner can introduce the project at a glance. Use a screenshot, diagram, or chart near the finding it helps explain. [This repo’s cover](assets/cover.png) · [Qwen’s schematic banner](https://github.com/igoldin670/qwen-weight-editing/tree/manual-loop-edit-v2#readme)
4. **Verify what the README promises.** Check links and asset paths, try the quick start when the environment supports it, and trace numbers back to their data. For a small experiment, explain which cases were tested and how they were scored.

For a paper reproduction, you can also ask for a study in `docs/`. It explains the original result, how your setup differs, what you observed, and where someone can inspect or repeat the run.

## Install

**Codex** with a version of the [GitHub CLI that supports `gh skill install`](https://cli.github.com/manual/gh_skill_install).

```sh
gh skill install igoldin670/lipstick-on-a-repo lipstick-on-a-repo --agent codex --scope user
```

Open the project you want to work on and start a new Codex chat. Pick one of the prompts below. For a repo-specific install, run the same command from that repo with `--scope project`.

<details>
<summary>Claude Code and manual setup</summary>

For Claude Code, use:

```sh
gh skill install igoldin670/lipstick-on-a-repo lipstick-on-a-repo --agent claude-code --scope user
```

Open the project and run `/lipstick-on-a-repo`, optionally followed by what you want it to focus on.

For manual setup, copy the [skill directory](skills/lipstick-on-a-repo/) into `~/.agents/skills/` for Codex or `~/.claude/skills/` for Claude Code. The install consists of the skill instructions and agent metadata.

</details>

## Prompts to try

**For a portfolio README**

> Use $lipstick-on-a-repo to revise this README for someone reviewing my portfolio. Show one example of the project working and make the quickest way to try it easy to find.

**For a repo that already has good docs**

> Use $lipstick-on-a-repo to improve the opening of this README. Reuse an existing screenshot or diagram if it helps explain what the project does.

**For a paper recreation**

> Use $lipstick-on-a-repo to summarize my results in the README and write a short study in `docs/`. Explain what the paper found, what I tested locally, and what the local results support. Link the raw outputs and commands.

If your project has a specific audience, say who it is and what you want them to notice first. Review the diff for claims about results or setup that you can verify against the project.

[Read the skill](skills/lipstick-on-a-repo/SKILL.md) · [MIT License](LICENSE)
