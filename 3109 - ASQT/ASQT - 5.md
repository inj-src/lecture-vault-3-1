---
course: "CSE 3109: Applied Statistics and Queuing Theory (ASQT)"
class: "ASQT - 5"
duration: "33:15"
---
# ASQT - 5: Weighted Mean, Combined Mean, and Median

## Overview
Subject check: ASQT (confidence: high; covers weighted mean, combined mean, and median of ungrouped and grouped data, following directly from grouped arithmetic mean).

Continuity: Recapped grouped data arithmetic mean (direct method and coding method using an assumed value from the middle class mark) and noted median had not started yet; announced that the next class will cover additional properties of the median.

This lecture continues the unit on measures of central tendency in Applied Statistics and Queuing Theory. It introduces the weighted mean (with applications to exam weighting, GPA/CGPA, and combined means across subgroups) and then transitions to the median, explaining why it resists outliers compared to the mean and deriving the computation methods for both ungrouped and grouped data.

## Topic Map
- Recap: Grouped Data Arithmetic Mean
  - Direct method vs. coding method (assumed value from middle class mark)
- Weighted Mean
  - Concept: degree of existence, priority, or weight ($w$)
  - Formula ($\bar{x} = \frac{\sum w x}{\sum w}$) and representative value (class mark)
  - Example 1: Quiz vs. final exam weighting
  - Example 2: GPA and cumulative GPA (CGPA)
- Combined Mean
  - Averaging subgroup averages weighted by subgroup sizes
  - Example: Combined hourly wage of two employee groups
- Median (Ungrouped Data & Motivation)
  - Definition and mandatory sorting requirement
  - Sensitivity of mean vs. robustness of median to outliers (extreme values)
  - Rules for odd vs. even number of observations ($n$)
- Median of Grouped Data
  - Formula ($L + \frac{n/2 - F}{f} \times c$) and intuition
  - Median class via cumulative frequency ($\ge n/2$)
  - Alternative upper-boundary formulation (homework exercise)
  - Worked example ($n = 150$, overlapping classes)
  - Relationship to histograms (equal-frequency split)
  - Non-overlapping class limits vs. class boundaries ($\pm 0.5$ adjustment)
  - In-class exercise ($n = 100$)

## Detailed Notes

### 1. Recap of Grouped Data Mean
- For grouped data, the arithmetic mean has two methods: the **direct method** and the **coding method**.
- The coding method uses an assumed or approximate value chosen from the middle class mark.
- The teacher confirmed that the median had not been started yet and began with the weighted mean.

### 2. Weighted Mean
- **Concept**: A weighted mean is still an arithmetic mean, but not a simple/normal average. Each data value carries an additional degree of existence, multiplicity, or priority called its **weight** ($w$). For example, if one observation is treated as equivalent to two normal observations, its weight is $2$.
- **Formula**:
  $$\bar{x} = \frac{\sum w \cdot x}{\sum w}$$
  - $\bar{x}$: sample weighted mean.
  - $x$: observation value (or class mark / representative value for grouped classes, e.g., $45$ for the class $40\text{--}50$, because in central tendency measurements most observations are assumed to cluster around the class midpoint).
  - $w$: corresponding weight (degree/priority) of each $x$.
- **Worked Example 1 (Quizzes and Final Exam)**:
  - A final exam counts three times as much as a quiz. A student scores $70$ and $90$ on two quizzes and $85$ on the final exam (each out of $100$).
  - Weights: $w = 1$ for each quiz, $w = 3$ for the final exam.
  - Calculation:
    $$\bar{x} = \frac{1 \times 70 + 1 \times 90 + 3 \times 85}{1 + 1 + 3} = \frac{70 + 90 + 255}{5} = \frac{415}{5} = 83$$
  - Average score: $83$ out of $100$.
- **Worked Example 2 (GPA and CGPA)**:
  - Four courses have grade points $4, 3, 4, 2$ and corresponding credits (weights) $5, 3, 2, 2$.
  - Weighted products: $4 \times 5 = 20$, $3 \times 3 = 9$, $4 \times 2 = 8$, $2 \times 2 = 4$.
  - Total weighted points: $20 + 9 + 8 + 4 = 41$. Total credits: $5 + 3 + 2 + 2 = 12$.
  - GPA: $\frac{41}{12} \approx 3.42$.
  - **CGPA note**: CGPA stands for *cumulative* GPA. Just as cumulative frequencies accumulate class frequencies, CGPA accumulates total weighted grade points and divides by total accumulated credits across semesters.

### 3. Combined Mean
- **Concept**: Used when computing an overall average from multiple subgroup averages (an "average of averages"). Each subgroup mean is weighted by the number of observations in that subgroup.
- **Worked Example (Employee Wages)**:
  - $60$ employees earn an average of $\$10$/hour, and $20$ employees earn an average of $\$13$/hour.
  - Combined average wage across all $80$ employees:
    $$\bar{x} = \frac{60 \times 10 + 20 \times 13}{60 + 20} = \frac{600 + 260}{80} = \frac{860}{80} = 10.75$$
  - (Note: while speaking aloud, the teacher momentarily said "$20 \times 30$" instead of "$20 \times 13$", though the stated hourly wage was $\$13$ and the computed result $\$10.75$ uses $13$.)

### 4. Median: Definition, Outliers, and Ungrouped Data
- **Definition**: The middle value of a dataset arranged in order of magnitude.
- **Mandatory Prerequisite**: Before finding the **median** (or the **mode**, which will be discussed later), the data **must be sorted/ordered** by magnitude.
- **Mean vs. Median with Outliers (Extreme Values)**:
  - An **outlier** (recalled from earlier scatter diagram discussion) is an extreme data point that does not fit into existing classes/clusters.
  - If an outlier cannot be removed from the dataset, the **mean** gets heavily pulled toward it and loses accuracy. For example, in $\{2, 4, 6, 8, 1000\}$, the mean shifts strongly toward $1000$ and no longer reflects the central tendency.
  - Decision rule when extreme values are present:
    1. If using the **mean**, remove the extreme values first.
    2. If extreme values cannot be removed, **do not use the mean**; use the **median** instead.
  - The median is unaffected by extreme values because trimming equal counts from both ends leaves the middle position(s) intact regardless of magnitude at the extremes.
- **Rules for Ungrouped Ordered Data ($n$ observations)**:
  - **Odd $n$**: The single middle value at position $\frac{n + 1}{2}$.
  - **Even $n$**: Two middle values exist at positions $\frac{n}{2}$ and $\frac{n}{2} + 1$. Take their arithmetic mean (average).

### 5. Median of Grouped Data
- **Assumption & Median Class**:
  - Grouped observations are treated as evenly spread across equal-width classes.
  - The median position is $\frac{n}{2}$.
  - The **median class** is the first class whose cumulative frequency reaches or exceeds $\frac{n}{2}$.
- **Formula**:
  $$\text{Median} = L + \frac{\frac{n}{2} - F}{f} \times c$$
  - $L$: Lower **boundary** of the median class.
  - $n$: Total frequency (number of observations).
  - $F$: Cumulative frequency of all classes preceding the median class.
  - $f$: Frequency of the median class.
  - $c$: Class width of the median class.
- **Intuitive Explanation**:
  - Walk-through illustration: classes $30\text{--}40$ ($f=2$), $40\text{--}50$ ($f=4$), $50\text{--}60$ ($f=6$), $60\text{--}70$ ($f=2$), so $n = 14$ and $\frac{n}{2} = 7$. Cumulative frequencies are $2$, $6$, $12$ (crosses $7$ in $50\text{--}60$). Thus $L = 50$ and $F = 6$.
  - $\frac{n}{2} - F$ counts how many observations inside the median class remain to reach the midpoint $\frac{n}{2}$.
  - Dividing by $f$ gives the fraction of the class needed, and multiplying by class width $c$ converts that fraction into a distance from $L$.
  - **Upper-boundary alternative**: One could also compute the median from the upper boundary $U$ by building reverse cumulative frequencies (starting from $n$ down to $0$) and subtracting from $U$. The conventional formula uses $L$.
- **Worked Example ($n = 150$, Overlapping Classes)**:
  - Overlapping classes (so class limits equal class boundaries; no boundary adjustment needed).
  - First class ($f = 18$, $cf = 18$); second class ($f = 37$, $cf = 55$); third class $50\text{--}60$ ($f = 45$, $cf = 100$); remaining classes have frequencies $27, 15, 8$ (total $n = 150$).
  - Median position: $\frac{n}{2} = \frac{150}{2} = 75$. Cumulative frequency crosses $75$ in the $50\text{--}60$ class ($cf = 100$).
  - Parameters: $L = 50$, $F = 55$, $f = 45$, $c = 10$.
  - Calculation:
    $$\text{Median} = 50 + \frac{75 - 55}{45} \times 10 = 50 + \frac{20}{45} \times 10 \approx 50 + 0.4444 \times 10 = 54.44$$
  - Interpretation: Of the $45$ observations in $50\text{--}60$, the median lies at the $20\text{th}$ item ($20/45 \approx 44\%$ into the interval of width $10$).
- **Relationship to Histograms**:
  - The median divides a histogram into two equal halves **based on total frequency** (not necessarily equal visual shape).
  - In the $n = 150$ example, $54.44$ splits the data into $75$ observations on the left ($18 + 37 + 20 = 75$) and $75$ observations on the right ($25 + 27 + 15 + 8 = 75$).
- **Non-Overlapping Class Limits (Class Boundary Adjustment)**:
  - When class limits do not overlap (there is a gap between one class's upper limit and the next class's lower limit, e.g., ending at $145$), class limits differ from class boundaries.
  - Convert limits to boundaries before applying the median formula (typically subtracting $0.5$ from lower limits and adding $0.5$ to upper limits for integer gaps; finer gaps use $0.05$, etc.), then use the lower **boundary** as $L$.
- **In-Class Practice Exercise ($n = 100$)**:
  - Total observations $n = 100$, so $\frac{n}{2} = 50$.
  - First three class frequencies: $11$, $20$, $35$ (cumulative frequencies: $11$, $31$, $66$, crossing $50$ in the third class $20\text{--}25$).
  - Parameters: $L = 20$, $F = 31$, $f = 35$, $c = 5$.
  - Calculation:
    $$\text{Median} = 20 + \frac{50 - 31}{35} \times 5 = 20 + \frac{19}{35} \times 5 \approx 22.71$$

## Exam / Important Points
- Understand **when and where** to apply each formula, not just memorizing equations.
- For **median** (and **mode**), data **must be ordered** before calculation.
- **Extreme values / outliers**: Do not use the mean if outliers cannot be removed; use the median instead.
- For grouped data, always check whether class limits overlap. If there is a gap, convert to **class boundaries** ($\pm 0.5$) first and use the lower boundary as $L$.
- Remember that $F$ in the grouped median formula is the cumulative frequency of the class **before** the median class, not the median class's own cumulative frequency.
- **Home task**: Try deriving/verifying the grouped median calculation using the upper boundary ($U$) instead of the lower boundary ($L$).

## Announcements & Logistics
- Next class will continue with additional properties of the median. No class tests or assignment deadlines were announced.

## Open Questions / Unclear Parts
- **21:30 to 22:15**: Brief pause/interruption while the teacher answered a short phone call and spoke briefly in the room.
- **23:45 to 24:15 & 30:40 to 32:00**: Exact class intervals for all rows of the two grouped median tables ($n = 150$ example and $n = 100$ in-class exercise) were shown on the slide/board and not read aloud in full; only the frequencies and median-class intervals ($50\text{--}60$ and $20\text{--}25$) used in the worked calculations were spoken.
- **29:35 to 30:30**: The slide example illustrating non-overlapping class limits mentioned $145$ as a boundary example, without reading the full table aloud.
