# AI Literacy for Civil and Architectural Engineering

**CE/ARCE 2XX · 3 units · University of Arizona · Department of Civil & Architectural Engineering & Mechanics**<br>
Instructor: Dr. Liang Zhang · liangzhang1@arizona.edu · Civil Engineering 220F

[![Teaching materials: CC BY-NC-SA 4.0](https://img.shields.io/badge/teaching%20materials-CC%20BY--NC--SA%204.0-0C234B)](LICENSE.md)
[![Code: MIT](https://img.shields.io/badge/code-MIT-0C234B)](LICENSE.md)
[![Runs in Google Colab](https://img.shields.io/badge/labs-run%20in%20Google%20Colab-AB0520?logo=googlecolab&logoColor=white)](resources/colab-setup.md)

An undergraduate course that teaches engineers how AI works, how to use it well, how to **verify** it, and how to
use it responsibly. Every week pairs a lecture with a hands-on Python lab on real civil and architectural
engineering data: concrete mixes, building energy, crack photos, traffic, Arizona bridges, and construction-safety
rules. **No programming experience is needed.**

This repository is the course home. It holds every slide deck, lab notebook, homework assignment, project guide,
and dataset. Submissions, quizzes, and grades are on **[Brightspace (D2L)](https://d2l.arizona.edu)**.

**Jump to:** [Syllabus](syllabus/README.md) · [Schedule](#schedule) · [Lectures](lectures/) · [Labs](labs/) ·
[Homework](homework/) · [Project](project/) · [Exams](exams/) · [Data](data/) · [Resources](resources/)

## Course at a glance

| Item | Details |
|---|---|
| **Who it is for** | Sophomore civil engineering (CE) and architectural engineering (ARCE) students. No prerequisites. |
| **Format** | 16 weeks, two 75-minute meetings per week: a **lecture day** and a **lab day** |
| **Tools** | Python in Google Colab: free, runs in a web browser, nothing to install. Labs run small open-source models, with no API keys. |
| **Materials** | 14 slide decks with speaker notes · 12 guided labs · 5 homework assignments · a team project · a midterm study pack · 6 engineering datasets |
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
5. Bookmark this page. Each week: slides → lab → homework, all linked in the schedule below.

### How a week works

| Lecture day (75 min) | Lab day (75 min) | Between classes |
|---|---|---|
| Short quiz on last week · lecture with CE/ARCE examples · activities | Guided Colab notebook (bring a laptop) · **exit ticket**: 3 short questions you answer alone, without AI, in the last 10 minutes | Short reading · finish the lab (due Sunday) · homework (about every two weeks) · project (from Week 10) |

## Schedule

Click the **lecture** title for slides, readings, and self-check questions. Click the **lab** name, then the **Open in Colab** button. Everything in the last column is due **Sunday 11:59 pm (Arizona time)** at the end of that week unless it says otherwise. Late work: see the [syllabus late-work table](syllabus/README.md#assignments-scheduledue-dates) (two grace days per semester, then −10% per day, up to 3 days).

| Wk | Lecture day | Lab day | Due / notes |
|---|---|---|---|
| 1 | [What AI Is (and Isn't)](lectures/week01-what-is-ai/) | [Lab 01 — Python On-Ramp](labs/lab01-python-onramp/) | Lab 01 · pre-course survey (Brightspace) |
| 2 | [Zooming In: ML, Deep Learning, and Generative AI](lectures/week02-ml-dl-genai/) | [Lab 02 — Working with Data](labs/lab02-working-with-data/) | Quiz on Wk 1 (lecture day) · Lab 02 · [HW1](homework/hw1-ai-or-not/) posted |
| 3 | [How Machines Learn 1: Linear Regression and Cost](lectures/week03-how-machines-learn-1/) | [Lab 03 — Model and Cost](labs/lab03-model-and-cost/) | Quiz on Wk 2 · Lab 03 · **HW1 due** |
| 4 | [How Machines Learn 2: Gradient Descent](lectures/week04-how-machines-learn-2/) | [Lab 04 — Gradient Descent](labs/lab04-gradient-descent/) | Quiz on Wk 3 · Lab 04 · [HW2](homework/hw2-fit-measure-descend/) posted |
| 5 | [Neural Networks 1: Neurons, Layers, Training](lectures/week05-neural-networks-1/) | [Lab 05 — Your First Neural Network](labs/lab05-first-neural-network/) | Quiz on Wk 4 · Lab 05 · **HW2 due** |
| 6 | [Neural Networks 2: CNNs and Sequence Models](lectures/week06-neural-networks-2/) | [Lab 06 — Crack Detection with a CNN](labs/lab06-cnn-crack-detection/) | Quiz on Wk 5 · Lab 06 · [HW3](homework/hw3-neural-networks/) posted |
| 7 | [Generative AI 1: How LLMs Work](lectures/week07-generative-ai-1/) | **Midterm exam** (Weeks 1–6) — [study guide](exams/) | Quiz on Wk 6 (lecture day) · **midterm (lab day)** |
| 8 | [Generative AI 2: Prompting, RAG, Images](lectures/week08-generative-ai-2/) | [Lab 08 — Inside an LLM, and RAG](labs/lab08-inside-llms-and-rag/) | Quiz on Wk 7 · Lab 08 · **HW3 due** · [HW4](homework/hw4-llms-under-the-microscope/) posted · mid-semester survey |
| 9 | *Spring break* | | |
| 10 | [AI Agents](lectures/week10-ai-agents/) | [Lab 10 — Build an Engineering Agent](labs/lab10-engineering-agent/) | Quiz on Wk 8 · Lab 10 · **HW4 due** · [**Project**](project/) assigned · **team registration due** |
| 11 | [AI Across CE and ARCE](lectures/week11-ai-across-ce-arce/) | [Lab 11 — Arizona Bridges, End to End](labs/lab11-bridges-end-to-end/) | Quiz on Wk 10 · Lab 11 · **project proposal + team charter due** |
| 12 | [AI Tools for Engineers](lectures/week12-ai-tools/) | [Lab 12 — Trust but Verify](labs/lab12-trust-but-verify/) · project check-ins, wave 1 | Quiz on Wk 11 · Lab 12 · [HW5](homework/hw5-responsible-ai-in-practice/) posted · check-in form due before your check-in |
| 13 | [Responsible AI](lectures/week13-responsible-ai/) | [Lab 13 — Stress-Testing Models](labs/lab13-stress-testing-models/) · project check-ins, wave 2 | Quiz on Wk 12 · Lab 13 |
| 14 | [AI Policy, Ethics, and Professional Practice](lectures/week14-ai-policy-ethics/) | [Lab 14 — AI Policy Workshop](labs/lab14-policy-workshop/) | Quiz on Wk 13 · Lab 14 · **HW5 due** |
| 15 | [Synthesis: The Big Picture, Revisited](lectures/week15-synthesis/) | [Lab 15 — Project Dry Runs](labs/lab15-project-dry-runs/) (5-minute practice talks) | Quiz on Wk 14 · **dry-run slides due before lab** · course evaluations |
| 16 | **Final project presentations** (final exam period) | | **Final notebook, report, AI-use statement, reflection, peer evaluation** |

## Grading at a glance

| Labs (12, lowest dropped) | Homework (5, lowest dropped) | Midterm | Final project | Participation & quizzes |
|---|---|---|---|---|
| 25% | 20% | 20% | 25% | 10% |

## What's in this repository

| Folder | Contents |
|---|---|
| [`syllabus/`](syllabus/) | Syllabus (web, Word, PDF) |
| [`lectures/`](lectures/) | One folder per week: slides (PDF + PowerPoint), objectives, key terms, readings, self-check questions |
| [`labs/`](labs/) | One folder per lab: Colab notebook + instructions |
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
in the University of Arizona template and include speaker notes for every slide. Solutions, answer keys, quizzes,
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
