# Credit Risk Modelling

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/) [![Jupyter](https://img.shields.io/badge/Notebooks-Jupyter-orange?logo=jupyter&logoColor=white)](https://jupyter.org/) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A notebook-led credit risk project covering loan-data preparation, probability-of-default modelling, exposure and loss estimation, model validation, and scorecard development.

## Contents

<details open>
<summary>Explore the notebooks and data</summary>

| File | Description |
| --- | --- |
| [`preprocessing.ipynb`](preprocessing.ipynb) | Data preparation and feature engineering. |
| [`PD Model Estimation.ipynb`](PD%20Model%20Estimation.ipynb) | Probability of default (PD) estimation. |
| [`LGD Model.ipynb`](LGD%20Model.ipynb) | Loss given default (LGD) modelling. |
| [`EAD Model.ipynb`](EAD%20Model.ipynb) | Exposure at default (EAD) modelling. |
| [`Expected Loss.ipynb`](Expected%20Loss.ipynb) | Expected-loss analysis. |
| [`PD model validation and Score Card.ipynb`](PD%20model%20validation%20and%20Score%20Card.ipynb) | PD model validation and scorecard workflow. The existing project describes a score range of 350–850 and conversion between default probability and score. |
| [`Data/`](Data/) | Project datasets and scorecard-related files. |
| [`Pickle Files/`](Pickle%20Files/) | Serialized project artifacts. |

</details>

## Getting started

1. Clone the repository and launch JupyterLab or Jupyter Notebook from its root.
2. Start with `preprocessing.ipynb`, then follow the modelling notebooks relevant to your analysis.
3. Install the Python packages imported by a notebook in your environment before running its cells.

Some input files are sizable. Review the data files and their source terms before redistribution. Model outputs are educational examples and should not be used as the sole basis for lending or other consequential decisions.

<details>
<summary>Suggested environment setup</summary>

```bash
python -m venv .venv
# Activate the environment, then install Jupyter and the packages imported by the notebooks.
python -m pip install jupyter
jupyter lab
```

</details>

## License

Project code is available under the [MIT License](LICENSE). Dataset and third-party artifact terms may differ and remain applicable.
