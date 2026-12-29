# HW1 — Data and Regression

**Posted:** Week 3 · **Due:** Sunday 11:59 pm (Arizona time) at the end of Week 5, on Brightspace · **Individual** · **100 points** · Plan about **5–6 hours**

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TensorBuildLab/AI-Literacy-CE-ARCE/blob/main/homework/hw1-data-and-regression/HW1_Data_and_Regression.ipynb)

## Overview

You take one dataset from a first look to a tested model: 768 simulated buildings and their yearly **heating load** (kWh/m²). You will run the whole Weeks 1–4 recipe yourself — **data → model → cost → gradient descent → evaluation → communication**. First you explore the data. Then you compute a cost and one gradient-descent step by hand on three concrete mixes. Then you do the same in code on the buildings, first with your own gradient descent and then with scikit-learn. Along the way you will meet a common data problem: a hidden variable that reverses a trend.

Everything is done in the starter notebook (Open in Colab above). Written answers go in the notebook's text cells. Most code cells are starter cells with blanks to fill, like the labs.

**You have more than two weeks. Do not leave it all for the last weekend.** A suggested plan:

| Part | When you can start | Time | Optional practice |
|---|---|---|---|
| A — Explore the data | Right away. It uses the pandas and plotting steps shown live in class in Week 1. | about 1 hour | [Practice 1 — Working with Data](../../practice/practice1-working-with-data/) |
| B — By hand (B1, B2) | After the Week 3 lecture (the cost function) | about 30 minutes | [Practice 2 — Model Representation and Cost](../../practice/practice2-model-and-cost/) |
| B — By hand (B3, B4) | After the Week 4 lecture (gradient descent) | about 30 minutes | — |
| C — From scratch | After Lab 2 (Week 4) | about 1 hour 45 minutes | — |
| D — scikit-learn | After Lab 2 (Week 4) | about 1 hour | — |
| E — Memo | After Part D | about 30–45 minutes | — |

Practice 1 and 2 are shown live in class. Their notebooks are not collected or graded, but working through them is the best practice for Parts A and B.

## Learning goals

1. Explore a new engineering dataset with pandas and matplotlib, and explain what the numbers and plots show.
2. Compute predictions, errors, the cost J(w, b), the gradients, and one gradient-descent step by hand.
3. Implement `predict`, `compute_cost`, `compute_gradient`, and `gradient_descent`, and choose a learning rate from learning curves.
4. Fit and evaluate a multiple linear regression with a train/test split and MAE, RMSE, and R².
5. Recognize a confounding variable and explain why regression coefficients are not design rules.
6. Communicate a model's accuracy and limits in a short engineering memo.

## AI-use rules for this assignment

| Part | Label | What it means |
|---|---|---|
| A — Explore the data | **AI-Assisted** | You may ask an AI tool for coding or debugging help. Say so in the acknowledgment. You are responsible for every line. |
| B — By hand | **AI-Free** | No AI tools, and no software that does the algebra for you. A basic calculator is fine. Show your work. |
| C — From scratch | **AI-Assisted** | AI help for explanations and debugging is allowed; acknowledge it. You are responsible for every line. |
| D — scikit-learn | **AI-Assisted** | Same as Part C. |
| E — Memo | **AI-Assisted** | You may ask for feedback on clarity, but the numbers, caveats, and recommendation must be yours — and correct. |

**AI-use acknowledgment (required):** use the template in the last cell of the notebook (the same one as in the [AI-use guide](../../resources/ai-use-guide.md)), or write "I did not use AI tools for this assignment." A missing acknowledgment costs **5 points**.

## Formulas (same as the lectures)

- Model: ŷ = f_{w,b}(x) = w·x + b
- Cost: J(w, b) = (1/2m) Σ (f(x⁽ⁱ⁾) − y⁽ⁱ⁾)²
- Gradients: ∂J/∂w = (1/m) Σ (f(x⁽ⁱ⁾) − y⁽ⁱ⁾)·x⁽ⁱ⁾ and ∂J/∂b = (1/m) Σ (f(x⁽ⁱ⁾) − y⁽ⁱ⁾)
- Update (simultaneous): w ← w − α·∂J/∂w, b ← b − α·∂J/∂b

## Tasks

### Part A — Explore the data (20 points, AI-Assisted)

Dataset: `building_energy_efficiency.csv` (768 simulated buildings; heating and cooling loads in kWh/m²). Each task explains the pandas step. Most show a worked example that you only run, followed by a TODO that is a small change of the example.

| Task | What to do | Points |
|---|---|---|
| A1 | Load the data, print the shape, show the first rows | 3 |
| A2 | Summary statistics; read off the heating load; identify categories stored as numbers | 4 |
| A3 | Count the 7 m tall buildings; mean heating load by height (`groupby`) | 4 |
| A4 | Histogram of heating load (a starter cell is given); explain its shape | 4 |
| A5 | Scatter of heating load vs relative compactness, with the two heights as two groups (a starter cell is given); describe the pattern | 5 |

Every plot needs a title and axis labels with units.

### Part B — Cost and one descent step by hand (16 points, AI-Free)

Three concrete mixes: (w/c, strength) = (0.40, 49 MPa), (0.50, 41 MPa), (0.60, 36 MPa). Line 1: w = −50 MPa, b = 68 MPa. Line 2: w = −60 MPa, b = 73 MPa.

| Task | What to do | Points |
|---|---|---|
| B1 | Table of predictions, errors, squared errors for Line 1; J with units | 5 |
| B2 | J for Line 2; which line fits better and why | 3 |
| B3 | ∂J/∂w and ∂J/∂b at Line 1, showing the sums | 4 |
| B4 | One gradient-descent step from Line 1 with α = 0.5: new w, b, and J; why both went down | 4 |

Type your answers in the notebook's text cells (or upload a clear photo of handwritten work in the same Brightspace submission). An optional check cell tells you ✓/✗ without revealing the answers.

### Part C — One-feature linear regression from scratch (28 points, AI-Assisted)

Predict heating load (kWh/m²) from **relative compactness** (RC).

| Task | What to do | Points |
|---|---|---|
| C1 | Write `predict`, `compute_cost`, `compute_gradient`, `gradient_descent` (self-checks use Part B's numbers) | 10 |
| C2 | Gradient descent (α = 1.0, 3,000 iterations); compare with `np.polyfit`; plot the line; MAE, RMSE, R²; interpret w with units (starter cell with blanks) | 7 |
| C3 | Learning-rate experiment (α = 0.01, 0.1, 1.0, and 1.3); learning curves; choose α and explain (starter cell with blanks) | 7 |
| C4 | A provided plot fits a line within each building height; explain why the trend reverses | 4 |

### Part D — Multiple regression with scikit-learn (24 points, AI-Assisted)

| Task | What to do | Points |
|---|---|---|
| D1 | X = 8 design columns (not cooling load), y = heating load; `train_test_split(test_size=0.2, random_state=42)`; `StandardScaler` fitted on training data only | 5 |
| D2 | Fit `LinearRegression`; predict train and test; comparison table vs baseline and the RC line | 6 |
| D3 | Predicted-vs-actual plot for the test set | 4 |
| D4 | Interpret: (a) model comparison and overfitting, (b) why the RC coefficient changed sign, (c) a multiple-choice question on redundant (collinear) area columns | 9 |

### Part E — Engineering memo (12 points, AI-Assisted)

One paragraph (120–180 words) to a design-team lead: *Can we use a quick model instead of a full energy simulation at the concept stage?* Include what you modeled, test accuracy in kWh/m² (MAE and R²) compared with the one-feature model, **at least three specific caveats**, and a clear recommendation. Then complete the AI-use acknowledgment cell at the end of the notebook.

## What to submit

Your completed notebook `HW1_Data_and_Regression.ipynb`, run from top to bottom with all outputs visible (plus a photo or PDF of handwritten Part B work, if you did it on paper).

## Rubric

| Part | Full credit | Partial credit | Points | CLO / ABET SO |
|---|---|---|---|---|
| A | Code runs; numbers correct; plots titled and labeled with units; explanations connect numbers to buildings | Code runs but labels/units missing or explanations thin | 20 | CLO2 (practice) |
| B | Correct numbers with units and clear work for B1–B4 | Method right, arithmetic slip (lose 1 pt per slip) | 16 | CLO2 / SO 1 |
| C1, C2, C4 | Functions pass the self-checks; gradient descent matches polyfit; plots labeled with units; confounding explained | Code works but explanations missing or not tied to the plots | 21 | CLO2 / **SO 1** (gradient descent from scratch) |
| C3 | Learning-rate choice justified with evidence from the learning curves; divergence explained | Curves shown but the choice is not justified | 7 | CLO2 / **SO 6** (experimentation) |
| D | Correct split and scaling (no test-set information used in training); metrics table; labeled plot; interpretations correct and specific | Code works but interpretation vague or wrong | 24 | CLO2 / **SO 6** (data analysis) |
| E | Memo has test-set numbers with units, ≥ 3 specific caveats, and a clear, appropriately limited recommendation | Missing numbers, generic caveats, or claims the data cannot support | 12 | CLO2, CLO7 / **SO 6** (engineering judgment) |
| AI-use acknowledgment | Present, using the course template | — | missing: −5 | — |
| **Total** | | | **100** | |

## How to submit

1. In Colab: **Runtime → Restart session and run all**. Fix any errors.
2. **File → Download → Download .ipynb**.
3. Upload the file (and any Part B photo or PDF) to **HW1** on Brightspace by **Sunday of Week 5, 11:59 pm (Arizona time)**.

Late work: see the syllabus late-work table (two grace days per semester, then −10% per day, up to 3 days). Questions? Ask in class or in office hours.
