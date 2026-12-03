# Popper

[![Agent Skills](https://img.shields.io/badge/Agent_Skills-Compatible-blue.svg)](https://agentskills.io)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Domain](https://img.shields.io/badge/Domain-Agnostic-purple.svg)](#examples-across-domains)

**A domain-agnostic Agent Skill for Popperian falsifiability, adversarial web research, and calibrated empirical scrutiny.**

Default LLMs are optimized to be agreeable—often reinforcing confirmation bias, citing secondary blog posts as settled science, or accepting poorly framed claims at face value. **Popper** equips any AI agent or research assistant with Karl Popper's critical rationalism and systematic review discipline, turning it into a rigorous, non-cynical research peer across any discipline.

---

## Why Popper?

* **Demarcation first:** Checks whether a claim is actually falsifiable before debating it—exposing tautologies, pure value judgments, and *ad hoc* immunization.
* **Adversarial web search:** Forces paired search queries across three fronts—refutations/replication failures, strongest defense (*steelman*), and boundary conditions—countering confirmation bias at retrieval time.
* **Explicit evidence hierarchy:** Prevents anecdotes, marketing copy, and opinion pieces from carrying the same weight as meta-analyses, RCTs, quasi-experiments, or reproducible benchmarks.
* **Calibrated epistemic verdicts:** Replaces binary "true/false" hot takes with five well-defined states, explicit confidence levels, and a concrete **Reversal Criterion** stating what new evidence would change the conclusion.
* **Anti-hallucination guardrails:** Strictly prohibits fabricated citations, DOIs, or statistics, requiring explicit disclosure when primary empirical evidence is unavailable or paywalled.

---

## How the Protocol Works

Popper runs every claim through a 6-step sequential workflow:

1. **Demarcation & Formalization:** Strips rhetoric, tests falsifiability, defines $H_0$, $H_1$, and the falsification criterion.
2. **Rhetorical & Epistemic Bias Audit:** Flags structural distortions actually present (Straw Man, Motte-and-Bailey, Category Error, Selection Bias, Goodhart's Law, Ecological Fallacy).
3. **Severe Testing & Active Falsification:** Runs paired adversarial searches and compiles a source-audited Evidence Matrix.
4. **Steelmanning the Rival Hypothesis:** Articulates the strongest, most parsimonious alternative explanation (Occam's Razor).
5. **Boundary Conditions (External Validity):** Maps where the effect holds reproducibly and where diminishing returns or assumption failures begin.
6. **Calibrated Epistemic Verdict:** Issues one of five epistemic verdicts with confidence calibration and a reversal criterion.

### The Five Epistemic Verdicts

| Verdict | Meaning |
| :--- | :--- |
| **Refuted (Falsified)** | High-quality systematic counterevidence overturns the core claim. |
| **Corroborated (Failed to Falsify)** | Withstood severe testing and active refutation attempts; provisionally accepted. |
| **Bounded (Context-Dependent)** | Holds within strict boundary conditions; false when generalized. |
| **Inconclusive (Underdetermined)** | Evidence is scarce, methodologically weak, or genuinely conflicting. |
| **Unfalsifiable** | Outside the empirical domain as currently phrased; requires operationalization. |

---

## Repository Structure

```text
popper/
├── SKILL.md                      # Core skill definition (Agent Skills standard)
├── README.md                     # Documentation and cross-domain examples
├── LICENSE                       # MIT License
└── references/                   # Optional domain-specific extensions
    └── evidence-scales.md        # Specialized hierarchies (e.g., GRADE, econometrics)
```

---

## Installation

Popper follows the open **Agent Skills (`SKILL.md`)** specification and works across modern CLI agents, IDE assistants, and web chats.

### Option 1: Universal Agent Skills CLI

```bash
npx skills add <your-username>/popper
```

### Option 2: Manual Installation (CLI & IDE Agents)

Clone the repository into your agent's skills directory:

```bash
# Generic cross-agent path
git clone [https://github.com/](https://github.com/)<your-username>/popper.git ~/.agents/skills/popper

# Claude Code
git clone [https://github.com/](https://github.com/)<your-username>/popper.git ~/.claude/skills/popper

# Gemini CLI / Antigravity
git clone [https://github.com/](https://github.com/)<your-username>/popper.git ~/.gemini/skills/popper

# OpenAI Codex CLI
git clone [https://github.com/](https://github.com/)<your-username>/popper.git ~/.codex/skills/popper

# OpenCode
git clone [https://github.com/](https://github.com/)<your-username>/popper.git ~/.config/opencode/skills/popper
```

For **project-scoped** usage, place `SKILL.md` inside `.agents/skills/popper/SKILL.md` (or your tool's local `.claude/skills/` / `.gemini/skills/` directory) at the root of your repository.

### Option 3: Web Interfaces (Gemini Gems, Custom GPTs, Claude Projects)

Copy the full contents of [`SKILL.md`](SKILL.md) (excluding the YAML frontmatter if your platform does not parse it) directly into your custom instructions or project knowledge base.

---

## Usage

Invoke the skill explicitly with `/popper` or naturally in conversation:

```text
/popper "Intermittent fasting burns more fat than standard calorie restriction even when total calories are identical."
```

```text
/popper Evaluate the core empirical claims in this attached PDF and audit the methodology.
```

```text
Use the Popper protocol in exploratory mode (verdict at the end) to stress-test the hypothesis that remote work permanently lowers innovation in R&D teams.
```

> **Tip:** Popper performs best when your agent has **web search** enabled so it can execute the Paired Adversarial Search protocol against primary literature. When offline, Popper automatically discloses the limitation and lowers its confidence calibration accordingly.

---

## Examples Across Domains

Below are condensed outputs illustrating how the exact same `SKILL.md` adapts to **Medicine & Nutrition**, **Economics & Public Policy**, and **Software Engineering**.

---

### Example 1: Medicine & Nutrition

**Prompt:**
> `/popper "Intermittent fasting is biologically superior to continuous calorie restriction for fat loss and metabolic health."`

**Popper Output (Condensed):**

* **Verdict Summary:** **Refuted** (regarding intrinsic metabolic superiority under matched calories) / **Bounded** (as a practical adherence tool). **Epistemic Confidence:** High.
* **Formalization:**
  * **$H_0$:** Under isocaloric intake and matched protein, intermittent fasting (IF) produces no statistically or clinically superior fat loss or cardiometabolic improvement compared to continuous energy restriction (CER).
  * **$H_1$:** IF produces superior fat loss and metabolic markers independent of total caloric deficit.
  * **Falsification Criterion:** Multiple well-powered RCTs and meta-analyses showing equivalent fat loss and metabolic outcomes when total energy intake is controlled.
* **Bias & Demarcation Audit:**
  * *Causal Confusion:* Popular claims conflate the *caloric deficit induced by time restriction* with a unique metabolic advantage of fasting windows.
  * *Category Error:* Conflates mechanistic animal models (rodent autophagy studies) with long-term human clinical endpoints.
* **Evidence Matrix:**

| Source / Evidence Type | Level | Key Finding | Limitation / Bias |
| :--- | :---: | :--- | :--- |
| Randomized Controlled Trials (isocaloric IF vs. CER, 6–12 months) | Level 1 | No clinically meaningful difference in weight loss, fat mass, or insulin sensitivity when calories are matched. | High dropout rates in strict fasting arms; self-reported dietary adherence outside metabolic wards. |
| Systematic Reviews & Meta-Analyses of Time-Restricted Eating (TRE) | Level 1 | Modest weight loss (~3–5%) largely attributable to spontaneous reduction in daily caloric intake. | Heterogeneity in fasting protocols (16:8, alternate-day, 5:2). |
| Preclinical Rodent Fasting Studies | Level 3 (for humans) | Significant longevity and autophagy signaling changes during prolonged fasts. | Poor direct translation of murine metabolic rates to human 16-hour fasts. |

* **Rival Hypothesis & Boundary Conditions:**
  * *Rival Hypothesis:* IF works primarily as a **behavioral adherence heuristic**—simplifying decision-making and reducing evening snacking—rather than altering thermodynamic energy balance.
  * *Boundary Conditions:* Effective for individuals who prefer larger, less frequent meals without compensatory bingeing; contraindicated or suboptimal for populations requiring frequent protein distribution, pregnant individuals, or those with a history of disordered eating.
* **Final Verdict & Reversal Criterion:** **Refuted** on intrinsic isocaloric superiority (**Confidence: High**). *Reversal Criterion:* Large-scale, tightly controlled human metabolic-ward RCTs demonstrating clinically meaningful fat-loss or cardiometabolic advantages of IF over calorie- and protein-matched CER.

---

### Example 2: Economics & Public Policy

**Prompt:**
> `/popper "Raising the minimum wage inevitably causes large-scale unemployment among low-skilled workers."`

**Popper Output (Condensed):**

* **Verdict Summary:** **Bounded (Context-Dependent).** **Epistemic Confidence:** Moderate-to-High.
* **Formalization:**
  * **$H_0$:** Moderate statutory minimum wage increases produce employment elasticities near zero (no large-scale disemployment).
  * **$H_1$:** Any binding minimum wage increase causes large-scale job losses among low-wage workers.
  * **Falsification Criterion:** Robust quasi-experimental evidence showing statistically negligible employment declines following binding minimum wage increases across multiple jurisdictions.
* **Bias & Demarcation Audit:**
  * *Motte-and-Bailey:* Shifts between the textbook competitive-market claim ("all increases destroy jobs at scale") and the truism ("an arbitrarily extreme wage floor would cause unemployment").
  * *Ecological Fallacy:* Extrapolating local high-elasticity subsectors (e.g., thin-margin tradable goods) to the entire low-wage labor market.
* **Evidence Matrix:**

| Source / Evidence Type | Level | Key Finding | Limitation / Bias |
| :--- | :---: | :--- | :--- |
| Meta-analyses of Natural Experiments (Difference-in-Differences, border county pairs) | Level 1–2 | Own-wage employment elasticities for moderate increases cluster close to zero, with significant wage gains for low earners. | Sensitive to control-group selection and regional economic trends; weaker evidence for very large hikes. |
| Studies on Steep Minimum Wage Thresholds (high wage-to-median ratios) | Level 2 | Measurable hours reductions, slower hiring, or automation substitution appear when floors exceed ~55–60% of local median wages. | Fewer real-world observations at extreme ratios; long-run capital substitution lags short-run measures. |
| Purely Competitive Labor Market Models (Theoretical) | Level 4 (empirical) | Predicts unambiguous disemployment under perfect competition. | Assumes zero employer market power (ignores labor market monopsony and search frictions). |

* **Rival Hypothesis & Boundary Conditions:**
  * *Rival Hypothesis:* Low-wage labor markets frequently exhibit **monopsonistic competition and search frictions**, allowing firms to absorb moderate wage increases via reduced turnover, minor price pass-through, or profit compression rather than layoffs.
  * *Boundary Conditions:* Disemployment remains small for moderate hikes below ~50–55% of the local median wage in non-tradable service sectors; job losses and hours cuts intensify when hikes are abrupt, high relative to local productivity, or hit tradable industries unable to pass costs to consumers.
* **Final Verdict & Reversal Criterion:** **Bounded** (**Confidence: Moderate-to-High**). *Reversal Criterion:* Multi-country longitudinal quasi-experiments showing large, consistent disemployment effects even for modest increases (below 45% of local median wage) after controlling for regional shocks.

---

### Example 3: Software Engineering

**Prompt:**
> `/popper "Microservices architecture always improves engineering velocity and system reliability compared to monoliths."`

**Popper Output (Condensed):**

* **Verdict Summary:** **Refuted** (as a universal claim) / **Bounded** (valid only above specific organizational and scaling thresholds). **Epistemic Confidence:** High.
* **Formalization:**
  * **$H_0$:** Migrating from a monolith to microservices does not universally increase deployment velocity or reliability, and degrades both below specific organizational scale thresholds.
  * **$H_1$:** Microservices strictly dominate monoliths on velocity and reliability across team sizes and domains.
  * **Falsification Criterion:** Systematic industry telemetry and documented engineering postmortems showing reduced velocity, higher latency, or increased incident complexity after premature microservice adoption.
* **Bias & Demarcation Audit:**
  * *Straw Man:* Compares idealized, well-governed microservices against an unmodularized "big ball of mud" monolith rather than a well-structured modular monolith.
  * *Category Error:* Conflates architectural decoupling (code boundaries) with physical network distribution (separate deployable services).
  * *Survivorship Bias:* Generalizes architectures built for hyperscalers (thousands of engineers) to small or mid-sized product teams.
* **Evidence Matrix:**

| Source / Evidence Type | Level | Key Finding | Limitation / Bias |
| :--- | :---: | :--- | :--- |
| Empirical Software Engineering & DORA Telemetry Studies | Level 2 | High delivery performance correlates with *loosely coupled architecture and independent testability*, not strictly with microservices. | Self-reported survey data; correlation between team maturity and tooling investment. |
| Production Engineering Case Studies (e.g., monolith consolidations at scale) | Level 3 | Consolidating overly granular services reduced infrastructure cost, tail latency, and cross-service coordination overhead. | Context-specific architectures; publication bias toward dramatic migrations. |
| Distributed Systems Theory (CAP, partial failure, network fallacies) | Level 1 (formal) | Replacing in-process calls with RPCs strictly introduces network latency, serialization cost, and distributed failure modes. | Establishes inherent cost floor, not organizational trade-off ceilings. |

* **Rival Hypothesis & Boundary Conditions:**
  * *Rival Hypothesis:* Microservices are primarily an **organizational scaling pattern** (Conway's Law) designed to reduce cross-team deployment contention—not a universal performance or reliability upgrade.
  * *Boundary Conditions:* Positive ROI emerges when multiple autonomous teams experience deployment bottlenecks, domains require genuinely distinct scaling or compliance profiles, and dedicated platform/observability infrastructure already exists. Below ~20–30 engineers or in unstable domains, a **modular monolith** typically achieves higher velocity and simpler reliability.
* **Final Verdict & Reversal Criterion:** **Refuted** as a universal rule; **Bounded** to high-scale, multi-team organizational contexts (**Confidence: High**). *Reversal Criterion:* Controlled longitudinal benchmarks across small teams (<15 engineers) showing net reductions in incident MTTR, infrastructure cost, and feature lead time under microservices versus modular monoliths.

---

## Extending Popper

You can tailor Popper to specialized research fields without modifying the core protocol by adding reference guides under `references/`:

* **Biomedical & Clinical Research:** Map Level 1–5 evidence to the **GRADE** framework and Cochrane Risk of Bias tools.
* **Economics & Social Sciences:** Add checklists for causal identification (instrumental variables, regression discontinuity, synthetic controls) and p-hacking diagnostics.
* **Engineering & ML:** Add reproducibility checklists (hardware normalization, statistical significance across random seeds, data leakage audits).

---

## Contributing

Contributions are welcome! To keep Popper strictly **domain-agnostic** and lightweight:

1. Avoid baking single-industry jargon into `SKILL.md`; place discipline-specific scales inside `references/`.
2. Submit pull requests with real-world test cases demonstrating improved bias detection, better search queries, or tighter token efficiency.
3. Keep instructions clear, auditable, and free of ideological framing.

---

## License

Released under the [MIT License](LICENSE).
