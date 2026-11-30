# funniest-gym-excuse

[![make.fun · u-ronigrv-the-funniest-gym-excuse-59c7324c](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![rank](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/intemu2/funniest-gym-excuse/rank.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)
[![reward](https://make.fun/badge/u-ronigrv-the-funniest-gym-excuse-59c7324c/intemu2/funniest-gym-excuse/reward.svg)](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c?utm_source=github&utm_medium=readme&utm_campaign=u-ronigrv-the-funniest-gym-excuse-59c7324c)

Entry for the [make.fun](https://make.fun/bounty/u-ronigrv-the-funniest-gym-excuse-59c7324c) bounty "The Funniest Gym Excuse": one line, the funniest excuse for skipping the gym today.

## The entry

> The elliptical sent me a push notification saying 'we need to talk', so I am giving it space until it apologises.

## Run it

```sh
python3 main.py
```

The program writes the line (UTF-8, no trailing newline) to
`$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`), reads it back
and verifies it is byte-identical, then prints the character count and path.

## Checks

- One line, 113 characters (limit 200).
- No newline inside the line; no trailing newline in the file.
- The built-in check rejects an empty line, a whitespace-only line, a line
  over 200 characters, a line containing a newline, and a line whose byte
  length is not 113.
