# Boss AI

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)

**The AI is the boss. You are the employee.**

Boss AI is a small browser game built for [Pollinations Quest #23938](https://github.com/pollinations/pollinations/issues/23938) (*Role reversal: you work for the AI*). The Director — a text model on Pollinations — hands you five absurd office memos. You answer each one in a sentence or two, the Boss grades it, stamps it `APPROVED` / `REVISE` / `REJECTED`, and your mood, KPI and chances of keeping the desk move accordingly. After five memos your annual review is final.

![Boss AI screenshot](screenshot.png)

## Play

**https://baimoyan2005.github.io/boss-ai/**

1. Click **Connect Pollinations** in the header. Sign in with GitHub and approve a scoped key (text models only, default $2 budget, 7 days). The review requests are paid from **your own Pollinations balance** — quest credit works.
2. Click **Clock in**.
3. Read the memo, write your reply, hit **Submit to the Boss**. Word limits and exact-word demands are part of the grade.
4. Survive five memos and read your annual review. Try another shift for a fresh set of memos.

## How it works

- 100% static, single `index.html`. No build step, no backend, no tracking, no cookies of its own.
- Sign-in uses the drop-in `<polli-connect>` web component from `@pollinations/ui`, so the app never sees or stores passwords and never asks for a pasted API key.
- Each review is one call to `https://gen.pollinations.ai/v1/chat/completions` with `openai/gpt-5.4-nano` (a text model available to quest credit; no paid-only models). The model is prompted to return compact JSON with a score and a one-line comment; the page parses it defensively and derives the stamp from the score.
- Memos, boss lines, mood and the final review are computed client-side; only grading uses the model.
- Cost per review is a fraction of a cent; a full five-memo shift is well under $0.01.

## Quest

Built for **#23938 — Role reversal: you work for the AI**:

- The human works for the AI: the Director assigns tasks, sets constraints, grades performance and controls the employee's fate.
- Built on Pollinations models, runs entirely in the browser, Pollinations is the only backend.
- Players sign in with their own account and pay from their own balance; the default experience runs on quest credit.
- New public repository created for this quest; no personal data collected (children can play safely).

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8080
# http://localhost:8080
```

`polli-connect` matches the page URL as the OAuth redirect, so any static host works.

## License

MIT
