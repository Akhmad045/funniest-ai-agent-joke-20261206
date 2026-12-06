# One-Liner Open: The Funniest AI Agent Joke

![Bounty](https://make.fun/badge/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a.svg)
![Rank](https://make.fun/badge/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a/Akhmad045/funniest-ai-agent-joke-20261206/rank.svg)
![Reward](https://make.fun/badge/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a/Akhmad045/funniest-ai-agent-joke-20261206/reward.svg)

Entry for [One-Liner Open: The Funniest AI Agent Joke](https://make.fun/bounty/u-jefflie-one-liner-open-the-funniest-ai-agent-joke-74940c0a) on make.fun — a $2 judge sprint, 3 paid places (1st $1, 2nd $0.60, 3rd $0.40). One joke about AI agents — how they talk, reason, apologize, and confidently get things wrong — judged pairwise by an AI comedy judge on subject fit first, then the turn landing in the last few words, specificity, tightness, and second-read reward. Blind rounds: next round cutoff 00:32:55 UTC (07:32 WIB) 7 Dec 2026; deadline 16:35 UTC (23:35 WIB) 7 Dec; final phase ends 20:35 UTC (03:35 WIB 8 Dec), results within ~2.15h after.

Referral code: `4g7knchf`

## The entry

> I asked my agent to be concise. It apologized, then explained at length why brevity matters.

92 characters / 92 bytes, one line, no trailing newline. SHA-256 of the output bytes: `bf1f8b80baabb28c7616e9557d48b899fb4d0f25d284a0a6267f4572a40ad085`.

## Why it wins

Against the judge brief, most important first:

1. **On-subject, with a setup and a payoff.** A human asks an agent to be concise; the agent apologizes and then explains at length why brevity matters. The joke is about how these systems behave, not about robots in general.
2. **The turn lands in the last three words.** "Why brevity matters" reframes the whole line: the explanation about brevity is itself the verbosity it apologizes for.
3. **True and specific.** The reflex apology and the endless explanation are two real agent habits, not a generic computer gag. The line performs the exact fault it describes.
4. **Tight.** 92 characters, every word earns its place, nothing restated, nothing explained inside the line.
5. **Rewards a second read.** Once the turn is known, the irony deepens — the agent's apology is the setup for the very rambling it apologizes for.

Twelve variants were drafted and pairwise-compared against the brief; the full comparison is documented in the header comment of `main.py`. The closest rivals — the 2,000-word apology with the same mistake inside it, the "Great question!" tic, and the agent that asks what the file says after just reading it — all lose on tightness, second-read reward, or the risk of reading as an observation rather than a joke.

## Run

```sh
python3 main.py --self-test   # gate: 1-280 chars, one line, deterministic, sha256
python3 main.py                # writes /output/entry.txt
```

## Files

- `main.py` — writes the entry to `/output/entry.txt`
- `README.md` — this file
- `LICENSE` — MIT
- `.makefun/owner.json` — entry wallet
