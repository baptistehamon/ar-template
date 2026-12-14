# [Article-Repo] Title of the Article 

## Abstract

Abstract of the article as it appears in the manuscript.

*__Keywords:__ Keyword N1; Keyword N2; Keyword N3*

## Contents

This folder contains the code used for the analysis and the notebooks used to generate the figures presented in the manuscript. The [_src_](./src/) directory contqaains the scripts used for the analysis, the [_notebooks_](./notebooks/) directory contains the notebooks used to generate the figures, and the [_figs_](./figs/) directory contains the figures of the manuscript.

### Files

| Name | Description |
| ---------| --------- |
| [`file1.py`](./src/) | Description of file1.py. |
| [`file2.py`](./src/) | Description of file2.py. |
| [`file3.py`](./src/) | Description of file3.py. |
| ... | ... |

### Notebooks

| Name | Description |
| ---------| --------- |
| [`notebook1.ipynb`](./notebooks/) | Description of notebook1.ipynb. |
| [`notebook2.ipynb`](./notebooks/) | Description of notebook2.ipynb. |
| [`notebook3.ipynb`](./notebooks/) | Description of notebook3.ipynb. |
| ... | ... |


### Figures

| Number | Code | Caption |
| ---------| --------- | --------- |
| [Figure 1](./figs/) | [x](./notebooks/) | Caption of Figure 1. |
| [Figure 2](./figs/) | | Caption of Figure 2. |
| [Figure 3](./figs/) | [x](./notebooks/) | Caption of Figure 3. |

## Usage

### Installation

To run the code, you will need to set up a Python environment with the required dependencies. You can do this by creating a new conda environment using the provided `environment.yml` file as follows:

```bash
conda env create -f environment.yml
```

### Data

The following data is required to conduct the analysis:

| Name | Description | Reference |
| ---- | ----------- |-----------|
| Dataset1 | Description of Dataset1. | Reference for Dataset1. |
| Dataset2 | Description of Dataset2. | Reference for Dataset2. |
| Dataset3 | Description of Dataset3. | Reference for Dataset3. |

### Analysis

The analysis can be reproduced by running the scripts in the [_src_](./src/) directory. Note that the paths to the data files need to be updated. The scripts should be run in the following order:

1. `file1.py` to perform the first step of the analysis.
2. `file2.py` to perform the second step of the analysis.
3. `file3.py` to perform the third step of the analysis.
