---
course: "CSE 3109: Applied Statistics and Queuing Theory (ASQT)"
class: "ASQT - 7"
duration: "53:09"
---
# ASQT - 7: Measures of Dispersion

## Overview
Subject check: ASQT (confidence: high; the lecture covers statistical measures of dispersion including range, interquartile range, quartile deviation, box plots, outliers, mean deviation, variance, and standard deviation, continuing directly from measures of central tendency).

Continuity: Recapped measures of central tendency from last class (how close data values are to the center, including quartiles and mean/median/mode); announced for next class: further explanation of variance, standard deviation, and degrees of freedom.

This lecture introduces measures of dispersion, which quantify how far data points spread out from a central position rather than where the center lies. It progresses from simple range and quartile-based measures (IQR, quartile deviation, five-number summary, box plots, and Tukey's outlier fences) to all-observation deviation measures (mean deviation, variance, and standard deviation), concluding with Bessel's correction ($n - 1$) for sample variance.

## Topic Map
- Central Tendency vs. Dispersion
  - Motivation: equal means with different spreads (two batsmen example)
  - Bell-shaped curves and effect of $\sigma$ on curve height/width
  - Absolute vs. relative measures (Coefficient of Variation)
- Range
  - Definition ($\max - \min$)
  - Limitations: ignores internal distribution, sensitive to extreme values
- Interquartile Range (IQR) and Quartile Deviation (QD)
  - Ordering requirement and quartile positions ($Q_1, Q_2, Q_3$)
  - Formulas: $\text{IQR} = Q_3 - Q_1$ and $\text{QD} = \frac{Q_3 - Q_1}{2}$
  - Grouped-data worked example (160 managers' tax payments)
  - Properties and 10-to-90 percentile range ($P_{90} - P_{10}$)
- Five-Number Summary and Box Plot
  - Five numbers: $\min, Q_1, Q_2, Q_3, \max$
  - Box plot construction (box, median line, whiskers)
  - Visualizing skewness (symmetric, right-skewed, left-skewed)
- Outlier Detection (Tukey's Fences)
  - Conventions ($1 \times \text{IQR}$, $1.5 \times \text{IQR}$, $2 \times \text{IQR}$, $3 \times \text{IQR}$)
  - Lower and upper fence formulas
  - Worked examples
- Mean Deviation (MD)
  - Zero-sum property of signed deviations ($\sum (x - \bar{x}) = 0$)
  - Ungrouped and grouped formulas
  - Worked examples (batsmen scores; grouped tax data)
  - Properties and minimum deviation around the median
- Variance and Standard Deviation
  - Geometric interpretation (squared deviation as area)
  - Population variance ($\sigma^2$) and standard deviation ($\sigma$)
  - Sample variance ($s^2$) and Bessel's correction ($n - 1$)
  - Worked proof-of-concept with population $\{2, 4, 6\}$ and 9 samples of size $n = 2$

## Detailed Notes

### 1. Central Tendency vs. Dispersion
- **Core distinction**: Measures of central tendency describe how close data values are to a central position; measures of dispersion quantify how far values vary or spread away from that central position.
- **Motivation example (4 matches of two batsmen)**:
  - Batsman 1 scores: $49, 50, 55, 54 \implies \text{Mean} = 52$.
  - Batsman 2 scores: $10, 68, 90, 40 \implies \text{Mean} = 52$.
  - Both batsmen have the exact same mean ($52$), so central tendency alone fails to show that Batsman 1 is tightly clustered around $52$ while Batsman 2 is widely scattered ($10$ to $90$).
- **Visualizing $\sigma$ on bell-shaped curves**:
  - For symmetric bell-shaped distributions (where $\text{Mean} = \text{Median} = \text{Mode}$), a smaller $\sigma$ means observations cluster tightly around the center, creating a taller, narrower peak (higher frequency near the center).
  - A larger $\sigma$ means observations are dispersed farther from the center, flattening and widening the curve.
- **Absolute vs. Relative Measures**:
  - **Absolute measures**: Expressed in the original units of the data. Covered in this unit: Range, Quartile Deviation, Mean Deviation, Variance, and Standard Deviation. No single measure fits every dataset; in practice, multiple measures are examined across datasets to identify which best captures a dataset's distribution.
  - **Relative measures**: Obtained by dividing an absolute measure by an average, producing a unitless ("free of units") quantity.
  - Example: **Coefficient of Variation** (referred to by the teacher as coefficient of variation/variance), used to compare dispersion across two or more datasets that have different units or different means.

### 2. Range
- **Formula**:
  $$\text{Range} = \text{Maximum} - \text{Minimum}$$
- **Limitations**:
  - Depends solely on the two extreme values ($\max$ and $\min$) and ignores how all intermediate observations are distributed.
  - Three very different distributions (values clustered at one end with one isolated extreme; values clustered at both ends; values spread uniformly) can all have the exact same range (e.g., $40$).
  - Highly sensitive to outliers: removing a single isolated extreme point can collapse the range near zero, whereas removing an endpoint from a uniform distribution barely changes it.

### 3. Interquartile Range (IQR) and Quartile Deviation (QD)
- **Idea**: Avoid dependence on extreme values by ignoring the lowest $25\%$ and highest $25\%$ of observations and measuring the spread of the middle $50\%$. Data must first be arranged in sorted order.
- **Quartiles**: Three cut points ($Q_1, Q_2, Q_3$) divide ordered data into four equal-count quarters, where $Q_2$ equals the median. (Note: the value intervals $\min$ to $Q_1$ and $Q_3$ to $\max$ need not have equal widths on a number line; each holds $25\%$ of the observation count.)
- **Formulas**:
  $$\text{IQR} = Q_3 - Q_1$$
  $$\text{QD} = \frac{Q_3 - Q_1}{2} \quad (\text{semi-interquartile range})$$
- **Interpretation**: A small $\text{QD}$ indicates that the central $50\%$ of observations are squeezed closely together around the median ($Q_2$).
- **Slide example**: Middle $50\%$ bounded by $Q_1 = 47.22$ and $Q_3 = 70$.
- **Worked Example (Grouped Data, 160 Managers' Tax Payments)**:
  - Classes mentioned: $5\text{--}10$ ($f=18$), $10\text{--}15$ ($f=30$), $15\text{--}20$ ($f=46$), ..., $30\text{--}35$ ($f=12$), $35\text{--}40$ ($f=6$), with total $N = 160$. (Intermediate class frequencies for $20\text{--}25$ and $25\text{--}30$ were not read aloud.)
  - Grouped quartile formula:
    $$Q_i = L + \frac{k - F}{f} \times c, \quad \text{where } k = \frac{iN}{4}$$
    (Similarly $k = \frac{iN}{10}$ for deciles and $\frac{iN}{100}$ for percentiles; $L$ = lower class boundary, $F$ = cumulative frequency before the quartile class, $f$ = frequency of the quartile class, $c$ = class width.)
  - $Q_1$: $k = \frac{1 \times 160}{4} = 40$ (falls in class $10\text{--}15$) $\implies Q_1 = 13.67$.
  - $Q_3$: $k = \frac{3 \times 160}{4} = 120$ (falls in class $20\text{--}25$) $\implies Q_3 = 24.64$.
  - $\text{IQR} = 24.64 - 13.67 = 10.97$ lakhs (stated in class as about $11$).
  - $\text{QD} = \frac{24.64 - 13.67}{2} = 5.49$ lakhs.
  - Interpretation: Because data are grouped, individual observations cannot be sorted to pinpoint exact extremes, though the $6$ managers in $35\text{--}40$ and $12$ in $30\text{--}35$ lie above the main concentration. The middle $50\%$ spans roughly $11$ lakhs (centered heavily around $15\text{--}20$), with a semi-interquartile deviation of $5.49$ lakhs.
- **Properties & Percentile Alternative**:
  - $\text{QD}$ is unaffected by extreme values and can be computed for open-ended classes.
  - Ignores the lowest $25\%$ and highest $25\%$ of observations.
  - As an alternative, the **$10$-to-$90$ percentile range** ($P_{90} - P_{10}$) excludes only the bottom $10\%$ and top $10\%$, capturing the central $80\%$ of observations.

### 4. Five-Number Summary and Box Plot
- **Five-Number Summary**: Consists of $\min, Q_1, Q_2, Q_3, \max$ (for ungrouped data, easily read after sorting).
- **Box Plot Construction**:
  - Draw a rectangular box from $Q_1$ to $Q_3$ (box length $= \text{IQR}$, representing the middle $50\%$ of data; the height perpendicular to the data axis has no fixed rule).
  - Draw an internal line across the box at $Q_2$ (the median).
  - Extend **whiskers** from $Q_1$ to $\min$ and from $Q_3$ to $\max$, marked with end caps.
- **Reading Skewness from a Box Plot**:
  - **Symmetric (normal) distribution**: $Q_2$ sits in the center of the box and both whiskers have equal length.
  - **Right-skewed**: Data concentrate toward the left, so $Q_2$ shifts toward the left side of the box, leaving a shorter left whisker and a longer right whisker.
  - **Left-skewed**: Data concentrate toward the right, so $Q_2$ shifts toward the right side of the box, leaving a longer left whisker and a shorter right whisker.

### 5. Outlier Detection Using IQR (Tukey's Fences)
- Suggested by **John Tukey** as a **convention** (not a formal mathematical law or rule).
- **Common multipliers**:
  - $1.5 \times \text{IQR}$: standard convention.
  - $1 \times \text{IQR}$: very rigid / sensitive (treats everything outside the IQR box as an outlier, flagging more extreme points).
  - $2 \times \text{IQR}$: less sensitive (allows more values inside).
  - $3 \times \text{IQR}$: used to isolate only very extreme outliers.
- **Standard Fence Formulas**:
  $$\text{Lower Fence} = Q_1 - 1.5 \times \text{IQR}$$
  $$\text{Upper Fence} = Q_3 + 1.5 \times \text{IQR}$$
  Any data value below the Lower Fence or above the Upper Fence is classified as an **outlier**.
- **Worked Example 1**:
  - Computed $\text{Lower Fence} = -17.5$ and $\text{Upper Fence} = 74.5$.
  - No values lie below $-17.5$; the value $101$ lies above $74.5$, so $101$ is an outlier.
- **Worked Example 2**:
  - Five-number summary: $\min = 11$, $Q_1 = 16$, $Q_2 = 20$, $Q_3 = 28$, $\max = 140$.
  - $\text{IQR} = 28 - 16 = 12$.
  - $1.5 \times \text{IQR} = 18$.
  - $\text{Lower Fence} = 16 - 18 = -2$; $\text{Upper Fence} = 28 + 18 = 46$.
  - Values exceeding $46$ in the dataset ($55, 78, 140$) are all outliers.

### 6. Mean Deviation (MD)
- **Zero-Sum Rule**: For any dataset, the sum of signed deviations from the mean is always zero:
  $$\sum (x - \bar{x}) = 0$$
  Therefore, absolute values $|x - \bar{x}|$ are taken to measure average distance from the mean.
- **Formulas**:
  - Ungrouped data:
    $$\text{MD} = \frac{\sum |x - \bar{x}|}{n}$$
  - Grouped / frequency data (with class mark $x$ and frequency $f$):
    $$\text{MD} = \frac{\sum f |x - \bar{x}|}{N}$$
- **Worked Example 1 (Ungrouped: Batsman 1 vs. Batsman 2, $\bar{x} = 52, n = 4$)**:
  - Batsman 1 ($49, 50, 55, 54$): $|x - 52| = 3, 2, 3, 2 \implies \sum |x - 52| = 10 \implies \text{MD}_1 = \frac{10}{4} = 2.5$ runs.
  - Batsman 2 ($10, 68, 90, 40$): $\sum |x - 52| = 108 \implies \text{MD}_2 = \frac{108}{4} = 27$ runs.
- **Worked Example 2 (Grouped Data)**:
  - Computed mean via coding method (assumed mean $A = 35$, $\sum fu = -5$) to get $\bar{x} = 33$.
  - Summed $f|x - 33| = 204$ across $N = 25$ observations:
    $$\text{MD} = \frac{204}{25} = 8.16 \text{ lakhs}$$
- **Properties**:
  - Incorporates every observation (unlike range or QD) and retains the original units of the data.
  - Less sensitive to extreme values than standard deviation because deviations are not squared.
  - **Minimum Deviation Property**: For the general average distance $\frac{\sum |x - A|}{n}$, choosing $A = \text{Median}$ always produces the **smallest** possible value across any distribution.
    - Numerical check on $\{1, 2, 3, 4, 10\}$ ($n = 5$, $\text{Mean} = 4$, $\text{Median} = 3$):
      - Around Mean ($A = 4$): $\sum |x - 4| = 12$ ($\text{MD} = 2.4$).
      - Around Median ($A = 3$): $\sum |x - 3| = 11$ ($\text{MD} = 2.2 < 2.4$).

### 7. Variance and Standard Deviation
- **Geometric Interpretation**: Instead of 1D distances $|x - \mu|$, **variance** squares each deviation $(x - \mu)^2$, representing the **area** of a square whose side length is the deviation from the mean. Variance is the average of these areas.
- **Population Formulas**:
  $$\sigma^2 = \frac{\sum (x - \mu)^2}{N}, \qquad \sigma = \sqrt{\frac{\sum (x - \mu)^2}{N}}$$
  - Slide example: 5 population values with $\mu = 17$ and total squared area $\sum (x - \mu)^2 = 66$ give $\sigma^2 = \frac{66}{5} = 13.2$ and $\sigma = \sqrt{13.2} \approx 3.63$.
- **Sample Variance and Bessel's Correction**:
  $$s^2 = \frac{\sum (x - \bar{x})^2}{n - 1}$$
  - **Why $n - 1$ instead of $n$ (Bessel's Correction)**: A random sample excludes parts of the population, and the sample mean $\bar{x}$ shifts to match the sampled subset rather than the true population mean $\mu$. Consequently, $\sum (x - \bar{x})^2$ tends to be smaller than $\sum (x - \mu)^2$, so dividing by $n$ systematically **underestimates** $\sigma^2$. Dividing by $n - 1$ corrects this bias (also related to **degrees of freedom**, to be discussed next class).
- **Worked Demonstration of Bessel's Correction**:
  - Population: $\{2, 4, 6\} \implies \mu = 4$, $\sigma^2 = \frac{(2-4)^2 + (4-4)^2 + (6-4)^2}{3} = 2.67$.
  - Taking all $9$ samples of size $n = 2$:
    - Dividing each sample's sum of squared deviations by $n = 2$ and averaging across all $9$ samples gives $\frac{12}{9} = 1.33$, which is only half of $\sigma^2 = 2.67$.
    - Applying Bessel's correction (dividing by $n - 1 = 1$) gives an average across the $9$ samples of $\frac{24}{9} = 2.67$, matching $\sigma^2$.
  - Note: For a single sample in general, $s^2$ will not equal $\sigma^2$ exactly, but $n - 1$ ensures it stays close to $\sigma^2$ without systematic underestimation.

## Exam / Important Points
- **Drawing a Box Plot**: The teacher explicitly flagged drawing a box plot from the five-number summary as very likely to appear on the exam.
- **Data ordering**: Always sort data before computing quartiles, IQR, five-number summary, or box plots.
- **Zero-sum property**: Remember that $\sum (x - \bar{x}) = 0$ for every dataset.
- **Minimum deviation property**: Mean deviation around the median is always smaller than (or equal to) mean deviation around the mean or any other value.
- **Tukey's fences**: Understand that $1.5 \times \text{IQR}$ is a convention (not a law) and know how changing the multiplier ($1, 1.5, 2, 3$) changes sensitivity to outliers.
- **Bessel's correction**: Know why sample variance divides by $n - 1$ instead of $n$ (to correct underestimation of $\sigma^2$).

## Announcements & Logistics
- Next class will continue with deeper explanations of variance and standard deviation, including the concept of **degrees of freedom**.

## Open Questions / Unclear Parts
- **14:35 - 14:48**: While discussing a tightly concentrated QD, the teacher briefly remarked that QD could be written approximately as $Q_2 / 2$ when it shrinks considerably; the exact context from the slide was not visible in audio.
- **15:21 - 17:38**: In the grouped tax-payment example ($N = 160$), the teacher read frequencies for classes $5\text{--}10$ ($18$), $10\text{--}15$ ($30$), $15\text{--}20$ ($46$), $30\text{--}35$ ($12$), and $35\text{--}40$ ($6$), while frequencies for the $20\text{--}25$ and $25\text{--}30$ classes were not spoken aloud.
- **35:00 - 35:50 & 35:55 - 36:50**: In the two outlier worked examples, the full raw data lists on the slide were not read aloud (only the computed fences and resulting outliers).
- **39:06 - 40:19**: In the grouped mean deviation example ($N = 25$), individual class intervals and frequencies on the slide were not read aloud.
