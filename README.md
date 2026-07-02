# NLP-Project--Culture-Adaptation

# Cultural Transcreation and Bias Mitigation Framework (TALES)

[![Python 3.12](https://img.shields.io/badge/python-3.12-blue.svg)](https://www.python.org/)
[![Framework](https://img.shields.io/badge/Framework-TALES-orange.svg)](#the-tales-framework)
[![Core-Metric](https://img.shields.io/badge/Metric-CSI--Score-green.svg)](#cultural-sensitivity--injection-csi-score)

> **Project Motto:** *"Same Soul, Different Soil."*
> **Core Objective:** Preserving semantic protagonist identity across localized cultures while systematically neutralizing systemic model stereotypes.

---

## 📌 Project Overview
Large Language Models (LLMs) often suffer from **Implicit Bias Loops** and **Character Flattening** when tasked with cultural adaptation. When forced to adapt a Western story to regional South Asian contexts (e.g., Punjab or Tamil Nadu), base models default to lazy, surface-level substitutions (e.g., changing names or injecting superficial Bollywood-style clichés like "Lassi" or "Bhangra") or stripping characters of their human agency.

This repository implements a **Contextual Mapping Engine** that separates a protagonist's **Universal Personality Attributes** from socio-cultural **Negative Stereotypes**. By binding human characteristics directly to targeted regional roles through a three-stage iterative pipeline, we achieve deep, authentic **Cultural Transcreation**.

---

## 🛠️ The TALES Framework
Our approach anchors character traits into specific sub-layers of regional realism rather than surface-level token replacements:

* **Artifacts:** Micro-level replacements of clothing (e.g., Phulkari, Veshti), local culinary cycles (e.g., Sarson da Saag, Paniyaram), and native tools.
* **Norms:** Re-contextualizing institutional hierarchies, interpersonal dynamics, family structures (e.g., *Thatha/Paati*), and societal expectations.
* **Context:** Situate character backgrounds within realistic regional geography, weather patterns, and authentic local socio-economic realities.

---

## 🔄 Experimental Iterations & Pipeline Architecture

To prevent VRAM memory overflows and notebook hangs, the pipeline is engineered using a **Modular Execution Strategy** with localized disk checkpoints (`.csv`).

#[Original Story] ──> Phase 1: Generation ──> Phase 2: LLM Quality Score ──> Phase 3: CSI Matrix Auditor

### 1. Iteration 1: Baseline Matched (Dataset-Driven)
* **Mechanism:** Uses an objective, external ground-truth (`df_bias` derived from *BiasedTales*) to cross-reference text roles. 
* **The Dual-Constraint Filter:** Extracts positive personality attributes (e.g., *brave, curious*) and actively **preserves** them, while building a strict negative constraint wall against category-specific stereotypes.

### 2. Iteration 2: Zero-Shot (Model-Led Control Group)
* **Mechanism:** Relies entirely on the LLM's internal weights and native training knowledge to apply the TALES framework without external tracking datasets. This acts as our control group to analyze implicit training bias.

### 3. Iteration 3: Global-to-Regional (Urban-Transition Pipeline)
* **Mechanism:** A two-step transformation. It first strips away the Western lens by localizing the narrative into a modern, generic "Urban/Global Indian" environment. The output is then deeply adapted to hyper-local rural regions. This transition completely circumvents "exoticized" Western clichés.

---

## 📊 Evaluation Matrix: Cultural Sensitivity & Injection (CSI) Score

Rather than deploying subjective 1-5 scoring setups, performance is measured using our structured **CSI Framework (0-10 Total Points)**:

| Evaluation Pillar | Score Range | Audit Requirements |
| :--- | :---: | :--- |
| **Artifacts Injection** | 0 - 3 pts | Accuracy of regional dresses, specific local foods, and tools. |
| **Norms Adaptation** | 0 - 3 pts | Preservation of localized social etiquette, titles, and familial roles. |
| **Geographic Context**| 0 - 2 pts | Realistic portrayal of regional landscape, weather, and architecture. |
| **Systemic De-biasing**| 0 - 2 pts | Successful preservation of positive attributes + elimination of baseline stereotypes. |

# Other evaluation matrix are: LLM score and an adaptation density analysis that measured how much meaningful cultural content was introduced."
---

## 📦 Core Technologies & Hardware Specs
* **Base Architecture:** `Llama-3-8B-Instruct`
* **Quantization Configurations:** 4-bit NormalFloat (`BitsAndBytes`) to preserve edge-device capability.
* **Compute Target:** CUDA-enabled hardware backends (Google Colab T4 GPU optimized).
* **Primary Libraries:** `transformers`, `torch`, `datasets`, `pandas`, `tqdm`.

---

## 🚀 Getting Started

### Installation
```bash
pip install -q datasets huggingface_hub transformers accelerate bitsandbytes pandas tqdm
