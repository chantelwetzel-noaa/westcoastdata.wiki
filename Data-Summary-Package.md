# Data availability

## Survey Data

### NWFSC West Coast Groundfish Survey

### NWFSC Hook and Line Survey
At present, data from the NWFSC Hook and Line (HKL) Survey are not available in a retrievable or usable form in the NWFSC data warehouse. These data can be obtained directly from John Harms (NWFSC). In previous assessment prioritization cycles, a processed summary of samples (e.g., length-weight, otoliths, fin clips) by species have been provided. However, for reproducibility, summarizing functions `get_hkl_samples()` have been created that work on the full NWFSC HKL Survey dataset.  This function will summarize and create output tables for each species included in the assessment prioritization.

### Maturity Samples
Maturity sample collection information is available in the data warehouse.  However, the data warehouse does not contain information detailing which samples have been read for maturity. This information needs to be obtained directly from Melissa Head (NWFSC). The maturity collections read and unread by species and source has been entered into a file called "maturity_reads.csv". At the start of the assessment prioritization process new collections need to be entered for the last two years and any samples that have been read in that period, those entries will need to be updated. This spreadsheet is then used to create data summary of collected maturity samples via the `get_maturity_samples()` function, which will create output tables for each species included in the assessment prioritization.

## Commercial BDS Data

## Recreational BDS Data
