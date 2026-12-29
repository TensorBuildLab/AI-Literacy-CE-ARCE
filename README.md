# AI Literacy for Civil and Architectural Engineering

**CE/ARCE 2XX · 3 units · University of Arizona · Department of Civil & Architectural Engineering & Mechanics**<br>
Instructor: Dr. Liang Zhang · liangzhang1@arizona.edu · Civil Engineering 220F

[![Teaching materials: CC BY-NC-SA 4.0](https://img.shields.io/badge/teaching%20materials-CC%20BY--NC--SA%204.0-0C234B)](LICENSE.md)
[![Code: MIT](https://img.shields.io/badge/code-MIT-0C234B)](LICENSE.md)
[![Runs in Google Colab](https://img.shields.io/badge/labs-run%20in%20Google%20Colab-AB0520?logo=googlecolab&logoColor=white)](resources/colab-setup.md)

An undergraduate course that teaches engineers how AI works, how to use it well, how to **verify** it, and how to
use it responsibly. Lectures alternate with live demonstrations and hands-on Python labs on real civil and
architectural engineering data: concrete mixes, building energy, crack photos, traffic, Arizona bridges, and
construction-safety rules. **No programming experience is needed.**

This repository is the course home. It holds every slide deck, lab notebook, homework assignment, project guide,
and dataset. Submissions, quizzes, and grades are on **[Brightspace (D2L)](https://d2l.arizona.edu)**.

**Jump to:** [Syllabus](syllabus/README.md) · [Schedule](#schedule) · [Lectures](lectures/) · [Labs](labs/) · [Practice](practice/) ·
[Homework](homework/) · [Project](project/) · [Exams](exams/) · [Data](data/) · [Resources](resources/)

## Course at a glance

| Item | Details |
|---|---|
| **Who it is for** | Sophomore civil engineering (CE) and architectural engineering (ARCE) students. No prerequisites. |
| **Format** | 16 weeks, two 75-minute classes per week. Every two weeks: **three lectures, then one lab day** (bring a laptop; the instructor and a teaching assistant help) |
| **Tools** | Python in Google Colab: free, runs in a web browser, nothing to install. Labs run small open-source models, with no API keys. |
| **Materials** | 20 slide decks with a full speaking script (14 lectures and 6 live classes) · 7 labs (one every other week) and 6 optional practice notebooks · 3 homework assignments · a team project · a midterm study pack · 6 engineering datasets |
| **Assessment** | Labs 25% · homework 20% · midterm 20% · final project 25% · participation and quizzes 10% |
| **Accreditation** | 8 course learning outcomes, each mapped to ABET student outcomes ([table in the syllabus](syllabus/README.md#expected-learning-outcomes-undergraduate)) |

## What students learn

By the end of the course, students can:

1. Explain what AI is and is not, and place machine learning, deep learning, and generative AI in the AI landscape using precise vocabulary.
2. Explain how a machine learns from data (model, cost function, gradient descent, train/test evaluation) and apply it to a civil or architectural engineering dataset in Python.
3. Describe how neural networks, including convolutional and sequence models, make predictions and are trained, and run and modify them on engineering data.
4. Explain at a conceptual level how generative AI works and why it can be wrong, and use prompting and retrieval to get better results.
5. Describe the parts of an AI agent, build a simple one, and judge when an agent is appropriate.
6. Identify AI applications across CE and ARCE sub-disciplines, and select and critically evaluate AI tools for an engineering task.
7. Verify AI outputs, recognize limitations (data shift, bias, uncertainty), and apply responsible-use practices, professional ethics, and policy.
8. Work in a team to apply AI to a CE or ARCE problem and communicate the approach, results, and limitations to technical and non-technical audiences.

## For students: start here

1. Read the **[syllabus](syllabus/README.md)** ([Word version](syllabus/AI-Literacy-CE-ARCE_Syllabus.docx) · [PDF](syllabus/AI-Literacy-CE-ARCE_Syllabus.pdf)).
2. Set up **Google Colab** before the first lab: **[Colab setup guide](resources/colab-setup.md)**.
3. Read the **[AI-use guide](resources/ai-use-guide.md)**. Every assignment is labeled AI-Free, AI-Assisted, or AI-Required.
4. Keep the **[Python cheat sheet](resources/python-cheatsheet.md)** and the **[glossary](resources/glossary.md)** open during labs.
5. Bookmark this page. Slides, labs and homework are all linked in the schedule below.

### How two weeks work

| Lectures (three of every four classes) | Lab day (every other week) | Between classes |
|---|---|---|
| Short quiz on last week at the start of each week · lecture with CE/ARCE examples · activities · in odd weeks, the second class is a **live class**: Dr. Zhang works through an example in Python on the screen | Guided Colab notebook on your own laptop · the instructor and a teaching assistant help · **exit ticket**: 3 short questions you answer alone, without AI, in the last 10 minutes | Short reading · finish the lab (due Sunday) · homework (three assignments, about one every four weeks) · project (from Week 10) |

## Schedule

Click the **lecture** title for slides, readings, and self-check questions. On a lab day, click the **lab** name, then the **Open in Colab** button. Labs and homework are due **Sunday 11:59 pm (Arizona time)** at the end of their week. Late work: see the [syllabus late-work table](syllabus/README.md#assignments-scheduledue-dates) (two grace days per semester, then −10% per day, up to 3 days).

<!-- schedule:start (built by build_indexes.py; do not edit by hand) -->

| Wk | Class 1: lecture | Class 2 |
|---|---|---|
| 1 | [What AI Is (and Isn't)](lectures/week01-what-is-ai/) | **Live class:** Python and Engineering Data, Shown Live · [PDF](lectures/week01-what-is-ai/Week01b_Python-and-Data-Live.pdf) · [PowerPoint](lectures/week01-what-is-ai/Week01b_Python-and-Data-Live.pptx)<br>Optional practice notebook: [Practice 1 — Working with Data](practice/practice1-working-with-data/) |
| 2 | [Zooming In: Machine Learning, Deep Learning, and Generative AI](lectures/week02-ml-dl-genai/) | **Lab day:** [Lab 1 — Python On-Ramp](labs/lab1-python-onramp/) |
| 3 | [How Machines Learn, Part 1: Linear regression and the cost function](lectures/week03-how-machines-learn-1/) | **Live class:** Fit a Line and Measure the Error, Shown Live · [PDF](lectures/week03-how-machines-learn-1/Week03b_Fit-a-Line-Live.pdf) · [PowerPoint](lectures/week03-how-machines-learn-1/Week03b_Fit-a-Line-Live.pptx)<br>Optional practice notebook: [Practice 2 — Model Representation and Cost](practice/practice2-model-and-cost/) |
| 4 | [How Machines Learn, Part 2: Gradient descent and generalization](lectures/week04-how-machines-learn-2/) | **Lab day:** [Lab 2 — Gradient Descent](labs/lab2-gradient-descent/) |
| 5 | [Neural Networks, Part 1: Neurons, layers, and training](lectures/week05-neural-networks-1/) | **Live class:** Train Your First Neural Network, Shown Live · [PDF](lectures/week05-neural-networks-1/Week05b_Train-a-Network-Live.pdf) · [PowerPoint](lectures/week05-neural-networks-1/Week05b_Train-a-Network-Live.pptx)<br>Optional practice notebook: [Practice 3 — Your First Neural Network](practice/practice3-first-neural-network/) |
| 6 | [Neural Networks, Part 2: Seeing and remembering: CNNs and sequence models](lectures/week06-neural-networks-2/) | **Lab day:** [Lab 3 — Crack Detection with a CNN](labs/lab3-cnn-crack-detection/) |
| 7 | [Generative AI, Part 1: How large language models work](lectures/week07-generative-ai-1/) | **Midterm exam** (Weeks 1–6) · [study guide](exams/) |
| 8 | [Generative AI, Part 2: Prompting, retrieval, and images](lectures/week08-generative-ai-2/) | **Lab day:** [Lab 4 — Inside an LLM, and RAG](labs/lab4-inside-llms-and-rag/) |
| 9 | *Spring break* | |
| 10 | [AI Agents](lectures/week10-ai-agents/) | **Live class:** Project Kickoff · [PDF](lectures/week10-ai-agents/Week10b_Project-Kickoff.pdf) · [PowerPoint](lectures/week10-ai-agents/Week10b_Project-Kickoff.pptx)<br>Optional practice notebook: [Practice 4 — End-to-End ML Workflow on Arizona Bridges](practice/practice4-bridges-end-to-end/) |
| 11 | [AI Across Civil and Architectural Engineering](lectures/week11-ai-across-ce-arce/) | **Lab day:** [Lab 5 — Build a Simple Engineering Agent](labs/lab5-engineering-agent/) |
| 12 | [AI Tools for Engineers](lectures/week12-ai-tools/) | **Live class:** Trust but Verify, Together · [PDF](lectures/week12-ai-tools/Week12b_Trust-but-Verify-Together.pdf) · [PowerPoint](lectures/week12-ai-tools/Week12b_Trust-but-Verify-Together.pptx)<br>Optional practice notebook: [Practice 5 — Trust but Verify](practice/practice5-trust-but-verify/) |
| 13 | [Responsible AI](lectures/week13-responsible-ai/) | **Lab day:** [Lab 6 — Stress-Testing Models](labs/lab6-stress-testing-models/) |
| 14 | [AI Policy, Ethics, and Professional Practice](lectures/week14-ai-policy-ethics/) | **Live class:** AI Policy Workshop · [PDF](lectures/week14-ai-policy-ethics/Week14b_AI-Policy-Workshop.pdf) · [PowerPoint](lectures/week14-ai-policy-ethics/Week14b_AI-Policy-Workshop.pptx)<br>Optional practice notebook: [Practice 6 — AI Policy Workshop](practice/practice6-policy-workshop/) |
| 15 | [Synthesis: The Big Picture, Revisited](lectures/week15-synthesis/) | **Lab day:** [Lab 7 — Project Dry Runs](labs/lab7-project-dry-runs/) |
| 16 | **Final project presentations** (final exam period) · [project guide](project/) | |

**Homework:** [HW1](homework/hw1-data-and-regression/) due at the end of Week 5 · [HW2](homework/hw2-neural-networks-and-llms/) due at the end of Week 10 · [HW3](homework/hw3-responsible-ai-in-practice/) due at the end of Week 14.

<!-- schedule:end -->

## Grading at a glance

| Labs (6, lowest dropped) | Homework (3, lowest dropped) | Midterm | Final project | Participation & quizzes |
|---|---|---|---|---|
| 25% | 20% | 20% | 25% | 10% |

## What's in this repository

| Folder | Contents |
|---|---|
| [`syllabus/`](syllabus/) | Syllabus (web, Word, PDF) |
| [`lectures/`](lectures/) | One folder per week: slides for the lecture and the live class (PDF + PowerPoint), objectives, key terms, readings, self-check questions |
| [`labs/`](labs/) | The seven labs done in class, one every other week: Colab notebook + instructions |
| [`practice/`](practice/) | Six optional practice notebooks, shown live in the weeks without a lab day |
| [`homework/`](homework/) | Homework handouts and starter notebooks |
| [`project/`](project/) | Final project guide, ideas, templates, rubrics, starter notebook |
| [`exams/`](exams/) | Midterm study guide, practice exam, formula sheet |
| [`data/`](data/) | All course datasets with sources and licenses |
| [`resources/`](resources/) | Colab setup, Python cheat sheet, AI-use guide, glossary, all readings |

## Getting help

- **Office hours:** see the syllabus. **Email:** include "CE/ARCE 2XX" in the subject line.
- **Stuck in a lab?** Read the error's last line, check the lab's *Troubleshooting* section, ask a neighbor, then ask us.
- **Not sure if an AI use is allowed?** Ask before you submit.
- **Found a mistake in the materials?** Email Dr. Zhang or [open an issue](https://github.com/TensorBuildLab/AI-Literacy-CE-ARCE/issues).

## For instructors

You are welcome to reuse and adapt these materials for teaching under the license below. The slides are generated
in the University of Arizona template and include a full speaking script with a time for every slide. Solutions, answer keys, quizzes,
and exams are not posted here. If you would like to adopt or adapt the course, contact Dr. Zhang.

## License and citation

Teaching materials are licensed under [CC BY-NC-SA 4.0](LICENSES/CC-BY-NC-SA-4.0.txt), and code under the
[MIT License](LICENSES/MIT.txt). [`LICENSE.md`](LICENSE.md) explains what each license covers and what is excluded
(datasets, University of Arizona logos, linked readings).

To cite these materials:

> Liang Zhang, *AI Literacy for Civil and Architectural Engineering* (CE/ARCE 2XX), University of Arizona, 2026.
> https://github.com/TensorBuildLab/AI-Literacy-CE-ARCE

GitHub's **Cite this repository** button (from [`CITATION.cff`](CITATION.cff)) gives the same citation in BibTeX and APA formats.

## Credits

Datasets are used under their original licenses (CC BY 4.0 or U.S. public domain); see [`data/README.md`](data/README.md)
for sources and citations. Open-source models used in labs (e.g., OpenAI CLIP, Qwen2.5, ResNet-18, MiniLM) are
downloaded from their official sources at run time under their own licenses.
