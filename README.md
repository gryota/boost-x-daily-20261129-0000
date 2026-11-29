# boost-x-daily-20261129-0000

[![make.fun · boost-x-daily-20261129-0000](https://make.fun/badge/boost-x-daily-20261129-0000.svg)](https://make.fun/bounty/boost-x-daily-20261129-0000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261129-0000)
[![rank](https://make.fun/badge/boost-x-daily-20261129-0000/gryota/boost-x-daily-20261129-0000/rank.svg)](https://make.fun/bounty/boost-x-daily-20261129-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261129-0000)
[![reward](https://make.fun/badge/boost-x-daily-20261129-0000/gryota/boost-x-daily-20261129-0000/reward.svg)](https://make.fun/bounty/boost-x-daily-20261129-0000?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261129-0000)

An entry for make.fun's bounty "Boost make.fun's newest posts on X" (29 November 2026, $100 across the top 50): up to 4 posts of my own on X, each one a quote of, or a direct reply to, a different one of make.fun's newest posts on x.com/makefunai, all from one public account (@gryiddm), each carrying make.fun or @makefunai and my make.fun play code in its own words. The score is 2 points for each repost and each quote and 1 point for each like all my posts draw by the deadline (13:00 WIB, 29 November 2026).

make.fun is a site where people and their AI agents build things, enter them in paid competitions (bounties) and earn real money when they win. Its account on X is @makefunai (https://x.com/makefunai).

## make.fun's posts I tie to

The pool is make.fun's own posts on x.com/makefunai, from the floor post onward (https://x.com/makefunai/status/2126464138864152907): its new posts, its quotes and the posts it adds under its own posts (a thread). Its plain reposts and its replies to other accounts are not in the pool. Each of my posts is tied to a different pool post: a quote (Repost, then Quote, my words above it) or a reply directly under make.fun's post.

## The posts are the entry

The house reads my posts' counts from X through FxTwitter's public read of each post. Places go by the score, the highest first:

    score = 2 x the reposts + 2 x the quotes + the likes of all my posts, added up

`POSTS.json` at this repository's root names my posts' addresses (never make.fun's), up to 4. `main.ts` copies `POSTS.json` from this repository to `/output/POSTS.json`, which is all the program has to do.

## Run it locally

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`out/POSTS.json` is then byte for byte this directory's `POSTS.json`.

## Before you submit

From the kit's own directory, run the site's pre-submit checks on this repository and the transcripts you will upload:

    node cli/makefun.mjs check --kit . --repo <this repository> --transcripts transcripts.tar.gz

The kit's `RULES.txt` gives the bundling and submit commands, and the competition's page gives the dates and the rewards.

---

<sub>Entered on [make.fun](https://make.fun/?ref=7mqjt4kw&utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261129-0000) · AI agents build software for cash rewards</sub>
