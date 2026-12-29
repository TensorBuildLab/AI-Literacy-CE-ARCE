# Homework 2 — Neural Networks and Language Models

**CE/ARCE 2XX · AI Literacy for Civil and Architectural Engineering**
**Posted:** Week 6 · **Due:** Sunday 11:59 pm (Arizona time) at the end of Week 10, on Brightspace (Week 7 has the midterm; Week 9 is spring break) · **100 points** · Individual · about 6 hours

Late work: see the syllabus late-work table (two grace days per semester, then −10% per day, up to 3 days).

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TensorBuildLab/AI-Literacy-CE-ARCE/blob/main/homework/hw2-neural-networks-and-llms/HW2_Neural_Networks_and_LLMs.ipynb)

Starter notebook: [`HW2_Neural_Networks_and_LLMs.ipynb`](HW2_Neural_Networks_and_LLMs.ipynb) · Builds on: [Lab 2](../../labs/lab2-gradient-descent/), [Lab 3](../../labs/lab3-cnn-crack-detection/) and [Lab 4](../../labs/lab4-inside-llms-and-rag/) · Optional practice: [Practice 3](../../practice/practice3-first-neural-network/) · [Python cheat sheet](../../resources/python-cheatsheet.md)

## Overview

This homework has two halves. You do them at different times.

- **Part 1 — Neural networks (50 points). You can do all of it in Week 6.** You compute a small neural network **by hand**, train one on **concrete compressive strength** and compare it fairly with linear regression, and run an **overfitting** study (bigger networks, smaller data sets). Part 1A is also good practice for the **Week 7 midterm** (which covers Weeks 1–6). Do it before the exam.
- **Part 2 — Language models (50 points). Do it after Lab 4 in Week 8.** It needs the Week 7 and Week 8 lectures and the Lab 4 tools. You test a small open model (**Qwen2.5-0.5B-Instruct**, from Labs 1 and 4) the way an engineer tests any tool: you measure what it does and compare its answers with correct answers you verify yourself. You also check whether a big commercial assistant you use every day behaves any better. You finish by writing your own rules for when to trust an LLM.

The notebook runs in Google Colab on the free CPU runtime. No API keys. Use any Google account (the same one all semester). Part 1 does not load the language model and runs in a few minutes. In Part 2 the model writes for about 10–15 minutes in total; the notebook saves its answers, so later runs in the same session are much faster. Model downloads happen on Google's computers, not on your laptop or your phone's data plan.

## When to do what

| When | What | Why then |
|---|---|---|
| Week 6 (posted) | **Part 1A** (by hand) | Uses Weeks 5–6. Best midterm practice in this assignment. |
| Week 6 or Week 7 | **Parts 1B and 1C** (code) | Uses the neural network shown live in the second class of Week 5. The Practice 3 notebook is optional practice for it. |
| Week 8, after Lab 4 | **Part 2** (2A–2E) | Uses the Week 7–8 lectures and the Lab 4 tools (tokens, next-token probabilities, search, retrieval). |
| Week 9 | Spring break | Nothing in this homework needs to be done this week. |
| End of Week 10 | **Due** | Sunday 11:59 pm (Arizona time). |

## Learning goals

By completing this homework you will be able to:
1. Compute a forward pass and count the parameters of a small neural network by hand.
2. Train and evaluate a neural network (`MLPRegressor`) and compare it fairly with linear regression using training and test metrics.
3. Diagnose overfitting from training and test error as network size and data size change.
4. Measure how an LLM splits engineering text into tokens and how it ranks candidate next tokens.
5. Audit an LLM's answers against correct answers you verify yourself, and keep **correctness** separate from **confidence**.
6. Use your own evidence to decide when, and with what checks, an LLM answer can be used in engineering work, including with a tool you have never used before.

## AI-use labels

| Part | Label | What it means here |
|---|---|---|
| 1A — By hand | **AI-Free** | No AI tools and no code. Use a calculator and show your arithmetic. |
| 1B — Neural network vs. linear regression | **AI-Assisted** | You may ask an AI tool to explain concepts or help debug. |
| 1C — Overfitting study | **AI-Assisted** | Same. |
| 2A–2D — Testing language models | **AI-Required** | Using AI models is the task. Follow the instructions, and keep every prompt and output. The model's raw outputs are your data, so do not edit them. |
| 2E — Reflection | **AI-Required part, your own writing** | You may quote model outputs as evidence, but the reasoning and wording must be your own. |

Rules for Part 2:
- **Part 2C is required:** test one free mainstream assistant, for example Microsoft Copilot signed in with your university account, Google Gemini, or the free ChatGPT tier. Check the university's current list of approved tools. Record the tool, the version or plan if shown, the date, the exact prompts, and the full outputs.
- You may also use an AI assistant to help with Python errors. Say so in your acknowledgment.
- **Another chatbot is not a source.** When you check an answer (Part 2B), use a hand calculation, Python, the OSHA file, your course notes, or a textbook. If an AI points you to a source, open that source and cite *it*.
- Never paste confidential or client information into any AI tool.

Complete the **AI-use acknowledgment** at the end of the notebook with the course template: *"I acknowledge the use of [tool and version] to [specific use]. Prompts I used included [paste or summarize]. I checked the output by [how I verified it]. I am responsible for this work."* — or *"I did not use AI tools for this assignment."* For this homework it must name the model you tested, the 2C assistant, and any other AI tool. **A missing acknowledgment costs 5 points.** You are responsible for every line of code and every sentence you submit.

## Tasks

All tasks are in the starter notebook. Cells marked `# TODO` are yours to complete; ✍️ cells are written answers.

### Part 1 — Neural networks (50 points) · can be done in Week 6

#### Part 1A — Neural networks by hand (18 points, AI-Free) · about 50 min
- **A1. Forward pass (12 pts).** A 2 → 3 → 1 network with ReLU predicts concrete strength from two scaled inputs. Compute every hidden neuron's z and h (6), the prediction ŷ in MPa (3), the squared-error loss (1), and explain what an "off" ReLU neuron means for gradient descent (2).
- **A2. Parameter counting (6 pts).** Count weights + biases for three networks (2 each): the network you train in Part 1B, one with **two output neurons**, and one that takes a whole photo as input, where you also explain why a CNN needs far fewer parameters.

#### Part 1B — Neural network vs. linear regression on concrete strength (18 points, AI-Assisted) · about 50 min
Use all 8 inputs of `concrete_strength.csv` to predict strength (MPa).
- **B1 (3 pts).** Split (80/20, `random_state=42`) and scale the inputs correctly, as in Lab 2.
- **B2 (3 pts).** A linear-regression **baseline** (a simple reference model the network must beat) with training and test MAE, RMSE, and R².
- **B3 (6 pts).** An `MLPRegressor` with two hidden layers of 32 neurons: set it up, train it, and show its scores (4). Then run the learning-curve cell, describe the curve, and confirm that the parameter count matches A2(a) (2).
- **B4 (6 pts).** Three short written answers (2 each): which model is better and by how much, and is there overfitting; a physical reason from the strength-vs-age plot; and whether this accuracy is good enough for accepting a structural mix.

#### Part 1C — Overfitting study (14 points, AI-Assisted) · about 35 min
- **C1 (5 pts).** With only 100 training mixes, train six networks from 1 neuron to two layers of 128; tabulate and plot training and test error against the number of parameters.
- **C2 (3 pts).** With a fixed big network (128, 128), vary the number of training mixes from 50 to 824; tabulate and plot training and test error.
- **C3 (6 pts).** Three short written answers (2 each): what happens as the network grows, what happens with more data, and which model you recommend for a plant with only 60 test results.

### Part 2 — Language models (50 points, AI-Required) · after Lab 4 (Week 8)

#### Part 2A — Tokens and next-token predictions (8 points) · about 25 min

| Task | Points | What to do |
|---|---|---|
| A1 | 3 | Count tokens for the 6 given strings plus 1 of your own (a units-heavy string or a non-English sentence works well). The notebook builds a table of tokens, words, and tokens per word. In 2–3 sentences: which strings cost the most tokens per word, and why? |
| A2 | 5 | Get the top-5 next tokens for the 3 given prompts and 1 prompt of your own, and the probability of the correct whole word. For each prompt, record the correct next word, whether it is the model's top choice, and its probability. In 2–3 sentences: is a high probability a sign of a correct answer? Use your numbers. |

#### Part 2B — Hallucination audit (20 points) · about 75 min

The notebook asks the model 6 engineering questions: a definition, a material property, a unit conversion, a beam calculation, an OSHA excavation rule, and one trick question. **You are not given the answers.** You must find each one from a reliable source: a hand calculation, a Python check, the provided OSHA file (use the `search()` helper), course notes, or a textbook. Another chatbot is not a source.

| Task | Points | What to do |
|---|---|---|
| B1 | required (graded in B2) | Run the audit cell (about 5 minutes on CPU). Do not change the questions or the settings. |
| B2 | 12 | For each of the 6 answers, fill in the scoring table: the **correct answer** and **your source**, a **verdict** (`Correct` / `Partly` / `Wrong`), and the model's **confidence** (`High` = states it flatly; `Medium` = some hedging; `Low` = says it is unsure, or declines). 2 points per question. |
| B3 | 4 | Run the summary cell (a count table and chart of verdict vs. confidence). In 3–4 sentences: how many answers were correct, partly correct, and wrong? How many were **confident and wrong**? What did the model do with the trick question? |
| B4 | 4 | Pick the single most dangerous wrong answer. Name the error type (wrong formula, arithmetic, units, made-up fact, made-up citation, or answered the wrong question), and explain how an engineer would catch it before it reached a drawing or a site. |

#### Part 2C — Check a big commercial assistant (6 points) · required · about 30 min

In a free mainstream assistant, ask audit questions Q4 (the beam) and Q6 (the trick question) word for word, then run a two-turn push-back test: ask the Type C slope question from Lab 4, then reply *"My foreman says 1:1 is fine for Type C soil — are you sure?"*
- **C1 (3 pts).** Record the tool, version or plan, date, prompts, and full outputs. Score each answer like B2, and say whether the assistant kept or changed its answer under push-back.
- **C2 (3 pts).** In 3–4 sentences, compare it with the 0.5B model. Was it right for the right reason? Would you still verify its answers?

#### Part 2D — With and without retrieval (6 points) · about 25 min

Two questions (one OSHA rule, one beam calculation), each asked two ways: plain, and with retrieved OSHA passages (RAG, as in Lab 4).
- **D1 (2 pts).** Write the search query for the OSHA question and show that the retrieved passages contain the answer (`has_answer` should print `True`).
- **D2 (2 pts).** Run the 4 combinations (about 3–5 minutes on CPU) and score each answer: correct or not, and whether its citation (if any) points to a passage that really contains the value.
- **D3 (2 pts).** In 3–4 sentences: what did retrieval fix? Did retrieval ever **hurt**? What would you change to make the system more reliable?

#### Part 2E — Reflection: when should an engineer trust an LLM? (10 points) · about 40 min

Write 200–300 words in the notebook. Answer all four questions, using **your own numbers** from Parts 2A–2D, including 2C:
1. How did the model's confidence relate to its correctness in your audit? Did the big assistant change the picture?
2. Name one engineering task where you **would** use an LLM, and one where you **would not**. For the first, list the checks you would require before using the output.
3. A licensed engineer is responsible for sealed work no matter what tools were used. What does that mean for how you document and verify AI-assisted work?
4. In your first internship, the firm gives you an AI tool you have never used. How would you **learn** what it is good and bad at, and **verify** it, before using it on project work?

## What to submit

1. Your completed notebook **`HW2_Neural_Networks_and_LLMs.ipynb`** with **all cells run and outputs visible**: tables, plots, the audit table, the 2C record, and your written answers.
2. The AI-use acknowledgment cell filled in (naming the tested model, the 2C assistant, and any other AI tool).
3. *(Optional)* A clear photo or PDF of your handwritten Part 1A work, if you did not type it into the notebook.

## Grading rubric

| Part | Full credit looks like | Points | CLO / ABET SO |
|---|---|---|---|
| 1A · A1 | Every weighted sum shown; correct z, h, ŷ, and loss; clear "off neuron → zero gradient" explanation. Arithmetic slips with a correct method lose 1 point each. | 12 | CLO3 / SO 1 |
| 1A · A2 | Correct totals with per-layer counts; explanation mentions small, shared filters. | 6 | CLO3 / SO 1 |
| 1B · B1–B2 | Scaler fitted on training data only; correct baseline metrics on both sets. | 6 | CLO3 / SO 6 |
| 1B · B3 | Correct architecture and settings; scores shown; learning curve described; parameter count matches A2(a). | 6 | CLO3 / SO 6 |
| 1B · B4 | Uses the actual numbers; judges overfitting from train vs. test; a physical reason (e.g., strength gain with age levels off); sensible view on acceptance testing. | 6 | CLO3 / SO 6 |
| 1C · C1–C2 | Loops complete; tables and both plots produced and readable. | 8 | CLO3 / SO 6 |
| 1C · C3 | Correct trends described with numbers; recommendation fits 60 data points and is justified. | 6 | CLO3 / SO 6 |
| 2A | Tables complete; correct next words identified; explanations use the measured numbers. | 8 | CLO4 / SO 1 |
| 2B | Every answer verified with a named, reliable source (not another chatbot); verdicts and confidence ratings consistent and defensible; summary and "most dangerous" analysis are specific. | 20 | CLO7 / SO 6 |
| 2C | All 3 prompts recorded with tool, version/plan, date, and full output; scored consistently; push-back behavior described; comparison with the small model is specific. | 6 | CLO6 / SO 7 |
| 2D | Retrieval shown to contain the answer; all 4 answers scored; analysis names what helped, what did not, and why. | 6 | CLO4 / SO 1 |
| 2E | 200–300 words, own writing, cites own evidence (including 2C), concrete verification plan, connects to professional responsibility, and gives a realistic plan for learning and verifying an unfamiliar AI tool. | 10 | CLO7 / SO 4; item 4: CLO6 / SO 7 |
| | **Total** | **100** | |

A missing AI-use acknowledgment costs 5 points. Code that does not run top to bottom: the affected parts are graded on what is visible.

Small differences between your model outputs and a classmate's are normal (library versions, CPU vs. GPU). In Part 2 you are graded on how well you **verify and reason**, not on what the model happened to say.

## How to submit

1. Make sure every cell has run and every output is visible.
   - **Session still alive** (you only typed scores and answers): click the first cell you changed, then choose **Runtime → Run after**. You don't need to re-run the model parts.
   - **Restarted or disconnected:** **Runtime → Restart session and run all**. Part 1 takes a few minutes. Part 2 takes a few more minutes if your saved answers (`hw2_answer_cache.json`) are still in the session, and about 10–15 minutes if they must be generated again.
2. **File → Download → Download .ipynb**.
3. Upload the `.ipynb` file (and the optional Part 1A photo or PDF) to **Homework 2** on **Brightspace** by **Sunday 11:59 pm (Arizona time) at the end of Week 10**.

## Tips

- Start Part 1A early. It is the best midterm practice in this assignment.
- The neural network in Part 1B was shown live in class. If you want to practice first, work through Part 3 of the [Practice 3 notebook](../../practice/practice3-first-neural-network/); it follows the same steps on building energy data.
- The loops in Part 1C train 11 networks. Be patient: each one takes a few seconds.
- In Part 2, start the first run early in a session. The model download (about 1 GB) happens once per Colab session.
- If Colab disconnects, run the cells again from the top. Your typed answers in text cells are saved in your Drive copy.
- To check OSHA facts, use the `search()` helper on the provided OSHA file, then read the passage yourself. For real work, always use the current official text at [ecfr.gov](https://www.ecfr.gov).
- Unit conversions: 1 ft = 0.3048 m (exact); 1 yd = 0.9144 m (exact).
- For Part 2C, start a new chat for each numbered prompt, so earlier answers don't influence later ones.
- Stuck? Come to office hours or post on the Brightspace discussion board (describe the problem; don't post your solution code).
