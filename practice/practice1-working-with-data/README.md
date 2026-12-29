# Practice 1 — Working with Data

**Optional practice · shown live in the second class of Week 1 · about 75 minutes on your own · AI-Assisted**

> **Optional practice.** This notebook is shown live in the second class of Week 1. It is not collected or graded. Do it yourself for extra practice: every skill here helps in the graded labs, the homework and the project.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TensorBuildLab/AI-Literacy-CE-ARCE/blob/main/practice/practice1-working-with-data/Practice1_Working_with_Data.ipynb)

Before anyone trains a model, they look at the data. In this notebook you explore 1,030 real laboratory tests of concrete compressive strength with **pandas** (a Python library for tables) and **matplotlib** (a library for plots). You will use both in almost every lab from now on.

## What you'll do

1. **Meet the data** — load a CSV file, check its size, and read summary statistics (`head`, `shape`, `describe`).
2. **Select, filter, sort** — pick columns, keep the 28-day tests, and find the strongest and weakest mixes.
3. **Group and create** — average strength by age with `groupby`, and build a new column: the water–cement ratio.
4. **Plot** — a histogram of strength and scatter plots of strength vs cement, age, and water–cement ratio.
5. **Check the data like an engineer** — name the features (X) and the target (y), and investigate duplicate rows and extreme values.

There are 9 short `# TODO` cells (1–4 lines each), self-check cells that tell you when your answer is right, and a few written questions. Questions marked 🏠 take longer; do them when you have time.

## Before you start

- [ ] You can open a notebook in Colab and save a copy to your Drive (see the [Colab setup guide](../../resources/colab-setup.md)).
- [ ] It helps to know lists, `for` loops, and f-strings. Lab 1 (Week 2) teaches them, and the [Python cheat sheet](../../resources/python-cheatsheet.md) lists them.
- [ ] For the live class, a laptop is optional. You do not need to install anything; everything runs in the browser.

## Data

`concrete_strength.csv` — 1,030 concrete mixes, each tested at one age: 7 ingredient amounts (kg/m³), age (days), and compressive strength (MPa). Source: I-C. Yeh (1998), UCI Machine Learning Repository, CC BY 4.0. Details are in [`data/README.md`](../../data/README.md). The notebook downloads the file for you with `get_data(...)`.

## How it's graded

- **Not collected, not graded.** This notebook is optional practice. Nothing is submitted on Brightspace.
- **Check yourself:** the notebook ends with 3 short questions. Answer them alone, without AI. They are not collected; they tell you whether the main ideas stuck.
- The notebook is **AI-Assisted**: you may ask an AI tool for explanations or debugging help. You are responsible for every line.

## Troubleshooting

- **`NameError: name 'pd' is not defined`** or **`name 'get_data' is not defined`** — run the setup cell first (at the top of the notebook). After a restart, run the cells again from the top.
- **`TypeError: Cannot perform 'rand_' with a dtyped [float64] array and scalar of type [bool]`** — you combined two conditions with `&` without parentheses. Put each condition in its own ( ): `df[(df["age_days"] == 28) & (df["strength_mpa"] >= 40)]`.
- **`TypeError: object of type 'NoneType' has no len()`** or **`'NoneType' object has no attribute ...`** — a TODO still contains `None`. Replace it, run that cell, then run the self-check.
- **`KeyError: 'strength_mpa '`** — a column name is misspelled (look for extra spaces or missing underscores). Copy the names from `df.columns`.
- **A table does not appear** — only the **last line** of a cell is shown automatically. Put the table (for example `mix_table.head()`) on the last line, or use `print(...)`.
- **A plot does not appear** — make sure the cell ends with `plt.show()`.
- **Something is badly broken** — choose **Runtime → Restart session**, then run all cells from the top.

## Related

- Shown live in: the second class of [Week 1 — What AI Is (and Isn't)](../../lectures/week01-what-is-ai/)
- Lecture: [Week 2 — Zooming In: ML, DL, and Generative AI](../../lectures/week02-ml-dl-genai/)
- First lab in class: [Lab 1 — Python On-Ramp](../../labs/lab1-python-onramp/) (Week 2) · Next practice notebook: [Practice 2 — Model Representation and Cost](../practice2-model-and-cost/) (shown live in Week 3)
- Homework: [HW1 — Data and Regression](../../homework/hw1-data-and-regression/) uses the same pandas skills on building-energy data.
