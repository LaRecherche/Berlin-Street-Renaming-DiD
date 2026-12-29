# Did a street renaming proposal influence voting behavior in Berlin? 
This project replicates and extends the difference-in-differences analysis in [Becker and Colombo (2025)](https://www.tandfonline.com/doi/full/10.1080/13501763.2025.2600567), and tests how much its conclusions depend on the parallel trends assumption. 

To run, please download Becker and Colombo's replication data (linked below) and Berlin-Street-Renaming.Rmd. A knitted PDF version, as well as a Figures folder containing the relevant plots, are also available. 

## Background 
In December 2021, the [Sassmannshausen Report](https://digital.zlb.de/viewer/metadata/35326888/) identified 290 Berlin streets and squares named after people with antisemitic associations. Becker and Colombo compared voting districts with and without a listed street or square, and found that the report lowered right-wing party vote shares and raised left-wing party vote shares, without significantly impacting turnout. The data cover 2,256 districts (599 treated) and 11 local, national, and European elections from 2011 to 2025. 

## Methods 
*Replication*
- Codes the TWFE estimator and district-clustered standard errors by hand, checked against the fixest package. 
- Re-estimates Becker and Colombo's synthetic difference-in-differences model using the synthdid package. 
- Verifies which version of the distance-based treatment (km or log km) reproduces the published results. 

*Extension*
- Estimates treatment effects separately for national and European elections, alongside Becker and Colombo's local-only model. 
- Implements the parallel trends pre-test and confidence intervals proposed by [Mikhaeil and Harshaw (2026)](https://arxiv.org/pdf/2510.26470v3), which account for the severity of pre-treatment violations and the statistical uncertainty in estimating them.

## Data 
Replication data for Becker, Bastian, and Francesco Colombo, “Contested Memories: The Political Effects of De-commemoration Proposals”. *Journal of European Public Policy*, December 21, 2025, 1–27. Available at [Harvard Dataverse](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/DGWJEY).  

## Results 
1. Replication is successful: the main and synthetic TWFE estimates and district-clustered standard errors match those published by Becker and Colombo. 
2. Parallel trends is dubious for many outcomes: only 12 of the 21 outcomes pass the pre-test, and Die Linke, whose results are of substantial importance to "Contested Memories", never passes.
3. All 12 intervals contain 0: under the Mikhaeil and Harshaw's framework, it may be that the Sassmannshausen Report had no effect on party vote shares. 
