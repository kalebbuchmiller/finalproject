# Income and Hypertension in U.S. Adults, NHANES 2021 to 2023

## Abstract

Lower-income Americans live shorter lives than higher-income Americans,
and the gap has widened over time ([Chetty et al.
2016](#ref-Chetty2016)). Hypertension is one of the most common and
treatable pathways from economic disadvantage to cardiovascular disease
and early death ([Schultz et al. 2018](#ref-Schultz2018)). Using the
most recent NHANES cycle (2021 to 2023), accessed through the
Epiconnector Docker image, this vignette examines whether household
income (measured as the ratio of family income to the federal poverty
line) is associated with hypertension in U.S. adults. \[RESULTS: one to
two sentences with the main estimate, added after the regression step.\]
\[CONCLUSION: one sentence.\]

## Objectives

The objective of this analysis is to describe the relationship between
income and hypertension in U.S. adults aged 20 and older using NHANES
2021 to 2023. Specifically, I aim to:

1.  Describe the distribution of income and hypertension in the sample.
2.  Estimate how the probability of hypertension changes with income,
    before and after adjusting for age, sex, race and ethnicity, and
    education.
3.  Identify the main uncertainties in this estimate and what additional
    data or methods would address them.

This is a cross-sectional, descriptive analysis. It estimates an
association, not a causal effect.

## Description of data

| Item | Detail |
|----|----|
| Data source | National Health and Nutrition Examination Survey (NHANES), CDC National Center for Health Statistics |
| Cycle | 2021 to 2023 (table suffix `_L`) |
| Access method | nhanesA ([Ale et al. 2025](#ref-Ale2025)) inside the Epiconnector Docker image |
| Docker image | `epiconnector/nhanes-postgresql:0.14.0` |
| Image digest | `sha256:18df5684543d...daa89d9` |
| NHANES snapshot date | 2025-10-13 |
| R / nhanesA versions | 4.5.1 / 1.4.1 |
| Date accessed | 2026-12-18 |

### Labels

| Table | Contents | Variables used |
|----|----|----|
| `DEMO_L` | Demographics | `SEQN`, `RIDAGEYR`, `RIAGENDR`, `RIDRETH3`, `DMDEDUC2`, `INDFMPIR` |
| `BPXO_L` | Oscillometric blood pressure | `BPXOSY1`-`BPXOSY3`, `BPXODI1`-`BPXODI3` |
| `BPQ_L` | Blood pressure questionnaire | `BPQ020`, `BPQ150` |

Tables are linked by the respondent identifier `SEQN`. *This chart was
made with the assistance of Claude AI. It is proof-read and accurate.*

**Variable definitions**

- *Income*: family income-to-poverty ratio (`INDFMPIR`), the family’s
  income divided by the federal poverty guideline for its size; note
  that NHANES top-codes this value at 5, so a value of 5 means “5 or
  more times the poverty line.”
- *Hypertension:* average systolic blood pressure of 130 mmHg or higher,
  average diastolic of 80 mmHg or higher, or currently taking prescribed
  blood pressure medication, following the 2017 ACC/AHA guideline. Blood
  pressure is the mean of up to three oscillometric readings.
- *Covariates:* age (years), sex, race and ethnicity (6 categories), and
  education (5 categories).

The covariates were chosen in accordance with common confounders and
mediators of economic status and hypertension ([Brummett et al.
2011](#ref-Brummett2011)).

## Loading the data

How to get the NHANES tables

``` r

library(nhanesA)
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

How to get the NHANES tables

``` r

library(knitr)
dem1 <- nhanes("DEMO_L") |> select(SEQN, RIDAGEYR, RIAGENDR, RIDRETH3, DMDEDUC2, INDFMPIR)
bp1 <- nhanes("BPXO_L") |>
  mutate(sbp = rowMeans(across(c(BPXOSY1, BPXOSY2, BPXOSY3)), na.rm = TRUE),
    dbp = rowMeans(across(c(BPXODI1, BPXODI2, BPXODI3)), na.rm = TRUE),
    across(c(sbp, dbp), \(x) ifelse(is.nan(x), NA, x))
  ) |> select(SEQN, sbp, dbp)



bpq <- nhanes("BPQ_L") |> mutate(bp_med = case_when(
    BPQ150 =="Yes" ~1,
    BPQ150 == "No"  ~0,
    BPQ020 == "No"  ~0,   
    TRUE            ~NA_real_
  )) |> select(SEQN, bp_med)

nhanes1 <- dem1 |> left_join(bp1, by = "SEQN") |> left_join(bpq, by = "SEQN") |>
  mutate(htn = as.integer(sbp >= 130 | dbp >= 80 | bp_med == 1))
```

I pulled the three tables, averaged the blood pressure readings, and
combined them into one dataset by `SEQN`. Keep in mind that participants
who were never told they had high blood pressure weren’t asked about
medication, so I counted them as not taking it rather than as missing.

Getting a dataset

``` r

analytic <- nhanes1 |> filter(RIDAGEYR >= 20) |> filter(!is.na(htn), !is.na(INDFMPIR), !is.na(DMDEDUC2), !DMDEDUC2 %in% c("Refused", "Don't know"))

flow <- data.frame(
  Step = c("All NHANES 2021-2023 participants",
           "Aged 20 or older",
           "With hypertension status",
           "With income and education (our sample)"),
  N = c(nrow(nhanes1),
        sum(nhanes1$RIDAGEYR >= 20),
        sum(nhanes1$RIDAGEYR >= 20 & !is.na(nhanes1$htn)),
        nrow(analytic))
)
flow
```

                                        Step     N
    1      All NHANES 2021-2023 participants 11933
    2                       Aged 20 or older  7809
    3               With hypertension status  6444
    4 With income and education (our sample)  5515

The table shows how many participants remained after each step. I
limited the sample to adults aged 20 and older, since the education
variable is only collected for that age group, and dropped anyone
missing hypertension status, income, or education.

## Exploratory data analysis

create income categories

``` r

analytic$income_cat <- cut(analytic$INDFMPIR, breaks = c(0, 1, 2, 4, Inf),
  labels = c("Below poverty (<1)", "1 to <2", "2 to <4", "4 or more"),
  right = FALSE)
```

I chose to group income into groups with \<1 denoting below the poverty
line, 1-2 at one to two times the poverty line, two to four times, and
four or more times. My regression in the next section will use a
continuous ratio.

### Income

distribution

``` r

summary(analytic$INDFMPIR)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.
      0.000   1.420   2.820   2.922   5.000   5.000 

distribution

``` r

table(analytic$income_cat)
```

    Below poverty (<1)            1 to <2            2 to <4          4 or more
                   851               1134               1614               1916 

distribution

``` r

round(100* prop.table(table(analytic$income_cat)), 1)
```

    Below poverty (<1)            1 to <2            2 to <4          4 or more
                  15.4               20.6               29.3               34.7 

distribution

``` r

hist(analytic$INDFMPIR, breaks = 25, main = "Distribution of income-to-poverty ratio",
     xlab = "Family income / federal poverty line")
```

![](analysis_files/figure-html/income-summary-1.png)

The med income to poverty ratio was 2.82 (mean 2.92), and 15.4% of
participants lived below the poverty line.

20.6% had incomes one to two times the poverty line, 29.3% had two to
four times, and 34.7% had four or more times. Since anyone above 5 is
recorded at 5, there’s a big spike. At least a quarter of the sample
sits at thiss ceiling (the third quartile equals 5).

### Hypertension

hypertension prevalence and blood pressure

``` r

table(analytic$htn)
```

       0    1
    2285 3230 

hypertension prevalence and blood pressure

``` r

round(100*mean(analytic$htn), 1)
```

    [1] 58.6

hypertension prevalence and blood pressure

``` r

summary(analytic$sbp)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.     NAs
       70.0   110.7   120.7   123.0   132.7   232.3     413 

hypertension prevalence and blood pressure

``` r

summary(analytic$dbp)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.     NAs
      34.00   67.33   74.33   74.94   81.67  139.00     413 

Overall, 3,230 of 5,515 participants (58.6%) met the definition of
hypertension. Among participants with blood pressure measurements, mean
systolic blood pressure was 123.0 mmHg (median 120.7) and mean diastolic
was 74.9 mmHg (median 74.3).

Blood pressure readings were missing for 413 participants. They’re kept
as hypertensive since they reported being on medication.

### Hypertension by income

hypertension prevalence by income group

``` r

htn_by_income <- round(100*tapply(analytic$htn, analytic$income_cat, mean), 1)
htn_by_income
```

    Below poverty (<1)            1 to <2            2 to <4          4 or more
                  59.5               61.6               61.0               54.3 

hypertension prevalence by income group

``` r

barplot(htn_by_income,
        main = "Hypertension prevalence by income group",
        ylab = "Percent with hypertension", xlab = "Income to poverty ratio",
        ylim = c(0, 100))
```

![](analysis_files/figure-html/htn-by-income-1.png)

Hypertension prevalence was similar across the three lower income groups
(59.5% below poverty, 61.6% at one to two times the poverty line, and
61.0% at two to four times) and lower in the highest income group (54.3%
at four or more times the poverty line). This consistency across groups
is not what you would expect based on the literature.

### Characteristics by hypertension status

covariates by hypertension status

``` r

tapply(analytic$RIDAGEYR, analytic$htn, mean)
```

           0        1
    46.62670 60.53529 

covariates by hypertension status

``` r

round(100*prop.table(table(analytic$RIAGENDR, analytic$htn), margin= 2), 1)
```

                0    1
      Male   40.8 47.6
      Female 59.2 52.4

covariates by hypertension status

``` r

round(100*prop.table(table(analytic$RIDRETH3, analytic$htn), margin= 2), 1)
```

                                             0    1
      Mexican American                     7.8  5.4
      Other Hispanic                      10.8  8.4
      Non-Hispanic White                  60.5 61.2
      Non-Hispanic Black                   8.4 14.0
      Non-Hispanic Asian                   6.1  4.5
      Other Race - Including Multi-Racial  6.4  6.5

covariates by hypertension status

``` r

round(100*prop.table(table(analytic$DMDEDUC2, analytic$htn), margin = 2), 1)
```

                                                            0    1
      Less than 9th grade                                 3.3  5.1
      9-11th grade (Includes 12th grade with no diploma)  6.2  9.3
      High school graduate/GED or equivalent             18.0 23.3
      Some college or AA degree                          30.0 31.0
      College graduate or above                          42.5 31.3
      Don't know                                          0.0  0.0

covariates by hypertension status

``` r

tapply(analytic$INDFMPIR, analytic$htn, mean)
```

           0        1
    3.016053 2.856183 

Participants with hypertension were older on average (60.5 versus 46.6
years) and more likely to be male (47.6% vs 40.8%) or Non-Hispanic Black
(14.0% vs 8.4%). They were also less likely to have a college degree
(31.3% vs 42.5%) and had a slightly lower mean income/poverty ratio
(2.86 vs 3.02).

Because age, sex, race and ethnicity, and education are each related to
both income and blood pressure, they could distort the income
hypertension relationship ([Schultz et al. 2018](#ref-Schultz2018);
[Brummett et al. 2011](#ref-Brummett2011)). These are accounted for in
the regression below.

## Regression

I used linear regression with hypertension (0/1) as the outcome.

``` math
\begin{aligned}
Y_i = \beta_0 &+ \beta_1 X_{i1} + \beta_2 X_{i2} + \beta_3 I_{i1} \\
&+ \beta_4 I_{i2} + \beta_5 I_{i3} + \beta_6 I_{i4} + \beta_7 I_{i5} + \beta_8 I_{i6} \\
&+ \beta_9 I_{i7} + \beta_{10} I_{i8} + \beta_{11} I_{i9} + \beta_{12} I_{i10} + \varepsilon_i
\end{aligned}
```

where $`Y_i`$ is hypertension (1=yes), $`X_{i1}`$ is the income/poverty
ratio, $`X_{i2}`$ is age (years), $`I_{i1}`$ is an indicator for female
sex, $`I_{i2}`$ through $`I_{i6}`$ are indicators for Other Hispanic,
Non-Hispanic White, Non-Hispanic Black, Non-Hispanic Asian, and Other
Race including multiracial (reference: Mexican American), $`I_{i7}`$
through $`I_{i10}`$ are indicators for 9th to 11th grade, high school
graduate or GED, some college or AA degree, and college graduate or
above (reference: less than 9th grade), and i = 1…n.

regression models

``` r

m1<- lm(htn~INDFMPIR, data= analytic)
m2<- lm(htn~INDFMPIR + RIDAGEYR + RIAGENDR + RIDRETH3 + DMDEDUC2,
         data = analytic)

round(100*coef(m1)["INDFMPIR"], 2)
```

    INDFMPIR
       -1.42 

regression models

``` r

round(100*confint(m1)["INDFMPIR", ], 2)
```

     2.5 % 97.5 %
     -2.21  -0.64 

regression models

``` r

round(100*coef(m2)["INDFMPIR"], 2)
```

    INDFMPIR
       -0.47 

regression models

``` r

round(100*confint(m2)["INDFMPIR", ], 2)
```

     2.5 % 97.5 %
     -1.33   0.38 

regression models

``` r

summary(m2)
```

    Call:
    lm(formula = htn ~ INDFMPIR + RIDAGEYR + RIAGENDR + RIDRETH3 +
        DMDEDUC2, data = analytic)

    Residuals:
        Min      1Q  Median      3Q     Max
    -1.0836 -0.3822  0.1547  0.3403  0.8899

    Coefficients:
                                                                 Estimate
    (Intercept)                                                -0.0058735
    INDFMPIR                                                   -0.0047170
    RIDAGEYR                                                    0.0116254
    RIAGENDRFemale                                             -0.0595688
    RIDRETH3Other Hispanic                                      0.0093186
    RIDRETH3Non-Hispanic White                                  0.0290890
    RIDRETH3Non-Hispanic Black                                  0.1671827
    RIDRETH3Non-Hispanic Asian                                  0.0274905
    RIDRETH3Other Race - Including Multi-Racial                 0.0515240
    DMDEDUC29-11th grade (Includes 12th grade with no diploma)  0.0022444
    DMDEDUC2High school graduate/GED or equivalent              0.0003766
    DMDEDUC2Some college or AA degree                          -0.0242115
    DMDEDUC2College graduate or above                          -0.0953908
                                                               Std. Error t value
    (Intercept)                                                 0.0403851  -0.145
    INDFMPIR                                                    0.0043672  -1.080
    RIDAGEYR                                                    0.0003630  32.023
    RIAGENDRFemale                                              0.0121395  -4.907
    RIDRETH3Other Hispanic                                      0.0308895   0.302
    RIDRETH3Non-Hispanic White                                  0.0262439   1.108
    RIDRETH3Non-Hispanic Black                                  0.0301767   5.540
    RIDRETH3Non-Hispanic Asian                                  0.0361662   0.760
    RIDRETH3Other Race - Including Multi-Racial                 0.0340783   1.512
    DMDEDUC29-11th grade (Includes 12th grade with no diploma)  0.0363115   0.062
    DMDEDUC2High school graduate/GED or equivalent              0.0328406   0.011
    DMDEDUC2Some college or AA degree                           0.0325099  -0.745
    DMDEDUC2College graduate or above                           0.0335991  -2.839
                                                               Pr(>|t|)
    (Intercept)                                                 0.88437
    INDFMPIR                                                    0.28014
    RIDAGEYR                                                    < 2e-16 ***
    RIAGENDRFemale                                             9.51e-07 ***
    RIDRETH3Other Hispanic                                      0.76291
    RIDRETH3Non-Hispanic White                                  0.26773
    RIDRETH3Non-Hispanic Black                                 3.16e-08 ***
    RIDRETH3Non-Hispanic Asian                                  0.44722
    RIDRETH3Other Race - Including Multi-Racial                 0.13061
    DMDEDUC29-11th grade (Includes 12th grade with no diploma)  0.95072
    DMDEDUC2High school graduate/GED or equivalent              0.99085
    DMDEDUC2Some college or AA degree                           0.45646
    DMDEDUC2College graduate or above                           0.00454 **
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 0.445 on 5502 degrees of freedom
    Multiple R-squared:  0.186, Adjusted R-squared:  0.1843
    F-statistic: 104.8 on 12 and 5502 DF,  p-value: < 2.2e-16

Without adjusting, each one unit increase in the income poverty ratio
was associated with a 1.42 percentage point lower probability of
hypertension (95% CI -2.21 to -0.64). After adjusting for age, sex, race
and ethnicity, and education, the estimate shrank to 0.47 percentage
points (95% CI -1.33 to 0.38), and the confidence interval included
zero.

Among the covariates, each additional year of age was associated with a
1.16 percentage point higher probability of hypertension. Women had a
6.0 point lower probability than men, Non-Hispanic Black participants
had a 16.7 point higher probability than Mexican American participants,
and college graduates had a 9.5 point lower probability than those with
less than a 9th grade education.

## Interpretation

Every one unit increase in the income/poverty ratio corresponded to a
1.42 percentage point decrease. Across the full range that is a
difference of about 7 percentage points. After adjusting for age, sex,
race and ethnicity, and education, the estimate fell to 0.47 percentage
points, and its confidence interval included zero.

Most of the association can be explained by the covariates. Age was the
strongest predictor of hypertension, and education remained associated
after adjustment, with college graduates having a 9.5 point lower
probability than those with less than a 9th grade education. In this
sample, education appears to separate people by hypertension status more
clearly than income does, consistent with prior work showing that
different dimensions of socioeconomic status relate to blood pressure in
different ways ([Brummett et al. 2011](#ref-Brummett2011)).

These results are weaker than many earlier studies, which found a
consistent income gradient in hypertension ([Leng et al.
2015](#ref-Leng2015); [Schultz et al. 2018](#ref-Schultz2018)). One
reason may be the definition of hypertension. This analysis uses the
2017 ACC/AHA guideline, which lowered the threshold from 140/90 mmHg to
130/80 mmHg ([Whelton et al. 2018](#ref-Whelton2018)). Much of the
earlier literature used the 140/90 cutoff. The lower threshold
classifies more people as hypertensive at every income level, which
could make differences between income groups harder to detect.

Ale, Laha, Robert Gentleman, Christopher Endres, et al. 2025. “Enhancing
Statistical Analysis of Real World Data.” *Database : The Journal of
Biological Databases and Curation* (England) 2025 (January).
<https://doi.org/10.1093/database/baaf073>.

Brummett, Beverly H., Michael A. Babyak, Ilene C. Siegler, et al. 2011.
“Systolic Blood Pressure, Socioeconomic Status, and Biobehavioral Risk
Factors in a Nationally Representative US Young Adult Sample.”
*Hypertension (Dallas, Tex. : 1979)* (United States) 58 (2): 161–66.
<https://doi.org/10.1161/HYPERTENSIONAHA.111.171272>.

Chetty, Raj, Michael Stepner, Sarah Abraham, et al. 2016. “The
Association Between Income and Life Expectancy in the United States,
2001-2014.” *JAMA* (United States) 315 (16): 1750–66.
<https://doi.org/10.1001/jama.2016.4226>.

Leng, Bing, Yana Jin, Ge Li, Ling Chen, and Nan Jin. 2015.
“Socioeconomic Status and Hypertension: A Meta-Analysis.” *Journal of
Hypertension* (Netherlands) 33 (2): 221–29.
<https://doi.org/10.1097/HJH.0000000000000428>.

Schultz, William M., Heval M. Kelli, John C. Lisko, et al. 2018.
“Socioeconomic Status and Cardiovascular Outcomes: Challenges and
Interventions.” *Circulation* (United States) 137 (20): 2166–78.
<https://doi.org/10.1161/CIRCULATIONAHA.117.029652>.

Whelton, Paul K., Robert M. Carey, Wilbert S. Aronow, Donald E. Casey,
Karen J. Collins, et al. 2018. “2017
ACC/AHA/AAPA/ABC/ACPM/AGS/APhA/ASH/ASPC/NMA/PCNA Guideline for the
Prevention, Detection, Evaluation, and Management of High Blood Pressure
in Adults.” *Hypertension* 71 (6): e13–115.
<https://doi.org/10.1161/HYP.0000000000000065>.
