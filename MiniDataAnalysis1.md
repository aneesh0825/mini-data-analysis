# Mini Data-Analysis: Deliverable 1
Your name here

Total points available: 74

# Part 0: Getting Set Up

Let’s get ready to work on this assignment!

**0.1: Install Packages**

- Install the [`diversedata`](https://diverse-data-hub.github.io/)
  package by typing the following into your **R console**:

``` r
install.packages(c("tidyverse", "moderndive", "here"))
```

install.packages(“pak”) library(pak)
pak::pak(“diverse-data-hub/diversedata”)


    **0.2: Load Packages**

    Typically, R Packages are loaded in at the very beginning of the analysis. If you later want to use other packages, please come back and add them here:



    ::: {.cell}

    ```{.r .cell-code}
    library(tidyverse)
    library(moderndive)
    library(here)

    housing <- read_csv(here("dat", "dat", "boulder-2020-residential_sales.csv"))

    rolling <- read_csv(here("dat", "dat", "RollingStone500.csv"))

:::

    # Task 1: Choose a Data Set and Research Question

    You may use one of the datasets from class or one of the datasets from `diversedatahub`.

    -  **boulder-housing**: This data set contains housing information for the Boulder, Colorado area. *[Add a second sentence here describing what the data covers — e.g., the variables included or what question it was collected to answer.]*

    -  **squirrel-census**: Thes[[great NYC squirrel census](https://www.thesquirrelcensus.com/),`squirrel-data.csv` -- squirrel sightings recorded around Manhattan and Brooklyn parks.

    -  **rolling stone**: A [new visual essay](https://pudding.cool/2024/03/greatest-music/) from The Pudding compares Rolling Stone’s “500 Greatest Albums of All Time” lists from 2003, 2012, and 2020. A methodology note says the project began with a spreadsheet by Chris Eckert and eventually led the authors to develop a dataset of their own. Theirs lists every album in the rankings — its name, genre, release year, 2003/2012/2020 rank, the artist’s name, birth year, gender, and more — plus each year’s voters. \[h/t Jason Kottke\]

    -  **coffee census**: In 2023, [British YouTuber](https://www.youtube.com/channel/UCMb0O2CdPBNi-QqPk5T3gsQ) (and former [World Barista Champion](https://www.jameshoffmann.co.uk/work#/coffee-competitions/)) James Hoffman virtually hosted the [Great American Coffee Taste Test](https://www.youtube.com/watch?v=1fN_z4-EcOU), during which thousands of people simultaneously blind-tasted the same four coffees. Hoffman has published a [video summarizing the results](https://www.youtube.com/watch?v=bMOOQfeloH0), as well as [a spreadsheet of anonymized survey responses](https://bit.ly/gacttCSV+)from 4,000+ participants. It includes tasters’ demographics, general coffee drinking habits and preferences, assessments of the four coffees, and more. \[h/t Dan Brady\] (via [data-is-plural](https://www.data-is-plural.com/archive/2023-11-15-edition/))

    -  **wildfire**: This data set contains information on wildfires in Canada, compiled from official government sources under the Open Government Licence – Alberta. The data was gathered to monitor, assess, and respond to wildfire risks across different regions. Wildfires have far-reaching environmental, social, and economic consequences. From an equity and inclusion perspective, analyzing wildfire data can reveal geographic and resource-based disparities in detection and containment efforts, and highlight how certain populations face greater risks due to climate change and limited infrastructure. There are 26551 rows and 35 columns.

    -   **genderassessment**: Collected in 2023, the data allows for comparative evaluation across countries, sectors, and ownership types (e.g., Public, Private, Government). Each record represents a company and its corresponding evaluation across 28 detailed gender related indicators, offering a comprehensive snapshot of corporate gender equity worldwide. There are 2000 rows and 29 variables

    -  **hcmst**: This data set is adapted from the original data set [How Couples Meet and Stay Together 2017, 2022](https://data.stanford.edu/hcmst2017). This study, led by researchers from Stanford University, surveyed 1,722 U.S. adults in 2022 to explore how relationships form and change with time and focused on dating habits and the impact of the COVID-19 pandemic on relationships.  This adapted data set focuses on variables that may affect the quality of the relationship, considering demographic characteristics of the subjects, couple dynamics, as well as COVID-19-related variables. The COVID-19 pandemic had a [significant impact](https://pmc.ncbi.nlm.nih.gov/articles/PMC10009005/) on romantic relationships in the United States. This data set enables exploration of how external factors, like the health of the subjects and changes in income, as well as personal behaviors, like conflict and intimate dynamics, relate to an individual's perception of the quality of the relationship. There are 1328 rows and 21 columns.

    -  **womensmarchmadness**: This adapted data set contains historical records of every NCAA Division I Women’s Basketball Tournament appearance since the tournament began in 1982 up until 2018, capturing tournament results across more than four decades of collegiate women’s basketball. All data is sourced from the NCAA and contains the data behind the story [The Rise and Fall Of Women's NCAA Tournament Dynasties](https://fivethirtyeight.com/features/louisiana-tech-was-the-uconn-of-the-80s/). The rise in popularity of the NCAA Women’s March Madness, fueled by athletes like Caitlin Clark and Paige Bueckers, reflects a broader cultural shift in the recognition of women’s sports. Beyond entertainment and athletic achievement, women’s participation in sport has social and professional benefits. There are 2092 rows and 20 columns.




    *Note: We encourage you to use one of the options above, but if you have a data set that you'd really like to use, please check with a member of the teaching team to see whether the data set is of appropriate complexity. If approved, please add a brief description of the data here.*



    ### 1.1: Choose 2 data sets **(2 points)**

    Out of the 5 data sets listed above, choose **2** that appeal to you based on their description. Write your choices below:


    <!-------------------------- Start your work below ---------------------------->

    1: Boulder Housing

    2: Rolling Stone


    <!----------------------------------------------------------------------------->

    ### 1.2: Explore the Data **(12 points)**

    One way to narrowing down your selection is to *explore* the data sets. Use your knowledge of `dplyr` to summarize three variables in each of the data sets (for example, listing what levels of a categorical variable exist, or calculating the mean of a continuous variable of interest). Write a sentence that describes your findings for each variable explored. You may use multiple R code chunks if preferred.


    <!-------------------------- Start your work below ---------------------------->

    #### Data Set 1

    ::: {.cell}

    ```{.r .cell-code}
    ### Explore 3 variables of data set 1 ###
    housing <- housing %>%
      mutate(SALE_PRICE = parse_number(as.character(SALE_PRICE)))

    #Average sale price
    housing %>%
      summarize(mean_sale_price = mean(SALE_PRICE, na.rm = TRUE))

<div class="cell-output cell-output-stdout">

    # A tibble: 1 × 1
      mean_sale_price
                <dbl>
    1         652538.

</div>

``` r
#Number of bedrooms
housing %>%
  count(BEDROOMS, sort = TRUE)
```

<div class="cell-output cell-output-stdout">

    # A tibble: 12 × 2
       BEDROOMS     n
          <dbl> <int>
     1        3  1152
     2        4   771
     3        2   620
     4        5   283
     5        1   132
     6        6    69
     7        0    14
     8        7     7
     9        8     1
    10        9     1
    11       10     1
    12       16     1

</div>

``` r
#Average square footage
housing %>%
  summarize(mean_square_feet = mean(ABOVE_GROUND_SQFT, na.rm = TRUE))
```

<div class="cell-output cell-output-stdout">

    # A tibble: 1 × 1
      mean_square_feet
                 <dbl>
    1            1788.

</div>

:::

Write your findings here.

The average residential sale price in Boulder Country was \$652,537.85.
Three bedroom properities were the most common, accounting for 1,152 of
the 3,052 residentail properties in the dataset. The average above
ground footage of residential properties was approximately 1,788 square
feet.

#### Data Set 2

``` r
### Explore 3 variables of data set 2 ###
# Average album release year
rolling %>%
  summarize(mean_release_year = mean(
    as.numeric(`Release Year`), na.rm = TRUE
  ))
```

    # A tibble: 1 × 1
      mean_release_year
                  <dbl>
    1             1983.

``` r
# Frequency of album types
rolling %>%
  count(`Album Type`, sort = TRUE)
```

    # A tibble: 5 × 2
      `Album Type`      n
      <chr>         <int>
    1 Studio          608
    2 Compilation      38
    3 Greatest Hits    23
    4 Live             19
    5 Soundtrack        3

``` r
# Average 2020 album ranking
rolling %>%
  summarize(mean_rank = mean(
    as.numeric(`2020 Rank`), na.rm = TRUE
  ))
```

    # A tibble: 1 × 1
      mean_rank
          <dbl>
    1      250.

Write your findings here.

My findings were that the average release year of the albums in the
dataset was approximately 1983. Studio albums were the most common album
type, accounting for 608 of the 691 albums. The average ranking among
albums with a 2020 ranking was 250.5.

<!----------------------------------------------------------------------------->

### 1.3: Choose 1 Data Set **(2 points)**

It’s time to choose only one data set. State the data set that you’ve
chosen, and why you’ve chosen it.

<!-------------------------- Start your work below ---------------------------->

For this analysis I chose the Boulder Housing dataset because I want to
learn how residential property characteristics relate to sale prices.
The dataset contains both numerical and categorical variables, allowing
me to explore relationships between property size, building design, and
sale price.

<!----------------------------------------------------------------------------->

### 1.4: Research Question **(4 points)**

Let’s choose a primary and a secondary research question to explore.

Write your research questions **as questions**, and be specific. You can
change it later if needed.

> For example, if I had chosen a `titanic` data set for my project, I
> might ask, “(Primary) Is there a relationship between survival and the
> class of the passengers? (Secondary) Does this relationship differ by
> gender?”

<!-------------------------- Start your work below ---------------------------->

Primary Question: What is the relationship between above-ground square
footage and residential sale price in Boulder County?

Secondary: How does the relationship between above-ground square footage
and residential sale price differ by building design?

<!----------------------------------------------------------------------------->

### 1.5: Commit **(2 points)**

Commit your work and push it to GitHub. Include an informative commit
message, and include “(1.5)” in the message.

# Task 2: Further Exploring Your Chosen Data Set

### 2.1: Missing Data **(6 points)**

Missing data is inevitable, and can complicate analyses. Let’s see what
variables (if any) have missing data in your chosen data set.

Your task is to create a table that calculates the proportion of missing
values per variable. Be sure to output the table.

<!-------------------------- Start your work below ---------------------------->

``` r
### Explore missingness here ###
missing_table <- housing %>%
  summarize(across(everything(), ~ mean(is.na(.)))) %>%
  pivot_longer(
    cols = everything(),
    names_to = "variable",
    values_to = "missing_proportion"
  ) %>%
  arrange(desc(missing_proportion))

print(missing_table, n = Inf)
```

    # A tibble: 37 × 2
       variable               missing_proportion
       <chr>                               <dbl>
     1 "MAILING_ADDR2"                  0.999   
     2 "CARE_OF"                        0.996   
     3 "Grantor 1"                      0.000983
     4 "Market\rArea 1"                 0       
     5 "Account #"                      0       
     6 "PARCELNB"                       0       
     7 "PROPERTY_ADDRESS"               0       
     8 "LOCCITY"                        0       
     9 "SUBNAME"                        0       
    10 "MULTIPLE_BLDGS"                 0       
    11 "ACCOUNT_TYPE"                   0       
    12 "BLDG1_DESCRIPTION"              0       
    13 "BLDG1_DESIGN"                   0       
    14 "BLDG1_YEAR_BUILT"               0       
    15 "BEDROOMS"                       0       
    16 "FULL_BATHS"                     0       
    17 "THREE_QTR_BATHS"                0       
    18 "HALF_BATHS"                     0       
    19 "ABOVE_GROUND_SQFT"              0       
    20 "FINISHED_BSMT_SQFT"             0       
    21 "UNFINISHED_BSMT_SQFT"           0       
    22 "GARAGE_SQFT"                    0       
    23 "FINISHED_GARAGE_SQFT"           0       
    24 "STUDIO_SQFT"                    0       
    25 "OTHER_BLDGS"                    0       
    26 "RECEPTION_NO"                   0       
    27 "SALE_DATE"                      0       
    28 "SALE_PRICE"                     0       
    29 "Grantee 1"                      0       
    30 "OWNER_NAME"                     0       
    31 "MAILING_ADDR1"                  0       
    32 "CITY"                           0       
    33 "STATE"                          0       
    34 "ZIPCODE"                        0       
    35 "LAND_VALUE"                     0       
    36 "BLDG_VALUE"                     0       
    37 "EXTRA_FEATURE_VALUE"            0       

<!----------------------------------------------------------------------------->

### 2.2: Missing Data (Again) **(6 points)**

Based on your research question, will this missingness pose an issue?
For the purposes of this class (and this class only!), we will consider
missingness a problem **if there is more than 20% of a single variable
(that is of interest) is missing**.

> For example, let’s assume I wanted to explore the following research
> questions: “Is there a relationship between survival and the class of
> the passengers? Does this relationship vary by gender?”. If the
> variable indicating whether or not a person survived was missing for
> 20% or more of the passengers, then this would be a problem. However,
> if a variable indicating the colour of shirt a passenger was wearing
> was missing, this probably wouldn’t be an issue as that variable is
> quite irrelevant to my analysis!

Based on this definition, is missingness an issue for your analysis? If
so, describe how you will address this (pivoting your research question,
for example). If you will continue with a new research question, write
it here! **Do not go back to Task 1 and redo the analysis.** ).

If missingness is not an issue, describe why.

<!-------------------------- Start your work below ---------------------------->

I do not believe that missingness is an issue for my analysis because
all three variables that I am interested in which are sale price, above
ground sqft, and building1 design have a 0% missing values. Therefore, I
can proceed with my original reserach questions without addressing any
missing data or removing observations due to missingness.

<!----------------------------------------------------------------------------->

### 2.3: Tidy your Data **(10 points)**

Produce a tidy data set that could be used to answer your research
questions. **Please ensure you have at least one quantitative (numeric)
and one categorical variable in your data set. It’s okay you need to
include a less relevant variable in your tidied data to ensure this.**

To tidy your data, you should:

- Create new variables (if needed)

- Transform the data into a tidy form (if needed)

- Remove irrelevant columns (if needed)

- Comment your code throughout

Show the first 6 rows of the tidied data.

<!-------------------------- Start your work below ---------------------------->

``` r
# Select variables and rename columns
housing_tidy <- housing %>%
  select(
    sale_price = SALE_PRICE,
    square_feet = ABOVE_GROUND_SQFT,
    building_design = BLDG1_DESIGN,
    bedrooms = BEDROOMS,
    year_built = BLDG1_YEAR_BUILT
  ) %>%

  # Making sure variables have the correct data types
  mutate(
    sale_price = parse_number(as.character(sale_price)),
    square_feet = as.numeric(square_feet),
    building_design = as.factor(building_design),
    bedrooms = as.numeric(bedrooms),
    year_built = as.numeric(year_built)
  )

# Display the dataset
head(housing_tidy, 6)
```

    # A tibble: 6 × 5
      sale_price square_feet building_design bedrooms year_built
           <dbl>       <dbl> <fct>              <dbl>      <dbl>
    1    1750000        2430 2-3 Story              4       1969
    2    1842000        2658 2-3 Story              5       2000
    3    1200000        1082 Split-level            3       1978
    4     610000        2212 2-3 Story              4       1991
    5     696900        4356 2-3 Story              6       2019
    6     654400        3084 2-3 Story              5       2019

<!----------------------------------------------------------------------------->

### 2.4: Create a Table (10 points)

Use any functions from the `tidyverse` to create one table that outputs
the mean, minimum, and maximum of all numeric columns in your data,
dropping the missing values if they exist.

Show the outputted table.

<!-------------------------- Start your work below ---------------------------->

``` r
# Calculations for mean, median, mode, min and max
summary_table <- housing_tidy %>%
  summarize(
    across(
      where(is.numeric),
      list(
        mean = ~ mean(.x, na.rm = TRUE),
        min = ~ min(.x, na.rm = TRUE),
        max = ~ max(.x, na.rm = TRUE)
      ),
      .names = "{.col}_{.fn}"
    )
  ) %>%

  # Reshape into a readable table
  pivot_longer(
    cols = everything(),
    names_to = c("variable", ".value"),
    names_pattern = "(.*)_(mean|min|max)"
  )

# Display the summary table
summary_table
```

    # A tibble: 4 × 4
      variable         mean   min     max
      <chr>           <dbl> <dbl>   <dbl>
    1 sale_price  652538.   10000 6600000
    2 square_feet   1788.       0    7659
    3 bedrooms         3.22     0      16
    4 year_built    1989.    1860    2020

<!----------------------------------------------------------------------------->

### 2.5: Commit **(2 points)**

Commit your work and push it to GitHub. , and include “(2.7)” in the
message.

# Task 3: Tidy Your Submission Overall

Check over your document and GitHub repository for the following:

### 3.1: Coherence **(2 points)**

The document should read sensibly from top to bottom, with no major
continuity errors. An example of a major continuity error is having a
data set listed for Task 3 that is not part of one of the data sets
listed in Task 1.

### 3.2: Error-free code **(2 points)**

For full marks, all code in the document should run without error and be
completely reproducible.

### 3.3 README **(6 points)**

There should be a file named `README.md` at the top level of your
repository. Its contents should automatically appear when you visit the
repository on GitHub.

Minimum contents of the README file:

- In a sentence or two, explains what this repository is, so that
  future-you or someone else stumbling on your repository can be
  oriented to the repository.
- List the files/folders contained in the repository
- In a sentence or two, briefly explains how to engage with the
  repository. You can assume the person reading knows the material from
  STAT 545A. Basically, if a visitor to your repository wants to explore
  your project, what should they know? How can they reproduce your
  report?

### 3.4 Generative AI Disclosure **(3 points)**

In this course, Generative AI can be used in the following ways:

- to clarify concepts discussed in class

- as an “advanced search engine” (i.e., searching error codes)

- debugging code that students wrote and attempted to debug on their own

Generative AI **CANNOT** be used to generate text or code (including
comments) from scratch.

Any use of Generative AI must be disclosed.

**To disclose your use, please copy and paste the following template
into the README of your GitHub Repository and fill out the relevant
details** \[in square brackets\]. BE SPECIFIC. Saying you used it to
debug your code is not enough. Explicitly describe where you got stuck

Here is an example of a specific, explicit debug:

> “I had the error `attempt to apply non-function` after running my
> code. I used Claude to help me identify that this error was due to me
> attempting to multiply two numbers together without the use of a `*`,
> i.e. `(2)(3)` instead of `2*3`.”

``` markdown

## Generative AI Statement

Generative AI (through [LIST MODELS USED, i.e. ChatGPT, CoPilot)] was used to
help me complete  this assignment in the following ways.

1. [Describe here]

2. [Describe here]

...

I affirm that Generative AI was not used to generate text, code, or comments for
my assessments.
```

If you did not use Generative AI, please include the following in your
README:

``` markdown

## Generative AI Statement

Generative AI was not used in any way throughout this assignment.
```

Assessments suspected of having AI-generated text and/or code, or
assignments where the Generative AI use was not disclosed, will be
flagged and temporarily assigned a grade of zero. Students will be
required to meet with the instructor to receive a grade.

### 3.5 Output **(4 points)**

All output on GitHub is readable, recent and relevant:

- All `.qmd` files have been rendered to their output `.md` files.
- All rendered `.md` files are viewable without errors on Github.
  Examples of errors: Missing plots, “Sorry about that, but we can’t
  show files that are this big right now” messages, error messages from
  broken R code
- All of these output files are up-to-date – that is, they haven’t
  fallen behind after the source (`.qmd`) files have been updated.
- There should be no relic output files. For example, if you were
  rendering a `.qmd` to `.html`, but then changed the output to be only
  a markdown file, then the `.html` file is a relic and should be
  deleted.

# Step 4: Submission

\*\* Submit repo link \*\*

To submit this milestone, submit the github link to the repo.

This assignment was authored by the team of instructors at University of
British Colombia’s STA 545 class.
