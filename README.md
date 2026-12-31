# Tools

Small, self-contained calculators and study practice pages. Each tool is a single HTML file with no build step and no backend; everything runs in the browser.

Live at **https://sathisha.github.io/tools/** (redirects to `/simple-tools/`)

| Tool | Path | What it does |
|---|---|---|
| EMI to Tenure | [`emi-tenure/`](emi-tenure/) | Adjust the EMI on a reducing-balance loan and see the years and months left, interest saved, a payoff chart and a yearly schedule. |
| Higher EMI vs RD + Prepay | [`emi-vs-rd/`](emi-vs-rd/) | Compare adding a fixed extra amount to the EMI with saving it in an RD (quarterly compounding, taxed at your slab) and part-paying the loan at maturity. |
| Gold Ornament Cost | [`gold-ornament/`](gold-ornament/) | Total cost of a gold ornament from rate, purity, wastage/VA, making charges, stones, discount, GST and old-gold exchange, plus a ±₹1,000 rate-sensitivity chart. |
| Maths Formula Bench | [`maths-formulas/`](maths-formulas/) | Areas, perimeters, volumes and missing sides for 32 shapes, equation solvers with working, a formula sheet and a marked practice test (ICSE). |
| Chemistry Bench | [`equation-balancer/`](equation-balancer/) | ICSE chemistry reference and drill: equation balancer, mole and formula tools, precipitates, gas tests, catalysts, electrolysis, organic structures and definitions. |
| India Map Trainer | [`india-map-trainer/`](india-map-trainer/) | Practise the ICSE Geography map question; each mark is checked for distance or coverage. |

## Adding a tool

1. Create a folder, e.g. `my-tool/`, with an `index.html`.
2. Add a `← All tools` link back to `../`.
3. Add a card for it in the root `index.html` and a row in this table.

GitHub Pages serves the `main` branch root, so a push is all it takes to publish.

## Notes

- EMI maths: months left `n = −ln(1 − P·r ÷ E) ÷ ln(1 + r)`, where `r` = annual rate ÷ 1200. Banks may differ by a month due to daily interest and rounding.
- Gold: jewellers calculate wastage and making charges differently; adjust inputs to match the bill.

These are estimates, not financial advice.
