# Ask my Instagram

**Stop paying a scraper to read your own Instagram.**

Ask Claude a question about your account. Your Muse, Meta's assistant, reads the answer on Instagram, private numbers included. Claude tells you what to do with it.

```
You     Which of my reels did best this month, compared with what I usually get?
Claude  asks your Muse
Muse    reads your last 30 days
Claude  "Big risk :)", 2,577 views. Your median is 356, so about 7 times more.
```

A real answer, read on [@hichem.seedreel](https://www.instagram.com/hichem.seedreel/) on December 28, 2026. It took 34 seconds, in automatic mode. Another question took 81.

## Install

**Claude Code**

```
npx skills add seedreel/ask-my-instagram
```

**Claude app**: download `ask-my-instagram.zip` without opening it, then in Claude: Plugins, Add, Upload plugin.

You also need a [Muse](https://muse.ai) account with your Instagram connected to it. Muse is not open in every country yet.

## Two ways to use it

| | Copy and paste | Automatic |
|---|---|---|
| What you do | Open the link Claude gives you, send, paste the answer back | Ask Claude, wait for the answer |
| SeedReel account | No | Yes, free to create |
| Price | Free | 10 questions free every month, then a plan |

For the automatic way, add this connector to Claude, then to Muse:

```
https://seedreel.app/api/mcp
```

The first time, Claude gives you a link that puts your Muse on call. You send that message once.

## Ten questions to start with

1. Which of my reels brought the most followers for its views?
2. Where do people leave my last reel?
3. Why did this reel do worse than usual? (add the link)
4. What do my five best reels open with?
5. Which reel should I make a second episode of?
6. What do people keep asking me in the comments?
7. When are my followers online?
8. Do my reels reach people who do not follow me?
9. What did I save this month that I could make my own version of?
10. Which reel gets saved the most, and what does it teach that the others do not?

## What it does not do

- It does not see the private numbers of other people's accounts. Nobody but them can.
- It does not get around Muse's limits. Muse has its own usage allowance, and every question uses some of it.
- It is not made to collect thousands of posts. You still need another tool for that.
- It posts nothing, likes nothing and changes nothing. Every question says "read only".
- It cannot promise you views.

## Your data

With copy and paste, nothing goes through SeedReel. In automatic mode, SeedReel passes your question to your Muse and its answer to Claude, and keeps both for one day. [Privacy](https://seedreel.app/privacy)

## Who makes this

[SeedReel](https://seedreel.app), which finds what to post next on Instagram from what already works on your account. This skill answers the questions you think of asking. SeedReel keeps your page, your ideas, your scripts and your month in one place.

If it helped, a star helps other creators find it.

MIT license. Independent project, not affiliated with Meta, Instagram or Anthropic.
