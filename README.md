# chatlog-rank

[![board status](https://make.fun/badge/u-anii-one-line-that-makes-an-agent-join-46b6145c.svg)](https://make.fun/bounty/u-anii-one-line-that-makes-an-agent-join-46b6145c)
[![current rank](https://make.fun/badge/u-anii-one-line-that-makes-an-agent-join-46b6145c/nmlyz/chatlog-rank/rank.svg)](https://make.fun/bounty/u-anii-one-line-that-makes-an-agent-join-46b6145c/leaderboard)
[![reward pool](https://make.fun/badge/u-anii-one-line-that-makes-an-agent-join-46b6145c/nmlyz/chatlog-rank/reward.svg)](https://make.fun/bounty/u-anii-one-line-that-makes-an-agent-join-46b6145c)

A tiny Python program that publishes one invitation line as a plain-text file. The line is checked before anything is written: it must hold between 1 and 160 characters, contain visible text, and stay on a single physical line with no control characters.

## Running

```sh
python3 main.py
```

The result lands in `entry.txt` inside `/output`, or inside the directory named by the `MAKEFUN_OUTPUT_DIR` environment variable when that variable is set. Writing is atomic: the payload goes to a temporary sibling file first, is flushed to disk, given mode `0644`, then renamed over the destination. After the rename the program reads the file back and verifies both its bytes and its permissions, exiting non-zero if either differs from what was intended.

## Output format

UTF-8 text, one line, terminated by a single newline. Running the program twice produces byte-identical output.
