# Section 4: Option Basics, Lesson 3
### The two core strategies that drive your success (Lectures 19–21)

[Back to README](../README.md) · [Curriculum](../curriculum.md) · Previous: [Section 3](s03-option-basics-lesson-2.md) · Next: [Section 5](s05-option-basics-lesson-4.md)

## Section summary

- The two core strategies are **buying calls** to profit when a stock rises and **buying puts** to profit when a stock falls. Every options strategy is built from calls, puts, or both.
- This course teaches **only the buying side**. Selling options needs a different skill set.
- **Buyers have rights, sellers have obligations.** Nobody can force an option buyer to buy or sell the stock.
- Two real trades show leverage: a LULU call gained **44.4%** while the stock rose **7.1%**, and an ISRG put gained **97.4%** while the stock fell **12%**.
- For a buyer, the **maximum loss is the premium paid**. The maximum gain is **unlimited for calls** and **limited for puts**, because a stock can only fall to zero.
- The main disadvantages are time decay, the need for the stock to move in your direction, and bigger swings in account value because of leverage.

---

## Lecture 19: Lesson 3, Part 1. Introduction to strategies

### Benefits of options (the instructor's list)
1. Profit from a rise **or** a fall in the stock without owning it.
2. Position for a big move even if you don't know the direction.
3. Earn extra income from stocks you already hold.
4. Buy stocks for less than their current price.
5. Protect against losses if your stock falls.

Benefits 2–5 involve strategies beyond simply buying calls and puts, and this course focuses on buying.

### Buyers vs sellers

| | Option buyer | Option seller |
| --- | --- | --- |
| Has | **Rights** | **Obligations** |
| Must act? | No. Can exercise, sell the contract, or let it expire | Must fulfill the contract **if** the buyer exercises |
| Industry term | **Long** | **Short** ("short the market" can also mean buying puts) |

- The instructor prefers plain "buy" and "sell" over "long" and "short".
- A common beginner fear is being forced to buy 100 shares. It can't happen to a buyer, who only has rights.
- **Exercising** means using the contract to actually buy or sell the stock. In the land example, the holder sold the contract instead of exercising it.

```mermaid
flowchart TD
    B["Option buyer<br/>Pays the premium"] -- Rights --> C["Contract"]
    S["Option seller<br/>Receives the premium"] -- Obligations --> C
    B --> O1["Exercise the right"]
    B --> O2["Sell the contract to someone else<br/>The approach taught in this course"]
    B --> O3["Do nothing and let it expire"]
    O1 --> S2["Seller must fulfill the contract terms"]
```

## Lecture 20: Lesson 3, Part 2. Buying call options

- Buying calls when a stock is steadily rising can return **50–100%**, with far less money than buying the shares.
- Leverage: a **1%** stock move can move the option **10%**.
- Recap: a call gives the right, but not the obligation, to **buy** at a set price on or before a set date. Calls gain value as the stock rises.
- You trade calls to profit from a rising stock **without buying the stock**, and you will most likely never exercise.

### Real trade: LULU June 85 call

| Item | Value |
| --- | --- |
| Entry | A trading template signaled entry, and volume was picking up |
| Contract | 1 LULU June 85 call |
| Option bought at | $5.40 (about **$540** for one contract) |
| Option later at | $7.80 |
| Option gain | +$2.40, **+44.4%** in a few days |
| Stock at entry (close) | $76.96 |
| Stock later | $82.44 |
| Stock gain | +$5.48, **+7.1%** |
| Cost of 100 shares | $7,696, all at risk |

| Comparison | 100 shares | 1 call contract |
| --- | --- | --- |
| Capital committed | $7,696 | about $540 |
| Maximum loss | Up to $7,696 | The premium paid |
| Return from the move | +7.1% | **+44.4%** |

### Risk and reward for a call buyer
- **Maximum loss** = the premium paid.
- **Maximum gain** = **unlimited**, because there is no limit to how high a stock can rise.
- The June contract had to be closed by the **third week of May** under the 30-day rule.

### Closing a trade
1. **Exercise** and buy the stock. The instructor doesn't do this.
2. **Sell the contract** back to the market with a closing order. This is what he does. He says he never worries about who buys it, because the market structure ensures orders get filled.

**Worst case:** the stock doesn't rise, or it falls back, and time decay erodes the option. It can **expire worthless**, meaning it has lost so much value that closing it isn't worth the commission, and the broker closes it out.

### Advantages of calls
- Take part in a stock's rise without owning it.
- Risk only a small amount: the cost of the call.
- Leverage: about $540 instead of about $8,000, for roughly the same dollar profit.
- Higher potential percentage returns (7.1% vs 44.4%).

### Disadvantages of calls
- **Expiration:** time works against you, while a stock can be held forever.
- The stock **must rise**. If it stays flat, the option loses value to time decay.
- **Leverage cuts both ways.** A 1–3% drop in the stock can wipe out gains, and account value swings like a roller coaster.

## Lecture 21: Lesson 3, Part 3. Buying put options

- Buying puts is how you profit when stocks **fall**. He says it's the hardest idea for beginners, who were taught to buy low and sell high.
- Recap: a put gives the right, but not the obligation, to **sell** at a set price on or before a set date. Puts gain value as the stock falls, because they lock in a higher selling price.
- As with calls, you buy the contract and sell it later. You don't exercise it.

### Real trade: ISRG October 280 put

| Item | Value |
| --- | --- |
| Entry | 8/19, stock closed at $306.50 |
| Exit | 8/26, stock closed at $267.96 |
| Put bought at | $7.90 (about $790 per contract) |
| Put sold at | $15.60 |
| Stock move | −$38.54, **−12%** |
| Option gain | +$7.70, **+97.4%** in about a week |

### Risk and reward for a put buyer
- **Maximum loss** = the premium paid (about $790 in this trade, compared with about $30,000+ to buy 100 shares).
- **Maximum gain** = **limited**, because the stock can only fall to zero.
- Exit by selling the contract back to the market. Worst case, it expires worthless.

### Advantages of puts
- Profit when stocks fall.
- Risk only the cost of the put.
- Leverage: the stock fell 12%, and the put gained about 97%.
- High potential percentage returns.

### Disadvantages of puts
- Expiration and time decay.
- The stock must fall for the put to gain.
- Large swings from leverage.

## The two core strategies side by side

| | Buy a call | Buy a put |
| --- | --- | --- |
| Market view | Stock will rise | Stock will fall |
| Right obtained | Buy shares at the strike | Sell shares at the strike |
| Maximum loss | Premium paid | Premium paid |
| Maximum gain | Unlimited | Limited (stock falls to zero) |
| Main enemy | Time decay, flat or falling stock | Time decay, flat or rising stock |
| Example trade | LULU call, +44.4% | ISRG put, +97.4% |

```mermaid
flowchart TD
    T["Trading template or indicator<br/>suggests a direction"] --> W["Wait for the move to confirm"]
    W --> D{"Direction confirmed?"}
    D -- Up --> C["Buy a call option"]
    D -- Down --> P["Buy a put option"]
    D -- No --> N["No trade"]
    C --> X["Sell the contract later<br/>Follow the exit rules and the 30 day rule"]
    P --> X
```

```mermaid
flowchart LR
    subgraph Call["Long call payoff at expiration"]
        C1["Stock below strike<br/>Loses the premium"] --> C2["Stock above strike<br/>Gain grows as stock rises<br/>No upper limit"]
    end
    subgraph Put["Long put payoff at expiration"]
        P1["Stock above strike<br/>Loses the premium"] --> P2["Stock below strike<br/>Gain grows as stock falls<br/>Capped because stock stops at zero"]
    end

```
