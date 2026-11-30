---
course: "CSE 3109: Applied Statistics and Queuing Theory (ASQT)"
class: "ASQT - 3"
duration: "47:45"
---
# ASQT - 3: Grouped Frequency Distributions and Graphical Data Presentation

## Overview
Subject check: ASQT (confidence: high; covers grouped frequency distributions, relative and cumulative frequencies, class marks, bar charts, pie charts, dot plots, stem-and-leaf displays, and histograms).

Continuity: Last class covered ungrouped frequency distributions, the square root and Sturges' rules for choosing the number of classes, and the left-end convention; next class will cover frequency polygons.

This lecture explains how to construct grouped frequency distributions from raw quantitative data and derive relative, cumulative, and cumulative relative frequencies along with class marks. It then transitions to graphical data presentation, comparing tables against graphs and covering bar charts (simple, multiple, component), pie charts, dot plots, stem-and-leaf displays, and histograms (including frequency density and class-width selection).

## Topic Map
- Grouped Frequency Distributions
  - Construction steps (range $H - L$, number of classes $k$, class width $c$, lower/upper limits, tallying, verification $\sum f = n$)
  - Ungrouped vs. grouped trade-offs (individual data retention vs. compactness and pattern discovery)
  - Worked example: 40 student weights ($L = 119$, $H = 176$, $k = 7$, $c = 9$)
- Derived Frequency Measures
  - Relative frequency ($f/n$ and percentage)
  - Cumulative frequency ($cf$) and running-sum check ($cf_{\text{last}} = n$)
  - Cumulative relative frequency (accumulating relative frequencies or $cf/n$)
  - Class mark (midpoint) as class representative
  - Worked exercise: 40 diabetic patients and the left-end convention ($a \le x < b$)
- Graphical Data Presentation
  - Tables vs. graphs (exactness and calculations vs. visual trends and memory)
  - Bar charts (categorical/qualitative data; simple, multiple, and component/stacked variants)
  - Pie charts (sector angle $\theta = \frac{f}{n} \times 360^\circ$)
  - Dot plots (number-line stacking, best for small datasets)
  - Stem-and-leaf displays (leading digits as stem, rightmost digit as leaf; sorted and exact-value preserving)
  - Histograms (quantitative data, touching boundaries, area proportional to frequency, frequency density, bar chart vs. histogram, and choosing class width)

## Detailed Notes

### 1. Grouped Frequency Distributions
In an ungrouped frequency distribution, every distinct data value is listed with its count. In a **grouped frequency distribution**, observations are grouped into intervals (classes), each having a **lower class limit** and an **upper class limit** (and **class boundaries** when there is a gap between consecutive class limits).

#### Construction Procedure
1. **Find the range**: Identify the largest value $H$ and smallest value $L$, then compute:
   $$\text{Range} = H - L$$
2. **Choose number of classes ($k$) and class width ($c$)**: Select $k$ and a convenient width $c$ such that:
   $$k \times c > H - L$$
   $k \times c$ must be slightly larger than the range (never smaller, or extreme observations will fall outside the classes).
   - From the previous class, two formulas can guide $k$: the **square root method** ($k \approx \sqrt{n}$, used as a rule of thumb) and **Sturges' formula** (more commonly used in practice because capturing data across finer intervals tends to improve calculation accuracy). Neither is a rigid law; they are conventions.
3. **Write class limits**: Start the first class at or slightly below $L$, and write all $k$ intervals with **equal width $c$** across all classes (either exclusive or inclusive style).
4. **Tally observations**: Read each observation and mark a tally in its corresponding class.
5. **Compute and verify frequencies**: Count tallies to obtain each class frequency $f$, and verify that $\sum f = n$.
   - *Caution*: $\sum f = n$ confirms no observations were missed or double-counted, not that every observation was placed in the right class; rechecking tallies may still be necessary.

#### Ungrouped vs. Grouped Trade-offs
- **Ungrouped**: Preserves the individual existence and significance of every data value, which works well for small datasets (e.g., $n = 40$) but becomes overly lengthy for larger datasets (e.g., $n = 100$ or $200$).
- **Grouped**: Shortens the table and reveals overall data patterns or "fashions" needed for statistical analysis (such as future measures of central tendency and dispersion). Its drawback is that individual observation values lose their identity within a class.

#### Worked Example: Weights of 40 Students
- Given $n = 40$ student weights:
  - Smallest value $L = 119$, largest value $H = 176$.
  - $\text{Range} = 176 - 119 = 57$.
- Choosing $k$ using the square root rule of thumb:
  $$\sqrt{40} \approx 6.3 \implies k = 7$$
  (Sturges' formula also gives $\approx 6.3$ for $n = 40$, though the two formulas diverge more for larger $n$.)
- Choosing $c$ while keeping $k = 7$ fixed:
  - Try $c = 8$: $7 \times 8 = 56 < 57$ (not acceptable).
  - Try $c = 9$: $7 \times 9 = 63 > 57$ (acceptable, so choose $c = 9$).
- Classes (inclusive style, starting slightly below $119$ at $118$):
  - $118 - 126$, $127 - 135$, and continuing in steps of $9$.
- Tally each value (e.g., $138$ goes into its matching interval) and check $\sum f = 40$.

---

### 2. Relative Frequency, Cumulative Frequency, and Class Marks

#### Relative Frequency
Measures the proportion (or percentage) of total observations belonging to a class:
$$\text{Relative Frequency} = \frac{f}{n} \quad \left(\text{or } \frac{f}{n} \times 100\%\right)$$
- In the slide example (classes starting with $66 - 68$ and total $n = 100$), each frequency $f$ equals its percentage relative frequency directly (e.g., $8$ out of $100$ is $8\%$) because $n = 100$.

#### Cumulative Frequency ($cf$) and Cumulative Relative Frequency
- **Cumulative frequency ($cf$)** of a class counts the total number of observations strictly below that class's upper boundary (the running sum of frequencies up to and including that class).
- **Cumulative relative frequency** can be obtained in two equivalent ways:
  1. Take the running sum of the relative frequencies down the column.
  2. Divide each cumulative frequency by $n$: $\frac{cf}{n}$.

#### Board Mini-Example ($n = 20$)
Given 4 classes with frequencies $f = 2, 4, 6, 8$ (so $n = 2 + 4 + 6 + 8 = 20$):

| Class | Frequency ($f$) | Relative Frequency | Cumulative Frequency ($cf$) |
| :--- | :---: | :---: | :---: |
| Class 1 | $2$ | $2/20 \; (10\%)$ | $0 + 2 = 2$ |
| Class 2 | $4$ | $4/20 \; (20\%)$ | $2 + 4 = 6$ |
| Class 3 | $6$ | $6/20 \; (30\%)$ | $6 + 6 = 12$ |
| Class 4 | $8$ | $8/20 \; (40\%)$ | $12 + 8 = 20$ |

- The first cumulative frequency starts from a prior sum of $0$.
- The last cumulative frequency must always equal $n$ ($20 = 20$).

#### Worked Exercise: 40 Diabetic Patients and the Left-End Convention
- Dataset: $n = 40$ diabetic patient measurements.
  - Smallest value $L = 4.0$, largest value $H = 9.2$, so $\text{Range} = 9.2 - 4.0 = 5.2$.
- Given classes: $3.7 - 4.7$, $4.7 - 5.7$, $5.7 - 6.7$, $6.7 - 7.7$, $7.7 - 8.7$, $8.7 - 9.7$ ($k = 6$ classes, width $c = 1.0$).
  - Check: $k \times c = 6 \times 1 = 6 > 5.2$ (acceptable).
  - Counter-example checked in class: starting at $4.0 - 4.7$ with $c = 0.7$ across $6$ classes gives $6 \times 0.7 = 4.2 < 5.2$, which fails to cover the range.
- **Resolving overlapping boundaries (Left-End Convention)**:
  - Values such as $5.7$, $6.7$, and $7.7$ appear in the data and coincide with shared endpoints.
  - Rule from the previous class: boundaries should not coincide with observed values, and when they do, the **left-end convention** decides the class.
  - Under the left-end convention, an interval $a - b$ includes its left endpoint and excludes its right endpoint:
    $$a \le x < b$$
    (For example, $20 - 30$ means $20 \le x < 30$; $30$ belongs to the next class $30 - 40$.)
  - Therefore, $5.7$ goes into $5.7 - 6.7$, $6.7$ goes into $6.7 - 7.7$, and so on.
  - *Exception*: If a question explicitly specifies a different inequality constraint (e.g., $a < x \le b$), follow that stated constraint instead.
- **Additional quantities for the 40-patient table**:
  - Relative frequencies: $1/40, 6/40, 16/40, \dots$
  - Cumulative relative frequencies: Start at $1/40 = 0.025$ and add diagonally (previous cumulative value plus current relative frequency) down the table; the final entry equals $1$.
  - **Class Mark (Midpoint)**:
    $$\text{Class Mark} = \frac{\text{Lower Limit} + \text{Upper Limit}}{2}$$
    For example, for $3.7 - 4.7$, the class mark is $\frac{3.7 + 4.7}{2} = 4.2$.
  - Purpose of the class mark: Since grouped data loses exact individual values, the class mark acts as the single representative value of the class (analogous to a class representative, "CR") used in subsequent calculations and graphs.

---

### 3. Tabular vs. Graphical Presentation
Statistical data can be presented in **tables** or **graphs**, each suited to different needs:

| Aspect | Tables | Graphs |
| :--- | :--- | :--- |
| **Exact numeric values** | Retained | Not retained |
| **Further calculations** | Convenient to compute directly from the table | Not possible directly from the graph |
| **Patterns, trends, outliers** | Harder to see immediately | Immediately visible at a glance |
| **Memorability** | Harder to recall text/numbers | Easier for the brain to remember visually |

---

### 4. Bar Charts
Used primarily for **categorical / qualitative** data (e.g., favorite languages of $120$ students with frequencies $38, 34, 20, 16, 12$, plotted up to $40$ on the vertical axis).
- Categories are placed along one axis and frequencies/counts along the other (bars can be **vertical** or **horizontal**).
- Each bar has equal width, centered on its category label, with **equal gaps** maintained between consecutive bars (bars must not touch).
- Coloring bars is unnecessary on exams; clean bar outlines are sufficient.

#### Variants of Bar Charts
1. **Multiple Bar Chart**: Places side-by-side bars in each category to compare multiple attributes/series (e.g., Wheat vs. Corn production in bushels across 2002 to 2006). If drawn in monochrome on an exam, label which bar represents which attribute.
2. **Component (Stacked) Bar Chart**: Stacks multiple components vertically within a single bar per category (e.g., Corn stacked on top of Wheat). Useful when you want to read both the **total** across components and each individual component's share.

---

### 5. Pie Charts
A circular chart divided into sectors representing category proportions.
- Harder to construct accurately by hand than bar charts because each category requires calculating its central angle:
  $$\theta = \frac{f}{n} \times 360^\circ$$

---

### 6. Dot Plots
- Plots each observation as a dot stacked vertically above its value on a number line (usable for either grouped classes or individual values).
- Straightforward to understand, but tedious to draw by hand when $n$ is large; best reserved for **small datasets** (though software can render them for large data).

---

### 7. Stem-and-Leaf Displays
A hybrid tabular-visual display for numerical data with few digits (ideally **2 digits**, or **3 to 4 digits**).
- **Leaf**: The single rightmost (trailing) digit of each number.
- **Stem**: All leading digit(s) to the left of the leaf.
  - Examples: For $137$, stem $= 13$, leaf $= 7$. For a single-digit number like $7$, stem $= 0$, leaf $= 7$.
- **Properties / Advantages**:
  1. When leaves in each row are ordered, the display presents the dataset in **sorted order** automatically.
  2. Unlike histograms or grouped tables, it **retains every original numeric value**.

#### Slide Example (Speeds of 20 Cars Checked by Radar)
- Stems $1, 2, 3, 4, 5$ with leaves listed in ascending order (e.g., stem $1$ with leaves $6, 9$ represents $16, 19$; stem $2$ with leaves $4, 6, 7$ represents $24, 26, 27$; stem $3$ with leaves $1, 2, \dots$).

#### Board Worked Example (Mixed 2- and 3-Digit Numbers)
Given values $40, 39, 135, 420$, later extended with $422$ and $47$:
- Split each number into $\text{stem} \mid \text{leaf}$:
  - $39 \to 3 \mid 9$
  - $40 \to 4 \mid 0$
  - $47 \to 4 \mid 7$ (grouped with stem $4$)
  - $135 \to 13 \mid 5$
  - $420 \to 42 \mid 0$
  - $422 \to 42 \mid 2$ (grouped with stem $42$)
- Resulting display (stems ordered ascending):
  ```text
   3 | 9
   4 | 0 7
  13 | 5
  42 | 0 2
  ```

---

### 8. Histograms
A set of adjacent rectangles representing the frequency distribution of a **quantitative** variable.
- **Bases**: Span the **class boundaries** continuously, so **adjacent rectangles touch with no gaps**.
- **Areas and Heights**: The **area** of each rectangle is proportional to its class frequency.
  - Consequently, height does **not** simply equal frequency when class widths vary; instead:
    $$\text{Height} = \text{Frequency Density} = \frac{\text{Frequency}}{\text{Class Width}}$$
  - Example discussed: classes $0 - 10$, $10 - 20$, and $20 - 40$. Because $20 - 40$ is twice as wide as the first two classes, setting height equal to raw frequency would overstate its area; scaling by width (frequency density) keeps area proportional to frequency.

#### Bar Chart vs. Histogram
- **Bar Chart**: Used for categorical/qualitative data; bars are separated by gaps; bar height represents frequency.
- **Histogram**: Used for quantitative data; bars touch along continuous class boundaries (no gaps); rectangle area represents frequency (height represents frequency density).

#### Choice of Class Width (300 Web Requests Example)
Three histograms of $300$ web requests were compared using class widths of $60$, $2$, and $10$:
1. **Width $= 60$ (too few classes, ~3 bars)**: Over-aggregates the data; hides variation and makes it impossible to see how values are distributed within intervals.
2. **Width $= 2$ (too many classes)**: Produces too many narrow bars with erratic spikes; obscures the overall pattern.
3. **Width $= 10$ (balanced / standard width)**: Clearly reveals the distribution's shape, spread, and pattern.
- Takeaway: Choose a moderate class width (neither too many classes nor too few) so the histogram remains interpretable.

## Exam / Important Points
- **Stem-and-Leaf Display**: Explicitly flagged by the teacher as **very important**, stating it will appear on both the **CT** and the **semester final** exam.
- **Left-End Convention**: Always apply $a \le x < b$ when class boundaries overlap unless the exam question explicitly specifies a different inequality constraint (if a custom constraint is given, follow the question's constraint).
- **Bar Chart vs. Histogram**: Do not confuse the two; bar charts must have gaps between bars (categorical data), whereas histograms must have no gaps (continuous quantitative class boundaries).
- **Frequency Tallying on Exams**: The teacher noted that raw tallying (like counting 40 observations from scratch) is usually not given on university exams; instead, classes and frequencies are typically provided, and students compute derived columns (relative frequency, cumulative frequency, class marks) or construct plots.
- **Monochrome Exam Plots**: For multiple or component bar charts drawn without colored pens, label each bar/component directly on the diagram.

## Announcements & Logistics
- Stem-and-leaf displays will be included in an upcoming **CT** and the **semester final**.
- Next class will begin with **frequency polygons**.

## Open Questions / Unclear Parts
- **~40:00 (Pie chart construction details)**: Mentioned briefly via the angle formula $\theta = \frac{f}{n} \times 360^\circ$ without a worked numerical example.
- **~37:00 - 38:00 (Component bar chart exact numbers)**: Only the visual structure and comparison with the 2002-2006 wheat/corn multiple bar chart (starting around $200+$ bushels for wheat) were discussed verbally; exact numbers for all years were on the slide.
