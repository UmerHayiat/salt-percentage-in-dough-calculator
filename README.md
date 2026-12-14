# Salt Percentage in Dough Calculator

Free tool: [The Yield Grid](https://theyieldgrid.com/salt-percentage-in-dough-calculator/)

Work out dough salt by baker's percentage — grams, teaspoons by brand, and dietary sodium per serving — including the flour hiding in your starter.

## How the calculation works

Salt percentage is relative to true total flour, not just the flour in the bowl: `trueFlourG = bowlFlourG + stTotalG * (100 / (100 + stHyd))` adds the starter's flour share, or the tool works backward from a target dough weight. Required salt is then `saltGrams = trueFlourG * (saltPct / 100)`.

Spoons are where salt math usually breaks, because brands pack differently. Reverse audit mode converts teaspoons to mass with per-brand densities — fine table/sea salt 5.90 g/tsp, Morton kosher 4.80, Diamond Crystal 2.80, flaky sea salt 2.60 — then solves `saltPct = (saltGrams / trueFlourG) * 100`. Dietary sodium uses 387.58 mg of sodium per gram of salt against the FDA daily value of 2,300 mg.

## Worked examples

**500 g flour at 2.0% salt.** Salt = 500 * 0.02 = **10.0 g**. That carries 10 * 387.58 = **3,876 mg** sodium in the whole batch; cut into 8 servings that is **484 mg** each, about **21.1%** of the 2,300 mg daily value.

**The teaspoon trap.** 2 tsp Diamond Crystal is 2 * 2.80 = **5.6 g** — on 500 g flour that is only **1.12%**, in the low-salt caution zone. The same 2 tsp of fine table salt is 2 * 5.90 = **11.8 g**, or **2.36%** — more than double the salt from the same spoon count.

## Diagnostic bands

- Under 1.0% — critical low: slack gluten, wild fermentation.
- Under 1.6% — low-salt caution.
- Up to 2.2% — the golden sweet spot for most breads.
- Up to 3.2% — pizza/bagel territory.
- Above 3.2% — critical high: osmotic shock slows or stalls the yeast.

## Notes

- Validated ranges: flour 10–50,000 g, target dough 50–100,000 g, hydration 45–110%, starter 5–10,000 g, salt 0.5–5.0%, servings 1–100.
- Imperial weights normalize at 28.349523125 g/oz.
- If a recipe gives salt only in teaspoons, run the reverse audit with the actual brand before trusting the percentage.
