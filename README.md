# Architect Al

Aluminium charge calculator. Gives the grams of base metal and master alloys to weigh out for a 1000 g melt, or any casting weight.

Crafted by [Adnan Mahmood](https://adnan-mahmood.vercel.app/), 13 December 2026.

## Use

1. Base metal. Choose the aluminium purity (99.99, 99.9, 99.85, 99.7, 99.5% or other). Certificate Fe and Si can be entered; otherwise Fe is taken as 50% and Si as 40% of the impurity.
2. Target composition. Type it (`Al-4Cu-0.5Mg-1Zn` or `AlSi7Mg0.3`), pick one of 62 standard alloys, or select elements on the periodic table (group numbers and families on top, atomic number, symbol and atomic mass on each tile, colour strip for the category). Give a target, a min–max range, or a max for impurities.
3. Master alloys. For each element, tick the master alloys you have; the usual one is marked "Recommended". Stock in grams is optional. Scrap, returns and alloy ingot can be added.
4. Casting weight and charge. 1000 g by default, or any weight in g or kg. The page lists the grams to weigh out, the predicted wt% of each element, and the working (under "Show working"). It prints as a one-page sheet.

Each weight shows how much a ±0.1 g weighing error moves the most affected element, and flags the ones to weigh carefully. A charging order lists when to add each material and at what temperature.
5. Melt correction (optional). Enter the bath weight and the spectrometer reading; the page gives the master alloy to add, or the base metal to dilute with, to bring the melt back into range or to target. An optional crucible capacity limits dilution.

If stock is short, the page says so and offers the largest casting possible at the exact composition, the extra material needed, or another master alloy.

## Assumptions

- Every gram charged ends up in the casting: no dross loss, 100% recovery. Practical correction adds metal yield and element recovery.
- Materials use typical commercial analyses, including the Fe and Si in the base metal. Certificate values can replace them.
- Pick-up from the crucible or tools and dissolved hydrogen are not included.

## Method

wt%(E) = Σ mᵢ × cᵢ,E × r_E ÷ W, with Σ mᵢ = W ÷ Y

where mᵢ is the mass of material i, cᵢ,E the wt% of element E in it, r_E the recovery of E, W the casting weight and Y the metal yield (both r and Y are 1 in the ideal case). With one master alloy per element this reduces to m = W × target ÷ content; for 4% Cu from AlCu50 in 1000 g, 1000 × 0.04 ÷ 0.50 = 80 g. Because master alloys and the base metal also carry Fe and Si, all elements are solved together as a linear program (two-phase simplex in plain JavaScript). The largest casting that stock allows is found by bisection on W.

Alloy limits follow AA, BS 1490, EN 1706 and JIS designations, entered from the published standards. Check them, and the material analyses, against your certificates and customer specification.

## Worked examples

The page includes three checked cases. Example 1, Al-4Cu-0.5Mg in 1000 g from 99.9% aluminium: 80.00 g AlCu50, 5.01 g Mg ingot, 914.99 g aluminium, matching the hand calculation exactly. Examples 2 and 3 (Al-7Si-0.3Mg from 99.99% Al, Al-10Si-2Cu in 350 g from 99.7% Al) differ from the hand calculation by 0.07 g and 0.38 g because the base metal already carries some Si; the page shows that arithmetic.

## Data sources

- The Aluminum Association, Designations and Chemical Composition Limits for Aluminum Alloys in the Form of Castings and Ingot ("Pink Sheets", rev. August 2025), and the "Teal Sheets" for wrought alloys, with EN 573-3.
- EN 1706 (castings); BS 1490:1988 (LM alloys, replaced by EN 1706); JIS H 5302:2006 (die castings) and JIS H 5202 (castings).
- EN 575:1995, Master alloys produced by melting, and supplier datasheets.
- ASTM B92 (magnesium ingot), ASTM B115 (copper cathode), ASTM B6 and EN 1179 (zinc); silicon metal trade grades 553, 441, 3303.
- IUPAC standard atomic weights; general foundry practice (e.g. ASM Handbook Vol. 15, Casting) for charging temperatures.

Material analyses are typical mid-range values within these specifications, not certificate data.

## Files

- `index.html` is the whole app (HTML, CSS and JavaScript, no build step). Inputs are saved in the browser's localStorage.
- `favicon.svg`, `vercel.json`, `.gitignore`.

## Run and deploy

Open `index.html` in a browser, or run `npx serve .`. On Vercel, import the GitHub repository with framework preset "Other" and no build command; each push to `main` redeploys.
