# Restaurant Hypothesis Testing

## Project Overview

This project applies classical statistical hypothesis testing to a real-world dataset of restaurants. The goal is to investigate whether certain operational and service-related attributes are associated with differences in restaurant ratings or business outcomes.

Using Python and SciPy, the notebook formulates clear null and alternative hypotheses, selects appropriate statistical tests, validates assumptions, and interprets results rigorously.

This project is designed to demonstrate:

* Sound hypothesis formulation
* Correct test selection
* Assumption checking
* Clean, reproducible analysis
* Clear statistical reasoning

---

## Research Questions

The analysis focuses on three primary hypotheses:

1. Do restaurants that are open have higher ratings than those that are closed?
2. Do restaurants that offer delivery receive lower ratings than those that do not?
3. Are restaurants that allow smoking less likely to be open?

Each question is tested using an appropriate inferential statistical method.

---

## Dataset

* Format: JSON Lines
* Source: business dataset
* Subset used: Businesses categorized as restaurants

### Key Fields Used

* `stars`: Average customer rating
* `is_open`: Business operational status
* `categories`: Business categories
* `attributes`: Dictionary of restaurant features

---

## Hypotheses and Methods

### Hypothesis 1

**Claim:** Restaurants that are open have better ratings than those that are closed.

* Null Hypothesis (H0): Mean rating of open restaurants ≤ mean rating of closed restaurants
* Alternative Hypothesis (H1): Mean rating of open restaurants > mean rating of closed restaurants
* Test Used: One-tailed two-sample t-test
* Variance Check: Levene’s test
* Final Test: Student’s t-test or Welch’s t-test depending on variance equality

---

### Hypothesis 2

**Claim:** Restaurants that deliver food have worse ratings.

* Null Hypothesis (H0): Mean rating of delivery restaurants ≥ mean rating of non-delivery restaurants
* Alternative Hypothesis (H1): Mean rating of delivery restaurants < mean rating of non-delivery restaurants
* Test Used: One-tailed two-sample t-test
* Variance Check: Levene’s test
* Final Test: Student’s t-test or Welch’s t-test depending on variance equality

---

### Hypothesis 3

**Claim:** Restaurants that allow smoking are less likely to be open.

* Null Hypothesis (H0): Smoking policy and open status are independent
* Alternative Hypothesis (H1): Restaurants allowing smoking are less likely to be open
* Test Used: Chi-square test of independence

**Note:** The dataset contained no restaurants that allowed smoking, making statistical testing infeasible for this hypothesis.

---

## Tools and Libraries

* Python
* Pandas
* SciPy
* JSON

---

## Project Structure

```text
.
├── dataset/
│   └── dataset.json
├── restaurant-hypothesis-testing.ipynb
├── README.md
```

---

## How to Run

1. Clone the repository

```bash
git clone https://github.com/AnubhavKarki/restaurant-hypothesis-testing.git
cd restaurant-hypothesis-testing
```

2. Install dependencies

```bash
pip install pandas scipy
```

3. Open the notebook

```bash
jupyter notebook restaurant-hypothesis-testing.ipynb
```

---

## Results Summary

* Open restaurants have a statistically higher average rating than closed restaurants
* Restaurants offering delivery show a statistically lower average rating
* Smoking policy could not be evaluated due to lack of data variability

All conclusions are drawn at a 5 percent significance level.

---

## Assumptions and Limitations

* Ratings are treated as continuous and approximately normally distributed
* Observations are assumed independent
* Dataset limitations affected the feasibility of some hypothesis tests

---

## Reproducibility

All analysis steps are contained in a single notebook with deterministic logic. Results can be reproduced by rerunning the notebook on the same dataset.

---

## Future Work

* Incorporate non-parametric tests where assumptions are violated
* Extend analysis to additional restaurant attributes
* Apply regression or causal inference techniques
* Visualize effect sizes and confidence intervals

---

## Author

Anubhav Karki

GitHub: [https://github.com/AnubhavKarki](https://github.com/AnubhavKarki)

---

## License

This project is released under the MIT License.
