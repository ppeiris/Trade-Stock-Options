# Section 8: Learn How to Trade Options with the DMA Template

**Lectures 49–63** · 15 lectures, 2 hr 32 min · Previous: [Section 7](s07-three-most-important-questions.md) · [Back to README](../README.md) · Next: [Section 9: DMA Exit Strategies](s09-dma-exit-strategies.md)

> Study summary of the lecture transcripts. Educational notes only, not investment advice.

## Section overview

Section 8 answers the practical questions that come before placing a DMA trade (how much money to start with, which stocks, which strike) and then teaches the **DMA (daily moving average) Trading Template**: a manual, price-based method that uses the **200, 23 and 8 day simple moving averages**. It ends with back-testing homework, a lesson on why indicators are only visual aids, and a look at how market tops form.

```mermaid
flowchart LR
    A["Account sizing<br/>80/20 split"] --> B["What to trade<br/>ETFs, or IBD 50 stocks"]
    B --> C["Which option<br/>At the money, 2 to 3 months"]
    C --> D["Mindset<br/>Number 1 reason traders fail"]
    D --> E["DMA Template<br/>200, 23 and 8 day MAs"]
    E --> F["Back-testing homework<br/>IWM, IYR, EFA"]
    F --> G["Indicators myth<br/>and market tops"]
    G --> H["Section 9<br/>Exit strategies"]
```

---

## Lectures 49–50: How Much Money Should You Start Trading With?

### Start with as much as possible
- The safest answer is **as much as possible**. You *can* trade options with as little as $50, but that doesn't mean you should.
- This course only trades **directional** strategies (buying calls and puts). They offer the fastest account growth, but also the fastest large losses. A trade can swing **20–30% in one day**.
- **Never risk your entire account.** His own early run from $10K to $70K came from betting the whole account, which he now calls highly irresponsible.
- **Start slow with real money.** After a few months of paper trading, start with a small amount such as **$100** on a $10,000 account. The goal at first is skill and confidence, not profit.
- Scale up as skill grows, for example $100 → $250 → $500 → $1,000. These are examples, not fixed rules.
- Paper trading first lets you learn the templates until they are habitual, so that with real money you only have to manage your emotions.
- He knows he gets overconfident after a winning streak, so he takes a **"trading fast"**: he cashes out and takes one or two weeks off.
- Losing is part of trading. He once lost money three months in a row and still finished the year up about **31%**. He also had stretches like 10 losers out of 12 trades and still came out ahead overall because of money management.
- Don't borrow, take second mortgages or bet everything. If you are losing badly, ask for help instead of suffering in silence.
- A student with only $500 was advised to keep learning and paper trading while saving more. **You will make mistakes**, so you need room to survive them.

### The 80/20 split

| Portion | Share | Purpose | Target |
| --- | --- | --- | --- |
| Long-term account | **80%** | Mutual or index funds, covered calls on long-term holdings; "buy and manage" | About 2–5% per month |
| Short-term account | **20%** | Riskier directional option trades (buying calls and puts) | 50–100% returns are possible in weeks or days, and so are losses of that size |

Example: with **$60,000** to invest, **$48,000** goes to the long-term account and **$12,000** to the short-term account.

### Starting amounts for the short-term account

| Scenario | Short-term account | What to expect |
| --- | --- | --- |
| Best case | **$10,000–$30,000** | Room for mistakes, access to the best trades, faster compounding |
| Average case | **$5,000–$10,000** | Some frustration, but workable with patience and conservative risk |
| Worst case | **$2,000–$5,000** | Not recommended below $5,000; a few mistakes can wipe you out |
| Grass roots | **Under $2,000** | "A complete exercise in frustration" |

- He started with about **$10,000** after selling his car. He says he doesn't regret it, but he is **not** advising others to do the same.
- If you are not at the best-case amount, don't give up. **Paper trade, paper trade, paper trade** while saving more (tax refunds, selling unused items). The market isn't going anywhere.
- Patience is a necessary ingredient for success. People who skip it and trade with too little money tend to fail.

```mermaid
flowchart TD
    A["Total stock market money"] --> B["80 percent long-term account<br/>Funds, covered calls"]
    A --> C["20 percent short-term account<br/>Buying calls and puts"]
    C --> D{"Short-term account size?"}
    D -- "10,000 to 30,000 dollars" --> E["Best case<br/>Start small, about 100 dollars per trade"]
    D -- "5,000 to 10,000 dollars" --> F["Average case<br/>Be patient and conservative"]
    D -- "Under 5,000 dollars" --> G["Paper trade and keep saving<br/>until the account grows"]
```

## Lectures 51–52: Bonus Stock Picking Formula (the IBD 50)

- For this course he wants you to **focus on the ETFs** in his ETF Guide. ETFs have the most volume and are where institutions put money.
- **"Earn the right to break the rules."** First prove you can succeed with a simple template, then expand.
- Trading options on individual stocks is harder: students sometimes lose money even when the stock moves their way, or can't get out of illiquid options.

### Fundamental checklist for individual stocks (a snapshot, not the full list)

| Criterion | Guideline |
| --- | --- |
| Stock price | **$35 or higher**, $50+ is better (institutional money avoids very cheap stocks) |
| Options | Options must be available |
| Daily volume | About **1 million shares or more** |
| Return on equity | **20% or better** |
| EPS growth | Consistent, preferably 5 years; at least **25%** in the last year |
| Sales growth | Consistent, preferably 5 years; at least **25%** in the last year |
| Relative price strength | Strong versus its industry and versus the whole market |

### The shortcut: Investor's Business Daily
- He uses **Investor's Business Daily (IBD)**, which ranks stocks on fundamentals.
- The old **IBD 100** returned **175%** from 2003 to 2010, versus **29.2%** for the S&P 500.
- It is now the **IBD 50**: "a computer-generated watch list of the market's leading growth stocks", published weekly (he recalls the Monday paper).
- IBD itself warns never to buy a stock just because it is on the list. Look for proper buy points and pullbacks, and apply the trading template.
- No subscription needed: read it at a library or buy a single issue.
- Check that each stock has options, then build your own watch list of 50+ stocks.
- **Test it yourself:** track the IBD 50 on paper for about three months and compare its performance.

## Lectures 53–55: Which Option or Strike Price Should You Pick?

### Beginner rule of thumb
- Buy the **at-the-money** option and give yourself **about 2–3 months** of time. Neither is set in stone.
- **Stay away from weeklies** until you have at least a year's experience and understand the Greeks and volatility. He calls weeklies "all in" trades with no room for error.
- If you only plan to hold for a week or two, don't pay for months of time value. Example: an option with 119 days left cost $3.89 of time value, while the same option with 56 days left cost $2.36.
- **Why at the money?** It balances cost, risk and reward. Out-of-the-money options are all extrinsic (time) value and lose value faster if the stock reverses. At-the-money options decay more slowly.

### Case study: SPY calls
- Entry **11/29/2012** on the 8 crossing up through the 23; exit **2/21** after two consecutive closes below the 8. March options were used.
- SPY was about $142, so the **140** call was in the money, **142** at the money and **144** out of the money.

| Strike | Moneyness | Cost to enter | Profit at exit | Return |
| --- | --- | --- | --- | --- |
| March 140 call | In the money | about $531.50 | **$530.50** | about **100%** |
| March 142 call | At the money | about $410 | **$469** | about **114%** |
| March 144 call | Out of the money | about $307 | **$388** | about **126%** |

- **In the money:** most dollars, lowest percent return, least risky if the trade goes wrong.
- **Out of the money:** fewest dollars, highest percent return, but the highest chance of losing, and losses come fast. He had an out-of-the-money trade lose **$115 (30%) in one day**; an in-the-money option might have lost only 2–3%.
- Beginners tend to shop for the cheapest option. With options, focus on **value**, not cost.
- By the exit the March options had only 22 days left, inside the 30-day rule. In real trading he would have rolled to a later expiration.

### Two "million dollar" tips
1. **Shoot for the middle of the bid/ask spread** with a limit order instead of paying the full ask (for example, bid 5.29 / ask 5.34, try 5.30–5.31). This matters most on stocks with wide spreads; ETF spreads are often only a penny.
2. **Avoid "amateur hour".** Don't enter trades in the **first hour** after the open. Overnight orders flood in and option prices are often inflated; they usually settle about 30 minutes after the open. Exits are more flexible.

```mermaid
flowchart TD
    A["Pick the expiration"] --> B{"Holding period?"}
    B -- "Swing or trend trade" --> C["About 2 to 3 months out<br/>Never weeklies as a beginner"]
    B -- "Very short trade" --> D["Less time is acceptable<br/>Do not overpay for time value"]
    C --> E{"Strike?"}
    D --> E
    E -- "In the money" --> F["Most dollars, lower percent<br/>Least sensitive to reversals"]
    E -- "At the money" --> G["Beginner default<br/>Balance of risk and reward"]
    E -- "Out of the money" --> H["Highest percent potential<br/>Loses value fastest"]
    G --> I["Limit order near the middle of bid and ask<br/>Enter after the first hour"]
```

## Lecture 56: Probably the #1 Reason Why Traders Fail

- Opens with an extreme example: on 2/7/2013 he bought 4 LinkedIn calls for **$1,866.07** and sold them the next day for about **$8,047 profit (431%)**. He stresses this was unusual and partly luck; typical trades make 20–30%.
- **The #1 reason is a flawed mindset:** looking for quick, easy shortcuts.
  - "I'm broke but I'll be a millionaire next year."
  - "I'm laid off, I'll trade for income."
  - "I only have $500, but I'll turn it into $100,000."
- People with that mindset buy a "magic bullet" product (a **bright shiny object**). About **90%** never take action, get distracted and buy the next product.
- Of the 10% who act, most don't make money and move on to the next shiny object. The few who make money continue until the first roadblock: losing money, or a method that stops working.
- At that point they give up, buy something new, or **press forward to find out why**. He took the third path and after three years found the cause: he started with a flawed mindset.
- He expected success in 1–3 months; it takes **1–3 years**. Most people give up in the first few months.
- Quote he attributes to Jack Canfield: most people overestimate what they can do in one year and underestimate what they can do in three.
- His student Sally lost money for a full year, kept going, and later became one of his biggest success stories.
- **Secret to success:** determination, 1–3 years of persistence, a never-give-up attitude, hard work, patience, the right mindset, and a mature, responsible approach to money.
- Keep your "why" in front of you when life gets in the way. An hour a night is fine; there is no rush.

```mermaid
flowchart TD
    A["Flawed mindset<br/>Quick and easy wealth"] --> B["Buy a bright shiny object"]
    B --> C{"Take action?"}
    C -- "No, about 90 percent" --> D["Product collects dust<br/>Buy the next one"]
    D --> B
    C -- "Yes, about 10 percent" --> E{"Make money?"}
    E -- No --> D
    E -- Yes --> F["Continue until first roadblock"]
    F --> G{"Response?"}
    G -- "Give up or buy something new" --> D
    G -- "Press forward" --> H["Fix the mindset<br/>Persist 1 to 3 years"]
    H --> I["Consistent success"]
```

## Lectures 57–59: The DMA Trading Template, Parts 1–3

### Mindset before the template (Part 1)
- DMA is the expanded, manual version of the 10 Minute Strategy V1, so no paid software is needed. Learn to trade manually even if you later use MarketClub.
- Trading is **80% mental and 20% technical**. Dave Ramsey says personal finance is 80% behaviour and 20% head knowledge.
- **Corvette analogy:** the same car driven by a new teenage driver or a careful older driver gives different results. The results depend on the driver, not the car.
- Remove distractions and focus on price. **Eliminate "hope"** when losing, and **avoid greed** when winning.
- **"Earn the right to be aggressive":** trade a full year following the rules first.
- Give the strategy a full year, and ask for help instead of giving up.

### The template (Part 2)
- **DMA = daily moving average.** It is designed to demand patience and discipline.
- **200 day moving average = overall trend** (roughly a yearly average). Long-term investors use the 200 day or 200 week to spot bull and bear markets.
  - 2007–2009 bear market: the 200 day flattened and pointed down for the whole bear market.
  - After the March 2009 bottom, the 200 day flattened and turned up around July 2009.

| 200 day moving average | Direction to trade |
| --- | --- |
| Pointing up | Bullish: buy **calls** |
| Pointing down | Bearish: buy **puts** |
| Flat | **Do nothing**, sit on your hands |

- The **8 and 23 day moving averages** help with timing entries. They are visual aids, not guarantees.
- You can often see the trend from price alone, or with simple trend lines. Beginners doubt themselves even when the answer is clear; that is normal.

### The 3-part entry checklist for calls

| # | Check |
| --- | --- |
| 1 | The **200 day** moving average is pointing **up** |
| 2 | The **8 and 23 day** moving averages are both **above the 200 day** |
| 3 | The **8 day** is **above the 23 day** |

For puts in a downtrend, the logic is mirrored: the 200 day points down, and the shorter averages sit below it.

### Entries (Part 3)
- It is a **"random entry" template**: you may enter any time all checklist items are satisfied.
- **Ideal entry:** right **after a pullback**, when the 8 crosses back up through the 23. You buy at a cheaper price, and if the stock reverses you find out quickly, which limits the loss.
- A trend-line break just before the cross adds confidence.
- **Late entries** risk landing in a **transition period**, when the trend is about to change. Students who entered near the top then watched price slide below the 8 toward the 23.
- If you have little capital, prefer to wait for a pullback. If you miss the ideal entry, he would rather you wait on the sidelines, even for 3–4 months, to build patience and delayed gratification.
- **Never force a trade.** Evaluate the market, get in alignment with it, and apply the strategy to what it is doing.
- **Caution:** if the 8 crosses above the 23 but the **23 is still pointing down**, don't enter. The longer-term trend is still down.

```mermaid
flowchart TD
    A["Daily chart with 8, 23 and 200 day SMAs"] --> B{"200 day direction?"}
    B -- Flat --> Z["No trade<br/>Sit on your hands"]
    B -- Down --> P["Bearish setup<br/>Look for puts with mirrored rules"]
    B -- Up --> C{"8 and 23 both above the 200?"}
    C -- No --> Z
    C -- Yes --> D{"8 above the 23?"}
    D -- No --> W["Wait for the 8 to cross above the 23"]
    W --> D
    D -- Yes --> E{"Is the 23 still pointing down<br/>or are the averages stagnant?"}
    E -- Yes --> Z
    E -- No --> F{"Price pulling back or falling<br/>in the last few days?"}
    F -- Yes --> G["Wait for price to turn back up"]
    F -- No --> H["Entry valid<br/>Best right after a pullback on the cross"]
    H --> I["Buy at the money calls<br/>2 to 3 months out, within the 2 percent risk"]
```

## Lectures 60–61: DMA Trading Exercise (Back-testing)

### Homework
- **Back-testing** means going back over past charts to see how the strategy would have worked.
- Add a **200 day simple moving average** to the 8 and 23 you already use.
- Use a **1-year chart** of **IWM, IYR and EFA** (the first is transcribed as "IWN" in Lecture 59/60 and as IWM in Lecture 61). He had already done SPY.
- **Entry:** the 3-part checklist is satisfied.
- **Exit for this exercise only:** the **8 crosses down through the 23**. This is not the official exit; the full set of exits comes in Section 9.
- Log entry and exit dates and closing prices in the spreadsheet, which calculates profit/loss and percent gain.
- Use closing prices, and wait for a confirmed ("bona fide") cross.
- If the chart starts mid-trend, the first trade is a **random (late) entry**. Note it as such.
- This is step 1 of his three-step process to trade confidently (back-test, paper trade, then real money; see Section 10).

### SPY example (Lecture 60)

| Trade | Entry | Exit | Notes |
| --- | --- | --- | --- |
| 1 | 2/21/2012 | 4/11/2012 | Random late entry; the cross had happened back in December 2011 |
| 2 | 4/26/2012 | 5/4/2012 | Short trade, stopped out quickly |
| 3 | about 6/18/2012 | about 10/22/2012 | Held for months |
| 4 | about 11/28–29/2012 | Still open in March 2013 | No exit cross yet |

### Lessons from the walkthroughs
- **Stagnation:** when the 8 and 23 lie on top of each other, or the 8 tilts down, the trend is weak. He often skips such entries.
- **23 still pointing down after an upward cross:** skip the entry. A cautious trader can wait for price to clear the previous high.
- **Lower lows / lower highs** near tops warn that the uptrend is weakening.
- **IWM:** several losing trades in a row from February to July 2012 (for example 79.70 → 76.92, about −3% on the stock; 81.14 → 78.63, about −3%). Later winners, including 81.15 → 94.25 (about **+16%**), more than made up for them.
- **Gaps** can't be anticipated. That is why you never risk a large part of the account on one trade.
- **Diversification:** while IWM was losing, SPY did better. Spreading trades across 3–4 ETFs helps.
- **IYR:** small gains, for example a couple of months for about **+4%**. "A profit is a profit"; don't be a "profit snob".
- **EFA:** he caught his own mistake. The **200 day was pointing down**, so the random entry failed check 1. The first valid entry came only after the 200 day turned up (about 9/6/2012 at 51.91), and it was still open at 58.98.
- Sitting out is not doing nothing. **"Cash is a position"**, and it protects you from losses during transitions.
- Don't be nitpicky. The goal is a gauge of profitability, how long you sit out, and what to expect. This builds "mental muscles" for real-time trading.

```mermaid
flowchart TD
    A["1 year daily chart<br/>8, 23 and 200 day SMAs"] --> B["Scan left to right"]
    B --> C{"Checklist satisfied<br/>and no caution flags?"}
    C -- No --> B
    C -- Yes --> D["Log entry date and closing price"]
    D --> E{"8 crosses down through the 23<br/>on a confirmed close?"}
    E -- No --> E
    E -- Yes --> F["Log exit date and closing price"]
    F --> G["Spreadsheet computes P/L and percent"]
    G --> B
```

## Lecture 62: A Common Myth Debunked, the Big Secret About Technical Indicators

- Many traders hop from indicator to indicator looking for a holy grail, like a flea jumping from dog to dog.
- Indicators such as **Williams %R, RSI, stochastics, MACD** and moving averages are like a **weather satellite**: they help, but they don't guarantee anything.
- He shows the formulas behind popular indicators. They are all built from **price** (closes, highs, lows) or **volume**.
- **"Price action never lies."** On a 2-year SPY chart you can see the rise without any indicator.
- Use indicators as assistants: first ask what price is doing, then glance at the indicator.
- Don't look down on simple methods. His mentor Mark Minervini said you can be right or you can be rich, but not both.
- Succeed with something simple first; move to complex methods later if you want.

## Lecture 63: DMA FAQ, Why the 8 and 23, and Market Tops

### Why the 8 and 23?
- You could use other combinations (for example 5 and 50) once you understand the theory.
- The **8** is about a week of price action; the **23** is a bit more than a month. Together they combine a short-term and a longer-term view.
- When the short-term move turns and the 8 crosses through the 23, and then the 23 turns, it warns of a larger pullback.

### Market tops (price only, no indicators)
- After the **1987** crash it took about **two years** (until 1989) for prices to recover.
- **1987 top pattern:** price hits a high (resistance), falls to support, rallies but fails to beat the previous high, slips back, tries again, runs out of steam, breaks support, retests it from below (support becomes resistance), then falls hard.
- **October 2007 top:** the same pattern, a shorter version of 1987.
- Tops often show **lower highs / lower lows** as the market tries to rally and fails.

### Tops with the 8 and 23
- In **September 1987** the 8 crossed below the 23. It later crossed back up, but the **23 was flat**, and then the 8 crossed down again: a warning that the market wasn't going higher. The 200 day turned down soon after.
- **2007:** the same sequence of crosses, stagnation, and a flattening then falling 200 day.
- In a bull market, a good entry is when the shorter average crosses up through the longer one after a pullback that has shaken out sellers.

```mermaid
flowchart TD
    A["Market makes a high"] --> B["Pulls back to support"]
    B --> C{"Rally beats the previous high?"}
    C -- Yes --> A
    C -- No --> D["Lower high<br/>Market running out of steam"]
    D --> E["8 crosses below the 23<br/>23 flattens"]
    E --> F["Support breaks and is retested from below"]
    F --> G["200 day flattens and turns down<br/>Possible bear market"]
```

---

## Key rules from Section 8

1. Split stock-market money **80% long-term / 20% short-term**; aim for $10–30K in the short-term account, and paper trade if under $5K.
2. Start real-money trading small and scale up with skill.
3. Stick to liquid ETFs; if you trade stocks, use the IBD 50 as a starting watch list and apply the template.
4. Beginners: **at the money, 2–3 months out**, no weeklies. Use mid-spread limit orders and avoid the first hour.
5. The #1 reason traders fail is a flawed, get-rich-quick mindset.
6. **DMA calls checklist:** 200 day up, 8 and 23 above the 200, 8 above the 23.
7. Best entry: after a pullback, when the 8 crosses up through the 23. Skip crosses while the 23 points down, and be careful with stagnant averages.
8. Never force a trade; cash is a position.
9. Indicators are visual aids built from price and volume. Price action comes first.

## Section 8 self-check
- [ ] Explain the 80/20 split with a dollar example
- [ ] List the four starting-account scenarios
- [ ] List the fundamental checklist items and the IBD 50 shortcut
- [ ] Compare in-, at- and out-of-the-money calls on dollars, percent and risk
- [ ] State the two order-entry tips
- [ ] Explain the #1 reason traders fail
- [ ] Recite the 3-part DMA checklist for calls
- [ ] Describe the ideal entry and the cautions (23 pointing down, stagnation, late entry)
- [ ] Back-test the DMA template on a 1-year chart and log entries and exits
- [ ] Describe how market tops formed in 1987 and 2007
