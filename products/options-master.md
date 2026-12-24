# Options Master

**Private prototype · Research and paper trading only**

A screenshot tells me what I saw. It doesn’t tell me why I thought a setup was worth following. I built a journal with AI coding agents to keep the evidence, the assumptions and the follow-up together.

![Options Master dashboard showing an empty watchlist and a quote provider waiting for a connection](../assets/screenshots/options-master/01-dashboard.webp)

## Who confirms the numbers?

OCR reads a broker screenshot. I check the bid and ask against the original before using a row in a scenario. If either price is missing or unclear, the row needs correction. The dashboard shows when a quote provider is disconnected.

I’m still checking how the simulator and paper journal handle the number of contracts. The app can’t place a trade or make a live recommendation.

[See the research screens](#screens) · [Follow the data](#how-it-is-built) · [All six projects](../README.md)

## From a quote to a journal entry

1. **Collect the evidence.** The server requests a quote. I can also enter broker data by hand or start from a screenshot. The evidence can include prices, option rows, Greeks, implied volatility, volume and open interest.
2. **Check the reading.** A misread digit would change the scenario. The extra confirmation step lets me compare the value with the original screen.
3. **Compare scenarios.** I can vary the assumptions and review risk and payoff ranges.
4. **Keep the reasoning.** A paper entry connects the thesis with the evidence and the later review.

## Screens

<details>
<summary>Open company research, learning and the AI coach</summary>

**Company research**

![Company research page with a price chart and research notes](../assets/screenshots/options-master/02-company-research.webp)

**Learning**

![Learning page with topic cards for options concepts](../assets/screenshots/options-master/04-ai-coach.webp)

**AI coach**

![AI coach page for questioning the assumptions in a setup](../assets/screenshots/options-master/03-learning.webp)

</details>

## How it is built

Next.js and TypeScript handle the dashboard and server-side quote requests. Provider details stay on the server. Tesseract.js reads screenshots. A local SQLite database stores the research. Tests use Vitest.

```mermaid
flowchart TD
    A[Broker screenshot] --> B[OCR suggestion]
    B --> C[Confirm bid and ask]
    D[Manual entry] --> C
    C --> E[Compare scenarios]
    Q[Server-side quote lookup] --> F[Research dashboard]
    F --> E
    E --> G[Paper journal]
    G --> H[(Local research data)]
```

I designed the product and set the limits on what it could do. The source is private.

[All six projects](../README.md) · [How I work](https://github.com/gokselkacar/how-i-work) · Next, [Seed Jewelry](seed-jewelry.md)
