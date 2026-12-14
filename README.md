# MSCS 634 – Lab 6: Association Rule Mining with Apriori and FP-Growth

**Name:** Anuj Shrestha  
**Course:** MSCS 634 – Advanced Big Data and Data Mining

## Purpose
This lab applies two frequent-pattern mining algorithms, Apriori and FP-Growth, to a public market-basket dataset (*Groceries*: 9,835 real grocery transactions, 169 distinct items). The work covers data cleaning and exploration, mining frequent itemsets with both algorithms at the same support threshold, comparing their output and run time, generating association rules (support, confidence, lift), and visualizing the results with Seaborn.

## Repository Contents
- `notebooks_Lab6_Assignment_Anuj_Shrestha.ipynb` – the full notebook, with all outputs
- `groceries.csv` – the transaction data (one basket per line)
- `cooccurrence_heatmap.png` – co-occurrence of the 15 most popular items
- `confidence_vs_lift.png` – scatter plot of the generated rules
- `README.md` – this summary

## How to Run
Keep `groceries.csv` in the same folder as the notebook, then choose Restart & Run All. Required libraries: pandas, numpy, matplotlib, seaborn and mlxtend (`%pip install mlxtend` if it is missing).

## Results

| | Apriori | FP-Growth |
|---|---|---|
| Frequent itemsets (min_support = 0.01) | 333 | 333 |
| Rules (min_confidence = 0.30) | 125 | 125 |

Both algorithms returned identical itemsets, support values and rules. Median run times over five repeats:

| min_support | Itemsets | Apriori (s) | FP-Growth (s) |
|---|---|---|---|
| 0.02 | 122 | 0.018 | 0.047 |
| 0.01 | 333 | 0.042 | 0.064 |
| 0.005 | 1001 | 0.162 | 0.099 |
| 0.003 | 2226 | 0.316 | 0.136 |

![Confidence vs lift](confidence_vs_lift.png)

## Key Insights
- Whole milk (25.6% of baskets), other vegetables, rolls/buns, soda and yogurt are the most frequent items. Most baskets contain only a few items (median of 3).
- The strongest rules are about fresh produce: {citrus fruit, other vegetables} → root vegetables (lift 3.30) and {citrus fruit, root vegetables} → other vegetables (confidence 0.59, lift 3.03). Dairy rules such as {curd, whole milk} → yogurt (lift 2.76) also stand out.
- 66 of the 125 rules end in whole milk. Their confidence is high mostly because whole milk is so common, and their lift is lower (1.21 to 2.28). Lift gives a better picture of real association than confidence alone.
- Both algorithms give the same answers. Apriori was faster at high support thresholds (0.02 and 0.01), while FP-Growth was faster at lower ones (about 2.3 times faster at 0.003), because it avoids generating and counting huge numbers of candidate itemsets. Timings vary between computers.

## Challenges and Decisions
- **Support threshold:** 5% left only 31 itemsets, while 0.3% produced 2,226, so 1% was used for the main analysis and the other values were used in the timing comparison.
- **Fair timing:** the dataset is small, so each timing is the median of five runs.
- **Confidence vs lift:** rules sorted by confidence were dominated by whole milk, so lift was used alongside confidence to find meaningful patterns.
- **Data format:** each basket is a comma-separated line, which had to be parsed into item lists and one-hot encoded before mining. No blank items, repeated items or empty baskets were found.
- **Dataset choice:** *Groceries* is a public, item-level transaction dataset that can be loaded directly, so no extra preparation was needed beyond parsing.
