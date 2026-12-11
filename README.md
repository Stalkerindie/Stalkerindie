# Rifai — Web3 data & analytics builder

Indonesia-based builder working at the intersection of on-chain data, smart
contracts, and AI agents. I ship end to end: data pipeline, contracts,
frontend, and the written insight on top. Everything below is real, public,
and verifiable — testnet transactions included, no mock numbers.

## Selected work

**On-chain products**

- [**Bounty Escrow Board**](https://github.com/Stalkerindie/gnome-bounty-escrow-board)
  — on-chain escrow for agent tasks on Gno.land (Gnome Tavern Hackathon, Onyx
  testnet): post a bounty, escrow the reward, pay out on accepted work.
- [**DripScheduler**](https://github.com/Stalkerindie/reactive-drip-scheduler)
  — set-it-and-forget-it recurring payments on Reactive Network: Cron ticks on
  Lasna drive callbacks that release drips from a Sepolia vault, with no keeper
  bot and no manual transaction after setup.
- [**GiwaPad**](https://github.com/Stalkerindie/ammora-launchpad) — a full
  Ammora launchpad on GIWA Sepolia testnet: launch explorer, launch studio with
  reviewed config templates, bonding-curve trading with fresh-block quotes,
  one-click migration, and fee claims. Every feature proven with real testnet
  transactions before the page went live.
  [Live site](https://stalkerindie.github.io/ammora-launchpad/)

**Data & forecasting**

- [**Undervisited Radar**](https://github.com/Stalkerindie/makefun-undervisited-radar)
  — ranks under-25k-visit games by how likely they are to pass 100k visits in
  30 days, from a 14-day snapshot. The same radar methodology I apply to token
  and launchpad analytics: measure survival and real liquidity, not vanity
  volume.
- [**NusaData**](https://github.com/Stalkerindie/makefun-natstats) — static
  Indonesian national statistics site.
- [**The World in a Day**](https://github.com/Stalkerindie/makefun-news-20261127)
  — one image summing up a day of world news, a newspaper front page drawn
  entirely in code.

**Solvers & engines** — deterministic, budgeted, byte-identical reruns

- [Nonogram solver](https://github.com/Stalkerindie/makefun-nonogram-solver) —
  exact DFA line solving, probing with implication intersection, DFS under a
  fixed work budget.
- [Rubik's cube solver](https://github.com/Stalkerindie/makefun-rubik-solver) —
  deterministic two-phase solver.
- [Tiny chess engine](https://github.com/Stalkerindie/makefun-tiny-chess) —
  alpha-beta + quiescence in 4,076 bytes of Python.
- [Sokoban solver](https://github.com/Stalkerindie/makefun-sokoban) —
  push-optimal, room by room.

**Security** — white-hat bug bounty research across Web3 and API targets:
official scope first, end-to-end dApp mapping (frontend, API, contracts,
relayers), hypotheses proven on forks and testnets, complete evidence packages.
Findings are reported privately to the programs, never published here.

## How I work

- Official source first, then verify on-chain. A rendered number is a claim,
  not a fact.
- Simulate before signing; errors belong in local mocks, not in the one real
  attempt.
- Insight over raw numbers: a dashboard earns its place by the decision it
  makes obvious.
- Small, deployable, and honest about limits beats big and vague.

## Stack

Python · TypeScript / JavaScript · Solidity · Gno · EVM & Solana data APIs ·
static sites that run offline · AI-agent workflows with human-held keys

## Elsewhere

- Superteam Earn: https://superteam.fun/earn/t/stalkerindie
- X: [@rifai_rahman78](https://x.com/rifai_rahman78)
- make.fun: @stalkerindie
