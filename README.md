# Character N-gram Language Identifier

A Python implementation of a **statistical language identification system** based on probabilistic character n-gram models. The project explores different smoothing techniques, including Conditional Lidstone, Unconditional Lidstone, and Linear Interpolation, to classify text into six European languages.

## Overview

This project was developed as part of a Processament del Llenguatge Humà (from UPC) practical assignment. Its main purpose is to implement and evaluate a language identification system capable of determining whether a given sentence belongs to German, English, French, Italian, Dutch, or Spanish.

The system uses character trigrams to learn statistical language patterns from text corpora. During training, it builds frequency distributions for each language and subsequently calculates the log-probability of an input sentence under each language model. The language with the highest probability is selected as the prediction.

The project is organized into three main stages:

- **Text Preprocessing:** Five different preprocessing configurations are implemented to study the impact of text normalization, digit removal, punctuation filtering, and the removal of characters outside the selected European languages.
- **Language Modeling:** Several probabilistic models are implemented and compared:
  - Conditional Lidstone smoothing with global parameters.
  - Conditional Lidstone smoothing with individual vocabulary sizes (B) and global smoothing parameters (λ).
  - Conditional Lidstone smoothing with individual B and λ parameters for each language.
  - Unconditional Lidstone smoothing.
  - Linear Interpolation combining unigram, bigram, and trigram probabilities.
- **Evaluation and Experimentation:** The models are evaluated using training and validation splits, confusion matrices, and accuracy measurements. Different preprocessing configurations and smoothing parameters are tested to identify the best-performing model. The final model is also evaluated on independent test datasets, with an analysis of its classification errors.

The experiments identify the Conditional Lidstone model with global parameters and λ = 1.0 as the best configuration, achieving a validation accuracy of approximately **99.87%**.

> **Language Note:** Although this README and the repository structure are in English, the source code, comments, variable names, notebook explanations, and technical report are written primarily in **Catalan and Spanish**.

## Authors

- [**Uriel Gil Palma**](https://github.com/urielopp)
- **Hugo Ortí Toledo**

## Repository Structure

```text
character-ngram-language-identifier/
├── language_identification.ipynb  # Complete implementation, experiments and report
├── confusion_matrix.png           # Confusion matrix visualization
└── README.md                      # Project documentation
```

## Requirements & Data

### Software & Libraries

- **Python 3.x**
- [**NLTK**](https://www.nltk.org/) (used for character n-gram extraction, frequency counting, and collocation analysis).
- [**Pandas**](https://pandas.pydata.org/) (used for confusion matrix construction and data handling).
- [**Seaborn**](https://seaborn.pydata.org/) (used for confusion matrix visualization).
- [**Matplotlib**](https://matplotlib.org/) (used for plotting and visualization).

The project also uses Python standard libraries:
- `re` (regular expressions for text preprocessing).
- `math` (logarithmic probability calculations).

Install the required external dependencies via `pip`:

```bash
pip install nltk pandas seaborn matplotlib
```

The implementation is contained in a Jupyter Notebook, so a Jupyter environment is also required to execute it.

### Data

The project uses the **Wortschatz Leipzig Corpora Collection** as its source of textual data.

Six languages are considered:

- German (`deu`)
- English (`eng`)
- French (`fra`)
- Italian (`ita`)
- Dutch (`nld`)
- Spanish (`spa`)

The original datasets contain:
- **Training data:** 30,000 sentences per language.
- **Test data:** 10,000 additional sentences per language.

For model development, the training datasets are divided into:
- 80% for model training.
- 20% for validation and model evaluation.

The following files are expected for each language:

```text
deu_trn.txt    eng_trn.txt    fra_trn.txt
ita_trn.txt    nld_trn.txt    spa_trn.txt

deu_tst.txt    eng_tst.txt    fra_tst.txt
ita_tst.txt    nld_tst.txt    spa_tst.txt
```

**Important:** The original datasets are not included in this repository. They must be obtained separately from the Leipzig Corpora Collection and placed in the expected corpus directory before running the notebook.

## Usage

Open `language_identification.ipynb` using Jupyter Notebook or JupyterLab.

The notebook contains the complete implementation and execution of the experiments, including:

1. Text preprocessing with five different configurations.
2. Training of the different probabilistic language models.
3. Comparison of smoothing techniques and parameter configurations.
4. Hyperparameter optimization for the selected model.
5. Evaluation on independent test datasets.
6. Confusion matrix generation and classification error analysis.

**Note:** The original notebook uses absolute local file paths to access the Leipzig corpus datasets. These paths must be adapted to the location of the datasets on the machine where the notebook is executed.

Once the datasets are available and the paths are correctly configured, execute the notebook cells sequentially to reproduce the experiments and results.
