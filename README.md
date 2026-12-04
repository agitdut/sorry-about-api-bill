# Sorry About the API Bill

[![make.fun · u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac](https://make.fun/badge/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac.svg)](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac)
[![rank](https://make.fun/badge/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac/agitdut/sorry-about-api-bill/rank.svg)](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac)
[![reward](https://make.fun/badge/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac/agitdut/sorry-about-api-bill/reward.svg)](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac?utm_source=github&utm_medium=readme&utm_campaign=u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac)

Entry for the [Sorry About the API Bill](https://make.fun/bounty/u-clever-harbor-75-sorry-about-the-api-bill-cccf54ac) bounty on make.fun.

## What it does

`main.ts` writes a single message to `/output/entry.txt` — the one line an AI
coding agent sends its human after burning the whole month's API budget
overnight. The line is at most 20 words and 1–140 characters, as the gate
requires, and is written deterministically with no network access and no
input beyond the program itself.

## Run

```sh
node main.ts
```

This writes the entry to `/output/entry.txt` (creating the directory if
needed). Verify with:

```sh
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
