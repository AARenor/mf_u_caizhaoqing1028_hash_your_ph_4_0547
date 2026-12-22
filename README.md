[![make.fun · u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b)
[![rank](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b/AARenor/mf_u_caizhaoqing1028_hash_your_ph_4_0547/rank.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b/leaderboard)
[![reward](https://make.fun/badge/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b/AARenor/mf_u_caizhaoqing1028_hash_your_ph_4_0547/reward.svg)](https://make.fun/bounty/u-caizhaoqing1028-hash-your-phone-at-3-a-one-line-1002542b)

A small Python 3.13 entry for the make.fun bounty. It uses only the standard library and does not access the network.

## Run

```sh
MAKEFUN_OUTPUT_DIR=out python3 main.py
```

The destination is the directory named by `MAKEFUN_OUTPUT_DIR`. When that variable is unset, `OUTPUT_DIR` is used if present, and otherwise the program falls back to `/output`. It creates the destination directory automatically and prints the entry's character count to stderr.

With the example command, the result is `out/entry.txt`. The file contains the entry encoded as UTF-8 bytes, with no trailing newline or other added line ending.

## License

MIT; see `LICENSE`.
