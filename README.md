# mini-data-analysis
Mini data analysis 

Project Overview:

This repo contains my Mini Data Analysis project, which explores residential property sales in Boulder county. The primary objective is to examine the relationship between above ground square footage, building design and residential sale prices. 

To reproduce the analysis, clone this repository and open the RStudio project file. Install the required R packages (tidyverse, moderndive, and here), ensure Quarto is installed, and render MiniDataAnalysis1.qmd. The datasets are loaded using relative file paths.

Generative AI Statement  

Generative AI (through Claude) was used to help me in the following ways:

- Helped resolve the could not find function "%>%" error by identifying that the tidyverse package needed to be loaded after restarting the R session.
- Helped resolve the CRAN mirror error during Quarto rendering by disabling the package installation chunk during document execution.