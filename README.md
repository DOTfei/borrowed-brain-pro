<a href="https://DOTfei.github.io/borrowed-brain-pro/"><img src=".github/assets/banner.svg" alt="borrowed-brain-pro" width="100%"></a>

<p align="center">
  <a href="README.md"><b>English</b></a> | <a href="README.zh-CN.md"><b>简体中文</b></a>
</p>

<p align="center">
  <a href="https://DOTfei.github.io/borrowed-brain-pro/"><img src="https://img.shields.io/badge/Website-Guide-success" alt="Website guide"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License"></a>
  <a href="audits/INDEX.md"><img src="https://img.shields.io/badge/Failure%20Audits-Empirical-red.svg" alt="Audits"></a>
  <a href="SKILL.md"><img src="https://img.shields.io/badge/Skill-v1.0.0-6b4fbb" alt="Skill Version"></a>
  <a href="https://github.com/DOTfei/borrowed-brain-pro/actions"><img src="https://img.shields.io/github/actions/workflow/status/DOTfei/borrowed-brain-pro/build-bundle.yml?branch=main&label=CI" alt="Build Status"></a>
  <a href="https://github.com/DOTfei/borrowed-brain-pro/stargazers"><img src="https://img.shields.io/github/stars/DOTfei/borrowed-brain-pro?style=social" alt="Stars"></a>
</p>

> **Borrow the thinking, not the personality.**
>
> Borrowed Brain Pro is a **Decision Intelligence System** that turns a real decision into an evidence ledger, a falsifiable test, and a reviewable Decision Contract.
>
> It is **NOT** celebrity roleplay, conversational impersonation, or motivational quote spam. Historical people are only sources for thinking lenses — **the decision and its outcome are the product**.

---

## ⚡ The Core Difference

| Before you commit | What to record |
| --- | --- |
| What do you know? | Separate evidence from assumptions. |
| What could change your mind? | Define a signal and a stop condition. |
| When will you check? | Set a review date and compare the result with your original prediction. |

[Four historical retrospectives](evals/) show how to question an analogy using documented events. Their outcomes were known in advance.

---

## Compare a reference with your project

Borrowed Brain Pro runs inside your AI assistant. Load the [skill or bundle](#install), then try this with two public README links or authorized excerpts.

> A is [reference]. B is [my project]. Can a first-time user find the install instructions? I can only change B's README. Show evidence from both, what to keep, and one change I can test.

You can use the current workspace as B if your assistant can read it. [See a complete comparison](examples/project-comparison.md).

## Try a product teardown

With the skill or bundle loaded, ask in plain language.

> Study the worked example in this README. Could showing the output before installation help a new builder start? Give me evidence, a competing explanation and one test.

Include the README excerpt if your assistant cannot open it. Use public documentation or redacted material you can share. The workflow covers visible product choices and excludes private internals, hidden prompts and access bypasses. [See a worked teardown](examples/product-teardown.md).

## 🔬 Worked Decision Example

> **Status: Illustrative.** This example demonstrates the format. It is not a user success story, product telemetry, or proof that the recommendation was correct.

### 📥 Real Dilemma Input
> *"I've spent 2 months building my AI app. Should I spend another month perfecting the custom UI and automated agent workflows, or make it completely free for 3 months to attract 10,000 users?"*

### 📤 Borrowed Brain Pro Decision Debrief

```text
1. 🔍 Unstated Assumptions
• Assumption A: You assume users bounce because UI lacks polish, but you haven't validated core retention value.
• Assumption B: You assume free users will later convert, but you have no evidence from your target users.

2. ⚠️ Primary Risk Pattern
• Over-Engineering + Premature Scale Trap (Optimizing secondary aesthetics before proving willingness-to-pay).

3. 🏛️ Historical Failure Mirror
• Case: Steve Jobs & NeXT Computer (1988) — audits/jobs-next.md
  Jobs engineered custom magnesium cubes and automated robotic factories before checking university budgets.
  Rule: Technical elegance cannot overcome a fundamental misalignment with customer economic reality.

4. 🧪 Diagnostic Questions & Smallest Useful Test
• Question 1: If 5 users won't pay $10 today for the raw version, why would 10,000 free users pay later?
• Smallest Useful Test: Put up a payment link/stripe checkout for 5 real target users today before writing another line of UI code.
```

---

## ✅ How We Prove Value

The repository can prove the process immediately. It cannot honestly claim better decisions for everyone until real users complete the loop.

1. Start with a real decision and create a Decision Contract.
2. Separate observed facts, reported claims, inferences, and unknowns.
3. Record the critical assumption and the evidence that would change the decision.
4. Run the Smallest Useful Test and keep the original prediction unchanged.
5. Return on the review date and mark assumptions Confirmed, Disproved, or Still Unknown.
6. Publish an anonymized case only with its status: Illustrative, Observed, or Outcome-proven.

Use the decision template at templates/decision-log-template.md, the review template at templates/decision-review-template.md, and the case study template at examples/case-study-template.md. The validation plan at docs/validation-plan.md explains how to collect real user evidence without overstating it. The worked builder case at examples/real-decisions/indie-ai-writing-assistant-case.md is currently Illustrative and explicitly lists what it does not prove.

What the repository currently demonstrates:

- A portable decision-analysis protocol for major AI tools.
- Sourced profiles, lenses, failure audits, packs, and decision trees.
- A repeatable record-and-review workflow.

What remains to be validated:

- Whether independent builders return for a review.
- Whether the Smallest Useful Test changes their next action.
- Whether reviewed decisions produce better measurable outcomes than the user’s normal process.

<a id="install"></a>

## 🚀 Quickstart

Choose the integration that matches your AI tool:

```bash
# Claude Code
git clone https://github.com/DOTfei/borrowed-brain-pro.git ~/.claude/skills/borrowed-brain-pro

# Codex
git clone https://github.com/DOTfei/borrowed-brain-pro.git ~/.codex/skills/borrowed-brain-pro
```

| Runtime | Integration Method |
| :--- | :--- |
| **ChatGPT / Claude.ai** | Paste [`borrowed-brain-bundle.md`](borrowed-brain-bundle.md) into System Instructions |
| **Cursor / Windsurf** | Add the bundle to project rules or agent skills |
| **Claude Code** | Clone into `~/.claude/skills/` |
| **Codex** | Clone into `~/.codex/skills/` |
| **Local LLM / Ollama** | Use [`borrowed-brain-bundle.md`](borrowed-brain-bundle.md) in Modelfile |

---

## 🛠️ How the Decision Engine Works

```mermaid
flowchart TD
    Dilemma(["Your Real Decision / Dilemma"]):::start --> Engine{"Decision Engine"}:::decision

    Engine --> S1["1. Evidence Ledger<br/>Facts · claims · inferences · unknowns"]:::action
    Engine --> S2["2. Lens Comparison<br/>Compare frameworks and name disagreement"]:::action
    Engine --> S3["3. Failure Boundary<br/>Use a documented case without claiming identity"]:::warning
    Engine --> S4["4. Test + Review<br/>Commit a signal, date, and outcome check"]:::success

    classDef start fill:#2563eb,stroke:#1d4ed8,color:#ffffff,font-weight:bold
    classDef decision fill:#f59e0b,stroke:#b45309,color:#ffffff,font-weight:bold
    classDef action fill:#64748b,stroke:#475569,color:#ffffff,font-weight:bold
    classDef warning fill:#ea580c,stroke:#c2410c,color:#ffffff,font-weight:bold
    classDef success fill:#16a34a,stroke:#15803d,color:#ffffff,font-weight:bold
```

---

## 📚 Empirical Failure Library (audits/)

Decision analyses can draw on these documented historical post-mortems. They are research references, not proof that a user’s situation will end the same way:

- **[Jobs & NeXT Computer](audits/jobs-next.md)**: Over-engineering before verifying willingness-to-pay.
- **[Munger & Alibaba](audits/munger-alibaba.md)**: Cheapness trap & moat erosion from distribution shifts.
- **[Hastings & Qwikster](audits/hastings-qwikster.md)**: Executive echo chambers & abrupt customer friction.
- **[Musk & Model 3 Hell](audits/musk-model3-automation.md)**: Automating steps that should have been deleted.

Explore the complete index: [Failure Audits Index](audits/INDEX.md).

---

## 🏛️ Decision Lenses Catalog (lenses/)

Not sure where to start? Use the [Lens Selection Guide](decision-trees/lens-selection-guide.md). Builders can start with the [Builder Decision Pack](packs/builder-decision-pack.md), save the result with the [Decision Contract](templates/decision-log-template.md), and compare it with the [worked case](examples/real-decisions/indie-ai-writing-assistant-case.md).

- **Steve Jobs**: [Product Simplification Lens](lenses/steve-jobs-product-simplification.md) (Subtraction, UX focus, saying No)
- **Charlie Munger**: [Inversion & Cognitive Risk Lens](lenses/charlie-munger-inversion-and-mental-models.md) (Invert, eliminate failure modes)
- **Paul Graham**: [MVP & User Validation Lens](lenses/paul-graham-mvp-and-user-validation.md) (Do things that don't scale, talk to users)
- **Warren Buffett**: [Capital Allocation Lens](lenses/warren-buffett-capital-allocation.md) (Moat durability, margin of safety)
- **Reed Hastings**: [Fast Feedback & Candor Lens](lenses/reed-hastings-culture-and-fast-feedback.md) (Farming dissent, rapid iteration)
- **Sam Altman**: [Scale & Momentum Lens](lenses/sam-altman-scale-and-momentum.md) (Compound growth, execution velocity)

---

## Contributing

Add new audited failure post-mortems, refine thinking lenses, or contribute a real anonymized case:

1. For a case, include the pre-decision evidence ledger, test thresholds, review result, alternative explanations, and limitations. Mark it Illustrative, Observed, or Outcome-proven.
2. For research material, cite sources and state where the lens may break down.
3. Run the repository checks before opening a pull request.

For research material, the basic path is:
1. Follow [Failure Audits Guide](audits/INDEX.md).
2. Run the bundle compiler: python scripts/build_bundle.py.
3. Submit a Pull Request describing what was actually tested and what remains unknown.

---

<p align="center"><i>MIT License · <a href="https://github.com/DOTfei">DOTfei</a></i></p>
