# Green Sands Revival: Earn the Purchase, Stop Buying It

**Final report v3 · 11 December 2026 · Business Case Competition, preliminary round**

*How to read this report.* Each section opens with its conclusion in bold, then shows the evidence behind it. The main text carries only the figures that move the argument; the full calculations sit in the appendices, and every Python script and data set behind them is published on the team's documentation site, [ABCD scripts and data](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/). Where a figure first appears, the prose says where it comes from: *the case* (TPI's own information, which we treat as the single source of truth for company, channel and region), *public data* (online sources listed in the [evidence register](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-evidence) with access dates; ABCD, 2026k), or *our assumption* (stated with its rationale). We did not run a field survey; every external figure was collected online and processed in Python (Python Software Foundation, 2025). Citations follow APA 7th edition. The team's own Python scripts, data sets and working papers are cited under the team name, ABCD, with letter suffixes (2026a to 2026v), and listed in the Bibliography with the software used to build them. Each script and data set reference links to its own section of the documentation site, where the full source code, the column list and the rows can be read.

---

## EXECUTIVE SUMMARY

**Situation.** Green Sands has been on Indonesian shelves since the 1980s. It is a two-flavour soda with a hint of malt, halal-certified since 2025, and still profitable. For eight to ten years, though, nobody has given shoppers a reason to choose it. The only activity left is consumer promotion in minimarkets and supermarkets (Green Sands Business Case Competition Committee [GS BCC], 2026a).

**Complication.** That promotion has become the problem. TPI tells us gross profit has fallen by a quarter, and that price-cut promotions, used to hold volume without any demand creation, are the main cause (GS BCC, 2026b). Our scan of retailer catalogues explains why (ABCD, 2026e). Green Sands discounts more deeply than the category leader, and most of its deals are multi-buys. Yet it is not overpriced against other cans: the gap shoppers see is the gap between a can and a plastic bottle, and TPI has ruled out plastic for good. Discounting cannot close a gap that comes from the pack, and every discounted can gives up most of its profit, because the can and the sugar take most of what TPI receives. Two regulatory changes are coming on top of this: a sugar excise targeted for the second half of 2027 (Fadilah, 2026), and mandatory nutri-level labels from mid-2028 (Badan Pengawas Obat dan Makanan [BPOM], 2026). Green Sands currently reads grade C (ABCD, 2026m).

**Question.** How can Green Sands rebuild demand among younger consumers, and grow profitably, when it cannot change its pack, cannot launch a new SKU, and has to invest out of a modest budget?

**Answer.** Give Green Sands a moment to own and make it easy to buy cold at that moment, paying for it with the margin that deep discounting now gives away. In practice that means five moves:

1. Position Green Sands as *the cold, two-flavour soda for an informal snack meetup* among adults aged 18 to 24 who already drink soda.
2. Pull promotion depth back toward the category norm and replace multi-buys with a clear single-can offer.
3. Put the cold 250 ml can next to the snack decision in stores that already list it.
4. Reformulate the existing SKUs below the nutri-level threshold, keeping the malt and the halal status.
5. Simplify the brand identity in the same print run as the new label.

The Rp3 billion budget funds a one-catchment pilot that pays back if it adds roughly 3 to 4 percent to Green Sands' volume. The Rp30 billion budget is treated as a ceiling, released in three gated phases only when the pilot's results replicate. The promotion reset alone could be worth more each year than the whole pilot costs, which is what makes this growth plan protect profit rather than consume it.

---

## CHAPTER 1
## COMPANY BACKGROUND AND CASE INTRODUCTION

**Green Sands is a heritage brand with a real product difference and a profitable base. What it lacks is a reason for younger shoppers to pick it up.**

Green Sands belongs to PT Tirta Prima Indonesia (TPI), the non-alcoholic arm of PT Multi Bintang Indonesia, whose core business is beer. The brand's history explains both its strengths and its baggage. It started in the 1980s as a *shandy*, a beer-and-lemonade mix of around 2 to 3 percent alcohol. It then became a pure soft drink and has carried no alcohol for about twenty years. In 2025 it earned MUI halal certification, made in a facility separate from MBI's breweries. The product itself is unusual in its category: where most citrus sodas lead with a single lime or lemon note, Green Sands pairs two fruits (Lime & Apple, Lemon & Grape) and adds a hint of malt. It is sold in three cans, Lime Apple in 330 ml and 250 ml and Lemon Grape in 250 ml, and the case tells us the three sell in similar volumes at broadly similar prices (GS BCC, 2026a).

The brand went quiet for strategic reasons, not because it failed. MBI chose to concentrate on alcohol. Green Sands, unlike Bintang Zero or Heineken 0.0, carries no master-brand name, so investing in it does nothing for the beer portfolio. A 2017 rejuvenation built on doodle artwork was stopped after a leadership change around 2019. The new leadership now sees potential and wants the brand reactivated. In the meantime it has drifted: awareness and consideration are low, it is hard to find in parts of traditional trade, and the only remaining activity is the promotion calendar in modern retail.

The case also fixes the boundaries of any answer. Green Sands holds an estimated 2 to 3 percent share against a leader at 25 to 30 percent. Its gross margin sits between 25 and 40 percent, but gross profit has fallen by a quarter in absolute terms. Around 60 percent of volume moves through modern trade, 38 percent through traditional trade and 2 percent through on-trade. The plant runs at only 30 percent of capacity, and all materials are sourced locally. Three things cannot change: the name, the malt hint and the halal status. Two options are ruled out as the main answer: plastic (PET) packaging, which conflicts with the group's sustainability commitment, and a new Zero Sugar SKU in minimarkets, whose listing fees can reach billions of rupiah and which can be delisted after three weak months. The budget is either Rp3 billion or Rp30 billion, starting in 2027 (GS BCC, 2026a, 2026b).

TPI does not disclose its sales or its cost per can. Every economic figure in this report is therefore built from the ratios the case does give (share, margin, the gross-profit decline) combined with public market data, with the formula shown and every input registered (ABCD, 2026p). Those figures are hurdles that tell TPI what a plan must achieve to pay back. They are not forecasts of what it will achieve.

This frames the central question of the report: how to grow a profitable but fading brand when the obvious levers (a cheaper pack, a new low-sugar line, a big campaign) are either off the table or unaffordable. Chapter 2 starts by finding out what is actually eroding profit.

---

## CHAPTER 2
## PROBLEM AND SITUATION ANALYSIS

### 1. Problem Analysis

**Green Sands' profit is falling because the brand buys its volume with discounts instead of earning it with demand, and the can format and the coming sugar rules will make that habit more expensive every year.**

The symptom is clear from the case: gross profit is down a quarter, and awareness and consideration are low. The case also names the immediate cause, price-cut promotion used to hold sales while nothing builds demand. Our analysis traces that cause one level deeper, to four connected mechanisms.

The first is that **the brand is paying for volume**. In the retailer catalogues we scraped (ABCD, 2026e; hemat.id, n.d.-b), Green Sands appears on promotion about as often per SKU as Sprite, a brand with national advertising behind it. Its discounts are also deeper, and most of its deals are multi-buys. A brand with no advertising is promoting at the intensity of a category leader, and that is where the margin goes.

The second is that **a can is competing at a plastic-bottle price point**. A 250 ml Green Sands can sells for roughly the same rupiah as a 390 ml bottle of Sprite, so shoppers pay a similar amount for about a third less drink. That gap comes from the pack, and the no-PET commitment means it is permanent.

The third is that **there is no reason to choose**. After a decade without a campaign, Green Sands has no clear occasion or message. Its green and yellow lime codes are shared with Nipis Madu and Sprite (ABCD, 2026b; Tan, 2025). When nothing distinguishes a product at the shelf, price becomes the only argument left, which feeds the first mechanism.

The fourth is **thin availability where snacks are bought**. Small neighbourhood grocers are the leading channel for carbonates nationally (Euromonitor International, 2025), yet the case reports that Green Sands is hard to find in parts of traditional trade.

Two regulatory changes then **raise the cost of standing still**. Sugar excise is targeted for the second half of 2027, and nutri-level labels become mandatory for existing products in June 2028 (ABCD, 2026q; BPOM, 2026). Green Sands currently reads grade C on both.

Put together, the problem statement is this: *Green Sands is buying volume with discounts that the can format makes expensive, has no reason to choose that would let it stop, and faces sugar costs that will tighten the squeeze.* A credible answer therefore has to do three things at once: create a reason to choose that is not price, win back margin from promotion, and neutralize the regulatory cost, all within the no-PET, no-new-SKU frame. The next section asks where that reason to choose could come from.

### 2. Sustainable Consumer Demand Analysis

#### 2.1 Consumer Preference Analysis

**The opportunity is not to convert tea and coffee drinkers, but to win a specific moment among people who already drink soda: the informal snack meetup.**

The first thing the consumer data tells us is to stay realistic about who to target. A Jakpat panel from April 2026 found that only about three in ten Gen Z respondents had drunk soda in the previous six months, against roughly two in three for tea and coffee (GoodStats, n.d.; Jakpat, 2026). Soda is a minority habit among young adults, and a revived brand with a modest budget will not reverse that. The sensible target is the young adult who *already* buys soda, and the task is to win a specific choice from them.

Taste has to stay central for that audience. The national health survey (SKI 2023) shows that most Indonesians aged 20 to 24 drink sweet beverages at least weekly, and over four in ten do so daily (Badan Kebijakan Pembangunan Kesehatan [BKPK], 2023). Lower sugar, which regulation will soon require, therefore has to be invisible on the palate. It cannot become the reason to buy.

The category itself is not growing, so any growth has to come from share and occasions. Industry figures reported by ASRIM show non-water drinks shrinking by about a tenth in 2025 (CNBC Indonesia, 2026). Within that decline, however, Euromonitor describes local flavours winning: Nipis Madu, a lime-and-honey soda from Mayora, gained share as a cheaper alternative to Sprite (Euromonitor International, 2025; Tan, 2025), and Coca-Cola responded in June 2026 with Sprite Nipis Mint (Risma, 2026; Tan, 2026). The lesson for Green Sands cuts both ways. A distinct flavour story can move share, but the market leader will defend, and it has already claimed the "cooling down in the heat" message.

That leaves Green Sands with a natural opening. Its point of difference is two fruit flavours with a hint of malt, its heritage line was *Nongkrong Makin Seru* ("hanging out gets more fun"), and its format is a cold single-serve can. All three point toward the moment when friends grab snacks together after class or work. We scored the candidate occasions on four criteria (Exhibit 1). The scores are our judgment, applied to the evidence above.

**Exhibit 1. The snack meetup is the only occasion that scores high on every test**

| Occasion | Fits the two-flavour product | Distinct from Sprite and Nipis Madu | Can be activated with existing cans and listings | Has brand heritage | Verdict |
|---|:---:|:---:|:---:|:---:|---|
| **Informal snack meetup** | High | High | High | High | **Lead** |
| Solo snack or lunch | Medium | Medium | High | Low | Test as comparator |
| Nightlife, mixer, nostalgia | Medium | Medium | Low | Medium (but alcohol cues) | Deprioritize |
| Heat relief | Low | Low | High | Low | Do not lead |

*Source: our assessment (assumption, medium confidence on fit, low on demand size), drawing on Jakpat (2026), BKPK (2023), Euromonitor International (2025) and ABCD (2026b).*

One more signal confirms how far the brand has faded. Seven public review pages yielded no usable consumer reviews, and the only indexed social posts mentioned either noticing the halal logo for the first time or remembering the old alcoholic version (ABCD, 2026h, 2026i, 2026o). There is no brand sentiment to protect, and no measure of it to track progress against. The pilot will have to create that baseline.

The priority consumer is therefore **adults aged 18 to 24, students and young workers, who already buy single-serve soda with snacks**. Minors are excluded from targeting. Ages 25 to 29 become an extension only if the pilot works. Knowing who and when, the next question is how these consumers actually buy.

#### 2.2 Consumer Purchase & Consumption Analysis

**At the shelf, shoppers compare price per pack, not per millilitre. Green Sands already sits at the right single-serve price point; the barrier is that its deals force a multi-can commitment on a first purchase.**

Exhibit 2 shows what a shopper sees in the single-serve chiller. The 250 ml Green Sands cans sell at the same "four-thousand-rupiah" point as a 390 ml Sprite, and the 330 ml can matches the price of other 330 ml cans. Per pack, Green Sands does not look expensive. Per millilitre it does, but shoppers rarely calculate that at the shelf.

**Exhibit 2. Per pack, Green Sands sits at the single-serve price point; per ml, the can costs more**

| What the shopper picks up | Typical price | Price per 100 ml |
|---|---:|---:|
| Green Sands Lime Apple, 250 ml can | Rp4,398 | Rp1,759 |
| Sprite, 390 ml bottle | Rp4,425 | Rp1,135 |
| Green Sands Lime Apple, 330 ml can | Rp6,287 | Rp1,905 |
| Sprite or Fanta, 330 ml can | Rp6,200 | Rp1,879 |

*Source: hemat.id (n.d.-a, n.d.-b), three-month average of recorded modern-trade prices (mostly promotional), scraped on 10 December 2026 and processed by ABCD (2026t, 2026c) into ABCD (2026e). Full list in Appendix C.*

The real friction lies in how Green Sands is sold, not in its price. Most of its promotions are "buy two, get one" or similar multi-buys. For a shopper who already knows the brand, that is a good deal. For someone who has never tried it, it is a commitment to two or three cans of an unfamiliar drink. A clear single-can price is the better tool for winning a first purchase, though this is our assumption and the pilot will test it.

Where the can is bought matters as much as how it is priced. The case tells us that 60 percent of Green Sands moves through modern trade (GS BCC, 2026a), while public category data shows small local grocers as the leading channel for carbonates nationally (Euromonitor International, 2025). Green Sands is under-represented exactly where snacks are bought close to home.

There is also a signal that the brand can carry a premium in the right setting. In 93 indexed delivery menus, Green Sands is listed above Sprite in most outlets that carry both, by about a third at the median (ABCD, 2026n, 2026s; MenuKuliner, n.d.). Restaurants pair it with food, which supports the snack occasion. On-trade is only 2 percent of volume, though, so it is a place to prove the pairing, not a volume engine.

What the public data cannot show is repeat purchase or frequency. No source reports either for Green Sands, so the pilot must measure both from the start.

The consumer picture therefore points to a moment (the snack meetup), a format (the cold single can) and a missing piece (a way to try it without buying three). The financial analysis that follows asks whether Green Sands can afford to pursue that moment, and where the money should come from.

### 3. Financial Performance and Growth Analysis

#### 3.1 Revenue Generation and Sales Profitability

##### 3.1.1 Pricing and Promotion Analysis

###### 3.1.1.1 Competitive Pricing Analysis

**Green Sands is not overpriced against other cans. Its whole premium comes from the can format, so cutting price to chase plastic bottles is a race it cannot win.**

Our first reading of retail prices suggested a large problem. On Klik Indomaret, a 250 ml Green Sands can costs about twice as much per 100 ml as a 390 ml bottle of Sprite, Coca-Cola or Fanta (ABCD, 2026j). That comparison is accurate, but it mixes two different effects: the brand, and the pack. A fair comparison has to separate them, because only one of the two is something TPI can change.

We split the gap in two steps. First, how much more does *any* can cost per millilitre than a plastic bottle? Then, within cans, how does Green Sands compare with Coca-Cola's own cans? Exhibit 3 shows the result.

**Exhibit 3. The price premium is the pack, not the brand**

| | Green Sands 250 ml | Green Sands 330 ml |
|---|---:|---:|
| Premium vs Coca-Cola-system plastic bottles (per 100 ml) | +61% | +75% |
| … of which: any can vs a plastic bottle | +69% | +69% |
| … of which: Green Sands vs Coca-Cola-system cans | **−5%** | **+3%** |

*Source: ABCD (2026r), calculated from hemat.id (n.d.-b) observed prices captured on 10 December 2026. The two effects multiply: 1.69 × 0.95 ≈ 1.61. Detail in Appendix C.*

Among cans, Green Sands is priced at parity, or even slightly below. Almost the entire premium is the price of being in a can, and the case rules out the only way to remove it. This changes the pricing question entirely. Matching a plastic bottle per millilitre would require cutting the 250 ml price by almost two-fifths, which, as §3.2.1 shows, would take it below what the can and its sugar cost. Green Sands has to win on reasons a can is worth choosing (cold, single-serve, two flavours) rather than on litres per rupiah.

The portfolio's own price ladder points the same way. The case reports similar prices across the three SKUs. Our data shows the 330 ml can is neither clearly better value nor clearly worse: one retailer prices it a little cheaper per millilitre than the 250 ml, while the multi-chain average puts it slightly dearer. With no size offering a real value advantage and all three selling similar volumes, there is no hero SKU to protect and no weak SKU to cut. The 250 ml is the price-point can and the 330 ml the "more drink" can, and both stay.

If the price itself is not out of line, the question becomes how that price is being given away at the shelf.

###### 3.1.1.2 Promotion Analysis

**Promotion has become a margin transfer rather than a demand tool: Green Sands discounts deeper and more often in multi-buys than the market leader, and each discounted can would need well over double the volume just to earn back its lost profit.**

The scraped promotion records show how differently Green Sands uses discounts (Exhibit 4). It promotes about as often per SKU as Sprite, but cuts deeper, and nearly three-quarters of its deals are multi-buys, where Coca-Cola's brands rely on them only about one time in ten. The only brand with a similar pattern is Bintang, from the same parent company, which suggests the multi-buy habit may come from how the group trades with retailers rather than from a deliberate Green Sands choice.

**Exhibit 4. Green Sands promotes like a market leader, but deeper and in multi-buys**

| Brand | Promotions per SKU | Share that are multi-buy | Typical discount |
|---|---:|---:|---:|
| **Green Sands** | 21.5 | **72%** | **33%** |
| Sprite | 20.3 | 5% | 25% |
| Coca-Cola | 35.9 | 10% | 26% |
| Fanta | 15.5 | 9% | 27% |

*Source: ABCD (2026e), 925 promotion records scraped from hemat.id (n.d.-b) in December 2026. These are counts of promotions, not shares of sales.*

The arithmetic of the typical deal explains the depth. "Buy two, get one free" gives away one can in three, which is exactly the 33 percent median discount we observed (Appendix A works through it). The team's earlier observation of Rp6,900 cans selling at an effective Rp4,600 is correct. On a like-for-like basis, though, that deal pushes Green Sands slightly *below* other cans while still leaving it well above plastic bottles. It hands margin to shoppers who were already willing to buy a can, and it barely moves the shopper comparing against a bottle.

What does each discounted can cost TPI? TPI does not share its costs, so we back-solved a unit cost from the case margin and tested two cases. In the case most favourable to promotion, where the case margin is earned at today's typical promoted price and TPI funds the whole discount, a promoted can earns well under half the gross profit of a can sold at the regular price. To break even, the promotion would have to more than double volume (+140 percent at a 30 percent margin). If retailers fund half the discount, the required lift falls to about 40 percent. If instead the margin is earned at the regular price, a fully funded promoted can earns close to nothing. Either way, deep multi-buys are unlikely to pay for themselves, which matches TPI's own diagnosis of what has eroded gross profit (GS BCC, 2026b).

This also means the cheapest profit lever is already in TPI's hands. Exhibit 5 shows what happens if the discount is pulled back from 33 percent to the 25 to 27 percent that Coca-Cola's brands use.

**Exhibit 5. Pulling discounts back to the category norm earns more per can, and stays profitable unless volume falls sharply**

| Discount depth | Promoted price | Extra gross profit per can | Volume TPI could lose before profit falls | Annual value if volume holds |
|---|---:|---:|---:|---:|
| 27% (Coca-Cola system norm) | Rp4,562 | +Rp114 | 11% | up to Rp10.4bn |
| 25% | Rp4,688 | +Rp202 | 18% | up to Rp18.4bn |

*Source: ABCD (2026r); 30% margin, most-favourable cost case. The annual value assumes all volume sells at the typical observed price, so it is an upper bound; even if only a third of volume is on promotion, the gain is Rp3.5 to 6.1 billion a year. Detail in Appendix D.*

The size of this matters for the whole plan. Even the conservative version of the reset is worth more each year than the entire Rp3 billion pilot. The reset is not risk-free: if shoppers buy more than 11 to 18 percent fewer cans, it stops paying, and nobody yet knows Green Sands' price sensitivity. That is why the pilot will test the reset first, one variable at a time, before rolling it out.

So the promotion budget should fund demand creation instead of discounts. Before deciding where to spend it, we need to know how big the business is and which channels to prioritize.

##### 3.1.2 Sales and Market Prioritization Analysis

**Green Sands is a business of roughly 90 million cans a year earning around Rp85 billion in gross profit. That is large enough to justify investment but small enough that it must win specific places rather than buy national reach.**

The case gives share but not volume, so we sized the business from the outside in. MarketLine (2025) puts Indonesian retail carbonated soft drinks at about 912 million litres in 2024. Applying the case's 2 to 3 percent share gives Green Sands roughly 23 million litres a year at the midpoint, or about 91 million cans in 250 ml equivalents. Because the case says the three SKUs sell similar volumes, each accounts for about a third.

To turn that volume into profit we need a price and a margin. We take the typical observed shelf price, Rp4,400, remove VAT (Kementerian Keuangan Republik Indonesia, 2024) and a retailer margin benchmarked on Alfamart's published accounts (Indo Premier Sekuritas, n.d.), and apply the case's central 30 percent margin. That puts Green Sands' annual gross profit at roughly **Rp85 billion**, within a range of about Rp56 to 135 billion across the share and margin the case allows. Since the case says gross profit has fallen by a quarter, the brand was earning around Rp113 billion before, so about **Rp28 billion a year has already been lost** (ABCD, 2026p, 2026r). These are order-of-magnitude figures, deliberately conservative: using the lower observed price makes every payback hurdle in this report harder to clear, not easier.

The channel picture follows from the consumer analysis. Modern trade carries 60 percent of volume through existing listings, so activity there costs no new listing fees. It is also where the promotion money leaks and where retailer data can measure results, which makes it the place to lead. Traditional trade carries 38 percent and is where snack purchases happen close to home, but TPI's route economics there are unknown and we have no shelf prices, so expansion should follow serviced routes near pilot stores and be tested before it is scaled. On-trade is only 2 percent of volume. Its role is to prove the food pairing (restaurants already price Green Sands above Sprite) and to generate content, not to drive volume.

The case gives no regional data, so geography is our assumption, at low confidence. We shortlist **Jakarta and Bandung** as candidate pilot catchments because both appear in the menu data and both have public media rate cards. TPI should make the final choice from its own SKU sales, outlet coverage and distributor costs.

Knowing the size of the prize, the remaining question is cost: what each can really costs to make, and what any marketing spend has to earn back.

#### 3.2 Cost and Investment Efficiency

##### 3.2.1 Packaging and Production Cost Analysis

**The can sets a hard floor under Green Sands' price. At today's promoted price the can and its sugar absorb most of what TPI receives, so deeper discounting is not an option and reformulation protects profit as much as it meets regulation.**

TPI's commitment not to use PET makes the aluminium can a fixed part of the business. Green Sands is registered with BPOM as a carbonated drink in cans. A standard two-piece can has a drawn-and-ironed aluminium body and a separate lid, both coated inside and out (Appendix B). TPI's exact can specification is not public, so we rely on industry references.

To price the can, we went back to the market study the team cited. Its current edition puts a standard 330 ml can at **USD 0.08 to 0.12**, with aluminium coil making up 55 to 60 percent of the cost (IndexBox, 2026); the earlier draft carried slightly higher figures. At Bank Indonesia's (2026) 9 December exchange rate that is about **Rp1,470 to 2,210 per can**. We then checked it from the bottom up. A 330 ml can weighs about 13 grams (International Aluminium Institute [IAI], n.d.), and at the London Metal Exchange price on the same day (Westmetall, n.d.) the metal alone is worth around Rp710. The market study's range therefore implies the finished coil costs 20 to 80 percent more than raw aluminium, which is plausible once rolling, coating and regional premiums are added. The lower half of the range is the likelier cost for a local supplier (our assumption, medium confidence).

The real question is how much of TPI's revenue the can consumes, and Exhibit 6 traces one 250 ml can from the shelf to TPI. Starting from the shopper's price, VAT and the retailer's margin come off first, leaving TPI's net receipt. The can and the sugar inside it come out of that. We priced the sugar at Bapanas' national retail average (Journal Arta, 2026), an upper bound for an industrial buyer.

**Exhibit 6. At the promoted price, the can and sugar alone take most of what TPI receives**

| Per 250 ml can | At regular price | At typical promoted price |
|---|---:|---:|
| Shopper pays | Rp6,250 | Rp4,400 |
| TPI receives after VAT and retailer margin | Rp4,392 | Rp3,092 |
| Can + sugar, as share of what TPI receives | 43–59% | **61–84%** |
| Left for everything else at a 30% margin (mid-range can) | about Rp830 | **about −Rp80** |

*Source: ABCD (2026r). Can cost from IndexBox (2026) at the Bank Indonesia (2026) JISDOR rate; sugar 21 g per can at the Bapanas retail price of 8 December 2026 (Journal Arta, 2026); retailer margin from Alfamart's FY2025 accounts (Indo Premier Sekuritas, n.d.). Detail in Appendix D.*

This is the engineering core of the case. At the regular price there is room left for the liquid, carbonation, labour, the plant and distribution. At the promoted price, with a mid-range can cost and a 30 percent margin, there is nothing left. Two explanations are possible: either TPI's real can cost is near the bottom of the range, or promoted cans earn far less than the headline margin suggests. Both point to the same conclusion. Green Sands cannot discount its way to growth, and there is no room for the deeper cuts that matching plastic bottles would require.

The can's own cost risk is real but manageable. If aluminium coil rose 10 percent, the can would cost about 6 percent more; if only the raw-metal share moved, about 4 percent. Between late October and early December 2026, aluminium moved within about 8 percent either side of its midpoint, worth roughly Rp55 per can either way. That is better handled with a price pass-through clause in the supply contract than with a change of pack. The same market study (IndexBox, 2026) notes that shipping empty cans from Java to the outer islands adds 10 to 15 percent to their cost, another reason to keep the 2027 programme on Java.

Production, by contrast, is a hidden asset. The case tells us the plant runs at only 30 percent of capacity (GS BCC, 2026b). Its fixed cost is spread across too few cans, so every additional can earns more than the gross margin suggests, and the growth this plan targets needs no new equipment. The packaging levers that respect the no-PET rule are therefore about doing things once and buying better:

- Combine the new nutri-level label and the simplified brand artwork into **one print change** per SKU, and run down old stock first so nothing is written off twice.
- Contract cans on the cost of a thousand usable cans, including scrap and delivery, with an aluminium pass-through clause.
- Defer lightweighting until filling, sealing and shelf-life tests pass.

The can also gives Green Sands a sustainability argument, which is best used as support rather than as a headline. The International Aluminium Institute reports that about seven in ten aluminium cans are recycled worldwide and a third go back into new cans, against well under a tenth of PET bottles returning as bottles (IAI, 2025). These are global figures, and aluminium is energy-intensive to produce, so the claim supports the choice of a can. It does not justify a price premium on its own.

Sugar is where cost and regulation meet. Online labels put Lime Apple at roughly 8 to 10 grams of sugar per 100 ml (ABCD, 2026g, 2026m; NutriNusa, 2026; Open Food Facts, n.d.), above BPOM's (2026) 6-gram threshold for grade B. Reaching it means cutting sugar by about a third. If the 2027 excise follows any of the rates proposed so far and TPI absorbs it, the charge on today's volume would be **Rp14 billion to Rp57 billion a year**, between a sixth and two-thirds of gross profit (ABCD, 2026u, 2026v; Fadilah, 2026; Sofyandari, 2024). Every one of those scenarios is larger than the Rp3 billion pilot. Reformulating the existing SKUs, rather than launching a new one, is therefore a profit-protection project first and a compliance project second. It even recovers a little cost along the way: the sugar removed is worth roughly Rp116 per can.

With the cost floor established, the last financial question is what any marketing investment must earn to be worth making.

##### 3.2.2 Marketing Budget and Investment Efficiency Analysis

**Rp3 billion pays back if it lifts Green Sands' volume by about 3 to 4 percent, a realistic target for a brand silent for a decade. Rp30 billion needs about a third more volume, which is why it should be a gated ceiling and not a spending plan.**

The logic of payback is simple. Each extra can sold contributes its margin on TPI's net receipt, about Rp930 in the central case, and the budget is recovered once enough extra cans have been sold. Exhibit 7 shows the hurdle for each budget.

**Exhibit 7. The pilot's hurdle is modest; the full budget's is not**

| | Rp3bn pilot | Rp30bn ceiling |
|---|---:|---:|
| Extra cans needed in a year (30% margin) | 3.2 million | 32.3 million |
| Uplift on Green Sands' own volume | **+3.5%** (2.7–4.3%) | **+35%** (27–43%) |
| Compared with gross profit already lost (about Rp28bn a year) | about a tenth | about one full year |

*Source: ABCD (2026p, 2026r); ranges cover the case's 25–40% margin (GS BCC, 2026b). Detail in Appendix F.*

A national hurdle can hide a local problem, however. The pilot runs in one catchment, so we asked how many extra cans *each outlet* would need to sell. Spread across 300 outlets, the pilot would need about 30 extra cans per store per day to pay back within a year, which is unrealistic. Across 1,000 outlets the figure falls to about 9, and across 3,000 outlets to about 3. The implication shapes the whole plan. The pilot cannot pay for itself inside its own catchment. Its purpose is to *measure* how many extra cans an outlet sells, so TPI can work out whether rolling out to enough stores would pay back. For the full Rp30 billion, that means reaching on the order of ten thousand outlets at seven to nine extra cans a day each, unless the promotion reset carries part of the cost.

The budget is therefore built as a ladder rather than a lump. We designed one catchment's worth of activity and expressed every larger figure as multiples of it. Some costs are shared across a phase: creative, measurement and product and label work come to about Rp1.05 billion per phase. The rest repeat for each catchment: cold placement, local media, trial and contingency come to about Rp1.95 billion. The Rp30 billion then unfolds in three phases (Exhibit 8), each released only when the previous one passes its gate.

**Exhibit 8. Rp30 billion is a ceiling released in three gated steps**

| Phase | What it funds | Ceiling |
|---|---|---:|
| 1. Prove | One catchment, with matched control stores | Rp3.0bn |
| 2. Replicate | Three more catchments, to test whether results travel | Rp6.9bn |
| 3. Scale | Nine more catchments, only if replication succeeds | Rp18.6bn |
| Reserve | Held by Finance, unallocated | Rp1.5bn |

*Source: our budget design (assumption; ABCD, 2026p). Activity split and formulas in Appendix E.*

To check that the pilot budget buys something real, we priced each line from public rate cards and listings (ABCD, 2026a, 2026f; sources itemized in Appendix E). Rp3 billion buys roughly 144 chillers, 40 micro-influencer videos, nearly 8 million digital impressions, 240 days of in-store sampling staff, 60,000 sample cans and subsidies for 125,000 single-can purchases, plus surveys, retail data, lab tests and the BPOM change fees. About three-quarters of the budget is priced this way. The rest (agency fees, taste panels and trial production runs) should be released only against a named quote. One finding stands out: the laboratory tests and BPOM fees for reformulation total only about Rp21 million (BPOM, n.d.; Balai Besar Standardisasi dan Pelayanan Jasa Industri Agro, 2022; Laboratorium Kesehatan Daerah Provinsi Jawa Timur, n.d.), so the real cost of reformulation is taste development and trial production, not paperwork.

With the diagnosis complete, the evidence points to a clear set of moves, which Chapter 3 lays out.

---

## CHAPTER 3
## SOLUTION

**Earn the purchase with a reason to choose and a cold can at the right moment, and pay for it by giving away less margin at the shelf.**

Chapter 2 identified four mechanisms behind the decline and one approaching cost: discounting that buys volume, a can competing at a bottle price point, no reason to choose, thin availability where snacks are bought, and the sugar excise. The solution answers each of them with one move, and every move stays inside the case's limits: no PET, no new SKU, and the name, malt and halal status unchanged.

**Exhibit 9. Five moves, each tied to a finding**

| Move | Answers | How it protects profit |
|---|---|---|
| **1. Own the snack meetup** | No reason to choose | Builds full-price demand instead of discounted volume |
| **2. Reset promotion** | Discounting that buys volume | Adds Rp114 to 202 of gross profit per promoted can |
| **3. Make it cold where snacks are bought** | Thin availability | Uses existing listings (no new fees); chillers last for years |
| **4. Reformulate the existing SKUs** | Sugar excise and nutri-level | Avoids a Rp14 to 57bn excise exposure if the threshold follows BPOM |
| **5. Simplify the identity** | Shared category colour codes | One print change instead of two |

**Move 1: Own the snack meetup.** Green Sands becomes the soda friends pick up with their snacks after class or work. Our working line is *"Soda dua rasa buah untuk teman ngemil dan nongkrong"* (two-fruit soda for snacking and hanging out with friends). Shoppers get three reasons to believe it:

- the two named flavour pairs, which no single-citrus competitor can claim;
- the cold single-serve can, which suits a shared moment;
- verified halal status, which quietly removes a doubt left by the brand's history.

The malt hint stays in the product, as the case requires (GS BCC, 2026b), but is not the headline, and neither is the brand's alcohol past or any health claim. The old line, *Nongkrong Makin Seru*, should be tested against the new one at the same price and placement, and TPI keeps whichever sells more extra cans at equal or better profit.

**Move 2: Reset promotion.** Since the price gap comes from the can and cannot be closed, Green Sands should stop trying to discount its way across it. The pilot first pulls discount depth back toward the 25 to 27 percent norm, then replaces multi-buys with a clear single-can price of around Rp4,560 to Rp4,690. That price is close to today's promoted level for a single can but no longer requires buying three. The rule for keeping any offer is that it must earn more extra profit, across all three SKUs and after any stock-up dip, than it costs. In restaurants and cafés, Green Sands can hold a price above mainstream soda and below Bintang Zero, as the menu data already shows (ABCD, 2026n).

**Move 3: Make it cold where snacks are bought.** The pilot starts in stores that already list Green Sands, placing the cold 250 ml can beside the snack decision with simple chiller and shelf materials. Chillers then go into traditional-trade outlets on serviced routes near the pilot stores, but only where reorders justify them. A handful of food partners prove the pairing and generate content for social media.

**Move 4: Reformulate what already exists.** Instead of a Zero Sugar SKU that would pay listing fees and risk delisting, TPI lowers the sugar in the cans it already sells:

1. Start with Lime Apple 250 ml, cutting sugar alone toward 6 grams per 100 ml, with 5 grams as a stretch target that would also meet the Ministry of Health's stricter scale (Kementerian Kesehatan Republik Indonesia, 2026).
2. Pass each prototype through a blind taste test against the current formula, keeping the malt note and the halal scope.
3. Apply what works to Lemon Grape separately.

Whatever the outcome, the new nutri-level label must be ready before the June 2028 deadline. If the excise arrives before the new formula does, TPI compares absorbing it, partially passing it on and testing prices by SKU, rather than reacting across the board.

**Move 5: Simplify the identity.** Green Sands cannot own green and yellow, which every lime soda uses. It can own a *combination*: the stacked script wordmark in its yellow disc, framed by the two fruits (ABCD, 2026b). That becomes the single unit repeated on cans, retailer thumbnails and chillers. The flavour names become more readable, with green and purple as variant accents, and the doodles move off the can into social and chiller materials. The redesign goes to print in the same run as the nutri-level label, so TPI pays for one change.

**How the two budgets differ.** Both budgets run the same playbook; what changes is how far it travels.

- **With Rp3 billion,** TPI proves the playbook in one catchment against matched control stores. It uses existing modern-trade listings, a small food-partner test and traditional trade for learning only, while the promotion reset and the reformulation prototypes run in parallel.
- **With Rp30 billion,** the same playbook replicates to three more catchments, then up to nine more. It adds traditional-trade routes only where they make money after delivery costs and rolls the reformulated SKUs into existing listings.

In both cases the promotion reset is the self-funding engine. The next chapter sets out when each step happens and what has to be true before money moves.

---

## CHAPTER 4
## IMPLEMENTATION

**The plan runs as a sequence of tests with stop rules: each phase earns the right to the next by proving extra profit against matched control stores, not by spending its allocation.**

The roadmap follows one principle: measure first, then spend. Each phase has a gate, a short list of conditions that must hold before the next tranche of budget is released (Exhibit 10).

**Exhibit 10. 2027 roadmap: four phases, each with a gate**

| When | What happens | Gate to move on |
|---|---|---|
| **Q1 2027: Baseline** | Finance and Sales assemble weekly sales by outlet and SKU, trade terms, who funds each promotion, and baseline profit. Marketing selects pilot and control stores and builds the creative. QA lab-tests the current sugar in all three SKUs. | Unit economics documented; control stores are a fair match; the pilot cannot push the brand into loss |
| **Q2–Q3 2027: Pilot (up to Rp3bn)** | Twelve weeks of baseline, twelve weeks live, then a read after the offers end. Test 1: shallower discount, single-can offer. Test 2: snack-meetup creative against flavour-only creative at equal price and placement. Cold placement in pilot stores. Taste rounds on lower-sugar prototypes. | Extra paid sales and **extra non-promotional profit** beat the control stores; the lift lasts after offers end; regular-price sales meet retailer thresholds; the measured lift per outlet, scaled to reachable outlets, covers the next phase |
| **H2 2027: Replicate (Rp30bn scenario, up to Rp6.9bn)** | The winning treatments repeat in three more catchments. Finance updates the excise case once the rate is known. Regulatory files the formula and label change. | Results hold outside the first catchment; new routes make money after delivery costs; brand gross profit stays at or above baseline |
| **Late 2027 to 2028: Scale (up to Rp18.6bn)** | Up to nine more catchments; reformulated SKUs in existing listings; new labels live before June 2028. | Payback forecast from replicated results passes Finance's twelve-month hurdle; otherwise defer and leave unspent |

*Owners and timing are our proposal. The twelve-week live window is set by the case's delisting rule of three weak months (GS BCC, 2026a), so results arrive before any listing is at risk.*

**How success is measured.** The pilot is judged on profit first, demand second and brand health third, in that order:

- **Profit.** The decisive measure is extra contribution against control stores across all three SKUs, and from it the programme's return: extra profit minus programme cost, divided by programme cost. Gross profit per promoted can is tracked monthly to confirm the reset works.
- **Demand.** TPI tracks regular-price sales per outlet against each retailer's minimum, and repeat purchase. Retailer loyalty data gives true repeat where available; otherwise non-promotional sales after the offer ends serve as the proxy.
- **Availability.** The share of store checks that find Green Sands both in stock and cold.
- **Brand health.** Awareness and consideration from a before-and-after survey of pilot and control areas, used as a diagnostic rather than a gate.

We deliberately set no numeric uplift target before the baseline exists. The payback hurdle (about +3.5 percent for the pilot) is a floor to clear, not a forecast.

**What could go wrong, and the response.** The main risks and the planned response to each:

- **Shoppers react to shallower discounts.** If volume falls more than about 11 percent, the discount steps back one notch while the single-can format stays.
- **Retailers resist.** TPI can offer chiller placement or display support in exchange, protecting the regular-price threshold.
- **The lower-sugar formula loses the taste test.** The current formula continues with a compliant grade-C label, and price and trade terms protect profit.
- **The excise arrives early or high.** The excise model is rerun with the actual rate before any price decision.
- **Aluminium spikes.** The pass-through clause covers it; a 10 to 20 percent rise adds roughly 4 to 12 percent to the can.
- **The pilot is inconclusive.** TPI holds or redesigns rather than scaling on impressions or clicks.

The full risk table is in Appendix G.

---

## CHAPTER 5
## SUGGESTION AND CONCLUSION

**Green Sands does not need to spend its way back. It needs to stop giving margin away, give shoppers a reason to choose, and let measured results decide how far to go.**

The analysis connects into one argument. Green Sands lost profit because, with nothing else to say, it held volume through price. The data shows the price gap shoppers notice comes from the can, not the brand. Discounting cannot close it, and every deep discount runs into a floor set by the cost of the can and the sugar inside it. The way out is to change *why* people buy rather than *how cheaply*: a moment the brand can own (the snack meetup), a format that fits it (the cold single can), and availability at the point of choice. The cost is covered largely by spending less on discounts that were not working. Reformulating the existing SKUs, rather than adding a new one, defuses the sugar excise before it lands. The pilot then tells TPI, store by store, whether the larger budget will pay back before any of it is spent.

**What TPI should provide to firm up the plan.** Five internal facts would turn this report's ranges into decisions:

- **Who funds each promotion,** and how much volume sells on deal. This decides whether a promoted can earns a healthy margin or almost nothing.
- **The actual cost of a can,** for both sizes. This shows where in the public range TPI really sits.
- **Whether the 2 to 3 percent share is by volume or by value,** together with SKU-level sales. This sharpens the gross-profit baseline.
- **Laboratory sugar values for all three SKUs.** Online labels disagree.
- **The number of outlets in each candidate catchment.** This shows whether the per-outlet hurdle is reachable.

**The limits of this analysis.** Prices come from online catalogues and menus over a three-month window; there are no neighbourhood-store shelf prices and no field survey. The can cost comes from a market-study summary. The retailer margin is a public benchmark, not TPI's terms. The excise rates are proposals, not law. Every financial figure is a hurdle built from the case's own ratios, designed to show what the plan must achieve, and the pilot exists to find out whether it can.

---

## BIBLIOGRAPHY

References follow the APA 7th edition. Online sources were accessed on 10 December 2026 unless a retrieval date is given. Works by the team (ABCD): Python scripts are cited as computer software and data sets as data sets; both are published on the team's documentation site (https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/), and each entry gives the address of its own section there. The two working papers (ABCD, 2026b, 2026j) are unpublished manuscripts. Confidence ratings and data periods for each source are in ABCD (2026k).

ABCD. (2026a). *Activity cost benchmarks and Rp3 billion pilot budget build-up* [Data set]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-cost

ABCD. (2026b). *Brand identity audit: Green Sands and citrus soda competitors* [Unpublished manuscript]. `outputs/identity_audit.md`.

ABCD. (2026c). *build_price_benchmark.py: Carbonated soft drink price benchmark builder* (Version 2026-12-10) [Computer software]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-build_price_benchmark

ABCD. (2026d). *build_report_tables.py: Report table builder for the Green Sands final report* (Version 2026-12-11) [Computer software]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-build_report_tables

ABCD. (2026e). *Carbonated soft drink price benchmark and promotion intensity, Indonesian modern trade* [Data set]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-price

ABCD. (2026f). *collect_cost_benchmarks.py: Public unit-cost collector for marketing activities* (Version 2026-12-10) [Computer software]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-collect_cost_benchmarks

ABCD. (2026g). *collect_nutrition_labels.py: Online nutrition-label collector and nutri-level grader* (Version 2026-12-10) [Computer software]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-collect_nutrition_labels

ABCD. (2026h). *collect_online_reviews.py: Public product-review collector* (Version 2026-12-10) [Computer software]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-collect_online_reviews

ABCD. (2026i). *collect_social_mentions.py: Public social-mention coder* (Version 2026-12-10) [Computer software]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-collect_social_mentions

ABCD. (2026j). *Draft business case competition report: Green Sands* [Unpublished manuscript]. `seed/Draft BCC.md`. Includes prices observed on Klik Indomaret, Jakarta, December 2026.

ABCD. (2026k). *Evidence register for the Green Sands case* [Data set]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-evidence

ABCD. (2026l). *fetch_pages.py: Web page and PDF snapshot fetcher* (Version 2026-12-10) [Computer software]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-fetch_pages

ABCD. (2026m). *Green Sands nutrition-label observations* [Data set]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-nutri

ABCD. (2026n). *On-trade menu and marketplace price capture* [Data set]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-menu

ABCD. (2026o). *Online review and social mention coverage* [Data set]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-reviews

ABCD. (2026p). *Planning assumptions register* [Data set]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-pa

ABCD. (2026q). *Regulatory tracker: Nutri-level labelling and sugar excise* [Data set]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-reg

ABCD. (2026r). *Report tables T01–T13 for the final report* [Data set generated with ABCD (2026d)]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-tables

ABCD. (2026s). *scrape_channel_prices.py: On-trade menu and marketplace price scraper* (Version 2026-12-10) [Computer software]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-scrape_channel_prices

ABCD. (2026t). *scrape_hemat_prices.py: Retail catalogue and promotion price scraper for hemat.id* (Version 2026-12-10) [Computer software]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-scrape_hemat_prices

ABCD. (2026u). *Sugar excise scenarios by SKU* [Data set]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-tax

ABCD. (2026v). *sugar_tax_scenarios.py: Sugar-sweetened beverage excise scenario model* (Version 2026-12-10) [Computer software]. https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-sugar_tax_scenarios

Adsumo. (n.d.). *Biaya CPM (cost per mille) Instagram ads 2026*. Retrieved December 10, 2026, from https://adsumo.co/insights/biaya-instagram-ads/cpm

Badan Kebijakan Pembangunan Kesehatan. (2023). *Survei Kesehatan Indonesia (SKI) 2023 dalam angka*. Kementerian Kesehatan Republik Indonesia. https://www.badankebijakan.kemkes.go.id/ski-2023-dalam-angka/

Badan Pengawas Obat dan Makanan. (n.d.). *Rancangan peraturan pemerintah tentang jenis dan tarif atas jenis penerimaan negara bukan pajak yang berlaku pada Badan Pengawas Obat dan Makanan* [Draft regulation]. https://standar-otskk.pom.go.id/storage/uploads/0fac94a0-a232-4e3b-9b1b-2b779938dc0d/RPP-PNBP-BPOM.pdf

Badan Pengawas Obat dan Makanan. (2026). *Peraturan Badan Pengawas Obat dan Makanan Nomor 10 Tahun 2026 tentang Informasi Nilai Gizi pada Label Pangan Olahan*. https://jdih.pom.go.id/preview/slide/1758/10/2026/c92a10324374fac681719d63979d00fe

Balai Besar Standardisasi dan Pelayanan Jasa Industri Agro. (2022). *Pengujian* [Testing services and tariffs]. Retrieved December 10, 2026, from https://bbia.go.id/layanan-jasa/pengujian/

Bank Indonesia. (2026, December 9). *Jakarta Interbank Spot Dollar Rate (JISDOR)* [Data set]. https://www.bi.go.id/id/statistik/informasi-kurs/jisdor/default.aspx

Billboard.id. (2026). *Harga sewa billboard terbaru 2026 di Indonesia*. https://billboard.id/blog/harga-sewa-billboard-terbaru-2026/

CNBC Indonesia. (2026, July 1). *Video: Daya beli tertekan-utilisasi turun, bisnis minuman ringan lesu* [Video]. https://www.cnbcindonesia.com/news/20260701080941-8-747011/video-daya-beli-tertekan-utilisasi-turun-bisnis-minuman-ringan-lesu

Coriena. (2026, April 6). *Harga CPM Instagram ads di Indonesia 2026 & cara optimasinya*. Adsumo Blog. https://adsumo.co/blog/harga-cpm-instagram-ads/

Euromonitor International. (2025). *Carbonates in Indonesia* [Market research report; public summary]. Retrieved December 10, 2026, from https://www.euromonitor.com/carbonates-in-indonesia/report

Fadilah, I. (2026, October 9). Cukai minuman berpemanis berlaku semester II-2027, target penerimaan Rp 1,7 T. *detikFinance*. https://finance.detik.com/berita-ekonomi-bisnis/d-8699434/cukai-minuman-berpemanis-berlaku-semester-ii-2027-target-penerimaan-rp-1-7-t

Fenniak, M. (2026). *pypdf* (Version 7.3.1) [Computer software]. https://github.com/py-pdf/pypdf

GoodStats. (n.d.). *Ini minuman yang sering dikonsumsi Gen Z dan milenial 2026*. https://data.goodstats.id/statistic/ini-minuman-yang-sering-dikonsumsi-gen-z-dan-milenial-2026-3m1im

Green Sands Business Case Competition Committee. (2026a). *Catatan teknis: Technical meeting business case competition Green Sands* [Unpublished meeting notes, 5 December 2026].

Green Sands Business Case Competition Committee. (2026b). *Compiled Q&A: Preliminary technical meeting I* [Unpublished document].

Gudang Billboard. (2026, June 24). *Terbaru! Estimasi harga sewa billboard 2026*. https://gudangbillboard.co.id/harga-sewa-billboard/

hemat.id. (n.d.-a). *Harga Green Sands minuman soda Lime & Apple 250 ml* [Retail price tracker]. Retrieved December 10, 2026, from https://www.hemat.id/harga/green-sands.minuman-soda.00016360-lime-and-apple-250-ml/

hemat.id. (n.d.-b). *Katalog promo minuman soda Indomaret dan Hypermart* [Retail promotion tracker]. Retrieved December 10, 2026, from https://www.hemat.id/katalog-hypermart%2Cindomaret/indomaret.minuman-soda%2Cpromo-jsm/

IndexBox. (2026, May 1). *Indonesia food tins and drink cans market 2026: Analysis and forecast to 2035* [Market report summary]. Retrieved December 10, 2026, from https://www.indexbox.io/store/indonesia-food-tins-and-drink-cans-market-analysis-forecast-size-trends-and-insights/

Indo Premier Sekuritas. (n.d.). *Financial statements full year 2025 of AMRT* [Company update]. IPOTNEWS. https://www.indopremier.com/ipotnews/newsDetail.php?jdl=Financial_Statements_Full_Year_2025_of_AMRT&news_id=486373&group_news=RESEARCHNEWS&taging_subtype=COMPANYUPDATE&name=&search=y_general&q=Financial+Statements&halaman=1

International Aluminium Institute. (n.d.). *Lightweight*. The Aluminium Story. https://alustory.international-aluminium.org/packaging/lightweight/

International Aluminium Institute. (2025). *Can-to-can recycling* [Fact sheet]. https://international-aluminium.org/wp-content/uploads/2025/09/Can-to-can-recycling-factsheet-FINAL.pdf

Jakpat. (2026, July 7). *Coffee and tea continue to dominate, while matcha strengthens its premium position*. Jakpat Insight. https://insight.jakpat.net/coffee-and-tea-continue-to-dominate-while-matcha-strengthens-its-premium-position/

Journal Arta. (2026, December 9). *Harga sembako hari ini 9 Desember 2026, cabai naik*. https://journalarta.com/news/2026/12/09/sembako-hari-ini-9-desember-2026/

Kementerian Kesehatan Republik Indonesia. (2026). *Keputusan Menteri Kesehatan Nomor HK.01.07/MENKES/301/2026 tentang Pencantuman Label Gizi dan Pesan Kesehatan pada Pangan Olahan Siap Saji*. https://kesprimkom.kemkes.go.id/assets/uploads/contents/others/2026kepmenkes301.pdf

Kementerian Keuangan Republik Indonesia. (2024). *Peraturan Menteri Keuangan Nomor 131 Tahun 2024 tentang Perlakuan Pajak Pertambahan Nilai atas Impor Barang Kena Pajak, Penyerahan Barang Kena Pajak, Penyerahan Jasa Kena Pajak, Pemanfaatan Barang Kena Pajak Tidak Berwujud dari Luar Daerah Pabean di Dalam Daerah Pabean, dan Pemanfaatan Jasa Kena Pajak dari Luar Daerah Pabean di Dalam Daerah Pabean*. https://www.jdih.kemenkeu.go.id/dok/pmk-131-tahun-2024/summary

Kontan. (2015, July 10). Kebutuhan survei besar, survei online mekar. *Kontan*. https://peluangusaha.kontan.co.id/news/kebutuhan-survei-besar-survei-online-mekar

Kreasi Hebat. (n.d.). *Jasa SPG sampling produk Jakarta* [Service rate page; read from a search-result summary]. Retrieved December 10, 2026, from https://kreasihebat.id/produk/jasa-spg-sampling-produk-jakarta/

Laboratorium Kesehatan Daerah Provinsi Jawa Timur. (n.d.). *Laboratorium Kesehatan Daerah Jatim* [Testing tariffs]. Retrieved December 10, 2026, from https://labkesda.jatimprov.go.id/

lxml dev team. (2026). *lxml* (Version 6.2.1) [Computer software]. https://lxml.de/

MarketLine. (2025). *Carbonated soft drinks in Indonesia* [Industry profile]. MarketResearch.com. https://www.marketresearch.com/MarketLine-v3883/Carbonated-Soft-Drinks-Indonesia-43553409/

MenuKuliner. (n.d.). *Resto Green Sands termurah* [Online menu directory]. Retrieved December 10, 2026, from https://menukuliner.net/katalog/green-sands

Mooilux. (2026, April 21). *Jasa video production Jakarta: Harga*. https://mooilux.com/id/blog/jasa-video-production-jakarta

NutriNusa. (2026, January 10). *Berapa kalori Green Sands Original Lime & Apple? 140 kkal per 330ml*. https://nutrinusa.id/minuman/green-sands-original/

Olakses. (2026, September 9). *Rate card KOL Indonesia 2026: Benchmark per tier follower*. https://olakses.com/rate-card-kol-indonesia-2026/

Open Food Facts. (n.d.). *Greensand lime apple, Green Sands* [Product database entry, barcode 8997225200051]. Retrieved December 10, 2026, from https://world.openfoodfacts.org/product/8997225200051

Opener. (2025, October 24). *When to invest in Nielsen or SPINS data for your CPG brand*. https://blog.getopener.ai/nielsen-spins-data-investment-cpg

The pandas development team. (2026). *pandas* (Version 3.1.2) [Computer software]. https://pandas.pydata.org/

PopOut. (n.d.). *Video production house & services in Jakarta*. Retrieved December 10, 2026, from https://popout.id/services/video-production-services

Python Software Foundation. (2025). *Python* (Version 3.12.10) [Computer software]. https://www.python.org/

Reitz, K. (2026). *Requests* (Version 2.34.2) [Computer software]. https://requests.readthedocs.io/

Richardson, L. (2026). *Beautiful Soup* (Version 4.15.0) [Computer software]. https://www.crummy.com/software/BeautifulSoup/bs4/

Risma. (2026, June 26). *SPRITE Nipis Mint resmi meluncur, hadirkan sensasi segar lemon-lime dan mint*. JakartaKita. https://jakartakita.com/2026/06/26/sprite-nipis-mint-resmi-meluncur-di-indonesia/

Rwazi. (2026, November 12). *How much does Nielsen data cost? 2026 price guide*. https://rwazi.com/blog/how-much-does-nielsen-data-cost

Sofyandari, F. P. (2024, January 30). Aturan cukai minuman berpemanis kemasan disahkan tahun ini, berlaku untuk kandungan gula 6 gram per 100 mililiter. *Jawa Pos*. https://www.jawapos.com/ekonomi/014055231/aturan-cukai-minuman-berpemanis-kemasan-disahkan-tahun-ini-berlaku-untuk-kandungan-gula-6-gram-per-100-mililiter

Tan, H. H. (2025, April 24). *Mayora launches Nipis Madu Lime Soda in Malaysia*. Mini Me Insights. https://www.minimeinsights.com/2025/04/24/mayora-launches-nipis-madu-lime-soda-in-malaysia/

Tan, H. H. (2026, June 1). *Sprite Nipis Mint brings a cool twist to Indonesia's soda scene*. Mini Me Insights. https://www.minimeinsights.com/2026/06/01/sprite-nipis-mint-brings-a-cool-twist-to-indonesias-soda-scene/

Tokopedia. (n.d.). *Jual showcase Polytron 1 pintu* [Marketplace listings]. Retrieved December 10, 2026, from https://www.tokopedia.com/find/showcase-polytron-1-pintu

Upgraded.id. (2026, December 1). *Rate card influencer: Daftar harga per tier dan template*. https://upgraded.id/rate-card-influencer/

Westmetall. (n.d.). *Market data: LME prices and stocks* [Data set; 9 December 2026 official prices]. Retrieved December 10, 2026, from https://www.westmetall.com/en/markdaten.php

---

## APPENDIX

### Appendix A: Calculation of Current Promotion

"Buy two, get one free" on the 250 ml can, using the Klik Indomaret price of Rp6,900 recorded in the team draft (ABCD, 2026j):

| Step | Calculation | Result |
|---|---|---:|
| Shopper pays for | 2 cans × Rp6,900 | Rp13,800 |
| Shopper receives | 3 cans | |
| Effective price per can | Rp13,800 ÷ 3 | **Rp4,600** |
| Effective discount | 1 free ÷ 3 received | **33.3%** |
| Effective price per 100 ml | Rp4,600 ÷ 2.5 | Rp1,840 |
| Compared with Coca-Cola-system cans (Rp1,848 per 100 ml) | 1,840 ÷ 1,848 − 1 | −0.5% |
| Compared with Coca-Cola-system 390 ml bottles (Rp1,092 per 100 ml) | 1,840 ÷ 1,092 − 1 | +68.5% |

General rule: for "buy *n*, get *k* free", the effective discount is *k* ÷ (*n* + *k*). Buy one get one = 50%; buy three get one = 25%.

What TPI receives per can = shelf price ÷ 1.11 (VAT) × (1 − 22%) (retailer margin). At the regular Rp6,250 that is Rp4,392; at the typical promoted Rp4,400 it is Rp3,092. The Rp1,300 difference is the gross profit given up on every promoted can when TPI funds the whole discount. ([T04](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T04))

### Appendix B: Can Body

| Can manufacturing process | Two-piece can anatomy | Forming stages |
|---|---|---|
| ![Can manufacturing process](final-report-v1_assets/can_manufacturing_process.png) | ![Two-piece aluminium can anatomy](final-report-v1_assets/can_anatomy.png) | ![Can forming stages](final-report-v1_assets/can_forming_stages.png) |

*Industry reference figures reproduced from the team draft (ABCD, 2026j), not Green Sands' confirmed specification. Body alloy AA3004/3104 (drawn and ironed); lid alloy AA5182; internal and external coatings.*

### Appendix C: Price Evidence

**C.1 Premium decomposition** ([T02](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T02)). Premium vs bottle = (1 + can-vs-bottle effect) × (1 + Green Sands-vs-cans effect) − 1.

| | Green Sands, per 100 ml | Coca-Cola-system cans (median of 6) | Coca-Cola-system 390 ml bottles (median of 8) | Total premium | Can vs bottle | Green Sands vs cans |
|---|---:|---:|---:|---:|---:|---:|
| 250 ml | Rp1,762 | Rp1,848 | Rp1,092 | +61.4% | +69.3% | −4.7% |
| 330 ml | Rp1,905 | Rp1,848 | Rp1,092 | +74.5% | +69.3% | +3.1% |
| Team draft (Klik Indomaret, regular prices) | Rp2,760 | n/a | Rp1,359 | +103.1% | not separated | not separated |

**C.2 Portfolio price ladder** ([T03](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T03))

| Source | 250 ml | 330 ml | 330 ml vs 250 ml, per ml |
|---|---:|---:|---:|
| Klik Indomaret, regular (team) | Rp6,900 | Rp8,900 | −2.3% |
| hemat.id, regular (triangulated) | Rp6,250 | Rp8,845 | +7.2% |
| hemat.id, typical observed | Rp4,400 | Rp6,287 | +8.2% |

**C.3 Data notes.** hemat.id's "regular" median for 250 ml (Rp7,620) is inflated by Hypermart reference prices, so the triangulated Rp5,800 to 6,700 range is used (Alfamart Rp6,700; Alfagift Rp6,500; Indomaret Rp11,800 for two). A discontinued-looking "Lime & Lychee" SKU still appears in six promotions and is excluded. Klik Indomaret blocks scripted access, so the team's Rp6,900 is kept as the team's observation. Full observed price list: [T01](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T01).

### Appendix D: Unit and Promotion Economics

**D.1 Can cost** ([T08](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T08)). Cost per can = USD per can × JISDOR Rp18,391.

| | USD per can | Rupiah | Coil (57.5%) | Coil +10% | Coil +20% |
|---|---:|---:|---:|---:|---:|
| Low | 0.08 | 1,471 | 846 | 1,556 | 1,640 |
| Mid | 0.10 | 1,839 | 1,057 | 1,945 | 2,051 |
| High | 0.12 | 2,207 | 1,269 | 2,334 | 2,461 |
| Metal only: 13 g × LME USD 2,980/t | 0.039 | 712 | | | |

If only the raw-metal share moves, LME +10% or +20% adds 3.9% or 7.7% to the mid-range can.

**D.2 Shelf-to-TPI waterfall, 250 ml** ([T05](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T05))

| Rupiah per can | Regular | Promoted |
|---|---:|---:|
| Shelf price | 6,250 | 4,400 |
| VAT (÷ 1.11) | −619 | −436 |
| Retailer margin (22%) | −1,239 | −872 |
| TPI net receipt | 4,392 | 3,092 |
| Can (low / mid / high) | 1,471 / 1,839 / 2,207 | same |
| Sugar (21 g × Rp19,256/kg) | 404 | 404 |
| Allowed cost at 30% margin | 3,074 | 2,164 |

Minimum shelf price at which a 30% margin covers only can and sugar: Rp3,813 (low can), Rp4,561 (mid), Rp5,309 (high) ([T05b](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T05b)).

**D.3 Promotion economics** ([T06](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T06)). Unit cost = TPI net receipt × (1 − margin). Anchor A assumes the case margin is earned at the promoted price, Anchor B at the regular price.

| Margin | Anchor | TPI funds | Profit per regular can | Profit per promoted can | Volume lift to break even |
|---:|---|---:|---:|---:|---:|
| 30% | A | 100% | 2,228 | 928 | +140% |
| 30% | A | 50% | 2,228 | 1,578 | +41% |
| 30% | B | 100% | 1,318 | 18 | not realistic |
| 25% / 40% | A | 100% | 2,073 / 2,537 | 773 / 1,237 | +168% / +105% |

**D.4 Promotion reset** ([T07](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T07)). Tolerated volume loss = 1 − profit per can now ÷ profit per can after. At a 25% or 40% margin, the 27% reset tolerates 12.9% or 8.5%.

**D.5 Sugar and excise** ([T12](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T12)). Sugar cut needed = 1 − target ÷ current: 29 to 42% to reach 6.0 g per 100 ml from 8.4 to 10.3 g. Excise on today's volume if absorbed = rate per can × 91.25 million cans = Rp14.2bn, Rp34.2bn or Rp57.0bn at Rp156, 375 or 625 per can (17%, 40% or 67% of central gross profit).

### Appendix E: Budget and Pilot Build-up

**E.1 Activity split and phasing** ([T13](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T13)). Shared cost per phase F = Rp1.05bn; cost per catchment v = Rp1.95bn; Phase 3 catchments = floor((30 − 3.00 − 6.90 − 1.05) ÷ 1.95) = 9.

| Activity (Rp bn) | Share | Basis | Phase 1 | Phase 2 | Phase 3 | Total |
|---|---:|---|---:|---:|---:|---:|
| Cold visibility and trade execution | 25% | per catchment | 0.75 | 2.25 | 6.75 | 9.75 |
| Local paid media | 20% | per catchment | 0.60 | 1.80 | 5.40 | 7.80 |
| Paid trial and food partners | 15% | per catchment | 0.45 | 1.35 | 4.05 | 5.85 |
| Contingency | 5% | per catchment | 0.15 | 0.45 | 1.35 | 1.95 |
| Creative and retail assets | 15% | per phase | 0.45 | 0.45 | 0.45 | 1.35 |
| Measurement | 10% | per phase | 0.30 | 0.30 | 0.30 | 0.90 |
| Product and label readiness | 10% | per phase | 0.30 | 0.30 | 0.30 | 0.90 |
| Finance reserve | | remainder | | | | 1.50 |
| **Total** | | | **3.00** | **6.90** | **18.60** | **30.00** |

**E.2 What the Rp3bn pilot buys at public prices** ([pilot build-up](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-cost))

| Line | Purchases | Unit cost source |
|---|---|---|
| Cold visibility, Rp0.75bn | 144 one-door chillers at Rp4.67m; point-of-sale materials for 300 outlets | Tokopedia (n.d.); Gudang Billboard (2026) |
| Local media, Rp0.60bn | 2 billboards for 3 months and print; 40 micro-influencer videos at Rp5m; 7.7m impressions at Rp28,264 per thousand | Gudang Billboard (2026); Billboard.id (2026); Olakses (2026); Upgraded.id (2026); Adsumo (n.d.); Coriena (2026) |
| Paid trial, Rp0.45bn | 240 sampling staff-days at Rp500k; 60,000 sample cans at Rp2,164; 125,000 cans of single-can price support at Rp1,600 | Kreasi Hebat (n.d.); ABCD (2026p) |
| Creative, Rp0.45bn | 2 ad films, 6 months of social content, 6 design assets (Rp180m priced); agency fees unpriced | Mooilux (2026); PopOut (n.d.); Gudang Billboard (2026) |
| Measurement, Rp0.30bn | 4,000-respondent before-and-after survey; one retail-data subscription (US price proxy) | Kontan (2015); Rwazi (2026); Opener (2025) |
| Product and label, Rp0.30bn | 12 sugar tests, 3 nutrition-facts tests, BPOM change fees, 3 artwork redesigns (Rp21m priced); taste panels and trial runs unpriced | Balai Besar Standardisasi dan Pelayanan Jasa Industri Agro (2022); Laboratorium Kesehatan Daerah Provinsi Jawa Timur (n.d.); BPOM (n.d.); Gudang Billboard (2026) |

Priced from public sources: Rp2.21bn (74%). Released only against named quotes: Rp0.63bn. Unit costs were collected by ABCD (2026f) and compiled in ABCD (2026a), where each figure carries its own benchmark ID (CB-01 to CB-20). The survey tariff (Kontan, 2015) is old and should be refreshed with a current quote; the retail-data price is a US proxy.

### Appendix F: Formula Sheet

| Quantity | Formula | Central value | Register |
|---|---|---:|---|
| TPI net receipt per can | shelf price ÷ 1.11 × (1 − 22%) | Rp3,092 | PA-04 |
| Contribution per extra can | margin × net receipt | Rp928 | PA-06 |
| Green Sands volume | share × 912.5m L | 22.8m L (91.25m cans) | PA-09 |
| Baseline gross profit | cans × net receipt × margin | Rp84.6bn (range 56–135) | PA-10 |
| Break-even extra cans | budget ÷ contribution | 3.23m / 32.34m | PA-13 |
| Break-even uplift | budget ÷ baseline gross profit | 3.5% / 35.4% | PA-15 |
| Excise exposure | rate × cans | Rp14.2 / 34.2 / 57.0bn | PA-18 |
| Extra cans per outlet per day | break-even cans ÷ 365 ÷ outlets | 8.9 at 1,000 outlets (Rp3bn) | T11 |
| Promotion break-even lift | profit per regular can ÷ profit per promoted can − 1 | +140% | T06 |
| Minimum shelf price (can + sugar) | (can + sugar) ÷ (1 − margin) × 1.11 ÷ (1 − 22%) | Rp4,561 | T05b |

Planning inputs: [planning assumptions](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-pa) PA-01 to PA-25. Break-even table by margin: [T10](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T10). Sizing by share, margin and price basis: [T09](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T09). Outlet feasibility: [T11](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#t-T11).

### Appendix G: Risk Register

| Risk | Early signal | Response |
|---|---|---|
| Volume falls more than about 11% after the promotion reset | Weekly sales below the reset threshold | Step the discount back one notch; keep the single-can format; retest |
| Retailers resist shallower promotions | Key-account feedback | Offer chiller or display support instead of depth; protect the regular-price threshold |
| Lower-sugar formula loses the taste test | Blind test favours the current formula | Keep the current formula with a compliant grade-C label; protect profit through price and terms |
| Excise enacted early or at a high rate | Ministry of Finance regulation | Rerun the excise model; choose absorption, partial pass-through or SKU price test |
| Aluminium price spike | LME up 10 to 20% | Contract pass-through clause; impact roughly 4 to 12% per can |
| Pilot results inconclusive | Wide confidence interval against control stores | Hold or redesign; do not scale on impressions or clicks |

### Appendix H: Data Lineage

Each data set below was produced by the script beside it, except the planning assumptions, which the team built by hand with every formula shown. All of them are published on the documentation site, next to the full source code of each script. The site also draws the whole chain, from public source to script to data set, as one [diagram](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#lineage). Select any name in the table to open its section.

| Data set | Produced by (script) | Used in |
|---|---|---|
| [Price benchmark and promotion intensity](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-price) (ABCD, 2026e) | [`scrape_hemat_prices.py`](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-scrape_hemat_prices) (ABCD, 2026t); [`build_price_benchmark.py`](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-build_price_benchmark) (ABCD, 2026c) | Chapter 2, §2.2 and §3.1.1 |
| [On-trade menu and marketplace prices](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-menu) (ABCD, 2026n) | [`scrape_channel_prices.py`](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-scrape_channel_prices) (ABCD, 2026s) | §2.2, §3.1.2, Move 2 |
| [Nutrition labels](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-nutri) (ABCD, 2026m) | [`collect_nutrition_labels.py`](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-collect_nutrition_labels) (ABCD, 2026g) | §3.2.1, Move 4 |
| [Activity cost benchmarks and pilot build-up](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-cost) (ABCD, 2026a) | [`collect_cost_benchmarks.py`](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-collect_cost_benchmarks) (ABCD, 2026f) | §3.2.2, Appendix E |
| [Review and social coverage](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-reviews) (ABCD, 2026o) | [`collect_online_reviews.py`](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-collect_online_reviews) (ABCD, 2026h); [`collect_social_mentions.py`](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-collect_social_mentions) (ABCD, 2026i) | §2.1 |
| [Sugar excise scenarios](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-tax) (ABCD, 2026u) | [`sugar_tax_scenarios.py`](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-sugar_tax_scenarios) (ABCD, 2026v) | §3.2.1, Appendix D.5 |
| Category, regulation and identity page snapshots (ABCD, 2026b); [regulatory tracker](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-reg) (ABCD, 2026q) | [`fetch_pages.py`](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-fetch_pages) (ABCD, 2026l) | §2.1, §3.2.1 |
| [Planning assumptions](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-pa) (ABCD, 2026p) | analyst build, formulas shown | §3.1.2, §3.2.2 |
| [Report tables T01 to T13](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#d-tables) (ABCD, 2026r) | [`build_report_tables.py`](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#s-build_report_tables) (ABCD, 2026d) | all exhibits |

All scripts run on Python 3.12 (Python Software Foundation, 2025) with Requests (Reitz, 2026), Beautiful Soup (Richardson, 2026), lxml (lxml dev team, 2026), pypdf (Fenniak, 2026) and pandas (The pandas development team, 2026). Each script's run command, libraries and docstring are listed beside its source code on the [documentation site](https://eduardodavilasuryanto.github.io/CPT-1-PRASMUL-BUSINESS_CASE_COMPETITION_2027/#scripts).
