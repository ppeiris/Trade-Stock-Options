# Section 3: Option Basics, Lesson 2
### What gives options their profit potential (Lectures 14–18)

[Back to README](../README.md) · [Curriculum](../curriculum.md) · Previous: [Section 2](s02-option-basics-lesson-1.md) · Next: [Section 4](s04-option-basics-lesson-3.md)

## Section summary

- An option's price (**premium**) doesn't always move in step with the stock, because six factors set it: **stock price, strike price relative to the stock, time to expiration, volatility, interest rates and dividends**. The lesson covers the first four.
- Where the strike sits relative to the stock price decides whether an option is **in the money (ITM), at the money (ATM) or out of the money (OTM)**. Beginners are told to pick **ATM**.
- The premium = **intrinsic value + extrinsic (time) value**. Time value melts away, fastest in the **last 30 days**, hence the **30-day rule**: close positions 30 days before expiration.
- Higher volatility means a higher premium. **Chasing strength** after a big move means paying an inflated premium.
- The **Greeks** (Delta, Gamma, Theta, Vega, Rho) measure how price, volatility, time and interest rates affect the premium. The instructor says a basic understanding is enough because his system already accounts for them.

---

## Lecture 14: Option Basics Lesson 2 Intro (non-video)
- Take the Lesson 2 quiz **before** watching, then again **after**. If you can't answer everything from memory, watch again.
- There are **no quizzes** for Lessons 3 and 4.

## Lecture 15: Lesson 2 Quiz, Option Pricing (PDF)

| # | Question | Answer |
| --- | --- | --- |
| 1 | What is the option's strike price? | The price at which the stock will be bought or sold when the option is exercised |
| 2a | ATM | At-the-money |
| 2b | ITM | In-the-money |
| 2c | OTM | Out-of-the-money |
| 3 | New traders should pick the ___ stock option | ATM (at-the-money). It's the easiest choice for beginners, though your strategy ultimately decides which option to pick |
| 4 | The ___ value of an option is the dollar value placed on its remaining life, also called ___ value | Extrinsic; time |
| 5 | ITM options have value because they let you buy at a discount (call) or sell at a high price (put). This is called ___ value | Intrinsic |
| 6 | Close option positions ___ days before they expire | 30 |
| 7 | True/False: Volatility measures price movement over a given period | True |
| 8 | True/False: The more volatile a stock, the higher the option premium | True |
| 9 | What is historical volatility? | How volatile something has been in the past |
| 10 | What is implied volatility? | The market's view of how volatile things will be in the future |

## Lecture 16: Lesson 2, Part 1. Option pricing factors

The instructor compares himself to a driving instructor: he teaches how to *drive* (trade), not how the engine works. He says the strategy is the car and the basics are the gas.

### Six factors that determine an option's price

```mermaid
flowchart TD
    P["Option premium"]
    F1["1. Current stock price"]
    F2["2. Strike price relative to stock price"]
    F3["3. Time left until expiration"]
    F4["4. Volatility"]
    F5["5. Interest rates<br/>not covered"]
    F6["6. Dividends<br/>not covered"]
    F1 --> P
    F2 --> P
    F3 --> P
    F4 --> P
    F5 -.-> P
    F6 -.-> P
```

### Factor 1: the stock price

| | Stock rises | Stock falls |
| --- | --- | --- |
| **Call** premium | Rises (moves with the stock) | Falls |
| **Put** premium | Falls (moves opposite the stock) | Rises |

- **Call example (Apple):** a contract lets you buy Apple at about **$240**, and the stock later trades at **$363**. The right to buy is worth about $123 per share. Selling the contract for, say, $23 still leaves the buyer about $100 of value.
- **Call loses value example:** a contract locked in at about **$292**, and Apple fell to **$281**. Nobody pays for the right to buy at $292 when the market price is $281.
- **Put gains value example:** a put lets you sell at about **$53**, and the stock crashed to **$39**. A shareholder facing a $14-per-share loss ($1,400 on 100 shares) would pay for the right to sell at $53. If they paid $7, they cut their loss by $7.

### Factor 2: strike (exercise) price
- The strike price is the price at which the stock is bought or sold **when the option is exercised**. It is fixed in the contract, while the stock price changes daily.
- Example: an **IBM May 50 call** gives the right to buy **100 shares of IBM at $50**.
- **Typical strike intervals** (general rules, with exceptions such as Apple at $5 intervals):

| Stock price | Typical strike interval |
| --- | --- |
| Under $25 | $2.50 |
| $25 to $200 | $5 |
| Over $200 | $10 |

- The relationship between stock price and strike price is described as **OTM, ATM or ITM** ("moneyness").

## Lecture 17: Lesson 2, Part 2. Moneyness

| Term | Call option | Put option | Value |
| --- | --- | --- | --- |
| **Out of the money (OTM)** | Strike **above** the stock price | Strike **below** the stock price | No intrinsic value. Exercising would lose money. Cheapest |
| **At the money (ATM)** | Strike equal to, or **closest to**, the stock price | Same | The middle ground |
| **In the money (ITM)** | Strike **below** the stock price | Strike **above** the stock price | Has intrinsic value. Most expensive |

Examples with Apple at **$363**:
- **OTM call:** the $370 call gives the right to buy at $370 when the stock costs $363, so exercising loses $7.
- **OTM put:** the $350 put gives the right to sell at $350 when the stock sells for $363 on the market.
- **ATM:** the $365 strike is $2 away, closer than $360, so $365 is the ATM strike.
- **ITM call:** the $350 call gives the right to buy at a $13 discount.
- **ITM put:** the $370 put gives the right to sell for more than the market price.

```mermaid
flowchart TD
    S["Strike price vs stock price"] --> C{"Call or put?"}
    C -- Call --> C1{"Strike below stock?"}
    C1 -- Yes --> ITM["In the money<br/>Has intrinsic value"]
    C1 -- "About equal" --> ATM["At the money<br/>Closest strike to the stock"]
    C1 -- No --> OTM["Out of the money<br/>No intrinsic value"]
    C -- Put --> P1{"Strike above stock?"}
    P1 -- Yes --> ITM
    P1 -- "About equal" --> ATM
    P1 -- No --> OTM
```

### Choosing a strike
- **OTM options are cheap for a reason.** They have no value to the holder, and the stock has to move a lot before they pay off. He calls trading them aggressive and says it's only for experienced traders. New traders often buy them because they're cheap and then lose the money. Example: an OTM Apple option priced at 6 cents that needed Apple to reach $375.
- **ATM is recommended for beginners** as a relatively safe, relatively inexpensive middle ground between risk and reward.
- **ITM options** track the stock's price closely. His example: a $1 ITM option on a $30 stock. The stock rises to $31 (+3%), and the option rises to $2 (+100%). He adds that this is illustrative and not guaranteed.
- **Exercise** means using the contract's terms, that is, actually buying or selling the stock.

## Lecture 18: Lesson 2, Part 3. Extrinsic value, intrinsic value, volatility, Greeks

### Extrinsic (time) value
- Extrinsic value is the dollar value placed on the **remaining life** of the option. He compares it to life insurance pricing a person's remaining years.
- **More time costs more.** Apple 365 ATM calls: February **$1.00**, March **$7.55**, April **$12.60**. Over three months the stock has more chance to move a lot than over two weeks.
- **Time decay:** if you buy an option with 3 months left and the stock doesn't move for a month, the option loses value because only 2 months of time value remain.

### The 30-day rule
- Time decay speeds up sharply in the **last 30 days** before expiration.
- **Until you're experienced, sell or close option positions 30 days before expiration.**
- **Add one month** to the time you plan to hold. If you plan to hold for 2 months, buy an option with at least 3 months left.
- Example: it's February and he wants to hold Apple for about a month. A March option would have to be sold in the third week of February, which is now, so he picks **at least April**.
- Expiration months don't always run consecutively (for example May, then July), because options are listed on cycles. Be flexible when choosing.

```mermaid
flowchart LR
    A["Planned holding period<br/>for example 2 months"] --> B["Add 1 month for the 30 day rule"]
    B --> C["Buy an option with at least<br/>3 months to expiration"]
    C --> D["Hold the trade"]
    D --> E["Exit on the exit signal<br/>or 30 days before expiration,<br/>whichever comes first"]
```

### Intrinsic value
- Intrinsic value is the "real" value the option holds for its owner.
- **Call intrinsic value = stock price − strike price** (zero if negative).
- **Put intrinsic value = strike price − stock price** (zero if negative).
- Example: stock at $40, strike at $20, so $20 of intrinsic value.
- Example: Apple at $363, the 355 call costs **$8.40**. About **$8** is intrinsic and about **$0.40** is extrinsic.

| Option type | Intrinsic value | Extrinsic value |
| --- | --- | --- |
| ITM | Greater than zero | Premium minus intrinsic |
| ATM | About zero | Almost the whole premium |
| OTM | Zero | The whole premium |

```mermaid
flowchart LR
    PR["Option premium"] --> IV["Intrinsic value<br/>Real value from being in the money"]
    PR --> EV["Extrinsic value<br/>Time value plus volatility and other factors"]
    EV --> TD["Shrinks as expiration approaches<br/>Fastest in the last 30 days"]
```

### Volatility
- Volatility measures **price movement over a given period of time**, and option volatility reflects risk and uncertainty.
- **More volatile stock → higher premium**, because its future is harder to predict.
- Analogy: being paid $1,000 to stay a week with a calm host is easy money. Staying with an unpredictable, short-tempered host would call for double the pay.
- Chart example: AKAM swings up and down, while Apple climbs steadily. The jumpier stock carries higher premiums.
- **Historical volatility** describes the past. **Implied volatility** is the market's expectation for the future.

### Chasing strength
- When a stock has just jumped, many traders buy in out of fear of missing out. By then the option premium is already inflated, often **2–3 times** its earlier price.
- If the stock then stalls, the inflated premium shrinks and the late buyer loses. Example: a Big Lots gap up, followed by a pullback.

```mermaid
flowchart TD
    A["Stock makes a sudden big move"] --> B["Traders jump in, afraid of missing out"]
    B --> C["Option premium is inflated<br/>often 2 to 3 times normal"]
    C --> D{"Does the stock keep moving?"}
    D -- Yes --> E["Trade may still work"]
    D -- No --> F["Premium deflates and the late buyer loses"]
```

### The Option Greeks (for understanding only)

| Greek | Measures | Example from the lesson |
| --- | --- | --- |
| **Delta** | Change in option price for a $1 move in the stock | Delta 50 → about $0.50 per $1 move |
| **Gamma** | Change in delta for a $1 move in the stock | Gamma 1.2 with delta 50 → delta becomes 51.2 |
| **Theta** | Loss of value per day as time passes | Theta 0.05 → loses $0.05 per day. Decay speeds up near expiration |
| **Vega** | Change in option price as volatility changes | — |
| **Rho** | Change in option price as interest rates change. Used least, since rates change slowly | — |

- He describes the Greeks as "five what-if scenarios". They measure how changes in **stock price, interest rates, volatility and time** affect the option's price.
- His view: you can make money without mastering the Greeks, because his trading system already accounts for them.

## Key formulas

| Item | Formula |
| --- | --- |
| Premium | Intrinsic value + extrinsic value |
| Call intrinsic value | max(stock − strike, 0) |
| Put intrinsic value | max(strike − stock, 0) |
| Extrinsic value | Premium − intrinsic value |
| 30-day rule | Months to buy = planned holding months + 1 |

## Section 3 self-check
- [ ] Name the six option pricing factors
- [ ] Classify a strike as ITM, ATM or OTM for both calls and puts
- [ ] Explain why beginners should avoid cheap OTM options
- [ ] Split a premium into intrinsic and extrinsic value
- [ ] State the 30-day rule and how it changes the expiration you choose
- [ ] Explain chasing strength and why it is risky
- [ ] Score 10/10 on the Lesson 2 quiz from memory
