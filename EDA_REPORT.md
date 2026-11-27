# Student Performance EDA: Full Report

Plain-Markdown copy of `student_eda.ipynb` (sections, tables, trend line and conclusions).

# Student Performance EDA

**Analyst:** EUNICE LIVINGPROOF | **Cohort:** 1MILDEVS

A County Director of Education is planning a learner-support programme and needs
evidence on which learners are most at risk and which factors go with better results.
The analysis follows the five EDA steps: Structure, Univariate, Bivariate,
Multivariate and Hypotheses.

## 1. Structure

**Grain:** one row per student (a single snapshot, with no dates).

| Variable | Type | Notes |
|---|---|---|
| student_id | identifier | a label, never averaged |
| county | categorical, nominal | 6 counties |
| school_type | categorical, nominal | Public or Private |
| gender | categorical, nominal | F or M |
| attendance_rate | numerical, continuous | proportion from 0 to 1 |
| study_hours | numerical, continuous | hours per week |
| math, english, science | numerical, discrete | whole-number marks from 0 to 100 |

Shape: (1200, 9)
<class 'pandas.DataFrame'>
RangeIndex: 1200 entries, 0 to 1199
Data columns (total 9 columns):
 #   Column           Non-Null Count  Dtype  
---  ------           --------------  -----  
 0   student_id       1200 non-null   int64  
 1   county           1200 non-null   str    
 2   school_type      1200 non-null   str    
 3   gender           1200 non-null   str    
 4   attendance_rate  1200 non-null   float64
 5   study_hours      1200 non-null   float64
 6   math             1200 non-null   float64
 7   english          1200 non-null   float64
 8   science          1200 non-null   float64
dtypes: float64(5), int64(1), str(3)
memory usage: 84.5 KB


```
   student_id   county school_type gender  attendance_rate  study_hours  \
0           1  Turkana     Private      M             0.77          6.5   
1           2    Nyeri     Private      M             0.97          8.5   
2           3    Nyeri     Private      F             0.98          8.0   
3           4  Turkana      Public      M             0.93          6.0   
4           5   Kisumu     Private      F             0.67          6.1   

    math  english  science  
0   81.0     71.0     73.0  
1  100.0     86.0     90.0  
2   82.0     89.0     90.0  
3   83.0     91.0     72.0  
4   76.0     69.0     62.0  
```

```
                             rows affected
missing values                           0
duplicate student_id                     0
attendance_rate outside 0-1              0
scores outside 0-100                     0
negative study_hours                     0
```

**Data-quality result:** 0 problems across 5 checks, so no data-quality issues were found. Counties: Kisumu, Mombasa, Nairobi, Nakuru, Nyeri, Turkana.

## 2. Univariate

```
                  mean  median    std    iqr  skew
attendance_rate   0.80    0.82   0.12   0.17 -0.86
study_hours       5.08    4.50   3.03   3.80  1.17
math             71.89   72.00  10.86  14.00  0.10
english          74.52   74.00  10.49  14.00  0.16
science          69.61   69.00  12.02  17.00  0.11
```

- **attendance_rate**: median 0.82 (mean 0.8); spread std 0.12, IQR 0.17; shape left-skewed (skew -0.86).
- **study_hours**: median 4.5 (mean 5.08); spread std 3.03, IQR 3.8; shape right-skewed (skew 1.17).
- **math**: median 72.0 (mean 71.89); spread std 10.86, IQR 14.0; shape roughly symmetrical (skew 0.1).
- **english**: median 74.0 (mean 74.52); spread std 10.49, IQR 14.0; shape roughly symmetrical (skew 0.16).
- **science**: median 69.0 (mean 69.61); spread std 12.02, IQR 17.0; shape roughly symmetrical (skew 0.11).

```
         count  share
county               
Mombasa    212  0.177
Kisumu     208  0.173
Nyeri      203  0.169
Nakuru     202  0.168
Turkana    191  0.159
Nairobi    184  0.153
```

```
             count  share
school_type              
Public         866  0.722
Private        334  0.278
```

```
        count  share
gender              
F         612   0.51
M         588   0.49
```

**study_hours outliers (IQR rule):** fences -2.8 to 12.4 hours. 29 learners (2.4%) fall outside them, the highest at 23.3 hours. The distribution is naturally right-skewed, so these look like genuinely heavy studiers rather than errors. They are kept and flagged.

```
<Figure size 700x400 with 1 Axes>
```

### Derived columns: `average_score` and `performance_band`

`average_score` is the mean of the three subjects. `performance_band` uses `pd.cut`:
At Risk below 60, Meeting 60 to 74, Exceeding 75 and above.

```
                  learners  share_pct
performance_band                     
At Risk                 99        8.2
Meeting                672       56.0
Exceeding              429       35.8
```

```
    math  english  science  average_score performance_band
0   81.0     71.0     73.0           75.0        Exceeding
1  100.0     86.0     90.0           92.0        Exceeding
2   82.0     89.0     90.0           87.0        Exceeding
3   83.0     91.0     72.0           82.0        Exceeding
4   76.0     69.0     62.0           69.0          Meeting
```

## 3. Bivariate

Pearson


```
                 attendance_rate  study_hours  math  english  science  \
attendance_rate             1.00        -0.03  0.30     0.33     0.26   
study_hours                -0.03         1.00  0.56     0.62     0.55   
math                        0.30         0.56  1.00     0.56     0.46   
english                     0.33         0.62  0.56     1.00     0.50   
science                     0.26         0.55  0.46     0.50     1.00   
average_score               0.36         0.70  0.81     0.83     0.82   

                 average_score  
attendance_rate           0.36  
study_hours               0.70  
math                      0.81  
english                   0.83  
science                   0.82  
average_score             1.00  
```

Spearman


```
                 attendance_rate  study_hours  math  english  science  \
attendance_rate             1.00        -0.03  0.30     0.31     0.24   
study_hours                -0.03         1.00  0.52     0.58     0.51   
math                        0.30         0.52  1.00     0.53     0.44   
english                     0.31         0.58  0.53     1.00     0.47   
science                     0.24         0.51  0.44     0.47     1.00   
average_score               0.34         0.66  0.79     0.81     0.80   

                 average_score  
attendance_rate           0.34  
study_hours               0.66  
math                      0.79  
english                   0.81  
science                   0.80  
average_score             1.00  
```

```
<Figure size 750x550 with 2 Axes>
```

**Three strongest correlations with average_score:** english (r = 0.83), science (r = 0.82), math (r = 0.81). The subject marks are so strong because `average_score` is built from them, so they are not findings.

**The two real drivers:** `attendance_rate` has a weak positive relationship (r = 0.36) and `study_hours` a strong positive one (r = 0.70). Spearman gives similar values (0.34 and 0.66), so outliers are not driving them. These are associations, not proof of cause.

```
gender
F    72.1
M    71.9
Name: average_score, dtype: float64
```

```
school_type
Private    76.0
Public     70.5
Name: average_score, dtype: float64
```

```
county
Kisumu     73.1
Mombasa    72.2
Nairobi    72.0
Nyeri      71.9
Nakuru     71.8
Turkana    71.0
Name: average_score, dtype: float64
```

```
         at_risk_share_pct
county                    
Nairobi                9.2
Mombasa                9.0
Nyeri                  8.9
Kisumu                 8.2
Turkana                7.9
Nakuru                 6.4
```

**Highest share of At Risk learners:** Nairobi (9.2%); lowest: Nakuru (6.4%).

```
<Figure size 700x400 with 1 Axes>
```

```
<Figure size 600x450 with 1 Axes>
```

Saved charts: `figures/eda_hist_study_hours.png`, `figures/eda_corr_heatmap.png`,
`figures/eda_bar_county_avg_score.png`, `figures/eda_box_score_by_school_type.png`
and (below) `figures/eda_trend_study_hours.png`.

## 4. Multivariate

Does the school-type gap persist once attendance and study hours are held roughly equal?

Average score: school type x attendance band


```
school_type      Private  Public  gap (Private - Public)
attendance_band                                         
Below 70%           71.5    64.9                     6.6
70-85%              75.5    69.8                     5.7
Above 85%           79.0    74.0                     5.0
```

Average score: school type x study-hour quartile


```
school_type     Private  Public  gap (Private - Public)
study_quartile                                         
Q1                 69.5    63.8                     5.7
Q2                 74.9    67.1                     7.8
Q3                 76.2    71.2                     5.0
Q4                 83.6    80.1                     3.5
```

At Risk share (%): attendance band x school type


```
school_type      Private  Public
attendance_band                 
Below 70%            7.0    31.1
70-85%               0.0     8.2
Above 85%            0.0     3.6
```

**The school-type gap persists.** Across the 3 attendance bands and 4 study-hour quartiles it ranges from 3.5 to 7.8 marks in favour of Private schools. Attendance and study hours therefore do not explain the gap, although unmeasured factors (such as household income) might.

### Trend line: average_score against study_hours

The data has no dates, so the trend is fitted against study hours with `np.polyfit`.

```
<Figure size 750x450 with 1 Axes>
```

**Trend line:** average_score = 2.12 x study_hours + 61.26, R2 = 0.495.

**Meaning of the slope:** each extra hour of weekly study is associated with about 2.1 more marks.

**Limitation:** the line was fitted to 0.2 to 23.3 hours, and it would predict a perfect 100 at about 18 hours and impossible scores beyond that, so it must not be used outside the data. R2 is 0.50, so study hours alone explain only 50% of the variation, and the line shows association, not cause.

## 5. Hypotheses

Patterns worth testing further, and one thing the data cannot tell us:

1. **H1:** learners who attend less than 70% of days are the group most likely to be At Risk, so attendance support should work better than general tutoring. Test with a pilot that compares supported and unsupported learners.
2. **H2:** the Private-school advantage reflects factors not in this data, such as household income or class size. Test by adding those variables.
3. **H3:** county differences are small compared with the differences between attendance bands. Test by checking whether county still matters after attendance is controlled.

**What the data cannot tell us:** why attendance is low (distance, cost, health, home duties), or whether raising attendance would raise scores, because this is a single snapshot with no experiment.

## Findings

1. **8.2% of learners are At Risk.** 99 of 1,200 learners average below 60; 56.0% are Meeting (60 to 74) and 35.8% are Exceeding (75 and above).
2. **Attendance is clearly associated with results.** attendance_rate has a weak positive correlation with average_score (r = 0.36). Learners attending below 70% average 66.9 against 75.4 for those above 85%, and 23.9% of the low-attendance group is At Risk against 2.6%.
3. **More study hours go with higher scores, with limits.** Each extra weekly hour is associated with 2.1 more marks (R2 = 0.50), so study hours explain about 50% of the variation in scores, and the rest comes from other factors.
4. **Private-school learners score higher, and attendance and study time do not explain it.** They average 76.0 against 70.5, and the gap stays between 3.5 and 7.8 marks across every attendance band and study-hour quartile.
5. **Nairobi has the highest share of At Risk learners (9.2%), Nakuru the lowest (6.4%).** Gender differences are small (girls 72.1, boys 71.9).

1. **8.2% of learners are At Risk.** 99 of 1,200 learners average below 60; 56.0% are Meeting (60 to 74) and 35.8% are Exceeding (75 and above).
2. **Attendance is clearly associated with results.** attendance_rate has a weak positive correlation with average_score (r = 0.36). Learners attending below 70% average 66.9 against 75.4 for those above 85%, and 23.9% of the low-attendance group is At Risk against 2.6%.
3. **More study hours go with higher scores, with limits.** Each extra weekly hour is associated with 2.1 more marks (R2 = 0.50), so study hours explain about 50% of the variation in scores, and the rest comes from other factors.
4. **Private-school learners score higher, and attendance and study time do not explain it.** They average 76.0 against 70.5, and the gap stays between 3.5 and 7.8 marks across every attendance band and study-hour quartile.
5. **Nairobi has the highest share of At Risk learners (9.2%), Nakuru the lowest (6.4%).** Gender differences are small (girls 72.1, boys 71.9).

## Recommendations

1. **Target learners with attendance below 70% first.** They average 66.9 marks and 23.9% of them are At Risk, against 2.6% for the highest-attendance group, so attendance support (follow-up, transport or meal support) offers the most room to improve results.
2. **Pilot the programme in Nairobi first**, where 9.2% of learners are At Risk, and include study-time support (about 2.1 marks per extra hour is the observed association). Because these are associations, run the pilot with a comparison group before scaling it up.

1. **Target learners with attendance below 70% first.** They average 66.9 marks and 23.9% of them are At Risk, against 2.6% for the highest-attendance group, so attendance support (follow-up, transport or meal support) offers the most room to improve results.
2. **Pilot the programme in Nairobi first**, where 9.2% of learners are At Risk, and include study-time support (about 2.1 marks per extra hour is the observed association). Because these are associations, run the pilot with a comparison group before scaling it up.

## Limitations

This is a single snapshot of 1,200 synthetic learners, so it cannot show change over time. Every relationship reported is an association: attendance, study hours and school type may be linked to results through factors that are not in the data, such as household income, teacher quality or health. Attendance and study hours may be self-reported or recorded unevenly, scores are capped at 100, and a straight-line trend is a simplification that should not be used outside the observed 0 to 25 hours of study. The findings are good for deciding where to look first, and should be tested with a pilot before large budgets are committed.
