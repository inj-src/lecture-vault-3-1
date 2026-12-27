---
course: "CSE 3109: Applied Statistics and Queuing Theory (ASQT)"
class: "ASQT - 8"
duration: "43:23"
---
# ASQT - 8: Dispersion, Outlier Fences, Mean Deviation, Variance, and Degrees of Freedom

## Overview
Subject check: ASQT (confidence: high; covers measures of dispersion, five-number summary, box plots, Tukey's outlier fences, mean deviation, variance, standard deviation, Bessel's correction, and degrees of freedom)

Continuity: Recaps central tendency vs. dispersion, range, IQR, quartile deviation, box plots, Tukey's outlier fences, and mean deviation from the previous class; covers deeper reasoning for variance and standard deviation, Bessel's correction ($n - 1$), degrees of freedom, the computational variance formula, and grouped-data standard deviation (direct and coding methods); announces interpretation of standard deviation for the next class.

This lecture reviews the core measures of dispersion from the previous session and works through a hands-on exercise on five-number summaries, outlier detection, and proportional box plot construction. It then bridges from mean deviation to variance and standard deviation, explaining why squared deviations are preferred over absolute deviations for downstream statistical analysis. Finally, the lecture develops an intuitive explanation of Bessel's correction and degrees of freedom ($df = n - 1$), derives the computational shortcut formula for population variance, and extends standard deviation to grouped data using the coding method.

## Topic Map
- Central Tendency vs. Dispersion
  - Central values: mean (primary), median, mode (skewed data / modality)
  - Closeness vs. spread
  - Dependence of dispersion measures on central tendency
- Range and Its Limitations
  - Definition ($\text{Max} - \text{Min}$)
  - Sensitivity to extreme values
  - Ignoring intermediate observations
- Interquartile Range (IQR) and Quartile Deviation (QD)
  - Ordering data and quartile boundaries ($Q_1, Q_2, Q_3$)
  - Middle $50\%$ focus ($\text{IQR} = Q_3 - Q_1$, $\text{QD} = \text{IQR}/2$)
  - Interpreting small vs. large QD
- Box Plots and Tukey's Outlier Fences
  - Multiplier conventions ($1, 1.5, 2, 3$)
  - Lower and upper fences ($Q_1 - 1.5 \times \text{IQR}$, $Q_3 + 1.5 \times \text{IQR}$)
  - Whiskers vs. fences vs. raw min/max
  - In-class worked exercise and proportional plotting
- Mean Deviation (MD)
  - Property of sample mean deviations ($\sum (x_i - \bar{x}) = 0$)
  - Absolute deviation formula (ungrouped and grouped)
  - Worked example (50 students' marks) and interpretation
  - Why absolute deviation falls short for large-sample analysis
- Variance and Standard Deviation
  - Squaring deviations to weight larger values
  - Population ($\sigma^2, \sigma$) vs. sample ($s^2, s$)
  - Bessel's correction ($n - 1$) and underestimation bias
  - Degrees of freedom ($df = n - 1$) intuition and example
  - Worked sample variance example ($\bar{x} = 4.8$, $s^2 = 8.2$)
- Computational Formula and Grouped-Data Standard Deviation
  - Population variance shortcut derivation ($\sigma^2 = \frac{\sum x^2}{N} - \mu^2$)
  - Grouped-data formula (with frequencies $f$)
  - Coding method for equal class width ($c$)

## Detailed Notes

### 1. Central Tendency vs. Dispersion
- Both central tendency and dispersion measure data relative to a **central value**, which can be the **mean**, **median**, or **mode**.
  - **Mean** is the most widely accepted central value.
  - **Median** is also used in several measures.
  - **Mode** is rarely used as a standalone reference; it is mainly used in skewed distributions to identify peaks/spikes (modality).
- **Central tendency** measures **closeness**: how tightly the observed data are placed around the central value.
- **Dispersion** measures **spread**: how far the observed data lie from the central value and how widely they are distributed.
- Even though central tendency alone cannot describe spread, most dispersion measures (IQR, quartile deviation, mean deviation, variance) are built using central tendency measures (mean or median).

### 2. Range and Its Limitations
- **Definition**: $\text{Range} = \text{Maximum} - \text{Minimum}$.
- Works well for a "good" dataset without extreme values:
  - Example: $\{5, 7, 8, 9, 10\} \implies \text{Range} = 10 - 5 = 5$.
  - With an extreme value: $\{5, 7, 8, 9, 100\} \implies \text{Range} = 100 - 5 = 95$. The single extreme value $100$ distorts the measure even though most observations remain near $5$ to $10$.
- **Limitation**: Although the dataset spans from min to max, the calculation uses only those two boundary values and ignores the contribution and spread of all intermediate data points.

### 3. Interquartile Range (IQR) and Quartile Deviation (QD)
- **Motivation**: For a normal or reasonably symmetric distribution, data density is highest near the center. To avoid extreme values at the tails, ignore the lowest $25\%$ and highest $25\%$ of observations and inspect the middle $50\%$.
- **Procedure**:
  1. Order (sort) the dataset first.
  2. Divide the ordered data into 4 equal parts using 3 quartile boundaries: $Q_1, Q_2, Q_3$.
- **Formulas**:
  $$\text{IQR} = Q_3 - Q_1$$
  $$\text{QD} = \frac{\text{IQR}}{2} = \frac{Q_3 - Q_1}{2}$$
- **Interpretation**:
  - **Small QD**: Observations within the central $50\%$ are very close to the center (smooth, consistent characteristics).
  - **Large QD**: Observations are widely spread / scattered.

### 4. Box Plots and Tukey's Outlier Fences
- **John Tukey's fence rule**:
  $$\text{Lower Fence (LF)} = Q_1 - k \times \text{IQR}$$
  $$\text{Upper Fence (UF)} = Q_3 + k \times \text{IQR}$$
  - Common multiplier conventions for $k$:
    - $k = 1$: Very sensitive/rigid; narrows the boundary and flags more points as outliers.
    - $k = 1.5$: Standard convention.
    - $k = 2$ and $k = 3$: Progressively less sensitive; $k = 3$ catches only truly extreme values.
- **Whiskers vs. Fences vs. Raw Min/Max**:
  - The lower and upper fences are **not** necessarily equal to the box plot whiskers (adjusted min/max).
  - Any observation outside $[\text{LF}, \text{UF}]$ is an **outlier** and must **not** be used as a box plot whisker.
  - **Example recap from earlier slide**: Raw $\min = 15$, raw $\max = 101$, $\text{UF} = 74.5$. Since $101 > 74.5$, $101$ is an outlier; the upper whisker becomes the highest non-outlier value, $65$, while the lower whisker remains $15$.
- **Required sequence when solving problems**:
  1. Find the **five-number summary** (raw $\min, Q_1, Q_2, Q_3$, raw $\max$).
  2. Compute fences ($1.5 \times \text{IQR}$) and identify **outliers**.
  3. Adjust min/max to the lowest/highest **non-outlier** values and draw the **box plot** (plot outliers individually; show fences as dashed/dotted lines if applicable).

### 5. In-Class Worked Exercise: Five-Number Summary, Outliers, and Box Plot
- **Quartile positions**:
  - $Q_1$ position: $\frac{n+1}{4}$-th observation.
  - $Q_2$ position: $\frac{2(n+1)}{4} = \frac{n+1}{2}$-th observation.
  - $Q_3$ position: $\frac{3(n+1)}{4}$-th observation.
  - Note: These formulas give the **position**, not the value itself. When a position is fractional, the teacher instructed rounding up to the next integer position (note: some textbooks use linear interpolation instead).
- **Exercise results (from slide data)**:
  - Initial five-number summary: raw $\min = 11$, raw $\max = 140$ (along with $Q_1, Q_2, Q_3$ from the sorted list).
  - Outlier fences (using $k = 1.5$):
    - $\text{LF} = -6.5$
    - $\text{UF} = 53.5$
  - **Outliers detected**: $55, 78, 140$ (all $> 53.5$). No values fall below $-6.5$, so there are no lower outliers.
  - **Adjusted box plot boundaries**:
    - Lower whisker $= 11$
    - Upper whisker (highest non-outlier value) $= 42$
  - **Range distortion comparison**:
    - Raw range (with outlier $140$): $140 - 11 = 129$ (severely inflated).
    - Non-outlier range: $42 - 11 = 31$.
- **Drawing tip**: Do not sketch a box of arbitrary width first. Lay out a proportional numerical axis (reaching $140$), mark $11, Q_1, Q_2, Q_3, 42$, the upper fence $53.5$ (dashed line), and the outliers $55, 78, 140$ at their true positions. On the full scale up to $140$, the main box appears noticeably compact.

### 6. Mean Deviation (MD) and Transition to Variance
- **Definition**: Mean deviation gives the average distance of all observations from the central value (usually the sample mean $\bar{x}$, though median can be used as an alternative; using the median minimizes the sum of absolute deviations).
- **Zero-sum property of signed deviations**:
  - For any dataset using the **sample mean** $\bar{x}$ (note: this holds for sample mean, not population mean $\mu$), the signed deviations always sum to zero:
    $$\sum_{i=1}^{n} (x_i - \bar{x}) = 0$$
  - Because positive and negative deviations cancel out, we take **absolute values** in Mean Deviation:
    $$\text{MD} = \frac{\sum |x_i - \bar{x}|}{n} \quad (\text{ungrouped}), \qquad \text{MD} = \frac{\sum f_i |x_i - \bar{x}|}{n} \quad (\text{grouped})$$
- **Worked example (50 students' marks, grouped data)**:
  - Sample mean $\bar{x} = 33.4$ (average mark of the $50$ students).
  - Mean deviation $\text{MD} = 13.18$.
  - **Interpretation**: Because the data are grouped into intervals, individual marks are unknown. $\text{MD} = 13.18$ means that *on average*, a student's mark deviates from the mean ($33.4$) by $13.18$ marks (not that every student lies at $33.4 \pm 13.18$).
- **Limitation of Mean Deviation (why Variance is needed)**:
  - Absolute deviations $|x_i - \bar{x}|$ are inconvenient and yield poorer accuracy in downstream statistical analyses (such as regression, correlation, and classification) when sample sizes are large.
  - Larger values in the dataset do not contribute enough weight under absolute deviations.
  - **Squaring** the deviations $(x_i - \bar{x})^2$ amplifies larger differences, giving larger values proper influence and improving accuracy in subsequent statistical modeling.

### 7. Variance, Standard Deviation, Bessel's Correction, and Degrees of Freedom
- **Definitions**:
  - **Population Variance**: $\sigma^2 = \frac{\sum (x_i - \mu)^2}{N}$, **Population Standard Deviation**: $\sigma = \sqrt{\sigma^2}$.
  - **Sample Variance**: $s^2 = \frac{\sum (x_i - \bar{x})^2}{n - 1}$, **Sample Standard Deviation**: $s = \sqrt{s^2}$.
  - Variance and standard deviation serve as a widely used alternative to mean deviation.
- **Why divide sample variance by $n - 1$ instead of $n$?**
  1. **Correcting underestimation bias (Bessel's Correction)**:
     - A sample omits many members of the full population (often missing influential/extreme values), so sample spread tends to be smaller than population spread.
     - Dividing by $n$ systematically **underestimates** the true population variance $\sigma^2$. Dividing by the smaller denominator $n - 1$ (proposed by Bessel) removes this bias so the sample variance is comparable to the population variance. (The teacher noted that bias vs. variance will be examined in more detail later in the course.)
  2. **Degrees of Freedom ($df = n - 1$)**:
     - **Intuitive example**: Take $n = 3$ values $\{10, 20, 30\}$.
       - Mean $\bar{x} = 20$.
       - Deviations $(x_i - \bar{x})$: $-10, 0, +10$, which sum to $(-10) + 0 + 10 = 0$.
     - Because $\sum_{i=1}^{n} (x_i - \bar{x}) = 0$ must hold once $\bar{x}$ is fixed, you are **free to choose** only $n - 1$ deviations. Once $n - 1$ deviations are chosen, the $n$-th deviation is **completely fixed**:
       - If two deviations are $0$ and $-10$, the third must be $+10$.
       - If two deviations are $+10$ and $-10$, the third must be $0$.
     - Hence, the number of independent values free to vary is $df = n - 1$. Sample variance divides by the $n - 1$ free deviations rather than $n$.
- **Sample variance worked example (slide table)**:
  - Sample mean $\bar{x} = 4.8$; signed deviations sum to $0$ (with the last deviation, $3.2$, fixed by the preceding deviations).
  - Sample variance: $s^2 = \frac{\sum (x_i - \bar{x})^2}{n - 1} = 8.2$.
  - Sample standard deviation: $s = \sqrt{8.2}$.

### 8. Computational Variance Formula and Grouped-Data Standard Deviation
- **Population example**: $10$ workers in a factory treated as an entire population (so divide by $N = 10$, not $n - 1$).
- **Computational (shortcut) formula for population variance**:
  $$\sigma^2 = \frac{\sum x^2}{N} - \mu^2$$
  - **Derivation**:
    $$\sum (x - \mu)^2 = \sum (x^2 - 2\mu x + \mu^2) = \sum x^2 - 2\mu \sum x + N\mu^2$$
    Substituting $\sum x = N\mu$:
    $$\sum (x - \mu)^2 = \sum x^2 - 2\mu(N\mu) + N\mu^2 = \sum x^2 - N\mu^2$$
    Dividing by $N$:
    $$\sigma^2 = \frac{\sum x^2}{N} - \mu^2$$
  - **Advantage**: Eliminates the need to calculate individual deviations $(x_i - \mu)$ for every observation.
- **Grouped-data standard deviation**:
  - **Direct method** (incorporating frequencies $f$):
    $$\sigma = \sqrt{\frac{\sum f x^2}{N} - \left(\frac{\sum f x}{N}\right)^2}$$
  - **Coding method** (when class intervals have equal class width $c$):
    $$\sigma = c \sqrt{\frac{\sum f u^2}{N} - \left(\frac{\sum f u}{N}\right)^2}$$
    where $u$ is the coded deviation.
  - **Exam workflow & slide example**:
    - Typically 3 columns are given (class intervals, midpoints $x$, frequencies $f$); the student constructs columns for $u$, $fu$, and $fu^2$.
    - In the slide example with equal class width $c = 10$ and $\sum f u^2 = 66$, the coding formula is applied as $\sigma = 10 \sqrt{\frac{66}{N} - \left(\frac{\sum f u}{N}\right)^2}$.

## Exam / Important Points
- **Sequence matters**: When asked for a five-number summary, outliers, and a box plot, always find the five-number summary first (using raw min and raw max), then compute Tukey's fences ($Q_1 - 1.5 \times \text{IQR}$ and $Q_3 + 1.5 \times \text{IQR}$) to detect outliers, and finally adjust the box plot whiskers to the lowest/highest **non-outlier** values.
- **Whiskers are not fences**: Do not confuse the lower/upper fences with the lower/upper whiskers of the box plot. Outliers are plotted separately outside the whiskers.
- **Quartile position vs. value**: $\frac{n+1}{4}$, $\frac{n+1}{2}$, and $\frac{3(n+1)}{4}$ give the *index/position* in the sorted list, not the quartile value itself. If the index is fractional, round up to the next integer index (per the teacher's instruction).
- **Proportional box plots**: Always draw the axis to scale first before sketching the box and whiskers so the spread is visually accurate.
- **Zero-sum property**: $\sum (x_i - \bar{x}) = 0$ holds specifically when using the **sample mean** $\bar{x}$, not necessarily the population mean $\mu$.
- **Sample vs. Population denominator**: Read problem wording carefully. If a small group (e.g., 10 factory workers) is explicitly treated as a *population*, divide by $N$; for a *sample*, divide by $n - 1$ (Bessel's correction).
- **Grouped-data exams**: Expect 3 given columns (classes, $x$, $f$) and compute $u$, $fu$, $fu^2$ yourself; use the coding formula when class widths $c$ are equal.

## Announcements & Logistics
- **Practice**: An exercise on the final slide was left for students to practice on their own.
- **Next class**: Will begin with the **interpretation of standard deviation**.
- No class tests, deadlines, or reference books were announced.

## Open Questions / Unclear Parts
- **12:00 - 17:45**: The full dataset for the in-class box plot exercise was displayed on the slide and not read aloud; only the resulting summary values ($\min = 11$, $\max = 140$, $\text{LF} = -6.5$, $\text{UF} = 53.5$, outliers $55, 78, 140$, adjusted $\max = 42$) were stated.
- **25:10 - 25:35**: The class intervals and frequencies for the 50 students' marks example ($\bar{x} = 33.4$, $\text{MD} = 13.18$) were shown on the slide and not read out row by row.
- **37:00 - 38:15**: Only summary figures ($\bar{x} = 4.8$, one deviation $3.2$, $s^2 = 8.2$, $s = \sqrt{8.2}$) from the sample variance table were spoken; the full observation list and $n$ were on the slide.
- **42:06 - 42:56**: In the grouped-data coding example ($c = 10$, $\sum f u^2 = 66$), the exact values of $N$, $\sum f u$, and the final numerical value of $\sigma$ were on the slide and not read out in full.
