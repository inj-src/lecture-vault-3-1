---
course: "CSE 3109: Applied Statistics and Queuing Theory (ASQT)"
class: "ASQT - 4"
duration: "62:40"
---
# ASQT - 4: Frequency Polygons, Ogives, Distribution Shapes, Exploratory Plots, and Arithmetic Mean

## Overview
Subject check: ASQT (confidence: high; covers frequency polygons, ogives, distribution shapes, modality, line charts, scatter plots, summation notation, and arithmetic mean).

Continuity: The teacher recaps histograms from the last class (along with earlier bar charts and class boundary rules) and starts with frequency polygons as announced; next class will continue from weighted mean.

This lecture completes graphical methods for summarizing data (frequency polygons, less-than and more-than ogives, distribution shapes, modality, line charts, and scatter plots) and begins measures of central tendency. After reviewing summation notation and its algebraic properties, the teacher covers the arithmetic mean for ungrouped data, frequency distributions, and grouped data using both the direct and coding methods.

## Topic Map
- Graphical Data Representation (Continued)
  - Frequency Polygons
    - Construction from histograms using class marks
    - Advantages: overall trend visibility and multi-group comparison (e.g., Section A vs. Section B)
    - Frequency Curves (limiting shape as intervals become finer)
  - Ogives (Cumulative Frequency Graphs)
    - Class boundaries vs. class limits recap ($0.5$ halfway rule, less-than convention)
    - Less-than Ogive (upper boundaries vs. cumulative frequency)
    - More-than Ogive (lower boundaries vs. decumulative frequency)
    - Finding the median from the intersection of both ogives ($N/2$)
    - Percentage Ogives
  - Shapes of Distributions and Modality
    - Shapes: symmetric (bell-shaped / normal), skewed right, skewed left, uniform, J-shaped, U-shaped
    - Modality: no mode, unimodal, bimodal, multimodal
  - Line Charts (Time-Series Plots)
    - Tracking quantities over time and multi-product comparison
    - Worked example: weekly visits to a course web page
  - Scatter Plots
    - Bivariate relationships: direction (positive/negative), form (linear/curved), strength (strong/weak)
    - Clusters and outliers
    - Worked example: study hours vs. exam marks
  - Chart Selection Comparison
- Introduction to Statistical Measures
  - Three categories: central tendency, variation/dispersion, relative standing (quartiles, deciles, percentiles)
  - Summation Notation ($\sum$) and Properties
    - Algebraic rules and worked example ($\sum (3x + 2)$)
  - Arithmetic Mean
    - Population mean ($\mu$) vs. sample mean ($\bar{x}$)
    - Zero-deviation property: $\sum (x - \bar{x}) = 0$
    - Ungrouped frequency distribution: $\bar{x} = \frac{\sum fx}{n}$
    - Grouped frequency distribution: Direct Method vs. Coding Method ($\bar{x} = A + c\frac{\sum fu}{n}$)

## Detailed Notes

### 1. Frequency Polygons and Frequency Curves
- **Recap of Histograms**: Similar in appearance to bar charts, except there are no inter-class gaps between adjacent bars (the bars touch continuously). Each interval sits along the horizontal axis and bar height represents frequency.
- **Constructing a Frequency Polygon**:
  - Built directly on top of a histogram.
  - Plot a point at the **class mark** (midpoint of each class interval, at the top center of each histogram bar) with height equal to the class frequency.
  - Connect consecutive points using **straight-line segments** (do not draw a smoothed curve).
  - The area enclosed under this polygonal line across the full range forms the **frequency polygon**.
- **Worked Example Sketch**:
  - Given class limits and frequencies (highest frequency $= 12$, so the vertical axis runs up to $12$), compute each class mark as $\frac{\text{lower limit} + \text{upper limit}}{2}$, plot the frequencies against the class marks, and join consecutive dots with straight lines.
- **Why Use a Frequency Polygon?**:
  - **Overall trend visibility**: A single histogram bar shows only that interval's height, whereas a frequency polygon reveals the broader pattern across the dataset (increasing stretches, peaks, plateaus, and drops), especially when there are many intervals with multiple ups and downs.
  - **Comparing multiple datasets**: Plotting multiple frequency polygons on the same axes (for example, marks of Section A vs. Section B) makes comparison much clearer than using stacked or side-by-side histograms. You can directly see where the two groups intersect/cross over, which peaks higher, and where each rises or falls.
- **From Frequency Polygon to Frequency Curve**:
  - If you reduce the interval gaps/widths and take many more points, the straight-line segments of a frequency polygon naturally smooth out into a **frequency curve**.

### 2. Ogives (Cumulative Frequency Curves)
- **Key Difference from Histograms/Polygons**:
  - Histograms and frequency polygons plot frequency against **class marks**.
  - An **ogive** plots **cumulative frequency** against **class boundaries**.
- **Recap: Class Boundaries vs. Class Limits**:
  - If adjacent intervals have a gap (e.g., $5\text{--}8$ and $9\text{--}12$), boundaries are set halfway across the gap: $4.5\text{--}8.5$, $8.5\text{--}12.5$, $12.5\text{--}\dots$ (the $0.5$ rule is used for learning; in practice, finer increments like $0.05$ may be used depending on data precision).
  - Overlapping boundary values (e.g., $8.5$ appearing at the boundary between $4.5\text{--}8.5$ and $8.5\text{--}12.5$) are assigned consistently using the **less-than convention** (so $8.5$ goes to the upper interval starting at $8.5$).
  - Non-disjoint overlapping ranges like $5\text{--}8$ and $6\text{--}9$ do not belong to standard crisp/Boolean distributions (those fall under fuzzy systems).
- **Less-than Ogive**:
  - Plots cumulative frequency against the **upper class boundary** of each interval.
  - Shows how many observations are less than a given upper boundary; the curve rises monotonically from $0$ upward.
  - *Worked example*: For classes starting at $0\text{--}10$ with frequency $3$, next frequency $6$, etc.:
    - Upper boundaries serve as $x$-coordinates, and cumulative frequencies ($3$, $3 + 6 = 9$, etc.) serve as $y$-coordinates.
    - Points $(x, y)$ are connected by straight lines between consecutive points (not smoothed).
- **More-than Ogive**:
  - Plots cumulative frequency ($\ge$ lower boundary) against the **lower class boundary** of each interval.
  - Starts at the total frequency $N$ and decreases step-by-step down to $0$ at the final boundary.
  - *Worked example*: Given $5$ classes over $0\text{--}50$ with total frequency $N = 30$ and class frequencies $3, 6, 10, 7, 4$:
    - At lower boundary $0$: $30$
    - At $10$: $30 - 3 = 27$
    - At $20$: $27 - 6 = 21$
    - At $30$: $21 - 10 = 11$
    - At $40$: $11 - 7 = 4$
    - At $50$ (closing boundary): $4 - 4 = 0$
- **Finding the Median Using Both Ogives**:
  - When a less-than ogive and a more-than ogive are plotted on the same axes, they cross at cumulative frequency $N/2$ (for the example above, $30/2 = 15$).
  - Dropping vertically from this intersection point to the horizontal axis gives the **median** (the middle value of the dataset).
- **Percentage Ogive**:
  - Constructed the same way as a regular ogive, except cumulative frequencies are converted into cumulative percentages (out of $100\%$).

### 3. Distribution Shapes and Modality
Distribution shapes are easiest to observe on a frequency polygon or frequency curve (with sufficiently large sample sizes).

- **Common Distribution Shapes**:
  1. **Symmetric (Bell-Shaped / Normal Distribution)**:
     - Most observations cluster symmetrically around the median/center, tapering evenly on both sides.
     - This is the most commonly anticipated natural distribution.
     - *Teacher's analogies*: Student exam scores in a class (most students cluster around the middle, fewer at the extremes); a flock of birds flying in formation with a leader at the center and others trailing symmetrically on both sides.
  2. **Skewed Right (Positively Skewed)**:
     - Data is concentrated (denser) on the left, with a long tail sloping down toward the right.
  3. **Skewed Left (Negatively Skewed)**:
     - Data is concentrated on the right, with a long tail extending toward the left.
  4. **Uniform Distribution**:
     - Observations are spread evenly across the range (a flat, horizontal pattern).
  5. **J-Shaped**:
     - The peak sits at one extreme end of the range.
  6. **U-Shaped**:
     - Peaks occur at both extreme ends, while frequencies dip in the middle/median region.
- **Modality** (based on the **mode**, the value or class with the highest frequency):
  - **No mode**: All values occur with equal frequency (e.g., $2, 2, 4, 4, 6, 6$).
  - **Unimodal**: One distinct peak (e.g., $2, 2, 4, 4, 4, 4, 4, 6, 6$, where $4$ dominates).
  - **Bimodal**: Two distinct peaks.
  - **Multimodal**: More than two peaks.

### 4. Line Charts (Time-Series Plots)
- **Purpose**: Shows how a quantity changes **over time**. Time is always on the horizontal axis, and the measured quantity is on the vertical axis.
- **Construction**: Plot each time-stamped observation as a dot and connect consecutive dots with straight lines. Multiple lines can be drawn on the same chart to compare different products or categories over the same time span.
- **Worked Example: Weekly Visits to a Course Web Page**:
  - Data spans Weeks $1$ through $8$ of a semester.
  - Observations read from the chart:
    - **Week with most visits**: Week $8$ ($420$ visits).
    - **Largest one-week rise**: Between Week $7$ and Week $8$ (a jump of about $120$ visits).
    - **Did visits ever fall?**: Yes, twice; a smaller drop of about $10$ around Week $3$, and a larger drop of about $30$ later (around Week $5$ or $6$).
    - **Overall trend**: Upward growth (starting around $100\text{--}120$ visits and reaching $420$ by Week $8$ despite short-term ups and downs).

### 5. Scatter Plots
- **Purpose**: Displays all individual pairs of two quantitative variables $(x, y)$ directly (not grouped by class marks) to reveal their relationship and overall distribution.
- **Key Features Analyzed**:
  - **Direction**: **Positive** (both variables increase together) vs. **Negative** (one decreases as the other increases).
  - **Form**: **Linear** (points follow a straight line, e.g., file size vs. download time) vs. **Non-linear / Curved** (e.g., cache size in MB vs. cache miss rate forms a downward curve).
  - **Strength**: **Strong** (points lie tightly close to the line/curve, roughly $80\%\text{--}90\%+$ clustered near the trend) vs. **Weak** (points are widely scattered around the trend line).
  - **Clusters**: Tightly grouped points sharing similar characteristics/ranges.
  - **Outliers**: Isolated points falling well outside the main cluster or trend, often due to measurement errors or belonging to a different population (compared by the teacher to an unexpected moving object drifting into view outside the observable galaxy).
- **Worked Example: Study Hours vs. Exam Marks**:
  - Study hours ($1\text{--}10$) on the horizontal axis; exam marks (up to $85$) on the vertical axis.
  - The plotted points show a **strong, positive, linear** relationship, with one isolated **outlier** far from the line.
- **Chart Selection Summary**:
  - The teacher reviews a summary comparison table matching each chart type (bar chart, pie chart, histogram, frequency polygon, ogive, line chart, scatter plot) to the type of data and analytical goal it best serves.

### 6. Introduction to Measures of Central Tendency and Summation Notation
- **Three Major Categories of Statistical Measures**:
  1. **Measures of Central Tendency**: Identify a central/typical value of the data: **Mean** (arithmetic, weighted, geometric, harmonic), **Median** (related to quartiles, deciles, percentiles), and **Mode**.
  2. **Measures of Variation / Dispersion**: Measure how spread out observations are around a reference point (e.g., variance, standard deviation).
  3. **Measures of Relative Standing**: Locate an observation's position within the ordered dataset:
     - **Quartiles**: Divide data into $4$ equal parts.
     - **Deciles**: Divide data into $10$ equal parts.
     - **Percentiles**: Divide data into $100$ equal parts (e.g., 50th or 70th percentile).
- **Summation Notation ($\sum$) and Properties**:
  - Definition: $\sum_{j=1}^{n} x_j = x_1 + x_2 + \dots + x_n$.
  - Algebraic properties:
    1. $\sum a x_i = a \sum x_i$
    2. $\sum (a x_i + b y_i) = a \sum x_i + b \sum y_i$
    3. $\sum_{j=1}^{n} a = n a$
    4. Combining (1) and (3): $\sum_{i=1}^{n} (a x_i + b) = a \sum_{i=1}^{n} x_i + n b$
  - **Worked Example**:
    - Given $\sum x = 20$ and $n = 5$, compute $\sum (3x + 2)$:
      $$\sum (3x + 2) = 3\sum x + 5(2) = 3(20) + 10 = 70$$

### 7. Arithmetic Mean
- **Population Mean (Parameter)** vs. **Sample Mean (Statistic)**:
  - Population mean: $\mu = \frac{\sum X}{N}$ (all elements of the population, e.g., every employee in a firm).
  - Sample mean: $\bar{x} = \frac{\sum x}{n}$ (a subset, e.g., $10$ sampled employees of a firm).
- **Zero-Deviation Property**:
  - The sum of signed deviations from the arithmetic mean is always zero:
    $$\sum (x - \bar{x}) = 0$$
  - (Note: this holds only for signed differences; taking absolute values would not sum to zero.)
- **Mean of an Ungrouped Frequency Distribution**:
  - When data values $x$ repeat with frequencies $f$ (where $n = \sum f$):
    $$\bar{x} = \frac{\sum f x}{\sum f} = \frac{\sum f x}{n}$$
- **Mean of a Grouped Frequency Distribution**:
  1. **Direct Method**: Represent each class interval by its class mark $x$ and compute $\bar{x} = \frac{\sum f x}{n}$.
  2. **Coding Method (Assumed Mean Method)** (applicable when all class intervals have equal width $c$):
     - Choose an assumed central class mark $A$ (for an odd number of classes, pick the middle class mark; for an even number, either middle class mark works).
     - Compute deviations $d = x - A$, and coded deviations $u = \frac{x - A}{c}$ (which turn into simple integers $\dots, -2, -1, 0, 1, 2, \dots$).
     - Multiply each class frequency by $u$ to get $f u$, sum to get $\sum f u$, and compute:
       $$\bar{x} = A + \left(\frac{\sum f u}{n}\right) c$$
     - *(Note: the teacher briefly suggested the coding method accounts for exact within-interval placement differently from the direct method, likely thinking ahead to grouped median interpolation; mathematically, when all class widths equal $c$, the coding method produces the exact same value as the direct method $\frac{\sum fx}{n}$ while keeping intermediate numbers small for hand calculation.)*
  - **Worked Example (Coding Method)**:
    - Given $7$ equal-width classes with class width $c = 20$, class marks $10, 30, 50, 70, 90, 110, 130$, and total frequency $n = 80$:
    - Choose the central class mark $A = 70$.
    - Coded deviations $u = \frac{x - 70}{20}$ are:
      - At $x = 10$: $u = -3$
      - At $x = 30$: $u = -2$
      - At $x = 50$: $u = -1$
      - At $x = 70$: $u = 0$
      - At $x = 90$: $u = +1$
      - At $x = 110$: $u = +2$
      - At $x = 130$: $u = +3$
    - Summing $f u$ gives $\sum f u = -56$.
    - Applying the formula:
      $$\bar{x} = 70 + \left(\frac{-56}{80}\right) \times 20 = 70 - 14 = 56$$

## Exam / Important Points
- **Frequency polygon vs. ogive x-axis**: Frequency polygons (and histograms) plot against **class marks**; ogives plot against **class boundaries** (upper boundaries for less-than ogives, lower boundaries for more-than ogives).
- **Straight lines, not smooth curves**: Both frequency polygons and ogives connect consecutive plotted points with **straight-line segments**.
- **Median from ogives**: The intersection of the less-than and more-than ogives occurs at cumulative frequency $N/2$, giving the **median** on the horizontal axis.
- **Population vs. sample notation**: Use $\mu$ and $N$ for population mean (parameter), and $\bar{x}$ and $n$ for sample mean (statistic). Read problem wording carefully to see whether the data covers an entire group or a sample.
- **Zero-deviation property**: Remember $\sum (x - \bar{x}) = 0$.
- **Coding method requirement**: Only use $u = \frac{x - A}{c}$ with a single $c$ when **all class widths are equal**.

## Announcements & Logistics
- Students were asked to review the remaining chart-selection comparison table and extra examples in the slides on their own.
- Next class will start from **Weighted Mean**.

## Open Questions / Unclear Parts
- **~19:15 to 20:30**: For the less-than ogive worked example, the teacher mentions the first two cumulative frequencies ($3$ and $9$, from frequencies $3$ and $6$) while pointing to the remaining rows on the slide without reading all subsequent numbers aloud; those remaining frequencies ($10, 7, 4$, total $30$) were read out during the more-than ogive example at **~23:00 to 23:40**.
- **~36:25 to 36:50**: In the course web page line-chart example, the exact week number of the second (larger) visit drop of about $30$ was pointed to on the slide rather than stated explicitly by number (appears around Week $5$ or $6$).
- **~56:40 to 59:45**: For the coding-method worked example ($n = 80$, $c = 20$, $A = 70$, $\sum f u = -56$, $\bar{x} = 56$), the individual class frequencies $f$ in each row were visible on the slide and not read aloud one by one.
