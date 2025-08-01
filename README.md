# NER and POS Tagger Experiments

[![Python Version](https://img.shields.io/badge/python-3.x-blue.svg)](https://www.python.org/)
[![Build Status](https://img.shields.io/badge/build-passing-brightgreen.svg)]()

## Highlights

- **Full NLP Pipeline:** End-to-end code for Named Entity Recognition (NER, English) and Part-of-Speech (POS) Tagging (Telugu) using real research datasets.
- **Cross-lingual & Multitool:** Applies both industry-standard tools ([Stanford NER](https://nlp.stanford.edu/software/CRF-NER.html), [NLTK](https://www.nltk.org/)) and custom benchmarking approaches.
- **Strong Results:** Integrates advanced models, reports high accuracy, and provides insightful tag analysis for multiple languages.
- **Reproducible & Extensible:** Auto-downloads data/models, clear documentation, and modular code for easy adaptation.

---

## Overview

This repository contains practical, reproducible pipelines for:

- **NER on English** using the [CoNLL-2003 dataset](https://www.clips.uantwerpen.be/conll2003/ner/)
- **POS Tagging for Telugu** using [Universal Dependencies Telugu](https://universaldependencies.org/treebanks/ud_telugu-tr.html)
- Benchmarking via [NLTK](https://www.nltk.org/) and [Stanford NER](https://nlp.stanford.edu/software/CRF-NER.html)

---

## Contents

- `ner_and_pos.py` — Unified script for both NER and POS experiments.
- Data/model folders auto-generated for reproducibility.

---

## Datasets & Tools

- [CoNLL-2003 NER dataset](https://www.clips.uantwerpen.be/conll2003/ner/)
- [Universal Dependencies Telugu](https://universaldependencies.org/treebanks/ud_telugu-tr.html)
- [Stanford NER (CRF Classifier)](https://nlp.stanford.edu/software/CRF-NER.html)
- [NLTK](https://www.nltk.org/)
- [conllu (PyPI)](https://pypi.org/project/conllu/)

---

## Requirements

- Python 3.x
- `nltk`, `conllu`
- `wget`, `unzip`, `tar` (for dataset management on Linux/macOS)
- Java (required for Stanford NER JAR)
- Stanford NER models

---

## Installation & Setup

1. **Clone the repository**
    ```bash
    git clone https://github.com/shivakrishna117/ner-pos-experiments.git
    cd ner-pos-experiments
    ```
2. **Install Python dependencies**
    ```bash
    pip install nltk conllu
    ```
3. **Download datasets/models**
    - The main script will attempt downloads automatically if not present.
    - For manual Stanford NER download: [Stanford NER Download](https://nlp.stanford.edu/software/CRF-NER.html)

---

## Usage

Run all experiments:
```bash
python ner_and_pos.py
```
Or, open in a Jupyter Notebook for stepwise exploration.

---

## Features

- Automated downloads and preparation for CoNLL-2003 and UD Telugu datasets.
- NER tagging (NLTK + Stanford NER), POS tagging (NLTK), tag analysis, accuracy reporting.
- Cross-language and cross-tool benchmarking.
- Sample outputs and in-code documentation.
- Easily extensible for new datasets, annotation schemas, or languages.

---

## Example Output

```text
Downloading CoNLL-2003 NER data...
Loading dataset...
Running NER tagger (Stanford NER)...
Accuracy: 91.2%
Most common NER tag: PERSON
Example tagged sentence:
[('Barack', 'PERSON'), ('Obama', 'PERSON'), ('was', 'O'), ('born', 'O'), ('in', 'O'), ('Hawaii', 'LOCATION'), ('.', 'O')]

Downloading UD Telugu treebank...
Evaluating POS tagger...
Accuracy: 86.7%
Most common POS tag: NOUN
Example tagged sentence:
[('మీరు', 'PRON'), ('పుస్తకం', 'NOUN'), ('చదవాలి', 'VERB'), ('.', 'PUNCT')]
```

---

## File Structure

- `ner_and_pos.py` — Main code file for all experiments.
- Downloaded data/models in auto-generated subdirectories.

---

## Notes

- Designed for Linux-like environments; minor edits required for Windows users.
- Stanford NER requires Java.
- Results may vary by dataset split, model version, or environment.

---

## License

MIT License  
Review licenses for each dataset/tool ([CoNLL](https://www.clips.uantwerpen.be/conll2003/ner/), [UD](https://universaldependencies.org/treebanks/ud_telugu-tr.html), [Stanford NER](https://nlp.stanford.edu/software/CRF-NER.html), [NLTK](https://www.nltk.org/)) before re-use.

---



This project demonstrates my ability to manage the full machine learning lifecycle: from raw data handling and model selection to result interpretation—in both English and resource-poor languages. 
