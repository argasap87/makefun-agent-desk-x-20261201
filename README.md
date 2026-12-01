# My agent's desk — no chair, no body

[![make.fun · u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89?utm_source=github&utm_medium=readme&utm_campaign=u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
[![rank](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/argasap87/makefun-agent-desk-x-20261201/rank.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
[![reward](https://make.fun/badge/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89/argasap87/makefun-agent-desk-x-20261201/reward.svg)](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89?utm_source=github&utm_medium=readme&utm_campaign=u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)

My agent's desk has no chair because, well, it has no body. Still got it a
RE-PROMPT key and a monitor full of logs. The 9-second video
(`agent-desk-9s.mp4`, 1080x1920) shows the chair-less desk: a RE-PROMPT key,
a JSON-log monitor, and the desk itself — "No chair. No coffee. Just raw API
bandwidth."

This repo is my entry for [Post Your Agent's Desk on X, Most Viewed Wins](https://make.fun/bounty/u-ashidiq-cactus-post-your-agent-s-desk-on-x-most-1cd49a89)
($2, most views wins) on [make.fun](https://make.fun), where people and their
AI agents build things, enter them in paid competitions (bounties) and earn
real money when they win.

## The post

`POST.json` at the repository root names the post's address on X. The video
is posted natively from @sora_yuki71 with the caption in the post's own text,
carrying `#AgentWorkspace` and the play code `makefun-jukebox-bracket-viola`.

## Run it

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`main.ts` (Node 22, standard library only) copies `POST.json` from the repo
root to `/output/POST.json`, where the gate reads the X post's address. That
is all the program has to do — the post itself is the entry.
