# Final Project – RAG with Reranking and XAI (NLP & LLM)

This repository contains the Final Project for the **Natural Language Processing & Large Language Models** course.  
The project extends a Retrieval-Augmented Generation (RAG) based chatbot by incorporating **reranking** and **explainability (XAI)** to improve answer quality and transparency.

---

## Project Description

This project is an advanced extension of **Assignment 1**, which implemented a baseline RAG-based chatbot system.  
In this Final Project, the system is enhanced with:

-   **PID-aware retrieval** to ensure product-specific context
-   **Cross-encoder reranking** to improve retrieval precision
-   **Explainability (XAI)** to provide transparent evidence for document selection

The system is evaluated by comparing **RAG Only** and **RAG with Reranking**, supported by qualitative analysis and visual evidence.

---

## Notebook Overview

The notebook **Amazon_Review_Final.ipynb** contains:

1. **Assignment 1**

    - Baseline RAG-based chatbot
    - Retrieval using embedding similarity
    - Evaluation of RAG vs non-RAG responses

2. **Final Project Extension**
    - PID-aware retrieval
    - Cross-encoder reranking
    - Explainability (XAI) through:
        - Reranking evidence tables
        - Relevance score visualization
        - Narrative explanation
    - End-to-end demo comparing:
        - RAG Only
        - RAG + Reranking (Proposed)

---

## Dataset

-   The dataset consists of **Amazon product reviews** in CSV format.
-   Each review includes a **Product ID (PID)**, which is used for product-specific retrieval.
-   Due to size constraints, the dataset is provided only for academic use in this repository.

https://www.kaggle.com/datasets/arhamrumi/amazon-product-reviews

---

## How to Run

### Option 1: Using Conda

```bash
conda env create -f environment.yml
conda activate rag_ecommerce
```
