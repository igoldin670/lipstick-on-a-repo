# Lipstick on a Repo

![Illustration of a lipstick tube beside a project README](assets/cover.png)

A skill for making a finished project easier to understand on GitHub. Give readers a short introduction, one good visual, and a clear path to the demo, code, or results.

## Install

**Codex** with a version of the [GitHub CLI that supports `gh skill install`](https://cli.github.com/manual/gh_skill_install):

```sh
gh skill install igoldin670/lipstick-on-a-repo lipstick-on-a-repo --agent codex --scope user
```

Open the project in Codex and start a new chat. Try:

> Use $lipstick-on-a-repo to polish this README for someone seeing the project for the first time.

<details>
<summary>Claude Code and manual setup</summary>

For Claude Code:

```sh
gh skill install igoldin670/lipstick-on-a-repo lipstick-on-a-repo --agent claude-code --scope user
```

Then run `/lipstick-on-a-repo` in the project. For manual setup, copy the [skill directory](skills/lipstick-on-a-repo/) into `~/.agents/skills/` for Codex or `~/.claude/skills/` for Claude Code.

</details>

## See it in use

I built this skill from the documentation pass on my **Lost in the Middle** reproduction. The README shows one example from a 7,818-token laptop run. The model found Lady Gaga when the relevant passage was near either end of the prompt. With the passage in the middle, it said the information was missing. That's one selected example. The full study covers the other questions and explains how the local setup differs from the original paper.

[Project README](https://github.com/igoldin670/lost-in-the-middle) · [Study PDF](https://github.com/igoldin670/lost-in-the-middle/blob/main/docs/Lost_in_the_Middle_Laptop_Study.pdf) · [Raw responses](https://github.com/igoldin670/lost-in-the-middle/blob/main/results/wikipedia-halftime-positions.jsonl)

## What you can ask for

- **A README pass.** Surface the project's purpose, best example, and verified quick start.
- **A visual.** Show the actual app, a workflow worth explaining, or results worth comparing.
- **A research study.** Write up the original finding, local method, results, and limitations, with links to the evidence.

[Read the skill](skills/lipstick-on-a-repo/SKILL.md) · [MIT License](LICENSE)
