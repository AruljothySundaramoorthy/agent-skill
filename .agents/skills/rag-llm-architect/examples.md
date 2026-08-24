# RAG LLM architect examples

## Example 1 — do not blame the LLM first

**User:** Answers are wrong even when the PDF has the fact.

**Do:**

- Retrieval: run the question, inspect top-k. If the fact's chunk is missing → extract/chunk/overlap/filter/hybrid. Measure hit rate on 20 labeled questions.
- Generation: if the chunk is in the prompt and the model still states a different number → tighten "answer only from context" + require citations + refuse when similarity is low.

Do not start with a larger model or an agent graph.

## Example 2 — empty corpus

**User:** Always give an answer.

**Do:** Critical for a factual assistant: empty retrieve must refuse or ask a clarifying question. Free-generation is a hallucination path.
