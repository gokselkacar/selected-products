# Options Master

I use Options Master on my own computer to simulate option trades. Watch what happens when I move the days forward without changing the stock price.

[<img src="../assets/screenshots/options-master/00-above-water.webp" alt="Play Above water. Above the sea, “Above water, you make money.” Below the surface, “Under water, you lose it.”">](https://gokselkacar.github.io/films/above-water/)

**[Watch the demo: Above water](https://gokselkacar.github.io/films/above-water/)** · 34 seconds, with sound.

Here is one trade I tried in it.

**The stock went up. Why did the option lose money?**

A call gives me the right to buy shares at a set price by a deadline. I simulated one call on EXMP, a fictional stock. Over four days the stock rose from **$100 to $101**, yet the call lost **$13.75**.

Part of the price I paid was for the chance of a bigger rise before the deadline. In my simulation, the market then expected smaller swings, and that took **$61.64** off the call. With the same expected swings as before, I would have made **$47.89**.

Implied volatility (IV) is the number for those expected swings. I lowered it from 10.62% to 6%.

### Same stock price, two results

**When IV falls to 6%, I lose $13.75.** The stock would have to reach $101.18 for me to break even.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/options-master/01-lower-iv-phone.webp">
  <img src="../assets/screenshots/options-master/01-lower-iv.webp" alt="The app’s Profit and loss chart with the stock at $101 and IV at 6%. The stock is just below break-even at $101.18. The estimated loss is $13.75.">
</picture>

**When IV stays at 10.62%, I make $47.89.** Break-even is at $100.23, and the stock is already past it.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/options-master/01-same-iv-phone.webp">
  <img src="../assets/screenshots/options-master/01-same-iv.webp" alt="The same chart with IV at 10.62%. The stock at $101 is past break-even at $100.23. The estimated profit is $47.89.">
</picture>

## What the app shows

Options Master is my personal research and learning tool. I can compare contracts and change one assumption at a time.

In the December 24, 2026 example, the call gave me the right to buy 100 shares at $100 each until February 19, 2027. The call cost $2.05 per share, or $205 for one contract. I assumed a 4% annual interest rate, no dividends and no fees.

On December 28, I could buy a $101 share for $100. That difference was worth $1 per share. The call still had 53 days left. At 6% IV, the model added about $0.91 per share for that remaining time. It used the unrounded value to calculate the loss.

At expiry, that extra time is gone. If EXMP were still at $101, the contract would be worth $100. That would mean a **$105 loss** on the same $205 cost.

The most I can lose is the $205 I paid. Once I break even, my profit grows as the stock rises. The dashed line shows the result at expiry.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/options-master/02-full-range-phone.webp">
  <img src="../assets/screenshots/options-master/02-full-range.webp" alt="The full range of the chart. At 6% IV, the estimated loss levels off near $205 at low stock prices. The estimate crosses zero at $101.18 and rises past $2,000.">
</picture>

### What an earlier film changed in the app

[<img src="../assets/screenshots/options-master/00-film.webp" alt="Play the film Up one dollar. Stock candles climb to $101. One red candle falls: my option, minus $13.75. Simulated option trade.">](https://gokselkacar.github.io/films/up-one-dollar/)

**[Watch the film: Up one dollar](https://gokselkacar.github.io/films/up-one-dollar/)** · 56 seconds, with sound. The app calculated every number in it.

While we made that film, I asked why it showed none of the app’s charts. The app drew gains and losses only as thin lines, seen from far away. That led to the **Profit and loss** chart. I can drag the stock price or change the IV and see where I break even.

AI viewers seeing the film for the first time had to guess what “Exit IV” meant. The field now says “expected swings” below its name.

## What I knew and what I assumed

- **Recorded prices.** The stock closed at $100. The bid for the call was $1.95 per share. The seller asked $2.05. The app shows when each price was recorded.
- **My assumptions.** I used the asking price as my entry. The example assumes a $101 stock price, the date and the lower IV.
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

## How it is built

Options Master runs on my Mac. The source code is private, so here’s how the parts fit together.

### What stays on my Mac

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/options-master/05-architecture-phone.webp">
  <img src="../assets/screenshots/options-master/05-architecture.webp" alt="On my Mac, the browser runs the screens and calculations. It talks to a local server, which saves the paper journal. The server looks up public data outside my Mac when I ask, and sends ChatGPT only what I approve.">
</picture>

### When can I open a paper position?

A paper position lets me practice without risking real money. Before I can open one, the app runs these main checks.

<picture>
  <source media="(max-width: 720px)" srcset="../assets/screenshots/options-master/06-price-checks-phone.webp">
  <img src="../assets/screenshots/options-master/06-price-checks.webp" alt="1. Does the option have both a bid and an ask? If not: I have to correct that quote or remove it. 2. Is the quote from the same trading session and at most 15 minutes old? 3. Are the bid-ask gap and the possible loss within my limits? 4. Did I record my reason, what would prove it wrong and a dated source? 5. At my target price, would I make a profit at expiry after all costs? If check 2, 3, 4 or 5 fails: With valid inputs, I can still run a simulation or save a pass or a watch. If all pass: I can open a paper position if the remaining checks also pass.">
</picture>

### What each tool does

| Tool | Job |
|---|---|
| Next.js and React | They display the app in my browser and run its local server. |
| TypeScript | It lets my browser and the server share the same code for calculations and checks. |
| SQLite | It stores my paper journal in a single file on my Mac. |
| macOS PDFKit | It reads the text of a PDF on my Mac. |
| Vitest | It runs the automated tests. |

### Why I built it this way

- **Missing prices stay missing.** If the bid or the ask is missing, the app never guesses it. I have to correct that quote or remove it.
- **The server checks again.** It answers only requests addressed to my Mac. Before it saves a paper position, it checks the inputs and calculates the result itself.
- **My original decision stays intact.** When I close a paper position, my paper journal adds a second version and keeps the first.
- **ChatGPT is optional.** I approve exactly what is sent. Each approval works once, for a few minutes, and any change needs a new one. The app blocks answers with numbers, certain trading words or source numbers that don’t exist. I still check whether each source supports the answer.

## How I tested it

I ran both scenarios in Chromium and WebKit at phone and laptop widths. A separate calculation came within five cents per contract in both cases. For the new chart, an AI tester calculated 312 values separately. All matched to the cent.

I also tested missing prices, conflicting quotes, simulated outages and two tabs trying to save the same decision. A fresh clone passed 216 automated tests, type checking, lint and a production build.

## Limits

Options Master has no broker connection. It places no trades and gives no investment recommendations. It does not read prices from screenshots. A model estimate cannot tell me what someone would pay.

I designed the product and set its limits. AI coding agents built it with me. The source code is private.

[All six projects](../README.md) · [How I work](https://github.com/gokselkacar/how-i-work) · Next, [Seed Jewelry](seed-jewelry.md)
