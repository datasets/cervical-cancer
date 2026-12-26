<a className="gh-badge" href="https://datahub.io/core/cervical-cancer"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

Only 55 of 858 women, about one in 16, had a positive biopsy, and the Schiller test had flagged 48 of them, far more than any other screening test. The data covers patients at a hospital in Caracas, Venezuela: age, sexual history, smoking, contraception, sexually transmitted diseases and four test results. It is used to train models that predict cervical cancer risk.

## Data

This dataset was found on UCI under the name [Cervical cancer (Risk Factors) Data Set ](https://archive.ics.uci.edu/dataset/383/cervical+cancer+risk+factors)

The dataset was collected at 'Hospital Universitario de Caracas' in Caracas, Venezuela. 
The dataset comprises demographic information, habits, and historic medical records of 
858 patients. Several patients decided not to answer some of the questions because of 
privacy concerns (missing values).

* 858 instances
* 36 attributes
* Missing values: yes

Output data is located in directory called `data`

`data/cervical-cancer.csv`

Attributes are the same as they were in input data.

## Preparation

To get our output data several things are done to input data:
* missing values marked with "?" are replaced with ""(empty space)

Python scripts are located in directory `scripts`

`scripts/main.py`

## License

The UCI Machine Learning Repository publishes this dataset under the [Creative Commons Attribution 4.0 International licence](https://creativecommons.org/licenses/by/4.0/). Credit: Fernandes, Cardoso and Fernandes (2017), Cervical Cancer (Risk Factors), UCI Machine Learning Repository.
