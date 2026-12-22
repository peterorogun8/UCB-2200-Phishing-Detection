# Phishing detection using hostname features

University College Birmingham · Module 2200 · Part B practical evidence  
Google Colab run of 19 December 2026

This investigation compares three classifiers on the same 46,878 test URLs. It asks how often nine hostname measurements can identify phishing and how many legitimate links each model flags for review.

[Open the notebook](UCB_2200_Part_B_Practical.ipynb) · [Review the results](results/metrics.csv) · [Check the run settings](results/settings.json)

## Results

The models flagged a link when its phishing score reached 0.50. Phishing is the positive class. The test sample contained 19,826 phishing URLs and 27,052 legitimate URLs.

| Classifier | Accuracy | Precision | Recall | F1-score | False alarms | Missed phishing links |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Logistic regression | 80.74% | 91.85% | 59.77% | 72.42% | 1,052 | 7,976 |
| Decision tree | 80.88% | 89.40% | 62.16% | 73.33% | 1,461 | 7,502 |
| Random forest | 81.45% | 90.31% | 62.90% | 74.15% | 1,338 | 7,356 |

The random forest detected 620 more phishing links than logistic regression and raised 286 more false alarms. The experiment did not measure analyst review time or test a live email gateway.

![Confusion matrices for the three classifiers. Rows show actual classes and columns show predictions.](results/confusion.png)

## Evidence for the report

| Report item | Evidence |
| --- | --- |
| Table 2 | [Training and test counts](results/split.csv) after removing 425 duplicates. No normalised hostname appears in both sets. |
| Table 3 | [Model settings, software versions and archive checksum](results/settings.json) |
| Table 4 and Section 6.3 | [Performance metrics and format check](results/metrics.csv). Use the All rows for the main comparison. Same format is a selected subset of these rows. |
| Figure 2 | [Original confusion matrices](results/confusion.png) |
| Table 5 | [Workload estimates](results/workload_scenario.csv) for 10,000 links at an assumed 1% phishing prevalence. The estimates assume unchanged detection and false positive rates. |

The format rule was devised after examining the sample. It missed all 120 phishing links in the subset that matched the homepage format. Its high accuracy reflects the composition of the dataset. The three classifiers did not use the format indicator as an input.

## Reproducing the investigation

1. Download the [notebook](UCB_2200_Part_B_Practical.ipynb) and open it in [Google Colab](https://colab.research.google.com/) using **File → Upload notebook**.
2. Select **Runtime → Run all**. The notebook requests the public UCI archive and checks its checksum. If prompted, supply the original ZIP from the dataset link below. The notebook does not visit any of the websites listed in the dataset.
3. Compare the split counts, scores and matrices with the exported results here. The run used Python 3.13.18 and scikit-learn 1.6.1. The grouped split and tree models used seed 42. Different software versions may affect the results.
4. Keep the ZIP from a new run separate from the original results. The original notebook has no embedded outputs. The five files under [results](results/) preserve the exported evidence.

## Data and attribution

Prasad, A. and Chandra, S. (2024) [PhiUSIIL Phishing URL (Website)](https://archive.ics.uci.edu/dataset/967/phiusil-phishing-url-dataset) [dataset]. UCI Machine Learning Repository. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The analysis removes duplicate URLs, reverses the original labels and derives nine hostname features. The repository excludes the raw dataset.

OpenAI ChatGPT generated the notebook code and helped interpret the results and prepare this README. The student supplied the exported Colab results. The report includes a separate account of AI use.
