# Deterministic Guardrails

In clinical decision making, the stakes of the decisions made are incredibly high, so accuracy is paramount.

Large Language Models (LLMs) have a tendency to "hallucinate" due to the nature of how token prediction works. This means that they are not meant to be seen as an ultimate source of truth.

At ArsMedicaTech, we take that constraint seriously and we address it in numerous ways, including the use of various "tools" that the core LLM agent has access to which are in fact deterministic programs rather than token prediction mechanisms.

Some such examples include:
* Decision trees.
* Probabilistic predictions using statistical models.
* Fact checking against actual medical research using RAG and APIs.
* Ontological reasoning using official medical terminology graphs.
* Mathematical optimization tools.
* Etc.
