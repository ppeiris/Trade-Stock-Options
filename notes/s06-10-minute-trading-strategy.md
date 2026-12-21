# Section 6: The 10 Minute Trading Strategy
### A proof-of-concept exercise (Lectures 29–44)

[Back to README](../README.md) · [Curriculum](../curriculum.md) · Previous: [Section 5](s05-option-basics-lesson-4.md)

## Section summary

- The 10 Minute Strategy is a **proof-of-concept exercise**, not the course's core strategy. It is meant to give early wins or early lessons, so you see both the power and the pitfalls of options and set realistic expectations.
- **Version 1 (manual):** uses the **8 and 23 simple moving averages** on a 6-month daily chart of **USO** (plus 7 other practice ETFs). Buy calls when the trend is up and puts when it is down. Exit on **2 consecutive closes** on the wrong side of the 8-day moving average.
- **Version 2 (semi-automated):** uses **MarketClub** trend scores and trade triangles to scan for strong-trend stocks. Exit on a **profit target**: any time after a **+50%** gain, or at a **−50%** loss.
- **Option selection (both versions):** at-the-money or slightly out-of-the-money, **45+ days** to expiration, **open interest of at least 100**, and about **$500** invested per trade.
- **Paper trade first.** Everything is based on **end-of-day** trading.
- **Results:** V1 lost **−53%** on one late entry. V2 made **+127%**, **+76%** and **+74%** on three trades, with one trade heading toward the 50% loss exit. The bonus video shows about **$11K** of put-option profit in 2 days during the August 2011 selloff.

---

## Lecture 29: How to Read an Option Chain

An **option chain** lists every put and call contract available on a stock. The instructor compares it to an airplane cockpit: confusing at first, second nature with practice.

### Parts of an option chain

| Part | What it tells you |
| --- | --- |
| Expiration month | The month the contracts expire (monthly options expire on the third Friday). Some months are skipped because of listing cycles |
| Weeklies | Options that expire within a week. **Not recommended for new traders** |
| LEAPS | Long-term options, more than a year out. The instructor doesn't trade them |
| Calls / puts | Calls on the left and puts on the right in thinkorswim. Yahoo stacks calls above puts |
| Strike | The price at which the stock can be bought (call) or sold (put) |
| Symbol | The contract code. Some platforms show it, thinkorswim doesn't, and he says he doesn't need it |
| Last | The last price the contract traded at |
| Change | Change in the contract price |
| Bid / Ask | **Buy at the ask, sell at the bid.** Bid = what buyers will pay. Ask = what sellers will accept |
| Volume | Contracts traded that day |
| Open interest | Outstanding contracts. Look for **100+** when trading 1–2 contracts. For large accounts, keep your position to roughly 5–10% of open interest or less |
| Shading | Shaded strikes are **in the money**, unshaded are **out of the money**. ATM is the strike closest to the stock price |

He shows the same USO chain on thinkorswim, OptionsXpress and Yahoo Finance. The layout differs, but the information is the same.

```mermaid
flowchart TD
    A["Option chain for one stock"] --> B["Pick the expiration month<br/>45 or more days out for this strategy"]
    B --> C{"Calls or puts?"}
    C -- "Uptrend" --> D["Calls"]
    C -- "Downtrend" --> E["Puts"]
    D --> F["Pick the strike<br/>ATM or slightly OTM"]
    E --> F
    F --> G{"Open interest at least 100?"}
    G -- No --> H["Pick another strike or expiration"]
    G -- Yes --> I["Check bid and ask<br/>Buy at the ask, sell at the bid"]
    I --> J["Cost = ask x 100 x contracts<br/>About 500 dollars total"]
```

## Lecture 30: 10 Minute Strategy V1, Part 1. Why this strategy comes early

- It takes about 10 minutes because you watch the **same stock** every time, with no research. Placing, managing and closing a trade each take about 10 minutes or less.
- He teaches two versions: **V1 manual**, using free broker tools, and **V2 semi-automated**, using MarketClub.

### Ladder of success
1. **Learn how to trade**, not how to make money. The money follows skill.
2. **Learn how money is made** with options.
3. **Learn how to keep the money.** This is the most important and most overlooked step. Warren Buffett: "Rule #1: Don't lose money. Rule #2: Don't forget rule #1."
4. Optionally, **build wealth** with options, possibly trading for a living.

- "Don't lose money" doesn't mean fearing losses. Losing is part of trading, so learn to **lose sensibly**, never by betting the whole account.
- Many traders only think about gains and ignore losses until a trade goes bad.

### Why a money-making exercise comes first
- To show the power of options early and build motivation.
- Losses are a wake-up call for anyone expecting to turn $500 into $1M in a year.
- To give realistic expectations before the refund window closes. He criticizes courses that hide the strategy until after that window.
- Life gets in the way, so he wants students to see results **within the first two weeks**.
- His own story: he started with about $10K from selling his car, saw the account reach about $70K, then watched it swing up and down. He ended the first year up about $23K. It took about **3 years** to become a consistent trader, and the memory of the first year's profits kept him going.
- "Anybody can make money... the hard part is keeping it."

```mermaid
flowchart LR
    A["1. Learn how to trade"] --> B["2. Learn how money is made"]
    B --> C["3. Learn how to keep the money"]
    C --> D["4. Optional: build wealth or trade for a living"]
```

## Lecture 31: 10 Minute Strategy V1, Part 2. Paper trading and chart setup

- **Paper trade, paper trade, paper trade** (also called virtual trading). He compares it to pilots training in simulators and doctors practicing before operating.
- Some argue that paper trading doesn't involve real emotions. His reply: students who paper trade first generally succeed more often, and "opinions don't matter, only results do."
- Paper trade until you are consistently successful for several months or trades. Then move to real money with a **small amount**, and increase it as skill and confidence grow.
- Paper trading also helps people who are afraid to trade or lack confidence.

### Chart setup
- Use a **6-month daily chart** with the **8 and 23 simple moving averages** (the instructor saves this as a "823 DMA" study set).
- He calls them "bar" moving averages because the period follows the chart's bar length: days on a daily chart, weeks on a weekly chart.
- **The 23 moving average sets direction. The 8 moving average helps with entries and exits.**
- **If the conditions aren't met, don't trade.** Sit on the sidelines. Patience is the key to success.

### Practice symbols
- Main symbol: **USO** (United States Oil Fund, an ETF).
- After a student asked about missed setups, he added **7 more ETFs**, for 8 in total, so a quick evening scan still fits in about 10 minutes.

## Lecture 32: Index Report (PDF)

- **Stock market index:** a group of stocks used to measure a sector or the whole market. Investors compare their results against a relevant index.
- **Sector index:** tracks one sector, for example the Dow Jones U.S. Oil & Gas Index (about 100 companies).
- **Broad-based index:** represents a whole market. **"The big three"**:

| Index | Contents | Note |
| --- | --- | --- |
| Dow Jones Industrial Average | 30 large U.S. companies | Excludes transportation and utilities |
| S&P 500 | 500 large-cap U.S. stocks | Widely seen as representing the U.S. market, and the most-used benchmark |
| Nasdaq Composite | 3,000+ stocks listed on Nasdaq | Heavy in technology, so often called the "technology index" |

- An index serves as a **benchmark**. Example: the S&P goes from 10 to 12, a 20% gain, and the goal is to match or beat it.
- The report cites the SPIVA report: only **10–15% of mutual fund managers beat the S&P** each year.
- Exercise: compare your own statements with a relevant index.

## Lecture 33: 10 Minute Strategy V1, Part 3. Entry, option choice and exit

### Entry rules (V1)
- Chart: 6-month daily.
- **Uptrend:** the 23 MA is rising, the 8 MA is above the 23, and price is above the 8 → **buy a call** at any point while these hold.
- **Downtrend:** the 23 MA is falling, the 8 MA is below the 23, and price is below the 8 → **buy a put**.

> **Moving average note:** the V1 summary PDF (Lecture 34) says **8 and 23** day moving averages, with exits on the **8**-day. In the videos the instructor often says "seven", and in the V1 results video he apologizes and confirms it is the **8**-day. These notes use 8 and 23.

### Choosing the option
- **ATM or slightly OTM** call or put.
- **45 or more days** to expiration. In the demo he used a 44-day option as "close enough", or the next month.
- **Open interest of at least 100** (from the summary).
- Invest **about $500**. Number of contracts ≈ 500 ÷ (ask × 100).
- Demo trade: **5 USO March 35.50 calls**, with a max loss of about $480 (elsewhere he mentions $408).

### Exit rule (V1)
- **Call:** exit after **2 consecutive closes below** the 8-day MA.
- **Put:** exit after **2 consecutive closes above** the 8-day MA.
- One close beyond the line isn't enough. Two closes give extra confirmation.

### Practice
- **Learn, then do.** Don't get stuck watching videos ("learn, learn, learn").
- Practice for **at least two weeks** and post your results. Two weeks shows the ups and downs of real trading and how fast option values change.
- After a big winning streak, **take a break**. Overconfidence leads to overtrading and losses.
- Students who skip the exercises are the ones who tend to fail.

## Lecture 34: Version 1 Summary (PDF)

| Item | Rule |
| --- | --- |
| Symbol | USO (ETF), plus the extra practice ETFs |
| Time | About 10 minutes to check conditions, then about 10 minutes to place, manage and close |
| Direction | 8 and 23 day MAs trending up → calls. Trending down → puts |
| Option | ATM or slightly OTM, open interest ≥ 100, 45+ days to expiration |
| Size | About $500 |
| Exit | 2 consecutive closes on the wrong side of the 8-day MA |
| Discipline | Trade only when conditions are optimal. Patience is key |

## Lecture 35: 10 Minute Strategy V1, Part 4. Cautions

1. **Moving averages hugging each other, or flat prices.** This signals stagnation or a possible trend change. Calls and puts don't make money when price goes sideways, so skip it. He likes to see **space between** the two averages, which shows trend strength.
2. **The two averages disagree.** For example, the 23 is falling but the 8 is turning up. Pass, and wait until both point the same way.
3. **Price far from the short MA.** This is an "expensive buy point", because price tends to drift back toward the short MA. Prefer entries when price is **close to** the 8 MA.
4. **Moving average crossovers** (mentioned as information only): some traders treat the short MA crossing above the long MA as the end of a downtrend. The instructor isn't teaching crossover trading here.
5. **Trend strategies only work in trending markets.**

```mermaid
flowchart TD
    A["Open the 6 month daily chart of USO<br/>Add the 8 and 23 simple moving averages"] --> B{"Which way is the 23 MA pointing?"}
    B -- Flat --> N["No trade<br/>Wait patiently"]
    B -- Up --> C{"8 MA above 23 MA<br/>and price above 8 MA?"}
    B -- Down --> D{"8 MA below 23 MA<br/>and price below 8 MA?"}
    C -- No --> N
    D -- No --> N
    C -- Yes --> E{"Cautions present?<br/>MAs hugging, disagreement,<br/>price far from the 8 MA"}
    D -- Yes --> E
    E -- Yes --> N
    E -- "No, uptrend" --> F["Buy ATM or slightly OTM calls<br/>45+ days, open interest 100+, about 500 dollars"]
    E -- "No, downtrend" --> G["Buy ATM or slightly OTM puts<br/>45+ days, open interest 100+, about 500 dollars"]
    F --> H["Exit after 2 consecutive closes below the 8 MA"]
    G --> I["Exit after 2 consecutive closes above the 8 MA"]
```

## Lecture 36: 10 Minute Strategy V1, Part 5. End-of-day trading and paper logging

- **All of his strategies are end-of-day.** He reviews charts after the close, which keeps trading family-friendly.
- If you check after the close, log the trade on paper using the day's closing prices. He started on pen and paper himself.
- **Order types:**
  - **Day order:** cancelled at the end of the day if not filled.
  - **GTC (good-til-cancelled):** stays open until filled.
  - **Limit order:** fills at or near your price.
  - **Market order:** fills at any price, and can only be a day order. He warns that market orders are how amateur traders get bad fills.
- **Exits after hours:** record the **bid** price, because you sell at the bid.
- **Profit/loss:** exit price − entry price. Multiply by 100 and by the number of contracts for dollars.
- Post your results under the **Version 1 Results** video.

## Lecture 37: Version 1 Results. A losing trade

| Item | Value |
| --- | --- |
| Trade | USO March 35.50 calls, 5 contracts |
| Opened | 1/30 |
| Closed | 2/8 (about a week) |
| Exit price | $0.45 bid (mark $0.46) |
| Result | **−$255, −53%** |

### Lessons from the loss
- **Losing is part of trading.** He mentions losing money for three months straight one year and still ending up **+31%**, and losing on 9 of 12 trades while still making a few thousand dollars, because three winners carried the results.
- **Don't manage trades by dollars.** Beginners watch the profit/loss, panic, and start hoping. **Plan the trade and follow the plan.**
- He held past the exit signal because he was busy, which he presents as realistic. Price closed below the 8 MA, then closed on it, bounced, and closed below again. Price hugged the line for about a week, and the 8 MA began to tilt down. "Trade what I see, not what I think." **"Hope has no place in your vocabulary."**
- **Late entry:** he entered after price had already run far from the MA. A good entry is when price **touches the short MA and starts moving off it**. If you enter late, either exit when it pulls back or wait patiently for a pullback and a fresh launch.
- **Never risk your whole account.** A −53% loss in a week is what the S&P took about two years to lose in 2007–2009.
- **2% rule preview:** the spreadsheet assumes a $10,000 start. At a $7,800 balance, 2% is about $157. Risking 2% per trade means it takes about **50 losing trades in a row** to wipe out the account.

### Profit/loss formulas

| Measure | Formula |
| --- | --- |
| Dollar P/L | (exit − entry) × 100 × contracts |
| Percent return | Dollar P/L ÷ total cost × 100 |
| Example | Entry $2, exit $3 → $100 profit on $200 → **+50%** |

## Lecture 38: 10 Minute Strategy V2, Part 1. MarketClub

- **MarketClub** is third-party trading software that gives entry and exit signals. It is **not a broker**. He says he uses it in about **90%** of his trades. It was optional, offered then as about an $8 trial for 30 days, and the link is his referral link.
- He was skeptical at first, and lost money by blindly taking every signal for about a year before finding an approach that worked for him.
- **Trade triangles:** **green = entry**, **red = exit**. They aim to catch the bulk of a move, not the exact top or bottom.

| Triangle | Trend length | Use |
| --- | --- | --- |
| Monthly | Long term (a year or more) | Overall trend |
| Weekly | Intermediate (several months) | Main signals for swing-style trades |
| Daily | Short term | Frequent signals that whipsaw. Use only to fine-tune entries and exits |

- Apple 5-year monthly example: one losing signal (180 → 146) was followed by big winners (103 → 324, about triple, and 355 → 587, about double). No system is perfect, but he says it profits most of the time.
- If the monthly triangle is red, he skips a green weekly signal that goes against it.

## Lecture 39: 10 Minute Strategy V2, Part 2. The scan criteria

- He calls V2 the **"income explosion" quick start**: a short-term speculative strategy for a small window of opportunity. He says he uses it about **10%** of the time, while most trades use longer-holding strategies.

### MarketClub trend scores

| Score | Meaning |
| --- | --- |
| 50–65 | Trading range |
| 70–80 | Emerging trend |
| **85–100** | **Strong trend**. Trade only here, in either direction |

### Stock selection checklist
1. Check the trend scores of **the big three** (Dow, S&P, Nasdaq) for market direction.
2. Use **Smart Scan → Trade Triangles** for equities with a **weekly or monthly** triangle **within the last week**.
3. **Trend score 85–100**: positive → **calls**, negative → **puts**.
4. **Stock price $50 or more** (can drop to about $35 if there are few candidates). Institutions favor higher-priced stocks, and their buying or selling can keep a trend going for weeks or months.
5. **Daily volume of 1 million shares or more.** Thin stocks have options that don't move well.
6. **Option open interest of 100+**, for liquidity.

```mermaid
flowchart TD
    A["Check trend scores of the big three<br/>Dow, S&P 500, Nasdaq"] --> B["Smart Scan: trade triangles<br/>Weekly or monthly within the last week"]
    B --> C{"Trend score 85 to 100?"}
    C -- No --> X["Skip"]
    C -- "Yes, positive" --> D["Call candidate"]
    C -- "Yes, negative" --> E["Put candidate"]
    D --> F{"Price 50 dollars or more<br/>and volume 1 million shares or more?"}
    E --> F
    F -- No --> X
    F -- Yes --> G["Review the 6 month and 1 year charts<br/>Skip contradicting signals or weak charts"]
    G --> H["Option chain: ATM or slightly OTM<br/>45+ days, open interest 100+, about 500 dollars"]
```

## Lecture 40: 10 Minute Strategy V2, Part 3. Scanning and picking charts

- He filtered for volume of 1M+, monthly and weekly triangles within a week, sorted by trend score, and focused on scores of 90–100.
- He preferred trading **with the market direction** (the S&P was up), but students could practice puts.
- **Stocks fall faster than they rise.** From 2003 to 2007 the market rose over four years, and from 2007 to 2009 it lost all of that in two years.
- Chart review: look at the 6-month chart, then the 1-year. He skipped stocks that had fallen for a year despite a strong recent score, stocks with contradicting signals (for example a red weekly while looking for calls), and "comeback" charts.
- He kept a short paper list of candidates and picked the **one or two best**, rather than trading every match.
- **Don't over-analyze.** Follow the simple criteria and accept mistakes.
- **"Patience equals profits."** If nothing qualifies, don't trade.

## Lecture 41: 10 Minute Strategy V2, Part 4. Placing and logging V2 trades

Option choice is the same as V1: 45+ days out, open interest in the hundreds, ATM or slightly OTM, about $500.

| Trade | Contract | Price | Invested |
| --- | --- | --- | --- |
| HFC | June 45.50 call | $5.50–$5.60 | about $550 |
| TSO | May 48 call | $4.40 | $440 |
| GIS | April 42 call | $0.77 × 6 | $462 |
| TSCO | April 105 call | $4.30 | $430 |

- He logged **end-of-day ask prices** because the market was closed.
- He entered TSCO even though it had just jumped, to show the danger of **chasing**.
- Example of volatility: the V1 USO trade was down $55 on $480 in one day, **−11.5%**. Options can move 10–20% in a day either way, which is why conservative risk management matters.

### Exit rule (V2): profit exit
- **Take profit any time after a +50% gain.** You may let it run further.
- **Exit at a −50% loss.** Don't argue with it.
- Example: $550 invested → +$275 is the profit point, and −$275 is the loss exit.
- Notice how you feel: greedy, scared of giving back gains, or taking profits too early.

```mermaid
flowchart TD
    A["V2 trade opened<br/>About 500 dollars"] --> B["Check profit or loss daily<br/>Using the bid price"]
    B --> C{"Result so far"}
    C -- "Gain of 50 percent or more" --> D["May exit now<br/>or let it run and watch for greed"]
    C -- "Between minus 50 and plus 50 percent" --> B
    C -- "Loss of 50 percent" --> E["Exit<br/>Do not argue or hope"]
```

## Lecture 42: Version 2 Results

| Trade | Entry | Exit | Result |
| --- | --- | --- | --- |
| HFC June 45.50 call | about $5.50 (1/30) | $12.50 | **+$700, +127%** |
| TSO May 48 call | $4.40 | $7.75 | **about +$335, +76%** |
| GIS April 42 call | $0.77 | $1.34 (2/13) | **+74%** |
| TSCO April 105 call | $4.30 | $3.00 at the update | about **−30%**, heading toward the −50% exit |

- He logged trades either in the broker's paper-trading platform or on paper or in Word.
- **HFC:** the stock rose only about $6, while the option gained 127%.
- **"Oprah exit":** get out near the top instead of waiting for a pullback, because this strategy targets a small window. Big fast moves can't last.
- **TSCO:** he entered after a big jump and the stock went sideways. He hoped for a **consolidation (continuation) pattern**, where price tightens and usually breaks out in its prior direction. It didn't play out, and a **red triangle** appeared. In real trading he would have cut the loss at about −30%, but for the exercise he followed the −50% rule.
- Even if TSCO lost its full $430, the batch would still be profitable: about **$800–$1,100** profit on roughly **$1,900–$2,000** risked across the four trades, in about a month. Not every month is like this.
- **GIS hindsight:** GIS rallied the day after he exited. If held, the call would have been worth about $6.45 bid, **+$3,400, +738%**, and the account could have been up about 41% for the year. His usual style is to wait for a weekly exit signal. He notes that all you need is one big trade, as long as you cut losses short.
- **Warning:** once you see options' power, it's tempting to over-risk. **"The worst thing you could do is break the rules and make money,"** because it rewards bad behavior.

## Lectures 43–44: Bonus, "How We Made $11K in 2 Days"

- The intro calls it **"accidental success"**: about **$11,000 in 2 days** from put trades based on MarketClub signals during the August 2011 selloff after the U.S. credit downgrade. Several students made the same trades.
- **Gold (GLD) example:** gold fell about 10% in one day. A red monthly triangle appeared about 4 months before, a red weekly about 2 months before, and a red daily on 4/10. Students who said gold was "bound to come back" were rationalizing, not following a plan.
- **Nasdaq comparison:** the Nasdaq peaked near 4,700–5,000 in 2000 and, as of the recording about 13 years later, had not recovered. Hoping for a recovery can mean waiting years to break even.
- **"We don't think, we evaluate."** Get in line with what the market is doing.
- **Bear market scale:** the Dow fell from its October 2007 top to about 6,626 in March 2009, wiping out about 11 years of gains (back to 1996 levels) in about 2 years. Fear makes declines faster than advances, so put options can earn returns quickly.
- **Results:** put trades were up about **$9,000** on Monday 8/8/2011 and about **$13,000** by Wednesday, **almost $11,000 in 2 days**. He locked in profits on many of them.
- **Four-step MarketClub approach** from his coaching program: wait for strong trends in the market and the stock → trade in the direction of the trend → let the trade triangles handle entries and exits → stay patient. He held positions while there was no exit triangle.
- Protect profits so you don't become a "would have, could have, should have" trader.

## V1 vs V2

| | Version 1 | Version 2 |
| --- | --- | --- |
| Tools | Broker charts and free tools | MarketClub (paid, optional) plus broker |
| Symbols | USO plus 7 practice ETFs | Any scanned stock meeting the criteria |
| Direction | 23 MA slope, confirmed by the 8 MA and price | MarketClub trend score 85–100 (positive = calls, negative = puts) |
| Trigger | MA alignment | Weekly or monthly trade triangle within the last week |
| Filters | MA cautions | Price ≥ $50, volume ≥ 1M shares/day, open interest ≥ 100 |
| Option | ATM or slightly OTM, 45+ days, about $500 | Same |
| Exit type | **Technical:** 2 consecutive closes beyond the 8 MA | **Profit:** any time after +50%, or at −50% |
| Recorded result | −53% | +127%, +76%, +74%, one trade near −30% |

```mermaid
flowchart LR
    subgraph V1["Version 1: manual moving averages"]
        A1["8 and 23 MA on USO"] --> A2["Calls if up<br/>Puts if down"]
        A2 --> A3["Exit on 2 consecutive closes<br/>beyond the 8 MA"]
    end
    subgraph V2["Version 2: MarketClub scan"]
        B1["Trend score 85 to 100<br/>Weekly or monthly triangle in last week"] --> B2["Calls if positive<br/>Puts if negative"]
        B2 --> B3["Exit any time after plus 50 percent<br/>or at minus 50 percent"]
    end
    V1 -. same option choice .-> V2
```

## Entry, exit and results overview

```mermaid
flowchart TD
    S["Conditions met?"] -- No --> W["No trade<br/>Patience equals profits"]
    S -- Yes --> P["Paper trade the entry<br/>Log the ask price"]
    P --> M["Manage end of day"]
    M --> E{"Exit rule hit?"}
    E -- "V1: 2 closes beyond the 8 MA" --> X["Log the bid price and compute P/L"]
    E -- "V2: plus 50 percent or minus 50 percent" --> X
    E -- No --> M
    X --> R["Record results and review<br/>Did I follow the plan?"]
```

| Version | Trade | Result |
| --- | --- | --- |
| V1 | USO March 35.50 calls | −$255, **−53%** |
| V2 | HFC June 45.50 call | +$700, **+127%** |
| V2 | TSO May 48 call | about +$335, **+76%** |
| V2 | GIS April 42 calls | **+74%** (about +738% if held longer) |
| V2 | TSCO April 105 call | about **−30%** at the last update |
| Bonus | Put options, August 2011 | about **$11K in 2 days** |

## Section 6 self-check
- [ ] Identify expiration, calls, puts, strikes, bid/ask, volume and open interest on an option chain
- [ ] Set up the 8 and 23 simple moving averages on a 6-month daily chart
- [ ] State the V1 entry and exit rules for calls and puts
- [ ] List the three V1 cautions
- [ ] List the V2 scan criteria and trend score ranges
- [ ] State the V2 profit-exit rule
- [ ] Calculate dollar and percent profit/loss from entry and exit prices
- [ ] Explain why late entries and chasing strength are risky
