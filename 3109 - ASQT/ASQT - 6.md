---
course: "CSE 3109: Applied Statistics and Queuing Theory (ASQT)"
class: "ASQT - 6"
duration: "97:15"
---
# ASQT - 6: Quantiles, Mode, Geometric and Harmonic Means, and Relationships Among Averages

## Overview
Subject check: ASQT (confidence: high; covers quantiles, mode, geometric mean, harmonic mean, and empirical relationships among mean, median, and mode)

Continuity: Directly continues from the previous class on the median (recalling that the median splits ordered data into two equal halves before generalizing to quartiles, deciles, and percentiles); no specific topic was announced for the next class.

This lecture completes the study of measures of central tendency and position. It generalizes the median to quantiles (quartiles, deciles, and percentiles) for grouped data, introduces the mode with its grouped-data formula and properties, and contrasts arithmetic, geometric, and harmonic means with selection guidelines for growth rates, ratios, and rates over equal quantities versus equal totals. Finally, it establishes the ordering inequality among the three means and the empirical relationship linking mean, median, and mode across symmetric and skewed distributions.

## Topic Map
- Quantiles (Partition Values)
  - Quartiles ($Q_1, Q_2, Q_3$), Deciles ($D_1$ to $D_9$), Percentiles ($P_1$ to $P_{99}$)
  - Equivalence with Median and Inter-Quantile Relations
  - Grouped Data Interpolation Formula and Worked Example (100 Companies)
- Mode
  - Concept and Modality Types (Unimodal, Bimodal, Multimodal, No Mode)
  - Grouped Data Formula ($\Delta_1, \Delta_2$), Geometric Meaning, and Worked Example
  - Properties of the Mode
- Geometric Mean (GM) and Harmonic Mean (HM)
  - Geometric Mean: Definition, Log Formula, and Multiplicative Growth
  - Worked Examples for GM (2, 4, 8; Bacterial Growth; Program Benchmark Ratios)
  - Harmonic Mean: Definition, Grouped Formula, and Rates over Equal Numerator vs. Equal Denominator
  - Worked Examples for HM vs. AM (Car Speeds; Furnace Oil Prices; Travel and Download Exercises)
  - Selection Guide for AM, Weighted Mean, GM, and HM
- Relationships Among Measures
  - Inequality Among AM, GM, and HM ($H \le G \le \bar{x}$)
  - Empirical Rule Among Mean, Median, and Mode across Symmetric and Skewed Distributions

## Detailed Notes

### 1. Quantiles: Quartiles, Deciles, and Percentiles
Since the median divides an ordered dataset into 2 equal parts, each half can be subdivided further into smaller equal parts to describe data distribution and position.

- **Definitions and Notation:**
  - **Quartiles ($Q_1, Q_2, Q_3$):** Divide ordered data into **4 equal parts** (25% each). $Q_1$ is the first quartile, $Q_2$ is the second quartile, and $Q_3$ is the third quartile.
  - **Deciles ($D_1, D_2, \dots, D_9$):** Divide ordered data into **10 equal parts** (10% each).
  - **Percentiles ($P_1, P_2, \dots, P_{99}$):** Divide ordered data into **100 equal parts** (1% each).
- **Equivalence Relations:**
  - Median $= Q_2 = D_5 = P_{50}$
  - $Q_1 = P_{25}$ and $Q_3 = P_{75}$
  - **Interpretation Example:** If $P_{90} = 72$ in an admission test, it means $90\%$ of candidates scored at most $72$ (under the central-tendency/continuity assumption that observations are bounded by that value), while the remaining $10\%$ scored higher.
- **Grouped Data Formula:**
  Using interpolation within the first class whose cumulative frequency reaches or exceeds position $k$:
  $$\text{Quantile} = L + \frac{k - F}{f} \times h$$
  where $L$ is the lower boundary of the quantile class, $F$ is the cumulative frequency of the preceding class, $f$ is the frequency of the quantile class, $h$ is the class width, and the position $k$ depends on the partition type (for $N$ total observations):
  - Quartiles ($Q_i$): $k = \frac{iN}{4}$ ($i = 1, 2, 3$)
  - Deciles ($D_i$): $k = \frac{iN}{10}$ ($i = 1, \dots, 9$)
  - Percentiles ($P_i$): $k = \frac{iN}{100}$ ($i = 1, \dots, 99$)
- **Worked Example (Annual Profits in Lakhs of 100 Companies):**
  - Total $N = 100$.
  - **$Q_1$ ($k = 25$):** Cumulative frequencies up to the class preceding $40\text{--}50$ total $12$ ($4 + 8$ or similar running sum to $12$), and the class $40\text{--}50$ brings the cumulative frequency to $46$ (frequency $f$ in $40\text{--}50$ gives $25$ inside this class; teacher uses $F = 12$ and $h = 10$, yielding):
    $$Q_1 = 40 + \frac{25 - 12}{f_{40\text{--}50}} \times 10 = 47.22$$
    *(Note: from $40 + \frac{13}{f} \times 10 = 47.22$, the class frequency is $f = 18$; the cumulative frequency $46$ reported later in class corresponds to $12 + 34$ or a nearby cumulative count as read from the slide.)*
    Interpretation: $25\%$ of companies earn at most $47.22$ lakh.
  - **$Q_2$ ($k = 50$, Median):**
    $$Q_2 = 56.67$$
    Interpretation: $50\%$ of companies earn at most $56.67$ lakh.
  - **$Q_3$ ($k = 75$):** Falls in class $60\text{--}70$, yielding:
    $$Q_3 = 70$$
    Interpretation: $75\%$ of companies earn at most $70$ lakh.
    *(Teacher clarified that these cumulative percentages are not added together to $100\%$; each measures the share of the whole $100$ companies up to that cutoff.)*
  - **Exercise ($P_{90}$):** Position $k = \frac{90 \times 100}{100} = 90$, which falls in the class reaching cumulative frequency $93$ (class read from slide), solved with the same interpolation formula.
  - **Cross-Quantile Problems:** Because $Q_1 = P_{25}$, knowing $Q_1$ and additional data allows solving for other percentiles such as $P_{75}$.

### 2. Mode
The **mode** is the value (or category) occurring with the highest frequency in a dataset.

- **Modality Examples (Ungrouped Data):**
  - $5, 8, 10, 8, 5, 8 \rightarrow \text{Mode} = 8$ (**unimodal**).
  - Dataset where $81$ appears $3$ times (highest count) $\rightarrow$ **unimodal**.
  - $3, 5, 8, 10, 12, 15, 16 \rightarrow$ all counts equal to $1 \rightarrow$ **no mode** (zero-modal).
  - Dataset with $4$ appearing $3$ times, $5$ appearing $2$ times, $7$ appearing $3$ times $\rightarrow \text{Modes} = 4, 7$ (**bimodal**).
  - Datasets can also be **multimodal** when three or more values tie for the highest count.
- **Grouped Data Formula:**
  First identify the **modal class** (the class with the maximum frequency). Then:
  $$\text{Mode} = L + \frac{\Delta_1}{\Delta_1 + \Delta_2} \times h$$
  where:
  - $L$ = lower boundary of the modal class
  - $\Delta_1 = f_{\text{modal}} - f_{\text{preceding}}$ (excess of modal class frequency over the previous class)
  - $\Delta_2 = f_{\text{modal}} - f_{\text{following}}$ (excess of modal class frequency over the next class)
  - $h$ = class width
- **Intuition and Geometry:**
  - $\Delta_1$ and $\Delta_2$ measure how much higher the modal class stands above its left and right neighbors. Connecting the top corners of the modal bar to the adjacent bars forms two crossing diagonals whose intersection divides the modal class width in the ratio $\Delta_1 : \Delta_2$.
  - If $\Delta_1 = \Delta_2$, the mode equals the **class mark** (midpoint) of the modal class.
  - **Prerequisite:** Data must be ordered (sorted) before computing the median or grouped mode.
- **Worked Example (Grouped Data):**
  - Modal class: $50\text{--}60$ (maximum frequency $45$), with $\Delta_1 = 8$, $\Delta_2 = 18$, and $h = 10$.
  - $$\text{Mode} = 50 + \frac{8}{8 + 18} \times 10 = 50 + 3.08 = 53.08$$
- **Properties of the Mode:**
  1. **Not affected by outliers** (extremely large or small values at the tails do not enter $\Delta_1$ or $\Delta_2$).
  2. **Only average usable for nominal data** (e.g., finding the most common category, since arithmetic operations are meaningless on labels).
  3. Requires **no calculation for ungrouped data** (just counting).
  4. A dataset may have **no mode** or **multiple modes**.
  5. **Does not use all observations** (only the modal class and its immediate neighbors contribute).

### 3. Geometric Mean (GM) and Harmonic Mean (HM)

#### Geometric Mean (GM)
- **Formulas:**
  - Ungrouped data:
    $$G = \sqrt[n]{x_1 \cdot x_2 \cdots x_n} = \left(\prod_{i=1}^{n} x_i\right)^{1/n}$$
  - Logarithmic form (for computation / grouped data, using base-10 $\log$):
    $$\log G = \frac{\sum \log x_i}{n} \quad \text{(ungrouped)}, \qquad \log G = \frac{\sum f_i \log x_i}{N} \quad \text{(grouped)}$$
    Then $G = 10^{\log G}$.
- **When to Use AM vs. GM:**
  - Use **Arithmetic Mean (AM)** when data follow a **summative** (additive) relationship.
  - Use **Geometric Mean (GM)** when data follow a **multiplicative** relationship (growth factors, ratios, index numbers).
- **Key Property (Representative Value):**
  For $2, 4, 8$: $G = \sqrt[3]{2 \times 4 \times 8} = \sqrt[3]{64} = 4$. Multiplying $G$ by itself $n=3$ times gives $4^3 = 64$, matching the product of the original data. (By contrast, AM $= (2+4+8)/3 \approx 4.67$, which does not preserve the product.)
- **Worked Example 1 (Bacterial Growth):**
  - Count rises from $1{,}000$ to $4{,}000$ in $3$ days:
    - Day 1: $1{,}000 \rightarrow 1{,}500$ (factor $1.5$)
    - Day 2: $1{,}500 \rightarrow 3{,}000$ (factor $2.0$)
    - Day 3: $3{,}000 \rightarrow 4{,}000$ (factor $1.333$)
  - Product of factors: $1.5 \times 2 \times 1.333 = 4$.
  - **Using AM (incorrect):** $\frac{1.5 + 2 + 1.333}{3} = 1.6111 \implies 1{,}000 \times (1.6111)^3 = 4{,}182 \ne 4{,}000$.
  - **Using GM (correct):** $G = \sqrt[3]{4} = 1.5874 \implies 1{,}000 \times (1.5874)^3 \approx 4{,}000$.
  - **Average growth percentage:**
    $$\text{Growth \%} = (G - 1) \times 100\% = (1.5874 - 1) \times 100\% = 58.74\%$$
- **Worked Example 2 (CPU Benchmark Ratios, e.g., SPEC CPU):**
  - Speed of Program B relative to Program A on two benchmarks: $2$ and $0.5$.
  - Reversed (Program A relative to Program B): $0.5$ and $2$.
  - **Using AM (contradictory):** $\frac{2 + 0.5}{2} = 1.25$ for B/A **and** $\frac{0.5 + 2}{2} = 1.25$ for A/B, falsely claiming each program is $25\%$ faster than the other.
  - **Using GM (consistent):** $\sqrt{2 \times 0.5} = 1$ in both directions, showing equal overall speed. (Ratio-scale data with a true zero, like SPEC CPU benchmarks, require GM.)

#### Harmonic Mean (HM)
- **Definition:** The reciprocal of the arithmetic mean of the reciprocals of the values.
- **Formulas:**
  - Ungrouped data:
    $$H = \frac{n}{\sum_{i=1}^{n} \frac{1}{x_i}}$$
  - Grouped / weighted data:
    $$H = \frac{N}{\sum_{i=1}^{k} \frac{f_i}{x_i}}, \quad N = \sum f_i$$
- **Simple Example:** For $2, 4, 8$:
  $$H = \frac{3}{\frac{1}{2} + \frac{1}{4} + \frac{1}{8}}$$
- **When to Use HM vs. AM for Rates ($A$ per $B$, i.e., $A/B$):**
  - Look at which quantity is held **equal (constant)** across observations:
    - If the **numerator ($A$)** is equal (equal distance, equal spending, equal file size): use **Harmonic Mean**.
    - If the **denominator ($B$)** is equal (equal time, equal quantity): use **Arithmetic Mean**.
- **Worked Example 1 (Car Speed: Distance / Time):**
  - Speeds: $30\text{ km/h}$ and $60\text{ km/h}$.
  - **Case A (Equal distance: $60\text{ km}$ each):**
    - Time: $60/30 = 2\text{ hr}$ and $60/60 = 1\text{ hr}$ (total $3\text{ hr}$).
    - Total distance $= 120\text{ km} \implies \text{Average speed} = \frac{120}{3} = 40\text{ km/h}$.
    - Matches HM: $H = \frac{120}{\frac{60}{30} + \frac{60}{60}} = \frac{120}{2 + 1} = 40\text{ km/h}$. (AM would wrongly give $45$.)
  - **Case B (Equal time: $1\text{ hr}$ each):**
    - Distance: $30\text{ km} + 60\text{ km} = 90\text{ km}$ over $2\text{ hr} \implies \text{Average speed} = \frac{90}{2} = 45\text{ km/h}$.
    - Matches AM: $\frac{30 + 60}{2} = 45\text{ km/h}$.
- **Worked Example 2 (Furnace Oil over 4 Years: Cost / Gallon):**
  - Prices per gallon: $\$0.80, \$0.90, \$1.05, \$1.25$.
  - **Case A (Equal quantity: $1{,}000$ gallons/year):**
    - Yearly costs: $\$800, \$900, \$1{,}050, \$1{,}250$ (total $\$4{,}000$ for $4{,}000$ gallons).
    - Average price $= \frac{4000}{4000} = \$1.00/\text{gal}$, matching AM: $\frac{0.80 + 0.90 + 1.05 + 1.25}{4} = 1.00$.
  - **Case B (Equal spending: $\$1{,}000$/year):**
    - Quantities bought: $\frac{1000}{0.80} = 1{,}250$, $\frac{1000}{0.90} = 1{,}111.11$, $\frac{1000}{1.05} = 952.38$, $\frac{1000}{1.25} = 800$ (total $4{,}113.5$ gallons for $\$4{,}000$).
    - Average price $= \frac{4000}{4113.5} = \$0.972/\text{gal}$, matching HM: $\frac{4000}{\frac{1000}{0.80} + \frac{1000}{0.90} + \frac{1000}{1.05} + \frac{1000}{1.25}} = \$0.972/\text{gal}$.
- **Additional Exercises Solved in Class:**
  - **Car travelling $25$ miles at each of $25, 50, 75\text{ mph}$ (equal distance):**
    Total time $= 1 + 0.5 + 0.333 = 1.833\text{ hr}$; total distance $= 75\text{ miles} \implies \text{Avg speed} = \frac{75}{1.833} = 40.9\text{ mph}$ (HM; AM gives $50\text{ mph}$, incorrect).
  - **Two files of equal size $S\text{ MB}$ downloaded at $10$ and $40\text{ MB/s}$ (equal size):**
    Total time $= \frac{S}{10} + \frac{S}{40} = \frac{S}{8}$; total size $= 2S \implies \text{Avg rate} = \frac{2S}{S/8} = 16\text{ MB/s}$ (HM; AM gives $25\text{ MB/s}$, incorrect).
  - **App users growing from $1\text{ million}$ to $8\text{ million}$ in $3\text{ years}$:**
    Annual growth factor $= G = \sqrt[3]{8} = 2$ ($100\%$ annual growth: $1 \rightarrow 2 \rightarrow 4 \rightarrow 8$).
  - **Quick Classification Examples:**
    - Tk $1{,}000$ spent on mobile data each month at rates $10, 12.5, 20$ (equal spending) $\rightarrow$ **HM**.
    - $4$ equal batches of data forwarded at 4 different rates (equal amount of data) $\rightarrow$ **HM**.
    - Class test marks of $40$ students $\rightarrow$ **AM**.

#### Summary: Choosing the Right Mean
| Situation / Data Property | Correct Mean |
|---|---|
| Values add to a meaningful total (e.g., income, exam marks) | **Arithmetic Mean (AM)** |
| Values have unequal importance/weights (e.g., GPA/CGPA) | **Weighted Mean** |
| Successive growth factors, ratios, index numbers | **Geometric Mean (GM)** |
| Rates $A/B$ with equal $A$ (distance, cost, size) | **Harmonic Mean (HM)** |
| Rates $A/B$ with equal $B$ (time, quantity) | **Arithmetic Mean (AM)** |

### 4. Relationships Among Measures

#### Inequality Among AM, GM, and HM
For any set of positive values:
$$H \le G \le \bar{x}$$
- **Equality ($H = G = \bar{x}$)** holds if and only if all observations in the dataset are equal.
- **Directional pull (for positive values):**
  - **HM** is pulled toward the **smaller** values.
  - **AM** is pulled toward the **larger** values.
  - **GM** lies between HM and AM, near the representative middle values.

#### Empirical Rule Among Mean, Median, and Mode
For unimodal, moderately skewed distributions, the three measures follow the empirical relationship:
$$\text{Mean} - \text{Mode} \approx 3(\text{Mean} - \text{Median})$$
Rearranging gives:
$$\text{Mode} = 3\,\text{Median} - 2\,\text{Mean}$$

Depending on the shape (skewness) of the distribution:
1. **Symmetric (Bell Curve / Normal Distribution):**
   $$\text{Mean} = \text{Median} = \text{Mode}$$
2. **Negatively Skewed (Left-Skewed; long tail toward smaller values, peak on the right):**
   $$\text{Mean} < \text{Median} < \text{Mode}$$
   *(Most values are high, while a small tail of low values pulls the mean downward because the mean depends on all values, whereas median and mode resist extreme tails.)*
3. **Positively Skewed (Right-Skewed; long tail toward larger values, peak on the left):**
   $$\text{Mode} < \text{Median} < \text{Mean}$$
   *(Most values are low, while high values pull the mean upward.)*

- **Approximation Note:** The empirical rule is derived from statistical analysis of moderately skewed data and is approximate, not exact. In the slide example, the true computed mean was $55.53$, while the mean estimated from median and mode using the empirical rule was $55.12$ (very close to the actual mean).

## Exam / Important Points
- Remember the equivalence: $\text{Median} = Q_2 = D_5 = P_{50}$, $Q_1 = P_{25}$, and $Q_3 = P_{75}$; cross-conversion questions (e.g., given $Q_1$, find $P_{75}$) can be asked.
- Before computing the median, quantiles, or grouped mode, data must be ordered (sorted).
- Know why **mode** is unaffected by outliers and is the **only** average applicable to **nominal** data.
- Understand when to use **GM** (growth factors, benchmark ratios, avoiding the AM contradiction when inverting ratios) and **HM** (rates $A/B$ when $A$ is constant) versus **AM** (additive totals, or rates $A/B$ when $B$ is constant).
- Memorize the growth rate percentage formula from GM: $(G - 1) \times 100\%$.
- Memorize the inequality $H \le G \le \bar{x}$ (with equality when all data values are equal) and which mean is pulled toward smaller vs. larger values.
- Memorize the empirical rule $\text{Mode} = 3\,\text{Median} - 2\,\text{Mean}$ (often tested by giving two of the three and asking for the third) and the relative ordering of Mean, Median, and Mode under left-skewed and right-skewed curves.

## Announcements & Logistics
None mentioned.

## Open Questions / Unclear Parts
- **13:00--16:00:** In the worked example for $Q_1$ on 100 companies, the teacher read the preceding cumulative frequency $F = 12$ and final result $Q_1 = 47.22$, and later referred to cumulative frequency $46$ for the class; the exact full frequency table from the slide was not read aloud row by row.
- **17:40--18:20:** For $P_{90}$ of the 100 companies, the teacher pointed to the slide row with cumulative frequency $93$ without reading the exact class boundaries aloud.
- **95:40--96:15:** In the empirical rule numerical check, the actual mean was stated as $55.53$ and the empirical-rule estimate sounded slightly muffled between $55.12$ and $65.12$ (from context, "close to the original mean", it is $55.12$).
