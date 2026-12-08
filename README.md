# TCGA p53 Capstone Project
## Context & Question
  P53 is a tumour suppressor and is the most commonly mutated gene in human cancers. For this reason p53 is an attractive target for chemotherapies. For this reason, investigation of p53 regulators is a lucrative field of study.
  
  This project aims to answer the question "Does the assigned gene's expression respond to the loss of p53 function in human tumours - and if so, in which direction?". 
  
## Assigned Gene & Cancer Type
  The assigned cancer type was pancreatic adenocarcinoma (PAAD), a cancer with a low 5 year survival rate of only ~10%, that affects the pancreas and is common with suboptimal therapies (via chemotherapy or surgery). Which highlights the importance of researching possible drug targets. The assigned gene was MDM2, a gene that encodes RING-type ubiquitin ligase which is known to promote tumour growth through the suppression of tumour suppression genes such as P53, which limits a cell's/organism's ability to execute a tumour-suppressive stress response.
  
  <img width="755" height="265" alt="image" src="https://github.com/user-attachments/assets/ea23c61d-b726-415d-9078-e2dcfc453762" />
  
Fig 1. Shows the traditional regulatory interaction of MDM2 and p53. (Nag et al., 2013)

## How to Run 
  All notebooks can be run on Google Colab, or locally on VS Code. Check that the following packages are installed for code to run correctly:
  - **pandas:** used for analysing, cleaning and manipulating data 
  - **numpy:** used for working in arrays
  - **matplotlib:** used for creating graphs for visualisation
  - **SciPy:** used for manipulating images and solving scientific/mathematical problems
  Ensure to run cells in order, and to alter the STUDENT_ID accordingly to "jt602" for relevant analysis/data for this iteration.
    
## Inputs & Outputs
The expected inputs for this project are Patient Phenotype Data and Gene Expression Data, both as CSVs. Patient Phenotype Data can be "messy" as the function of Notebook 1 is to clean it.

For outputs, Notebook 1 should produce a cleaned dataframe with consistent formatting and no duplicates, to provide a concise and reliable summary of patient population. Notebook 2 should produce a summary the data groups compared against one another as well as a graph that shows the information. Finally, Notebook 3 should show whether the difference in expression of MDM2 between p53 mutants and wild-types is caused by copy number.

## Code Design & Testing
### Notebook 1: Cohort Table Cleaning
 Cleans original data set into a consistent and more legible dataset by standardising data and  handles missing/invalid values as well as removing duplicates. Outputs descriptive statistics summarising the data.

 Tests check that all required data is present and that the output is a Pandas Dataframe. The values are handled accordingly and that data is consistent.
 
### Notebook 2: p53 Analysis
  Analyses the data set by summarising expression levels, performing statistical comparisons and producing a graph visualisation as seen below.

  <img width="889" height="590" alt="image" src="https://github.com/user-attachments/assets/69147b2e-69a0-40fa-aadb-67f6e1687d91" />

  Tests check the plotting of the graph, relevant calculations, check that the output is exactly as requested.
  
### Notebook 3: Extension (Choice B - Is it really p53, or just gene dosage?)
  Analyses gene dosage across groups to investigate whether gene copy number has an effect, which effects the conclusion of notebook 2.

  Checks formatting and that significance, p-values are aligned correctly, that statistical calculations are consistent and that group sample sizes are correct.

## A Quick Answer
  The analyses from notebooks concluded that there was strong evidence that MDM2 is a target for p53 (p-value 0.002) and that MDM2 is significantly downregulated in PAAD (p-value 5.8x10^-32) where p53 mutant is present in sample.

  The extension task B investigated whether gene dosage could be the cause of the result in notebook 2. The analysis concluded the gene dosage did not have a significant effect on difference in gene expression (p-value 0.1). This improves the validity of the result of notebook 2 as it rules out gene dosage being an underlying factor.
