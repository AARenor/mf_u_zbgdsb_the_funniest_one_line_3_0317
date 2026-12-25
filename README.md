# Wi-Fi excuse entry

This repository contains a small Python 3.13 program that writes the bounty entry to `entry.txt`. It uses only the standard library and performs no network access.

## Run

From the repository root, run:

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

`MAKEFUN_OUTPUT_DIR` selects the output folder. When it is unset, `OUTPUT_DIR` is used; when both are unset, the program writes to `/output`. The folder is created automatically, and the character count is printed to stderr.

For the command above, the result is `out/entry.txt`. The file contains the entry encoded as UTF-8, with no trailing newline and no additional bytes.

[![make.fun · u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221)
[![rank](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221/AARenor/mf_u_zbgdsb_the_funniest_one_line_3_0317/rank.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221/leaderboard)
[![reward](https://make.fun/badge/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221/AARenor/mf_u_zbgdsb_the_funniest_one_line_3_0317/reward.svg)](https://make.fun/bounty/u-zbgdsb-the-funniest-one-line-excuse-your-wi-fi-bad98221)
