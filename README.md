# Skills

Agent skills for Claude Code and Codex.

| Skill | What it does | Needs |
| --- | --- | --- |
| [step-by-step](skills/step-by-step/SKILL.md) | Walks through a plan or answer one topic at a time, keeping the full detail available. | Nothing extra |
| [dispatch](skills/dispatch/SKILL.md) | Asks open sessions to finish work they own, then has one scout per project pick up work nobody owns. | T3 Code, and a global `AGENTS.md` that says which model and effort new sessions should use |

Both run only when called by name: `/step-by-step` in Claude Code,
`$step-by-step` in Codex. Calling `dispatch` approves every message and
thread it creates.

## Install

Clone the repository and keep the checkout, because the skills are linked to it:

```sh
git clone https://github.com/applewiskey/skills.git
cd skills
```

Then link the skills. Codex reads `~/.agents/skills`; Claude Code
reads `~/.claude/skills`. An existing skill with the same name is left alone.

```sh
mkdir -p ~/.agents/skills ~/.claude/skills
for skill in step-by-step dispatch; do
  for dir in ~/.agents/skills ~/.claude/skills; do
    if [ -e "$dir/$skill" ] || [ -L "$dir/$skill" ]; then
      echo "Skipped, already exists: $dir/$skill"
    else
      ln -s "$PWD/skills/$skill" "$dir/$skill"
    fi
  done
done
```

## Layout

Each skill is a directory under `skills/`. `SKILL.md` holds the instructions
and `agents/openai.yaml` the Codex settings. To add one, create its directory,
then add it to the table and the install loop above.

## License

[MIT](LICENSE)
