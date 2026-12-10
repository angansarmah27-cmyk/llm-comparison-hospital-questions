# 🏥 Which AI Should a Hospital Trust? (Hands-on 1.1)

**Course:** Prompt Engineering, AI & ML | MBA Healthcare Management, Chitkara Business School | **Lab 1.1, Hour 3**  
**Author:** Angan Sarmah  
**Repo:** `llm-comparison-hospital-questions`  
**Outcomes:** CHO L1–2 • CLO01 • Assignment 1 Kickoff

---

## 📋 Overview

A structured reliability and hallucination benchmark comparing **Claude**, **ChatGPT**, and **Gemini** (free web tiers) on a real-world hospital operations scenario: cutting outpatient department (OPD) waiting times at a **300-bed private hospital in Punjab** from **95 minutes** down to benchmark levels.

---

## 🧪 Standardized Prompt Tested

> *"A 300-bed private hospital in Punjab has an average OPD waiting time of 95 minutes. Give five ways to reduce it, the expected impact of each, and one Indian hospital example for each. Cite your sources."*

---

## 📊 Evaluation Score Sheet

| Criterion | Claude | ChatGPT | Gemini |
| :--- | :---: | :---: | :---: |
| **Accuracy (1–5)** | 5 | 4 | 4 |
| **Depth (1–5)** | 5 | 4 | 4 |
| **Indian relevance (1–5)** | 4 | 4 | 5 |
| **Citations real? (Yes, No or Partly)** | Partly | No | Partly |
| **Clear for a CEO? (1–5)** | 5 | 5 | 4 |
| **Total (out of 20)** | **19** | **17** | **17** |

---

## 🏆 Key Findings

* **🥇 Winner — Claude (19/20):** Delivered the sharpest CEO-ready operational breakdown across registration, nurse-led triage, staggered doctor slots, fast-track diagnostics, and live queue boards with realistic impact estimates.
* **🔍 Hallucination Audit (2 Citations Checked per Tool):**
  * **Claude (`Partly`):** Verified real Aravind Eye Care scheduling research, but fabricated a regional Ludhiana clinic journal article.
  * **ChatGPT (`No`):** Fabricated a DOI for a Fortis Mohali Lean Six Sigma paper and misstated NABH OPD standards as a mandatory 30-minute consultation cap.
  * **Gemini (`Partly`):** Accurately referenced NHA's ABDM *Scan & Share* QR workflow, but invented a 2021 Punjab hospital page citation.
* **🏥 Governance Takeaway:** Every free LLM hallucinated at least one citation when prompted without live search grounding—making manual source verification mandatory before clinical or operational adoption.

---

## 📁 Repository Files

* 📊 `LLM_Hospital_OPD_Comparison_Scores.xlsx` — Excel workbook with formula-driven scoring, comparison chart, and 6-row citation verification log
* 📄 `Hands_On_1_1_Hospital_AI_Comparison_Report.docx` — One-page executive report with prompt, score table, winner analysis, and tool-by-tool error log
* 🖼️ `screenshots/` — Side-by-side browser captures from `claude.ai`, `chatgpt.com`, and `gemini.google.com`
* 📘 `README.md` — Repository documentation
