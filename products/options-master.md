# Options Master

**The stock went up. Why did the option lose money?**

A call gives me the right to buy shares at a set price by a deadline. I simulated one call on EXMP, a fictional stock. Over four days the stock rose from **$100 to $101**, yet the call lost **$13.75**.

Implied volatility (IV) measures how much movement the option price suggests, up or down. In the loss scenario, I lowered IV from 10.62% to 6%. When I kept IV at 10.62%, the same call gained **$47.89**.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/options-master/01-volatility-phone.webp">
  <img src="../assets/screenshots/options-master/01-volatility.webp" alt="The EXMP simulator shows a $13.75 loss at 6% IV and a $47.89 gain at 10.62% IV. The difference is $61.64.">
</picture>

## What the app shows

Options Master is my personal research and learning tool. I can compare contracts and change one assumption at a time.

In the December 24, 2026 example, the call gave me the right to buy 100 shares at $100 each until February 19, 2027. The call cost $2.05 per share, or $205 for one contract. I assumed a 4% annual interest rate, no dividends and no fees.

On December 28, I could buy a $101 share for $100. That difference was worth $1 per share. The call still had 53 days left. At 6% IV, the model added about $0.91 per share for that remaining time. It used the unrounded value to calculate the loss.

**Why the loss?** Smaller expected swings reduced the value of those 53 days by $61.64 per contract. That erased the $47.89 gain.

At expiry, that extra time is gone. If EXMP were still at $101, the contract would be worth $100. That would mean a **$105 loss** on the same $205 cost.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/options-master/02-expiry-phone.webp">
  <img src="../assets/screenshots/options-master/02-expiry.webp" alt="At a stock price of $101, the estimated loss is $13.75 with 53 days left. The loss at expiry is $105.">
</picture>

## What I knew and what I assumed

- **Recorded prices.** The stock closed at $100. The bid for the call was $1.95 per share. The seller asked $2.05. The brief shows when each price was recorded.
- **My assumptions.** I used the asking price as my entry. I chose the $101 stock price, the date and the lower IV.
- **Still missing.** The bid and ask came from the previous trading day. I could simulate the call, but I needed a fresh quote to open a paper position. When I removed the ask, the simulator excluded that contract.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/options-master/03-brief-phone.webp">
  <img src="../assets/screenshots/options-master/03-brief.webp" alt="The fictional EXMP brief flags the old quote and marks a revenue revision and a supply agreement on the price chart.">
</picture>

## One decision in the paper journal

I saved a **pass**. I wrote down why I wanted a fresh quote before reconsidering the call. After I reloaded the app, I reopened the note with the original prices and assumptions. No position was opened.

<p align="center">
  <img src="../assets/screenshots/options-master/04-journal-phone.webp" width="320" alt="Phone view of the EXMP journal. The saved pass records yesterday’s quote and the possible $13.75 loss at 6% IV.">
</p>

## How I tested it

I ran both scenarios in Chromium and WebKit at phone and laptop widths. A separate calculation came within five cents per contract in both cases.

I also tested missing prices, conflicting quotes, simulated outages and two tabs trying to save the same decision. A fresh clone passed 187 automated tests, type checking, lint and a production build.

## Limits

Options Master has no broker connection. It places no trades and gives no investment recommendations. It does not read prices from screenshots. A model estimate cannot tell me what someone would pay.

I designed the product and set its limits. AI coding agents built it with me. The source code is private.

[All six projects](../README.md) · [How I work](https://github.com/gokselkacar/how-i-work) · Next, [Seed Jewelry](seed-jewelry.md)
