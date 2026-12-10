# Project-2: Does losing p53 turn on PLK1?  

## Purpose
My program looks at if the gene PLK1 is effected by the loss of the gene p53 (TP53) in prostate cancer (PRAD), using tumour data.

## How to Run
Open the notebook in Google Colab, type your Sussex username into the setup cell and press run. The setup cell downloads the data, so no data needs uploading.

## Inputs and outputs
The input is a raw patient data file for notebook 1 and for notebook 2 and 3, they use a  clean expression table.

The output:
- A cleaned table, one row per sample, along with a dictionary of 6 numbers.
- A table of median expression for each cancer type
- A dictionary containing group sizes, medians, difference and Mann-Whitney U p-value for two groups.
- A figure comparing normal tissue, TP53 mutant and wild type tumours.
- A dictionary combing all these results into one verdict of up, down or no change.
- A table with mutant vs wild type comparison for every cancer type that has enough samples.

## Code design 

**Table 1** – `describe_cohort` counts patients with `nunique` on `patient_id` but counts samples as one per row, this is done as some patients can have multiple samples so this leaves one per patient.

**Comparing groups** – `compare_groups` is only wrote out once and used for both tumour vs normal and mutant vs wild-type tests, therefore the statistics are not repeated.

**The figure** – `plot_comparison` labels any tumour with an unknown TP53 status as "other" and leaves it out, so unknowns are not counted as wild-type.

**Missing values** – in `load_and_clean` I convert follow-up days, using a `try` and `except`, so that any value that does not work (like `--` or `not reported`) automatically becomes missing, instead of having to list every spelling of "missing".

## Testing 
- In Notebook 3 I separately calculated how many cancer types had at least 20 tumours for both groups, I then checked that the table had that many rows. This would catch if the minimum was not being applied.
- In notebook 3 I recalculated my first row of the table, just using the raw data. I then checked the difference to my output and the counts matched. This would catch any wrong differences or counting in my function.

## Answer for my data 
In prostate cancer (and 10 of the 11 other cancer types), when TP53 is mutated PLK1 goes up, fitting a proliferation gene which p53 would usually hold back, rather than a direct p53 target. 
