# Mini Data-Analysis: Deliverable 2


Total points available: 61

# Task 0: Setup

Begin by loading your data and the tidyverse package below:

**0.1: Load Packages**

Typically, R Packages are loaded in at the very beginning of the
analysis. If you later want to use other packages, please come back and
add them here:

``` r
library(tidyverse)
library(moderndive)
library(here)

housing <- read_csv(
  here("dat", "dat", "boulder-2020-residential_sales.csv")
)

housing_tidy <- housing %>%
  select(
    sale_price = SALE_PRICE,
    square_feet = ABOVE_GROUND_SQFT,
    building_design = BLDG1_DESIGN,
    bedrooms = BEDROOMS,
    year_built = BLDG1_YEAR_BUILT
  ) %>%
  mutate(
    sale_price = parse_number(as.character(sale_price)),
    square_feet = as.numeric(square_feet),
    building_design = as.factor(building_design),
    bedrooms = as.numeric(bedrooms),
    year_built = as.numeric(year_built)
  )
```

# Task 1: Your Research Questions

### 1.1: Write Research Questions (1 point)

First, write out the two research questions you defined in Milestone 1.
If you’d like to refine them, you can do so here and just write the new
question. This will guide your work through Milestone 2:

<!-------------------------- Start your work below ---------------------------->

Q1 (Primary): To what extent does additional above ground living space
increase the expected sale price of residential properties in Boulder
County?

Q2 (Secondary): Does the price premium associated with additional living
space vary across residential building designs?

<!----------------------------------------------------------------------------->

# Task 2: Summarizing Your Data

### 2.1: Summarize Over Levels of a Categorical Variable **(8 points)**

Use your `tidyverse` knowledge to create one table that calculates mean
of one numeric variable for each of the levels of another categorical
variable (for example, the mean age of each class in the titanic data).

Show the outputted table.

<!-------------------------- Start your work below ---------------------------->

``` r
design_summary <- housing_tidy %>%
  group_by(building_design) %>%
  summarize(
    mean_sale_price = mean(sale_price, na.rm = TRUE)
  ) %>%
  arrange(desc(mean_sale_price))

design_summary
```

    # A tibble: 17 × 2
       building_design               mean_sale_price
       <fct>                                   <dbl>
     1 Detached Multi-story Condo           1528000 
     2 2-3 Story                             807289.
     3 PURGED MANUFACTURED HOME              665000 
     4 1 Story - Ranch                       629653.
     5 Split-level                           593448.
     6 Multi-story Condo                     588174.
     7 A-Frame                               576000 
     8 Bi-level                              565919.
     9 PAIRED HOMES                          519992.
    10 1-Story Twnhm Style Condo             516394.
    11 PATIO HOMES                           489010 
    12 Multi-story Twnhm Style Condo         463517.
    13 MULTI STORY- TOWNHOUSE                463436.
    14 1-Story Twnhm                         438724.
    15 1-Story Condo                         436026.
    16 MODULAR                               429500 
    17 SINGLE WIDE                           100000 

<!----------------------------------------------------------------------------->

### 2.2: Plot Distributions (8 points)

- **2.2.1** Use `ggplot` to plot the distribution of one of the numeric
  variables in your tidied data set.

- **2.2.2** Use `ggplot` to create a visualization showing the relative
  proportions of each category/level for one of categorical variable in
  your tidied data set.

Clearly label the variable that is being plotted in each plot. Make sure
the output is as clear as possible, provide an English title along with
readable x and y column names

<!-------------------------- Start your work below ---------------------------->

``` r
ggplot(housing_tidy, aes(x = sale_price)) +
  geom_histogram(
    bins = 40,
    fill = "steelblue",
    color = "white"
  ) +
  scale_x_continuous(labels = scales::label_dollar()) +
  labs(
    title = "Distribution of Residential Sale Prices",
    x = "Sale Price ($)",
    y = "Number of Property Sales"
  ) +
  theme_classic()
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
design_proportions <- housing_tidy %>%
  count(building_design) %>%
  mutate(proportion = n / sum(n))

ggplot(
  design_proportions,
  aes(
    x = reorder(building_design, proportion),
    y = proportion
  )
) +
  geom_col(fill = "steelblue") +
  coord_flip() +
  scale_y_continuous(labels = scales::label_percent()) +
  labs(
    title = "Distribution of Residential Building Designs",
    x = "Building Design",
    y = "Percentage of Property Sales"
  ) +
  theme_classic()
```

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-3-2.png)

<!----------------------------------------------------------------------------->

# Task 3: Exploring Relationships

### 3.1: Visualize Relationships **(12 points)**

Now, for *each* of your research questions, choose one Graphing Task.
Discuss the results (does this help answer your research question, or
point toward more things to further explore?).

Ensure that the output of each operation is printed!

Also make sure that you’re using `dplyr` and `ggplot2` rather than base
R. Outside of this project, you may find that you prefer using base R
functions for certain tasks, and that’s just fine! But part of this
project is for you to practice the tools we learned in class, which is
dplyr and ggplot2.

**Graphing Tasks:**

- G1. Create a graph of your choosing, make one of the axes logarithmic,
  and format the axes labels so that they are easier to read but still
  say what is being measured (log-scaled).

- G2. Make a graph where it makes sense to customize the alpha
  transparency.

- G3. Create a graph that has at least two geom\_\* layers.

- G4. Create 3 histograms, with each histogram having different sized
  bins. Pick the “best” one and explain why it is the best.

- G5: Create a graph where you map the colour of a line/point/plot to
  the level of categorical variable, using a colourblind-friendly
  palette

- G6: Create a plot that involves facets (sub-panels)

All of your plots should follow the guidelines presented in class with
clear axis labels, titles, etc.

<!------------------------- Start your work below ----------------------------->

**Primary Question:**

Task: G3 Create a graph with two or more geom layers.

``` r
# Plot 1
ggplot(housing_tidy, aes(x = square_feet, y = sale_price)) +
  geom_point(alpha = 0.3, color = "black") +
  geom_smooth(method = "lm", color = "blue", se = TRUE) +
  scale_y_continuous(labels = scales::label_dollar()) +
  labs(
    title = "Relationship Between Living Space and Sale Price",
    x = "Above Ground Square Footage",
    y = "Res. Sale Price"
  ) +
  theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-4-1.png)

Discussion: The scatter plot above shows a positive relationship between
above ground square footage and residential sale price. The regression
line indicates that each additional square foot is associated with an
estimated \$286.20 increase in sale price. However, there is
considerable variation around the regression line, with square footage
explaining only 29.86% of the variation in sale prices. Properties with
more living space sell for higher prices, although there is variation.
This means that other property characteristics also contribute to sal
prices.

**Secondary Question:**

Task: G6 create a plot that involves facets (sub-panels).

``` r
# Plot 2
housing_common <- housing_tidy %>%
  group_by(building_design) %>%
  filter(n() >= 60) %>%
  ungroup()

ggplot(housing_common, aes(x = square_feet, y = sale_price)) +
  geom_point(alpha = 0.3, color = "black") +
  geom_smooth(method = "lm", color = "blue", se = TRUE) +
  facet_wrap(~ building_design) +
  scale_y_continuous(labels = scales::label_dollar()) +
  labs(
    title = "Living Space and Sale Price by Building Design",
    x = "Above Square Footage",
    y = "Res. Sale Price"
  ) +
  theme_classic()
```

    `geom_smooth()` using formula = 'y ~ x'

![](mini-data-analysis-deliverable-2_files/figure-commonmark/unnamed-chunk-5-1.png)

Discussion: The faceted scatter plots allow the relationship between
square footage and sale price to be compared across different building
designs. The graph shows that multi story condos have the steepest
regression line, with an estimated increase of 851.68 dollars per
additional square foot, compared to 272.24 dollars for ranch style homes
and 117.11 dollars for multi story townhouses. These differences mean
that the price premium associated with living space varies by the
building’s design.

<!----------------------------------------------------------------------------->

### 3.2: Fit a Model **(3 points)**

Fit a linear model or run a hypothesis test that provides insight on
this variable with respect to the research question. Store the model
object as a variable, and print its output to screen.

<!-------------------------- Start your work below ---------------------------->

``` r
# Create a linear regression model
housing_model <- lm(
  sale_price ~ square_feet,
  data = housing_tidy
)

# Display the results
summary(housing_model)
```


    Call:
    lm(formula = sale_price ~ square_feet, data = housing_tidy)

    Residuals:
        Min      1Q  Median      3Q     Max 
    -992865 -185428  -72278   88735 4938685 

    Coefficients:
                 Estimate Std. Error t value Pr(>|t|)    
    (Intercept) 1.409e+05  1.573e+04   8.959   <2e-16 ***
    square_feet 2.862e+02  7.941e+00  36.033   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 373500 on 3050 degrees of freedom
    Multiple R-squared:  0.2986,    Adjusted R-squared:  0.2984 
    F-statistic:  1298 on 1 and 3050 DF,  p-value: < 2.2e-16

<!----------------------------------------------------------------------------->

### 3.3: Investigate Your Model (3 points)

Produce something relevant from your fitted model: either predictions on
Y, or a single value like a regression coefficient or a p-value.

- Be sure to indicate in writing what you chose to produce.
- Your code should either output a tibble (in which case you should
  indicate the column that contains the thing you’re looking for), or
  the thing you’re looking for itself.
- Obtain your results using the `moderndive` package we have used in
  class.

<!-------------------------- Start your work below ---------------------------->

``` r
# Extract the regression coefficient
model_results <- get_regression_table(housing_model) %>%
  filter(term == "square_feet") %>%
  select(term, estimate)

# Display coefficient
model_results
```

    # A tibble: 1 × 2
      term        estimate
      <chr>          <dbl>
    1 square_feet     286.

I chose to extract the regression coeffecient for above ground square
footage. The estimate column contains the estimated change in
residential sale price associated with each additional square foot of
above ground living space.
<!----------------------------------------------------------------------------->

# Task 4: Reading and writing data

Get set up for this exercise by making a folder called `output` in the
top level of your project folder / repository. You’ll be saving things
there.

### 4.1 Output Using `here()` (3 points)

Take a summary table that you made from Task 2.1, and write it as a csv
file in your `output` folder. Use the `here::here()` function.

- **Robustness criteria**: You should be able to move your Mini Project
  repository / project folder to some other location on your computer,
  or move this very `.qmd` file to another location within your project
  repository / folder, and your code should still work.
- **Reproducibility criteria**: You should be able to delete the csv
  file, and remake it simply by rendering this `.qmd` file.

<!-------------------------- Start your work below ---------------------------->

``` r
# Create the output folder
dir.create(here::here("output"), showWarnings = FALSE)

write_csv(
  design_summary,
  here::here("output", "building_design_summary.csv")
)
```

<!----------------------------------------------------------------------------->

### 4.2 Input Using `here()` (3 points)

Write your model object from Task 3.2 to an R binary file (an RDS), and
load it again. Be sure to save the binary file in your `output` folder.
Use the functions `saveRDS()` and `readRDS()`.

- The same robustness and reproducibility criteria as in 4.1 apply here.

<!-------------------------- Start your work below ---------------------------->

``` r
# Save the regression model
saveRDS(
  housing_model,
  here::here("output", "housing_model.rds")
)

# Load regression model
loaded_model <- readRDS(
  here::here("output", "housing_model.rds")
)

# Display model
loaded_model
```


    Call:
    lm(formula = sale_price ~ square_feet, data = housing_tidy)

    Coefficients:
    (Intercept)  square_feet  
       140901.1        286.2  

<!----------------------------------------------------------------------------->

# Task 5: Tidy Your Submission Overall

Check over your document and GitHub repository for the following:

### 5.1: Coherence **(2 points)**

The document should read sensibly from top to bottom, with no major
continuity errors. An example of a major continuity error is having a
data set listed for Task 3 that is not part of one of the data sets
listed in Task 1.

### 5.2: Error-free code **(2 points)**

For full marks, all code in the document should run without error and be
completely reproducible.

### 5.3 README **(6 points)**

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
  CSI 2300. Basically, if a visitor to your repository wants to explore
  your project, what should they know? How can they reproduce your
  report?

### 5.4 Generative AI Disclosure **(3 points)**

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

Generative AI (through Claude) was used to 
help me complete  this assignment in the following ways. 

1. I encountered an issue where the housing files were not loading properly in this specific qmd file. I used Claude to identify that the datasets were in a nested folder and resolved the issue by correcting the file path again.

2. I encountered an issue when pushing files to github because my local and remote branches had diverged. I used Claude to find the error and resolve it by merging the branches before pushing again.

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

### 5.5 Output **(4 points)**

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

### 4.1: Tag a Release **(1 point)**

To submit this milestone, tag a release on GitHub and submit the link to
Canvas.
