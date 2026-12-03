<picture>
  <source media="(prefers-color-scheme: dark)" srcset="profile-dark.webp">
  <source media="(prefers-color-scheme: light)" srcset="profile-light.webp">
  <img alt="Bianca Pavel · Data engineering and software design" src="profile-light.webp" width="100%">
</picture>

I work in **Data & Analytics at Novo Nordisk** and am pursuing an **MSc in Software Design at the IT University of Copenhagen**. I bring a biotechnology background to data engineering, with a focus on reliable pipelines, reproducible reporting, and the domain context behind the data.

[Selected work](#selected-work) · [Tools and interests](#tools-and-interests) · [LinkedIn ↗](https://www.linkedin.com/in/biiancaapavel/)

## Selected work

### Buy or Wait? · Financial decision agent

I built a Python agent for **HackerRank Orchestrate 2026** that forecasts 90 days of cash flow and compares payment options against a minimum balance. It combines transaction history, message evidence, and reviewed document extractions to explain when a payment becomes feasible.

[Source code ↗](https://github.com/biancaapavel/hackerrank-orchestrate-september26) · [Benchmark ↗](https://github.com/biancaapavel/hackerrank-orchestrate-september26/blob/main/evaluation/benchmark.md)

<details>
<summary><strong>How the agent works</strong></summary>

1. **Reconcile the inputs.** Join financial records and payment options, use reviewed OCR facts from receipts and pay stubs, and interpret relevant English and Indonesian messages.
2. **Forecast cash flow.** Project supported income and recurring expenses across five currencies, with a balance check at each step.
3. **Compare and validate plans.** Rank feasible options by spending changes, cost, and timing, then independently replay the selected plan.

The default inference run uses the Python standard library and cached image facts. [Read the implementation guide ↗](https://github.com/biancaapavel/hackerrank-orchestrate-september26/blob/main/code/README.md)

</details>

<details>
<summary><strong>What the benchmark showed</strong></summary>

| Exact match on 25 public examples | Result |
| :--- | ---: |
| Recommended payment method | 24/25 |
| Affordability status | 22/25 |
| Safe-to-pay amount | 2/25 |

The public examples informed development. The remaining gap was mainly in estimating the exact amount safe to pay. [See the error analysis ↗](https://github.com/biancaapavel/hackerrank-orchestrate-september26/blob/main/evaluation/improvement_report.md)

</details>

### Maritime emissions and fuel consumption · Reporting automation

I’m working on post-processing and automated reporting for maritime emissions and fuel consumption data. The project connects my interests in data preparation, reproducible workflows, and domain-specific reporting. [Projects on LinkedIn ↗](https://www.linkedin.com/in/biiancaapavel/)

## Tools and interests

- **Software development** · Python, Java, Git, GitHub, Azure DevOps
- **Data engineering** · SQL, Databricks, Microsoft Fabric, lakehouse architectures
- **Analytics and automation** · Power BI, Power Platform, SharePoint, Microsoft 365
- **Areas I’m exploring** · Machine learning, data mining, and collaborative data workflows
