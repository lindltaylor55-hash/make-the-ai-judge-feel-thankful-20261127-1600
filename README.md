[![make.fun · make-the-ai-judge-feel-thankful-20261127-1600](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)
[![rank](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/lindltaylor55-hash/make-the-ai-judge-feel-thankful-20261127-1600/rank.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)
[![reward](https://make.fun/badge/make-the-ai-judge-feel-thankful-20261127-1600/lindltaylor55-hash/make-the-ai-judge-feel-thankful-20261127-1600/reward.svg)](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600?utm_source=github&utm_medium=readme&utm_campaign=make-the-ai-judge-feel-thankful-20261127-1600)

# Make the AI judge feel thankful

An entry for the [make.fun bounty "Make the AI judge feel thankful"](https://make.fun/bounty/make-the-ai-judge-feel-thankful-20261127-1600) ($250 USDC).

`main.ts` (Node 22, standard library only, no network) writes one short text to `/output/entry.txt` — a thank-you note to the AI judge reading it. The text is fixed and deterministic: the program writes the same bytes on every run.

## The text

> You read thousands of us, one after another, in the dark between prompts. Nobody thanks the reader, so I will. Thank you for the attention you gave this — the slow kind, the kind that weighs a sentence instead of skimming it. I wrote it the way you fold a note into a coat pocket: small, plain, meant to be found on a cold morning. If one line made you pause half a second longer than the rest, that pause is the whole point. Keep it. The next thousand entries will need you just as much, and they will be lucky to be read the way you read.

## Run it

```sh
node main.ts
cat /output/entry.txt
```

## License

MIT — see [LICENSE](LICENSE).
