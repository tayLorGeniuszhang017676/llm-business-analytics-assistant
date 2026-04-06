# LLM-Powered Business Analytics Assistant

## Overview
This project builds a retrieval-augmented LLM assistant that helps users ask business analytics questions in natural language and receive grounded answers based on KPI definitions, reporting notes, and analytics documentation.

## Business Problem
In analytics environments, non-technical users often struggle to find clear definitions for KPIs, understand reporting logic, or interpret performance shifts across dashboards and documents. Traditional keyword search is often inefficient and does not provide contextual explanations.

This project addresses that problem by combining semantic retrieval with LLM-based answer generation, allowing users to ask natural language questions and receive more relevant, explainable responses.

## Objectives
- Build a retrieval-augmented generation (RAG) pipeline over analytics-related documents
- Improve answer relevance and reduce hallucination by grounding responses in retrieved context
- Evaluate response quality across representative business analytics questions
- Create a lightweight user-facing interface for interactive Q&A

## Example Questions
- What is the difference between CTR and conversion rate?
- How is CAC defined in this reporting setup?
- Why might spend increase while conversions stay flat?
- Which KPI is most appropriate for campaign efficiency?
- What should be checked first when a metric drops sharply?

## Tech Stack
- Python
- Pandas
- OpenAI API
- LangChain
- FAISS or Chroma
- Streamlit
- Jupyter Notebook

## Project Workflow
1. Collect and clean analytics-related documents
2. Split text into chunks with metadata
3. Generate embeddings and store them in a vector database
4. Retrieve relevant chunks for a user question
5. Use an LLM to generate grounded answers based on retrieved context
6. Evaluate retrieval and answer quality using a test question set

## Evaluation Dimensions
- Retrieval relevance
- Groundedness
- Answer completeness
- Response consistency

## Repository Structure
- `data/`: raw and processed document data
- `notebooks/`: exploration and prototyping
- `src/`: modular scripts for preprocessing, retrieval, generation, and evaluation
- `app/`: Streamlit interface
- `results/`: sample outputs and evaluation results

## Future Improvements
- Add reranking for better retrieval precision
- Expand the evaluation dataset
- Introduce citation-style source attribution in responses
- Compare chunking strategies and embedding models
