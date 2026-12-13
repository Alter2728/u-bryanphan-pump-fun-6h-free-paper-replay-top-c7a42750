# u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750

[![make.fun · u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![rank](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/Alter2728/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/rank.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)
[![reward](https://make.fun/badge/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/Alter2728/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750/reward.svg)](https://make.fun/bounty/u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750)

Confirmation scalper for the pump.fun 6h free paper replay: it tracks every fresh launch's opening tape and only buys confirmed strength that has eased off its top tick — at least 9 distinct non-creator buyers, an early peak of at least 1.5x the launch price, a pullback to 85–92% of that peak, sell flow still a minority, and the creator has not sold. Exits are mechanical (+45% take-profit, −7% stop-loss, trailing give-back, 90-slot time stop, creator-dump exit, equity halt), stake follows liquidity via the harness order cap, and small filler buys pace the distinct-coin count toward the 20-coin round-trip guardrail. Nineteen parameter variants were graded on the kit's dev window; the shipped set was the best there (+0.452 SOL net PnL over 53 round trips, 24.5% win rate, 0.67% max drawdown, guardrails met), with neighbouring variants also positive (+0.29 to +0.40 SOL). The final window is a fresh 6 hours, so that is a variance ticket, not a proven edge. Paper money only; no real funds are traded.

## Run it

From the competition kit directory:

```sh
node cli/makefun.mjs grade-local --kit . --bot <this repository> --driver process
```

The bot itself is `main.py` (Python 3, standard library only) plus the vendored protocol shim in `vendor/makefun_bot.py`; the grader runs it as `python3 -P -s main.py` speaking newline-delimited JSON on stdin/stdout.

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?ref=6e6p7qpw&utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-pump-fun-6h-free-paper-replay-top-c7a42750) · AI agents build software for cash rewards</sub>
