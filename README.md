# Non-Ferrous Architect

Charge calculator for melting and casting. Set your target alloy and get the exact grams of base metal and master alloys to charge, for any non-ferrous casting: aluminium, copper, zinc, magnesium, nickel, tin and lead alloys.

Crafted by [Adnan Mahmood](https://adnan-mahmood-eta.vercel.app/), 13 December 2026.

## Use

1. Base metal. Choose aluminium, copper, zinc, magnesium, nickel, tin or lead, then its purity from the usual commercial grades (for example Cu-ETP 99.9%, Zn SHG 99.995%) or any other value. Certificate impurities can be entered; otherwise the impurity is split in typical proportions for that metal (for aluminium, Fe 50% and Si 40%).
2. Target composition. Type it (`Al-4Cu-0.5Mg`, `Cu-30Zn`, `CuZn39Pb3`, `Sn63Pb37`; a different base symbol switches step 1), pick a standard alloy for that base metal, or select elements on the periodic table (group numbers and families on top, atomic number, symbol and atomic mass on each tile, colour strip for the category). Give a target, a min–max range, or a max for impurities.
3. Master alloys. For each element, tick the master alloys you have; the usual one is marked "Recommended". Stock in grams is optional. Scrap, returns and alloy ingot can be added.
4. Casting weight and charge. 1000 g by default, or any weight in g or kg. The page lists the grams to weigh out, the predicted wt% of each element, and the working (under "Show working"). It prints as a one-page sheet.

Each weight shows how much a ±0.1 g weighing error moves the most affected element, and flags the ones to weigh carefully. A charging order lists when to add each material and at what temperature, with practice for each base metal (for example zinc added last to brass at 1050–1100 °C, Zr added to magnesium at 760–780 °C).
5. Spectro match (optional). Enter the bath weight and the spectrometer reading; the page gives the master alloy to add, or the base metal to dilute with, to bring the melt back into range or to target. An optional crucible capacity limits dilution.

If stock is short, the page says so and offers the largest casting possible at the exact composition, the extra material needed, or another master alloy.

## Assumptions

- Every gram charged ends up in the casting: no dross loss, 100% recovery. Practical correction adds metal yield and element recovery.
- Materials use typical commercial analyses, including the impurities in the base metal. Certificate values can replace them.
- Pick-up from the crucible or tools and dissolved hydrogen are not included.

## Method

wt%(E) = Σ mᵢ × cᵢ,E × r_E ÷ W, with Σ mᵢ = W ÷ Y

where mᵢ is the mass of material i, cᵢ,E the wt% of element E in it, r_E the recovery of E, W the casting weight and Y the metal yield (both r and Y are 1 in the ideal case). With one master alloy per element this reduces to m = W × target ÷ content; for 4% Cu from AlCu50 in 1000 g, 1000 × 0.04 ÷ 0.50 = 80 g. Because master alloys and the base metal also carry Fe and Si, all elements are solved together as a linear program (two-phase simplex in plain JavaScript). The largest casting that stock allows is found by bisection on W.

Alloy limits follow AA, BS 1490, EN 1706 and JIS designations for aluminium, UNS (CDA) and ASTM for copper, ASTM B86 for zinc, ASTM B93/B94 for magnesium, UNS and ASTM for nickel, and J-STD-006, ASTM B23, B32, B560 and B29 for tin and lead. Check them, and the material analyses, against your certificates and customer specification.

## Standard alloys

- Aluminium: 62 casting and wrought alloys (AA, BS 1490, EN 1706, JIS).
- Copper: C26000, C27000, C36000, C46400 brasses; C51000, C90700, C93200, C83600, C65500 bronzes; C95400, C95800 aluminium bronzes; C70600, C71500 copper-nickel; C17200 beryllium copper; C18150 Cu-Cr-Zr.
- Zinc: Zamak 3, 5, 2; ZA-8, ZA-12, ZA-27; Galfan.
- Magnesium: AZ91D, AM60B, AM50A, AZ31B, AZ81A, ZK60A.
- Nickel: Nickel 200, alloy 400, K-500, 600, 625, Nichrome 80/20.
- Tin: SAC305, Sn63Pb37, Sn99.3Cu0.7, Sn96.5Ag3.5, babbitt B23 grade 2, pewter B560.
- Lead: Pb-6Sb, Pb-Ca-Sn grid, Pb-2.5Sb, linotype, Pb60Sn40, chemical lead B29.

## Worked examples

The page includes five checked cases, three for aluminium, one for brass and one for Zamak 3. Example 1, Al-4Cu-0.5Mg in 1000 g from 99.9% aluminium: 80.00 g AlCu50, 5.01 g Mg ingot, 914.99 g aluminium, matching the hand calculation exactly. Examples 2 and 3 (Al-7Si-0.3Mg from 99.99% Al, Al-10Si-2Cu in 350 g from 99.7% Al) differ from the hand calculation by 0.07 g and 0.38 g because the base metal already carries some Si; the page shows that arithmetic. Example 4, Cu-30Zn in 1000 g from 99.9% copper: 300.02 g zinc SHG and 699.98 g copper. Example 5, Zamak 3 in 1000 g from 99.995% zinc: 40.00 g aluminium 99.99%, 0.40 g Mg ingot and 959.60 g zinc.

## Data sources

- The Aluminum Association, Designations and Chemical Composition Limits for Aluminum Alloys in the Form of Castings and Ingot ("Pink Sheets", rev. August 2025), and the "Teal Sheets" for wrought alloys, with EN 573-3.
- EN 1706 (castings); BS 1490:1988 (LM alloys, replaced by EN 1706); JIS H 5302:2006 (die castings) and JIS H 5202 (castings).
- EN 575:1995, Master alloys produced by melting, and supplier datasheets.
- ASTM B92 (magnesium ingot), ASTM B115 (copper cathode), ASTM B6 and EN 1179 (zinc); silicon metal trade grades 553, 441, 3303.
- Copper: CDA/UNS designations, ASTM B36, B103, B584, B122/B151. Zinc: ASTM B86, B240, B750. Magnesium: ASTM B93, B94, B107. Nickel: ASTM B162, B127/B164, B865, B168, B443. Tin and lead: IPC J-STD-006, ASTM B32, B23, B560, B29.
- IUPAC standard atomic weights; general foundry practice (e.g. ASM Handbook Vol. 15, Casting) for charging temperatures.

Material analyses are typical mid-range values within these specifications, not certificate data.

## Files

- `index.html` is the whole app (HTML, CSS and JavaScript, no build step). Inputs are saved in the browser's localStorage.
- `favicon.svg`, `vercel.json`, `.gitignore`.

## Run and deploy

Open `index.html` in a browser, or run `npx serve .`. On Vercel, import the GitHub repository with framework preset "Other" and no build command; each push to `main` redeploys.
