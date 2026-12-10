Alkuin Maximilian Koenig  01/07/2026

Code for mixing model calculation and Monte-Carlo uncertainty calculations for the article: "Constraining Mercury Sources Along an Estuarine-to-Marine Sediment Gradient using Mercury and Carbon Stable Isotopes"

- All code is written in R (as R notebook, ".rmd")
- input data and endmember information is defined in an excel (.xlsx) file.

The project is organized as follows: 
- /scripts: this is where the main working script is contained 
- /data: this is where the input-data (as .xlsx) is located, which the main working notebook (.rmd) ingests.
- /output: this is where the output is saved

Further information on how to populate the input data (.xlsx, in /data) and define endmembers is found within the .xlsx file itself. Further options for the Monte-Carlo computation, alongside documentation, is found in the main working notebook (.rmd) under /scripts.



Update: AMK 2026/12/15

Improved version for resubmission of revised manuscript. Including:
- 3 different scenarios for terrestrial/marine pools. Scenario 1 is the used scenario in the main text.
- a bootstrap for group mean uncertainties
- a 2-step Monte Carlo & Bootstrap sequence to evaluate statistical significance of group differences. 
