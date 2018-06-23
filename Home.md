Welcome to the agebp wiki!

### Below is a description of the analysis of this data set (with corresponding scripts):
1. For each study, completed outlier analysis (**SVoutliers.R** and **DNDoutliers.R**).
   * Within each ROI, removed outliers using function **outlierCut.R**.
   * Determined which outliers were below white matter mean.

2. Run the clean and combine script (**combine_clean.R**) to combine two data sets, add full names of Hammers ROIs, and Study variable.

3. For each study, examine neuropsych data (**SVneuropsych.R** and **DNDneuropsych.R**) and create Table 1.

4. Examine average BPND and percent change per decade in BPND by ROI (**ageBPdescriptive.R**).

5. Analyze linear and quadratic fits (**ageBPanalysis.R**) and create tables for paper.

6. Create shiny app (**server.R** and **ui.R**)

7. Exploratory analyses between BPND,  affect, and cognition (**ageBPavineuro.R**).

