# Mechanistic Study of a Catalytic Wittig Reaction (CWR): Kinetic Datasets, Data Processing and Analysis

The purpose of this repository is to provide a transparent and reproducible record of how the experimental data were processed, make the resulting kinetic datasets available for re-analysis or further research and direct readers to the Auto-VTNA repository which was used for kinetic analysis of theses datasets. 

**CWR publication:** Reference will be added upon publication.

## IR Data Processing for the CWR Project

The folder "IR data processing for CWR project" contains the Jupyter notebook (.ipynb) used to process raw _in situ_ IR data into kinetic datasets for the main part of our study of a CWR system. The same Python code and Excel input file format were used for subsequent kinetic studies investigating the effects of the leaving group, electron-withdrawing group on the electrophile (CN, COOR and CONR2), solvent and temperature. 

The notebook processes IR time-series data together with reagent addition times, IR acquisition start times, and initial reagent concentrations to generate Excel datasets suitable for kinetic analysis. The code is adapted from code used in the recent [Sequential Addition Kinetic Elucidation (SAKE) project](https://doi.org/10.1039/d6re00214e) (see the [SAKE GitHub repository](https://github.com/ddalland/SAKE)).

**The IR processing folder includes:**

  • **Input Excel file** `Input data for _in situ_ IR scaling CWR.xlsx`: Raw IR data and experimental information required for processing.

  • **Jupyter notebook** `Scaling_of_IR_trends.ipynb`: Python code documenting the data processing workflow, available for other researchers to inspect and adapt.

  • **Output Excel file** `Kinetic dataset for initial VTNA study CWR.xlsx`: Processed kinetic datasets, organised into separate worksheets for standard, different excess (DE), doping, and same-excess experiments.
  
All kinetic datasets used in the study can be found as Excel files in the "All Kinetic Datasets" folder. 

## Kinetic Analysis Using Auto-VTNA

The automatic VTNA analysis of the kinetic datasets is discussed in detail in the associated publication and was carried out using the Auto-VTNA Calculator.

For more information about Auto-VTNA, see the [Auto-VTNA GitHub repository](https://github.com/ddalland/Auto-VTNA), which includes Jupyter notebook tutorials and links to YouTube tutorials demonstrating the GUI. The latest version of the GUI can be downloaded [here](https://drive.google.com/file/d/1ra1YQUa2ypbiGOw_JDwpM1DaLxHaxTH5/view).

For questions about using the code or requests for additional materials, please contact me through GitHub.
