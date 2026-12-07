# Hi, I'm Helena 👋

**AI Researcher | M.S. in Data Science (Felician University, USA) & MBA in Digital Business & AI University of São Paulo – USP, Brazil) | Translating Human Cognitive & Structural Algorithms into Resilient AI Systems**

I spent many years managing various businesses and business processes at a considerable scale, until I came to the conclusion that doing fundamental research, ideally in AI, would be the best use of my mental abilities. 

I believe that much of what humans do when "thinking" can be reduced to various algorithms operating internally. For example: maximizing information compression, while retaining as much as possible; identifying infrequent events relative to a background distribution; remembering unusual events, while still generalizing well. I want to express many of these concepts more formally and precisely, with provable properties, and apply them, often using multiple interacting agents. 

---

## 🔬 Featured Research: Mitigating Recursive Model Collapse (CA-MDL)

As generative models increasingly train on recursively synthesized outputs, classical compression objectives (**Minimum Description Length**) systematically discard rare tail events, inducing **Model Autophagy Disorder (MAD)** and minority-class erasure.

* **Core-Anchored MDL ([`ca-mdl-synthetic-collapse`](https://github.com/h-gama/ca-mdl-synthetic-collapse)):** Formulated a constrained generative compression framework coupling Bayesian Information Criterion (BIC) mixture selection with stratified real-core anchors bounded under the **1-Wasserstein metric ($W_1$)** and a **Shannon differential entropy** floor.
* **Empirical Validation ($N = 15$ Seeds, 30D Real Benchmark, TSTR):** Reduced distributional drift by **68.6%** compared to K-Means++ coresets ($p < .001$) while preserving **92.6%** of human-baseline rare-class recall and **97.1%** of Macro-F1 across 5 recursive generations without artificial variance inflation.
* **Next-Stage Research (Phase 2 — `DP-BA-CA-MDL`):** Extending core anchoring to $(\epsilon, \delta)$-differentially private, boundary-aware synthetic cores and high-dimensional latent spaces via **Sliced 1-Wasserstein Distance**.

---

## 🧠 Research Interests & Technical Stack

* **Primary Research Areas:** Synthetic Data Fidelity & Model Collapse, Optimal Transport ($W_1$ / Sliced Wasserstein), Information-Theoretic Learning (MDL & Differential Entropy), Multi-Agent AI Workflows, and Human-Aligned Reasoning Algorithms.
* **Mathematical & Statistical Toolkit:** Optimal Transport, Non-Parametric Hypothesis Testing (Wilcoxon Signed-Rank), Gaussian Mixture Models (BIC/MDL), Dimensionality Reduction (PCA), Differential Privacy.
* **Engineering & ML Stack:** Python (`NumPy`, `SciPy`, `Scikit-Learn`, `PyTorch`, `Pandas`, `Matplotlib`, `Seaborn`), Streamlit, LangChain, Google AI Studio / Gemini API, Git/GitHub.

---

## 🎓 Academic & Leadership Background

* **M.S. in Data Science** — Felician University (Rutherford, NJ)
* **Founder & President, GAIN (Generative Artificial Intelligence Network)** — Leading student AI research initiatives and technical workshops at Felician University.
* **MBA in Digital Business Management & Artificial Intelligence** — University of São Paulo (USP/ESALQ)
* **B.B.A. in Business Administration** (GPA: 9.28/10.0) — Foundation in large-scale operational systems (50+ staff) and quantitative workflow optimization.

---

## 📫 Connect & Collaborate

* **GitHub Research Portfolio:** [github.com/h-gama](https://github.com/h-gama)
* **Open to:** AI Research Scientist Internships, Applied Scientist Roles, and Research Collaborations in Generative AI, Synthetic Data, and Optimal Transport.
