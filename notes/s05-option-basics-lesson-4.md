# Section 5: Option Basics, Lesson 4
### Learn how to read stock charts like a pro (Lectures 22–28)

[Back to README](../README.md) · [Curriculum](../curriculum.md) · Previous: [Section 4](s04-option-basics-lesson-3.md)

## Section summary

- **Technical analysis** is the formal name for reading stock charts. The course uses **both** technical analysis and **fundamental analysis** (company earnings, margins, dividends).
- A stock chart is a picture of a stock's price over time. Its four key areas are **identification, time frame, volume, and the X and Y axes**.
- The two main chart types are the **bar chart** (open, high, low, close) and the **line chart** (closing prices only). The lesson doesn't cover candlestick charts, though candlesticks show the same OHLC data.
- **Trends** go up (bullish), down (bearish) or sideways (channeling). About **75% of stocks** tend to move with the overall market, so trade with the trend.
- **Trend lines** connect price lows in an uptrend or price highs in a downtrend. A break of the line signals that the trend may be changing.
- **Support** is a price floor and **resistance** is a price ceiling. When one breaks, it often switches roles.
- **Moving averages** smooth the trend. The instructor uses the **30-day simple moving average** for the trend, with the 7-day for the short term.
- **Volume** shows the commitment behind a price move. A breakout on **higher-than-average volume** is more convincing.
- Indicators are **visual aids**, not guarantees.

---

## Lecture 22: Lesson 4, Part 1. Technical analysis and chart anatomy

- **Technical analysis** = reading stock charts. **Fundamental analysis** = studying company reports, earnings, profit margins and dividends, "like an accountant".
- The two camps argue. Fundamental analysts call chart reading "tea leaves", while technical analysts point out that company books can be manipulated (Enron, Bear Stearns). The instructor's approach: **use both**.
- **X-ray analogy:** a chart is like an X-ray. It's useful only if you know what you're looking at.
- **Stock chart:** a graphical representation of a stock's price over a set period of time.

### Four key areas of a stock chart

| Area | What it shows |
| --- | --- |
| Identification | Ticker and name, date, **open, high, low, close** for the bar under the cursor, and the change from the previous day's close (in dollars and %) |
| Time frame | The period shown (for example a 6-month daily chart) and what each bar represents |
| Volume | Shares traded per period, usually as bars below the price |
| X and Y axes | Price on the vertical axis (usually on the right), time on the horizontal axis |

```mermaid
flowchart TD
    C["Stock chart"] --> I["Identification<br/>Symbol, date, open, high, low, close, change"]
    C --> T["Time frame<br/>Period shown and length of each bar"]
    C --> V["Volume<br/>Shares traded"]
    C --> A["Axes<br/>Price vertical, time horizontal"]
```

## Lecture 23: Lesson 4, Part 2. Bar charts and line charts

### Bar chart (OHLC)
- One bar = one time segment (a day, week, month, hour and so on).
- **Open:** the small tick on the **left**. **Close:** the small tick on the **right**. **High:** the top of the bar. **Low:** the bottom.
- A simpler variant shows only high, low and close (HLC).
- Example, Apple on 11/9/2010: open **$321.05**, high **$321.30**, low **$314.50**, close **$316.08**. It closed below its open.
- **Weekly bar:** covers Monday's open to Friday's close. Example: open $318.47, high $319, low $300.02, close $307.47.
- **Monthly bar:** the whole month's open, high, low and close. Example, October 2010: open $286, high $319, low $277, close $300.

### Time frames
- Each time frame gives a different picture. On a 2-year monthly chart, Apple closed down for the month only about four times, which marks a very strong, bullish stock.
- The instructor is a short-term trader and mostly uses a **6-month daily chart**. He sometimes looks at weekly charts, rarely monthly, and occasionally zooms out to 1–2 years for history.

### Line chart
- Plots **only the closing price**, with the points joined by a line.
- Common for mutual funds, which are priced once a day at their net asset value (NAV).
- Easier to see the overall direction, but it hides the intraday range.

| | Bar chart | Line chart |
| --- | --- | --- |
| Data shown | Open, high, low, close | Close only |
| Best for | Seeing ranges and daily behavior | Seeing the overall trend and spotting support and resistance |

### Why use charts
- Charts give perspective on what the price is doing. A steady rise suggests it **may** continue, which is a likelihood, not a guarantee.
- The instructor calls traders "stock doctors" rather than tea-leaf readers.

## Lecture 24: Lesson 4, Part 3. Trends and trend lines

- The basic assumption: **prices tend to continue in the direction of the trend until the trend is broken.**
- **Trend time frames:** short, intermediate and long term. There is no fixed length, because it depends on the chart and trading style.
  - For a 6-month daily trader, 6 months is long term, about 3 months intermediate, and about 1 month short term.
  - For a long-term investor, 5 years could be long term, 2 years intermediate, and 1 year short term.
- **Market direction matters:** about **3 out of 4 stocks (75%)** tend to move in the same direction as the overall market (S&P, Dow).
- **River analogy:** swimming with the current is easy, and against it is hard. Trading with the trend improves your odds and can cover small entry mistakes.
- **Student example:** a student kept buying puts while the market was rising and lost money. The instructor's line: decide whether you want to **feel smart or make money**. Don't try to predict or outsmart the stock.

### Three trend types

| Trend | Also called | Memory aid | Trend line drawn along |
| --- | --- | --- | --- |
| Up | **Bullish** | A bull attacks by thrusting its horns **up** | Price **lows** |
| Down | **Bearish** | A bear attacks by swiping its claws **down** | Price **highs** |
| Sideways | Channeling, neutral | — | Horizontal lines along highs **and** lows |

### Drawing trend lines
- A trend line is a straight line drawn along at least **two** price highs or lows. A **third** touch confirms it and makes it more reliable.
- Drawing trend lines is **an art, not a science**: draw the best-fit line that touches as many points as possible.
- **Trend break:** in an uptrend, price falling **below** the trend line means the uptrend is broken. In a downtrend, price rising **above** the line means the downtrend is broken.
- Examples: Joy Global (uptrend, line along the lows), Home Inns HMIN (downtrend, line along the highs), and a sideways channel.
- **Channel trading** (buying at the bottom and selling at the top) can be tricky because of false moves and gaps, and the instructor says he doesn't trade that way.
- **Caution:** trends are easy to see in hindsight and hard to judge in real time. Use trend lines, tools and templates as **visual aids**, since nothing is 100% guaranteed.

```mermaid
flowchart TD
    A["Look at the 6 month daily chart"] --> B{"Which way is price moving?"}
    B -- Higher highs and higher lows --> U["Uptrend, bullish<br/>Draw the line along the lows<br/>Favor calls"]
    B -- Lower highs and lower lows --> D["Downtrend, bearish<br/>Draw the line along the highs<br/>Favor puts"]
    B -- Sideways --> S["Channel, neutral<br/>Horizontal support and resistance"]
    U --> K{"Price closes below the trend line?"}
    D --> K2{"Price closes above the trend line?"}
    K -- Yes --> X["Uptrend may be broken<br/>Re-evaluate"]
    K2 -- Yes --> Y["Downtrend may be broken<br/>Re-evaluate"]
    M["Check overall market direction<br/>About 75 percent of stocks follow it"] --> B
```

## Lecture 25: Lesson 4, Part 4. Support and resistance

- **Support** is a price level the stock has historically had trouble **falling below**. It acts like a **floor** and sits **below** the current price.
- **Resistance** is a price level the stock has historically had trouble **rising above**. It acts like a **ceiling** and sits **above** the current price.
- Both are drawn as **horizontal** lines.
- **Tip:** switch to a **line chart** to spot support and resistance more easily.

### What makes a level stronger
1. **Number of tests:** the more times price touches a level and holds, the stronger it is.
2. **Volume:** a breakout on higher volume confirms that more traders are behind the move.
3. **New highs or lows:** more extreme levels have a bigger impact.
4. **Round numbers:** levels at round numbers like $40 stick in traders' minds and can become self-fulfilling.

### Role reversal
- When price breaks **above resistance**, that level often becomes **support**.
- When price breaks **below support**, that level often becomes **resistance**.

```mermaid
flowchart LR
    R["Resistance<br/>Ceiling above price"] -- Price breaks above --> S["Old resistance becomes support<br/>Floor below price"]
    S2["Support<br/>Floor below price"] -- Price breaks below --> R2["Old support becomes resistance<br/>Ceiling above price"]
```

### Examples from the lesson
- **LULU:** price kept hitting a resistance ceiling, then broke through **on higher volume**. The old ceiling became support.
- **Apple (1-year and 5-year):** after breaking resistance, Apple reached new highs with **no overhead resistance**. Its last strong support was far below.
- **Channels:** a sideways range has support at the bottom and resistance at the top.
- **Trade decisions:** if a call entry signal appears just under resistance, he may **wait** to see whether price breaks through before entering. Sometimes price pokes above resistance or below support and then falls back, so wait and watch.
- **Main rule:** before entering **any** trade, find out where support and resistance are.

## Lecture 26: Lesson 4, Part 5. Moving averages

- A moving average is a line on the chart showing the average price over a set period, usually based on **closing prices**.
- **Uses:** establishing the trend, entry and exit signals, and judging overall market bias.
- **Example, 3-day average:** closes of $15, $16 and $17 give (15 + 16 + 17) / 3 = **$16**.
- **Short periods** (5 or 7 days) hug price. **Long periods** (30 or 200 days) react slowly.
- Moving averages are **lagging indicators**: they react after price has moved.
- The period follows the chart. A "30" setting is 30 days on a daily chart, 30 weeks on a weekly chart, and 30 months on a monthly chart.

| Type | Behavior | Instructor's choice |
| --- | --- | --- |
| Simple (SMA) | Equal weight to each period. Smoother, fewer false signals | **Uses the SMA** |
| Exponential (EMA) | More weight on recent prices. Reacts faster | — |
| Weighted (WMA) | More sensitive to recent prices | — |

- **7-day vs 30-day:** the 7-day shows the short-term trend and the 30-day the longer trend. The short-term trend can dip while the 30-day trend is still up. The two are used together for entries and exits later in the course.

```mermaid
flowchart TD
    P["Closing prices"] --> MA["Moving average<br/>Average over N periods"]
    MA --> S["Short period, 7 day<br/>Hugs price, shows short term trend"]
    MA --> L["Longer period, 30 day<br/>Smoother, shows the main trend"]
    S --> U["Compare the two<br/>to spot entries and exits"]
    L --> U
```

## Lecture 27: Lesson 4, Part 6. Stock volume

- **Volume** is the number of shares traded in a period. It **supports or denies** the legitimacy of a price move.
- **Price is the mind of the market** (where it wants to go). **Volume is the heart** (how strongly it wants to go there). Volume measures the commitment behind a move.
- Low-volume moves mean few participants are behind them.
- Volume is plotted as a **histogram** under the price. An Apple day showed about **67 million** shares traded. Institutions (mutual funds, pension funds) account for about **75%** of market activity, and retail investors about 25%.
- **Volume moving average:** he overlays a **30-day simple moving average** on volume (some use 50). Bars **above** the line are **higher-than-average** volume.
- **Apple example:** four days in a row of higher-than-average **selling** volume, possibly funds taking profits. He noted it as a caution.
- **LULU example:** price broke above resistance on higher volume, and a template gave an entry signal. The higher volume gave him confidence, and the trade returned about **44%**.
- **Amazon:** volume counts shares that changed hands, both bought and sold. A red bar means the stock closed down for the day.

### Breakout and retest
After a breakout above resistance, the old resistance becomes support. Two things can happen on a retest:
1. The new support **holds**, and price bounces and continues higher.
2. Support **fails**, and price falls back into the old range.

In the CMG example he expected the support to hold because of the volume, but said: "The stock doesn't care what I think." He waits for **confirmation**, such as a couple of days of higher prices, before taking the trade.

```mermaid
flowchart TD
    A["Price approaches resistance"] --> B{"Breaks above resistance?"}
    B -- No --> W["Wait"]
    B -- Yes --> V{"On higher than average volume?"}
    V -- No --> C["Weak breakout<br/>Be cautious"]
    V -- Yes --> D["Old resistance becomes support"]
    D --> E{"Retest of new support"}
    E -- Holds and price rises for a couple of days --> T["Confirmation<br/>Consider the trade"]
    E -- Fails --> F["Price falls back into the range<br/>No trade"]
```

## Lecture 28: Lesson 4, Part 7. Putting it all together

His daily or weekly chart review routine:
1. Start with a **6-month daily bar chart** with volume.
2. Add the **30-day** moving average to establish the **trend**, and the **7-day** for the short term.
3. Glance at **volume**: is it normal, and are there more higher-than-average buying or selling days? He studies volume closely mainly **when about to enter a trade**.
4. Mark **support and resistance**. If a chart is cluttered, remove the moving averages to focus.
5. If the chart is unclear, check the **1-year or 2-year** chart for the bigger picture.
6. Later, when a trading template shows an opportunity, **combine** it with support, resistance and moving averages.

Examples he reviewed: Amazon (resistance tested twice), BIDU (support and resistance, mixed trend), BIG (an "ugly" choppy chart, checked on longer time frames), CACC (channel, then a breakout on higher volume, with the old resistance becoming support) and CSH (30-day trend up).

```mermaid
flowchart TD
    A["Open the 6 month daily chart with volume"] --> B["Check the 30 day moving average for the trend"]
    B --> C["Note volume behavior"]
    C --> D["Mark support and resistance"]
    D --> E{"Chart unclear?"}
    E -- Yes --> F["Check the 1 or 2 year chart"]
    E -- No --> G["Look for a trading template signal"]
    F --> G
    G --> H["Combine signal with trend, support, resistance and volume<br/>Wait for confirmation"]
```

## Section 5 self-check
- [ ] Name the four key areas of a stock chart
- [ ] Label the open, high, low and close on an OHLC bar
- [ ] Explain the difference between bar and line charts
- [ ] Draw trend lines correctly for uptrends, downtrends and channels
- [ ] Define support and resistance and explain role reversal
- [ ] List the factors that make a support or resistance level stronger
- [ ] Calculate a simple moving average and explain why the SMA is preferred
- [ ] Explain what volume confirms and how to spot higher-than-average volume
