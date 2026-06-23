# Agentic RAG - LLM Zoomcamp Module 1

## Overview

This project is my solution for Module 1 (Agentic RAG) of the LLM Zoomcamp by DataTalks.Club.

The goal of this project was to build an Agentic Retrieval-Augmented Generation (RAG) system from scratch using the course lessons as a knowledge base.

## What I Built

### 1. Data Collection

* Downloaded lesson pages directly from the LLM Zoomcamp GitHub repository using `gitsource`.
* Parsed markdown files into structured documents.

### 2. Search Engine

* Indexed course lessons using `minsearch`.
* Implemented keyword-based retrieval over the course content.
* Evaluated search results for different queries.

### 3. RAG Pipeline

* Built a Retrieval-Augmented Generation system.
* Retrieved relevant lesson content.
* Injected retrieved context into prompts.
* Generated answers using a Large Language Model through Groq.

### 4. Document Chunking

* Split long lesson pages into overlapping chunks.
* Re-indexed chunked documents.
* Compared token usage before and after chunking.
* Improved retrieval granularity and reduced context size.

### 5. Agentic RAG

* Created a search tool that the model can call autonomously.
* Allowed the agent to perform multiple searches before answering.
* Measured tool usage and observed agent behavior.

## Technologies Used

* Python
* Jupyter Notebook
* Groq API
* MinSearch
* GitSource
* ToyAIKit
* LLM Zoomcamp

## Key Concepts Learned

* Retrieval-Augmented Generation (RAG)
* Information Retrieval
* Context Construction
* Token Usage Analysis
* Document Chunking
* Function Calling
* Agentic Workflows
* Tool Usage by LLMs

## Project Structure

```text
.
├── notebook.ipynb
├── rag_helper.py
└── README.md
```

## Lessons Learned

This project helped me understand the evolution from:

Traditional Search → RAG → Chunked RAG → Agentic RAG

I also learned how agents can dynamically decide when to search, what to search for, and how to use retrieved information to answer questions more effectively.

## Acknowledgements

This project was completed as part of the LLM Zoomcamp organized by DataTalks.Club and Alexey Grigorev.
