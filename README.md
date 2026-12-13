# Architect Al

**Aluminium charge calculator.** Design the melt; Architect Al builds the charge.

Crafted by [Adnan Mahmood](https://adnan-mahmood.vercel.app/), 13 December 2026.


A single-page tool for aluminium foundries. It works out how many kg of each available material to charge so the final melt lands inside the composition ranges you set.

## How to use

1. **Final melt.** Pick the elements to control on the periodic table and set a min/max for each, or start from one of about 60 standard alloys (AA, BS 1490 LM, EN 1706, JIS, 5xxx, 6xxx, 7xxx, Al-Li, anode alloys). Enter the melt weight you want.
2. **Materials you have.** Add materials by their industry names (P1020, A356.0, ADC12, UBC, Tense, AlSi50, AlTi5B1, AlSr10, Si 553, Mg ingot…) and the kg available. Leave the quantity blank for "as much as needed", or tick "use all" to force a whole lot in. Each material uses a typical nominal analysis; open "Analysis" to enter a certificate or spectro value.
3. **What to charge.** The calculator returns the kg of each material and the predicted final composition, with aluminium as balance. If the target cannot be made from the listed materials, it says why and what to add or dilute with.

Melt loss (metal yield) and element recovery are under "Advanced" in step 2.

## How it calculates

Final % of each element = Σ (kg × element % × recovery) ÷ melt weight after dross. The material shares are solved as a linear program (two-phase simplex, written in plain JavaScript): every element must stay within its range, each material within its available quantity, and the mix is chosen closest to the middle of each range, using scrap and returns first and master alloys and additions only where needed.

## Caution

Alloy limits and material analyses are typical published values. Check limits against the standard or drawing your customer uses, and confirm the first heats with a spectrometer.

## Tech

- One static file: `index.html` (HTML, CSS and JavaScript, no build step, no dependencies).
- Fonts load from Google Fonts; everything else is self-contained.
- Inputs are saved in the browser's localStorage.

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Deploy on Vercel

1. Push this folder to a GitHub repository.
2. In Vercel, choose **Add New → Project**, import the repository.
3. Framework preset: **Other**. Leave the build command and output directory empty.
4. Deploy. Every push to the main branch redeploys automatically.
