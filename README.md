# ChemCalc Lab 4.0

[Open ChemCalc](https://prasadbg17-star.github.io/ChemCalc/) · [Report a bug](https://github.com/prasadbg17-star/ChemCalc/issues)

ChemCalc is a chemistry practice tool for students. Download `index.html` and open it in a modern browser to work offline. Calculations and imported readings stay in the browser. Download your work before refreshing the page.

## Try a titration

Open **Titration** and select **Try example**. The built-in data match the optional [sample CSV](titration.csv). These are simulated readings.

The steepest interval runs from 9.8 to 10.2 mL. The pH rises from 4.6 to 9.4, giving a slope of 4.8 / 0.4 = 12 pH units per mL. The dashed line marks the midpoint, **10.0 mL**. Choose **Slopes CSV** to check each interval or **Print / Save PDF** for a printable view.

For your own curve, enter 5–1,000 rows of increasing volume in mL and corresponding pH. Use two numeric columns separated by commas or tabs, decimal points and an optional text header. Import files under 100 KB and 50,000 characters. Paste numbers without a header. Use **Graph plotter** for general data.

The estimate uses the largest absolute change in pH per volume increment. It supports rising and falling curves. It assumes one distinct jump, and noisy readings or uneven sampling can shift the estimate. A lone steep interval cannot prove an equivalence point. Check the plotted curve. Duplicate volumes, tied maxima and maxima at the data boundaries require review.

## Other tools

- **Graph plotter** offers connected points, scatter plots, linear regression with an intercept, R² and SVG download.
- **Equation balancer** checks atom counts for neutral reactions with one independent balance. Omit state symbols and ionic charges.
- **Molar mass** handles nested groups and hydrates using [CIAAW abridged atomic weights](https://ciaaw.org/abridged-atomic-weights.htm). Use CuSO4·5H2O for a hydrate.
- **Molarity, normality, solution mass, dilution, yield, pH, units and mass to moles** include worked examples. The pH tool assumes ideal dilute behaviour. Normality depends on the reaction.

## Test and contribute

Select **Run 12 checks** below the calculator. Expected result is 12 of 12. For a manual check, import the sample, verify 10 mL and open the slopes CSV. Repeat a volume to confirm validation catches it.

For bugs, include the tool, anonymised inputs, expected result, actual result and browser. For calculation changes, include a worked example and a regression test in the checks array in the HTML script. Test on a narrow screen as well as desktop. No build tools are required.

MIT licence. See [LICENSE](LICENSE).
