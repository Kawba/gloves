# gloves

A skill that stops AI coding agents from overengineering.

In 2007 The Daily WTF published [The Complicator's Gloves](https://thedailywtf.com/articles/the_complicator_0x27_s_gloves). Someone asked why nobody had invented heated handlebar grips for a bicycle. A thread of engineers designed dynamos, battery backups and a jacket that pumps warm water to your hands. Then one person pointed out that most people wear gloves.

AI agents are Complicators by default. Ask for a retry and you get a retry framework. This skill gives the agent one habit: before building, state the real problem, look for the thing that already solves it, and justify every part beyond that.

The whole skill is one file: [`skills/gloves/SKILL.md`](skills/gloves/SKILL.md).

## Install

### Claude Code

```
/plugin marketplace add Kawba/gloves
/plugin install gloves@gloves
```

Or without the plugin system, copy the folder into your skills directory:

```sh
git clone https://github.com/Kawba/gloves
cp -r gloves/skills/gloves ~/.claude/skills/        # all projects
cp -r gloves/skills/gloves your-project/.claude/skills/   # one project
```

### Other agents that support Agent Skills

The skill uses the standard `SKILL.md` format, so it works in any agent that reads it (Codex, Cursor, Gemini CLI, Copilot and others). Copy `skills/gloves` into that agent's skills directory, or use the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add Kawba/gloves
```

### Anything else

Paste the body of [`SKILL.md`](skills/gloves/SKILL.md) into your `AGENTS.md`, rules file or system prompt.

## Use

The agent loads the skill on its own when it plans or designs something. You can also ask for it directly:

- `/gloves` in Claude Code
- "gloves?" or "is this overengineered?" after the agent proposes a plan

To have it applied to every task, add one line to your `CLAUDE.md` or `AGENTS.md`:

```
Before implementing any plan, run the gloves check.
```

## What it does

Before building, the agent:

1. States the actual problem in one sentence (cold hands, not missing heated grips).
2. Looks for the gloves: what already exists in the codebase, the standard library, the platform or the installed dependencies.
3. Treats "nothing like this exists" as a warning that people solve it another way.
4. Finds the smallest change that fully solves the problem.
5. Names a present requirement for every part beyond that, and removes the parts that have none.

It does not mean doing less than was asked, taking the quickest hack, or overriding you. If you want the heated grips, the agent says "gloves" once and then builds the grips well.

## Credit

The principle and the story belong to Alex Papadimoulis and [The Daily WTF](https://thedailywtf.com/articles/the_complicator_0x27_s_gloves). Go and read the original.

## License

[MIT](LICENSE)
