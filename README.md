# GeneSpecies Classifier: Gene Family and Species Identification from DNA Using k-mer and Ortholog-Aware Features



# Group Members (Name – Student IDs)
- Dipti Banik – 2026-2-96-004
- Akhiba Akhter – 2026-2-96-002
- Shawchol Chandro Ghosh – 2026-2-96-022
- Auparajita Roy – 2026-2-96-004
- Ariful Islam - 2026-2-96-023
# Project Resources
- Overleaf Project Link: https://www.overleaf.com/project/6b28fd4b9ab61d4114ec328e
- GitHub Repository Link: https://github.com/shawchol/CSE526_Shawchol_Dipti_Akhiba_Auparajita_Ariful_GroupNo-6
- Dataset Name and Link: DNA Sequence Dataset (Kaggle) – https://www.kaggle.com/datasets/nageshsingh/dna-sequence-dataset
- Google Drive Project Folder Link: https://drive.google.com/drive/folders/1AUBEZve5D-Rtwv2reVcV-FULM7t04OT1?usp=sharing
- Related Research Papers Folder Link: https://drive.google.com/drive/folders/1cwD_3ksHnylWfEqbcWhsYG4vwBjDYs9y?usp=drive_link
- Apps Link: https://inspiring-gnome-d05a93.netlify.app/?fbclid=IwY2xjawWWQjNleHRuA2FlbQIxMABwZG9mBWJyaWQRMUVmTFdtdXJldGFuRnNsaktzcnRjBmFwcF9pZBAyMjIwMzkxNzg4MjAwODkyAAEfrZlBj3x0SRRbFpZsx56lqArRox5M68bN62X5eTzLHNZzIObMk2p8vPEXNOs_aem_o-35vr8GeKa7uKsED8PZxA


# Individual Contributions
- Dipti Banik: Conceptualization, Data Preprocessing, Algorithm Implementation, Experimentation, Formal Analysis, Validation, Visualization, Literature Review, Methodology Flowchart and Result Writing, Presentation Slides, Writing- Review and Editing, Project Coordination.
- Akhiba Akter:  Algorithm Implementation,Data Preprocessing,Validation, Experimentation, Formal Analysis, Visualization, Presentation Slides, Review and Editing.
- Shawchol Ghosh: Experimentation, Software Development,Writing- Review and Editing,Presentation Slides, Validation,Visualization, Formal Analysis:
- Auparajita Roy: Dataset Finding, Methodology and Result Writing.
- Ariful Islam: Experimentation,Formal Analysis.

# Reproducibility
- Required software and libraries: Python 3, Kaggle Notebook, NumPy, pandas, Matplotlib, scikit-learn, imbalanced-learn, XGBoost, TensorFlow/Keras, Biopython, SHAP
- Installation instructions: `pip install -r requirements.txt`
- Instructions to execute the code: Open the notebook in the `code` folder on Kaggle, attach the DNA sequence dataset linked above, check the dataset path, and select Run All.
- Instructions to reproduce the results: Use random seed 42 and run all cells in order. The dataset (6,882 raw sequences, 5,995 after cleaning; Human, Chimpanzee and Dog) is split by stratified sampling. Features are overlapping 3–7-mer TF-IDF, GC content, sequence length and nucleotide frequencies. SMOTE and class weights are applied to the training data only. Five models are tuned with 3-fold cross-validation and evaluated using accuracy, precision, recall, F1-score, balanced accuracy, ROC-AUC, confusion matrices and SHAP.
