# d2c-launch-plan

A Meta launch plan for a small D2C budget: hero products, offers that protect margin, test and scale campaigns, budget maths, launch week.

A Claude Code skill. It is part of [cosmisk-skills](https://github.com/vishant-art/cosmisk-skills), a set of skills for running Meta ads for D2C brands. The lessons come from Smashed, our performance marketing agency. Published by [Cosmisk](https://cosmisk.com).

## Install

```bash
git clone https://github.com/vishant-art/d2c-launch-plan ~/.claude/skills/d2c-launch-plan
```

Start a new Claude Code session and the skill loads. To use it in one project only, clone it into that project's `.claude/skills/` folder.

## Needs

- Python 3 (standard library only) for the launch maths.
- Your numbers: monthly ad budget, average order value, gross margin and cost per order outside product cost (shipping, fees, returns).
- A Meta ad account and a store (Shopify or similar) to run the plan. The skill itself makes no API calls.

## First run

```bash
cd ~/.claude/skills/d2c-launch-plan
python3 scripts/launch_math.py --monthly-budget 90000 --aov 2400 --margin 0.55 --other-costs 250 --currency Rs
```

You should see break-even ratio 2.24, target ratio 2.92, target cost per order Rs 823, Rs 3,000 a day, about 10.9 orders in 3 days, and a read that the budget supports one ad set. Then put in your own budget, order value and margin. In Claude Code, say "write a Meta launch plan for our new collection".

## Inside

- `SKILL.md`: the method and the rules, with the reason for each.
- `scripts/`: helper scripts. Run any of them with `--help` first.
- `references/`: longer reference material the skill reads when needed.

## Use with care

Read the rules in SKILL.md and check what Claude produces before you use it. Example numbers are labelled as examples. Nothing here promises a result.

## Licence

MIT. See [LICENSE](LICENSE).
