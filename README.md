# Automating (In) Justice? An Adversarial Audit of RisCanvi – GitHub Repository 

The present repository is the quantitative analysis done for the Adversarial Audit of RisCanvi. At Eticas we wanted to contribute to the debate by conducting the first ever adversarial audit of an AI criminal justice system in Europe: the RisCanvi tool. In use since 2009 in Catalonia, Spain, and specifically designed for assessing recidivism and violence risk among inmates. RisCanvi wields influence over parole and sentencing decisions, and while some authors have raised concerns about its fairness, accuracy and transparency, most people, inmates, lawyers and court actors are unaware of its existence or inner workings. 

In our quest to understand RisCanvi, the Eticas team conducted an Adversarial Audit using a dual-method approach. This involved an Ethnographic Audit, which included interviews with inmates and staff both in and outside the criminal justice system, and a Comparative Output Audit, based on public data on the inmate population and recidivism, and comparing it with RisCanvi’s risk factors and risk behaviors. 

What we have found with RisCanvi is a system that is not known by those whom it impacts the most, inmates; that is not trusted by many of those who work with it, who are also not trained on its functioning and weights; that is opaque and has failed to adhere to current regulation on the use of automated decision-making systems in Spain, where AI audits are required since 2016. Above all, however, our data shows that RisCanvi may not be fair nor reliable, and that it has failed to do what AI should do best: standardize outcomes and limit discretion. Consistent with earlier studies, we do not find RisCanvi to be reliable, as this would require a clear relationship between risk factors, risk behaviors and risk scores.  

Based on the available data, we conclude that RisCanvi does not work, and is not currently able to provide the necessary guarantees to inmates, lawyers, judges and criminal justice authorities. The present repository includes the efforts developed by Eticas during the Comparative Output Audit. The process described by the repository includes four main analyses: logistic regression, intersection analysis, factor prevalence and spectral clustering.  

## What is in this repository

- The full audit report and the executive summary (PDF).
- The notebook `RisCanvi Audit (Python Code).ipynb`.
- `requirements.txt`: the library versions used to run the notebook, with Python 3.10.
- `codebooks/used_variables_codebook.xlsx`: the variables used by the audit.
- `img/`: figures produced by the code.

## Data

The audit uses public data published by the Center of Legal Studies and Specialized Training (CEJFE) of the Generalitat de Catalunya. We link to the source instead of republishing it: https://cejfe.gencat.cat/ca/investigacio/dades-obertes/presons/taxa-de-reincidencia-penitenciaria-2020 (dataset file: https://hdl.handle.net/20.500.14226/634)

To run the notebook, download the recidivism dataset ("Base de dades", XLSX) from CEJFE, save it as `reincidencia.xlsx` next to the notebook (3,651 records, 379 columns in the version we used). The original codebooks and reports are also published by CEJFE.

## License

- **Report, summary, codebook and images:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), in `LICENSE-CC-BY-4.0`. Attribution required: *Eticas Foundation, "Automating InJustice: An Adversarial Audit of RisCanvi"*.
- **Code in the analysis notebook:** MIT, in `LICENSE-MIT`.

The CEJFE dataset is not part of this repository and follows the conditions of its source.
