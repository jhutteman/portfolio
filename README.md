# Jonathan Hutteman
## Data Science Graduate

Matthews, NC (Charlotte area) · [GitHub](https://github.com/jhutteman)

### Table of Contents
- [About Me](#about-me)
- [Education](#education)
- [Work Experience](#work-experience)
- [Projects](#projects)
  - [Immigration and Demographic Change in North Carolina](#immigration-and-demographic-change-in-north-carolina)
  - [Socioeconomic Factors and Larceny Rates in U.S. Regions](#socioeconomic-factors-and-larceny-rates-in-us-regions)

---

### About Me

I'm a recent graduate with a B.S. in Data Science from UNC Charlotte, looking for an entry-level role
in data science or data analytics. I like turning messy data into clear, honest findings, and I'm
building my skills through hands-on projects on real-world problems.

I work in Python (pandas, scikit-learn, matplotlib), SQL and Excel, and my projects cover the full
process: cleaning and combining raw data, exploring it, building and checking models, and writing
up the results so they're easy to follow and reproduce.

---

### Education

**University of North Carolina at Charlotte**  
*B.S. in Data Science, Minor in Mathematics*  
*Graduated May 2025*  

- **Relevant Coursework:** Machine Learning, Data Visualization, Algorithms Analysis, AI, Database
  Management, Statistical Methods, Data Structures, Linear Algebra

---

### Work Experience

#### **Stock Associate**  
**ALDI** — Charlotte, NC  
*Jul 2023 – Aug 2024*  

- Maintained inventory accuracy across 1,000+ SKUs in a high-throughput retail environment while
  ensuring consistency under time-sensitive conditions.

---

### Projects

#### Immigration and Demographic Change in North Carolina
*Python, pandas, scikit-learn, Random Forest, PCA, K-Means, DBSCAN, U.S. Census ACS data*  
**[View the code on GitHub](https://github.com/jhutteman/nc-immigration-trends)**

![North Carolina's foreign-born population, 2012–2023](https://raw.githubusercontent.com/jhutteman/nc-immigration-trends/main/figures/fig01_foreign_born_population.png)

- Combined 11 years of American Community Survey data (2012–2023; no 2020 release) from the raw
  Census downloads into one clean dataset, with a script that standardizes labels that changed
  between years.
- Tracked North Carolina's foreign-born population as it grew by a third, from 748,000 (7.7% of
  residents) to 995,000 (9.2%), along with statewide trends in education, employment and immigrants'
  region of birth.
- Used PCA and K-Means to group the years into three periods (2012–2014, 2015–2018, 2019–2023;
  silhouette score 0.62), and Random Forest models to see which indicators track the employment rate,
  checked with leave-one-out cross-validation.
- Rebuilt the original cloud notebook to run locally, and documented where rerunning the analysis
  corrected the submitted paper, including a 2023 Census definition change that had overstated the
  foreign-born count.

---

#### Socioeconomic Factors and Larceny Rates in U.S. Regions
*Python, pandas, scikit-learn, GeoPandas, Random Forest, CART, Gradient Boosting, K-Means*  
**[View the code on GitHub](https://github.com/jhutteman/larceny-rates-analysis)**

![U.S. regions used in the analysis](https://raw.githubusercontent.com/jhutteman/larceny-rates-analysis/main/figures/fig02_us_regions_map.png)

- Analyzed how income, poverty, employment and racial composition relate to larceny rates in 2,215
  U.S. communities, narrowing a 147-column dataset to nine features grounded in criminology theory.
- Trained CART, Random Forest and Gradient Boosting models separately for five U.S. regions, and
  compared Logistic Regression (77% accuracy classifying above- vs. below-median larceny rates),
  Linear Regression and Random Forest on the full dataset.
- Found median income, the number of residents below the poverty line and racial composition to be
  the strongest predictors, and grouped communities by socioeconomic profile with K-Means.
- Cleaned up and reproduced the original analysis to run locally, correcting a silhouette-score typo
  and a mislabeled model in the submitted paper.
