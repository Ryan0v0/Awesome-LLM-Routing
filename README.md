# Awesome LLM Routing

A curated list of research, frameworks, and tools focused on Large Language Model (LLM) routing, collaboration and orchestration.

## Table of Contents

* Metrics
* Performance Synergy
* Frameworks & Gateways

---

## Metrics

Model routing formalizes the process of dynamically assigning a query $x$ to a model $LLM_i$ from a pool $L$ to maximize quality $q$ under cost $c$ or latency constraints.

* **AIQ (Average Improvement in Quality):** A robust metric that measures the area under the cost-quality curve. It represents the average gain a router achieves across various budget levels.


$$AIQ(R_\theta) = \frac{1}{c_{max} - c_{min}} \int_{c_{min}}^{c_{max}} \tilde{R}_\theta(c) \,dc$$


* **Oracle Router:** A theoretical "perfect" router that always selects the best-performing model for any given prompt, serving as an upper bound for evaluation.
* **Zero Router:** A baseline that makes decisions based solely on the statistical average performance of models without analyzing the specific input content.



---

## Routing Taxonomy

### 1. Static & Rule-Based Routing

The most efficient but least adaptive method, often used for load balancing or basic policy enforcement.

* **Round-Robin:** Distributes requests equally across available model instances.
* **Logical Routing:** Uses hard-coded rules like prompt length, user metadata, or regex-based keyword detection to assign models.



### 2. Semantic & Intent-Based Routing

Leverages natural language understanding to align queries with model specialties.

* **Embedding Signals:** Uses vector similarity (e.g., via `sentence-transformers`) to match a query to clusters of tasks a specific model is known to handle well.


* **Domain Signals:** Classifies queries into categories like math, code, or legal using specialized classifiers (e.g., MMLU-trained models) to trigger domain-expert models.



### 3. Predictive (ML-Based) Routing

Employs a dedicated classifier to predict a model's performance before inference.

* **RoRF (Routing on Random Forests):** A framework that uses Random Forest classifiers to predict the best model (e.g., choosing between Llama-3.1-405B and 70B), often improving performance while cutting costs.


* **KNN & MLP Routers:** Predictive models that use K-Nearest Neighbors or Multi-Layer Perceptrons to forecast model-specific success based on historical training data.



### 4. Cascade & Sequential Routing

A multi-tier approach that starts with cheap models and escalates only when necessary.

* **Confidence-Based Cascades:** Queries a small model first. If its "confidence score" or "answer scorer" is low, the task escalates to a frontier model like GPT-4o.

---

## Performance Synergy

Routing is not just about cost; specific orchestration methods can achieve performance that surpasses the strongest single model.

| Strategy | Technical Mechanism | Key Result |
| --- | --- | --- |
| **Mixture-of-Agents (MoA)** | **Collaborativeness:** A layered architecture where agents in layer $n$ use outputs from agents in layer $n-1$ as auxiliary info to refine their answers. | Surpassed GPT-4o on AlpacaEval 2.0 (**65.1%** vs **57.5%**) using only open-source models. |
| **LLM-Blender** | **Ranking & Fusion:** Uses **PairRanker** (pairwise comparison) to rank outputs and **GenFuser** to merge top-K candidates. | Achieved an **18% relative performance gain** over the best individual model on the MixInstruct benchmark. |
| **FrugalGPT** | **Complementarity:** Small models sometimes catch long-tail info missed by large models. Learning when to trust small models boosts precision. | Improved accuracy over GPT-4 by **4%** while maintaining the same cost level.|
| **LLM-Synergy** | **Dynamic Selection:** Uses cluster-based dynamic model selection for specialized fields like medical QA. | Improved MedMCQA accuracy by **5.98%** compared to GPT-4. |

---

## Frameworks & Gateways

### Specialized Routers

* **RouteLLM:** An open-source framework for training and serving routers, utilizing human preference data from Chatbot Arena.


* **Not Diamond:** An intelligent infrastructure layer that predicts the best model for any prompt and supports "Arena Mode" for real-time personalization.


* **Martian:** Built on "Model Mapping," it maps Transformers into sparse, interpretable formats (even programs) to predict success without inference.



### AI Gateways

* **LiteLLM:** A popular proxy that simplifies multi-provider integration with fallback and retry logic.
* **Portkey:** An enterprise AI gateway offering conditional routing based on cost, latency, and guardrails with deep observability.
* **Bifrost:** An ultra-low-latency router (11 $\mu$s overhead) designed for high-throughput production environments.

---

## Benchmarks & Datasets

* **RouterBench:** A comprehensive evaluation framework with 405k+ inference outcomes across 64 tasks (e.g., MMLU, GSM8K, HumanEval).


* **RouterArena:** An open platform that ranks routers on deployment metrics: accuracy, cost, robustness, and router overhead.


* **MixInstruct:** A benchmark specifically designed for model ensembling, featuring oracle pairwise comparisons.


* **SPROUT:** A Smart Price-aware ROUTing dataset designed to facilitate cost-accuracy trade-off studies in open-ended text generation.