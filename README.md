# Gender-Inclusive Language Generation using RAG and Chain-of-Thought

## Overview

Language models often inherit gender bias from the data they are trained on, which can lead to responses that unintentionally reinforce stereotypes. This project explores a Retrieval-Augmented Generation (RAG) based approach combined with Chain-of-Thought (CoT) prompting to generate more gender-inclusive text while preserving the original meaning.

The system retrieves relevant examples from a curated knowledge base before generating responses, helping the language model produce neutral and contextually appropriate outputs.

---

## Project Objectives

- Build a Retrieval-Augmented Generation (RAG) pipeline for inclusive text generation.
- Reduce gender bias in generated responses.
- Preserve the semantic meaning of the original input.
- Compare generated outputs with the original text using evaluation metrics.

---

## Methodology

The workflow followed in this project is:

1. Prepare and preprocess gendered sentence pairs.
2. Generate sentence embeddings.
3. Store embeddings using a FAISS vector database.
4. Retrieve the most relevant examples for a given query.
5. Use Chain-of-Thought prompting to guide the language model.
6. Generate a gender-inclusive response.
7. Evaluate the generated output using multiple metrics.

---

## Tech Stack

- Python
- LangChain
- FAISS
- Hugging Face Embeddings
- Mistral-7B-Instruct
- Groq API
- Google Colab
- Pandas
- NumPy

---

## Repository Structure

```
Project_Folder/
│
├── First_Review.ipynb          # Initial implementation and experiments
├── Second_Pass.ipynb           # Improved RAG pipeline
├── Gender Neutral Pairs.xlsx   # Dataset used during experimentation
├── merged_dataset.xlsx         # Processed dataset
├── base_paper.pdf              # Reference research paper
└── README.md
```

---

## Workflow

```
Input Sentence
      │
      ▼
Sentence Embedding
      │
      ▼
FAISS Vector Store
      │
Retrieve Similar Examples
      │
      ▼
Chain-of-Thought Prompt
      │
      ▼
Mistral LLM (via Groq)
      │
      ▼
Gender-Inclusive Output
```

---

## Evaluation

The generated outputs were evaluated using multiple quality metrics, including:

- Gender Accuracy (GA)
- Gender Neutrality (GN)
- Quality Score (QS)
- WEFAT Bias Analysis

These metrics help assess whether the generated text is both inclusive and semantically meaningful.

---

## Key Learnings

Working on this project helped me gain practical experience with:

- Retrieval-Augmented Generation (RAG)
- Prompt Engineering
- Chain-of-Thought Prompting
- Vector Databases (FAISS)
- Sentence Embeddings
- LangChain Framework
- Large Language Models
- Bias Reduction in NLP

---

## Future Improvements

- Improve retrieval quality using hybrid search techniques.
- Experiment with larger open-source language models.
- Build a web interface for real-time inference.
- Evaluate on larger and more diverse datasets.

---

## Note

This project was developed as part of an academic study to understand how Retrieval-Augmented Generation can be used to reduce gender bias in language generation. It is intended for educational and research purposes.
