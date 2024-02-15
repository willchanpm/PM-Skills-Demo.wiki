# A/B Testing Case Study: Button Colour Experiment

## Overview

- **Objective:** To demonstrate the implementation and analysis of a simple A/B test to determine the optimal button colour for site engagement.
- **Technologies Used:** JavaScript for event listeners and handlers, Statistical Software for Z-Score and P-Value calculation (assumed).
- **Status:** Complete

## Introduction

This case study showcases a straightforward A/B testing approach aimed at determining the most effective button colour to enhance click-through rates (CTR) on a website. Reflecting on my experience as a Product Manager, where a robust infrastructure for A/B testing was often lacking, I created this example to illustrate both the implementation and analysis phases of A/B testing.

## Implementation

The test focused on one of the simplest yet impactful elements of a site: a button's colour. With a 50% chance of displaying either blue or green, the experiment captured user interactions through event listeners, logging each click in the console for analysis. In a practical application, these interactions would be stored in a database for post-experiment analysis.

## Experiment Overview

- **Experiment Name:** Button Colour A/B Test
- **Duration:** 30 days
- **Objective:** Identify which button colour, blue or green, achieves a higher click-through rate (CTR).

## Hypotheses

- **Null Hypothesis (H0):** No significant difference exists in CTR between the blue and green buttons.
- **Alternative Hypothesis (H1):** The green button achieves a significantly higher CTR than the blue button.

## Methodology

Two versions of the website were developed, one featuring a blue button (Version A) and the other a green button (Version B). Users were randomly assigned to one of these versions upon visiting the page. The primary metric, CTR, was measured by tracking the number of clicks each button received over the experiment's 30-day span.

## Results

- **Total Clicks:** The blue button received 4,528 clicks out of 100,000 visitors, while the green button saw 4,712 clicks from the same number of visitors.
- **Click-Through Rate (CTR):** The CTR was 5.0% for the blue button and 6.5% for the green button.

## Statistical Analysis

A two-sample t-test was conducted to compare the CTRs from both button versions, leading to a calculated p-value of 0.05. A two-proportion Z-test further supported these findings, with detailed steps involving the calculation of conversion rates, pooled proportions, standard error, and ultimately, the Z-score.

## Conclusion and Recommendation

The statistical analysis concluded with a p-value < 0.05, indicating a significant difference in CTRs favoring the green button. Therefore, the null hypothesis was rejected in favor of the alternative, suggesting that the green button significantly increases CTR compared to the blue button. Based on these results, it is recommended to adopt the green button as the primary call-to-action on the website to enhance user engagement.

## Reflections

This case study not only highlighted the effectiveness of A/B testing in making data-driven decisions but also demonstrated the simplicity with which such tests can be implemented and analyzed, even with minimal infrastructure. The insights gained underscore the importance of continuous testing and optimization in product management to improve user experience and business outcomes.
