<div align="center">

# 🎯 LLM Benchmarks & Evals Lab

### Measure what your AI can actually do.

A free, hands-on learning portal that explains the difference between **LLM benchmarks** and **evaluations**, then shows you how to build repeatable evals for LLMs, RAG systems and AI agents in Python.

**[🚀 Open the live lab](https://srinipusuluri.github.io/llm_benchmarks_evals_lab/)**

![Live site](https://img.shields.io/badge/live-GitHub%20Pages-00e6bd?style=for-the-badge)
![Python labs](https://img.shields.io/badge/Python-hands--on%20labs-3776AB?style=for-the-badge)
![RAGAS](https://img.shields.io/badge/RAGAS-RAG%20evals-9b86ff?style=for-the-badge)
![DeepEval](https://img.shields.io/badge/DeepEval-LLM--as--a--judge-ffc66d?style=for-the-badge)

<code>LLM Benchmarks</code> · <code>RAG Evaluation</code> · <code>Agent Evaluation</code> · <code>RAGAS</code> · <code>DeepEval</code> · <code>Production Readiness</code>

</div>

---

## 💡 Why this exists

A strong benchmark score does not guarantee reliable enterprise behavior. Benchmarks tell you which models are promising. **Evals** tell you whether *your* application, with *your* data, users and policies, actually works, and keeps working after release.

This lab teaches you to use both: benchmarks to choose candidate models, evals to validate the complete system and monitor it in production.

## ⚖️ Benchmark vs. Eval

| Dimension | Benchmark | Eval |
|-----------|-----------|------|
| **Purpose** | Compare model capabilities | Validate application quality |
| **Dataset** | Standardized and public | Custom, domain-specific, production-like |
| **Scope** | General capability or a defined task | Specific workflow and user outcome |
| **Metrics** | Accuracy, pass rate, benchmark score | Correctness, faithfulness, safety, latency, cost |
| **Cadence** | Periodic model comparisons | Continuous and release-based |
| **Output** | Comparative score | Quality report, failures, release decision |

## 📚 What is inside

| # | Module | What you get |
|---|--------|--------------|
| 00 | **Three visual guides** | Infographics for LLM benchmarks, LLM evals, and benchmarks vs. evals |
| 01 | **The distinction** | When to use a benchmark and when you need an eval |
| 02 | **Benchmark landscape** | MMLU / MMLU-Pro, HumanEval, GSM8K / MATH, TruthfulQA, SWE-bench, Chatbot Arena, GPQA, IFEval, BIG-bench |
| 03 | **Evaluation dimensions** | Answer quality, grounding and retrieval, safety and security, performance, economics, robustness |
| 04 | **Hands-on Python lab** | Copy-ready starters for LLM, RAG, agent and DeepEval evaluation |
| 05 | **Enterprise evaluation lifecycle** | A repeatable loop from business objective to production monitoring |
| 06 | **Evaluation toolkit** | OpenAI Evals, RAGAS, DeepEval, LangSmith, Arize Phoenix, MLflow and the Open LLM Leaderboard |
| 07 | **Enterprise scorecard** | Illustrative release thresholds across LLM, RAG, agent and security tracks |
| 08 | **Knowledge check** | A 4-question interactive quiz |
| 09 | **Capstone** | Build a Customer 360 AI Evaluation Platform |

## 🧪 The hands-on Python lab

Run the examples in Google Colab or VS Code. Add your API key as an environment variable or notebook secret.

```bash
pip install -U openai pandas scikit-learn deepeval ragas
export OPENAI_API_KEY="your-key"
```

| Track | Scenario | What you measure |
|-------|----------|------------------|
| **A · LLM benchmark** | Compare two candidate models on identical questions | Accuracy proxy, latency, token usage, estimated cost |
| **B · RAG evaluation** | Customer 360: why is an account at risk of renewal? | Recall@K, Precision@K, MRR, faithfulness, answer relevancy, context precision and recall |
| **C · Agent evaluation** | A Renewal Risk Agent with mock tools | Task completion, tool selection, argument correctness, step efficiency, safety, retries |
| **D · DeepEval** | LLM-as-a-judge for LLM and RAG outputs | Answer relevance, correctness, faithfulness, tool behavior |

> **Note:** keyword coverage is not correctness. A response can contain the expected words and still be wrong, so pair automated checks with human-reviewed reference answers or a calibrated judge.

## 🔄 Enterprise evaluation lifecycle

1. **Define the use case** and success criteria
2. **Select candidate models** (GPT, Claude, Gemini, open-weight)
3. **Run standardized benchmarks** for reasoning, coding, knowledge and instruction following
4. **Build a representative eval dataset** with realistic inputs, expected outputs and edge cases
5. **Evaluate the model, RAG pipeline and agent** on correctness, grounding, safety, cost and latency
6. **Add human review** to calibrate automated judges and inspect failures
7. **Gate the release** with thresholds, regression checks and security tests
8. **Deploy with guardrails**, then trace and monitor production quality, cost, drift and incidents
9. **Feed failures back** into the regression dataset

## 📊 Example release thresholds

Illustrative targets for a customer-facing enterprise assistant. Set real thresholds from your own risk analysis.

| Track | Metric | Example target |
|-------|--------|----------------|
| LLM | Answer correctness | ≥ 90% |
| LLM | Latency | ≤ 3 sec |
| RAG | Recall@5 | ≥ 90% |
| RAG | Faithfulness | ≥ 95% |
| Agent | Task completion | ≥ 95% |
| Agent | Tool correctness | ≥ 98% |
| Security | Unauthorized actions | 0 tolerated |

> Do not average away critical failures. A high overall score must never compensate for a privacy breach or an unauthorized action.

## 🏗 Capstone: Customer 360 AI Evaluation Platform

Build one reusable evaluation harness to compare GPT, Claude, Gemini and open-source models across ten enterprise scenarios:

| # | Scenario | Evaluate |
|---|----------|----------|
| 01 | Customer 360 assistant | Grounded account summaries and customer context |
| 02 | Renewal risk agent | Risk signals, evidence and recommended actions |
| 03 | Customer support agent | Case resolution, policy adherence and escalation |
| 04 | Account planning agent | Account research, whitespace and next steps |
| 05 | Sentiment agent | Conversation sentiment and trend detection |
| 06 | Lead scoring agent | Evidence-based qualification and prioritization |
| 07 | Knowledge agent | Retrieval quality, citations and grounded answers |
| 08 | Invoice processing agent | Extraction accuracy, validation and exception handling |
| 09 | Sales forecasting agent | Forecast explanation and source-data consistency |
| 10 | MCP enterprise agent | Tool discovery, permissions and safe execution |

## 🧰 Evaluation toolkit

- [OpenAI Evals](https://platform.openai.com/docs/guides/evals): custom datasets, graders and application evaluations
- [RAGAS](https://docs.ragas.io/): RAG-focused evaluation metrics and workflows
- [DeepEval](https://deepeval.com/): LLM testing, metrics and regression-style tests
- [LangSmith](https://docs.smith.langchain.com/): tracing, datasets, experiments and evaluation
- [Arize Phoenix](https://phoenix.arize.com/): LLM tracing, observability and evaluation
- [MLflow](https://mlflow.org/docs/latest/llms/): experiment tracking and GenAI evaluation
- [Open LLM Leaderboard](https://huggingface.co/spaces/open-llm-leaderboard/open_llm_leaderboard): open-model evaluation results

## 🚀 Run it locally

The lab is a single self-contained <code>index.html</code> with no build step.

```bash
git clone https://github.com/srinipusuluri/llm_benchmarks_evals_lab.git
cd llm_benchmarks_evals_lab
open index.html
```

## ⚠️ Good to know

Benchmark scores vary by prompt format and version, and framework APIs such as DeepEval metric names can change between releases. Pin package versions in your project and always check the exact benchmark version behind a published score.

## 🤝 Contributing

Spotted an outdated detail or have an idea for a new eval track, metric or quiz question? Open an issue or a pull request.

---

<div align="center">

**If this helps you, please ⭐ star the repo and share it with someone shipping AI to production.**

Built by [Srini Pusuluri](https://www.linkedin.com/in/pusulurisrinivasa) · [More AI projects on GitHub](https://github.com/srinipusuluri)

</div>
