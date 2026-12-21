# Section 2: Option Basics, Lesson 1
### What are stock options and why are they so profitable? (Lectures 9–13)

[Back to README](../README.md) · [Curriculum](../curriculum.md) · Previous: [Section 1 notes](s01-getting-started.md)

## Section summary

- A **stock option is a contract**, not ownership. Option traders buy and sell **contracts**.
- Buying an option gives you the **right, but not the obligation**, to buy or sell shares at a set price on or before a set date.
- There are only two kinds of stock option: **calls** (the right to buy) and **puts** (the right to sell).
- **Leverage** is why options can return a large percentage from a small price move in the stock.
- The buyer's plan: buy a contract you expect to **rise in value**, then **sell it for more** than you paid.
- One standard equity option contract usually covers **100 shares**.

---

## Lecture 9: Option Basics Lesson 1 Intro (article)

- Take the Lesson 1 quiz **before** watching the lesson, then take it **again afterward**.
- If you can answer everything from memory, you're on track. If you miss some, watch the videos again, because gaps in the basics tend to cost money later.
- Students who succeed know the basics by heart. Students who fail tend to rush through them to get to the strategies.

## Lecture 10: Lesson 1 Quiz (PDF)

| # | Question (fill in the blank) | Answer |
| --- | --- | --- |
| 1 | Real estate investors buy and sell homes. Option traders buy and sell ___ | Contracts |
| 2 | A stock option is an ___, or ___, where one party agrees to deliver something to another party within a specific time and for a specific price | Agreement; contract |
| 3 | Buying or owning a stock option gives you the ___, but not the ___, to buy or sell shares at a set ___ on or before a given date | Right; obligation; price |
| 4 | The proper name for a stock option is ___ | Derivative |
| 5 | Both puts and calls expire the ___ Friday of the expiration month | 3rd |
| 6 | Call options give the owner the ___ but not the ___ to ___ a stock at a specified price on or before a given date | Right; obligation; buy |
| 7 | Put options give the owner the ___ but not the ___ to ___ a stock at a specified price on or before a given date | Right; obligation; sell |
| 8 | A call option ___ in value when the stock goes up and ___ when it goes down | Increases; decreases |
| 9 | A put option ___ in value when the stock declines and ___ when it goes up | Increases; decreases |
| 10 | You buy a call option when you think the stock is going ___ | Up |
| 11 | You buy a put option when you think the stock is going ___ | Down |

## Lecture 11: Option Basics Lesson 1, Part 1

### Lesson path

```mermaid
flowchart LR
    A["Big picture<br/>Options trading"] --> B["Stock options<br/>Contracts"]
    B --> C["Calls and puts<br/>The only two types"]
    C --> D["Examples in action"]
```

The lesson covers stock options only. Options also exist on other assets, such as commodities.

### Core definition
- An option is **not a physical thing** like a share. It is a **contract, an agreement between two parties**.
- Real estate investors buy and sell homes. Stock traders buy and sell shares. **Option traders buy and sell contracts.**

### Land contract analogy (the buying side of options)

| Step | Detail |
| --- | --- |
| Land appraised at | $25,000 |
| Contract | Right to buy the land for $25,000 within 3 years |
| Cost of the contract (premium) | $2,000 |
| If you never buy | The contract expires and you lose the $2,000 |
| Later, after development nearby | Land worth $100,000 |

Three choices once the land is worth $100,000:

1. **Exercise and keep** the land.
2. **Exercise and resell** the land: $100,000 − $25,000 = $75,000, minus the $2,000 contract cost = **$73,000** profit.
3. **Sell the contract** to a developer for $20,000: $20,000 − $2,000 = **$18,000** profit, a **900%** return, without needing the $25,000 to buy the land.

The developer still profits because the contract lets them buy $100,000 of land for $25,000. Option buyers usually take the third route: **sell the contract for more than they paid**.

```mermaid
flowchart TD
    A["Pay 2000 dollars for the land contract<br/>Right to buy for 25000"] --> B["Land rises to 100000"]
    B --> C["Keep the land"]
    B --> D["Buy the land and resell it<br/>About 73000 profit"]
    B --> E["Sell the contract for 20000<br/>18000 profit, 900 percent"]
    E --> F["This is the option trader approach"]
```

## Lecture 12: Option Basics Lesson 1, Part 2

### Definition
> A stock option gives you the **right, but not the obligation**, to **buy or sell** shares of a stock at a **set price** on or before a **given date**.

- **Gym membership analogy:** a one-year membership gives you the *right* but not the *obligation* to go to the gym. If you never go, you lose what you paid, and when the year ends the right expires.
- **One contract = 100 shares.** Buying one contract gives you the right to buy or sell 100 shares.

### Real trade example (leverage)

| Item | Value |
| --- | --- |
| Stock price at purchase | $42 |
| Position | 10 call contracts (right to buy 1,000 shares) at a $45 strike, within 3 months |
| Cost | $1,665 total, about **$1.65–$1.67 per share** |
| 7 days later: stock | $46 (+$4, about +9.5%) |
| Contracts sold for | $2,534 |
| Profit | **$869, about 52% in 7 days** |

Check: $2,534 − $1,665 = $869, and $869 / $1,665 ≈ 52%.

**Leverage:** a small amount of money takes part in the move of a larger amount. Each contract represents 100 shares but costs a fraction of the share price. The option moved about **$0.90** while the stock moved **$4**, so it doesn't track the stock dollar for dollar, but the percentage gain is much larger.

```mermaid
flowchart LR
    subgraph Stock["Buying 100 shares"]
        S1["Cost about 4200 dollars"] --> S2["Stock rises 4 dollars"] --> S3["Gain about 400 dollars<br/>About 9.5 percent"]
    end
    subgraph Option["Buying 1 call contract"]
        O1["Cost about 166 dollars"] --> O2["Option rises about 0.90"] --> O3["Gain about 90 dollars<br/>About 52 percent"]
    end
    S2 -. same stock move .-> O2
```

Leverage works both ways: a small move against you can produce a large percentage loss, and an option can expire worthless, losing the whole premium.

### Derivatives
The proper name for options is **derivatives**, because their value is *derived from* the underlying stock.

### The four components of an option contract

| Component | Meaning | Land example |
| --- | --- | --- |
| Underlying security | The stock the option is based on. The option's price rises and falls with it | The land |
| Right, not obligation | The holder may buy or sell, but doesn't have to | Right to buy the land |
| Specified price (strike) | The price at which the right can be used | $25,000 |
| Time (expiration) | The right ends on a given date, and the option then ceases to exist | 3 years |

```mermaid
flowchart TD
    C["Stock option contract"] --> U["Underlying security<br/>The stock"]
    C --> R["Right but not obligation<br/>To buy or sell"]
    C --> K["Specified price<br/>Strike price"]
    C --> T["Time limit<br/>Expiration date"]
    C --> M["Multiplier<br/>Usually 100 shares per contract"]
```

## Lecture 13: Option Basics Lesson 1, Part 3

### Calls vs puts

| | Call option | Put option |
| --- | --- | --- |
| Gives the buyer the right to | **Buy** shares at the strike | **Sell** shares at the strike |
| Gains value when the stock | **Rises** | **Falls** |
| Loses value when the stock | Falls | Rises |
| Buy one when you expect the stock to go | **Up** | **Down** |

Every options strategy uses only calls, only puts, or a combination of the two. Having both is what makes it possible to profit whether the market goes up or down.

### Call example: IBM December 95 call
- The right to buy IBM at **$95** on or before expiration in December.
- If IBM rises to **$127**, the contract lets you buy at a **$32 discount** to the market price, so the call gains value.
- If IBM falls to **$50**, nobody wants the right to buy at $95 when the shares cost $50 on the open market, so the call loses value. It's like paying $30 for a book in a store when Amazon sells it for $15.

### Put example: IBM December 130 put
- The right to sell IBM at **$130** on or before expiration in December.
- If IBM falls to **$76**, others have to sell at $76, but the put holder can sell at $130, so the put gains value.
- If IBM trades at **$200**, nobody wants the right to sell at $130, so the put loses value.

**House analogy for puts:** you sign a 2-year contract giving you the right to sell your house to a buyer for $200,000. The market crashes and the house is worth $100,000, but you can still sell it for $200,000. A put locks in a selling price.

```mermaid
flowchart TD
    V["Your view on the stock"] --> U["Expect it to rise"]
    V --> D["Expect it to fall"]
    U --> C["Buy a CALL<br/>Right to buy at the strike"]
    D --> P["Buy a PUT<br/>Right to sell at the strike"]
    C --> X["Sell the contract for more<br/>when it gains value"]
    P --> X
```

### Memory trick
When you call someone you **pick up** the phone, and when you're done you **put** it **down**. Calls go with up, puts go with down.

### Additional facts
- Puts and calls are **wasting assets** because they expire.
- **Expiration:** the quiz answer key says the **3rd Friday** of the expiration month. The Lecture 13 captions say "third Saturday", which is out of date. Monthly equity options expire on the third Friday, and the actual last trading day is that Friday.

### Closing message
Successful traders know the basics by heart **and follow them**. Failing traders rush through the basics. Options are tools: a scalpel saves lives in a surgeon's hands but does harm in untrained hands.

## Key formulas

| Formula | Expression |
| --- | --- |
| Contract cost | Premium per share × 100 × number of contracts |
| Profit on selling a contract | Sale proceeds − purchase cost (− commissions) |
| Return % | Profit ÷ purchase cost × 100 |
| Max loss for an option buyer | The premium paid |

## Section 2 self-check
- [ ] Define a stock option in one sentence (right, not obligation, set price, set date)
- [ ] Name the four components of an option contract
- [ ] Explain why options give leverage, using the $42 → $46 example
- [ ] Say which direction helps a call and which helps a put
- [ ] Score 11/11 on the Lesson 1 quiz from memory
