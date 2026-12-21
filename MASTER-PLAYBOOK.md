# Master Playbook: How to Trade Stock Options

**Course:** *How to Trade Stock Options: Profiting in Up and Down Markets* by Trader Travis (Travis Wilkerson) · 17 sections, 132 lectures.

This playbook pulls the whole course into one operational reference: what to prepare, what to trade, when to enter, how to exit, how much to risk, and how to think. Each part links to the section notes it comes from. It is a study aid, not investment, tax or legal advice. Returns quoted from the lectures are the instructor's own examples and claims, not promises.

[Back to README](README.md) · [Curriculum](curriculum.md) · Previous: [Section 17: Option Profit Hall of Fame](notes/s17-hall-of-fame.md)

---

## Contents

1. [The big picture](#1-the-big-picture)
2. [Financial foundation](#2-financial-foundation)
3. [The 7-step trading process and the 3 core questions](#3-the-7-step-trading-process-and-the-3-core-questions)
4. [Market mood and trend filter](#4-market-mood-and-trend-filter)
5. [Strategy A: DMA Trading Template](#5-strategy-a-dma-trading-template)
6. [Strategy B: 10-Minute MarketClub Strategy](#6-strategy-b-10-minute-marketclub-strategy)
7. [Option and strike selection](#7-option-and-strike-selection)
8. [Exit playbook](#8-exit-playbook)
9. [Money management and the 2% rule](#9-money-management-and-the-2-rule)
10. [5-Year Retirement Plan blueprint](#10-5-year-retirement-plan-blueprint)
11. [Mental mastery and the 7 deadly sins](#11-mental-mastery-and-the-7-deadly-sins)
12. [Printable checklists](#12-printable-checklists)
13. [Section map](#13-section-map)

---

## 1. The big picture

```mermaid
flowchart TD
    A["Prepare<br/>Foundation, debt, emergency fund, paper account"] --> B["Screen what to trade<br/>Liquid ETFs or IBD 50 watch list"]
    B --> C{"Market trend filter<br/>200 day direction"}
    C -- "Up" --> D["Look for calls"]
    C -- "Down" --> E["Look for puts"]
    C -- "Flat or transition" --> Z["Cash is a position<br/>Wait"]
    D --> F{"Entry setup<br/>DMA checklist or MarketClub triangles"}
    E --> F
    F -- "Not met" --> Z
    F -- "Met" --> G["Select option<br/>ATM, 2 to 3 months out<br/>Limit order after first hour"]
    G --> H["Size the trade<br/>Risk 1 to 2 percent, total open risk 10 percent or less"]
    H --> I["Manage by written exits<br/>Technical, profit or loss, time"]
    I --> J{"Exit signal?"}
    J -- No --> I
    J -- Yes --> K["Close the trade"]
    K --> L["Journal and review<br/>Follow the rules, not the hope"]
    L --> B
```

**Core idea:** trading is a process, not a single signal. The instructor says trading is **80% mental and 20% technical**, and that success on average takes **1 to 3 years**.

---

## 2. Financial foundation

From [Section 1](notes/s01-getting-started.md), [Section 7](notes/s07-three-most-important-questions.md), [Section 8](notes/s08-dma-trading-template.md) and [Section 10](notes/s10-money-management-and-2-percent-rule.md).

- **Money management starts at home:** spend less than you earn, then save and invest the rest.
- **Get out of consumer debt** and build a **6–12 month emergency fund** before trading aggressively.
- **80/20 split of stock-market money:**

| Portion | Share | Purpose |
| --- | --- | --- |
| Long-term account | **80%** | Index or mutual funds, covered calls on long-term holdings; mostly "set it and forget it" |
| Short-term account | **20%** | Directional option trades (buying calls and puts), the riskiest part |

- **Starting tiers for the short-term account:**

| Tier | Short-term account | Guidance |
| --- | --- | --- |
| Best case | $10,000–$30,000 | Room for mistakes; start small (for example about $100 per trade on $10,000) and scale up with skill |
| Average case | $5,000–$10,000 | Workable with patience and conservative risk |
| Worst case | $2,000–$5,000 | Not recommended below $5,000 |
| Grass roots | Under $2,000 | Paper trade and keep saving |

- **Brokerage setup:** approval to buy calls and puts, check option fees against account size, and practice on a paper-trading platform. Consider a Roth IRA for tax-free trading only after checking with a tax professional.
- **Never** borrow, take loans against a house, or bet the whole account to trade. Don't raid retirement accounts before you have proven you can trade ([Section 15](notes/s15-course-bonuses.md)).

---

## 3. The 7-step trading process and the 3 core questions

From [Section 7](notes/s07-three-most-important-questions.md).

| Question | Steps |
| --- | --- |
| **1. What do I trade?** | **Step 1** Fundamental analysis · **Step 2** Build a stock watch list |
| **2. When do I trade?** | **Step 3** Technical analysis · **Step 4** Find potential trades · **Step 5** Follow-through rules |
| **3. How do I manage risk and profits?** | **Step 6** Exit strategy (planned before entry) · **Step 7** Money management |

- **What:** narrow 5,000+ stocks to a watch list of about 50–100. The instructor's shortcut is liquid ETFs (his "ETF Guide" watch list of seven ETFs). ETFs have huge volume, tight bid/ask spreads, cheaper options and fewer violent gaps.
- **Naked chart test:** look at a 1-year chart with no indicators and ask, "If I held this for my family's wealth, would I be happy with it?"
- **Stocks instead of ETFs:** start with the **IBD 50** list from Investor's Business Daily ([Section 8](notes/s08-dma-trading-template.md)).
- **When:** trade in the direction of the trend ("don't fight the tide"), and require follow-through before entering.
- **Risk:** plan the exit **before** entering, and decide in advance how much you are willing to lose.
- If results are poor, look for the weak spot in the basics rather than a new strategy: "everything ties together." Learn the process well enough to teach it.

---

## 4. Market mood and trend filter

From [Section 8](notes/s08-dma-trading-template.md), [Section 9](notes/s09-dma-exit-strategies.md) and [Section 13](notes/s13-qa-and-market-updates.md).

| Market condition | Action |
| --- | --- |
| **200 day moving average rising** | Bullish: buy **calls** |
| **200 day moving average falling** | Bearish: buy **puts** |
| **200 day flat, or sideways/choppy chart** | **Do nothing**, sit on your hands |
| **Transition period** (up to down, or down to up) | Usually stay in **cash** |

- **No puts in a bull market:** if the 8 crosses below the 23 while the 200 day is still rising, don't buy puts. Wait on the sidelines for the next cross up, then buy calls again. Highest-odds condition: **200 day up and 23 day up**.
- **Cash is a position.** Never force a trade; "patience equals profits."

**Four stages of a bear market** (clues, not fixed rules; the lectures describe them with the 7, 30 and 200 day averages):

| Stage | Clue | Meaning |
| --- | --- | --- |
| 1 | 7 day crosses **below** the 30 day | Early warning |
| 2 | The cross holds and the **30 day turns down** | Usually a normal pullback |
| 3 | Everything points down and the **30 day crosses below the 200 day** | Start considering bearish strategies |
| 4 | The **200 day turns down** | Bear market confirmed |

**December caution:** holiday volume drops, trading is thin and prices swing unpredictably, and tax-loss selling can add pressure. The instructor cannot recall opening a directional trade in December, and uses that time for continuing education.

---

## 5. Strategy A: DMA Trading Template

From [Section 8](notes/s08-dma-trading-template.md) and [Section 9](notes/s09-dma-exit-strategies.md). DMA = daily moving average. Chart: daily, with the **200**, **23** and **8** day simple moving averages.

**3-part entry checklist for calls:**

| # | Check |
| --- | --- |
| 1 | The **200 day** moving average is pointing **up** |
| 2 | The **8 and 23 day** moving averages are both **above the 200 day** |
| 3 | The **8 day** is **above the 23 day** |

For **puts** in a confirmed downtrend, mirror the rules: the 200 day points down and the shorter averages sit below it.

**Entry timing:**
- The template allows a "random entry" any time all items hold, but the **ideal entry** is **right after a pullback, when the 8 crosses back up through the 23**. You buy cheaper and find out quickly if you are wrong.
- A trend-line break just before the cross adds confidence.
- **Avoid** a cross up while the **23 is still pointing down**, stagnant or choppy averages, and **late entries** near the top, which risk landing in a transition.
- If you miss the ideal entry, prefer waiting, even for months, over chasing.

```mermaid
flowchart TD
    A["Daily chart: 8, 23 and 200 day SMAs"] --> B{"200 day direction?"}
    B -- "Flat" --> Z["No trade: stay in cash"]
    B -- "Down" --> P["Bearish setup<br/>Mirrored checklist for puts"]
    B -- "Up" --> C{"8 and 23 both above the 200?"}
    C -- No --> Z
    C -- Yes --> D{"8 above the 23?"}
    D -- No --> W["Wait for the 8 to cross above the 23<br/>after a pullback"]
    W --> D
    D -- Yes --> E{"23 still pointing down,<br/>chop, or late entry?"}
    E -- Yes --> Z
    E -- No --> F["Enter: buy ATM calls<br/>2 to 3 months out, within 2 percent risk"]
    P --> Q{"Mirror checklist met?"}
    Q -- No --> Z
    Q -- Yes --> R["Enter: buy ATM puts<br/>within 2 percent risk"]
    F --> G{"In the trade: exit signal?"}
    R --> G
    G -- "Calls: 8 crosses down through 23<br/>or 2 closes below the 8" --> X["Technical exit"]
    G -- "Profit or loss target hit" --> X
    G -- "30 days or less to expiration" --> X
    G -- "No signal" --> G
    X --> L["Log the trade and review"]
```

---

## 6. Strategy B: 10-Minute MarketClub Strategy

From [Section 6](notes/s06-10-minute-trading-strategy.md). Version 1 uses the 8 and 23 day moving averages; Version 2 adds MarketClub.

**V1 (moving averages, proof of concept):**
- **Uptrend:** 23 rising, 8 above 23, price above the 8 → buy a **call**. **Downtrend:** mirror → buy a **put**.
- **Exit:** calls after **2 consecutive closes below the 8**; puts after 2 consecutive closes above the 8.

**V2 (MarketClub) scan:**
1. Check the trend scores of the big three: Dow, S&P 500 and Nasdaq.
2. **Smart Scan → Trade Triangles:** weekly or monthly triangle **within the last week**.
3. **Chart Analysis Score +90 to +100** for calls (or −90 to −100 for puts). The course calls 85–100 a strong trend; in practice the instructor focused on 90–100.
4. Stock price about **$50 or more**, daily volume **1 million shares or more**, option **open interest 100+**.
5. Review the 6-month and 1-year charts; skip contradicting signals and weak charts. Trade **with** the market direction.
6. Pick the one or two best candidates rather than every match.

**V2 exit (+50% / −50% rule):** take profit any time after a **+50%** gain; **exit at a −50% loss** without arguing. Watch for greed and fear of giving back gains.

**Option choice (both versions):** ATM or slightly OTM, **45+ days** to expiration, open interest 100+, about $500 per paper trade.

---

## 7. Option and strike selection

From [Section 3](notes/s03-option-basics-lesson-2.md), [Section 7](notes/s07-three-most-important-questions.md) and [Section 8](notes/s08-dma-trading-template.md).

| Item | Beginner default |
| --- | --- |
| Strike | **At the money** (balances cost, risk and reward) |
| Expiration | **About 2–3 months** out |
| Time decay | Respect the **30-day rule**: bought options decay fastest in the last 30 days |
| Weeklies | **Avoid in year 1** ("all in" trades with no room for error) |
| Order type | **Limit order near the middle of the bid/ask spread** |
| Timing | **Avoid the first hour after the open** ("amateur hour"); prices usually settle about 30 minutes after the open |
| Underlying | Liquid ETFs, or IBD 50 stocks |

- **In the money:** most dollars, lowest percent return, least risky if wrong. **Out of the money:** highest percent potential, but loses value fastest.
- Focus on **value**, not the cheapest option.
- Don't pay for months of time value if you only plan to hold a week or two.

---

## 8. Exit playbook

From [Section 9](notes/s09-dma-exit-strategies.md). **No "hope cocktails":** every trade has a defined entry and a defined exit. "Trade what you see, not what you think you're going to see."

| Exit type | Rule |
| --- | --- |
| **Technical** (his favourite) | **Calls:** the **8 crosses down through the 23** (if the 23 is still rising, it can be safe to keep holding and watch). **Conservative:** **2 consecutive closes below the 8**. Also red flags: lower lows with a trendline break, or a stall at resistance. Puts mirror these. |
| **Profit or loss** | For example **+50%** (take profit any time after) and about **−50%** (cut the loss; "close enough" is fine). A student used a **+30%** target. |
| **Time-based** | A fixed holding period, plus the **30-day rule**: exit or roll when the option is within 30 days of expiration. |

- **Cut losses short, let winners run.** Don't argue with the stock.
- After a good run, it is fine to step back rather than force more trades.

---

## 9. Money management and the 2% rule

From [Section 1](notes/s01-getting-started.md) and [Section 10](notes/s10-money-management-and-2-percent-rule.md).

- **Risk 1–2% of the account per trade.** On a $10,000 account, 2% is **$200**.
- **Total open risk ≤ 10%** of trading capital across all open trades ($1,000 on $10,000).
- **Risk ≠ invest.** Either (1) invest only the risk amount, so even a total loss is capped at 2%, or (2) invest more and exit when the loss reaches the risk amount (for example a 50% stop on a roughly $400–$470 position).
- **Equal dollar sizing ("million dollar tip"):** keep the dollar amount of every trade about the same, so one oversized loser cannot wipe out several winners.
- Only invest money you are willing to lose. Profit on paper first.

```mermaid
flowchart TD
    A["Account balance"] --> B["Risk per trade = 1 to 2 percent"]
    A --> C["Total open risk cap = 10 percent"]
    B --> D{"How to cap the loss?"}
    D -- "Method 1" --> E["Invest only the risk amount"]
    D -- "Method 2" --> F["Invest more, exit when loss reaches the risk amount"]
    E --> G["Keep dollar size similar across trades"]
    F --> G
    G --> H{"Open risk after this trade<br/>10 percent or less?"}
    C --> H
    H -- No --> I["Skip or reduce the trade"]
    H -- Yes --> J["Place the trade with a planned exit"]
```

**Survival and drawdown recovery:**

| Amount per trade ($10,000 account) | Losing trades (total loss) to wipe out the account |
| --- | --- |
| $1,000 (10%) | **10** |
| $200 (2%) | **50** |

| Account loss | Gain needed to break even |
| --- | --- |
| 10% | 11.1% |
| 20% | **25%** |
| 30% | about 42.9% |
| 50% | **100%** |

- **You don't need a high win ratio.** A student grew an account about 29% in 3 months with 17 winners and 28 losers; many small losses are outweighed by a few big winners.
- Follow the three steps: **back-test, paper trade, then real money**.

---

## 10. 5-Year Retirement Plan blueprint

From [Section 12](notes/s12-5-year-retirement-plan.md).

- **"Retirement"** here means choosing to work with financial peace of mind, not stopping work.
- **Blueprint:** start with **$12,000**, aim for about **40% a year**, add about **$100 a month**, commit to **five years**.
- The lecture says this reaches about **$100,000**. **Honest compounding math:** $12,000 + $100/month at 40% a year reaches only about **$78,000–$80,000** after five years. Treat "$100K" as a rounded, optimistic target. Reaching $100,000 would need roughly $400 a month, a higher return, or a larger start.

| Account | Monthly income at 40% a year | Yearly income |
| --- | --- | --- |
| $100,000 | about $3,300 | about $40,000 |
| $200,000 | about $6,600 | about $80,000 |
| $300,000 | about $10,000 | about $120,000 |

All figures assume a steady 40% every year; real results vary year to year.

```mermaid
flowchart LR
    A["Years 0 to 1<br/>Learn, back-test, paper trade<br/>Start real money small"] --> B["Years 1 to 2<br/>Follow one template<br/>Risk 1 to 2 percent per trade"]
    B --> C["Years 2 to 4<br/>Scale size with skill<br/>Keep the 80/20 split"]
    C --> D["Year 5<br/>Lecture target about 100,000 dollars<br/>Math check about 78,000 to 80,000 dollars"]
    D --> E["Income focus<br/>About 3,300 dollars a month<br/>at 40 percent on 100,000 dollars"]
```

- "Most people overestimate what they can do in one year and underestimate what they can do in five years."

---

## 11. Mental mastery and the 7 deadly sins

From [Section 14](notes/s14-mental-mastery.md) and [Section 15](notes/s15-course-bonuses.md).

- **80/20 (Pareto) rule:** spend about **80%** of your effort on your mind, habits and psychology, and **20%** on techniques and strategies.
- **Manage fear, don't try to eliminate it.** Size trades so mistakes don't hurt, check your beliefs against the facts, and remember you control how much you lose.
- **Knowing is not enough; you must do.** Discipline is a muscle, built with small, repeated challenges.
- "Would you rather be right, or would you rather be rich?"
- **3-tier goals:** set an **income goal** and an **intangible goal**, each at **minimum, target and outrageous** levels, and write down your why.

**The 7 deadly sins of options trading:**

| # | Sin | Antidote |
| --- | --- | --- |
| 1 | Payback (revenge trading) | Follow the exit rules; step back after losses |
| 2 | Bright shiny object syndrome | Stick with one proven system |
| 3 | Trading what you think | Trade what you see |
| 4 | Over-trading | Patience; cash is a position |
| 5 | The million-in-a-year mindset | Think in five-year terms |
| 6 | The loser sin (defeatism) | Persist and learn from mistakes |
| 7 | Sloth (laziness, cutting corners) | Do the exercises and keep a journal |

---

## 12. Printable checklists

### Pre-trade checklist

- [ ] Foundation in place: no consumer-debt pressure, emergency fund, only risk money I can afford to lose
- [ ] Underlying is on my watch list (liquid ETF or IBD 50 stock)
- [ ] 200 day direction checked: up → calls, down → puts, flat → no trade
- [ ] Not a transition period, choppy market, or low-volume December
- [ ] Strategy A: 200 up, 8 and 23 above the 200, 8 above the 23; ideally after a pullback cross; 23 not pointing down
- [ ] Strategy B: recent weekly/monthly trade triangle, score +90 to +100 (calls), price, volume and open interest filters met
- [ ] Follow-through confirmed; not chasing a late entry
- [ ] Option: ATM, about 2–3 months out, not a weekly
- [ ] Risk per trade 1–2%; total open risk after this trade ≤ 10%; dollar size similar to other trades
- [ ] Exit plan written down: technical, profit/loss and time exit
- [ ] Limit order near the middle of the bid/ask; entering after the first hour

### Post-trade checklist

- [ ] Exit reason recorded: technical, profit/loss, or time (30-day rule)
- [ ] Followed the written exit, no hope cocktail
- [ ] Entry, exit, dates, prices, contracts and P/L logged
- [ ] Rules followed? If not, which rule and why
- [ ] Emotion during the trade (fear, greed, impatience) noted
- [ ] One lesson to apply next time
- [ ] Results judged over months and years, not single days

---

## 13. Section map

| Section | Notes |
| --- | --- |
| S1 Getting Started | [notes/s01-getting-started.md](notes/s01-getting-started.md) |
| S2 Option Basics Lesson 1 | [notes/s02-option-basics-lesson-1.md](notes/s02-option-basics-lesson-1.md) |
| S3 Option Basics Lesson 2 | [notes/s03-option-basics-lesson-2.md](notes/s03-option-basics-lesson-2.md) |
| S4 Option Basics Lesson 3 | [notes/s04-option-basics-lesson-3.md](notes/s04-option-basics-lesson-3.md) |
| S5 Option Basics Lesson 4 | [notes/s05-option-basics-lesson-4.md](notes/s05-option-basics-lesson-4.md) |
| S6 The 10 Minute Trading Strategy | [notes/s06-10-minute-trading-strategy.md](notes/s06-10-minute-trading-strategy.md) |
| S7 Three Most Important Questions | [notes/s07-three-most-important-questions.md](notes/s07-three-most-important-questions.md) |
| S8 DMA Trading Template | [notes/s08-dma-trading-template.md](notes/s08-dma-trading-template.md) |
| S9 DMA Exit Strategies | [notes/s09-dma-exit-strategies.md](notes/s09-dma-exit-strategies.md) |
| S10 Trade Management and Money Management | [notes/s10-money-management-and-2-percent-rule.md](notes/s10-money-management-and-2-percent-rule.md) |
| S11 Trade School | [notes/s11-trade-school-examples.md](notes/s11-trade-school-examples.md) |
| S12 The 5 Year Retirement Plan | [notes/s12-5-year-retirement-plan.md](notes/s12-5-year-retirement-plan.md) |
| S13 Q and A Calls and Market Updates | [notes/s13-qa-and-market-updates.md](notes/s13-qa-and-market-updates.md) |
| S14 Mental Mastery Series | [notes/s14-mental-mastery.md](notes/s14-mental-mastery.md) |
| S15 Course Bonuses | [notes/s15-course-bonuses.md](notes/s15-course-bonuses.md) |
| S16 About Trader Travis | [notes/s16-about-trader-travis.md](notes/s16-about-trader-travis.md) |
| S17 Option Profit Hall of Fame | [notes/s17-hall-of-fame.md](notes/s17-hall-of-fame.md) |

> Educational notes only. Nothing here is investment, tax or legal advice.
