<p align="center">
  <img src="https://img.shields.io/badge/Fall-2026-4285F4?style=for-the-badge&labelColor=0d1117" alt="Fall 2026"/>
  <img src="https://img.shields.io/badge/Sessions-16-34A853?style=for-the-badge&labelColor=0d1117" alt="16 Sessions"/>
  <img src="https://img.shields.io/badge/Level-Intermediate-FBBC04?style=for-the-badge&labelColor=0d1117" alt="Intermediate Level"/>
  <img src="https://img.shields.io/badge/Weekly-Releases-EA4335?style=for-the-badge&labelColor=0d1117" alt="Weekly Releases"/>
  <img src="https://img.shields.io/badge/Offline-First-412991?style=for-the-badge&labelColor=0d1117" alt="Offline First"/>
  <img src="https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&labelColor=0d1117" alt="Python 3.11+"/>
</p>

<h1 align="center">Artificial Intelligence</h1>
<h3 align="center">From Intelligent Agents to Modern Generative Systems</h3>

<p align="center">
  <strong>SARIAU (SRB University) — Fall 2026 Semester</strong><br/>
  <em>A 16-session, hands-on university course designed and taught by Mohammad Asadolahi.</em>
</p>

<p align="center">
  <a href="#-course-overview">Overview</a> •
  <a href="#-learning-journey">Journey</a> •
  <a href="#-session-breakdown">Sessions</a> •
  <a href="#-architecture">Architecture</a> •
  <a href="#-skills-acquired">Skills</a> •
  <a href="#-getting-started">Setup</a> •
  <a href="#-technology-ecosystem">Tech Stack</a>
</p>

---

## 📌 Course Overview

Artificial intelligence is more than a single model or chatbot. This course takes students from **search and intelligent agents** through **reasoning under uncertainty**, **machine learning**, and **modern generative systems**. The goal is to understand not only how AI methods work, but also how to test them, interpret their results, and recognize their limitations.

Each session pairs a clear explanation of the underlying ideas with small, practical Python exercises. The course is designed for students who already know basic programming, algebra, and probability; advanced hardware and paid AI APIs are not required for the core activities.

> **Philosophy:** *Understand the idea. Trace a small example. Build it in Python. Measure what happens. Explain where it fails.*

### A Note About Weekly Releases

**This is the student-facing course repository. Materials will be published one session at a time, following the class schedule.** The complete set of notebooks will **not** be uploaded in advance.

**All 16 sessions are now available in English and Persian.** Every session notebook has been released. The session outline below links directly to the published materials.

### What Makes This Course Different

| | Typical Topic-by-Topic Survey | This Course |
|---|---|---|
| **Approach** | Definitions and algorithms in isolation | Ideas, worked examples, code, and evaluation |
| **Scope** | Often weighted toward one AI subfield | Classical AI, machine learning, and modern systems |
| **Practice** | Exercises separate from the theory | A small working notebook for each released session |
| **Tools** | Sometimes require cloud services | Core labs run locally on a CPU |
| **Evidence** | A correct output alone | Baselines, metrics, error analysis, and limitations |
| **Final project** | A demonstration | A reproducible AI system with an evaluation |

---

## 🗺️ Learning Journey

We start with how an agent represents a problem and chooses an action, then move toward learning from data and building systems that can be evaluated responsibly.

```mermaid
flowchart LR
    A["01–04<br/>FOUNDATIONS<br/>Agents · Search<br/>Constraints · Games"]
    B["05–08<br/>REASONING<br/>Logic · Probability<br/>MDPs · RL"]
    C["09–12<br/>LEARNING<br/>Supervised · Evaluation<br/>Unsupervised · Neural Nets"]
    D["13–15<br/>MODERN AI<br/>Transformers<br/>Retrieval · Responsible AI"]
    E["16<br/>CAPSTONE<br/>Build · Evaluate<br/>Present"]

    A --> B --> C --> D --> E

    classDef blue fill:#162743,stroke:#4285F4,color:#e6edf3,stroke-width:2px;
    classDef green fill:#123324,stroke:#34A853,color:#e6edf3,stroke-width:2px;
    classDef yellow fill:#392e13,stroke:#FBBC04,color:#e6edf3,stroke-width:2px;
    classDef red fill:#3b2020,stroke:#EA4335,color:#e6edf3,stroke-width:2px;
    classDef purple fill:#2d1f43,stroke:#A142F4,color:#e6edf3,stroke-width:2px;
    class A blue;
    class B green;
    class C yellow;
    class D red;
    class E purple;
```

### Five Phases of the Course

| Phase | Sessions | Central question |
|---|:---:|---|
| **Foundation** | 01–04 | How does an intelligent agent find or choose a solution? |
| **Reasoning & Decisions** | 05–08 | How can a system reason and act with incomplete information? |
| **Learning from Data** | 09–12 | How do models learn patterns, and how do we judge them? |
| **Modern & Responsible AI** | 13–15 | How do contemporary AI systems use language, retrieval, and tools safely? |
| **Capstone** | 16 | Can we build something reproducible and defend its evaluation? |

---

## 📚 Session Breakdown

> **Release policy:** The topics are listed for planning. Notebook links will be added **only when that week's session is published**.

### Session 01 — Introduction to AI and Intelligent Agents

**Available notebooks:** [English](session_01_ai_agents.ipynb) · [فارسی (Persian)](persian_notebooks/session_01_ai_agents.ipynb)

> What makes a system an intelligent agent, and how can we measure its behavior?

- AI, machine learning, deep learning, and generative AI
- Agents, environments, observations, actions, and performance measures
- Simple rule-based behavior and baseline comparisons

### Session 02 — Uninformed and Informed Search

**Available notebooks:** [English](session_02_graph_search.ipynb) · [فارسی (Persian)](persian_notebooks/session_02_graph_search.ipynb)

> Turn a problem into a state space and find a route to the goal.

- Breadth-first, depth-first, and uniform-cost search
- Heuristics and A* search
- Comparing explored states, path quality, and computational cost

### Session 03 — Constraint Satisfaction Problems

**Available notebooks:** [English](session_03_constraints.ipynb) · [فارسی (Persian)](persian_notebooks/session_03_constraints.ipynb)

> Solve problems by combining choices with rules.

- Variables, domains, and constraints
- Backtracking and search ordering
- Constraint propagation and why it helps

### Session 04 — Adversarial Search and Game Playing

**Available notebooks:** [English](session_04_adversarial_search.ipynb) · [فارسی (Persian)](persian_notebooks/session_04_adversarial_search.ipynb)

> Choose actions when another player is trying to stop you.

- Game trees, utility, and minimax
- Alpha-beta pruning
- Evaluating decisions with limited search depth

### Session 05 — Knowledge Representation and Logical Inference

**Available notebooks:** [English](session_05_logic.ipynb) · [فارسی (Persian)](persian_notebooks/session_05_logic.ipynb)

> Represent knowledge explicitly and derive new conclusions.

- Propositions, logical rules, and entailment
- Knowledge bases and inference
- Assumptions, consistency, and explainable conclusions

### Session 06 — Probability and Bayesian Reasoning

**Available notebooks:** [English](session_06_bayesian_reasoning.ipynb) · [فارسی (Persian)](persian_notebooks/session_06_bayesian_reasoning.ipynb)

> Reason carefully when the evidence is uncertain.

- Conditional probability and Bayes' rule
- Updating beliefs with evidence
- Interpreting probabilistic predictions

### Session 07 — Decision-Making with Markov Decision Processes

**Available notebooks:** [English](session_07_mdps.ipynb) · [فارسی (Persian)](persian_notebooks/session_07_mdps.ipynb)

> Plan actions when outcomes and rewards can be uncertain.

- States, actions, transitions, and rewards
- Policies and expected return
- Bellman updates and value iteration

### Session 08 — Reinforcement Learning and Q-Learning

**Available notebooks:** [English](session_08_q_learning.ipynb) · [فارسی (Persian)](persian_notebooks/session_08_q_learning.ipynb)

> Learn useful behavior through interaction and feedback.

- Exploration versus exploitation
- Q-values and temporal-difference updates
- Comparing learned policies with simple baselines

### Session 09 — Supervised Learning: Regression and Classification

**Available notebooks:** [English](session_09_supervised_ml.ipynb) · [فارسی (Persian)](persian_notebooks/session_09_supervised_ml.ipynb)

> Learn mappings from examples without confusing memorization with generalization.

- Features, targets, and training
- Regression and classification
- Baselines and interpretable predictions

### Session 10 — Model Evaluation, Validation and Data Leakage

**Available notebooks:** [English](session_10_model_evaluation.ipynb) · [فارسی (Persian)](persian_notebooks/session_10_model_evaluation.ipynb)

> A model is only as convincing as the way it is tested.

- Train, validation, and test splits
- Classification and regression metrics
- Cross-validation, data leakage, and honest comparisons

### Session 11 — Unsupervised Learning and Dimensionality Reduction

**Available notebooks:** [English](session_11_unsupervised.ipynb) · [فارسی (Persian)](persian_notebooks/session_11_unsupervised.ipynb)

> Find useful structure when labels are unavailable.

- Clustering and similarity
- Dimensionality reduction
- Visualizing patterns and questioning apparent groups

### Session 12 — Neural Networks and Deep Learning

**Available notebooks:** [English](session_12_neural_networks.ipynb) · [فارسی (Persian)](persian_notebooks/session_12_neural_networks.ipynb)

> Understand the building blocks behind modern learned representations.

- Neurons, layers, and activation functions
- Loss functions and gradient-based learning
- Training behavior, overfitting, and limitations

### Session 13 — NLP, Attention and Transformers

**Available notebooks:** [English](session_13_nlp_transformers.ipynb) · [فارسی (Persian)](persian_notebooks/session_13_nlp_transformers.ipynb)

> Explore how language systems represent context.

- Text representation and tokenization
- Attention and the transformer idea
- Capabilities and failure modes of language models

### Session 14 — Retrieval-Augmented Systems and Tool-Using Agents

**Available notebooks:** [English](session_14_retrieval_agents.ipynb) · [فارسی (Persian)](persian_notebooks/session_14_retrieval_agents.ipynb)

> Connect a system to relevant information and bounded tools.

- Retrieving and ranking useful context
- Tool selection and execution boundaries
- Grounding answers and checking sources

### Session 15 — Responsible AI, Robustness and Evaluation

**Available notebooks:** [English](session_15_responsible_ai.ipynb) · [فارسی (Persian)](persian_notebooks/session_15_responsible_ai.ipynb)

> Test how an AI system behaves beyond the examples that made it look good.

- Fairness, privacy, and documentation
- Robustness and distribution shift
- Failure analysis, safe use, and human oversight

### Session 16 — Capstone: Build, Evaluate and Present an AI System

**Available notebooks:** [English](session_16_capstone.ipynb) · [فارسی (Persian)](persian_notebooks/session_16_capstone.ipynb)

> Bring representation, implementation, evaluation, and responsibility into one project.

- Define a problem and a defensible baseline
- Build a reproducible working system
- Report results, errors, limitations, and responsible-use considerations

---

## 🏗️ Architecture

Across the semester, different techniques solve different parts of an AI problem. The diagram below shows the **conceptual architecture** that connects them — not a claim that every project must include every component.

```mermaid
flowchart TB
    U["Real-world problem<br/>and observations"] --> P["Problem representation<br/>States · Features · Constraints"]
    P --> S["Search & reasoning<br/>BFS · A* · CSP · Logic"]
    P --> L["Learning from data<br/>ML · Neural networks"]
    S --> D["Decision or prediction"]
    L --> D
    D --> E["Evaluate<br/>Baselines · Metrics · Error analysis"]
    E --> R["Responsible use<br/>Robustness · Privacy · Limits"]
    E -. "revise assumptions" .-> P

    classDef input fill:#162743,stroke:#4285F4,color:#e6edf3,stroke-width:2px;
    classDef method fill:#123324,stroke:#34A853,color:#e6edf3,stroke-width:2px;
    classDef decision fill:#392e13,stroke:#FBBC04,color:#e6edf3,stroke-width:2px;
    classDef safety fill:#3b2020,stroke:#EA4335,color:#e6edf3,stroke-width:2px;
    class U,P input;
    class S,L method;
    class D,E decision;
    class R safety;
```

The unifying idea is simple: **represent a problem → choose a method → build a baseline → evaluate → improve**.

---

## 🎯 Skills Acquired

By the end of the course, students should be able to explain, implement, and evaluate representative methods across eight connected areas.

```mermaid
flowchart TB
    C(("AI<br/>PRACTICE"))
    C --- A["Agents &<br/>Representations"]
    C --- B["Search &<br/>Constraints"]
    C --- D["Logic &<br/>Uncertainty"]
    C --- E["Decisions &<br/>Reinforcement Learning"]
    C --- F["Supervised &<br/>Unsupervised Learning"]
    C --- G["Neural Networks &<br/>Transformers"]
    C --- H["Retrieval &<br/>Tool Use"]
    C --- I["Evaluation &<br/>Responsible AI"]

    classDef center fill:#162743,stroke:#4285F4,color:#e6edf3,stroke-width:3px;
    classDef blue fill:#162743,stroke:#4285F4,color:#e6edf3;
    classDef green fill:#123324,stroke:#34A853,color:#e6edf3;
    classDef yellow fill:#392e13,stroke:#FBBC04,color:#e6edf3;
    classDef red fill:#3b2020,stroke:#EA4335,color:#e6edf3;
    class C center;
    class A,B blue;
    class D,E green;
    class F,G yellow;
    class H,I red;
```

---

## 📊 Concept Coverage Matrix

Some ideas are central to one phase and revisited in later phases. The matrix is a curriculum map, not a performance score.

| Concept | 01–04 | 05–08 | 09–12 | 13–15 | 16 |
|---|:---:|:---:|:---:|:---:|:---:|
| Agents, search, and constraints | ● | ◐ | — | ◐ | ◐ |
| Logic, uncertainty, and decisions | ◐ | ● | — | ◐ | ◐ |
| Machine learning and neural models | — | ◐ | ● | ◐ | ◐ |
| Language, retrieval, and tool use | — | — | ◐ | ● | ◐ |
| Baselines, testing, and error analysis | ◐ | ◐ | ● | ● | ● |
| Responsible and reproducible AI | ◐ | ◐ | ◐ | ● | ● |

**●** Primary focus &nbsp;&nbsp; **◐** Connected or revisited &nbsp;&nbsp; **—** Not a primary focus

---

## ⚙️ Technology Ecosystem

The core notebooks are designed around a small local Python stack. No GPU, cloud account, or paid model API is needed for the required exercises.

```mermaid
flowchart LR
    J["JupyterLab<br/>Interactive notebooks"] --> P["Python 3.11+"]
    P --> N["NumPy<br/>Arrays & numerical work"]
    P --> SK["scikit-learn<br/>Classical ML & evaluation"]
    P --> M["Matplotlib<br/>Plots & inspection"]

    classDef primary fill:#162743,stroke:#4285F4,color:#e6edf3,stroke-width:2px;
    classDef green fill:#123324,stroke:#34A853,color:#e6edf3,stroke-width:2px;
    classDef yellow fill:#392e13,stroke:#FBBC04,color:#e6edf3,stroke-width:2px;
    class J,P primary;
    class N,SK green;
    class M yellow;
```

### Core Stack

| Layer | Technology | Purpose |
|---|---|---|
| **Language** | Python 3.11+ | Algorithms, experiments, and exercises |
| **Notebook environment** | JupyterLab | Interactive learning |
| **Numerical computing** | NumPy | Arrays and calculations |
| **Machine learning** | scikit-learn | Models, data preparation, and evaluation |
| **Visualization** | Matplotlib | Inspecting data and results |
| **Course distribution** | GitHub | One published session at a time |

---

## 🚀 Getting Started

### Prerequisites

- Python 3.11 or later
- Familiarity with basic Python functions, loops, and lists
- Introductory algebra and probability
- JupyterLab or VS Code with the Jupyter extension

### Installation

Clone the student-facing repository:

```bash
git clone https://github.com/MohammadAsadolahi/Artificial-Intelligence-Course-Fall-2026.git
cd Artificial-Intelligence-Course-Fall-2026
```

When the first notebook becomes available, prepare a local environment:

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
python -m pip install jupyterlab numpy scikit-learn matplotlib
jupyter lab
```

### Running the Notebooks

1. Open this repository after your week's session has been released.
2. Download the published notebook or pull the latest changes with `git pull`.
3. Open the notebook in JupyterLab or VS Code.
4. Run the cells in order, make a prediction, and change one assumption to see what happens.

> **Now available:** Session 01 ([English](session_01_ai_agents.ipynb) · [Persian](persian_notebooks/session_01_ai_agents.ipynb)), Session 02 ([English](session_02_graph_search.ipynb) · [Persian](persian_notebooks/session_02_graph_search.ipynb)), Session 03 ([English](session_03_constraints.ipynb) · [Persian](persian_notebooks/session_03_constraints.ipynb)), Session 04 ([English](session_04_adversarial_search.ipynb) · [Persian](persian_notebooks/session_04_adversarial_search.ipynb)), Session 05 ([English](session_05_logic.ipynb) · [Persian](persian_notebooks/session_05_logic.ipynb)), Session 06 ([English](session_06_bayesian_reasoning.ipynb) · [Persian](persian_notebooks/session_06_bayesian_reasoning.ipynb)), Session 07 ([English](session_07_mdps.ipynb) · [Persian](persian_notebooks/session_07_mdps.ipynb)), Session 08 ([English](session_08_q_learning.ipynb) · [Persian](persian_notebooks/session_08_q_learning.ipynb)), Session 09 ([English](session_09_supervised_ml.ipynb) · [Persian](persian_notebooks/session_09_supervised_ml.ipynb)), Session 10 ([English](session_10_model_evaluation.ipynb) · [Persian](persian_notebooks/session_10_model_evaluation.ipynb)), Session 11 ([English](session_11_unsupervised.ipynb) · [Persian](persian_notebooks/session_11_unsupervised.ipynb)), Session 12 ([English](session_12_neural_networks.ipynb) · [Persian](persian_notebooks/session_12_neural_networks.ipynb)), Session 13 ([English](session_13_nlp_transformers.ipynb) · [Persian](persian_notebooks/session_13_nlp_transformers.ipynb)), Session 14 ([English](session_14_retrieval_agents.ipynb) · [Persian](persian_notebooks/session_14_retrieval_agents.ipynb)), Session 15 ([English](session_15_responsible_ai.ipynb) · [Persian](persian_notebooks/session_15_responsible_ai.ipynb)), and Session 16 ([English](session_16_capstone.ipynb) · [Persian](persian_notebooks/session_16_capstone.ipynb)). All course notebooks have been published.

---

## 📂 Repository Structure

The Spring 2026 course used a straightforward, student-friendly layout. This repository follows the same approach: a main README with individual session notebooks released gradually, rather than publishing all future material at once.

**Current public contents:**

```text
.
├── README.md
├── session_01_ai_agents.ipynb
├── session_02_graph_search.ipynb
├── session_03_constraints.ipynb
├── session_04_adversarial_search.ipynb
├── session_05_logic.ipynb
├── session_06_bayesian_reasoning.ipynb
├── session_07_mdps.ipynb
├── session_08_q_learning.ipynb
├── session_09_supervised_ml.ipynb
├── session_10_model_evaluation.ipynb
├── session_11_unsupervised.ipynb
├── session_12_neural_networks.ipynb
├── session_13_nlp_transformers.ipynb
├── session_14_retrieval_agents.ipynb
├── session_15_responsible_ai.ipynb
├── session_16_capstone.ipynb
└── persian_notebooks/
    ├── session_01_ai_agents.ipynb
    ├── session_02_graph_search.ipynb
    ├── session_03_constraints.ipynb
    ├── session_04_adversarial_search.ipynb
    ├── session_05_logic.ipynb
    ├── session_06_bayesian_reasoning.ipynb
    ├── session_07_mdps.ipynb
    ├── session_08_q_learning.ipynb
    ├── session_09_supervised_ml.ipynb
    ├── session_10_model_evaluation.ipynb
    ├── session_11_unsupervised.ipynb
    ├── session_12_neural_networks.ipynb
    ├── session_13_nlp_transformers.ipynb
    ├── session_14_retrieval_agents.ipynb
    ├── session_15_responsible_ai.ipynb
    └── session_16_capstone.ipynb
```

**Release complete:** All planned session notebooks are now published in both English and Persian. The repository contains student notebooks only; lecture PowerPoints remain excluded.

---

## 🎓 Course Summary & Release Board

| Session | Topic | Notebook |
|:---:|---|:---:|
| **01** | Introduction to AI and Intelligent Agents | [English](session_01_ai_agents.ipynb) · [فارسی](persian_notebooks/session_01_ai_agents.ipynb) |
| **02** | Uninformed and Informed Search | [English](session_02_graph_search.ipynb) · [فارسی](persian_notebooks/session_02_graph_search.ipynb) |
| **03** | Constraint Satisfaction Problems | [English](session_03_constraints.ipynb) · [فارسی](persian_notebooks/session_03_constraints.ipynb) |
| **04** | Adversarial Search and Game Playing | [English](session_04_adversarial_search.ipynb) · [فارسی](persian_notebooks/session_04_adversarial_search.ipynb) |
| **05** | Knowledge Representation and Logical Inference | [English](session_05_logic.ipynb) · [فارسی](persian_notebooks/session_05_logic.ipynb) |
| **06** | Probability and Bayesian Reasoning | [English](session_06_bayesian_reasoning.ipynb) · [فارسی](persian_notebooks/session_06_bayesian_reasoning.ipynb) |
| **07** | Decision-Making with MDPs | [English](session_07_mdps.ipynb) · [فارسی](persian_notebooks/session_07_mdps.ipynb) |
| **08** | Reinforcement Learning and Q-Learning | [English](session_08_q_learning.ipynb) · [فارسی](persian_notebooks/session_08_q_learning.ipynb) |
| **09** | Supervised Learning: Regression and Classification | [English](session_09_supervised_ml.ipynb) · [فارسی](persian_notebooks/session_09_supervised_ml.ipynb) |
| **10** | Model Evaluation, Validation and Data Leakage | [English](session_10_model_evaluation.ipynb) · [فارسی](persian_notebooks/session_10_model_evaluation.ipynb) |
| **11** | Unsupervised Learning and Dimensionality Reduction | [English](session_11_unsupervised.ipynb) · [فارسی](persian_notebooks/session_11_unsupervised.ipynb) |
| **12** | Neural Networks and Deep Learning | [English](session_12_neural_networks.ipynb) · [فارسی](persian_notebooks/session_12_neural_networks.ipynb) |
| **13** | NLP, Attention and Transformers | [English](session_13_nlp_transformers.ipynb) · [فارسی](persian_notebooks/session_13_nlp_transformers.ipynb) |
| **14** | Retrieval-Augmented Systems and Tool-Using Agents | [English](session_14_retrieval_agents.ipynb) · [فارسی](persian_notebooks/session_14_retrieval_agents.ipynb) |
| **15** | Responsible AI, Robustness and Evaluation | [English](session_15_responsible_ai.ipynb) · [فارسی](persian_notebooks/session_15_responsible_ai.ipynb) |
| **16** | Capstone: Build, Evaluate and Present an AI System | [English](session_16_capstone.ipynb) · [فارسی](persian_notebooks/session_16_capstone.ipynb) |

All 16 session notebooks are published in both English and Persian.

---

## 🔮 Where to Go Next

This course provides a starting point for deeper work in:

- **Search and Planning** — Efficient algorithms, scheduling, and optimization
- **Probabilistic AI** — Bayesian networks and decision-making under uncertainty
- **Machine Learning** — More advanced modeling and generalization
- **Deep Learning** — Vision, language, and multimodal models
- **Agentic Systems** — Retrieval, tools, planning, and human oversight
- **AI Evaluation** — Reliability, robustness, transparency, and responsible deployment

---

<p align="center">
  <br/>
  <strong>Designed & Taught by Mohammad Asadolahi</strong><br/>
  <em>SARIAU (SRB University) — Fall 2026</em><br/>
</p>
