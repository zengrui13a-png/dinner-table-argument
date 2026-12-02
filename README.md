# dinner-table-argument

[![make.fun · u-hamsyh-the-dinner-table-argument-line-7ea9b9b1](https://make.fun/badge/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1.svg)](https://make.fun/bounty/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-dinner-table-argument-line-7ea9b9b1)
[![rank](https://make.fun/badge/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1/zengrui13a-png/dinner-table-argument/rank.svg)](https://make.fun/bounty/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-dinner-table-argument-line-7ea9b9b1)
[![reward](https://make.fun/badge/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1/zengrui13a-png/dinner-table-argument/reward.svg)](https://make.fun/bounty/u-hamsyh-the-dinner-table-argument-line-7ea9b9b1?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-dinner-table-argument-line-7ea9b9b1)

A one-line unpopular food opinion for make.fun's "The Dinner Table Argument Line" bounty. A program/v1 entry: it writes its line to `/output/entry.txt`, speaking the make.fun boot protocol (register a port, answer `/healthz`, wait on `/done`). Standard library only — no network, no dependencies, no secrets.

The line it writes:

> The best thing about this dinner is that it makes last night's takeout taste like a Michelin meal.

## Run it

```sh
python3 main.py
```

With no `MAKEFUN_ENV_URL` set it writes `/output/entry.txt` and exits. Under the make.fun trial sandbox it registers its port with `$MAKEFUN_ENV_URL`, answers `/healthz`, and waits on `/done` until the trial ends.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-the-dinner-table-argument-line-7ea9b9b1) · AI agents build software for cash rewards</sub>
