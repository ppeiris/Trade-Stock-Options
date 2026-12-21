# Section 11: Trade School, Watch as I Trade This Strategy and Show You How to Succeed

**Lectures 80–94** · 15 lectures · Previous: [Section 10: Money Management](s10-money-management-and-2-percent-rule.md) · [Back to README](../README.md) · Next: Section 12: The 5 Year Retirement Plan

> Study summary of the lecture transcripts. Educational notes only, not investment advice.

## Section overview

Section 11 is the **Trade School**: Trader Travis trades a **~$10,000 model portfolio through the 2013 trading year** and records his entries, management decisions and exits in real time. He mixes two strategies:

- **DMA template** trades on index ETFs (SPY, DIA, IWM, QQQ, IYR).
- **MarketClub "10 Minute Strategy"** trades on individual stocks picked from weekly and monthly trade triangles.

The portfolio started late, in **March 2013**, and finished the year **up 32%**, even though it spent long stretches sitting in cash. The section is as much about **psychology** as about setups: trading what you see, keeping trade sizes equal, risking small amounts, waiting in cash, and protecting profits.

```mermaid
flowchart LR
    R1["Round 1<br/>Mar 14, 2013<br/>DIA, SPY, IWM<br/>late entries, small size"] --> C1["Apr 2013<br/>cash, market stalls<br/>at 2000 and 2007 highs"]
    C1 --> R2["Round 2<br/>May 6, 2013<br/>SPY plus KRFT, ZION, LOW, LM<br/>account up about 14 percent"]
    R2 --> R3["Round 3<br/>Jul 17, 2013<br/>AAPL, GILD, GM plus IWM, IYR, QQQ<br/>cut losses by Aug 14"]
    R3 --> C2["Aug to Oct 2013<br/>about two months in cash"]
    C2 --> R4["Round 4<br/>Oct 24, 2013<br/>IWM, SPY, QQQ plus TSCO, LMT, CLX"]
    R4 --> END["Dec 9, 2013<br/>all trades closed<br/>year ends up 32 percent"]
```

| Round | Entry date | Trades | Outcome |
| --- | --- | --- | --- |
| 1 | Mar 14, 2013 | DIA, SPY, IWM calls (DMA) | DIA +72%, SPY +41% on first leg; re-entries stopped out; account about −3% |
| 2 | May 6, 2013 | SPY (DMA); KRFT, ZION, LOW, LM (MarketClub) | Closed to protect profits; account about +14% for the year |
| 3 | Jul 17, 2013 | AAPL, GILD, GM (MarketClub); IWM, IYR, QQQ (DMA) | Market went sideways; losses cut by Aug 14 |
| 4 | Oct 24, 2013 | IWM, SPY, QQQ (DMA); TSCO, LMT, CLX (MarketClub) | CLX +260%; account peaked at +36%, ended +32% |

---

## Round 1: Late entries on DIA, SPY and IWM (Lectures 80–85)

### Lecture 80: Round 1, Vid 1. Entering late on purpose

- He entered **three DMA trades on March 14, 2013**, all **late** relative to the optimal entry (right after the moving-average cross, or after the pullback that held).

| Ticker | Option | Strike choice | Price |
| --- | --- | --- | --- |
| DIA | May 146 call | 1 strike out of the money | about $1.73 |
| SPY | May 158 call | 2 strikes out of the money | about $1.89 |
| IWM | May 95 call | slightly out of the money | about $1.70 range |

- **Why not at the money?** At-the-money is his **rule of thumb for beginners**, because it avoids analysis paralysis ("a confused mind always says no"). With experience you can choose OTM or ITM. Deep ITM options have high delta and move almost dollar for dollar with the stock, using less capital than buying shares.
- **Why slightly OTM here?** He wanted about **$200 or less per trade**, because his **2% risk amount was about $200**. The OTM strikes were the ones that fit under that amount.
- **Why small size?** All three ETFs had run up strongly, and he *thought* a pullback was likely. But **"I trade what I see, not what I think I'm going to see."** He saw the market going up without him, so he took part with a small amount. If he had entered at the optimal point he would have used about **$500** per trade.
- **Exit plan for this late entry:** no 50% stop. Because the position was small (well under 1% of the account), he would exit only on a **bona fide technical exit: the 8 crossing through the 23**.

> **The "million dollar" trade-management tip: keep the dollar amount of every trade about the same.** Early on he bought a ~$2,000–$3,000 Google option and a ~$300 option on another stock. A 100% gain on $300 (+$300) plus a 40% loss on $3,000 (−$1,200) left him **down $900**, even though the percentages looked like +60%. With equal dollar sizes, +100% on $500 (+$500) and −40% on $500 (−$200) leaves you **up $300**. This is why he went two strikes OTM on SPY: to get its cost close to the other two trades.

- Students who missed the entry were told to use the **March 14 closing prices** for their paper trades.

```mermaid
flowchart TD
    A["Trend is up but entry is late<br/>after a strong run-up"] --> B{"Optimal entry missed?"}
    B -- "Wait for next cross" --> C["Conservative choice<br/>may take a long time"]
    B -- "Enter late" --> D["Trade what you see, not what you think"]
    D --> E["Invest a small amount<br/>about 100 to 200 dollars, under the 2 percent risk amount"]
    E --> F["Exit only on 8 crossing 23<br/>small size lets you ride pullbacks"]
    F --> G{"Does price break above<br/>recent resistance?"}
    G -- Yes --> H["Add to reach the normal size<br/>about 500 dollars"]
    G -- No --> F
```

### Lecture 81: Round 1, Vid 2. One week later, and the psychology of losing days

- By about **March 20**, the market had pulled back for three days right after entry. Two trades were profitable, SPY was losing, and the portfolio was down only about **$2–$6** overall. The small size meant the loss was tiny.
- **His routine:** a **5-minute check at night**. If there was no moving-average cross, he logged off. His style is designed for people with jobs and families.
- **New-trader psychology:** after three down days a beginner often exits out of fear and tells themselves they were "stupid". His mentor called this negative self-talk **"head trash"**. It is normal; work through it by **risking small dollar amounts**.
- **Scale-in plan:** if price broke above its most recent resistance (the previous high), he would buy more of each call to reach the ~$500 he originally wanted.
- **Size changes the exit:** with a full $500 (more than his 2% risk), he would probably have exited on **two consecutive closes below the 8-day MA**. With a small position he could ride out closes below the 8 and wait for the 8/23 cross.
- Comparison: a trader putting ~$1,800 (10 contracts) into one trade on a $10K account would have been down about **$380 (20%)** in a day, and across three trades close to $1,000–$2,000. That fear drives emotional management.
- **Education diffuses fear.** Example: a SPY March 135 put bought in June 2008 for about $885 and sold in January 2009 for about $42 made about **$3,347 (378%)**. Exercise: write down your three worst trading fears and three worst fears in life, then research and plan for them.

### Lecture 82: Round 1, Vid 3. Patience and the general market

- A student asked whether to trade while the "big three" (S&P 500, Dow, Nasdaq) were flat. He was **still on a trading break** for ETFs. The S&P was near the **2007 all-time high**, the same area where the last bull market topped before the 2008–2009 bear market, so many people feared another crash.
- **"75–80% of all stocks follow the general direction of the market."** Trading index ETFs avoids much of the drama of picking individual stocks.
- About **2.5 weeks** in: DIA was up about **18%**, IWM was down about **$50 (28%)**, and SPY was up about 6%. Overall he was roughly flat to up a few dollars.
- Perspective: most mutual funds earn about **9–11% a year**, and about **85–90% of managers fail to beat the S&P 500** each year. Waiting 2.5 weeks for 18% was worth it.
- **Don't manage by dollars and emotions.** IWM's 8-day MA was turning down and it had closed on the 23-day MA, but his exit plan was still the 8/23 cross, and the ~$170 invested was within his risk amount.
- Draw support and resistance around the **most recent price areas**.
- Analogy: new doctors learn not to take every patient's outcome personally; traders likewise need to stop getting emotionally attached to trades. He fought discipline and patience and spent **three years** chasing shortcuts before going back to the basics.

### Lecture 83: Round 1, Vid 4. Booking profits, rolling out, and follow-through

- Almost a month after entry, the market broke out of its sideways range on higher volume.
- **DIA** closed for **+$124 (72%)**; **SPY** closed for **+41%**.
- He **rolled out**: the May options had about **37 days left**, close to his **30-day rule**, so he sold them and bought later expirations to gain time, without an exit signal.
  - DIA → **June 148 call**, sized to about **$500**.
  - SPY → **June 160 call** (two strikes OTM) to stay near **$500**.
- The original plan had been to add contracts after a breakout on higher volume. Because time was running short, rolling out achieved the same goal: more time and full size.
- **IWM:** a student exited on **April 5** when the 8 crossed below the 23. That was a safe, correct technical exit. Travis stayed in because he likes **follow-through**: after a bearish cross, he wants the next day to confirm with continued downside. Instead IWM kept rising, showing "strength and resilience". The downside of waiting for follow-through is that you can lose more if the cross is real. His small position gave him room to wait; with $500 at risk he would have exited like the student.
- IWM was approaching the 30-day rule while still at a loss. If it did not recover before then, he would get out and follow the rules rather than hope.
- An open loss is an **unrealized (paper) loss** until the trade is closed. During the bear market he saw retirement-plan members sell at the bottom and lock in paper losses.
- **"Managing trades is an art, not a science."** How you manage depends on position size, personality, skill and risk tolerance.

### Lecture 84: Round 1, Vid 5. The re-entries fail, and cash is a position

- After rolling into June calls at about **$500** each, more than his 2% risk amount, he switched to **tighter exits**: a ~50% loss stop, or a technical exit such as two consecutive closes below the 8-day MA.
- A heavy down day on **April 15** (linked to the Boston Marathon bombing) was followed by more weakness. DIA closed below the 8 twice. He exited **DIA at about a −30% loss** and **SPY slightly before −50%**. The portfolio ended **down about 3%**, which he called manageable and recoverable.
- **"Cash is a position."** Warren Buffett held large amounts of cash before the last bear market and bought when assets were cheap.
- The market's action near the old highs reminded him of 2007, when the market edged past its prior high and then ran out of steam.
- **Transition periods:** the market is like a big train that must slow, stop and reverse. Short-term transitions can last about a month; the long-term 2007–2008 transition took about two to three months before the 200-day MA turned down. He would not buy puts on the DMA template until the **200-day MA turns down** in a bear market. Shorter-term put strategies exist but need more skill.
- **What to do during a break:** work on health, relationships and personal development. "You become a better trader when you become a better person."

### Lecture 85: Round 1, Vid 6. Market update while in cash

- He was **all cash** in his directional strategies. He was waiting for the market to break resistance **with strength**, ideally making **higher highs**, before testing the waters with one or two trades.
- Support and resistance are **price areas**, not exact lines. The market had gained only about 1% since March 14.
- Covered calls (taught in the Success Academy) can be used in flat markets.
- **Stay productive** while waiting: review the course videos two or three times, work on health and personal growth. He tells the story of a wealthy man made miserable by poor health: "everything is connected."

---

## Round 2: SPY plus MarketClub trades (Lectures 86–87)

### Lecture 86: Round 2, Vid 1. Testing the waters after the breakout

- The S&P finally moved past the emotional resistance area of the **2000 and 2007 highs**, so he opened **five trades on May 6, 2013** to test the waters.
- Before these trades the account was down about **$307 (−3%)** from $10,000, roughly in line with the S&P.
- **Goal:** first just **beat the S&P 500**. About 80–90% of professional managers fail to do so each year. Only later aim for 30–50% or doubling.
- **Diversified strategies:** one DMA trade (SPY was the only ETF he felt comfortable with) and four MarketClub 10-minute trades.

| Ticker | Strategy | Option | Why this choice |
| --- | --- | --- | --- |
| SPY | DMA | August 160 call | 1 strike OTM, about 100 days to expiration, closest to $300 |
| KRFT | MarketClub | September 55 call | No August expiration in its cycle; September fit the time and cost |
| ZION | MarketClub | July call | October open interest too low; July had enough OI, 73 days left |
| LOW | MarketClub | July 42 call | About $300 target |
| LM | MarketClub | August 34 call | June too short (45 days); August had 101 days |

- **Smaller size:** about **$300 per trade** instead of $500, because the market had only just cleared resistance and he was cautious.
- **Worst case:** losing all five trades would put the account down about **21%**. A **20% loss needs a 25% gain** to break even. Don't try to "win back" losses; move on.
- After one day, the SPY option was up **12%** while SPY itself rose **0.51%**, and KRFT was up about **58–60%**. Leverage works both ways: an earlier SPY trade lost **46%** in 17 days.

### Lecture 87: Round 2, Vid 2. Post-trade analysis, protecting profits

- He closed all five trades. The account was up about **$1,400, or 14%** for the year (about $1,700 of profit minus the earlier ~$300 loss).
- **Trading is like working on commission:** some months are good, some are not. Expecting a steady monthly income is unrealistic.
- Compounding perspective: **$10,000 at 15% a year for about 20 years grows to about $163,000**.
- **SPY:** it had been up more than **100%**, then three down days gave back about **40% of that profit**. He exited on a **couple of closes below the 8-day MA** to protect profits, rather than waiting for a cross that would have given back most of the gain.
- Prices tend to **hug the short-term moving average**, and widely separated moving averages tend to contract. When price moves far from the averages, expect a pullback.
- **"One or two down days does not make a trend."** A correction is a longer decline, such as September to November 2012.

> **"Reasons don't matter, only results do."** Don't attach a story to market moves the way news channels do. A reason makes you committed to being right, and people hold losing trades because they don't want to be wrong. Decide whether you want to **feel smart or make money**. Students who bought puts on news about Cyprus lost money.

- **MarketClub exits:**
  - **KRFT:** up about **158%**; stalled while the market pulled back, so he took profits.
  - **LM:** a strong down close got his attention.
  - **LOW:** stalled after disappointing earnings.
  - **ZION:** up over **100%**; he protected the profit.
- He prefers **weekly and monthly** trade triangles, and uses daily triangles or profit targets only to fine-tune exits. Clusters of alternating daily triangles show indecision.
- **Re-entry plan:** wait for price to move back above the 8-day MA, for the 8 to turn up, and for price to clear the new short-term resistance.

```mermaid
flowchart TD
    A["Open position with a good profit"] --> B{"Is the market pulling back?"}
    B -- No --> A
    B -- Yes --> C{"Which exit protects the profit?"}
    C -- "DMA trade" --> D["A couple of closes below the 8 day MA<br/>instead of waiting for a cross"]
    C -- "MarketClub trade" --> E["Stall, strong down close, or profit near 100 percent"]
    D --> F["Book profits, do not look for reasons"]
    E --> F
    F --> G["Wait for price back above the 8 day MA<br/>and above resistance before re-entering"]
```

---

## Round 3: MarketClub stocks and DMA ETFs (Lecture 88)

### Lecture 88: Round 3, Vid 1

- After sitting in cash since May, he opened **MarketClub trades on AAPL, GILD and GM on July 17, 2013**, about a week after the weekly triangle (July 8). He normally avoids entering more than about five days late. A few days later GILD was up about **62%** and AAPL was losing.
- **MarketClub scan routine:**
  1. Scan **monthly**, then **weekly**, trade triangles from about the last **3 days** (up to a week), with volume above about **1 million** (or 500,000).
  2. Sort by **trend score**, starting with the highest.
  3. Judge each chart in **2–3 seconds**: skip ugly, stagnant or "comeback" charts.
  4. Check the **option chain**: open interest of about 100+, and a narrow bid/ask spread.
- **Spread example:** AWK quoted 0.60 bid / 0.90 ask, a **50% spread**. You would start about 50% in the hole.
- Kept on a watch list: FLT (great chart but low OI or expensive options), SWK and HES ("maybe"). Six Flags and Mattel had bearish triangles on heavy volume.
- **"Oprah exit":** get out while things are still good, for example near +100%, or lock in about +30% if the profit starts to shrink.
- **DMA trades:** IWM, IYR and QQQ.
  - **QQQ** instead of SPY, to avoid overexposure because he already held SPY.
  - **IYR** (real estate): the 8 crossed above the 23, both above the 200, at a cheap price with room before resistance.
  - **IWM**: crossed back up after its pullback.
  - Summer volume is low until late August or September.
- **Option choices:** **IWM September 104 call**, slightly OTM for cost. For **IYR** he bought **two October contracts**, because December was too much time and cost. Position sizes were kept similar: IWM about $274, IYR about $262, QQQ about $286, against a 2% risk amount of about **$228**.
- **Management:** entered at optimal points, so he planned to wait for a **cross** or a large loss (about **50%**) rather than micromanage.

---

## Round 4: October entries through year end (Lectures 89–94)

### Lecture 89: Round 4, Vid 1. Market review, scan and narrowing down

- From **May to about October 2013** the S&P went essentially nowhere. Round 3 trades were closed as the market stalled: some a little early, and the last by the **August 14** cross on the S&P, with most losses near the 50% stop. He then sat out about **two months**.
- By late October the market was at **all-time highs**. He was **cautiously bullish** and kept **no more than about 10% of the account at risk** at one time.
- **DMA picks:** **IWM, SPY and QQQ**, all past resistance with the 8 and 23 pointing up. **DIA** was rejected because its 23-day MA was still pointing down and price was below resistance. He ignored the news from Washington and focused on price.
- **MarketClub scan:** weekly triangles from the past 3 days, volume above 500,000, preferring a **trend score of 100**. He reviewed 30–50 charts and shortlisted about 10.
- **Filtering by option chain:** ADP (weak OI), AMGN (too much risk), WHR and BIIB (options too expensive, e.g. $1,400), and JAZZ (no OI) were dropped. DD was dropped for going nowhere with back-to-back triangles. CVS was dropped because of a **red monthly** triangle.
- **Final MarketClub picks: TSCO, LMT and CLX.** Earnings had already passed for TSCO and LMT. CLX had earnings the next week, but its monthly triangle suggested big money was moving in.
- **Risk check:** account **$11,181**. Eight trades at about $200 = $1,600, or **14%** at risk. Seven trades = $1,400, about **12%**, "close enough to ten".

### Lecture 90: Round 4, Vid 2. Holding through chop, and the year-end stop

- Students said the market was hard to read and might turn at any time. His answer: **"trade what you see, not what you think we're going to see."** Expecting a turn can keep you on the sidelines through a good run. Give the strategy **at least a year** before judging it.
- A sideways market inside a **channel** is a valid reason to stay out until price breaks out.
- Because he had sat in cash for two months, he chose a **hard technical exit (a moving-average cross)** instead of closes below an MA, accepting that this could lose more.
- **Three exit types:** time, technical, profit. This time he used technical (or time).
- **Earnings:** no single rule. Options include waiting until after earnings, taking profits before earnings, or riding through if the position is small.
- **TSCO was down 56%**, past the 50% loss level, but he held it because he had chosen the cross exit, and it was only about **$260** (near his 2% rule). If every open trade went to zero, the account would be about **−3%** for the year.
- **ETF review:** IYR had not recovered above its 200-day MA since May. GLD was in a channel with its 200-day down. USO had gone nowhere for five years, which is bad for directional trades but good for covered calls.
- The model account was about **+13%**. His other accounts were up about 40% and 47%. He set **40% as a floor**: if the remaining trades lost, he would stop trading for the year to protect the gain.
- **Cash usage:** he usually keeps **90–95% of the account in cash** and trades only 5–10% at a time. Covered calls on USO added about **13–14%** on idle cash.
- He reset the model accounts each year ($12,000 and $48,000) to show students how smaller accounts grow.
- A MarketClub article by former floor trader Adam Hewison: take personal responsibility, treat trading as a business, don't let hope keep you in losers, **don't average down losing positions**, cut losers ("dead fish"), and add to winners.

### Lecture 91: Round 4, Vid 3. CLX nears +200%, and trading with house money

- About a week later: TSCO recovered from −56% to **−21%**, LMT rose from 43% to **71%**, and **CLX went from 73% to about 190%**. The account was up about **18%**.
- **Guard your emotions:** remember where trades were last week, so a later drop doesn't turn into hoping.
- **House-money plan:** once a trade is up **100% or more**, close it, take out the original investment, and re-enter using only profits. The new trade is "free". A more aggressive version reinvests profit plus original investment, but only when the account is well up.
- **Risk check:** if your account jumps on a big up day, you may have too many trades open. Check whether all open trades going to zero would exceed **10%** of the account.
- **IWM** had a bearish cross, but price kept rising (no downside follow-through), so he stayed in. QQQ fell for a week, but he held for the planned cross exit.
- DIA had moved above resistance, but he would not add it while fully loaded with risk, unless a free trade freed up risk.
- **30-day rule:** a student ignored it, held options with a ~300% gain into the last 30 days, and lost everything when the stock pulled back. Test such rules on paper.
- Watch the **bid/ask spread** and open interest. Candidates mentioned: ENR, BID, Yahoo, Walmart.
- **"Prepare for the worst, hope for the best."**

### Lecture 92: Round 4, Vid 4. Cashing out CLX and adding risk with profits

- He closed **CLX for a 260% gain, about $585 profit**. The account was up about **29%** (about 24% if remaining trades hit max loss).
- He split the ~$585 of profit into **two new trades: DIA (about $280–$300)** and **CLX again (about $280–$300)**. His original $225 in CLX was back in the account, so these were free trades.
- DIA had broken above resistance. That was late versus the cross, but not late if you waited for the breakout confirmation.
- IWM had a slight cross with no follow-through and was trading back up; QQQ and SPY recovered above resistance.

### Lecture 93: Round 4, Vid 5. Final live call

- **Success stories:** a student who cut a paper-account loss from 4.5% to 2% by trading less aggressively; another whose first real-money trades returned over 200% on a small amount. Options are like a **motorcycle**: powerful, so respect the power.
- Students learned why options need **at least two months** of time, and why trade sizes should be kept similar.
- Year in review: good May trades closed **May 24** for about $2,600 before the pullback; July–August trades lost money; he waited in cash; a later cross lacked follow-through; the October cross held.
- Account up about **30%**, despite starting in March and missing January–February.
- **Q: If the MAs cross while one is flat or pointing down, is it an entry?** Safest answer: follow the handout and **wait for another cross**. Flat MAs or MAs lying on top of each other mean the stock is stagnant.
- **Q: Do round-number resistance levels matter?** Not for his trading; he lets the market lead.
- **Q: Does "75–80% of stocks follow the market" include ETFs?** It applies to individual stocks. The general market means the S&P, Dow and Nasdaq together. There are always 5–10% outliers.
- **Exponential vs simple MAs:** EMAs react faster and give earlier signals but more whipsaws. He uses simple MAs for templates, and sometimes EMAs for early warnings of big market shifts.
- **Adjusting losing trades:** mechanically possible, but each adjustment increases emotional attachment, like trying to fix a bad relationship. It is usually easier to cut the loss.
- **Wide spreads:** a GOGO option quoted 1.05 bid / 1.65 ask, about a **57% spread**, so the trade had to gain about 57% just to break even. ETFs usually have spreads of only a few cents.
- He promised to update the training with put-side examples if a bear market comes.

### Lecture 94: Round 4, Vid 6. Final 2013 update

- The S&P and Dow broke below their **ascending trend lines**, then the **8 crossed below the 23**. The Nasdaq had not crossed yet. These were technical exit signals.
- **TSCO** went flat after entry and lost money to time decay. He closed it after more than a month.
- He went on a week-long trip **without closing trades or placing stop orders**, which he called a mistake. While he was away the market pulled back: **LMT fell from +300% to +174%**, and IWM went from profitable to −21%. **Lesson:** before being away from your computer, close trades or place stop orders.
- On **December 9** he closed everything:
  - **LMT** closed for about **$430 (187%)**. He did not re-enter because of a red weekly triangle.
  - **IWM** had another cross. This time he exited because the general market was also weak.
  - **SPY** had not crossed yet, but the 8 was stalling, and the **January options were close to the 30-day rule**, so he booked profits.
- He **rolled** SPY, QQQ, IWM and DIA into February options and CLX into April.
- **Re-entry sizing after a loss:** DIA had lost about $80 of its ~$280, so he re-entered with only **$171**. IWM re-entered with **$194** after losing $35. SPY and QQQ had been profitable, so their re-entries were effectively free trades. He did not top positions back up to full size after a loss.
- The second CLX trade made about **$275**.
- The account was **up 36%** before the last batch, which gave back about 4%. The year ended **up 32%**, in all cash for the holidays. In December he steps away from trading for continuing education.

```mermaid
flowchart TD
    A["CLX up about 190 to 260 percent"] --> B["Close CLX and bank about 585 dollars profit"]
    B --> C["Original 225 dollars returns to the account"]
    B --> D["Split about 585 dollars of profit"]
    D --> E["New DIA trade<br/>about 280 to 300 dollars"]
    D --> F["Re-enter CLX<br/>about 280 to 300 dollars"]
    E --> G["Free trades: losses come only from profit"]
    F --> G
    G --> H["Later re-entries after losses<br/>reduce size by the amount lost"]
```

---

## Key lessons from Section 11

| Lesson | How Travis applied it |
| --- | --- |
| Keep dollar sizes equal across trades | Chose strikes and contract counts to land near $200–$500 per trade |
| Late entry means smaller size | ~$170–$300 per trade instead of $500, exiting on a cross |
| Small size allows a looser exit | Wait for the 8/23 cross and follow-through instead of a 50% stop |
| Larger size needs a tighter exit | ~50% stop or two closes below the 8-day MA |
| Total open risk at or below ~10% | Counted worst-case loss if all open trades went to zero |
| Cash is a position | Sat out April, and August to October |
| Protect profits | Exited on closes below the 8 after giving back 40% of profit |
| Trade with house money | Used CLX profit for new trades |
| Don't increase risk after a loss | Re-entered with the original risk minus the loss |
| Reasons don't matter, only results do | Ignored news stories and traded price action |
| Before travel | Close trades or place stop orders |

## Section 11 self-check

- [ ] Explain why Travis keeps the dollar size of every trade about the same
- [ ] Describe how he enters late while limiting risk
- [ ] Explain when he uses a cross exit versus a 50% stop or closes below the 8-day MA
- [ ] Explain follow-through after a moving-average cross
- [ ] Walk through the MarketClub scan and filtering process
- [ ] Explain the house-money approach after a 100%+ gain
- [ ] State the final 2013 result of the model portfolio
