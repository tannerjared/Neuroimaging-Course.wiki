# In-Class Activity: Age vs Thickness in Google Sheets / Excel (N = 100)

A ready-made workbook with the data and all three models already set up is in Canvas (week 5). Use this page if you want to build it yourself, or to see how the workbook was made.

## Learning goals
1. Create a scatterplot (Age on x-axis, Thickness on y-axis) and visually compare groups.
2. Add linear trendlines and interpret the slope as an estimate of association with age.
3. Test whether the slope differs from 0 (statistical evidence of an age effect).
4. Test whether groups differ after accounting for age (adjusted group "offset").

---

## Part A: Create a dataset with 100 participants (10–12 min)

### 1) Set up columns
Create these headers in row 1. The three predictor columns (C, D, E) sit side by side on purpose: the regression tools need them next to each other.

- **A:** ID
- **B:** Group (Control/Patient)
- **C:** GroupCode (0/1)
- **D:** Age
- **E:** AgeXGroup
- **F:** Thickness

---

### 2) Fill in ID, Group, GroupCode (exactly 100 people; 50/50 split)

#### ID
- In **A2**, type `1`
- In **A3**, type `2`
- Highlight **A2:A3**, then drag down until **A101** (you should end at ID = 100)

#### Group
- In **B2:B51**, enter `Control` (copy/paste or drag-fill)
- In **B52:B101**, enter `Patient`

#### GroupCode
- In **C2**, enter `=IF(B2="Patient",1,0)`
- Copy down to **C101**

---

### 3) Generate Age, the interaction column, and Thickness

#### Age (random integer 20–80)
- In **D2**, enter `=RANDBETWEEN(20,80)`
- Copy down to **D101**

#### AgeXGroup (Age multiplied by GroupCode)
- In **E2**, enter `=D2*C2`
- Copy down to **E101**

#### Thickness (age decline + patient offset + noise)
This model is designed so students can detect:
- Thickness declines with age (negative slope)
- Patient group is lower after adjusting for age (group offset)

- In **F2**, enter:

```excel
=2.90 + (-0.004)*(D2-20) + (-0.10)*C2 + 0.07*NORM.S.INV(RAND())
```

- Copy down to **F101**

---

### 4) Freeze the random data (critical)
Otherwise the data will change every time the sheet recalculates.

- Copy **D2:F101**
- Paste special → **Values only**, onto the same cells
  - **Google Sheets:** Edit → Paste special → Values only
  - **Excel:** Home → Paste → Paste Values

---

## Part B: Make the plot (5–8 min)

### 1) Create two series so points are colored by group

Create two new headers:
- **G:** ControlThickness
- **H:** PatientThickness

In **G2**:
```excel
=IF($B2="Control",$F2,NA())
```

In **H2**:
```excel
=IF($B2="Patient",$F2,NA())
```

Copy **G2:H2** down to **row 101**. The `#N/A` values you see are intended: they tell the chart to skip that point.

---

### 2) Insert scatterplot (Age vs Thickness)

#### Excel
1. Select **D1:D101** (Age)
2. Hold **Ctrl/Cmd** and also select **G1:H101** (the two thickness series)
3. Insert → **Scatter** → Scatter with only markers
4. Confirm you see two colors/series

#### Google Sheets
1. Select **D1:D101**, then (Ctrl/Cmd-select) **G1:H101**
2. Insert → **Chart**
3. Chart type → **Scatter chart**
4. Confirm you see two series

---

### 3) Add linear trendlines for each group
Turn on:
- Trendline = **Linear**
- Display **equation**
- (Optional) Display **R²**

#### Excel
- Click Control series → Add Trendline → Linear → Display Equation, Display R²
- Repeat for Patient series

#### Google Sheets
- Chart editor → Customize → Series
- Choose a series → enable Trendline → Label: **Use equation**
- Repeat for the other series

---

## Part C: Question 1: Does slope differ from 0? (10–12 min)

### Interpretation (concept)
A linear trendline equation looks like:

> **Thickness = intercept + slope × Age**

- If slope ≈ 0 → no age association
- If slope clearly nonzero → age association (positive or negative)
- The formal test asks whether slope is statistically different from 0

---

### Option 1 (Google Sheets or Excel): one formula per cell

**Pooled (all participants):** Thickness ~ Age

Type the labels in column J and the formulas in column K. Each formula returns one number, so nothing overwrites anything else.

| Cell | Label (column J) | Formula (column K) |
| --- | --- | --- |
| K2 | Slope | `=INDEX(LINEST(F2:F101, D2:D101, TRUE, TRUE), 1, 1)` |
| K3 | Standard error of the slope | `=INDEX(LINEST(F2:F101, D2:D101, TRUE, TRUE), 2, 1)` |
| K4 | t | `=K2/K3` |
| K5 | Degrees of freedom | `=INDEX(LINEST(F2:F101, D2:D101, TRUE, TRUE), 4, 2)` |
| K6 | Two-sided p-value | `=T.DIST.2T(ABS(K4), K5)` |

`LINEST` fits the line and returns a small table of results; `INDEX(..., row, column)` picks one number out of it. Row 1 holds the coefficients, row 2 their standard errors, and row 4, column 2 the degrees of freedom (here 98, which is n − 2).

**Deliverable for students:** report slope, t, and p-value.

---

### Option 2 (Excel): Regression output (cleanest if available)
If the Analysis ToolPak is enabled:

1. Data → **Data Analysis** → Regression
2. Y Range: **Thickness (F1:F101)**
3. X Range: **Age (D1:D101)**
4. Check **Labels**
5. Read the slope coefficient and its p-value in the output

---

## Part D: Question 2: Are groups offset after accounting for age? (10–15 min)

This is an adjusted comparison:
- Does Patient vs Control differ **at the same age**?

**One thing to know first.** When `LINEST` is given several predictor columns, it lists the coefficients in **reverse** order: the last predictor column comes first, and the intercept comes last. The tables below already account for this.

### Step 1: Test whether slopes differ (interaction)
Model:
> **Thickness = b0 + b1·Age + b2·GroupCode + b3·(Age×GroupCode)**

The predictors are the three adjacent columns **C:E** (GroupCode, Age, AgeXGroup).

**Excel with the ToolPak:** Y Range **F1:F101**, X Range **C1:E101**, check **Labels**.

**Google Sheets, or Excel without the ToolPak:** with `M` standing for `LINEST(F2:F101, C2:E101, TRUE, TRUE)`:

| Term | Coefficient | Standard error |
| --- | --- | --- |
| Age×GroupCode (b3) | `=INDEX(M, 1, 1)` | `=INDEX(M, 2, 1)` |
| Age (b1) | `=INDEX(M, 1, 2)` | `=INDEX(M, 2, 2)` |
| GroupCode (b2) | `=INDEX(M, 1, 3)` | `=INDEX(M, 2, 3)` |
| Intercept (b0) | `=INDEX(M, 1, 4)` | `=INDEX(M, 2, 4)` |

Type the full `LINEST(...)` expression wherever the table shows `M`. Degrees of freedom: `=INDEX(M, 4, 2)` (here 96). For each term, t = coefficient / standard error and p = `=T.DIST.2T(ABS(t), df)`.

**Interpretation**
- If **b3 (Age×GroupCode)** is significant → slopes differ by group (different age effect)
- If **b3 is not significant** → proceed with common-slope model

---

### Step 2: Test adjusted group difference (offset) with common slope
Model:
> **Thickness = b0 + b1·Age + b2·GroupCode**

The predictors are the two adjacent columns **C:D** (GroupCode, Age).

**Excel with the ToolPak:** Y Range **F1:F101**, X Range **C1:D101**, check **Labels**.

**Google Sheets, or Excel without the ToolPak:** with `M` standing for `LINEST(F2:F101, C2:D101, TRUE, TRUE)`:

| Term | Coefficient | Standard error |
| --- | --- | --- |
| Age (b1) | `=INDEX(M, 1, 1)` | `=INDEX(M, 2, 1)` |
| GroupCode (b2) | `=INDEX(M, 1, 2)` | `=INDEX(M, 2, 2)` |
| Intercept (b0) | `=INDEX(M, 1, 3)` | `=INDEX(M, 2, 3)` |

Degrees of freedom: `=INDEX(M, 4, 2)` (here 97).

**Interpretation**
- **b2** estimates the adjusted group difference (Patient − Control)
  - If b2 is significant and negative → Patient is lower after accounting for age
  - If b2 is not significant → no evidence of adjusted group difference

---

## How this connects to Module 5

These two models are the same two choices FreeSurfer offers when you run `mri_glmfit` with an FSGD file:

- The interaction model in Step 1 lets each group have its own slope. FreeSurfer calls this **DODS** (different offset, different slope).
- The common-slope model in Step 2 gives both groups one slope. FreeSurfer calls this **DOSS** (different offset, same slope).

The difference is that FreeSurfer fits the model at every point on the cortical surface, about 160,000 times per hemisphere, where this sheet fits it once.
