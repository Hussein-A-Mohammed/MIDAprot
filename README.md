# MIDAprot

Software for mass isotopomer distribution analysis (MIDA), fractional synthesis, and protein turnover from stable-isotope mass spectrometry data.

## Download MIDAprot 2.1.0

**[Windows x64 installer](https://github.com/Hussein-A-Mohammed/MIDAprot/releases/download/v2.1.0/MIDAprot-v2.1-Setup-x64.exe)** · [Windows portable ZIP](https://github.com/Hussein-A-Mohammed/MIDAprot/releases/download/v2.1.0/MIDAprot-v2.1-Windows-x64-Portable.zip) · [Release notes](https://github.com/Hussein-A-Mohammed/MIDAprot/releases/tag/v2.1.0)

Run the installer and launch MIDAprot from the Start menu, or extract the full portable ZIP and open `MIDAprot.exe`. Both include Python and the required libraries.

**Build from source** — [Windows source](https://github.com/Hussein-A-Mohammed/MIDAprot/releases/download/v2.1.0/MIDAprot_v2.1_Windows_Source.zip) · [macOS source](https://github.com/Hussein-A-Mohammed/MIDAprot/releases/download/v2.1.0/MIDAprot_v2.1_macOS_Source.zip)

Use the platform-specific ZIPs above for application code, templates and build instructions. The macOS build is untested. No compiled macOS app is included.

## Try Quick MIDA

You can check the calculator with alanine before loading any files.

1. Set **Study Type** to **IN_VIVO** and enter `A` in **Sequence**.
2. Select **Calc n**, then **Formula**. Expect a labile hydrogen count of **4** and the formula **C₃H₇NO₂**.
3. Enter `0.01` for body water enrichment (1%), set the isotopomer count to `3`, and leave **Exclude** blank.
4. Select **Calculate**. The expected EM2/EM1 ratio is approximately **0.050848**.

To check the inverse calculation, keep n at 4, select EM2 as the numerator and EM1 as the denominator, and enter `0.05085`. **Find p** should return approximately **1.00%**. Use **Plot p** to see where the measured ratio intersects the theoretical curve.

## Choose a workflow

| Workflow | Input | Results |
| --- | --- | --- |
| Standard MIDA · Skyline | Peptide quantification CSV and Sample Info workbook | Filtered peptide and protein workbook, summary workbook, and PDF report |
| Standard MIDA · Agilent MassHunter | One or more compound reports in `.xls` format and a Sample Info workbook | Converted CSV, filtered workbook, summary workbook, and PDF report |
| Custom MIDA | Molecule quantification CSV with formula and labile hydrogen count, plus a Sample Info workbook | Molecule-level results, summary workbook, and PDF report |
| GC-MS | Excel workbook with a `GCMS` sheet using the supplied template | Enrichment, MIDA-n, MIDA-P, and fractional labeling results where applicable |

Use the **Sample** sheet for study details, sample identifiers, and body water enrichment. Enter enrichment in the units shown in the field. For example, 1% is `1` in a **%BW** column and `0.01` in Quick MIDA’s **p** field. Review the **Parameters** sheet before running an analysis.

The **Run Log** shows processing stages and output locations. By default, Windows saves results under `%LOCALAPPDATA%\MIDAprot\Results`. You can choose a different output folder in the application.

## Quick MIDA and Quick FSR

**Find n** estimates the labile hydrogen count from known body water enrichment. **Find p** estimates body water enrichment from known n. Choose a single excess isotopomer abundance (EM) by setting the denominator to **None**, or choose two channels for a ratio. If more than one solution fits, inspect the candidate values and the plot.

**Isotopomers and exclusions** — Quick MIDA supports 2 to 20 isotopomers. A count of 9 covers M0 through M8. Enter `5` in **Exclude** to omit M5, or `2,5,7` to omit several ions. Retained ions keep their original numbers. Use the same retained ions when normalizing measured values and theoretical abundances.

**Calculate f** estimates the fraction newly synthesized. Choose the input that matches your data.

- **Areas** — Enter peak areas in M0 order, including positions for excluded ions. Choose a retained channel or **All**. The results show individual FS percentages and the average of the defined, retained estimates.
- **Direct EM** — Choose a channel and enter the measured excess as a fraction. For example, enter `0.0325` for 3.25% excess.

**Apply correction** uses the baseline and enriched envelope coverage, R(B) and R(E). With **All**, Quick FSR applies correction after averaging. For half-life, enter labeling time in **Days** or **Hours**. The calculation requires a fraction greater than 0 and less than 1.

## Batch calculators

Select an Excel workbook and choose a single EM channel, a ratio, or **All**. For a single channel, set the denominator to **None**.

- **MIDA-P** estimates body water enrichment. Include the molecular formula, n, `sorted_samples` and `Precursor Neutral Mass`. Individual ratios can use an existing measurement, channel columns or an M0-first `EIx` vector.
- **MIDA-n** estimates the labile hydrogen count. Include the molecular formula and body water enrichment as a fraction. Ratios are calculated directly from `EIx`.

**All** requires an M0-first `EIx` vector. It calculates every higher-ion/lower-ion pair. Four ions yield six ratios. Each input row stays on one row in the output worksheet, with measured ratios followed by the corresponding estimates.

Multiple solutions appear in one cell separated by ` / `. MIDA-P excludes ambiguous results from pivot averages. A blank estimate can indicate missing data or no solution. Filenames include the metric and local processing time.

## Post-processing

- **Filter** keeps peptide rows with a value in every sample’s `filtered_avg_f` column and recalculates protein results.
- **Combine** pools peptide rows from multiple workbooks, filters outliers, and rebuilds the protein summary. Select distinct inputs to avoid counting the same measurements twice.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| Sample names do not match | Compare subject, species, and timepoint or digest identifiers with the names derived from the report filenames. |
| MassHunter import fails | Check that the report is an `.xls` file and contains an **MS Spectral Peaks** section. |
| A selected EM channel is missing | Check the available channels. A workbook containing only EM0 through EM4 cannot supply EM5/EM4 from those columns. |
| The filtered workbook has only headers | Review the summary and Run Log to identify which filters removed the measurements. Check enrichment units, offset slope, and offset intercept. |
| Quick FSR reports f above 100% | Check the measured EM units, normalization, excluded ions, and precision of the input values. |
