# Coupon Acceptance Analysis - Assignment 5.1

## Project Overview

This project analyzes customer coupon acceptance behavior using data from a survey conducted via Amazon Mechanical Turk. The goal is to identify characteristics and patterns of drivers who accept various types of coupons while driving.

## Dataset Description

The dataset contains survey responses describing different driving scenarios with attributes including:

### User Attributes
- **Gender**: Male, Female
- **Age**: Categories from below 21 to 50+
- **Marital Status**: Single, Married partner, Unmarried partner, Widowed
- **Number of Children**: 0, 1, or more than 1
- **Education**: High school, Bachelor's, Associate's, Graduate degree
- **Occupation**: Various occupational categories
- **Annual Income**: Multiple income brackets from <$12,500 to $100,000+
- **Venue Visit Frequencies**: Bar, Coffee House, Restaurant, Takeaway (categories: never, less1, 1~3, 4~8, gt8)

### Contextual Attributes
- **Driving Destination**: Home, Work, No urgent destination
- **Location**: Distance/direction between user, coupon venue, and destination
- **Weather**: Sunny, Rainy, Snowy
- **Temperature**: 30°F, 55°F, 80°F
- **Time**: 10AM, 2PM, 6PM
- **Passenger**: Alone, Partner, Kid(s), Friend(s)

### Coupon Attributes
- **Coupon Types**: Bar, Coffee House, Carry Out & Take Away, Restaurant (<$20), Restaurant ($20-50)
- **Expiration**: 2 hours or 1 day

### Target Variable
- **Y**: 1 = Accept coupon (drive there right away or later), 0 = Reject coupon

## Key Findings

### Bar Coupons
**Acceptance Rate**: 41.00%

**Profile of Acceptors**:
1. **Frequency is Key**: Drivers who visit bars 4+ times per month have 76.88% acceptance vs. 37.11% for less frequent visitors
2. **Age Matters**: Drivers over 25 show 69.52% acceptance
3. **Social Context**: Drivers without children and non-widowed show higher acceptance
4. **Occupation**: Non-farming/fishing/forestry occupations show higher acceptance

**Highest Value Segment**: Drivers meeting ANY of these criteria:
- Bar visits >1x/month + no kids + not widowed
- Bar visits >1x/month + age <30
- Cheap restaurants >4x/month + income <$50K
- **Acceptance Rate**: 71.38% (vs. 23.28% for others)

### Coffee House Coupons
**Acceptance Rate**: 49.92%

**Profile of Acceptors**:
1. **Visit Frequency** (Strongest Predictor): 
   - Frequent visitors (4+ times/month): Higher acceptance
   - Less frequent visitors: Lower acceptance
2. **Demographics**: Skews toward younger drivers and middle-aged professionals
3. **Income**: Moderately distributed across income levels
4. **Gender**: More balanced acceptance between males and females

**Key Insight**: Coffee House coupons work best for existing frequent visitors—similar pattern to bar coupons but with different demographic emphasis on younger drivers.

### Comparison: Bar vs. Coffee House
- **Similarities**: Both driven primarily by existing venue visit frequency
- **Differences**: 
  - Bar coupons: Emphasis on age >25, social context matters
  - Coffee House coupons: Emphasis on younger demographic
  - Coffee House has higher overall acceptance (49.92% vs. 41.00%)

## Files

- **prompt.ipynb**: Main Jupyter notebook containing all analysis
- **data/coupons.csv**: Raw survey data
- **images/**: Visualizations and plots (if any)
- **README.md**: This file

## Analysis Methodology

1. **Data Exploration**: Calculated missing values, distributions of coupon types and temperature
2. **Acceptance Rate Analysis**: Computed overall and segment-specific acceptance rates
3. **Comparative Analysis**: Compared acceptance rates across driver demographics
4. **Multi-dimensional Segmentation**: Combined multiple criteria to identify high-value customer segments
5. **Hypothesis Generation**: Developed profiles of likely coupon acceptors

## Key Metrics

**Formula for Acceptance Rate**:
```
Acceptance Rate = Count of (Y=1) / Total Count in Segment
```

## Tools & Libraries

- **pandas**: Data manipulation and analysis
- **matplotlib**: Data visualization
- **seaborn**: Statistical visualization
- **numpy**: Numerical computing
- **Python 3.9.6**

## Conclusions

**For Business Strategy**:
1. **Target existing customers**: Coupon acceptance is strongly correlated with current venue usage
2. **Bar coupons**: Focus on frequent bar-goers (4+ visits/month), age 25+
3. **Coffee House coupons**: Focus on frequent coffee drinkers, emphasize to younger demographics
4. **Combination approach**: Multi-criteria targeting can achieve 71%+ acceptance rates for bars

**For Future Analysis**:
- Investigate other coupon types (Carry Out, Restaurants) with same methodology
- Analyze contextual variables (weather, time, passenger type) impact
- Segment by occupation and education level
- Time-series analysis of coupon effectiveness over time

## Author

Berkeley AIML Module 5 - Assignment 5.1

## Date

December 2025
