# Azure Documentation Ingestion and Chunking

A small data-ingestion and document-chunking project built as part of an AI Engineering / RAG learning exercise. It reads Markdown documentation from a public GitHub repository, parses the documents, experiments with different chunking configurations, and inspects the resulting chunks.

> **Current scope:** This repository exercise covers data selection, ingestion, parsing, and initial chunking experiments. Embeddings, vector storage, retrieval, and the conversational AI agent are planned next steps, not yet implemented in the work documented here.

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Work Completed](#work-completed)
- [Technology and Tools](#technology-and-tools)
- [Setup](#setup)
- [Data Ingestion and Parsing](#data-ingestion-and-parsing)
- [Inspecting the Parsed Documents](#inspecting-the-parsed-documents)
- [Chunking Experiments](#chunking-experiments)
- [Results](#results)
- [Observations and Analysis](#observations-and-analysis)
- [Initial Chunking Decision](#initial-chunking-decision)
- [How to Run](#how-to-run)
- [Known Limitations](#known-limitations)
- [Next Steps](#next-steps)
- [Learning Outcomes](#learning-outcomes)

## Project Overview

The goal is to prepare a documentation dataset for a Retrieval-Augmented Generation (RAG) application.

A RAG system retrieves relevant source material and supplies it to a language model so that the model can answer questions grounded in that material. Before retrieval can work, the source documents need to be collected, parsed, divided into useful sections (chunks), and later converted into embeddings.

This exercise uses Azure learning documentation as the knowledge source.

## Dataset

| Property | Value |
|---|---|
| GitHub repository owner | `iam-veeramalla` |
| GitHub repository | `Azure-zero-to-hero` |
| Repository URL | https://github.com/iam-veeramalla/Azure-zero-to-hero |
| Allowed file extensions | `.md`, `.mdx` |
| Documents parsed | 29 |
| Subject | Microsoft Azure and cloud-computing concepts |

The repository contains Markdown-based learning material. The parsed examples include topics such as cloud computing, virtualization, Azure regions, availability zones, and Azure-related configuration.

## Work Completed

- [x] Selected a GitHub repository containing documentation.
- [x] Installed and imported the `gitsource` package in the notebook environment.
- [x] Read Markdown and MDX files using `GithubRepositoryDataReader`.
- [x] Parsed the retrieved files into document dictionaries.
- [x] Confirmed that 29 documents were parsed.
- [x] Tested two chunking configurations.
- [x] Calculated chunk-count and chunk-length statistics.
- [x] Inspected example chunks from both configurations.
- [ ] Complete a systematic frontmatter audit across all documents.
- [ ] Evaluate chunk quality with a representative set of retrieval questions.
- [ ] Generate embeddings and build a vector index.

## Technology and Tools

- **Python** — scripting and data inspection.
- **Jupyter Notebook** — interactive experimentation.
- **Git and GitHub** — source control and documentation source.
- **`gitsource`** — reading GitHub repository documents and chunking them.
- **Markdown / MDX** — source-document formats.

The notebook uses the `GithubRepositoryDataReader` and `chunk_documents` interfaces from `gitsource`.

## Setup

The original exercise uses `uv` for project and dependency management.

### 1. Create a project

From the parent directory where you keep your projects:

```bash
uv init project
cd project
```

If you already created your project, do not initialize it again. Open a terminal in that project directory.

### 2. Add the dependency

```bash
uv add gitsource
```

If you are running the notebook in a Jupyter environment where the package is not installed, install it into the active kernel environment:

```python
%pip install gitsource
```

Restart the notebook kernel after installation if the import is not detected.

### 3. Import the library

```python
from gitsource import GithubRepositoryDataReader, chunk_documents
```

> Package installation and notebook-kernel selection are environment-specific. Make sure the notebook is using the Python environment in which `gitsource` was installed.

## Data Ingestion and Parsing

The following code reads Markdown and MDX files from the selected GitHub repository:

```python
from gitsource import GithubRepositoryDataReader

azure_reader = GithubRepositoryDataReader(
    repo_owner="iam-veeramalla",
    repo_name="Azure-zero-to-hero",
    allowed_extensions={"md", "mdx"},
)

files = azure_reader.read()
```

Parse the returned files:

```python
azure_docs = [file.parse() for file in files]

print(f"Azure documents: {len(azure_docs)}")
```

Observed output:

```text
Azure documents: 29
```

The parsed document objects shown in the notebook are dictionaries with fields like:

```python
{
    "content": "Markdown document content...",
    "filename": "Day-01/02-important-concepts.md"
}
```

The `content` field holds the document text. The `filename` field preserves the source file path/name.

## Inspecting the Parsed Documents

Check the available fields:

```python
print(azure_docs[0].keys())
```

Display the beginning of a document:

```python
print(azure_docs[0]["content"][:1000])
```

Check whether documents appear to begin with YAML frontmatter:

```python
for doc in azure_docs:
    content = doc["content"].lstrip()
    has_frontmatter = content.startswith("---")

    print(doc["filename"], "Frontmatter:", has_frontmatter)
```

A Markdown file may use YAML frontmatter at the beginning, commonly formatted like this:

```yaml
---
title: Azure Fundamentals
description: Introduction to Microsoft Azure
tags:
  - Azure
  - Cloud Computing
---
```

**Frontmatter status:** The notebook screenshots do not establish whether frontmatter exists across the full dataset. Run the audit above and record the result before describing frontmatter as present or absent.

## Chunking Experiments

Chunking divides a document into smaller text sections. The `size` parameter controls the maximum chunk size, while `step` controls how far the starting position moves between chunks.

With a chunk size of 1,000 and a step of 500, adjacent chunks overlap by approximately 500 characters. With a chunk size of 2,000 and a step of 1,000, adjacent chunks overlap by approximately 1,000 characters.

### Experiment A — 1,000 / 500

```python
from gitsource import chunk_documents

azure_chunks_1000 = chunk_documents(
    azure_docs,
    size=1000,
    step=500
)
```

### Experiment B — 2,000 / 1,000

```python
azure_chunks_2000 = chunk_documents(
    azure_docs,
    size=2000,
    step=1000
)
```

Separate variable names are used so that the output of the first experiment is not overwritten by the second.

## Results

The following statistics were observed in the notebook:

| Metric | Experiment A | Experiment B |
|---|---:|---:|
| Chunk size | 1,000 characters | 2,000 characters |
| Step | 500 characters | 1,000 characters |
| Nominal overlap | 500 characters | 1,000 characters |
| Total chunks | 96 | 51 |
| Average actual chunk length | 882.34375 characters | 1,435.3921568627452 characters |
| Minimum actual chunk length | 34 characters | 34 characters |
| Maximum actual chunk length | 1,000 characters | 2,000 characters |

### Statistics code

```python
def chunk_statistics(chunks, name):
    lengths = [len(chunk["content"]) for chunk in chunks]

    print(f"\n{name}")
    print("-" * 40)
    print("Total chunks:", len(chunks))
    print("Average length:", sum(lengths) / len(lengths))
    print("Minimum length:", min(lengths))
    print("Maximum length:", max(lengths))


chunk_statistics(azure_chunks_1000, "Experiment A")
chunk_statistics(azure_chunks_2000, "Experiment B")
```

### Interpretation

- Experiment A produced 96 chunks. Its smaller chunks may support more focused retrieval, but can separate related explanations.
- Experiment B produced 51 chunks. Its larger chunks preserve more surrounding context, but may include more material than a particular question needs.
- Experiment B produced approximately 46.9% fewer chunks than Experiment A.
- Both experiments use a 50% nominal overlap.
- Both configurations produced a shortest chunk of 34 characters. This indicates that some final or otherwise short chunks can be much smaller than the configured maximum size.

## Observations and Analysis

### 1. Chunk boundaries

The inspected examples show that character-based chunking can split text in the middle of a sentence or even a word. For example, one displayed chunk began with the tail end of a word (the visible text started with `dundancy`, apparently continuing a word from the preceding chunk).

This can make a chunk less self-contained when it is retrieved by itself.

### 2. Smaller chunks

Potential advantages:

- More focused text segments.
- Less unrelated context in an individual chunk.
- More chunks available as separate retrieval candidates.

Potential disadvantages:

- Explanations can be split across chunk boundaries.
- A heading may be separated from its explanation.
- A chunk may not contain enough context to answer a question independently.

### 3. Larger chunks

Potential advantages:

- More surrounding context is preserved.
- Related paragraphs are more likely to remain together.
- May be more useful for questions requiring a multi-paragraph explanation.

Potential disadvantages:

- A retrieved chunk may contain information unrelated to the query.
- More text may be passed to the language model.
- Fewer, larger chunks can make retrieval less precise for narrow questions.

### 4. Important distinction

The configured `size` is the maximum chunk size, not the average length. The observed average is lower because the documents and their boundaries do not necessarily fill every chunk to the maximum.

## Initial Chunking Decision

**Initial choice: Experiment B (2,000 characters, step 1,000).**

This is a provisional choice for the Azure learning documentation because the material often explains technical concepts across multiple paragraphs. The larger chunks may preserve more of the context needed to answer explanatory questions.

This choice has not yet been proven to produce better retrieval or answer quality. It should be validated with a small evaluation set of realistic questions. Compare the relevance and completeness of retrieved chunks for both configurations before treating either as the final production setting.

A further improvement to investigate is structure-aware or recursive Markdown chunking. Such approaches can try to split at headings, paragraphs, or other logical boundaries instead of relying only on character positions.

## How to Run

1. Clone or open the project in your development environment.
2. Install `gitsource` in the Python environment used by your notebook.
3. Start Jupyter Notebook or JupyterLab.
4. Run the repository-reader code to retrieve the Markdown and MDX files.
5. Parse the files into `azure_docs`.
6. Run both chunking experiments.
7. Run the statistics function.
8. Inspect 10–15 representative chunks from each experiment and note whether each chunk is understandable on its own.

Example inspection code:

```python
for i, chunk in enumerate(azure_chunks_1000[10:25], start=10):
    print(f"\n{'=' * 60}")
    print(f"CHUNK: {i}")
    print(f"START: {chunk['start']}")
    print(f"FILENAME: {chunk['filename']}")
    print(f"CONTENT LENGTH: {len(chunk['content'])}")
    print("=" * 60)
    print(chunk["content"])
```

Repeat with `azure_chunks_2000` to inspect the second configuration.

The exact chunk count can change if the upstream GitHub repository changes or if the reader/chunking package behaves differently across versions.

## Known Limitations

- The source repository is external and may change over time.
- The current chunking experiments are character-based; they do not guarantee sentence, paragraph, or Markdown-heading boundaries.
- The frontmatter audit has not yet been recorded.
- Chunk counts and lengths alone do not establish retrieval quality.
- No embeddings, vector database, retrieval evaluation, or LLM answer-generation pipeline is included in the completed work described here.
- The minimum chunk length of 34 characters should be inspected to determine whether short chunks contain useful content or only fragments.

## Next Steps

1. **Finish document inspection:** record available document fields and frontmatter findings.
2. **Review chunk samples:** inspect 10–15 chunks from each configuration and note self-containment, broken sentences, and heading separation.
3. **Try structure-aware chunking:** compare character-based splitting with Markdown-aware or recursive splitting.
4. **Create an evaluation set:** write representative Azure questions and identify which source passages should answer them.
5. **Generate embeddings:** convert each chunk into a vector representation using an embedding model.
6. **Build a vector index:** store vectors and useful metadata such as filename and chunk position.
7. **Implement retrieval:** retrieve the most relevant chunks for a user query.
8. **Build the RAG application:** provide retrieved context to an LLM and generate grounded answers.
9. **Evaluate the system:** check retrieval relevance, answer correctness, context use, and failure cases.

## Learning Outcomes

Through this exercise, the project demonstrates the initial stages of preparing a documentation corpus for RAG:

- Reading documentation from a GitHub repository.
- Parsing Markdown and MDX files.
- Understanding document content and metadata fields.
- Understanding chunk size, step, and overlap.
- Comparing chunk counts and average chunk lengths.
- Recognizing why chunk boundaries affect contextual completeness.
- Making an initial chunking decision while identifying the need for retrieval-based evaluation.

---

## Acknowledgements

- Source documentation: [iam-veeramalla/Azure-zero-to-hero](https://github.com/iam-veeramalla/Azure-zero-to-hero)
- Course exercise: AI Engineering / RAG learning homework.
