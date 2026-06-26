# rag-security-experiments

Experimental lab for studying RAG security, prompt injection, and document-based attacks in LLM applications.

## Purpose

This repository supports reproducible, safe experiments on indirect prompt injection in Retrieval-Augmented Generation (RAG) systems. The first study focuses on document-based attacks and simple defenses.

## Project layout

```text
rag-security-experiments/
├── experiments/
│   └── document-prompt-injection/
├── datasets/
├── prompts/
├── results/
├── papers/
├── src/
└── tests/
```

## Working conventions

- Keep datasets fixed and documented.
- Save prompts, model settings, and retrieval settings with each run.
- Store results in structured formats such as CSV, JSON, or JSONL.
- Preserve raw outputs when possible for later analysis.
- Use harmless attack targets only, such as predefined test phrases.

## Starting point

The first experiment area should be created under `experiments/document-prompt-injection/`.
