c13-compiled
================
Jake Hamilton & Luca Odio
2026-12-10

- [Data Science Final Project: Investigating Historical Trends in
  Documented Catholic
  Miracles](#data-science-final-project-investigating-historical-trends-in-documented-catholic-miracles)
  - [Data Exploration](#data-exploration)
- [Miracles vs World Prosperity](#miracles-vs-world-prosperity)
  - [The Influence of the Papacy:](#the-influence-of-the-papacy)
  - [The Spike of 1954](#the-spike-of-1954)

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
library(dplyr)
library(maps)
```

    ## Warning: package 'maps' was built under R version 4.6.2

    ## 
    ## Attaching package: 'maps'
    ## 
    ## The following object is masked from 'package:purrr':
    ## 
    ##     map

``` r
library(viridis)
```

    ## Warning: package 'viridis' was built under R version 4.6.2

    ## Loading required package: viridisLite
    ## 
    ## Attaching package: 'viridis'
    ## 
    ## The following object is masked from 'package:maps':
    ## 
    ##     unemp

## Data Science Final Project: Investigating Historical Trends in Documented Catholic Miracles

In this project we explored a data set of documented claims of Catholic
miracles, and investigated several historical factors as it related to
trends in the data.

**Data Set Background:**

For this project we used a
[tidytuesday](https://github.com/rfordatascience/tidytuesday/tree/main/data/2026/2026-12-01 "Link to data set repository")
data set (publicly available through the tidytuesday github) curated by
[Tony
Galvan](https://github.com/gdatascience-acorns "Link to github user profile").
The data was scraped from three primary source websites:
[MiracleHunter.com](https://www.miraclehunter.com/), the [Carlo Acutis
Eucharistic Miracles Exhibition](https://www.miracolieucaristici.org/),
and the [Official Lourdes Sanctuary](https://www.lourdes-france.com/)
and spans 1 to 2018 CE.

The data is not a comprehensive list of all Catholic miracles. The data
set contains only documented miracles of six discrete categories, as
captured across three sources. Miracles unreported, undocumented,
otherwise categorized, or lost to time are not captured. However, this
data provides a general sense of historical patterns and trends.

The data contains the following variables:

| Variable name | Data type | Description |
|----|----|----|
| event_id | character | Unique identifier combining category prefix and sequence number (e.g., MAR_0001, EUC_1500). |
| category | character | Type of miracle: Marian Apparition, Eucharistic Miracle, Miraculous Image, Incorrupt Body, Lourdes Healing, or Stigmata. |
| year | double | Year the event occurred (or death year for incorrupt bodies). |
| century | double | Century number derived from year (e.g., 13 = 1200s). |
| city | character | City or locality where the event occurred. |
| country | character | Country where the event occurred (normalized to modern names). |
| person_involved | character | Name of the visionary, stigmatic, saint, or healed person (NA for Eucharistic miracles where no individual is named). |
| title | character | Devotional title associated with the event (e.g., “Our Lady of Guadalupe”); primarily for Marian apparitions and miraculous images. |
| details | character | Full description text as scraped from the source website. |
| approval_status | character | Official Church ruling: Approved, No decision, Negative decision, Under investigation, or Approved (medically inexplicable) for Lourdes. |
| source_reference | character | Website the data was scraped from: miraclehunter.com, miracolieucaristici.org, or lourdes-france.com. |

*Note:* The table is taken directly from the tidytuesday “Data
Dictionary” included in the repository readme file. Link:
<https://github.com/rfordatascience/tidytuesday/blob/main/data/2026/2026-12-01/readme.md>

The decision regarding the legitimacy of the miracle, or a description
of the response to the miracle. <u>Not a binary variable</u> – there are
several types of approval, negative decisions, and non-decisions.

In addition to the tidytuesday data, we downloaded two other data sets
for information on papal terms and historical prosperity.

``` r
# catholic miracles data (tidytuesday github)
url_miracles <- 'https://raw.githubusercontent.com/rfordatascience/tidytuesday/main/data/2026/2026-12-01/catholic_miracles.csv'

# Local files. Download for yourself.

# papacy data 
# file: https://www.theguardian.com/news/datablog/2013/feb/13/popes-full-list#data
# source: http://www.ecatholic2000.com/papal/pope.shtml
filename_popes <- "./data/papacy_data.csv"

# World GDP per person (2011 dollars) from the Maddison Project Database 2023. Data 
# before 1820 is sparse and usually an educated guess.
filename_GDP <- "./data/world_gdp_data.csv"

# import the data
df_miracles <- readr::read_csv(url_miracles, show_col_types = FALSE)
df_popes <- read_csv(filename_popes, show_col_types = FALSE)
df_world_gdp <- read_csv(filename_GDP, show_col_types = FALSE)
```

**Complexities Due to the Data**

There were only 6 miracles categories used in this data set. While the 6
used are generally accepted by the catholic church, there are other
types that are not as well defined. For example, Jesus performed
miracles of healing, Moses parted the red sea. These types of one-off
miracles were not included in the data set as the data starts after
Jesus died and many biblical events had already passed. 

The data set has data for over 2000 years. This causes historical
artifacts to crop up like ancient Alexandria or Constantinople. A lot of
cleaning and interpretation had to be done after scraping the data to
pull conclusions. 

Additionally, there are multiple kinds of miracle approvals. Some are
approved with conditions; some are approved by bishops or smaller sects
of Catholicism. For our work, we treated anything that was approved by
anyone as approved. 

**Background on Catholicism**

It is helpful to have context for some of the important practices,
beliefs, and history events of the Catholic Church when considering this
data. Below are a few highlights.

- The Catholic Church was only founded at or around the death of Jesus
  Christ and thus that is when miracles started being recorded. It was
  also not always the juggernaut it is now. Today, about 50% of
  Christians are Catholic. Catholicism started to gain momentum around
  400 years after the churches founding when the Roman Empire set
  Catholicism as the dominant religion. From Rome Catholicism spread to
  the rest of Europe. 

- The Catholic Church has undergone many dogma changes during its time.
  As new information comes to light and the world changes, the Catholic
  Church has to adapt. Events like the dogma of Immaculate Conception
  stemmed from theologists needing an explanation for how a woman of sin
  (Mary) could birth Jesus, a baby absolved of sin. The logical answer
  was that Mary must also have been free of sin. Dogma changes like this
  led to increased religious activity around the world and debate. 

- Each pope influences how the Catholic Church behaves. For example,
  Pope Urban II started the crusades whereas Pope Francis of recent
  history called for peace and unity. This means that the Catholic
  Church needs to be analyzed as an evolving entity rather than an
  institution with a fixed doctrine. 

- A great timeline of Christian history that was used for labelling
  events in this assignment can be found here:
  <http://christianityinview.com/timeline.html>. 

### Data Exploration

The Catholic miracles data set differentiates between six types of
miracles: Marian apparition, Eucharistic miracle, miraculous image,
incorrupt body, Lourdes healing cures, or stigmata. The plot below
visualizes the temporal distribution of miracles by type.

``` r
df_miracles %>%
  ggplot(
    aes(
      x = century,
      y = category
    )
  ) +
  geom_jitter() + 
  geom_vline(
    xintercept = 19.54,
    linetype = "dashed",
  ) + 
  annotate(
    "text",
    x = 21.1,
    y = 2.2,
    angle = 72,
    label = "Immaculate Conception"
  ) + 
  geom_vline(
    xintercept = 0.33,
    linetype = "dashed",
  ) +
  annotate(
    "text",
    x = 1.33,
    y = 2.5,
    angle = 72,
    label = "Death of Christ"
  ) +
  labs(
    title = "Types of Miracles Reported by Century",
    x = "Century",
    y = "Category of Miracle"
  )
```

![](c13-combined_files/figure-gfm/EDA-1.png)<!-- -->

Observations:

1.  No Lourdes healing miracles appear until about the 18th century.
2.  No incorrupt body miracles appear until about the 11th century.
3.  Marian apparitions appear to be the most common miracles but come in
    bursts.
4.  The number of Marian Apparitions after the Catholic church declares
    the dogma of immaculate conception skyrockets.
5.  General miracles also happen much more frequently right after the
    death of Christ. Then, there is comparative stagnation in claims
    until the 11th century.

``` r
# number of reported miracles over time
df_miracles %>%
  ggplot(aes(
    x = year
  )) +
  geom_histogram(binwidth = 10) +
  labs(
    title = "Reported Miracles by Decade",
    x = "Year",
    y = "Miracles"
  )
```

![](c13-combined_files/figure-gfm/unnamed-chunk-2-1.png)<!-- -->

Observations:

1.  The data is really spiky. Some years have no miracles. Data should
    be smoothed in further graphs.
2.  From about 0 CE to ~1000 CE miracles were incredibly uncommon. After
    ~1000 there is a pretty steady upward trend until the modern day.
3.  The most miracles experienced in a single happened almost right
    after the death of Christ. The second most reported miracles is
    almost 2000 years later, in the late 1900s.

``` r
# modify dataset to classify all types of approval as approved
df_miracles_approved <- df_miracles %>%
  mutate(approved = grepl("approve", str_to_lower(approval_status)))
```

``` r
df_miracles_approved %>%
  mutate(decade = floor(year / 5) * 5) %>%
  count(
    decade, 
    approved, 
    name = "miracles"
  ) %>%
  complete(
    decade = seq(min(decade), max(decade), 5), 
    approved,
    fill = list(miracles = 0)
  ) %>%
  ggplot(
    aes(
      x = decade, 
      y = miracles, 
      colour = approved
  )) +
  xlim(1500, 2000) +
  geom_line(size = 0.7) +
  geom_vline(
    xintercept = c(1854, 1870, 1950, 1962, 1983),
    linewidth = 1,
    alpha = 0.2
  ) +
  labs(
    title = "Approved vs Rejected Miracles by Half-Decade",
    x = "Year", 
    y = "Miracles", 
    colour = "Legend"
  ) +
  scale_color_discrete(labels = c("Rejected", "Approved")) +
  theme_minimal() 
```

    ## Warning: Using `size` aesthetic for lines was deprecated in ggplot2 3.4.0.
    ## ℹ Please use `linewidth` instead.
    ## This warning is displayed once per session.
    ## Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
    ## generated.

    ## Warning: Removed 606 rows containing missing values or values outside the scale range
    ## (`geom_line()`).

![](c13-combined_files/figure-gfm/unnamed-chunk-4-1.png)<!-- -->

``` r
  # Dogma Changes:
  # Immaculate Conception (1854)
  # Papal Infalability (1870)
  # Assumption of Mary (1950)
  # Major Catholic Church Reforms (1963-5)
  # Revised Code of Cannon Law (1983)
```

Observations:

1.  Dogma changes, especially related to the Virgin Mary, have an
    incredibly large effect on the number of reported miracles.
2.  Dogma changes appear to also allign with fewer approved miracles.
3.  General upheaval seems to lead to more religious activity.

## Miracles vs World Prosperity

World GDP per person (2011 dollars) from the Maddison Project Database
2023. Data before 1820 is sparse and usually an educated guess.

``` r
miracles_50 <- df_miracles %>%
  filter(!is.na(year)) %>%
  count(
    year = floor(year / 10) * 10, 
    name = "value"
  ) %>%
  complete(
    year = full_seq(year, 10), 
    fill = list(value = 0)
  ) %>%
  mutate(measure = "Miracles per decade")

gdp <- df_world_gdp %>%
  transmute(
    Year, 
    value = gdppc, 
    measure = "World GDP per person (2011 $)"
  )

bind_rows(miracles_50, gdp) %>%
  filter(year >= 1500) %>%
  ggplot(
    aes(
      x = year,
      y = value
  )) +
  geom_line(size = 0.6) +
  geom_point(size = 1) +
  facet_wrap(
    ~ measure,
    ncol = 1,
    scales = "free_y"
  ) +
  labs(
    title = "Catholic Miracles and World Prosperity Since 1500",
    x = "Year",
    y = "Miracles"
  ) +
  theme_minimal()
```

![](c13-combined_files/figure-gfm/prosperity-1.png)<!-- -->

Timeline (reported miracles over time, then separated by approval
status, then just the approved)

``` r
# miracles by decade (approved (any type), not approved)

df_miracles_approved %>%
  ggplot(aes(
    x = year,
    fill = approved
  )) +
  geom_histogram(binwidth = 50, position = "dodge") +
  labs(
    title = "Miracles by half century",
    x = "Year",
    y = "Miracles",
    fill = "Legend"
  ) +
  scale_fill_discrete(labels = c("Rejected", "Approved"))
```

![](c13-combined_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->

Geographic maps

``` r
world_coords <- map_data("world")

country_counts <- df_miracles_approved %>%
  filter(approved == TRUE) %>%
  group_by(country) %>%
  summarise(
    total_events = n(),
    .groups = "drop"
  )

# combine country_counts with world_coords to get coordinates by country
df_ctry_ct <-
  left_join(world_coords, country_counts, by = c("region" = "country")) %>%
  mutate(total_events = replace_na(total_events, 0))

# used chatGPT to help here bc I tried to combine two plots based
# on a stack example, but ran into several difficulties
df_ctry_ct %>%
  ggplot(aes(
    x = long,
    y = lat,
    group = group
  )) +
  geom_polygon(
    data = df_ctry_ct %>% filter(total_events > 0),
    aes(fill = total_events),
    color = "black"
  ) +
  geom_polygon(
    data = df_ctry_ct %>% filter(total_events == 0),
    fill = "gray",
    color = "black"
  ) +
  scale_fill_viridis_c() +
  labs(
    title = "Total Aproved Miracles by Country",
    x = "Longitude",
    y = "Latitude",
    fill = "Num. Miracles"
  )
```

![](c13-combined_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->

Observations:

1.  Strong concentration in Italy, which notably houses the Vatican, and
    is a modern center of Catholicism.
2.  Most general presence in Europe, especially Italy, France, and
    Spain. Minimal data from Africa and Asia.

### The Influence of the Papacy:

``` r
df_popes_shaded <- df_popes %>%
  slice(seq(1, n(), by = 2))
  
df_miracles_approved %>%
  mutate(decade = floor(year / 10) * 10) %>%
  count(
    decade,
    approved,
    name = "miracles"
  ) %>%
  complete(
    decade = seq(min(decade), max(decade), 10),
    approved, fill = list(miracles = 0)
  ) %>%
  ggplot(aes(
    x = decade,
    y = miracles, 
    color = approved
  )) +
  geom_line(size = 0.7) +
  labs(
    title = "Miracles by decade",
    x = "Year",
    y = "Miracles",
    color = "Legend"
  ) +
  scale_color_discrete(labels = c("Rejected", "Approved")) +
  geom_rect(
    data = df_popes_shaded,
    aes(
      xmin = Start_year,
      xmax = End_year,
      ymin = -Inf,
      ymax = Inf
    ),
    inherit.aes = FALSE,
    fill = "darkgray",
    alpha = 0.2
  ) +
  geom_line()
```

![](c13-combined_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->

Relative to 2000 years, the terms of popes are short. At this scale, it
is difficult to observe relationships between the turnover of popes and
the prevalence of miracles.

Zooming in on the 1500-1700, we see the following:

``` r
min_yr <- 1500
max_yr <- 1700

df_miracles_approved %>%
  mutate(decade = floor(year / 10) * 10) %>%
  count(
    decade,
    approved,
    name = "miracles"
  ) %>%
  complete(
    decade = seq(min(decade), max(decade), 10),
    approved, fill = list(miracles = 0)
  ) %>%
  filter(decade >= min_yr & decade <= max_yr) %>%
  ggplot(aes(
    x = decade,
    y = miracles, 
    color = approved
  )) +
  geom_line(size = 0.7) +
  labs(
    title = "Miracles by decade",
    x = "Year",
    y = "Miracles",
    color = "Legend"
  ) +
  scale_color_discrete(labels = c("Rejected", "Approved")) +
  geom_rect(
    data = df_popes_shaded %>% filter(Start_year > min_yr & Start_year < max_yr),
    aes(
      xmin = Start_year,
      xmax = End_year,
      ymin = -Inf,
      ymax = Inf
    ),
    inherit.aes = FALSE,
    fill = "darkgray",
    alpha = 0.2
  ) +
  geom_line()
```

![](c13-combined_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

Observations:

- Some popes’ reigns overlapped with large spikes in miracles reported
  or approved while others experienced minimal change or even declines.

- The data suggests that the simple act of a new pope coming into power
  does not correlate with increased miracles but more the actions of the
  specific pope. 

- As such it is hard to draw any general trends about the reign of popes
  and the number of miracles. It is better to analyze the specific
  policies of popes like dogma changes which did correlate with spikes
  in miracles. 

- There were also so many popes since miracles started being recorded,
  which adds extra difficulty in finding trends. 

``` r
top_three <- df_miracles_approved %>%
  filter(approved == TRUE, !is.na(country), country != "NA") %>%
  count(country) %>%
  slice_max(
    order_by = n, 
    n = 3, 
    with_ties = FALSE
  ) %>%
  pull(country)

plot_data <- df_miracles_approved %>%
  filter(approved == TRUE) %>%
  mutate(decade = floor(year / 100) * 100) %>%
  count(decade, country) %>%
  mutate(
    country_group = if_else(
      country %in% top_three,
      country,
      "Other"
  )) %>%
  group_by(decade, country_group) %>%
  summarise(n = sum(n), .groups = "drop") %>%
  mutate(country_group = forcats::fct_relevel(country_group, "Other", after = Inf))

# Create the plot
plot_data %>% 
  ggplot(aes(
  x = factor(decade),
  y = n,
  fill = country_group
  )) +
  geom_col() +
  labs(
    x = "Century",
    y = "Approved Miracles",
    fill = "Country",
    title = "Approved Miracles by Century and Country",
    subtitle = "Top three countries labeled. All others grouped."
  ) +
  theme_minimal() +
  theme(
    axis.text.x = element_text(angle = 45, hjust = 1)
  )
```

![](c13-combined_files/figure-gfm/unnamed-chunk-9-1.png)<!-- -->

Observations:

1.  The main contributors over time are Italy, France, and Spain. These
    are all Mediterranean-centric European countries with proximity to
    Rome, the epicenter of Catholicism.
2.  Italy is most prominent in miracles 1400-1600. France has the same
    in 1600, 1800, and 1900.

### The Spike of 1954

Referencing the original timeline, there is an interesting spike in the
rejected miracle claims during the late 1900s.

``` r
df_miracles_approved %>%
  mutate(decade = floor(year / 10) * 10) %>%
  count(
    decade,
    approved,
    name = "miracles"
  ) %>%
  complete(
    decade = seq(min(decade), max(decade), 10),
    approved, fill = list(miracles = 0)
  ) %>%
 # filter(decade > 1800) %>%
  ggplot(aes(
    x = decade,
    y = miracles, 
    color = approved
  )) +
  geom_line(size = 0.7) +
  labs(
    title = "Miracles by Decade",
    x = "Decade",
    y = "Miracles",
    color = "Legend"
  ) +
  scale_color_discrete(labels = c("Rejected", "Approved"))
```

![](c13-combined_files/figure-gfm/unnamed-chunk-10-1.png)<!-- -->

Narrowing our scope to the 19th century, we can examine the data more
granularly.

``` r
# Examine 1850-2018 using yearly data (instead of decade)
df_miracles_approved %>%
  count(
    year,
    approved,
    name = "miracles"
  ) %>%
  
  filter(year > 1850) %>%
  ggplot(aes(
    x = year,
    y = miracles, 
    color = approved
  )) +
  geom_line(size = 0.7) +
  
  # In 1954 the Pope canonized the first saint (an Italian boy) in 242 years.
  geom_vline(linewidth = 1, alpha = 0.2, xintercept = c(1954)) +

  labs(
    title = "Catholic Miracles by Year",
    x = "Year",
    y = "Num. Miracles",
    color = "Legend"
  ) +
  scale_color_discrete(labels = c("Rejected", "Approved")) 
```

![](c13-combined_files/figure-gfm/unnamed-chunk-11-1.png)<!-- -->

There are several spikes in reported miracles during the 19th century.
The most prominent spike by individual year is in rejected miracles in
1954.

Consulting the historical record, 1954 was an important year in
Catholicism because the Pope canonized the first saint, and Italian boy,
in 242 years.

``` r
df_miracles_approved %>%
  filter(country != "Italy") %>%
  count(
    year,
    approved,
    name = "miracles"
  ) %>%
  filter(year >1800) %>%
  ggplot(aes(
    x = year,
    y = miracles, 
    color = approved
  )) +
  
  geom_line(size = 0.7) +
  geom_vline(linewidth = 1, alpha = 0.2, xintercept = c(1954)) +
  
  labs(
    title = "Catholic Miracles by Year (Excluding Italy)",
    x = "Year",
    y = "Num. Miracles",
    color = "Legend"
  ) +
  scale_color_discrete(labels = c("Rejected", "Approved")) 
```

![](c13-combined_files/figure-gfm/unnamed-chunk-12-1.png)<!-- -->

When we remove Italy from the data, the spike in 1954 is not nearly as
dramatic. This suggests that the uptick in reported miracles, and
specifically rejected miracles, was an Italian-based phenomenon, at
least in part. This makes sense, since the canonized saint was Italian,
which could have imparted a stronger national response.
