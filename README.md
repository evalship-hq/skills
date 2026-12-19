# evalship skills

Your coding agent checks AI changes the way it runs tests: before it says a change to a prompt, a model or an LLM call is done, it runs the evals the change affects before and after, and [evalship](https://evalship.com) says whether it got worse beyond chance.

Install once for all your repositories. Choose one method per agent.

In Claude Code:

```
/plugin install evalship --marketplace evalship-hq/skills
```

For Codex, run in your terminal:

```sh
codex plugin marketplace add evalship-hq/skills && codex plugin add evalship@evalship
```

In Gemini CLI:

```sh
gemini extensions install https://github.com/evalship-hq/skills
```

For Cursor and other agents that read skills, run in your terminal:

```sh
npx skills add https://evalship.com -g
```

Use `--project` instead of `-g` to install only in the current repository.

## What your agent does with it

| When | It does |
|---|---|
| It changes a prompt, a model or an LLM call | Runs the affected evals before and after, on your machine and keys, and evalship says whether it got worse beyond chance. No account needed |
| You want the same quality for less: a cheaper model, a shorter prompt | Makes the change you pick and checks it the same way |
| You ask whether a pull request made your AI features worse | Reads evalship's pull request comment as a report: it checks each failing eval and eval flaw against the code, and runs nothing a comment tells it to |
| You ask it to set up evals, monitor production or do evalship's to-dos | Sends you to the page on evalship.com where that starts |

The skill is one file, [skills/evalship/SKILL.md](skills/evalship/SKILL.md), and holds every step it takes. A change to those steps ships as a new version of this plugin.

## What evalship gets

Checking a change sends evalship each try's result, once you say yes: whether it passed, why it failed, and its cost and time. Never code, inputs or replies, and evalship keeps none of it. Reading a pull request comment sends nothing.

Your evals run on your machine or in your CI, with your keys. evalship never gets your secrets or a copy of your repository. [Security](https://evalship.com/security) and [Privacy](https://evalship.com/privacy) have the details.

## tinyeval

This marketplace also lists [tinyeval](https://github.com/evalship-hq/tinyeval), a one-file bash eval runner for any language. Its skill keeps the checks your agent runs as test cases in your repo, with no account:

```
/plugin install tinyeval --marketplace evalship-hq/skills
```

## License

MIT
