# Practice 6 — AI Policy Workshop

**AI Policy Workshop · second class of Week 14 · 75 minutes · AI-Assisted · Team activity in class, nothing to hand in**

> **How this works**
> 1. **A workshop in class.** Your project team does the activity together in the second class of Week 14.
> 2. **Nothing is submitted.** Practice 6 is not one of the six graded labs. Your participation in the workshop is noted.
> 3. **The notebook and the policy template** are the workshop material. They are also optional practice: work through them yourself if you like.
> 4. **Bring a laptop** if you can. There are no models to download.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TensorBuildLab/AI-Literacy-CE-ARCE/blob/main/practice/practice6-policy-workshop/Practice6_Policy_Workshop.ipynb)

**Notebook:** [`Practice6_Policy_Workshop.ipynb`](Practice6_Policy_Workshop.ipynb) · **Printable template:** [`policy-template.md`](policy-template.md) · **Lecture:** [Week 14 — AI Policy, Ethics, and Professional Practice](../../lectures/week14-ai-policy-ethics/)

## What you'll do

**In class (the whole 75 minutes) — policy workshop.** Your project team plays the leadership of *Ocotillo Engineering Group*, a fictional 25-person engineering firm in Tucson that has no AI policy yet. You will:

1. Decide **what kind of information may go into which kind of AI tool** — a small table you fill in with Python, using the course's four data classes (**Public / Internal / Confidential (client) / Restricted (personal & security-sensitive)**) and three tool types (public AI tool / enterprise AI / local model).
2. Write a **one-page AI-use policy** with nine short sections — the same nine as the Week 14 lecture checklist: purpose and scope, approved tools, data classification, verification and review, disclosure to clients, training, accountability and responsible charge, incident reporting, and review cycle. **Each role writes two sections**, then the team reads the whole policy through.
3. **Apply your policy** to three required scenarios — an AI note-taking app recording a client site walk, an AI model-review tool that flags a roof beam, and AI-generated façade images for a client pitch — plus two optional ones: an AI-drafted specification that cites a code edition that does not exist, and drafting an **RFI** response (a request for information: a formal question from the contractor to the design team).
4. **Swap policies** with another team and find a gap.

**On your own time — final-project checklist.** The notebook ends with the Week 14 project checklist. Work through it with your team after class. You leave with a plan for next week's 5-minute dry run (Lab 7).

**Check yourself:** 3 short questions you answer alone, without AI. They are not collected; they tell you whether the main ideas stuck.

## Before the workshop

- [ ] Look over the Week 14 lecture slides, especially "responsible charge" and the nine-part policy checklist.
- [ ] Skim the [NSPE Code of Ethics for Engineers](https://www.nspe.org/career-growth/ethics/nspe-code-ethics-engineers) and the [ASCE Code of Ethics](https://www.asce.org/career-growth/ethics/code-of-ethics) (10 minutes; the first few sections are enough).
- [ ] Sit with your **project team**.
- [ ] Have your project notebook ready to run, and your check-in feedback (Week 12 or 13) open.

## Data used

None. The firm profile and the scenarios are in the notebook. (If your team prefers to draft the policy in a shared document first, copy [`policy-template.md`](policy-template.md) — then paste your final text into the notebook.)

## How it's graded

- **Not a graded lab.** Nothing is submitted on Brightspace. Your participation in the workshop is noted.
- The policy is **team work**: your team writes one policy together.
- **AI-use label: AI-Assisted.** You may use an AI tool to brainstorm or check wording, but the decisions in your policy and your scenario judgments must be your team's own. The three check-yourself questions are for you alone, without AI.
- Model answers exist for every question, but many scenarios have more than one good answer. What counts is a clear decision with reasons tied to your policy, the codes of ethics, and responsible charge.

## Why this matters

Every firm you intern or work at will have (or soon need) rules like these. The same thinking goes into **HW3 Part C** (should a firm adopt AI tool X for task Y?), due at the end of this week, and into the **responsible-AI section** of your final project.

## Troubleshooting

- **The self-check says a value is `None`.** Replace every `None` in the table with `"yes"`, `"no"`, or `"ask"` — with the quotation marks.
- **`NameError: name 'policy' is not defined`.** Run the cells in order from the top (**Runtime → Run before**), including the setup cell and the table cell.
- **`may_i_paste` prints `None`.** Your table still has a `None` in it — fill it in and re-run the table cell.
- **Editing a text answer:** double-click the cell that says *Your answer:*, type, then press **Shift + Enter**.
- **Lost work?** Always work in **File → Save a copy in Drive**, not the original.
- **Laws and rules mentioned here change often.** Statements about regulations are "as of 2026" — check the current version before relying on them.
