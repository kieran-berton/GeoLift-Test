## Repository Structure

* **Analysis Notebook:** [Geo-Lift Analysis Notebook](notebooks/geolift_analysis.ipynb) — End-to-end Geo-lift incrementality test walkthrough in Python (`statsmodels`), covering exploratory data analysis, pre-period validation (completeness, volume, parallel trends, leave-one-out checks, volatility, and spillover), two-way fixed effects Difference-in-Differences (DiD) modeling, indexed cumulative `Revenue` visualizations, iROAS calculation, and Monte Carlo power/placebo simulations in the Appendix.
* **Data:**
  * [Pre-Test Data](data/raw/PreTest-SampleData.csv) — 90 days of pre-test daily `Revenue` across 40 US cities (`2024-01-06` to `2024-04-04`).
  * [Post-Test Data](data/raw/PostTest-SampleData.csv) — Post-test daily `Revenue` panel including the 22-day active test window (`2024-03-01` to `2024-03-22`) for Austin, Boston, and Denver vs. 37 control markets.

*Source: [GeoLift by Recast Quick Start Guide](https://geolift-docs.getrecast.com/docs/quick-start-guide)*