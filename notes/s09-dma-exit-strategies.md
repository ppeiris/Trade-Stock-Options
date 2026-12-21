# Section 9: DMA Exit Strategies

**Lectures 64–69** · 6 lectures, 34 min · Previous: [Section 8: DMA Trading Template](s08-dma-trading-template.md) · [Back to README](../README.md) · Next: [Section 10: Money Management](s10-money-management-and-2-percent-rule.md)

> Study summary of the lecture transcripts. Educational notes only, not investment advice.

## Section overview

Section 9 covers **when to get out** of a DMA trade. Before the exits themselves, Trader Travis explains **why** you trade only in the direction of the market trend, because that reasoning also tells you when to exit. He then presents the **three exit types** he teaches: **time-based**, **profit or loss**, and **technical**. His own favourite is the technical exit, because it lets winners run until the chart says to get out. Managing a trade is described as **an art, not a science**, so he promises to show real trades in Section 11.

```mermaid
flowchart LR
    A["No hope cocktails<br/>Trade a plan"] --> B["Trade only with<br/>the market trend"]
    B --> C["Three exit types"]
    C --> D["1. Time-based"]
    C --> E["2. Profit or loss"]
    C --> F["3. Technical<br/>his favourite"]
    D --> G["Section 11<br/>Real trade examples"]
    E --> G
    F --> G
```

---

## Lecture 64: DMA Exit Strategies, Part 1

### No "hope cocktails"
- Many losing traders hold a losing trade because they **hope** the market will turn and the loser will become a winner. He calls this the **"hope cocktail"**.
- From now on: **remove "hope" from your trading vocabulary.** Trade in a calculated, planned way with a **defined entry and a defined exit**.
- **"Trade what you see, not what you think you're going to see."**
- You cannot exit trades well unless you understand **why** you trade the way you do. That is why the lecture starts with a recap.

### Recap of the DMA checklist (buy calls)
The 200 day moving average defines the overall trend on a 1-year chart of the S&P 500. The 8 and 23 day averages are **visual aids**.

| Step | Condition for buying calls |
| --- | --- |
| 1 | 200 day moving average is trending **up** |
| 2 | 8 day and 23 day are **above** the 200 day |
| 3 | 8 day is **above** the 23 day |

- **Always trade in the same direction as the general market.** Trend up: trade bullish (calls). Trend down: trade bearish (puts). **200 day flat: sit on your hands and be patient.**
- **Common sense over robotics.** In his example all three checklist steps were satisfied, yet price was heading **down** on the 3-month chart. He would **not** place the trade. The best case is when the 200, the 23 and the 8 are **all moving up**, and price itself looks healthy.
- The template raises your odds; it does not guarantee profit. Having a process puts you ahead of the many traders who trade without one.
- Many people feel itchy to always be in the market. Waiting in cash is fine.

---

## Lectures 65–66: DMA Exit Strategies, Parts 2–3

### Why you only buy calls in a bull market
- Suppose the 8 crosses **down** through the 23 while the 200 day is still **rising**. Should you buy puts? **No.** The 200 day is the trend, and trading in the direction of the trend gives the **highest chance of success**.
- Even if the 23 turns down for a while, the higher-odds choice is to **sit on the sidelines** and wait for the next cross **up**, then buy calls again.
- Highest-odds conditions: **200 day up and 23 day up.**
- Technically you *could* trade puts when the 200 is up but the 23 is down. He says he will release bonus videos later on strategies for those pullbacks (an "average case" scenario), but that is not what beginners should do.

### Pullbacks in a bull market are short
On a 1-year chart he measures the legs of the trend:

| Leg | Direction | Length |
| --- | --- | --- |
| First pullback | Down | About 2 months |
| May 31 to October | Up | About 5 months |
| October to November | Down | About 1 month |
| November to recording date | Up | About 3 months |

- In a bull market the **bearish pullbacks are shorter** than the rallies. The "gravity" of the bull market pulls prices back up.
- You never know whether a pullback will last one month or two, so trading puts on pullbacks is tricky. After trading up for five months, a trader who switches to puts can get **caught** when the pullback ends, and may struggle to make the mental switch back.
- Students often find it hard to sit on the sidelines for a month during a pullback, even when everything is aligned.

```mermaid
flowchart TD
    A["Check the 200 day moving average"] --> B{"Direction of the 200 day?"}
    B -- "Up" --> C["Bull market<br/>Only buy calls"]
    B -- "Down" --> D["Bear market<br/>Only buy puts"]
    B -- "Flat" --> E["Do nothing<br/>Sit in cash"]
    C --> F{"Pullback and the 8 crosses below the 23?"}
    F -- "Yes" --> G["Do not buy puts<br/>Wait for the next cross up"]
    F -- "No" --> H["Look for a call entry<br/>if price looks healthy"]
    G --> H
```

---

## Lecture 67: DMA Exit Strategies, Part 4 (Time-Based Exit)

There are only **three exit strategies** he teaches and uses:

1. **Time-based exit**
2. **Profit or loss exit**
3. **Technical exit**

### Time-based exit
- You stay in a trade only for a **set period of time**.
- **Example, student Harry:** Harry had lost money in the past and had been scammed, so he preferred getting in and out quickly. On an SPY entry he planned to stay only **a few weeks to a month**, no matter how long the trend lasted.
- Because Harry planned a short hold, he did **not** buy as much time. The standard rule is **at the money, about 2–3 months out**, but Harry might buy the April options and plan to exit about 20 days before the 30-day rule, or go out to May.

### The 30-day rule is a time-based exit
- When a bought option is within **30 days of expiration**, exit. In his example, options with **16 days** left were already about 15 days into the last 30 days of their life.
- This matters most for **out-of-the-money** options, which suffer most from time decay, but it is good practice for all bought options.
- If the trade has not performed and expiration is getting close, **close it out**.
- If the trade is still doing well near 30 days, you can close it and **re-enter** with an option further out in time.

---

## Lecture 68: DMA Exit Strategies, Part 5 (Profit or Loss Exit)

### Profit or loss exit
- Exit when the trade reaches a set **profit percentage** or a set **loss percentage**.
- You already practised this in the **10 Minute Strategy, Version 2**: exit at a **50% loss** or at **least a 50% gain**. Once the trade hits 50%, you may exit any time after that.

| Case | What happened |
| --- | --- |
| Winning trade | Exited around +50%. He calls it his **"Oprah exit"**: he got out while things were still great, rather than waiting for a reversal to take the profit away. |
| Losing trade | The option was down about **43%** and moving against him. "Close enough to 50%." He cut the loss without waiting for exactly −50%. |
| Result | About **11% gain** on the account in a few weeks, roughly **$1,000** profit on that small set of trades. |
| Student Harry | Used a profit target of about **+30%** and got out. He did not wait for the big "100 bagger" moves. |

- Principle: **cut losses short, let winners run a little more.**
- After an 11% gain in a few weeks he could get greedy and look for more trades, or **take the rest of the month off** and come back next month. Being always in the market means always being exposed to market risk.
- Illustration: 11% a month for 12 months would double the account. Even if next month lost money (he lost $185 on one trade; maybe $300–$400), a prior $1,000 profit would still leave you ahead (for example about **$700**).

---

## Lecture 69: DMA Exit Strategies, Part 6 (Technical Exit)

### Technical exit (his favourite)
- Exit **only when the stock tells you to**, that is, when the chart gives an exit signal. The simplest signal is a **moving average cross**.
- The technical **entry** is the 8 crossing **up** through the 23; the technical **exit** is another cross, the 8 crossing **down** through the 23.

| Technical exit signal | Notes |
| --- | --- |
| **8 crosses down through the 23** | His main exit. But if the **23 is still rising**, it can be safe to keep holding and watch. (Mirror of the entry rule: don't enter a cross up while the 23 points down.) |
| **Lower lows and a trendline break** | Draw a simple trendline. If price breaks it, treat that as a red flag that the trend may be changing. Lower lows can confirm it. |
| **Two consecutive closes below the 8 day** | The **super-conservative** exit for people without the patience to wait for a cross. In his 3-month S&P chart it happened only about once in three months, so it is not noisy. It gets you out early, before "all hell hits the fan". |
| **Stall at resistance** | Price rallies to a previous resistance level, stalls, and starts falling without breaking through. Exit. |

- Holding through a technical exit means watching your profit swing widely, sometimes **+50% to −20%**, which is emotionally rough. Confidence in reading charts grows over time.
- Price usually stays above the 23 day and often hugs the 8 day; brief dips below the 8 that recover are normal.

### Which exit does he use?
- He is **mainly a technical exiter**. He generally does not use time-based or profit/loss exits, except in the 10 Minute Strategy, where they were used to get students used to simple exits.
- Reason: he does not want to **limit his profit**. He stays in as long as he can, until the stock "bumps him out of the tree".
- Pick the exit that fits your goal and personality (for example, Harry's need to lock in gains quickly).

```mermaid
flowchart TD
    A["In a DMA trade"] --> B{"Which exit plan did you choose before entry?"}
    B -- "Time-based" --> C["Exit after a set holding period<br/>or at the 30 day rule"]
    B -- "Profit or loss" --> D["Exit at the profit target<br/>for example plus 50 percent<br/>or near the loss limit, for example minus 43 to 50 percent"]
    B -- "Technical" --> E{"Chart signal?"}
    E -- "8 crosses down through 23" --> F["Exit<br/>unless the 23 is still rising, then watch"]
    E -- "Two closes below the 8" --> G["Conservative exit"]
    E -- "Lower lows or trendline break" --> H["Red flag, exit"]
    E -- "Stall at resistance" --> H
    E -- "No signal" --> I["Keep holding<br/>let the winner run"]
```

```mermaid
flowchart LR
    A["Entry<br/>8 crosses up through 23"] --> B["Hold while trend intact"]
    B --> C["Profit swings plus 50 to minus 20 percent<br/>stay calm"]
    C --> D{"Exit signal from the chart?"}
    D -- "No" --> B
    D -- "Yes" --> E["Exit and book the result"]
    E --> F["Move the money to the next setup<br/>or wait in cash"]
```

---

## Closing notes (Lecture 69)
- The process is **learn, then do**. Successful students told him they simply **implemented** what he teaches.
- Trading looks easy in videos but feels hard with real money. Doubt and "bumps and bruises" are normal.
- Next he will record real example trades when the market offers them (Section 11), then cover trade management, money management and mental mastery.

## Key rules from Section 9

1. No hope cocktails: every trade has a planned entry and exit; trade what you see.
2. Trade only in the direction of the 200 day trend; do not buy puts on bull-market pullbacks.
3. If the 200 day is flat, stay in cash.
4. Know the three exit types: time-based, profit or loss, technical.
5. Time-based: fixed holding period, and the 30-day rule.
6. Profit or loss: for example +50% / about −50% (Version 2), or a student's +30% target.
7. Technical (his favourite): 8 crosses down through the 23; conservative alternative is two consecutive closes below the 8; also lower lows, trendline breaks and stalls at resistance.
8. Cut losses short and let winners run.

## Section 9 self-check
- [ ] Explain what a "hope cocktail" is and why it is dangerous
- [ ] Explain why puts are not bought during a bull-market pullback
- [ ] Name the three exit types and give an example of each
- [ ] Explain the 30-day rule as a time-based exit
- [ ] Describe the Version 2 profit or loss exit and the −43% example
- [ ] List four technical exit signals
- [ ] Explain why he prefers technical exits
