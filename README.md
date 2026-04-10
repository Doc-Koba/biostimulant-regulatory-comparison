# Biostimulant Regulatory Comparison

This repository contains the code, derived datasets, and supplementary materials for a comparative analysis of plant biostimulant regulatory frameworks across 10 jurisdictions.

## Overview

This project compares regulatory approaches to plant biostimulants across 10 jurisdictions:

- European Union
- United States (California)
- United Kingdom
- Brazil
- China
- Japan
- India
- Australia
- Canada
- New Zealand

The study focuses on:

- definitions and regulatory object
- legal positioning within existing regulatory systems
- premarket control pathways
- safety and efficacy requirements
- labelling and packaging rules
- transitional measures and enforcement-related provisions

## Repository structure

```text
.
├── notebooks/
│   └── Biostimulant_Regulatory_Comparison.ipynb
├── data/
│   ├── raw/                # optional: do not upload copyrighted source PDFs unless permitted
│   ├── derived/            # structured outputs generated from the pipeline
│   └── README.md
├── outputs/
│   ├── comparison_matrix/
│   ├── llm_synthesis/
│   ├── cross_validation/
│   └── reports/
├── docs/
│   ├── tables/
│   └── figures/
├── requirements.txt
├── LICENSE
└── README.md
```
## What is included

This repository may include:

Google Colab notebook used for document processing and comparative analysis
file manifest and corpus metadata
page-level text extraction outputs
chunked and structured intermediate data
comparison matrices
jurisdiction-level summaries
LLM-assisted synthesis outputs
cross-validation reports
supplementary tables and figures for the manuscript

## What may not be included

Some original source documents may be subject to copyright, licensing, or redistribution restrictions. For that reason, the repository may not include all original PDFs. Instead, the repository provides derived outputs and documentation sufficient to understand and, where permitted, reproduce the workflow.

If original documents are not redistributed here, the repository should include:

a source document inventory
document metadata
retrieval notes or public source links where appropriate
instructions for rebuilding the corpus locally

## Regulatory corpus

The corpus consists of official legal and administrative materials, including:

legislation
implementing regulations
consolidated regulations
guidance documents
notices
FAQs
registration guidance
administrative service guides

The analytical unit of the study is the jurisdiction-level regulatory corpus, not an individual commercial product.

A summarized corpus table should appear in the manuscript as Table 1, while the full inventory of source documents should be provided as Appendix Table A1.

## Analytical scope

The study examines regulatory responses to plant biostimulants or functionally comparable products across jurisdictions. It does not evaluate whether specific products are legally compliant or suitable for market entry in a given jurisdiction.

The comparative framework focuses on five broad analytical dimensions:

regulatory object and definition
legal positioning within existing regulatory systems
premarket control pathways
safety and efficacy evidence requirements
downstream governance, including labelling and transitional provisions

## Workflow summary

The analytical workflow consists of the following stages:

corpus collection and file manifest generation
page-level text extraction from PDF documents
OCR fallback for low-text or image-based pages
document segmentation into section-level chunks
rule-based extraction of comparison fields
generation of jurisdiction-level summaries and comparison matrices
LLM-assisted comparative synthesis
cross-validation across model outputs
researcher-led verification against primary source documents

The study treats LLM outputs as assistive analytical tools rather than final legal determinations.

Computational environment

## Computational processing was conducted in Google Colaboratory using Python 3.10.12.

The workflow uses Python libraries for:

PDF text extraction
OCR
tabular extraction
text preprocessing
similarity analysis
visualization
LLM-assisted synthesis

Exact dependency versions should be recorded in requirements.txt.

## Installation

To install the Python dependencies locally:
```text
pip install -r requirements.txt
```

If OCR-related system packages are required, install them separately as needed. These may include:

tesseract-ocr
tesseract-ocr-jpn
tesseract-ocr-por
poppler-utils

## Running the notebook

The main workflow is provided in:

notebooks/Biostimulant_Regulatory_Comparison.ipynb

You can run the analysis in either of the following ways:

Option 1: Google Colab
Open the notebook in Google Colab.
Upload the required source files.
Run the notebook cells in order.
Export the generated outputs.
Option 2: Local environment
Clone this repository.
Install dependencies from requirements.txt.
Ensure OCR and PDF system dependencies are installed.
Open the notebook locally in Jupyter.
Adjust file paths as needed and run the workflow.

## Data organization

Suggested internal organization:

data/raw/ for source files that can be stored locally or redistributed legally
data/derived/ for intermediate or cleaned data products
outputs/comparison_matrix/ for wide and long comparison outputs
outputs/llm_synthesis/ for model-generated comparative summaries
outputs/cross_validation/ for model consistency checks
outputs/reports/ for integrated narrative reports
docs/tables/ and docs/figures/ for manuscript-ready supplementary materials

If copyrighted source PDFs are excluded, data/raw/README.md should explain how to reconstruct the source corpus.

## Reproducibility

To support reproducibility, this repository should include, where shareable:

file manifest
corpus metadata
structured extraction outputs
comparison matrices
jurisdiction summaries
LLM synthesis outputs
cross-validation reports
supplementary tables and figures
instructions for rerunning the workflow

For full reproducibility, archive a fixed release of this repository and record:

exact package versions
notebook version
execution date
model names used for LLM-assisted steps
manuscript version or analysis release identifier

## Code and data availability

The Google Colab notebook, extraction rules, prompt templates, and shareable derived data used in this study are available in this repository.

GitHub repository:

[GitHub repository URL to be inserted]

Archived release:

[Zenodo DOI to be inserted]

Associated manuscript:

[Article DOI to be inserted after publication]

## Citation

If you use this repository, please cite the associated article and, where applicable, the archived repository release.

Example placeholder:

[Author(s)]. Comparative analysis of plant biostimulant regulations across 10 jurisdictions. [Journal, Year]. DOI: [to be inserted].

[Author(s)]. Biostimulant Regulatory Comparison (Version X.X) [Data/code]. Zenodo. DOI: [to be inserted].
License

This repository is distributed under the terms of the license specified in LICENSE.

Suggested options include:

MIT License
BSD 3-Clause License
CC BY 4.0 for documentation or derived text outputs

Choose a license that matches your intended reuse policy and the legal status of the included materials.

## Limitations

This repository contains computationally assisted comparative outputs and should not be interpreted as providing legal advice.

Important limitations include:

uneven document availability across jurisdictions
OCR errors in scanned or low-quality documents
multilingual extraction challenges
rule-based false positives or missed matches
variability in LLM-generated summaries
possible divergence between public guidance and actual enforcement practice

Primary legal interpretation should always be confirmed against the original source documents.

Contact

For questions about the repository, manuscript, or reuse of the materials, please contact:

Name: [to be inserted]
Affiliation: [to be inserted]
Email: [to be inserted]

## Acknowledgment

This repository supports a comparative legal and policy analysis of plant biostimulant regulation. It was developed to improve transparency, traceability, and reproducibility in computationally assisted regulatory comparison.
