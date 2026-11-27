# Agent skills

Global agent skills for GitHub Copilot are declared in `config/skills.txt`, one `owner/repo skill1 skill2 ...` per line. `fresh.sh` installs them with [`npx skills`](https://github.com/vercel-labs/skills) into `~/.agents/skills`, and Topgrade's `skills` step keeps them updated.

Add a skill with `skill_add`, which installs it and records it in `config/skills.txt` (commit the change yourself):

```zsh
skill_add https://github.com/vercel-labs/skills find-skills
skill_add antfu/skills pinia nitro
```

A command copied from [skills.sh](https://skills.sh) also works after `skill_add`. Don't install skills with `gh skill`; Topgrade's `github_cli_skills` step is disabled on purpose.
