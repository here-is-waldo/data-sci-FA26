Massachusetts Highway Stops
================
Luca Odio
2026-12-10

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Go to the Stanford Open Policing Project page and download
    the Massachusetts State Police records in `Rds` format. Move the
    data to your `data` folder and match the `filename` to load the
    data.](#q1-go-to-the-stanford-open-policing-project-page-and-download-the-massachusetts-state-police-records-in-rds-format-move-the-data-to-your-data-folder-and-match-the-filename-to-load-the-data)
- [EDA](#eda)
  - [**q2** Do your “first checks” on the dataset. What are the basic
    facts about this
    dataset?](#q2-do-your-first-checks-on-the-dataset-what-are-the-basic-facts-about-this-dataset)
  - [**q3** Check the set of factor levels for `subject_race` and
    `raw_Race`. What do you note about overlap / difference between the
    two
    sets?](#q3-check-the-set-of-factor-levels-for-subject_race-and-raw_race-what-do-you-note-about-overlap--difference-between-the-two-sets)
  - [**q4** Check whether `subject_race` and `raw_Race` match for a
    large fraction of cases. Which of the two hypotheses above is most
    likely, based on your
    results?](#q4-check-whether-subject_race-and-raw_race-match-for-a-large-fraction-of-cases-which-of-the-two-hypotheses-above-is-most-likely-based-on-your-results)
  - [Visualization](#visualization)
    - [**q5** Compare the *arrest rate*—the fraction of total cases in
      which the subject was arrested—across different factors. Create as
      many visuals (or tables) as you need, but make sure to check the
      trends across all of the `subject` variables. Answer the questions
      under *observations*
      below.](#q5-compare-the-arrest-ratethe-fraction-of-total-cases-in-which-the-subject-was-arrestedacross-different-factors-create-as-many-visuals-or-tables-as-you-need-but-make-sure-to-check-the-trends-across-all-of-the-subject-variables-answer-the-questions-under-observations-below)
- [Modeling](#modeling)
  - [**q6** Run the following code and interpret the regression
    coefficients. Answer the the questions under *observations*
    below.](#q6-run-the-following-code-and-interpret-the-regression-coefficients-answer-the-the-questions-under-observations-below)
  - [**q7** Re-fit the logistic regression from q6 setting `"white"` as
    the reference level for `subject_race`. Interpret the the model
    terms and answer the questions
    below.](#q7-re-fit-the-logistic-regression-from-q6-setting-white-as-the-reference-level-for-subject_race-interpret-the-the-model-terms-and-answer-the-questions-below)
  - [**q8** Re-fit the model using a factor indicating the presence of
    contraband in the subject’s vehicle. Answer the questions under
    *observations*
    below.](#q8-re-fit-the-model-using-a-factor-indicating-the-presence-of-contraband-in-the-subjects-vehicle-answer-the-questions-under-observations-below)
  - [**q9** Go deeper: Pose at least one more question about the data
    and fit at least one more model in support of answering that
    question.](#q9-go-deeper-pose-at-least-one-more-question-about-the-data-and-fit-at-least-one-more-model-in-support-of-answering-that-question)
  - [Further Reading](#further-reading)

*Purpose*: In this last challenge we’ll focus on using logistic
regression to study a large, complicated dataset. Interpreting the
results of a model can be challenging—both in terms of the statistics
and the real-world reasoning—so we’ll get some practice in this
challenge.

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

*Background*: We’ll study data from the [Stanford Open Policing
Project](https://openpolicing.stanford.edu/data/), specifically their
dataset on Massachusetts State Patrol police stops.

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(broom)
```

# Setup

<!-- -------------------------------------------------- -->

### **q1** Go to the [Stanford Open Policing Project](https://openpolicing.stanford.edu/data/) page and download the Massachusetts State Police records in `Rds` format. Move the data to your `data` folder and match the `filename` to load the data.

*Note*: An `Rds` file is an R-specific file format. The function
`readRDS` will read these files.

``` r
## TODO: Download the data, move to your data folder, and load it
filename <- "./data/MA_Open_Policing_Project_data.rds"
df_data <- readRDS(filename)
```

# EDA

<!-- -------------------------------------------------- -->

### **q2** Do your “first checks” on the dataset. What are the basic facts about this dataset?

``` r
head(df_data)
```

    ## # A tibble: 6 × 24
    ##   raw_row_number date       location      county_name   subject_age subject_race
    ##   <chr>          <date>     <chr>         <chr>               <int> <fct>       
    ## 1 1              2007-06-06 MIDDLEBOROUGH Plymouth Cou…          33 white       
    ## 2 2              2007-06-07 SEEKONK       Bristol Coun…          36 white       
    ## 3 3              2007-06-07 MEDFORD       Middlesex Co…          56 white       
    ## 4 4              2007-06-07 MEDFORD       Middlesex Co…          37 white       
    ## 5 5              2007-06-07 EVERETT       Middlesex Co…          22 hispanic    
    ## 6 6              2007-06-07 MEDFORD       Middlesex Co…          34 white       
    ## # ℹ 18 more variables: subject_sex <fct>, type <fct>, arrest_made <lgl>,
    ## #   citation_issued <lgl>, warning_issued <lgl>, outcome <fct>,
    ## #   contraband_found <lgl>, contraband_drugs <lgl>, contraband_weapons <lgl>,
    ## #   contraband_alcohol <lgl>, contraband_other <lgl>, frisk_performed <lgl>,
    ## #   search_conducted <lgl>, search_basis <fct>, reason_for_stop <chr>,
    ## #   vehicle_type <chr>, vehicle_registration_state <fct>, raw_Race <chr>

``` r
names(df_data)
```

    ##  [1] "raw_row_number"             "date"                      
    ##  [3] "location"                   "county_name"               
    ##  [5] "subject_age"                "subject_race"              
    ##  [7] "subject_sex"                "type"                      
    ##  [9] "arrest_made"                "citation_issued"           
    ## [11] "warning_issued"             "outcome"                   
    ## [13] "contraband_found"           "contraband_drugs"          
    ## [15] "contraband_weapons"         "contraband_alcohol"        
    ## [17] "contraband_other"           "frisk_performed"           
    ## [19] "search_conducted"           "search_basis"              
    ## [21] "reason_for_stop"            "vehicle_type"              
    ## [23] "vehicle_registration_state" "raw_Race"

``` r
summary(df_data)
```

    ##    raw_row_number         date                 location      
    ##  Length   :3416238   Min.   :2007-01-01   Length   :3416238  
    ##  N.unique :3416238   1st Qu.:2009-04-22   N.unique :    350  
    ##  N.blank  :      0   Median :2011-07-08   N.blank  :      0  
    ##  Min.nchar:      1   Mean   :2011-07-16   Min.nchar:      3  
    ##  Max.nchar:      7   3rd Qu.:2013-08-27   Max.nchar:     18  
    ##                      Max.   :2015-12-31   NAs      :   6666  
    ##                                                              
    ##     county_name       subject_age                     subject_race    
    ##  Length   :3416238   Min.   :10.00    asian/pacific islander: 166842  
    ##  N.unique :     14   1st Qu.:25.00    black                 : 351610  
    ##  N.blank  :      0   Median :34.00    hispanic              : 338317  
    ##  Min.nchar:     12   Mean   :36.47    white                 :2529780  
    ##  Max.nchar:     17   3rd Qu.:46.00    other                 :  11008  
    ##  NAs      :   6666   Max.   :94.00    unknown               :  17017  
    ##                      NAs    :158006   NAs                   :   1664  
    ##  subject_sex              type         arrest_made     citation_issued
    ##  male  :2362238   pedestrian:      0   Mode :logical   Mode :logical  
    ##  female:1038377   vehicular :3416238   FALSE:3323303   FALSE:1244039  
    ##  NAs   :  15623                        TRUE :92019     TRUE :2171283  
    ##                                        NAs  :916       NAs  :916      
    ##                                                                       
    ##                                                                       
    ##                                                                       
    ##  warning_issued      outcome        contraband_found contraband_drugs
    ##  Mode :logical   warning :1146078   Mode :logical    Mode :logical   
    ##  FALSE:2269244   citation:2171283   FALSE:28256      FALSE:36296     
    ##  TRUE :1146078   summons :      0   TRUE :27474      TRUE :19434     
    ##  NAs  :916       arrest  :  92019   NAs  :3360508    NAs  :3360508   
    ##                  NAs     :   6858                                    
    ##                                                                      
    ##                                                                      
    ##  contraband_weapons contraband_alcohol contraband_other frisk_performed
    ##  Mode :logical      Mode :logical      Mode :logical    Mode :logical  
    ##  FALSE:53237        FALSE:3400070      FALSE:51708      FALSE:51029    
    ##  TRUE :2493         TRUE :16168        TRUE :4022       TRUE :3602     
    ##  NAs  :3360508                         NAs  :3360508    NAs  :3361607  
    ##                                                                        
    ##                                                                        
    ##                                                                        
    ##  search_conducted         search_basis      reason_for_stop   
    ##  Mode :logical    k9            :      0   Length   :3416238  
    ##  FALSE:3360508    plain view    :      0   N.unique :      7  
    ##  TRUE :55730      consent       :   6903   N.blank  :      0  
    ##                   probable cause:  25898   Min.nchar:      5  
    ##                   other         :  18228   Max.nchar:     24  
    ##                   NAs           :3365209   NAs      :1659589  
    ##                                                               
    ##     vehicle_type     vehicle_registration_state      raw_Race      
    ##  Length   :3416238   MA     :3053713            Length   :3416238  
    ##  N.unique :      7   CT     :  82906            N.unique :      8  
    ##  N.blank  :      0   NY     :  69059            N.blank  :      0  
    ##  Min.nchar:      2   NH     :  51514            Min.nchar:      1  
    ##  Max.nchar:     11   RI     :  39375            Max.nchar:     45  
    ##  NAs      :   4963   (Other): 109857            NAs      :   1664  
    ##                      NAs    :   9814

**Observations**:

- What are the basic facts about this dataset?
  - This is police data from Massachusetts documenting traffic stops.
  - There are 24 variables. Based on the number of NA’s, some of the
    data is collected more consistently (ex. location, county, date,
    outcome, etc) than others (ex. reason for stop, contraband found,
    drug contraband, frisk performed)
  - This is a large data set – 3,416,238 rows – spanning eight years
    (2007-01-01 to 2015-12-31)

Note that we have both a `subject_race` and `race_Raw` column. There are
a few possibilities as to what `race_Raw` represents:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

Let’s try to distinguish between these two possibilities.

### **q3** Check the set of factor levels for `subject_race` and `raw_Race`. What do you note about overlap / difference between the two sets?

``` r
## TODO: Determine the factor levels for subject_race and raw_Race

df_data %>%
  pull(subject_race) %>%
  unique() %>%
  levels()
```

    ## [1] "asian/pacific islander" "black"                  "hispanic"              
    ## [4] "white"                  "other"                  "unknown"

``` r
# levels() returns "NULL" because this column has data type chr
df_data %>%
  pull(raw_Race) %>%
  unique() 
```

    ## [1] "White"                                        
    ## [2] "Hispanic"                                     
    ## [3] "Black"                                        
    ## [4] "Asian or Pacific Islander"                    
    ## [5] "Middle Eastern or East Indian (South Asian)"  
    ## [6] "American Indian or Alaskan Native"            
    ## [7] NA                                             
    ## [8] "None - for no operator present citations only"
    ## [9] "A"

``` r
# investigating the category "A" for raw_Race
df_data %>% 
  filter(raw_Race == "A") %>%
  glimpse()
```

    ## Rows: 2
    ## Columns: 24
    ## $ raw_row_number             <chr> "1635091", "3052559"
    ## $ date                       <date> 2011-04-11, 2014-12-11
    ## $ location                   <chr> "BEDFORD", "AUBURN"
    ## $ county_name                <chr> "Middlesex County", "Worcester County"
    ## $ subject_age                <int> NA, NA
    ## $ subject_race               <fct> other, other
    ## $ subject_sex                <fct> NA, NA
    ## $ type                       <fct> vehicular, vehicular
    ## $ arrest_made                <lgl> FALSE, FALSE
    ## $ citation_issued            <lgl> TRUE, FALSE
    ## $ warning_issued             <lgl> FALSE, TRUE
    ## $ outcome                    <fct> citation, warning
    ## $ contraband_found           <lgl> NA, NA
    ## $ contraband_drugs           <lgl> NA, NA
    ## $ contraband_weapons         <lgl> NA, NA
    ## $ contraband_alcohol         <lgl> FALSE, FALSE
    ## $ contraband_other           <lgl> NA, NA
    ## $ frisk_performed            <lgl> NA, NA
    ## $ search_conducted           <lgl> FALSE, FALSE
    ## $ search_basis               <fct> NA, NA
    ## $ reason_for_stop            <chr> "SeatBelt", NA
    ## $ vehicle_type               <chr> "91", "66"
    ## $ vehicle_registration_state <fct> NA, NA
    ## $ raw_Race                   <chr> "A", "A"

``` r
# this is potentially a mis-entry of "NA"?
```

**Observations**:

- What are the unique values for `subject_race`?
  - asian/pacific islander, black, hispanic, white, other, NA, unknown
- What are the unique values for `raw_Race`?
  - White, Hispanic, Black, Asian or Pacific Islander, Middle Eastern or
    East Indian (South Asian), American Indian or Alaskan Native, NA,
    None - for no operator present citations only, A
- What is the overlap between the two sets?
  - The sets share values: Asian or Pacific Islander, Black, Hispanic,
    and White. Additionally, there are NA values in both sets.
- What is the difference between the two sets?
  - `subject_race` includes the categories “other” and “unknown”, which
    `raw_Race` does not have. `raw_Race` has “None - for no operator
    present citations only”, which does not capture the same
    information.
  - Additionally, `raw_Race` has categories for “Middle Eastern or East
    Indian (South Asian),” “American Indian or Alaskan Native,”, and
    “A.”
  - `raw_Race` has more formal categories, covering more values, with
    proper punctuation. These values may come from formal survey
    responses.

### **q4** Check whether `subject_race` and `raw_Race` match for a large fraction of cases. Which of the two hypotheses above is most likely, based on your results?

*Note*: Just to be clear, I’m *not* asking you to do a *statistical*
hypothesis test.

``` r
## TODO: Devise your own way to test the hypothesis posed above.

df_data_q4 <- df_data %>%
  mutate(
    subject_race_mod = as.character(subject_race) %>%
    recode(
      "asian/pacific islander" = "Asian or Pacific Islander",
      "black" = "Black",
      "hispanic" = "Hispanic",
      "white" = "White"
  ))

num_matches <- df_data_q4 %>%
  summarise(
    num_matches = sum(
      (raw_Race == subject_race_mod) | 
        (is.na(raw_Race) & is.na(subject_race_mod)),
      na.rm = TRUE
  ))

percent_matching <- (num_matches / nrow(df_data)) * 100
percent_matching
```

    ##   num_matches
    ## 1    97.29015

**Observations**

Between the two hypotheses:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

which is most plausible, based on your results?

- My results indicated a 97% match between the two sets, which suggests
  that `race_Raw` is an unprocessed version of `subject_race`. It is
  unlikely that the racial distribution of officers conducting traffic
  stops so closely matches the the racial distribution of the subjects
  of the traffic stops.

## Visualization

<!-- ------------------------- -->

### **q5** Compare the *arrest rate*—the fraction of total cases in which the subject was arrested—across different factors. Create as many visuals (or tables) as you need, but make sure to check the trends across all of the `subject` variables. Answer the questions under *observations* below.

(Note: Create as many chunks and visuals as you need)

``` r
# plot arrest rate vs subject age
df_data %>%
  group_by(subject_age) %>%
  summarise(
    total_stops = n(),
    arrests = sum(arrest_made == TRUE, na.rm = TRUE),
    arrest_rate = arrests / total_stops
  ) %>%
  ggplot(aes(
    x = subject_age,
    y = arrest_rate
  )) +
  geom_col() +
  labs(
    title = "Arrest Rate by Subject Age",
    x = "Subject Age",
    y = "Proportion Arrested"
  ) 
```

    ## Warning: Removed 1 row containing missing values or values outside the scale range
    ## (`geom_col()`).

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

``` r
df_data %>%
  group_by(subject_age) %>%
  summarise(
    total_stops = n(),
    arrests = sum(arrest_made == TRUE, na.rm = TRUE),
    arrest_rate = arrests / total_stops
  ) %>%
  arrange(desc(subject_age))
```

    ## # A tibble: 86 × 4
    ##    subject_age total_stops arrests arrest_rate
    ##          <int>       <int>   <int>       <dbl>
    ##  1          94           5       0     0      
    ##  2          93          17       0     0      
    ##  3          92          45       1     0.0222 
    ##  4          91          63       0     0      
    ##  5          90         125       1     0.008  
    ##  6          89         175       0     0      
    ##  7          88         283       2     0.00707
    ##  8          87         440       0     0      
    ##  9          86         545       1     0.00183
    ## 10          85         696       4     0.00575
    ## # ℹ 76 more rows

``` r
# plot arrest rate vs subject age
df_data %>%
  group_by(subject_sex) %>%
  summarise(
    total_stops = n(),
    arrests = sum(arrest_made == TRUE, na.rm = TRUE),
    arrest_rate = arrests / total_stops
  ) %>%
  ggplot(aes(
    x = as.factor(subject_sex),
    y = arrest_rate
  )) +
  geom_col() +
  labs(
    title = "Arrest Rate by Subject Sex",
    x = "Subject Sex",
    y = "Proportion Arrested"
  ) +
  scale_x_discrete(labels = c("Male", "Female", "NA"))
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->

``` r
df_data %>%
  group_by(subject_sex) %>%
  summarise(
    total_stops = n(),
    arrests = sum(arrest_made == TRUE, na.rm = TRUE),
    arrest_rate = arrests / total_stops
  ) 
```

    ## # A tibble: 3 × 4
    ##   subject_sex total_stops arrests arrest_rate
    ##   <fct>             <int>   <int>       <dbl>
    ## 1 male            2362238   75920     0.0321 
    ## 2 female          1038377   16005     0.0154 
    ## 3 <NA>              15623      94     0.00602

``` r
# plot arrest rate vs subject race
df_data %>%
  group_by(subject_race) %>%
  summarise(
    total_stops = n(),
    arrests = sum(arrest_made == TRUE, na.rm = TRUE),
    arrest_rate = arrests / total_stops
  ) %>%
  ggplot(aes(
    x = as.factor(subject_race),
    y = arrest_rate
  )) +
  geom_col() +
  labs(
    title = "Arrest Rate by Subject Race",
    x = "Subject Race",
    y = "Proportion Arrested"
  ) 
```

![](c12-policing-assignment_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

``` r
df_data %>%
  group_by(subject_race) %>%
  summarise(
    total_stops = n(),
    arrests = sum(arrest_made == TRUE, na.rm = TRUE),
    arrest_rate = arrests / total_stops
  ) %>%
  arrange(desc(arrest_rate))
```

    ## # A tibble: 7 × 4
    ##   subject_race           total_stops arrests arrest_rate
    ##   <fct>                        <int>   <int>       <dbl>
    ## 1 hispanic                    338317   20085     0.0594 
    ## 2 black                       351610   12225     0.0348 
    ## 3 other                        11008     310     0.0282 
    ## 4 <NA>                          1664      42     0.0252 
    ## 5 white                      2529780   56540     0.0223 
    ## 6 asian/pacific islander      166842    2748     0.0165 
    ## 7 unknown                      17017      69     0.00405

**Observations**:

- How does `arrest_rate` tend to vary with `subject_age`?
  - The highest arrest rate is for 15 year olds (~10%). In general,
    there is a spike in arrest rates for teenagers. The rest of the data
    is roughly a right skew distribution, with a moderate peak (~3%)
    around 28. There is a spike at 94 years old (~2.2%), but this is
    likely due to the comparatively low number of stops for subjects at
    this age. Thus, a single arrest has an outsized impact on the arrest
    rate.
- How does `arrest_rate` tend to vary with `subject_sex`?
  - The arrest rate for males (3.2%) is roughly double that of females
    (1.5%). For the stops without subject sex data (NA), the arrest rate
    was even lower, at 0.06%.
- How does `arrest_rate` tend to vary with `subject_race`?
  - The “White,” “Other,” and “NA” categories have similar arrest rates,
    at 2.2%, 2.8%, and 2.5%, respectively. The highest arrest rate is 6%
    for Hispanics, which is ~1.7x the arrest rate of the runner up
    (3.4%) for Black folks. The lowest arrest rate for a specific race
    is 1.6% for Asian or Pacific Islanders.

# Modeling

<!-- -------------------------------------------------- -->

We’re going to use a model to study the relationship between `subject`
factors and arrest rate, but first we need to understand a bit more
about *dummy variables*

### **q6** Run the following code and interpret the regression coefficients. Answer the the questions under *observations* below.

``` r
## NOTE: No need to edit; inspect the estimated model terms.
fit_q6 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q6 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.67    0.0132      -202.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_racehispanic   0.513   0.0119        43.3 0        
    ## 4 subject_racewhite     -0.380   0.0103       -37.0 3.12e-299
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` levels are included in fitting the model?
  - White, Black, and Hispanic.
- Which `subject_race` levels have terms in the model?
  - Hispanic and White.

You should find that each factor in the model has a level *missing* in
its set of terms. This is because R represents factors against a
*reference level*: The model treats one factor level as “default”, and
each factor model term represents a change from that “default” behavior.
For instance, the model above treats `subject_sex==male` as the
reference level, so the `subject_sexfemale` term represents the *change
in probability* of arrest due to a person being female (rather than
male).

The this reference level approach to coding factors is necessary for
[technical
reasons](https://www.andrew.cmu.edu/user/achoulde/94842/lectures/lecture10/lecture10-94842.html#why-is-one-of-the-levels-missing-in-the-regression),
but it complicates interpreting the model results. For instance; if we
want to compare two levels, neither of which are the reference level, we
have to consider the difference in their model coefficients. But if we
want to compare all levels against one “baseline” level, then we can
relevel the data to facilitate this comparison.

By default `glm` uses the first factor level present as the reference
level. Therefore we can use
`mutate(factor = fct_relevel(factor, "desired_level"))` to set our
`"desired_level"` as the reference factor.

### **q7** Re-fit the logistic regression from q6 setting `"white"` as the reference level for `subject_race`. Interpret the the model terms and answer the questions below.

``` r
## TODO: Re-fit the logistic regression, but set "white" as the reference
## level for subject_race

fit_q7 <- 
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      mutate(subject_race = fct_relevel(subject_race, "white")) %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q7 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -3.05    0.0109      -279.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_raceblack      0.380   0.0103        37.0 3.12e-299
    ## 4 subject_racehispanic   0.893   0.00859      104.  0        
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` level has the highest probability of being
  arrested, according to this model? Which has the lowest probability?
  - `subject_race` Hispanic has the highest probability of being
    arrested, with an estimate of 0.89. `subject_race` White has the
    lowest probability of being arrested, since it is the baseline (0),
    and there are no negative racial estimates.
- What could explain this difference in probabilities of arrest across
  race? List **multiple** possibilities.
  - The police initiating the stops may be harsher to Hispanic
    individuals than other races for similar infractions.
  - It may be that the reasons for traffic stops for Hispanics are
    typically more serious.
  - It may be that the search rate on Hispanic vehicles is higher, which
    results in more arrests.
  - It may be that there is a part of MA with a disproportionate number
    of consistently reckless Hispanic drivers.
- Look at the set of variables in the dataset; do any of the columns
  relate to a potential explanation you listed?
  - Yes, the contraband, “`search_conducted`” and “`reason_for_stop`”
    variables connect to some of my potential explanations.

One way we can explain differential arrest rates is to include some
measure indicating the presence of an arrestable offense. We’ll do this
in a particular way in the next task.

### **q8** Re-fit the model using a factor indicating the presence of contraband in the subject’s vehicle. Answer the questions under *observations* below.

``` r
## TODO: Repeat the modeling above, but control for whether contraband was found
## during the police stop

fit_q8 <- 
  glm(
    formula = 
      arrest_made ~ subject_age + subject_race + subject_sex + contraband_found,
    data = df_data %>%
      mutate(subject_race = fct_relevel(subject_race, "white")) %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q8 %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -1.72    0.0339      -50.8  0        
    ## 2 subject_age            0.0225  0.000866     26.0  2.19e-149
    ## 3 subject_raceblack     -0.0511  0.0270       -1.90 5.80e-  2
    ## 4 subject_racehispanic   0.221   0.0237        9.31 1.32e- 20
    ## 5 subject_sexfemale     -0.306   0.0257      -11.9  1.06e- 32
    ## 6 contraband_foundTRUE   0.609   0.0192       31.7  4.29e-221

**Observations**:

- How does controlling for found contraband affect the `subject_race`
  terms in the model?
  - The coefficient for Black subjects changed from 0.379, a positive
    correlation, to -0.05, a slight negative correlation. The standard
    error is larger (~0.01 -\> ~0.027), with a p-value of 0.058, just
    above 0.05, the standard threshold for rejecting the null
    hypothesis.
  - The coefficient for Hispanic subjects also decreased, going from
    0.89 to 0.22, but remained positive. While the standard error
    increased (~0.01 -\> 0.023), the p-value, 0.013, is fairly well
    below the standard 0.05 threshold.
- What does the *finding of contraband* tell us about the stop? What
  does it *not* tell us about the stop?
  - This model suggests that, controlling for the discovery of
    contraband, Black subjects are slightly less likely to be arrested
    during stops as compared to the model’s baseline, White subjects.
    However, we may not be able to conclusively reject the null
    hypothesis for this relationship.
  - The model suggests that Hispanic subjects are more likely to be
    arrested than White and Black subjects, even accounting for the
    discovery of contraband.
  - Understanding how the finding of contraband correlates with the
    arrest rate in the data is useful, however, it does not tell us
    about things like whether the initial stop was justified, whether
    the search of the vehicle was justified, or whether the search was
    conducted properly.

### **q9** Go deeper: Pose at least one more question about the data and fit at least one more model in support of answering that question.

``` r
fit_q9 <- 
  glm(
    formula = 
      arrest_made ~ subject_age + subject_race + subject_sex + contraband_found,
    data = df_data %>%
      mutate(subject_race = fct_relevel(subject_race, "white")) %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic"),
        is.na(reason_for_stop)
      ),
    family = "binomial"
  )

fit_q9 %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -1.49     0.0406     -36.7  3.03e-294
    ## 2 subject_age            0.0208   0.00103     20.3  2.71e- 91
    ## 3 subject_raceblack     -0.0937   0.0319      -2.94 3.26e-  3
    ## 4 subject_racehispanic   0.150    0.0277       5.42 5.88e-  8
    ## 5 subject_sexfemale     -0.292    0.0300      -9.73 2.16e- 22
    ## 6 contraband_foundTRUE   0.635    0.0227      28.0  5.16e-173

**Observations**:

- When the reason for a stop is not recorded, how does `subject_race` to
  the probability of being arrested?
  - If the “NA” response in the `reason_for_stop` category reflects more
    of an “other” response, or the lumping alternate reasons, or has a
    pattern of use that I do not know, then these results may not be
    accurate.

  - When examining only the data where the `reason_for_stop` is “NA,”
    the model reflects similar estimates to q8.

    There appears to be a similarly strong relationship between the
    finding of contraband an arrests – 0.608 in q8, 0.635 in q9. Black
    subjects have a stronger negative correlation – -0.05 in q8 to -0.09
    in q9 – but with a statistically significant p-value of 0.003.
    Hispanic subjects have a weaker, but still statistically significant
    positive correlation of 0.15 (previously 0.22).

## Further Reading

<!-- -------------------------------------------------- -->

- Stanford Open Policing Project
  [findings](https://openpolicing.stanford.edu/findings/).
