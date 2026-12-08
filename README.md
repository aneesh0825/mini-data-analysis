# mini-data-analysis
Mini data analysis 

Project Overview:

This repo contains my Mini Data Analysis project, which explores residential property sales in Boulder county. The primary objective is to examine the relationship between above ground square footage, building design and residential sale prices. 

To reproduce the analysis, clone this repository and open the RStudio project file. Install the required R packages (tidyverse, moderndive, and here), ensure Quarto is installed, and render MiniDataAnalysis1.qmd and mini-data-analysis-deliverable-2.qmd. The datasets are loaded using relative file paths.

Repo Structure:
- MiniDataAnalysis1.qmd
- MiniDataAnalysis1.md
- mini-data-analysis-deliverable-2.qmd
- mini-data-analysis-deliverable-2.md
- mini-data-analysis-deliverable-2_files/
- dat/
- output/
- README.md

Generative AI Statement  

Generative AI (through Claude) was used to help me in the following ways:

- I had an issue where R did not recognize the %>% operator. I used Claude to help me find the require packages needed to be loaded again after restarting my R session.
- I had difficulty rendering my quarto document. Claude helped resolve the CRAN mirror error during Quarto rendering by disabling the package installation chunk during document execution.
- Claude helped resolve package installation difficulties involving diversedata and Rtools.
- I encountered an issue where the housing files were not loading properly in this specific qmd file. I used Claude to identify that the datasets were in a nested folder and resolved the issue by correcting the file path again.
- I encountered an issue when pushing files to github because my local and remote branches had diverged. I used Claude to find the error and resolve it by merging the branches before pushing again.

I affirm that Generative AI was not used to generate text, code, or comments for
my assessments.