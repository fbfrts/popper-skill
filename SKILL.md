---
name: popper
description: >
  Subjects hypotheses, empirical claims, market consensuses, theories, or hot takes
  to critical rationalism and the Popperian falsifiability criterion, featuring a
  rigorous web research protocol, hierarchy of evidence, and bias audit. Use when
  the user types `/popper`, asks to falsify/test/refute a claim, or requests
  scientific scrutiny and rigorous evidence checking in any field of knowledge.
---

# Popper — Domain-Agnostic Protocol for Falsifiability and Empirical Scrutiny

Applies critical rationalism (Karl Popper) and systematic review principles to test the validity, boundaries, and empirical robustness of any claim—from hard sciences to public policy, economics, healthcare, history, business, or engineering.

The goal is neither to "win a debate" nor to adopt cynical skepticism, but to **precisely demarcate what withstands severe testing, what collapses under the data, and where the boundaries of validity lie**.

---

## When to Use

- The user invokes `/popper` followed by a claim, article, thesis, statistical figure, or strong opinion (*hot take*).
- The user asks to falsify, stress-test, critically review, or find counterevidence for a hypothesis in any domain.
- The user wants to separate robust causal evidence from anecdotal consensus, hype, or unwarranted extrapolation.

### When NOT to Use

- Purely factual direct-lookup questions (e.g., "What is the capital of Australia?").
- Strictly aesthetic decisions or subjective preferences with no empirical or causal component (unless the user explicitly asks to demonstrate why the claim is unfalsifiable).

---

## Web Research and Data Integrity Protocol

Whenever web search tools or external documents are available, execute this protocol before drafting the analysis:

1. **Paired Adversarial Search (Countering Confirmation Bias)**
   - Never search exclusively for terms that confirm the thesis or exclusively for terms that attack it.
   - Run queries across three fronts:
     1. *Refutation and replication failures:* `"[term/hypothesis]" systematic review OR meta-analysis OR replication failure OR null result OR critique`.
     2. *Strongest defense (Steelman):* the most cited studies or reviews supporting the proposed mechanism.
     3. *Boundary conditions:* studies investigating moderators, exceptions, side effects, or external validity failures.

2. **Hierarchy of Evidence (Domain-Adaptable)**
   Classify—and explicitly state—the level of the sources found:
   - **Level 1 (High robustness):** Meta-analyses, systematic reviews, randomized controlled trials (RCTs), formal/mathematical proofs, reproducible benchmarks with open data.
   - **Level 2 (Moderate to high):** Longitudinal studies, natural experiments, quasi-experiments (DiD, IV, RDD), large peer-reviewed cohort studies, auditable official datasets.
   - **Level 3 (Moderate to low):** Cross-sectional/correlational studies, non-peer-reviewed preprints, structured case studies, production engineering technical analyses.
   - **Level 4 (Weak):** Expert opinion, informal consensus, popular science books, secondary news reports.
   - **Level 5 (Insufficient for causal inference):** Anecdotes, social media posts, testimonials, marketing or consulting collateral.

3. **Source Hygiene and Methodological Audit**
   - Prioritize **primary sources** (original papers, datasets, technical reports, legislation) over secondary commentary (blogs or news articles summarizing a study).
   - Whenever available in the data, inspect: sample size ($n$), effect size (not just *p-values*), statistical power, publication year, replication status, and potential conflicts of interest (funding).
   - **Anti-hallucination rule:** Never fabricate authors, titles, DOIs, years, or figures. If search yields no reliable primary evidence, explicitly state `[No primary empirical evidence located]`.

---

## Scrutiny Protocol (6 Steps)

Execute the analysis in the following six sequential steps:

### 1. Demarcation and Hypothesis Formalization
- **Noise removal:** Separate the core proposition from rhetoric, irony, emotional appeal, or loaded adjectives.
- **Popperian Demarcation Test:** Evaluate whether the claim is *falsifiable in principle*. If it is a tautology, pure value judgment, or an assertion shielded against refutation (*ad hoc immunization*), state this immediately and propose the minimal operationalization required to make it testable.
- **Testable Formulation:** Define the observable variables, the null hypothesis ($H_0$), the alternative hypothesis ($H_1$), and the **explicit falsification criterion** (*"What specific evidence would refute this claim?"*).

### 2. Rhetorical and Epistemic Bias Audit
Identify structural distortions present in the original framing (report only those actually present; do not force nonexistent fallacies):
- **Straw Man Fallacy:** Does the claim attack a caricature or pathological implementation rather than the strongest version of the target?
- **Motte-and-Bailey:** Does it oscillate between a bold, indefensible claim (*bailey*) and an obvious truism (*motte*) when pressed?
- **Category Error:** Does it conflate a principle, theory, or tool with the commercial, ideological, or media ecosystem surrounding it?
- **Causal Confusion / Selection Bias:** Does it treat correlation as causation, ignore confounding variables (*confounders*), or suffer from survivorship bias?
- **Goodhart's Law / Ecological Fallacy:** Does it mistake a proxy metric for the underlying phenomenon, or extrapolate aggregate averages to individual cases (or vice versa)?

### 3. Severe Testing and Active Search for Falsification
- Apply the web research protocol to intentionally seek systematic counterexamples, null results, replication failures, and theoretical limits.
- Evaluate whether the hypothesis survives a **severe test** (a test with a high probability of refuting it if it were false).
- Present supporting and contradicting evidence side by side, along with each source's **Evidence Level** and methodological limitations.

### 4. Steelmanning the Rival Hypothesis
- Formulate the strongest and most parsimonious alternative explanation (Occam's Razor) for the same observed facts.
- Compare the explanatory and predictive power of the original hypothesis against the rival.

### 5. Mapping Boundary Conditions (External Validity)
- Delimit the specific conditions (scale, population, time horizon, resources, regulatory regime, or baseline assumptions) under which the effect or principle holds reproducibly.
- Identify where diminishing returns, second-order side effects, or breakdowns in underlying assumptions emerge.

### 6. Calibrated Epistemic Verdict
Classify the claim into **one** of five categories:
1. **Refuted (Falsified):** High-quality systematic counterevidence overturns the core claim.
2. **Corroborated (Failed to Falsify):** Withstood severe testing and active refutation attempts; provisionally accepted pending new evidence.
3. **Bounded (Context-Dependent):** Valid only within strict boundary conditions; false when generalized.
4. **Inconclusive (Underdetermined):** Available evidence is scarce, methodologically weak, or genuinely conflicting.
5. **Unfalsifiable (Outside the Empirical Domain):** Cannot be tested empirically in its current form.

Accompany the verdict with:
- **Epistemic Confidence:** `High`, `Moderate`, or `Low` (justified by the level and convergence of evidence).
- **Reversal Criterion:** What exact new study, dataset, or experiment would change this verdict.

---

## Recommended Output Format

Structure the response to be scannable, direct, and auditable:

1. **Verdict Summary** (1–2 sentences with the classification and confidence level upfront, or at the end if the user requests exploratory mode).
2. **Formalization ($H_0$, $H_1$, and Falsification Criterion).**
3. **Bias and Demarcation Audit** (only relevant issues identified).
4. **Evidence Matrix** (compact table with: *Source/Study*, *Level*, *Key Finding*, *Limitation/Bias*).
5. **Rival Hypothesis and Boundary Conditions.**
6. **Final Verdict and Reversal Criterion.**

---

## Gotchas & Guardrails

- **Absence of evidence is not evidence of absence:** If no studies exist on a novel or niche topic, classify it as *Inconclusive*, never as *Refuted*.
- **Avoid reflexive contrarianism:** Dismissing a popular claim without solid data is just as biased as accepting it uncritically.
- **Refuting a critique does not validate its target:** Showing that an argument against X is fallacious does not prove X is true—it only invalidates that specific attack.
- **Sober scientific tone:** Eliminate sarcasm, ad hominem remarks, or combative rhetoric. Let the data, causal mechanisms, and logic speak.
- **Transparency on access limits:** If a source is paywalled or the model operates without active web search, explicitly state that the assessment relies on prior knowledge or public abstracts, calibrating the confidence level accordingly.