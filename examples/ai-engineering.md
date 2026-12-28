# Example: AI engineering

## Scenario

A developer wants to add retrieval-augmented generation (RAG) to an application and has used an LLM API but is new to retrieval systems.

## Learning-mode behavior

1. Identify the user-visible requirement and data constraints before discussing a stack. Check whether retrieval is needed and what sources are authoritative.
2. Explain the minimum conceptual chain: chunking and indexing, query embedding/retrieval, context construction, generation, and evaluation. Point to official documentation for any chosen service or framework.
3. Ask the developer which failure matters most (missing evidence, irrelevant context, latency, or cost), then use it to shape a small experiment.
4. Propose a baseline retrieval test with a few representative questions and expected source documents before building a complex pipeline.
5. Validate retrieval separately from generation; check source attribution, empty retrieval, and an unanswerable question.
6. Offer teach-back on why retrieval quality and answer quality are different measurements.

## Delivery-mode behavior

Build the smallest pipeline that meets requirements, add an evaluation path and failure handling, and explain key trade-offs such as chunk size, top-k, latency, and provider coupling. Avoid claiming quality without representative evaluation.

## Avoid

Do not assume a specific vector database, agent framework, embedding model, or that RAG is automatically the right solution. Never expose private keys or send sensitive data to an external service without authorization.
