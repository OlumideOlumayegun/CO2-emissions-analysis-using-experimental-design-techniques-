# CO₂ Emissions Analysis Using Experimental Design Techniques

![banner image](images/banner_image.png)

## Overview

This project investigates the environmental impact of different fuel sources on CO₂ emissions across multiple geographical regions using statistical analysis and experimental design techniques.

The analysis was implemented in Python using a Jupyter Notebook and focuses on:

- Identifying the experimental design type
- Exploring CO₂ emission patterns across regions and fuel sources
- Performing statistical hypothesis testing
- Conducting post-hoc pairwise comparisons with multiple-testing correction

The project demonstrates the application of exploratory data analysis (EDA), ANOVA testing, and statistical inference in an environmental and energy-sector context.

---

## Project Objectives

The project aims to:

- Determine whether the experiment follows a:
  - **Factorial Design**, or
  - **Randomized Block Design**
- Visualise CO₂ emissions by geographical region and fuel source
- Identify the region–fuel combination with the highest median CO₂ emissions
- Test whether fuel source significantly affects CO₂ emissions within each region
- Perform post-hoc pairwise comparisons where significant differences exist
- Apply Bonferroni correction to control for multiple comparisons

---

## Experimental Scenario

An environmental research team collected data to study the impact of fuel sources on CO₂ emissions across four geographical regions:

- North
- South
- East
- West

The fuel sources evaluated include:

- Natural Gas
- Biofuel
- Coal

The resulting CO₂ emissions were measured to assess environmental impact and determine whether emissions differ significantly between fuel types and locations.

---

## Technologies Used

### Programming Language
- Python

### Libraries
- pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Statsmodels

---

## Project Structure

```text
├── notebook/
├── data/
├── requirements.txt
├── README.md
```
---

## Methodology

### 1. Data Inspection

The datasets were inspected using:

* `.head()`
* `.columns`

to identify the dataset matching the environmental experiment scenario.

---

### 2. Experimental Design Identification

The experiment structure was analysed to determine whether it represented:

* a factorial design, or
* a randomized block design.

The selected dataset contained:

* multiple independent variables:

  * region
  * fuel source

and one response variable:

* CO₂ emissions

This structure indicated a **randomized block design**.

---

### 3. Exploratory Data Analysis

A boxplot visualisation was created using Seaborn to compare:

* CO₂ emissions
* geographical regions
* fuel sources

The analysis also identified the region and fuel source combination with the highest median CO₂ emissions.

---

### 4. Statistical Testing

One-way ANOVA was applied within each geographical region using:

```python
scipy.stats.f_oneway()
```

This tested whether mean CO₂ emissions differed significantly between fuel sources.

The analysis generated:

* F-statistics
* p-values

for each region.


### 5. Post-Hoc Analysis

Where ANOVA results were significant:

* pairwise independent t-tests were performed
* Bonferroni correction was applied using:

```python
statsmodels.sandbox.stats.multicomp.multipletests()
```

This controlled the family-wise error rate caused by multiple comparisons.

---

## Key Findings

* The experiment was identified as a **randomized block design**
* Several fuel-source comparisons showed statistically significant differences in CO₂ emissions
* Most corrected p-values remained below 0.05 after Bonferroni correction
* Certain fuel sources consistently produced higher emissions across regions

---

## Example Visualisations

The project includes:

* Boxplots of CO₂ emissions by region and fuel source
* Statistical comparison outputs
* Corrected p-value analysis

![boxplot](./images/boxplot.png)

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/OlumideOlumayegun/CO2-emissions-analysis-using-experimental-design-techniques-.git
```

---

### 2. Navigate to the Project Directory

```bash
cd CO2-emissions-analysis-using-experimental-design-techniques-
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
nootbook/co2_analysis_notebook.ipynb
```

---

## Learning Outcomes

This project demonstrates practical skills in:

* Experimental design analysis
* Exploratory data analysis (EDA)
* Statistical hypothesis testing
* ANOVA
* Post-hoc analysis
* Multiple-testing correction
* Scientific data visualisation
* Environmental data analytics

---

## Acknowledgement

This project was completed as part of a guided Data Science project inspired by learning materials and practical assessments provided by [DataCamp](https://www.datacamp.com?utm_source=chatgpt.com).


## Author

Olumide Olumayegun

Data Scientist | AI Application Developer | Cloud Engineer

---

## License

This project is licensed under the MIT License.

