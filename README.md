# Stock Return and Risk Analysis

A comprehensive statistical analysis of S&P 500 stock data from 2015-2020, examining returns, risk patterns, and predictive relationships using advanced statistical and econometric methods.

## 📊 Project Overview

This project performs an in-depth analysis of historical stock price data using R and RMarkdown. It examines stock returns, volatility patterns, and tests various statistical hypotheses including autoregressive models, mediation/moderation effects, and comparative analysis across time periods.

**Dataset:** Yahoo Finance S&P 500 data (2015-2020)  
**Analysis Period:** Daily returns across 5+ years  
**Key Metric:** Daily percentage returns and log returns

## 📁 Project Structure

```
.
├── README.md                      # This file
├── stock_analysis.Rmd             # Main analysis script (R Markdown)
├── data/
│   └── yahoo_stock.csv            # Raw stock price data
└── output/
    ├── summary_statistics.csv     # Descriptive statistics
    ├── model_comparison.csv       # Regression model comparison
    ├── 01_price_timeseries.png    # Historical price plot
    ├── 02_returns_histogram.png   # Return distribution
    ├── 03_returns_boxplot.png     # Return quartiles & outliers
    ├── 04_monthly_returns_barchart.png  # Monthly aggregation
    ├── 05_qq_plot_normality.png   # Normality assessment
    ├── 06_linearity_test.png      # Linearity visualization
    ├── 07_correlation_heatmap.png # Variable correlations
    ├── 08_regression_diagnostics.png    # Model diagnostics
    ├── 09_moderation_analysis.png # Moderation effect plot
    ├── 10_ttest_comparison.png    # Period comparison
    ├── 11_anova_quarters.png      # Quarterly analysis
    └── 12_tukey_posthoc.png       # Post-hoc comparisons
```

## 🔍 Analysis Phases

### Phase 1: Data Loading & Preparation
- Import Yahoo Finance S&P 500 data
- Assess data structure and completeness
- Calculate daily and log returns

### Phase 2: Descriptive Statistics
- **Measures of Central Tendency:** Mean, median, mode
- **Dispersion Metrics:** Standard deviation, variance, range, IQR
- **Distribution Properties:** Skewness, kurtosis, five-number summary
- **Risk Metrics:** Annualized volatility

### Phase 3: Data Visualization
- Time series plot of closing prices
- Histogram with return distribution
- Boxplot of daily returns with outliers
- Monthly average returns bar chart

### Phase 4: Data Screening
- Missing value analysis
- Outlier detection (IQR method)
- Statistical assumption testing
- Normality tests (Shapiro-Wilk)
- Linearity assessment

### Phase 5: Correlation Analysis
- Correlation matrix of key variables
- Pearson, Spearman, and Kendall correlations
- Correlation heatmap visualization
- Significance testing

### Phase 6: Linear Regression Analysis
**Three predictive models compared:**
1. **AR(1) Model:** `Return(t) = α + β₁×Return(t-1) + ε`
2. **AR(2,5) Model:** `Return(t) = α + β₁×Return(t-1) + β₂×Return(t-2) + β₅×Return(t-5) + ε`
3. **Multiple Regression:** `Return(t) = α + β₁×Return(t-1) + β₂×Volume + ε`

**Diagnostics:**
- Residual plots and analysis
- Homoscedasticity test (Breusch-Pagan)
- Multicollinearity assessment (VIF)
- Model comparison (AIC, BIC, R²)

### Phase 7: Mediation & Moderation Analysis
- **Mediation:** Volume change as mediator of lagged return effect
- **Moderation:** High/low volume as moderator of return relationships
- Four-step mediation process and interaction term testing

### Phase 8: T-Test Analysis
1. **Independent Samples T-Test:** Pre-2018 vs Post-2018 returns
   - Levene's test for variance equality
   - Effect size (Cohen's d)
2. **Paired Samples T-Test:** Consecutive returns comparison
3. **One-Sample T-Test:** Mean return vs. zero

### Phase 9: ANOVA Analysis
- **One-Way ANOVA:** Returns across quarters (Q1-Q4)
- **Assumptions Testing:**
  - Levene's test for homogeneity of variance
  - Shapiro-Wilk test for normality
- **Post-Hoc Analysis:**
  - Tukey's HSD test
  - Bonferroni corrected pairwise comparisons
- **Effect Size:** Eta-squared

## 📈 Key Findings Summary

The analysis generates comprehensive results including:
- Summary statistics for all periods
- Correlation patterns between returns and lagged values
- Best-fit regression model identification
- Significant differences across time periods
- Quarterly variation patterns
- Outlier identification and characterization

## 🛠️ Dependencies

### R Libraries
```R
tidyverse       # Data manipulation and visualization
ggplot2         # Advanced plotting
corrplot        # Correlation matrices
moments         # Skewness and kurtosis
car             # VIF and Levene's test
lmtest          # Statistical hypothesis tests
zoo             # Time series operations
gridExtra       # Multiple plot arrangement
scales          # Formatting functions
```

### System Requirements
- R 4.0 or higher
- RStudio (recommended)
- ~50MB disk space for data and outputs

## 🚀 Usage

### Running the Full Analysis

1. **Install dependencies (if not already installed):**
   ```R
   install.packages(c("tidyverse", "corrplot", "gridExtra", "scales", 
                      "moments", "car", "lmtest", "zoo"))
   ```

2. **Execute the R Markdown file:**
   - Open `stock_analysis.Rmd` in RStudio
   - Click "Knit" button (or Ctrl+Shift+K)
   - Select output format (HTML, PDF, or Word)
   - Analysis will run and generate all outputs

3. **View Results:**
   - Console output with statistical tests and summaries
   - Generated CSV files in `output/` directory
   - PNG visualizations for all analyses

## 📊 Output Files

### CSV Files
- `summary_statistics.csv` - Descriptive statistics table
- `model_comparison.csv` - Regression model comparison metrics

### Visualizations
All PNG files (12 total) include:
- Price trends and return distributions
- Statistical test visualizations
- Regression diagnostics
- Comparison plots between groups
- Post-hoc analysis results

## 📝 Statistical Methods

### Hypothesis Tests
- **Shapiro-Wilk:** Normality of distributions
- **Breusch-Pagan:** Homoscedasticity
- **Levene's:** Equality of variances
- **Pearson/Spearman/Kendall:** Correlation significance

### Regression Diagnostics
- Residual analysis (Q-Q plots, residual plots)
- VIF for multicollinearity
- AIC/BIC model selection
- Adjusted R² for fit assessment

### Effect Sizes
- Cohen's d for t-tests
- Eta-squared for ANOVA
- Beta coefficients for regression

## 🎯 Key Insights

The analysis reveals:
- Distribution characteristics of daily returns
- Autocorrelation patterns in stock prices
- Volume effects on return behavior
- Temporal variations in market returns
- Deviation from normality assumptions
- Quarterly seasonality effects

## 📚 References

The analysis implements standard statistical and econometric techniques commonly used in:
- Financial time series analysis
- Asset return modeling
- Market risk assessment
- Predictive finance models
- Quantitative research

## 📄 License

This project is provided for educational and research purposes.

## ✍️ Author

Siddhesh Shinde

## 🤝 Contributing

This is an individual project. For improvements or questions, please review the analysis methodology.

---

**Last Updated:** February 2026  
**Analysis Type:** Descriptive & Inferential Statistics with Econometric Modeling